> **이 글에서 다루는 내용**
> - 리렌더링이 발생하는 정확한 조건
> - `useShallow`의 내부 동작 원리
> - 실시간 게임에서의 최적화 전략
> - 실제 코드 개선 예시

---

## 들어가며

Zustand는 "필요한 상태가 변경될 때만 컴포넌트가 리렌더링된다"고 말합니다. 하지만 직접 사용해보면서 느낀 점은 필요한 상태가 변경될 때만 리렌더링되게 신경을 써줘야한다는 것입니다. 

특히 우리처럼 **실시간 멀티플레이어 게임**을 만든다면, 타이머가 매초 업데이트되고, 플레이어 점수가 실시간으로 변경됩니다. 최적화를 신경 쓰지 않으면 불필요한 리렌더링이 증가할 수 있습니다.

이 글에서는 Zustand의 리렌더링 메커니즘을 이해하고, 실제 프로젝트에 적용할 수 있는 최적화 기법을 알아보겠습니다.

---

## 1. 리렌더링은 언제 발생하는가?

### 1.1 기본 규칙: 참조 동등성 비교

Zustand는 내부적으로 `Object.is()`를 사용해 이전 상태와 새 상태를 비교합니다.

```javascript
Object.is(1, 1); // true  → 리렌더링 안 함
Object.is("a", "a"); // true  → 리렌더링 안 함
Object.is(true, true); // true  → 리렌더링 안 함

Object.is({}, {}); // false → 리렌더링!
Object.is([], []); // false → 리렌더링!
```

**핵심**: 원시값(숫자, 문자열, 불리언)은 값이 같으면 리렌더링 안 함. 객체/배열은 참조가 다르면 리렌더링!

### 1.2 실제 예시로 이해하기

```typescript
const useStore = create((set) => ({
  count: 0,
  user: { name: "Kim" },
  increment: () => set((state) => ({ count: state.count + 1 })),
}));
```

**시나리오 1: 원시값 구독**

```typescript
const count = useStore((state) => state.count);
// count가 0 → 1로 변경되면 리렌더링 ✅
// user가 변경되어도 count 컴포넌트는 리렌더링 안 함 ✅
```

**시나리오 2: 객체를 새로 생성하는 selector**

```typescript
const data = useStore((state) => ({
  count: state.count,
  name: state.user.name,
}));
// 😱 count가 변경되든 user가 변경되든 상관없이
// 매 렌더마다 새 객체가 생성되므로 항상 리렌더링!
```

### 1.3 리렌더링 발생 조건 정리

| selector 반환값                        | 변경 시 리렌더링 조건                           |
| -------------------------------------- | ----------------------------------------------- |
| 원시값 (`number`, `string`, `boolean`) | 값이 다를 때                                    |
| 객체/배열                              | 참조가 다를 때 (항상 새로 만들면 항상 리렌더링) |
| 함수                                   | 참조가 다를 때                                  |

---

## 2. useShallow

### 2.1 문제 상황

게임 종료 화면에서 여러 상태가 필요합니다:

```typescript
// GameEnd.tsx
const finalResults = useGameStore((state) => state.finalResults);
const settings = useGameStore((state) => state.settings);
const highlight = useGameStore((state) => state.highlight);
const roomId = useGameStore((state) => state.roomId);
const timer = useGameStore((state) => state.timer);
```

5번의 `useGameStore()` 호출 = 5개의 개별 구독.

"하나로 합치면 되는 거 아닌가?"

```typescript
// ❌ 잘못된 시도
const { finalResults, settings, highlight, roomId, timer } = useGameStore(
  (state) => ({
    finalResults: state.finalResults,
    settings: state.settings,
    highlight: state.highlight,
    roomId: state.roomId,
    timer: state.timer,
  })
);
```

이렇게 하면 **더 나빠집니다!** 스토어의 어떤 상태가 변경되든, selector가 매번 새 객체를 반환하므로 항상 리렌더링됩니다.

### 2.2 `useShallow`로 해결할 때

