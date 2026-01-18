> **이 글에서 다루는 내용**
> - 게임의 실시간 통신 흐름
> - 클라이언트 소켓 구현 패턴
> - NestJS WebSocket Gateway 구조
> - 효과적인 이벤트 설계 전략

---

## 들어가며

"우리 모두 다빈치"는 실시간 드로잉 게임입니다. 플레이어들이 제시 그림을 보고 그림을 그리면, 유사도 알고리즘이 실시간으로 점수를 계산하고 순위가 갱신됩니다.

이 모든 과정이 **수백 밀리초 단위**로 이루어져야 합니다. 지연이 발생하면 게임 경험이 망가지기 때문입니다.

이 글에서는 이 게임의 Socket.IO 구현을 분석하며, 실시간 애플리케이션에서 소켓 통신을 어떻게 설계했는지 살펴보겠습니다.

---

## 1. 게임의 실시간 데이터 흐름

### 1.1 게임 페이즈

게임은 5가지 페이즈를 순환합니다:

```mermaid
graph LR
    W[WAITING] -->|room:start| P[PROMPT]
    P -->|타이머 종료| D[DRAWING]
    D -->|타이머 종료| RE[ROUND_END]
    RE -->|다음 라운드| P
    RE -->|마지막 라운드| GE[GAME_END]
    GE -->|room:restart| W
```

각 전환마다 서버가 모든 클라이언트에 상태 변화를 브로드캐스트합니다.

### 1.2 실시간 데이터의 종류

| 데이터        | 빈도           | 방향              |
| ------------- | -------------- | ----------------- |
| 타이머        | 매초           | 서버 → 클라이언트 |
| 순위          | 점수 변경 시   | 서버 → 클라이언트 |
| 그림 제출     | 1회/라운드     | 클라이언트 → 서버 |
| 점수 업데이트 | 그리는 중      | 클라이언트 → 서버 |
| 페이즈 전환   | 이벤트 발생 시 | 서버 → 클라이언트 |

### 1.3 이벤트 분류 체계

이벤트를 **방향**에 따라 분리했습니다:

```tsx
// server/src/common/constants/index.ts

// 클라이언트 → 서버 (요청)
export const ServerEvents = {
  USER_JOIN: "user:join",
  USER_SCORE: "user:score",
  USER_DRAWING: "user:drawing",
  ROOM_SETTINGS: "room:settings",
  ROOM_START: "room:start",
  ROOM_RESTART: "room:restart",
} as const;

// 서버 → 클라이언트 (알림)
export const ClientEvents = {
  USER_WAITLIST: "user:waitlist",
  ROOM_METADATA: "room:metadata",
  ROOM_LEADERBOARD: "room:leaderboard",
  ROOM_TIMER: "room:timer",
  ROOM_ROUND_END: "room:round_end",
  ROOM_GAME_END: "room:game_end",
  ROOM_PROMPT: "room:prompt",
  ERROR: "error",
} as const;
```

---

## 2. 클라이언트 구현

### 2.1 소켓 인스턴스 관리

```tsx
// client/src/shared/api/socket/index.ts
import { io, Socket } from "socket.io-client";

const SOCKET_URL = import.meta.env.VITE_SOCKET_URL || "http://localhost:3000";

let socket: Socket | null = null;

export const getSocket = (): Socket => {
  if (!socket) {
    socket = io(SOCKET_URL, {
      transports: ["websocket"],
      autoConnect: false,
    });
    setupSocketErrorHandlers(socket);
  }
  return socket;
};

export const disconnectSocket = (): void => {
  if (socket) {
    socket.disconnect();
    socket = null;
  }
};
```

**싱글톤 패턴**을 사용하여 애플리케이션 전체에서 하나의 소켓 연결만 유지합니다.

**설정 선택의 이유:**

| 옵션          | 값              | 이유                                        |
| ------------- | --------------- | ------------------------------------------- |
| `transports`  | `['websocket']` | 게임 특성상 Long-Polling의 지연은 허용 불가 |
| `autoConnect` | `false`         | 닉네임 입력 후 명시적으로 연결              |

### 2.2 에러 핸들링과 모니터링

```tsx
const setupSocketErrorHandlers = (socketInstance: Socket): void => {
  socketInstance.on("connect_error", (error: Error) => {
    captureException(new Error(`Socket connect error: ${error.message}`), {
      tags: { error_type: "socket_connect_error" },
      level: "error",
      extra: { socketUrl: SOCKET_URL },
    });
  });

  socketInstance.on("error", (error: Error) => {
    captureException(new Error(`Socket error: ${error.message}`), {
      tags: { error_type: "socket_error" },
      level: "error",
    });
  });
};
```

