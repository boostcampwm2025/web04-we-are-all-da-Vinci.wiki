> **이 글에서 다루는 내용**
> - Zustand 스토어 테스트 전략
> - 컴포넌트와 스토어 통합 테스트
> - Slices 패턴으로 확장성 확보
> - 미들웨어 활용법

---

## 들어가며

코드는 작성하는 시간보다 **유지보수하는 시간**이 깁니다.

또한 프로젝트가 성장하면 새로운 기능이 추가됩니다. 현재 고려 중인 기능들은 채팅, 관전 모드등이 있습니다.

현재의 단일 스토어 구조로 모든 것을 감당할 수 있을까요?

이 글에서는 Zustand 스토어를 **어떻게 테스트**하고, **어떻게 확장**할 수 있는지 알아보겠습니다.

---

## Part 1: 테스트 전략

### 1.1 Zustand 테스트의 특징

Zustand 스토어는 본질적으로 **순수 JavaScript 객체**입니다. React에 의존하지 않으므로 테스트하기 쉽습니다:

```typescript
import { useGameStore } from "./gameStore";

// 상태 직접 조작 가능!
useGameStore.setState({ timer: 30 });
console.log(useGameStore.getState().timer); // 30
```

하지만 주의할 점이 있습니다: Zustand 스토어는 **싱글톤**입니다. 테스트 간에 상태가 공유될 수 있습니다.

### 1.2 테스트 환경 설정

**Vitest 기본 설정:**

```typescript
// vitest.setup.ts
import "@testing-library/jest-dom";
import { afterEach } from "vitest";
import { cleanup } from "@testing-library/react";

afterEach(() => {
  cleanup();
});
```

**테스트 간 스토어 격리:**

```typescript
// 각 테스트 전에 스토어 초기화
import { beforeEach } from "vitest";
import { useGameStore } from "@/entities/gameRoom/model";

beforeEach(() => {
  // reset 액션 호출 또는 초기 상태 직접 설정
  useGameStore.getState().reset();
});
```

---

## 2. 스토어 단위 테스트

### 2.1 기본 액션 테스트

스토어의 각 액션이 상태를 올바르게 변경하는지 검증합니다:

```typescript
// gameStore.test.ts
import { describe, it, expect, beforeEach } from "vitest";
import { useGameStore } from "./gameStore";

describe("GameStore", () => {
  beforeEach(() => {
    // 각 테스트 전 초기화
    useGameStore.getState().reset();
  });

  describe("setTimer", () => {
    it("타이머를 지정한 값으로 설정해야 한다", () => {
      // Given: 초기 타이머는 0
      expect(useGameStore.getState().timer).toBe(0);

      // When: setTimer 호출
      useGameStore.getState().setTimer(45);

      // Then: 타이머가 45로 변경됨
      expect(useGameStore.getState().timer).toBe(45);
    });

    it("0으로 설정할 수 있어야 한다", () => {
      // Given: 타이머가 60인 상태
      useGameStore.setState({ timer: 60 });

      // When: 0으로 설정
      useGameStore.getState().setTimer(0);

      // Then: 0이 됨
      expect(useGameStore.getState().timer).toBe(0);
    });
  });
});
```

### 2.2 복합 상태 변경 테스트

`updateRoom`처럼 여러 상태를 한번에 변경하는 액션:

```typescript
describe("updateRoom", () => {
  it("전달된 필드만 업데이트하고 나머지는 유지해야 한다", () => {
    // Given: 초기 상태
    useGameStore.setState({
      roomId: "original-room",
      phase: "WAITING",
      currentRound: 1,
      players: [{ socketId: "1", nickname: "Kim", isHost: true }],
    });

    // When: phase만 업데이트
    useGameStore.getState().updateRoom({ phase: "DRAWING" });

    // Then: phase는 변경되고, 나머지는 유지
    const state = useGameStore.getState();
    expect(state.phase).toBe("DRAWING");
    expect(state.roomId).toBe("original-room");
    expect(state.currentRound).toBe(1);
    expect(state.players).toHaveLength(1);
  });
});
```

### 2.3 reset 액션 테스트

게임 재시작 시 모든 상태가 초기화되는지 확인:

