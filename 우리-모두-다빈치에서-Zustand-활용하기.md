> 이 글에서 다루는 내용
> 
> - 실제 게임 프로젝트의 상태 관리 구조 분석
> - 잘 구현된 패턴과 그 이유
> - 개선이 필요한 부분과 해결 방안

---

## 들어가며

저희 팀은 **실시간 드로잉 게임**을 개발하면서 Zustand를 도입했습니다. 플레이어들이 제시 그림을 보고 그림을 그리면, 실시간으로 유사도를 계산하고 순위를 업데이트하는 게임입니다.

이 글에서는 프로젝트를 개발하며 작성한 코드를 분석하면서, Zustand를 **"제대로"** 사용하고 있는지 점검해보겠습니다. 

잘한 부분은 왜 좋은지, 개선이 필요한 부분은 어떻게 고칠 수 있는지 함께 살펴봅시다.

---

## 1. 프로젝트 상태 관리 개요

### 1.1 게임의 상태 흐름

우리 게임은 다음과 같은 페이즈를 거칩니다:

```mermaid
graph LR
    W[WAITING<br/>대기실] --> P[PROMPT<br/>제시어 확인]
    P --> D[DRAWING<br/>그리기]
    D --> RE[ROUND_END<br/>라운드 결과]
    RE --> |다음 라운드| P
    RE --> |마지막 라운드| GE[GAME_END<br/>최종 결과]
    GE --> |재시작| W

```

각 페이즈마다 다른 데이터가 필요합니다:

- **WAITING**: 참가자 목록, 방 설정
- **DRAWING**: 타이머, 실시간 순위
- **ROUND_END/GAME_END**: 결과 데이터

### 1.2 스토어 구조

모든 게임 상태는 하나의 스토어에서 관리됩니다:

```
entities/gameRoom/model/
├── gameStore.ts    ← 중앙 스토어
└── types.ts        ← 타입 정의
```

이것은 Zustand 공식 문서에서 권장하는 **"Single Store"** 패턴을 따른 것입니다.

---

## 2. 스토어 구조 분석

### 2.1 전체 상태 구조

```tsx
interface GameState extends GameRoom {
  // 🔌 소켓 연결 상태
  isConnected: boolean;

  // ⏱️ 실시간 데이터 (자주 변함)
  timer: number;
  liveRankings: RankingEntry[];
  promptStrokes: Stroke[];

  // 📊 결과 데이터 (페이즈 종료 시 설정)
  roundResults: RoundResult[];
  finalResults: FinalResult[];
  highlight: Highlight | null;

  // 🎬 Actions
  setConnected: (isConnected: boolean) => void;
  updateRoom: (room: Partial<GameRoom>) => void;
  setTimer: (timer: number) => void;
  // ... 기타 액션들
  reset: () => void;
}

```

하나의 스토어에 상태를 **용도별로 그룹화해놓은** 설계입니다.

하지만 12개의 상태 필드와 9개의 액션이 하나의 파일에 있어, 규모가 커질수록 관리가 어려워질 수 있습니다.

---

### 2.2 초기 상태 분리 ✅

```tsx
const initialState = {
  isConnected: false,
  roomId: "",
  players: [],
  phase: "WAITING" as Phase,
  currentRound: 1,
  settings: {
    drawingTime: 90,
    totalRounds: 5,
    maxPlayer: 8,
  },
  timer: 0,
  liveRankings: [],
  promptStrokes: [],
  roundResults: [],
  finalResults: [],
  highlight: null,
};

```

**왜 좋은가?**

초기 상태를 별도 객체로 분리하면:

1. `reset()` 액션을 간단하게 구현할 수 있습니다:
    
    ```tsx
    reset: () => set(initialState),
    
    ```
    
2. 테스트에서 초기 상태를 쉽게 가져올 수 있습니다
3. 상태 구조를 한눈에 파악할 수 있습니다

---

## 3. 잘 구현된 패턴들

### 3.1 Selector 패턴 ✅

```tsx
// gameStore.ts에 정의된 재사용 가능한 selector
export const selectPlayers = (state: GameState) => state.players;
export const selectSettings = (state: GameState) => state.settings;
export const selectPhase = (state: GameState) => state.phase;
export const selectLiveRankings = (state: GameState) => state.liveRankings;
export const selectTimer = (state: GameState) => state.timer;

```

**왜 중요한가?**

Selector를 미리 정의해두면:

```tsx
// 컴포넌트에서 사용
const phase = useGameStore(selectPhase); // 👍 재사용 가능

// vs 인라인 selector (매 렌더마다 새 함수 생성)
const phase = useGameStore((state) => state.phase); // 🤔 성능 이슈 가능성

```

