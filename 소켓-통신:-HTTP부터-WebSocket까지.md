# 소켓 통신의 이해: HTTP에서 WebSocket으로의 진화

> 🎯 **이 글에서 다루는 내용**
>
> - HTTP 프로토콜의 한계와 실시간 통신의 필요성
> - WebSocket 프로토콜의 동작 원리
> - Socket.IO 라이브러리의 역할과 내부 구조

---

## 들어가며

웹 개발을 하다 보면 "실시간"이라는 요구사항을 자주 만나게 됩니다. 채팅 애플리케이션, 실시간 알림, 협업 도구, 온라인 게임... 이 모든 것들은 서버에서 발생한 이벤트를 **즉시** 클라이언트에 전달해야 합니다.

그런데 웹의 기반인 HTTP 프로토콜은 이런 요구사항에 적합하지 않습니다. 왜 그럴까요? 그리고 이 문제를 어떻게 해결할 수 있을까요?

이 글에서는 HTTP의 구조적 한계를 이해하고, WebSocket이 어떻게 이를 해결하는지, 그리고 Socket.IO가 WebSocket 위에 어떤 가치를 더하는지 살펴보겠습니다.

---

## 1. HTTP 프로토콜의 구조적 한계

### 1.1 요청-응답 모델

HTTP는 **클라이언트 주도 프로토콜**입니다. 통신은 항상 클라이언트의 요청(Request)으로 시작하고, 서버의 응답(Response)으로 끝납니다.

```mermaid
sequenceDiagram
    participant C as 클라이언트
    participant S as 서버

    C->>S: GET /api/messages
    S-->>C: 200 OK (messages)
    Note over C,S: 연결 종료
```

이 모델의 핵심적인 특징은 **서버가 먼저 클라이언트에게 데이터를 보낼 수 없다**는 것입니다. 새로운 메시지가 도착하더라도, 서버는 클라이언트가 다시 요청할 때까지 기다릴 수밖에 없습니다.

### 1.2 초기 해결 시도들

#### 폴링 (Polling)

가장 단순한 접근법은 클라이언트가 주기적으로 서버에 새 데이터가 있는지 확인하는 것입니다.

```javascript
setInterval(async () => {
  const response = await fetch("/api/messages");
  const newMessages = await response.json();
  if (newMessages.length > 0) {
    updateUI(newMessages);
  }
}, 1000);
```

이 방식은 구현이 간단하지만, 심각한 비효율을 야기합니다. 새 메시지가 없어도 매초 HTTP 요청이 발생하고, 각 요청마다 TCP 핸드셰이크와 HTTP 헤더 전송이 반복됩니다.

#### 롱 폴링 (Long Polling)

롱 폴링은 폴링의 개선된 형태입니다. 서버가 새 데이터가 있을 때까지 응답을 **지연**시킵니다.

```javascript
async function subscribe() {
  const response = await fetch("/api/messages/subscribe");
  const message = await response.json();
  handleMessage(message);
  subscribe(); // 재연결
}
```

새 데이터가 발생할 때만 응답이 오므로 불필요한 요청이 줄어듭니다. 하지만 여전히 각 메시지마다 새로운 HTTP 연결이 필요하고, 헤더 오버헤드가 존재합니다.

---

## 2. WebSocket: 진정한 양방향 통신

### 2.1 WebSocket의 탄생

WebSocket은 2011년 RFC 6455로 표준화된 프로토콜입니다. HTTP의 한계를 근본적으로 해결하기 위해 설계되었습니다.

핵심 차이점은 **하나의 TCP 연결**을 유지하면서 **양방향 통신**이 가능하다는 것입니다. 연결이 수립되면, 클라이언트와 서버 모두 언제든 상대방에게 메시지를 보낼 수 있습니다.

```mermaid
sequenceDiagram
    participant C as 클라이언트
    participant S as 서버

    C->>S: HTTP Upgrade 요청
    S-->>C: 101 Switching Protocols
    Note over C,S: WebSocket 연결 수립

    C->>S: 메시지
    S->>C: 메시지
    S->>C: 서버가 먼저 보내기 가능!
    C->>S: 메시지

    Note over C,S: 연결 유지
```

### 2.2 핸드셰이크 과정

WebSocket 연결은 HTTP 요청으로 시작합니다. 이를 **업그레이드 핸드셰이크**라고 합니다.

**클라이언트 요청:**

```http
GET /chat HTTP/1.1
Host: server.example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
```

`Upgrade: websocket` 헤더가 이 요청이 WebSocket 연결로 업그레이드되기를 원한다는 것을 나타냅니다.

**서버 응답:**

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