```typescript
describe("reset", () => {
  it("모든 상태를 초기값으로 복원해야 한다", () => {
    // Given: 게임 진행 중인 상태
    useGameStore.setState({
      isConnected: true,
      timer: 45,
      phase: "DRAWING",
      currentRound: 3,
      liveRankings: [
        {
          socketId: "1",
          nickname: "Kim",
          similarity: 85,
          rank: 1,
          previousRank: null,
        },
      ],
      roundResults: [
        /* ... */
      ],
    });

    // When: reset 호출
    useGameStore.getState().reset();

    // Then: 모두 초기값
    const state = useGameStore.getState();
    expect(state.isConnected).toBe(false);
    expect(state.timer).toBe(0);
    expect(state.phase).toBe("WAITING");
    expect(state.currentRound).toBe(1);
    expect(state.liveRankings).toEqual([]);
    expect(state.roundResults).toEqual([]);
  });
});
```

---

## 3. Helper 훅 테스트

### 3.1 renderHook 활용

커스텀 훅은 `@testing-library/react`의 `renderHook`을 사용합니다:

```typescript
import { renderHook } from "@testing-library/react";
import { vi } from "vitest";
import { useCurrentPlayer, useGameStore } from "./gameStore";
import { getSocket } from "@/shared/api/socket";

// 소켓 모킹
vi.mock("@/shared/api/socket", () => ({
  getSocket: vi.fn(),
}));

describe("useCurrentPlayer", () => {
  beforeEach(() => {
    useGameStore.getState().reset();
    vi.resetAllMocks();
  });

  it("연결되지 않은 경우 null을 반환해야 한다", () => {
    // Given: 연결 안 됨
    useGameStore.setState({ isConnected: false });

    // When
    const { result } = renderHook(() => useCurrentPlayer());

    // Then
    expect(result.current).toBeNull();
  });

  it("현재 소켓 ID와 일치하는 플레이어를 반환해야 한다", () => {
    // Given: 연결됨 + 플레이어 목록에 현재 유저 있음
    const currentPlayer = {
      socketId: "my-socket-123",
      nickname: "Me",
      isHost: true,
    };

    useGameStore.setState({
      isConnected: true,
      players: [
        currentPlayer,
        { socketId: "other", nickname: "Other", isHost: false },
      ],
    });

    vi.mocked(getSocket).mockReturnValue({
      connected: true,
      id: "my-socket-123",
    } as any);

    // When
    const { result } = renderHook(() => useCurrentPlayer());

    // Then
    expect(result.current).toEqual(currentPlayer);
  });
});
```

### 3.2 useIsHost 테스트

`useCurrentPlayer`에 의존하는 훅:

```typescript
describe("useIsHost", () => {
  it("현재 유저가 호스트이면 true를 반환해야 한다", () => {
    // Given
    useGameStore.setState({
      isConnected: true,
      players: [{ socketId: "host-123", nickname: "Host", isHost: true }],
    });
    vi.mocked(getSocket).mockReturnValue({
      connected: true,
      id: "host-123",
    } as any);

    // When
    const { result } = renderHook(() => useIsHost());

    // Then
    expect(result.current).toBe(true);
  });

  it("현재 유저가 호스트가 아니면 false를 반환해야 한다", () => {
    // Given
    useGameStore.setState({
      isConnected: true,
      players: [
        { socketId: "host", nickname: "Host", isHost: true },
        { socketId: "guest", nickname: "Guest", isHost: false },
      ],
    });
    vi.mocked(getSocket).mockReturnValue({
      connected: true,
      id: "guest",
    } as any);

    // When
    const { result } = renderHook(() => useIsHost());

    // Then
    expect(result.current).toBe(false);
  });
});
```

---

## 4. 컴포넌트 통합 테스트

### 4.1 컴포넌트가 스토어와 연동되는지 확인