### 3.2 DevTools 미들웨어 ✅

```tsx
export const useGameStore = create<GameState>()(
  devtools(
    (set) => ({
      /* ... */
    }),
    { name: "Game Store" }
  )
);
```

개발 중에 Redux DevTools를 열면:

- 모든 상태 변경 히스토리 확인
- 시간여행 디버깅 (이전 상태로 되돌아가기)
- 상태 구조 시각화

**실제 디버깅 상황:**

> "왜 타이머가 갑자기 0이 됐지?"
→ DevTools에서 setTimer 액션 히스토리를 확인
→ 소켓에서 어떤 이벤트가 왔는지 추적 가능
> 

### 3.3 커스텀 훅으로 도메인 로직 캡슐화 ✅

```tsx
// Helper: 현재 플레이어 찾기 (소켓 ID 기반)
export const useCurrentPlayer = (): Player | null => {
  const players = useGameStore(selectPlayers);
  const isConnected = useGameStore((state) => state.isConnected);

  if (!isConnected) return null;

  const socket = getSocket();
  const mySocketId = socket?.connected && socket.id ? socket.id : undefined;

  if (!mySocketId) return null;

  return players.find((p) => p.socketId === mySocketId) || null;
};

// Helper: 호스트 여부 확인
export const useIsHost = (): boolean => {
  const currentPlayer = useCurrentPlayer();
  return currentPlayer?.isHost ?? false;
};

```

```tsx
// 컴포넌트에서 깔끔하게 사용
const isHost = useIsHost();

if (isHost) {
  return <StartGameButton />;
}
```

### 3.4 React 외부에서 상태 접근 ✅

소켓 이벤트 핸들러에서:

```tsx
socket.on(CLIENT_EVENTS.ROOM_METADATA, (data: GameRoom) => {
  // 🎯 React 컴포넌트 외부에서도 상태 접근 가능!
  const currentPhase = useGameStore.getState().phase;

  if (currentPhase === "GAME_END" && data.phase === "WAITING") {
    useGameStore.setState({
      liveRankings: [],
      roundResults: [],
      // ...
    });
  }

  updateRoom({
    /* ... */
  });
});

```

`getState()`와 `setState()`를 활용하면 콜백 함수 내에서도 최신 상태에 접근하고 업데이트할 수 있습니다.

이것은 Zustand의 큰 장점 중 하나입니다.

---

## 4. 개선이 필요한 부분

### 4.1 액션 개별 구독 문제 ⚠️

**현재 코드 (useGameSocket.ts):**

소켓을 호출하는 코드에서 주스탠드 스토어에 등록된 상태들을 개별 구독하고 있는 상황입니다.

```tsx
const setConnected = useGameStore((state) => state.setConnected);
const updateRoom = useGameStore((state) => state.updateRoom);
const setTimer = useGameStore((state) => state.setTimer);
const setLiveRankings = useGameStore((state) => state.setLiveRankings);
const setRoundResults = useGameStore((state) => state.setRoundResults);
const setFinalResults = useGameStore((state) => state.setFinalResults);
const setHighlight = useGameStore((state) => state.setHighlight);
const setPromptStrokes = useGameStore((state) => state.setPromptStrokes);
const reset = useGameStore((state) => state.reset);
```

**문제점:**

9개의 `useGameStore()` 호출 = 9개의 개별 구독입니다.

액션 함수들은 스토어 생성 시 한 번 정의되면 변경되지 않습니다. 그런데 매번 `useGameStore()`로 가져오는 것은 불필요한 오버헤드입니다.

**해결 방법:**

```tsx
// ✅ 액션은 getState()로 한 번만 가져오기
useEffect(() => {
  const {
    setConnected,
    updateRoom,
    setTimer,
    setLiveRankings,
    setRoundResults,
    setFinalResults,
    setHighlight,
    setPromptStrokes,
    reset,
  } = useGameStore.getState();

  const socket = getSocket();

  socket.on("connect", () => {
    setConnected(true);
    // ...
  });

  // ... 나머지 이벤트 핸들러
}, [roomId, nickname, navigate]);

```

**왜 안전한가?**

액션 함수들의 참조는 스토어가 존재하는 한 변하지 않습니다. 

`getState()`로 가져와도 항상 같은 함수를 가리키기 떄문입니다. 

### 4.2 Selector 불일관성 ⚠️

**문제 상황:**

어떤 컴포넌트는 사전 정의된 selector를 사용하고:

```tsx
const phase = useGameStore(selectPhase); // ✅
```

다른 컴포넌트는 인라인 selector를 사용합니다:

```tsx
const roomId = useGameStore((state) => state.roomId); // 🤔
```

**해결 방법:**

자주 사용되는 상태에 대해 selector를 미리 정의해서 사용합니다:

```tsx
// gameStore.ts에 추가
export const selectRoomId = (state: GameState) => state.roomId;
export const selectCurrentRound = (state: GameState) => state.currentRound;
export const selectPromptStrokes = (state: GameState) => state.promptStrokes;
export const selectRoundResults = (state: GameState) => state.roundResults;
export const selectFinalResults = (state: GameState) => state.finalResults;
export const selectHighlight = (state: GameState) => state.highlight;

```

### 4.3 다중 상태 구독 시 객체 반환 ⚠️

**GameEnd.tsx:**

```tsx
const finalResults = useGameStore((state) => state.finalResults);
const settings = useGameStore((state) => state.settings);
const highlight = useGameStore((state) => state.highlight);
const roomId = useGameStore((state) => state.roomId);
const timer = useGameStore((state) => state.timer);
```

5개의 개별 구독은 비효율적입니다. 하지만 단순히 객체로 묶으면 문제가 생깁니다:

```tsx
// ❌ 잘못된 해결책
const { finalResults, settings, highlight, roomId, timer } = useGameStore(
  (state) => ({
    finalResults: state.finalResults,
    settings: state.settings,
    highlight: state.highlight,
    roomId: state.roomId,
    timer: state.timer,
  })
);
// 문제: 매 렌더마다 새 객체 생성 → 항상 리렌더링!
```

**올바른 해결책:**

```tsx
import { useShallow } from "zustand/react/shallow";

const { finalResults, settings, highlight, roomId, timer } = useGameStore(
  useShallow((state) => ({
    finalResults: state.finalResults,
    settings: state.settings,
    highlight: state.highlight,
    roomId: state.roomId,
    timer: state.timer,
  }))
);
```

`useShallow`는 객체의 각 프로퍼티를 얕게 비교하여, 실제로 변경된 경우에만 리렌더링을 발생시키는 훅입니다

---

## 5. 확장성을 고려한다면

### 5.1 현재 구조의 한계

스토어가 커지면:

- 한 파일에서 모든 상태를 관리하기 어려울 가능성이 올라감
- 관심사 분리가 안 됨
- 팀원 간 충돌 가능성 존재

### 5.2 Slices 패턴 도입

Zustand 공식 문서에서 권장하는 패턴인 Slices 패턴 예시:

```
entities/gameRoom/model/
├── slices/
│   ├── connectionSlice.ts    # isConnected
│   ├── roomSlice.ts          # roomId, players, settings
│   ├── gameFlowSlice.ts      # phase, currentRound, timer
│   └── rankingSlice.ts       # liveRankings, results
├── gameStore.ts              # 슬라이스 결합
└── types.ts
```

**슬라이스 예시:**

```tsx
// slices/gameFlowSlice.ts
import type { StateCreator } from "zustand";

export interface GameFlowSlice {
  phase: Phase;
  currentRound: number;
  timer: number;
  setPhase: (phase: Phase) => void;
  setCurrentRound: (round: number) => void;
  setTimer: (timer: number) => void;
}

export const createGameFlowSlice: StateCreator<GameFlowSlice> = (set) => ({
  phase: "WAITING",
  currentRound: 1,
  timer: 0,
  setPhase: (phase) => set({ phase }),
  setCurrentRound: (currentRound) => set({ currentRound }),
  setTimer: (timer) => set({ timer }),
});

```

**슬라이스 결합:**

```tsx
// gameStore.ts
import { create } from "zustand";
import { devtools } from "zustand/middleware";
import { createConnectionSlice } from "./slices/connectionSlice";
import { createGameFlowSlice } from "./slices/gameFlowSlice";
import { createRankingSlice } from "./slices/rankingSlice";

type GameState = ConnectionSlice & GameFlowSlice & RankingSlice;

export const useGameStore = create<GameState>()(
  devtools(
    (...a) => ({
      ...createConnectionSlice(...a),
      ...createGameFlowSlice(...a),
      ...createRankingSlice(...a),
    }),
    { name: "Game Store" }
  )
);

```

**장점:**

- 각 슬라이스를 독립적으로 테스트 가능
- 관심사 분리
- 팀원 간 파일 충돌 감소

---

## 다음 글에서는...

성능 최적화에 대해 더 깊이 다뤄보겠습니다:

- 리렌더링이 발생하는 정확한 조건
- `useShallow` 내부 동작 원리
- 고빈도 업데이트 상태(타이머) 최적화 전략