101 상태 코드는 프로토콜 전환이 성공했음을 의미합니다. 이 시점부터 동일한 TCP 연결에서 WebSocket 프레임으로 데이터가 교환됩니다.

### 2.3 HTTP와의 비교

| 특성          | HTTP/1.1                               | WebSocket         |
| ------------- | -------------------------------------- | ----------------- |
| 통신 방향     | 단방향 (요청→응답)                     | 양방향            |
| 연결 수명     | 요청마다 새로 (Keep-Alive로 일부 개선) | 장기 유지         |
| 헤더 오버헤드 | 매 요청마다 전체 헤더                  | 초기 핸드셰이크만 |
| 서버 푸시     | 불가능                                 | 가능              |
| 지연시간      | 높음                                   | 낮음              |

### 2.4 브라우저 API

```javascript
const socket = new WebSocket("ws://localhost:3000");

socket.onopen = () => {
  console.log("연결 수립");
  socket.send("Hello, Server!");
};

socket.onmessage = (event) => {
  console.log("수신:", event.data);
};

socket.onclose = (event) => {
  console.log("연결 종료:", event.code, event.reason);
};

socket.onerror = (error) => {
  console.error("오류 발생:", error);
};
```

API는 단순하지만, 프로덕션 환경에서 사용하려면 직접 구현해야 할 것들이 많습니다:

- 재연결 로직
- 하트비트 (연결 상태 확인)
- 메시지 버퍼링
- 브라우저 호환성

---

## 3. Socket.IO: 실전을 위한 추상화

### 3.1 Socket.IO의 위치

Socket.IO는 WebSocket을 기반으로 하지만, 단순한 래퍼(wrapper)가 아닙니다. 공식 문서에서는 이렇게 정의합니다:

> Socket.IO is a library that enables low-latency, bidirectional and event-based communication between a client and a server.

Socket.IO는 실시간 통신에 필요한 **인프라 수준의 기능들**을 제공합니다.

### 3.2 Socket.IO ≠ WebSocket

중요한 점은 Socket.IO가 WebSocket과 **호환되지 않는다**는 것입니다.

```javascript
// ❌ 동작하지 않음
const socket = io("ws://echo.websocket.org");
```

Socket.IO는 자체 프로토콜을 사용하며, 각 패킷에 메타데이터를 추가합니다. 따라서:

- Socket.IO 클라이언트는 Socket.IO 서버에만 연결 가능
- 순수 WebSocket 서버와는 통신 불가

### 3.3 아키텍처: Engine.IO와 Socket.IO

Socket.IO는 두 개의 레이어로 구성됩니다:

```
┌─────────────────────────────────────┐
│             Socket.IO               │
│  - 이벤트 기반 API                   │
│  - Namespace / Room                 │
│  - Acknowledgement                  │
└─────────────────────────────────────┘
                 ▼
┌─────────────────────────────────────┐
│             Engine.IO               │
│  - Transport 관리                    │
│  - 핸드셰이크                        │
│  - 하트비트 / 연결 감지              │
│  - 업그레이드 메커니즘               │
└─────────────────────────────────────┘
```

**Engine.IO**가 저수준 연결을 담당하고, **Socket.IO**가 고수준 기능을 제공합니다.

### 3.4 핵심 기능들

#### Transport Fallback

Socket.IO는 WebSocket을 기본으로 사용하되, 불가능한 환경에서는 HTTP Long-Polling으로 폴백합니다.

```mermaid
graph TD
    A[연결 시작] --> B{WebSocket 가능?}
    B -->|Yes| C[WebSocket 사용]
    B -->|No| D[HTTP Long-Polling]
    D --> E{업그레이드 시도}
    E -->|성공| C
    E -->|실패| D
```

이 기능은 기업 프록시, 방화벽 등으로 WebSocket이 차단된 환경에서도 통신을 가능하게 합니다.

#### 자동 재연결

연결이 끊기면 Socket.IO가 자동으로 재연결을 시도합니다. 시도 간격은 **지수 백오프(exponential backoff)**를 사용하여 서버에 과부하를 주지 않습니다.

```javascript
// 재연결 설정 커스터마이징
const socket = io({
  reconnection: true,
  reconnectionAttempts: 5,
  reconnectionDelay: 1000,
  reconnectionDelayMax: 5000,
});
```

#### 하트비트 메커니즘

서버와 클라이언트 간 연결 상태를 주기적으로 확인합니다.

```
Server                          Client
   │                               │
   │───── ping ──────────────────▶│
   │                               │
   │◀───── pong ──────────────────│
   │                               │
   │   (pingInterval: 25초)        │
   │   (pingTimeout: 20초)         │
```