```typescript
// Timer.test.tsx
import { render, screen } from "@testing-library/react";
import { describe, it, expect, beforeEach } from "vitest";
import { Timer } from "./Timer";
import { useGameStore } from "@/entities/gameRoom/model";

describe("Timer 컴포넌트", () => {
  beforeEach(() => {
    useGameStore.getState().reset();
  });

  it("스토어의 타이머 값을 표시해야 한다", () => {
    // Given: 스토어에 타이머 설정
    useGameStore.setState({
      timer: 45,
      phase: "DRAWING",
      settings: { drawingTime: 90, totalRounds: 5, maxPlayer: 8 },
    });

    // When: 렌더링
    render(<Timer />);

    // Then: 45가 화면에 표시됨
    expect(screen.getByText("45")).toBeInTheDocument();
  });

  it("타이머가 낮으면 긴급 스타일이 적용되어야 한다", () => {
    // Given
    useGameStore.setState({
      timer: 5, // 긴급!
      phase: "DRAWING",
      settings: { drawingTime: 90, totalRounds: 5, maxPlayer: 8 },
    });

    // When
    render(<Timer />);

    // Then: pulse 애니메이션 클래스 확인
    const timerText = screen.getByText("5");
    expect(timerText).toHaveClass("animate-pulse");
  });
});
```

### 4.2 상태 변경에 반응하는지 확인

```typescript
import { render, screen, act } from "@testing-library/react";

describe("Timer 상태 반응", () => {
  it("스토어 상태가 변경되면 UI가 업데이트되어야 한다", () => {
    // Given
    useGameStore.setState({
      timer: 60,
      phase: "DRAWING",
      settings: { drawingTime: 90, totalRounds: 5, maxPlayer: 8 },
    });
    render(<Timer />);
    expect(screen.getByText("60")).toBeInTheDocument();

    // When: 스토어 상태 변경
    act(() => {
      useGameStore.getState().setTimer(30);
    });

    // Then: UI 업데이트됨
    expect(screen.getByText("30")).toBeInTheDocument();
    expect(screen.queryByText("60")).not.toBeInTheDocument();
  });
});
```

---

## Part 2: 확장성을 위한 설계

### 5.1 현재 구조의 한계

현재 스토어에는:

- 12개의 상태 필드
- 9개의 액션

기능이 추가될수록:

- 한 파일이 커짐 → 가독성 저하
- 관심사가 섞임 → 유지보수 어려움
- 팀원 간 충돌 증가

### 5.2 Slices 패턴

Zustand 공식 문서에서 권장하는 확장 패턴입니다:

> "Your store can become bigger and bigger and tougher to maintain as you add more features. You can divide your main store into smaller individual stores to achieve modularity."

**핵심 아이디어**: 큰 스토어를 작은 **슬라이스(조각)**로 나눈 뒤, 다시 합친다.

---

## 6. Slices 패턴 구현 예상

### 6.1 슬라이스로 분리하기

**현재:**

```
gameStore.ts (300줄)
```

**Slices 적용 후:**

```
model/
├── slices/
│   ├── connectionSlice.ts    # isConnected 관련
│   ├── roomSlice.ts          # roomId, players, settings
│   ├── gameFlowSlice.ts      # phase, currentRound, timer
│   ├── rankingSlice.ts       # liveRankings, results
│   └── drawingSlice.ts       # promptStrokes, highlight
├── gameStore.ts              # 슬라이스 결합
└── types.ts
```

### 6.2 슬라이스 작성법

```typescript
// slices/connectionSlice.ts
import type { StateCreator } from "zustand";

// 1. 슬라이스 타입 정의
export interface ConnectionSlice {
  isConnected: boolean;
  setConnected: (isConnected: boolean) => void;
}

// 2. 슬라이스 생성자
export const createConnectionSlice: StateCreator<
  ConnectionSlice, // 이 슬라이스의 타입
  [], // 미들웨어 (없음)
  [], // 다른 미들웨어 (없음)
  ConnectionSlice // 반환 타입
> = (set) => ({
  isConnected: false,
  setConnected: (isConnected) => set({ isConnected }),
});
```

### 6.3 게임 흐름 슬라이스 예시

```typescript
// slices/gameFlowSlice.ts
import type { StateCreator } from "zustand";
import type { Phase } from "@/shared/config";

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

### 6.4 슬라이스 결합

```typescript
// gameStore.ts
import { create } from "zustand";
import { devtools } from "zustand/middleware";
import {
  createConnectionSlice,
  type ConnectionSlice,
} from "./slices/connectionSlice";
import {
  createGameFlowSlice,
  type GameFlowSlice,
} from "./slices/gameFlowSlice";
import { createRankingSlice, type RankingSlice } from "./slices/rankingSlice";

// 전체 타입 = 모든 슬라이스의 합
type GameState = ConnectionSlice & GameFlowSlice & RankingSlice;