Sentry 연동으로 프로덕션 환경의 연결 문제를 추적합니다.

### 2.3 이벤트 리스너 관리

```tsx
// client/src/features/socket/model/useGameSocket.ts
export const useGameSocket = () => {
  const { roomId } = useParams<{ roomId: string }>();

  const { setConnected, updateRoom, setTimer, setLiveRankings } =
    useGameStore.getState();

  useEffect(() => {
    if (!roomId || !nickname) return;

    const socket = getSocket();
    socket.connect();

    socket.on("connect", () => {
      setConnected(true);
      socket.emit(SERVER_EVENTS.USER_JOIN, { roomId, nickname });
    });

    socket.on(CLIENT_EVENTS.ROOM_METADATA, (data: GameRoom) => {
      updateRoom({
        roomId: data.roomId,
        players: data.players,
        phase: data.phase,
        currentRound: data.currentRound,
        settings: data.settings,
      });
    });

    socket.on(CLIENT_EVENTS.ROOM_TIMER, ({ timeLeft }) => {
      setTimer(timeLeft);
    });

    return () => {
      socket.off("connect");
      socket.off(CLIENT_EVENTS.ROOM_METADATA);
      socket.off(CLIENT_EVENTS.ROOM_TIMER);
      disconnectSocket();
    };
  }, [roomId, nickname]);
};
```

**핵심 패턴:**

1. `useEffect` 내부에서 연결 및 이벤트 등록
2. Cleanup 함수에서 **반드시** 모든 리스너 해제

### 2.4 상태 관리 연동

소켓 이벤트는 **Zustand 스토어**를 통해 UI와 연결됩니다:

```mermaid
graph LR
    A[Socket Event] --> B[Zustand Action]
    B --> C[State Update]
    C --> D[Component Re-render]
```

```tsx
socket.on(CLIENT_EVENTS.ROOM_LEADERBOARD, ({ rankings }) => {
  const currentRankings = useGameStore.getState().liveRankings;

  const newRankings = rankings.map((entry, index) => ({
    ...entry,
    rank: index + 1,
    previousRank:
      currentRankings.find((r) => r.socketId === entry.socketId)?.rank ?? null,
  }));

  setLiveRankings(newRankings);
});
```

---

## 3. 서버: NestJS Gateway

### 3.1 Gateway의 역할

NestJS에서 **Gateway**는 WebSocket 요청을 처리하는 컨트롤러입니다.

```tsx
@WebSocketGateway({
  cors: {
    origin: process.env.CORS_ORIGIN?.split(",") || [],
    credentials: true,
  },
})
@UseFilters(WebsocketExceptionFilter)
export class GameGateway implements OnGatewayConnection, OnGatewayDisconnect {
  @WebSocketServer()
  server!: Server;

  constructor(
    private readonly logger: PinoLogger,
    private readonly gameService: GameService
  ) {}
}
```

### 3.2 연결 생명주기 관리

```tsx
handleConnection(client: Socket) {
  this.logger.info({ clientId: client.id }, 'New User Connected');
}

async handleDisconnect(client: Socket) {
  this.logger.info({ clientId: client.id }, 'User Disconnected');

  const room = await this.gameService.leaveRoom(client.id);

  if (room) {
    this.broadcastMetadata(room);
  }
}
```

### 3.3 이벤트 핸들러

```tsx
@SubscribeMessage(ServerEvents.USER_JOIN)
async joinRoom(
  @ConnectedSocket() client: Socket,
  @MessageBody() payload: UserJoinDto,
): Promise<string> {
  const { nickname, roomId } = payload;

  const room = await this.gameService.joinRoom(roomId, nickname, client.id);

  if (room) {
    await client.join(room.roomId);
    this.broadcastMetadata(room);
  } else {
    client.emit(ClientEvents.USER_WAITLIST, { roomId });
  }

  return 'ok';
}
```

**데코레이터 역할:**

| 데코레이터            | 역할                           |
| --------------------- | ------------------------------ |
| `@WebSocketGateway()` | 클래스를 Gateway로 선언        |
| `@WebSocketServer()`  | Socket.IO Server 인스턴스 주입 |
| `@SubscribeMessage()` | 특정 이벤트 리스너 등록        |
| `@ConnectedSocket()`  | 현재 클라이언트 소켓 주입      |
| `@MessageBody()`      | 이벤트 페이로드 주입           |