`pingTimeout` 내에 응답이 없으면 연결이 끊긴 것으로 간주합니다.

#### 이벤트 기반 통신

순수 WebSocket은 `send()`와 `onmessage`만 제공합니다. 메시지 타입을 구분하려면 직접 파싱해야 합니다.

```javascript
// WebSocket: 수동 타입 처리
socket.send(JSON.stringify({ type: "chat", data: { message: "Hello" } }));
socket.onmessage = (e) => {
  const { type, data } = JSON.parse(e.data);
  if (type === "chat") handleChat(data);
};
```

Socket.IO는 **이벤트 이름**으로 메시지를 구분합니다:

```javascript
// Socket.IO: 이벤트 기반
socket.emit("chat", { message: "Hello" });
socket.on("chat", (data) => handleChat(data));
```

#### Acknowledgement

HTTP처럼 요청에 대한 응답을 받을 수 있습니다:

```javascript
// 클라이언트
socket.emit("createRoom", { name: "Game" }, (response) => {
  console.log("방 생성됨:", response.roomId);
});

// 서버
socket.on("createRoom", (data, callback) => {
  const room = createRoom(data);
  callback({ roomId: room.id });
});
```

#### Room

소켓들을 그룹화하여 특정 그룹에만 메시지를 보낼 수 있습니다:

```javascript
// 서버
socket.join("room-123");
io.to("room-123").emit("message", "Hello, room!");
```

이 기능은 채팅방, 게임 로비 등 그룹 단위 통신에 필수적입니다.

---

## 4. 연결 과정 상세 분석

### 4.1 전체 흐름

```mermaid
sequenceDiagram
    participant C as 클라이언트
    participant S as 서버

    Note over C,S: 1. Engine.IO 핸드셰이크
    C->>S: GET /socket.io/?transport=polling
    S-->>C: 200 OK {sid, upgrades, pingInterval, pingTimeout}

    Note over C,S: 2. Socket.IO 핸드셰이크
    C->>S: 40 (CONNECT 패킷)
    S-->>C: 40{sid}

    Note over C,S: 3. WebSocket 업그레이드 (선택적)
    C->>S: GET /socket.io/?transport=websocket&sid=...
    S-->>C: 101 Switching Protocols

    Note over C,S: 4. 양방향 통신
    C->>S: 42["event_name", data]
    S->>C: 42["event_name", data]
```

### 4.2 Engine.IO 핸드셰이크 응답

```json
{
  "sid": "FSDjX-WRwSA4zTZMALqx",
  "upgrades": ["websocket"],
  "pingInterval": 25000,
  "pingTimeout": 20000,
  "maxPayload": 1000000
}
```

- `sid`: 세션 ID
- `upgrades`: 사용 가능한 상위 Transport
- `pingInterval`: 하트비트 간격 (ms)
- `pingTimeout`: 응답 대기 시간 (ms)

### 4.3 패킷 구조

Socket.IO 패킷은 다음 형식을 따릅니다:

```
<Engine.IO 패킷 타입><Socket.IO 패킷 타입>[데이터]

예: 42["chat", {"message": "Hello"}]
     │ │  └─ JSON 인코딩된 [이벤트명, 데이터]
     │ └─ Socket.IO: EVENT (2)
     └─ Engine.IO: MESSAGE (4)
```

---

## 5. 정리

### 프로토콜 진화 요약

```
HTTP Polling → HTTP Long-Polling → WebSocket → Socket.IO
     │              │                  │           │
  비효율적        개선됨           양방향       실전 기능
```

### 핵심 개념

| 개념      | 설명                                      |
| --------- | ----------------------------------------- |
| HTTP 한계 | 서버가 먼저 데이터를 보낼 수 없음         |
| WebSocket | 단일 TCP 연결에서 양방향 통신             |
| Socket.IO | WebSocket + 폴백 + 재연결 + 이벤트 + Room |
| Engine.IO | Socket.IO의 저수준 Transport 레이어       |

### 선택 가이드

- **순수 WebSocket**: 최소한의 오버헤드가 필요하고, 모든 기능을 직접 구현할 준비가 된 경우
- **Socket.IO**: 재연결, 폴백, Room 등 실전 기능이 필요한 경우
- **SSE (Server-Sent Events)**: 서버→클라이언트 단방향 스트림만 필요한 경우

---

## 참고 자료

- [Socket.IO 공식 문서](https://socket.io/docs/v4/)
- [RFC 6455 - The WebSocket Protocol](https://datatracker.ietf.org/doc/html/rfc6455)
- [MDN - WebSocket API](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API)
- [Engine.IO Protocol](https://socket.io/docs/v4/engine-io-protocol/)