export const useGameStore = create<GameState>()(
  devtools(
    (...args) => ({
      // 스프레드로 모든 슬라이스 병합
      ...createConnectionSlice(...args),
      ...createGameFlowSlice(...args),
      ...createRankingSlice(...args),
    }),
    { name: "Game Store" }
  )
);
```

### 6.5 슬라이스 간 통신

한 슬라이스에서 다른 슬라이스의 상태에 접근해야 할 때:

```typescript
// 예: 게임 재시작 시 모든 상태 초기화
// slices/resetSlice.ts
export const createResetSlice: StateCreator<
  GameState, // 전체 상태 타입
  [],
  [],
  ResetSlice
> = (set, get) => ({
  reset: () => {
    // get()으로 전체 상태 접근 가능
    const currentPhase = get().phase;

    set({
      isConnected: false,
      timer: 0,
      phase: "WAITING",
      liveRankings: [],
      // ...
    });
  },
});
```

---

## 7. 미들웨어 활용

### 7.1 DevTools (이미 사용 중)

```typescript
import { devtools } from "zustand/middleware";

const useStore = create(
  devtools(
    (set) => ({
      /* ... */
    }),
    { name: "My Store" }
  )
);
```

### 7.2 Persist (향후 고려)

설정값을 localStorage에 저장하고 싶다면:

```typescript
import { persist } from "zustand/middleware";

const useSettingsStore = create(
  persist(
    (set) => ({
      volume: 100,
      language: "ko",
      setVolume: (volume) => set({ volume }),
      setLanguage: (language) => set({ language }),
    }),
    {
      name: "settings-storage", // localStorage 키
    }
  )
);
```

### 7.3 Immer (복잡한 중첩 상태)

immutable 업데이트가 복잡할 때:

```typescript
import { immer } from "zustand/middleware/immer";

const useStore = create(
  immer((set) => ({
    users: [],
    updateUserName: (userId, newName) =>
      set((state) => {
        // 직접 수정 가능! (immer가 불변성 처리)
        const user = state.users.find((u) => u.id === userId);
        if (user) user.name = newName;
      }),
  }))
);
```

---

## 8. 기능별 확장 가이드

| 새 기능           | 권장 접근법                                   |
| ----------------- | --------------------------------------------- |
| **채팅**          | 새 `chatSlice` 추가 또는 별도 `useChatStore`  |
| **관전 모드**     | `spectatorSlice` + 기존 슬라이스 조건부 로직  |
| **사용자 설정**   | `persist` 미들웨어와 함께 `useSettingsStore`  |
| **게임 리플레이** | 녹화 데이터용 별도 스토어                     |

---

## 9. 테스트 모범 사례 정리

### Do's ✅

```typescript
// ✅ 각 테스트 전 스토어 초기화
beforeEach(() => {
  useGameStore.getState().reset();
});

// ✅ act()로 상태 변경 래핑
act(() => {
  useGameStore.getState().setTimer(30);
});

// ✅ 행동 기반 테스트 이름
it("타이머가 5 이하일 때 긴급 스타일을 적용해야 한다", () => {});
```

### Don'ts ❌

```typescript
// ❌ 초기화 없이 테스트 → 다른 테스트에 영향
it("test 1", () => {
  useGameStore.getState().setTimer(30);
});
it("test 2", () => {
  /* timer가 30일 수 있음! */
});

// ❌ 구현 세부사항 테스트
expect(useGameStore.setState).toHaveBeenCalledWith({ timer: 30 });

// ❌ 비동기 처리 누락
useGameStore.getState().setTimer(30);
expect(screen.getByText("30")).toBeInTheDocument(); // 실패 가능
```

---

## 정리

### 테스트 핵심

1. **스토어는 순수 객체** → `getState()`, `setState()`로 쉽게 테스트
2. **테스트 격리** 필수 → 각 테스트 전 `reset()` 호출
3. **act() 사용** → 상태 변경 후 UI 업데이트 보장
4. **행동 기반 테스트** → "무엇을 해야 하는가" 검증

### 확장성 핵심

1. **Slices 패턴** → 관심사 분리, 유지보수성 향상
2. **타입 안전성** → 슬라이스 타입 합성으로 전체 타입 추론
3. **미들웨어** → devtools, persist, immer 등 필요 시 추가
4. **별도 스토어** → 도메인이 다르면 분리