```typescript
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

### 2.3 `useShallow` 내부 동작

`useShallow`는 **얕은 비교(Shallow Compare)**를 수행합니다:

```typescript
// 간략화된 내부 구현
function shallow(objA, objB) {
  if (Object.is(objA, objB)) return true;

  if (typeof objA !== "object" || typeof objB !== "object") return false;

  const keysA = Object.keys(objA);
  const keysB = Object.keys(objB);

  if (keysA.length !== keysB.length) return false;

  for (const key of keysA) {
    if (!Object.is(objA[key], objB[key])) return false;
  }

  return true;
}
```

**동작 방식:**

1. 첫 번째 렌더: `{ finalResults: [...], settings: {...}, ... }` 저장
2. 상태 변경 후: 새 객체 생성 `{ finalResults: [...], settings: {...}, ... }`
3. 얕은 비교: `finalResults`가 같은가? `settings`가 같은가? ... 모두 같으면 리렌더링 스킵!

### 2.4 언제 `useShallow`를 쓸까?

| 상황                   | 권장 방법                      |
| ---------------------- | ------------------------------ |
| 원시값 1개 구독        | 일반 selector `(s) => s.count` |
| 원시값 여러 개 구독    | `useShallow` 또는 개별 구독    |
| 객체/배열 1개 구독     | 일반 selector                  |
| 객체/배열 여러 개 구독 | `useShallow` 권장              |
| 새 객체/배열 생성      | 반드시 `useShallow`            |

**배열 예시:**

```typescript
// ❌ 매번 새 배열 생성 → 항상 리렌더링
const topThree = useGameStore((state) => state.rankings.slice(0, 3));

// ✅ useShallow로 배열 요소 비교
const topThree = useGameStore(
  useShallow((state) => state.rankings.slice(0, 3))
);
```

---

## 3. 액션 구독의 함정

### 3.1 액션도 상태입니다

Zustand에서 액션(함수)도 스토어의 일부입니다:

```typescript
const useStore = create((set) => ({
  count: 0,
  increment: () => set((s) => ({ count: s.count + 1 })), // 액션
}));
```

```typescript
const increment = useStore((state) => state.increment);
```

이것도 구독입니다! 다만 액션 함수의 참조는 변하지 않으므로 리렌더링을 유발하지는 않습니다.

### 3.2 그래도 비효율적인 이유

**useGameSocket.ts의 현재 코드:**

```typescript
const setConnected = useGameStore((state) => state.setConnected);
const updateRoom = useGameStore((state) => state.updateRoom);
const setTimer = useGameStore((state) => state.setTimer);
// ... 9개의 구독
```

**문제점:**

1. **구독 오버헤드**: 9개의 리스너가 스토어에 등록됨
2. **매 렌더마다 selector 실행**: `(state) => state.setTimer`가 계속 호출됨
3. **메모리 사용**: 9개의 구독 해제 함수가 메모리에 유지됨

### 3.3 해결책: `getState()` 사용

액션 함수는 스토어가 생성될 때 한 번 만들어지고 변하지 않습니다. 따라서 구독할 필요가 없습니다:

```typescript
useEffect(() => {
  // 🎯 구독 없이 액션 가져오기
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
    socket.emit(SERVER_EVENTS.USER_JOIN, { roomId, nickname });
  });

  // ... 나머지 이벤트 핸들러
}, [roomId, nickname, navigate]);
```

**장점:**

- 구독 0개 (리렌더링과 무관)
- 더 가벼운 컴포넌트
- 이벤트 핸들러에서 직접 호출 가능

---

## 4. 고빈도 업데이트 상태 처리

### 4.1 타이머의 도전

저희 게임에서 `timer`는 매초 업데이트됩니다:

```typescript
// 서버에서 매초 이벤트 발생
socket.on(CLIENT_EVENTS.ROOM_TIMER, ({ timeLeft }) => {
  setTimer(timeLeft); // 매초 상태 변경!
});
```

`timer`를 구독하는 모든 컴포넌트가 **매초 리렌더링**됩니다.

### 4.2 현재 timer 구독 현황

```typescript
// Timer.tsx - 필수 ✅
const timer = useGameStore(selectTimer);

// DrawingCanvas.tsx - 자동 제출용 ⚠️
const timer = useGameStore((state) => state.timer);

// GameEnd.tsx - 대기 시간 표시용 ⚠️
const timer = useGameStore((state) => state.timer);
```

`DrawingCanvas`와 `GameEnd`가 매초 리렌더링됩니다.

### 4.3 최적화 전략 1: 로직 분리

`DrawingCanvas`가 `timer`가 필요한 이유는 자동 제출 로직 때문입니다:

```typescript
useEffect(() => {
  if (phase === 'DRAWING' && timer === 0 && hasTimerStartedRef.current) {
    // 자동 제출 로직
    getSocket().emit(SERVER_EVENTS.USER_DRAWING, { ... });
  }
}, [timer, phase, ...]);
```

**해결책: 로직을 별도 컴포넌트로 분리**

```typescript
// AutoSubmitHandler.tsx - UI가 없는 로직 컴포넌트
const AutoSubmitHandler = () => {
  const timer = useGameStore(selectTimer);
  const phase = useGameStore(selectPhase);
  const roomId = useGameStore(selectRoomId);

  useEffect(() => {
    if (phase === 'DRAWING' && timer === 0) {
      // 자동 제출
    }
  }, [timer, phase, roomId]);

  return null;  // UI 없음 → 리렌더링 비용 최소
};

