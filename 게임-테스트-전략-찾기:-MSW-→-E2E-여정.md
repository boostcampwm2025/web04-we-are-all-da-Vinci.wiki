## 🎮 문제 상황

실시간 게임 로직을 어떻게 테스트할 것인가?

우리 게임은 Socket.IO 기반으로 실시간 통신을 합니다. 게임 진행 과정, 이벤트 처리, 에러 상황 등을 테스트하려면 소켓 통신을 모킹해야 하는데, 어떤 방법이 가장 효율적일까 고민이 시작됐습니다.

<br />

## 💭 초기 생각: "MSW 필요 없지 않나?"

처음에는 MSW를 도입할 필요가 없다고 생각했습니다.

**이유는 명확했습니다:**
- 백엔드 서버가 이미 완성되어 있고, WebSocket을 통해 직접 테스트 가능
- UI에서 확인할 수 있는 부분이 많지 않아, Zustand 상태만으로 충분
- MSW를 도입하면 테스트용 stub/응답 코드 작성이라는 추가 오버헤드 발생

그냥 실제 서버로 E2E 테스트를 진행하면 되겠다고 생각했습니다.

<br />

## 🔄 생각이 바뀐 계기

조금 더 찾아보고 고민하다 보니, MSW의 장점이 눈에 들어오기 시작했습니다.

**MSW를 잘 활용하면:**
- 단순 UI 검증뿐만 아니라 다양한 이벤트 시나리오, 에러 응답, 비정상 상황까지 테스트 가능
- Storybook + Jest 환경에서도 실제 서버 없이 E2E 비슷한 흐름을 재현할 수 있음
- 더미 데이터를 만들거나 API를 직접 모킹하는 비용을 줄일 수 있음
- 반복 가능한 테스트 시나리오 작성이 쉬워지고, 유지보수성도 높아짐

특히 카카오엔터테인먼트의 [MSW 활용 사례](https://tech.kakaoent.com/front-end/2022/220825-msw-integration-testing/)를 보고 확신이 생겼습니다. "이거다!" 싶었죠.

<br />

## 🛠️ MSW + Socket.IO 시도

MSW v2부터는 WebSocket을 지원하기 시작했습니다. 우리 게임 서비스에 정말 좋은 mock이 될 것 같았습니다.

공식 문서도 있고, [socket.io-binding](https://github.com/mswjs/socket.io-binding) 오픈소스도 있어서 "이거 기반으로 코드 짜면 되겠다!" 하고 AI에게 물어보면서 작업을 시작했습니다.
```typescript
// MSW + Socket.IO binding 시도
import { setupServer } from 'msw/node'
import { Server } from 'socket.io'
import { toSocketIo } from '@mswjs/socket.io-binding'

// 설정 코드 작성...
```

앗 근데 안 돌아가네… 🤔

<br />

## 😱 치명적인 발견: Rooms 미지원

뭐가 문제인지 찾다가 오픈소스 레포까지 들어갔습니다.

그런데...

> **Limitations**  
> Some features may be missing like rooms...

**우리 백엔드에서 애용 중인 Rooms 기능이 없었습니다.**

우리 서버는 다음과 같은 기능을 사용하고 있었습니다:
- Rooms 기반 broadcast (`client.join(room)`, `server.to(room).emit(...)`)
- 서비스 호출과 ack callback이 섞인 복잡한 구조

MSW의 socket.io-binding은 단순 `on`/`emit` 수준에서만 흉내낼 수 있었습니다. 우리처럼 Rooms, broadcast, 복잡한 이벤트가 섞인 구조는 1:1 재현이 불가능했습니다.

결국 MSW는 다시 버렸습니다. 😢

**오늘의 교훈: AI보다 공식문서를 먼저 읽자**

<br />

## 🔍 다른 방법 찾기

GPT가 `socket.io-mock`을 추천했지만, 레포에 들어가보니 이미 버려진 프로젝트였습니다.

이유는 더 빠른 Socket 라이브러리가 등장했고, 클라이언트에서는 WebSocket을 직접 사용하는 추세라고 하더군요.

**결론:**
- MSW는 REST API에서만 사용하기로 결정
- Socket.IO는 실제 서버를 활용한 E2E 테스트로 진행

<br />

## ✅ 최종 테스트 전략

### 1. Zustand 상태 테스트
Mock을 활용해 상태 로직 단위 테스트

### 2. Storybook Play 기능
컴포넌트 인터랙션 및 UI 통합 테스트

### 3. E2E 테스트
실제 Socket.IO 서버와 연결하여 게임 플로우 전체 테스트

<br />

## 📝 배운 점

처음에는 "MSW 필요 없다" → "MSW 써야겠다" → "MSW 못 쓴다" → "E2E가 답이다"라는 긴 여정을 거쳤습니다.

**핵심 교훈:**
- WebSocket ≠ Socket.IO (기술 스택을 정확히 파악하자)
- 도구 도입 전 공식 문서의 Limitations를 먼저 확인하자
- AI 답변도 좋지만, 최종 검증은 공식 문서로

결국 우리 프로젝트에 맞는 현실적인 테스트 전략을 찾았고, E2E 테스트로 게임 플로우를 안정적으로 검증할 수 있게 됐습니다.