### 3.4 Room 기반 브로드캐스팅

```tsx
broadcastMetadata(room: GameRoom) {
  this.server.to(room.roomId).emit(ClientEvents.ROOM_METADATA, room);
}
```

### 3.5 도메인별 Gateway 분리

```
server/src/
├── game/
│   └── game.gateway.ts      # 입퇴장, 게임 시작/재시작
├── play/
│   └── play.gateway.ts      # 점수 업데이트, 그림 제출
└── timer/
    └── timer.gateway.ts     # 타이머 브로드캐스트
```

각 Gateway는 동일한 Socket.IO Server 인스턴스를 공유합니다.

---

## 4. 타이머 브로드캐스팅

```tsx
@WebSocketGateway()
export class TimerGateway implements OnModuleInit {
  @WebSocketServer()
  server!: Server;

  constructor(private readonly timerService: TimerService) {}

  onModuleInit() {
    this.timerService.setOnTimerTick((roomId: string, timeLeft: number) => {
      this.broadcastTimer(roomId, timeLeft);
    });
  }

  private broadcastTimer(roomId: string, timeLeft: number) {
    this.server.to(roomId).emit(ClientEvents.ROOM_TIMER, { timeLeft });
  }
}
```

---

## 5. 입력 검증

### 5.1 DTO 기반 검증

```tsx
export class UserJoinDto {
  @IsString()
  @IsNotEmpty()
  @MaxLength(20)
  nickname!: string;

  @IsString()
  @IsNotEmpty()
  @IsUUID()
  roomId!: string;
}
```

### 5.2 예외 필터

```tsx
@Catch()
export class WebsocketExceptionFilter implements ExceptionFilter {
  catch(exception: unknown, host: ArgumentsHost) {
    const client = host.switchToWs().getClient<Socket>();

    const message =
      exception instanceof WebsocketException
        ? exception.message
        : "Internal server error";

    client.emit(ClientEvents.ERROR, { message });
  }
}
```

---

## 6. 구현 분석

### 6.1 현재 구현 상황

| 항목           | 구현                      |
| -------------- | ------------------------- |
| 이벤트 네이밍  | `리소스:액션` 형태로 통일 |
| 타입 안전성    | DTO + class-validator     |
| 관심사 분리    | 도메인별 Gateway 분리     |
| Room 활용      | 게임방 단위 격리          |
| 연결 해제 처리 | 자동 상태 정리            |
| 에러 추적      | Sentry 연동               |

### 6.2 개선 가능한 점

**타입 공유 문제**

현재 클라이언트와 서버에서 이벤트 상수를 별도로 정의합니다. 공유 패키지로 분리하는 방안이 검토 중입니다. 이 경우 밸리데이션 툴로 zod를 사용할 계획입니다.

```
packages/
└── shared/
    └── socket-events.ts
```

**재연결 시 상태 복구**

현재는 연결이 끊기면 게임에서 이탈합니다. 재연결 시 세션을 복구하는 로직이 없습니다.

---

## 7. 정리

### 아키텍처 요약

```mermaid
graph TB
    subgraph Client
        C1[useGameSocket Hook]
        C2[Zustand Store]
        C3[React Components]
    end

    subgraph Server
        S1[GameGateway]
        S2[PlayGateway]
        S3[TimerGateway]
        S4[Services]
    end

    C1 <-->|Socket.IO| S1
    C1 <-->|Socket.IO| S2
    C1 <-->|Socket.IO| S3

    C1 --> C2
    C2 --> C3

    S1 --> S4
    S2 --> S4
    S3 --> S4
```

### 핵심 패턴

1. **싱글톤 소켓**: 애플리케이션 전체에서 하나의 연결
2. **이벤트 방향 분리**: ServerEvents / ClientEvents
3. **Gateway 도메인 분리**: 관심사별 파일 분리
4. **Room 기반 격리**: 게임방 단위 브로드캐스트
5. **Cleanup**: useEffect에서 리스너 해제

---

## 참고 자료

- [NestJS WebSockets 문서](https://docs.nestjs.com/websockets/gateways)
- [Socket.IO Rooms](https://socket.io/docs/v4/rooms/)
- [class-validator](https://github.com/typestack/class-validator)