// DrawingCanvas.tsx - timer 구독 제거
const DrawingCanvas = () => {
  // timer 구독 없이도 동작!
  return (
    <>
      <AutoSubmitHandler />
      <canvas ... />
    </>
  );
};
```

### 4.4 최적화 전략 2: 렌더링 범위 최소화

타이머를 구독하는 컴포넌트의 크기를 최소화합니다:

```typescript
// ❌ 전체 컴포넌트가 리렌더링
const BigComponent = () => {
  const timer = useGameStore(selectTimer);
  return (
    <div>
      <Header />
      <Timer value={timer} /> {/* 타이머 */}
      <HeavyCanvas /> {/* 무거운 캔버스도 리렌더링 */}
      <Sidebar />
    </div>
  );
};

// ✅ 타이머만 리렌더링
const SmallTimerComponent = () => {
  const timer = useGameStore(selectTimer);
  return <Timer value={timer} />;
};

const BigComponent = () => {
  return (
    <div>
      <Header />
      <SmallTimerComponent /> {/* 이것만 매초 리렌더링 */}
      <HeavyCanvas /> {/* 리렌더링 안 함 */}
      <Sidebar />
    </div>
  );
};
```

---

## 5. Selector 최적화

### 5.1 인라인 vs 사전 정의

```typescript
// 인라인 selector - 매 렌더마다 새 함수 생성
const timer = useGameStore((state) => state.timer);

// 사전 정의된 selector - 같은 함수 재사용
export const selectTimer = (state: GameState) => state.timer;
const timer = useGameStore(selectTimer);
```

성능 차이는 미미하지만, 사전 정의가 권장되는 이유:

1. **재사용성**: 여러 컴포넌트에서 같은 selector 사용
2. **테스트 용이성**: selector를 별도로 테스트 가능
3. **코드 일관성**: 모든 selector가 한 곳에 모여있음

### 5.2 파생 상태와 `useMemo`

selector에서 계산이 필요한 경우:

```typescript
// ❌ 매 렌더마다 filter 실행
const activeP = useGameStore((state) =>
  state.players.filter((p) => p.isActive)
);

// ✅ useMemo로 메모이제이션
const players = useGameStore(selectPlayers);
const activePlayers = useMemo(
  () => players.filter((p) => p.isActive),
  [players]
);
```

---

## 6. 성능 측정하기

### 6.1 React DevTools Profiler

1. React DevTools 설치
2. Profiler 탭으로 이동
3. Record 버튼 클릭
4. 앱 조작 (타이머 대기, 그림 그리기 등)
5. Record 중지 후 분석

**확인할 것:**

- 어떤 컴포넌트가 자주 렌더링되는가?
- 렌더링 시간이 오래 걸리는 컴포넌트는?
- 불필요한 리렌더링이 있는가?

### 6.2 커스텀 렌더 카운터

개발 중 리렌더링을 추적하고 싶다면:

```typescript
// hooks/useRenderCount.ts
export const useRenderCount = (componentName: string) => {
  const count = useRef(0);
  count.current++;

  useEffect(() => {
    console.log(`🔄 ${componentName}: ${count.current}번 렌더링`);
  });
};

// 사용
const Timer = () => {
  useRenderCount("Timer");
  // ...
};
```

### 6.3 Why Did You Render 라이브러리

더 상세한 분석이 필요하다면:

```bash
npm install @welldone-software/why-did-you-render --save-dev
```

```typescript
// 설정
import React from "react";
import whyDidYouRender from "@welldone-software/why-did-you-render";

whyDidYouRender(React, {
  trackAllPureComponents: true,
});
```

---

## 7. 최적화 체크리스트

### 즉시 적용 가능한 최적화

- [ ] 객체/배열 반환 selector에 `useShallow` 적용
- [ ] 액션 구독을 `getState()`로 교체
- [ ] 인라인 selector를 사전 정의된 selector로 변경
- [ ] 파생 상태에 `useMemo` 적용

### 구조적 최적화

- [ ] 고빈도 상태를 구독하는 컴포넌트 크기 최소화
- [ ] 상태와 UI 로직 분리 (headless 컴포넌트 패턴)
- [ ] 필요한 경우 `React.memo()` 적용

### 측정과 검증

- [ ] React DevTools Profiler로 리렌더링 확인
- [ ] 최적화 전후 비교

---

## 정리

Zustand의 성능 최적화는 결국 **"누가 무엇을 구독하는가"**를 이해하는 것입니다.

1. **원시값**은 값이 같으면 리렌더링 안 함
2. **객체/배열**은 참조가 같아야 리렌더링 안 함
3. **새 객체를 만드는 selector**는 `useShallow` 필수
4. **액션**은 구독하지 말고 `getState()`로 가져오기
5. **고빈도 상태**는 최소 범위로 구독

다음 글에서는 Zustand 스토어의 **테스트 방법**에 대해 알아보겠습니다.
