<blockquote>
<p>이 글에서 다루는 내용</p>
<ul>
<li>Zustand 스토어 테스트 전략</li>
<li>컴포넌트와 스토어 통합 테스트</li>
<li>Slices 패턴으로 확장성 확보</li>
<li>미들웨어 활용법</li>
</ul>
</blockquote>
<hr>
<h2>들어가며</h2>
<p>코드는 작성하는 시간보다 <strong>유지보수하는 시간</strong>이 훨씬 깁니다. 특히 게임처럼 복잡한 상태를 다루는 애플리케이션에서는, 테스트 없이는 자신 있게 변경할 수가 없습니다.</p>
<p>또한 프로젝트가 성장하면 새로운 기능이 추가됩니다. 채팅, 관전 모드, 친구 시스템... 현재의 단일 스토어 구조로 모든 것을 감당할 수 있을까요?</p>
<p>이 글에서는 Zustand 스토어를 <strong>어떻게 테스트</strong>하고, <strong>어떻게 확장</strong>할 수 있는지 알아보겠습니다.</p>
<hr>
<h2>Part 1: 테스트 전략</h2>
<h3>1.1 Zustand 테스트의 특징</h3>
<p>Zustand 스토어는 본질적으로 <strong>순수 JavaScript 객체</strong>입니다. React에 의존하지 않으므로 테스트하기 쉽습니다:</p>
<pre><code class="language-tsx">import { useGameStore } from &quot;./gameStore&quot;;

// 상태 직접 조작 가능!
useGameStore.setState({ timer: 30 });
console.log(useGameStore.getState().timer); // 30

</code></pre>
<p>하지만 주의할 점이 있습니다: Zustand 스토어는 <strong>싱글톤</strong>입니다. 테스트 간에 상태가 공유될 수 있습니다.</p>
<h3>1.2 테스트 환경 설정</h3>
<p><strong>Vitest 기본 설정:</strong></p>
<pre><code class="language-tsx">// vitest.setup.ts
import &quot;@testing-library/jest-dom&quot;;
import { afterEach } from &quot;vitest&quot;;
import { cleanup } from &quot;@testing-library/react&quot;;

afterEach(() =&gt; {
  cleanup();
});

</code></pre>
<p><strong>테스트 간 스토어 격리:</strong></p>
<pre><code class="language-tsx">// 각 테스트 전에 스토어 초기화
import { beforeEach } from &quot;vitest&quot;;
import { useGameStore } from &quot;@/entities/gameRoom/model&quot;;

beforeEach(() =&gt; {
  // reset 액션 호출 또는 초기 상태 직접 설정
  useGameStore.getState().reset();
});

</code></pre>
<hr>
<h2>2. 스토어 단위 테스트</h2>
<h3>2.1 기본 액션 테스트</h3>
<p>스토어의 각 액션이 상태를 올바르게 변경하는지 검증합니다:</p>
<pre><code class="language-tsx">// gameStore.test.ts
import { describe, it, expect, beforeEach } from &quot;vitest&quot;;
import { useGameStore } from &quot;./gameStore&quot;;

describe(&quot;GameStore&quot;, () =&gt; {
  beforeEach(() =&gt; {
    // 각 테스트 전 초기화
    useGameStore.getState().reset();
  });

  describe(&quot;setTimer&quot;, () =&gt; {
    it(&quot;타이머를 지정한 값으로 설정해야 한다&quot;, () =&gt; {
      // Given: 초기 타이머는 0
      expect(useGameStore.getState().timer).toBe(0);

      // When: setTimer 호출
      useGameStore.getState().setTimer(45);

      // Then: 타이머가 45로 변경됨
      expect(useGameStore.getState().timer).toBe(45);
    });

    it(&quot;0으로 설정할 수 있어야 한다&quot;, () =&gt; {
      // Given: 타이머가 60인 상태
      useGameStore.setState({ timer: 60 });

      // When: 0으로 설정
      useGameStore.getState().setTimer(0);

      // Then: 0이 됨
      expect(useGameStore.getState().timer).toBe(0);
    });
  });
});

</code></pre>
<h3>2.2 복합 상태 변경 테스트</h3>
<p><code>updateRoom</code>처럼 여러 상태를 한번에 변경하는 액션:</p>
<pre><code class="language-tsx">describe(&quot;updateRoom&quot;, () =&gt; {
  it(&quot;전달된 필드만 업데이트하고 나머지는 유지해야 한다&quot;, () =&gt; {
    // Given: 초기 상태
    useGameStore.setState({
      roomId: &quot;original-room&quot;,
      phase: &quot;WAITING&quot;,
      currentRound: 1,
      players: [{ socketId: &quot;1&quot;, nickname: &quot;Kim&quot;, isHost: true }],
    });

    // When: phase만 업데이트
    useGameStore.getState().updateRoom({ phase: &quot;DRAWING&quot; });

    // Then: phase는 변경되고, 나머지는 유지
    const state = useGameStore.getState();
    expect(state.phase).toBe(&quot;DRAWING&quot;);
    expect(state.roomId).toBe(&quot;original-room&quot;);
    expect(state.currentRound).toBe(1);
    expect(state.players).toHaveLength(1);
  });
});

</code></pre>
<h3>2.3 reset 액션 테스트</h3>
<p>게임 재시작 시 모든 상태가 초기화되는지 확인:</p>
<pre><code class="language-tsx">describe(&quot;reset&quot;, () =&gt; {
  it(&quot;모든 상태를 초기값으로 복원해야 한다&quot;, () =&gt; {
    // Given: 게임 진행 중인 상태
    useGameStore.setState({
      isConnected: true,
      timer: 45,
      phase: &quot;DRAWING&quot;,
      currentRound: 3,
      liveRankings: [
        {
          socketId: &quot;1&quot;,
          nickname: &quot;Kim&quot;,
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
    expect(state.phase).toBe(&quot;WAITING&quot;);
    expect(state.currentRound).toBe(1);
    expect(state.liveRankings).toEqual([]);
    expect(state.roundResults).toEqual([]);
  });
});

</code></pre>
<hr>
<h2>3. Helper 훅 테스트</h2>
<h3>3.1 renderHook 활용</h3>
<p>커스텀 훅은 <code>@testing-library/react</code>의 <code>renderHook</code>을 사용합니다:</p>
<pre><code class="language-tsx">import { renderHook } from &quot;@testing-library/react&quot;;
import { vi } from &quot;vitest&quot;;
import { useCurrentPlayer, useGameStore } from &quot;./gameStore&quot;;
import { getSocket } from &quot;@/shared/api/socket&quot;;

// 소켓 모킹
vi.mock(&quot;@/shared/api/socket&quot;, () =&gt; ({
  getSocket: vi.fn(),
}));

describe(&quot;useCurrentPlayer&quot;, () =&gt; {
  beforeEach(() =&gt; {
    useGameStore.getState().reset();
    vi.resetAllMocks();
  });

  it(&quot;연결되지 않은 경우 null을 반환해야 한다&quot;, () =&gt; {
    // Given: 연결 안 됨
    useGameStore.setState({ isConnected: false });

    // When
    const { result } = renderHook(() =&gt; useCurrentPlayer());

    // Then
    expect(result.current).toBeNull();
  });

  it(&quot;현재 소켓 ID와 일치하는 플레이어를 반환해야 한다&quot;, () =&gt; {
    // Given: 연결됨 + 플레이어 목록에 현재 유저 있음
    const currentPlayer = {
      socketId: &quot;my-socket-123&quot;,
      nickname: &quot;Me&quot;,
      isHost: true,
    };

    useGameStore.setState({
      isConnected: true,
      players: [
        currentPlayer,
        { socketId: &quot;other&quot;, nickname: &quot;Other&quot;, isHost: false },
      ],
    });

    vi.mocked(getSocket).mockReturnValue({
      connected: true,
      id: &quot;my-socket-123&quot;,
    } as any);

    // When
    const { result } = renderHook(() =&gt; useCurrentPlayer());

    // Then
    expect(result.current).toEqual(currentPlayer);
  });
});

</code></pre>
<h3>3.2 useIsHost 테스트</h3>
<p><code>useCurrentPlayer</code>에 의존하는 훅:</p>
<pre><code class="language-tsx">describe(&quot;useIsHost&quot;, () =&gt; {
  it(&quot;현재 유저가 호스트이면 true를 반환해야 한다&quot;, () =&gt; {
    // Given
    useGameStore.setState({
      isConnected: true,
      players: [{ socketId: &quot;host-123&quot;, nickname: &quot;Host&quot;, isHost: true }],
    });
    vi.mocked(getSocket).mockReturnValue({
      connected: true,
      id: &quot;host-123&quot;,
    } as any);

    // When
    const { result } = renderHook(() =&gt; useIsHost());

    // Then
    expect(result.current).toBe(true);
  });

  it(&quot;현재 유저가 호스트가 아니면 false를 반환해야 한다&quot;, () =&gt; {
    // Given
    useGameStore.setState({
      isConnected: true,
      players: [
        { socketId: &quot;host&quot;, nickname: &quot;Host&quot;, isHost: true },
        { socketId: &quot;guest&quot;, nickname: &quot;Guest&quot;, isHost: false },
      ],
    });
    vi.mocked(getSocket).mockReturnValue({
      connected: true,
      id: &quot;guest&quot;,
    } as any);

    // When
    const { result } = renderHook(() =&gt; useIsHost());

    // Then
    expect(result.current).toBe(false);
  });
});

</code></pre>
<hr>
<h2>4. 컴포넌트 통합 테스트</h2>
<h3>4.1 컴포넌트가 스토어와 연동되는지 확인</h3>
<pre><code class="language-tsx">// Timer.test.tsx
import { render, screen } from &quot;@testing-library/react&quot;;
import { describe, it, expect, beforeEach } from &quot;vitest&quot;;
import { Timer } from &quot;./Timer&quot;;
import { useGameStore } from &quot;@/entities/gameRoom/model&quot;;

describe(&quot;Timer 컴포넌트&quot;, () =&gt; {
  beforeEach(() =&gt; {
    useGameStore.getState().reset();
  });

  it(&quot;스토어의 타이머 값을 표시해야 한다&quot;, () =&gt; {
    // Given: 스토어에 타이머 설정
    useGameStore.setState({
      timer: 45,
      phase: &quot;DRAWING&quot;,
      settings: { drawingTime: 90, totalRounds: 5, maxPlayer: 8 },
    });

    // When: 렌더링
    render(&lt;Timer /&gt;);

    // Then: 45가 화면에 표시됨
    expect(screen.getByText(&quot;45&quot;)).toBeInTheDocument();
  });

  it(&quot;타이머가 낮으면 긴급 스타일이 적용되어야 한다&quot;, () =&gt; {
    // Given
    useGameStore.setState({
      timer: 5, // 긴급!
      phase: &quot;DRAWING&quot;,
      settings: { drawingTime: 90, totalRounds: 5, maxPlayer: 8 },
    });

    // When
    render(&lt;Timer /&gt;);

    // Then: pulse 애니메이션 클래스 확인
    const timerText = screen.getByText(&quot;5&quot;);
    expect(timerText).toHaveClass(&quot;animate-pulse&quot;);
  });
});

</code></pre>
<h3>4.2 상태 변경에 반응하는지 확인</h3>
<pre><code class="language-tsx">import { render, screen, act } from &quot;@testing-library/react&quot;;

describe(&quot;Timer 상태 반응&quot;, () =&gt; {
  it(&quot;스토어 상태가 변경되면 UI가 업데이트되어야 한다&quot;, () =&gt; {
    // Given
    useGameStore.setState({
      timer: 60,
      phase: &quot;DRAWING&quot;,
      settings: { drawingTime: 90, totalRounds: 5, maxPlayer: 8 },
    });
    render(&lt;Timer /&gt;);
    expect(screen.getByText(&quot;60&quot;)).toBeInTheDocument();

    // When: 스토어 상태 변경
    act(() =&gt; {
      useGameStore.getState().setTimer(30);
    });

    // Then: UI 업데이트됨
    expect(screen.getByText(&quot;30&quot;)).toBeInTheDocument();
    expect(screen.queryByText(&quot;60&quot;)).not.toBeInTheDocument();
  });
});

</code></pre>
<hr>
<h2>Part 2: 확장성을 위한 설계</h2>
<h3>5.1 현재 구조의 한계</h3>
<p>현재 스토어에는:</p>
<ul>
<li>12개의 상태 필드</li>
<li>9개의 액션</li>
</ul>
<p>기능이 추가될수록:</p>
<ul>
<li>한 파일이 커짐 → 가독성 저하</li>
<li>관심사가 섞임 → 유지보수 어려움</li>
<li>팀원 간 충돌 증가</li>
</ul>
<h3>5.2 Slices 패턴 소개</h3>
<p>Zustand 공식 문서에서 권장하는 확장 패턴입니다:</p>
<blockquote>
<p>&quot;Your store can become bigger and bigger and tougher to maintain as you add more features. You can divide your main store into smaller individual stores to achieve modularity.&quot;</p>
</blockquote>
<p><strong>핵심 아이디어</strong>: 큰 스토어를 작은 **슬라이스(조각)**로 나눈 뒤, 다시 합친다.</p>
<hr>
<h2>6. Slices 패턴 구현</h2>
<h3>6.1 슬라이스로 분리하기</h3>
<p><strong>현재:</strong></p>
<pre><code>gameStore.ts (300줄)

</code></pre>
<p><strong>Slices 적용 후:</strong></p>
<pre><code>model/
├── slices/
│   ├── connectionSlice.ts    # isConnected 관련
│   ├── roomSlice.ts          # roomId, players, settings
│   ├── gameFlowSlice.ts      # phase, currentRound, timer
│   ├── rankingSlice.ts       # liveRankings, results
│   └── drawingSlice.ts       # promptStrokes, highlight
├── gameStore.ts              # 슬라이스 결합
└── types.ts

</code></pre>
<h3>6.2 슬라이스 작성법</h3>
<pre><code class="language-tsx">// slices/connectionSlice.ts
import type { StateCreator } from &quot;zustand&quot;;

// 1. 슬라이스 타입 정의
export interface ConnectionSlice {
  isConnected: boolean;
  setConnected: (isConnected: boolean) =&gt; void;
}

// 2. 슬라이스 생성자
export const createConnectionSlice: StateCreator&lt;
  ConnectionSlice, // 이 슬라이스의 타입
  [], // 미들웨어 (없음)
  [], // 다른 미들웨어 (없음)
  ConnectionSlice // 반환 타입
&gt; = (set) =&gt; ({
  isConnected: false,
  setConnected: (isConnected) =&gt; set({ isConnected }),
});

</code></pre>
<h3>6.3 게임 흐름 슬라이스 예시</h3>
<pre><code class="language-tsx">// slices/gameFlowSlice.ts
import type { StateCreator } from &quot;zustand&quot;;
import type { Phase } from &quot;@/shared/config&quot;;

export interface GameFlowSlice {
  phase: Phase;
  currentRound: number;
  timer: number;
  setPhase: (phase: Phase) =&gt; void;
  setCurrentRound: (round: number) =&gt; void;
  setTimer: (timer: number) =&gt; void;
}

export const createGameFlowSlice: StateCreator&lt;GameFlowSlice&gt; = (set) =&gt; ({
  phase: &quot;WAITING&quot;,
  currentRound: 1,
  timer: 0,
  setPhase: (phase) =&gt; set({ phase }),
  setCurrentRound: (currentRound) =&gt; set({ currentRound }),
  setTimer: (timer) =&gt; set({ timer }),
});

</code></pre>
<h3>6.4 슬라이스 결합</h3>
<pre><code class="language-tsx">// gameStore.ts
import { create } from &quot;zustand&quot;;
import { devtools } from &quot;zustand/middleware&quot;;
import {
  createConnectionSlice,
  type ConnectionSlice,
} from &quot;./slices/connectionSlice&quot;;
import {
  createGameFlowSlice,
  type GameFlowSlice,
} from &quot;./slices/gameFlowSlice&quot;;
import { createRankingSlice, type RankingSlice } from &quot;./slices/rankingSlice&quot;;

// 전체 타입 = 모든 슬라이스의 합
type GameState = ConnectionSlice &amp; GameFlowSlice &amp; RankingSlice;

export const useGameStore = create&lt;GameState&gt;()(
  devtools(
    (...args) =&gt; ({
      // 스프레드로 모든 슬라이스 병합
      ...createConnectionSlice(...args),
      ...createGameFlowSlice(...args),
      ...createRankingSlice(...args),
    }),
    { name: &quot;Game Store&quot; }
  )
);

</code></pre>
<h3>6.5 슬라이스 간 통신</h3>
<p>한 슬라이스에서 다른 슬라이스의 상태에 접근해야 할 때:</p>
<pre><code class="language-tsx">// 예: 게임 재시작 시 모든 상태 초기화
// slices/resetSlice.ts
export const createResetSlice: StateCreator&lt;
  GameState, // 전체 상태 타입
  [],
  [],
  ResetSlice
&gt; = (set, get) =&gt; ({
  reset: () =&gt; {
    // get()으로 전체 상태 접근 가능
    const currentPhase = get().phase;

    set({
      isConnected: false,
      timer: 0,
      phase: &quot;WAITING&quot;,
      liveRankings: [],
      // ...
    });
  },
});

</code></pre>
<hr>
<h2>7. 미들웨어 활용</h2>
<h3>7.1 DevTools (이미 사용 중)</h3>
<pre><code class="language-tsx">import { devtools } from &quot;zustand/middleware&quot;;

const useStore = create(
  devtools(
    (set) =&gt; ({
      /* ... */
    }),
    { name: &quot;My Store&quot; }
  )
);

</code></pre>
<h3>7.2 Persist (향후 고려)</h3>
<p>설정값을 localStorage에 저장하고 싶다면:</p>
<pre><code class="language-tsx">import { persist } from &quot;zustand/middleware&quot;;

const useSettingsStore = create(
  persist(
    (set) =&gt; ({
      volume: 100,
      language: &quot;ko&quot;,
      setVolume: (volume) =&gt; set({ volume }),
      setLanguage: (language) =&gt; set({ language }),
    }),
    {
      name: &quot;settings-storage&quot;, // localStorage 키
    }
  )
);

</code></pre>
<h3>7.3 Immer (복잡한 중첩 상태)</h3>
<p>immutable 업데이트가 복잡할 때:</p>
<pre><code class="language-tsx">import { immer } from &quot;zustand/middleware/immer&quot;;

const useStore = create(
  immer((set) =&gt; ({
    users: [],
    updateUserName: (userId, newName) =&gt;
      set((state) =&gt; {
        // 직접 수정 가능! (immer가 불변성 처리)
        const user = state.users.find((u) =&gt; u.id === userId);
        if (user) user.name = newName;
      }),
  }))
);

</code></pre>
<hr>
<h2>8. 기능별 확장 가이드</h2>

새 기능 | 권장 접근법
-- | --
채팅 | 새 chatSlice 추가 또는 별도 useChatStore
관전 모드 | spectatorSlice + 기존 슬라이스 조건부 로직
친구 시스템 | 별도 useFriendsStore (게임과 도메인이 다름)
사용자 설정 | persist 미들웨어와 함께 useSettingsStore
게임 리플레이 | 녹화 데이터용 별도 스토어


<hr>
<h2>9. 테스트 모범 사례 정리</h2>
<h3>Do's ✅</h3>
<pre><code class="language-tsx">// ✅ 각 테스트 전 스토어 초기화
beforeEach(() =&gt; {
  useGameStore.getState().reset();
});

// ✅ act()로 상태 변경 래핑
act(() =&gt; {
  useGameStore.getState().setTimer(30);
});

// ✅ 행동 기반 테스트 이름
it(&quot;타이머가 5 이하일 때 긴급 스타일을 적용해야 한다&quot;, () =&gt; {});

</code></pre>
<h3>Don'ts ❌</h3>
<pre><code class="language-tsx">// ❌ 초기화 없이 테스트 → 다른 테스트에 영향
it(&quot;test 1&quot;, () =&gt; {
  useGameStore.getState().setTimer(30);
});
it(&quot;test 2&quot;, () =&gt; {
  /* timer가 30일 수 있음! */
});

// ❌ 구현 세부사항 테스트
expect(useGameStore.setState).toHaveBeenCalledWith({ timer: 30 });

// ❌ 비동기 처리 누락
useGameStore.getState().setTimer(30);
expect(screen.getByText(&quot;30&quot;)).toBeInTheDocument(); // 실패 가능

</code></pre>
<hr>
<h2>정리</h2>
<h3>테스트 핵심</h3>
<ol>
<li><strong>스토어는 순수 객체</strong> → <code>getState()</code>, <code>setState()</code>로 쉽게 테스트</li>
<li><strong>테스트 격리</strong> 필수 → 각 테스트 전 <code>reset()</code> 호출</li>
<li><strong>act() 사용</strong> → 상태 변경 후 UI 업데이트 보장</li>
<li><strong>행동 기반 테스트</strong> → &quot;무엇을 해야 하는가&quot; 검증</li>
</ol>
<h3>확장성 핵심</h3>
<ol>
<li><strong>Slices 패턴</strong> → 관심사 분리, 유지보수성 향상</li>
<li><strong>타입 안전성</strong> → 슬라이스 타입 합성으로 전체 타입 추론</li>
<li><strong>미들웨어</strong> → devtools, persist, immer 등 필요 시 추가</li>
<li><strong>별도 스토어</strong> → 도메인이 다르면 분리 (친구 시스템 등)</li>
</ol>
<hr>
<h2>시리즈 마무리</h2>
<p>이 시리즈에서 다룬 내용:</p>
<ol>
<li><strong>Zustand 기초</strong>: Flux 패턴과 내부 동작 원리</li>
<li><strong>프로젝트 분석</strong>: 잘한 점과 개선점</li>
<li><strong>성능 최적화</strong>: 리렌더링 이해와 최적화 기법</li>
<li><strong>테스트와 확장</strong>: 테스트 전략과 Slices 패턴</li>
</ol>
<!-- notionvc: 8d0311cc-9d05-4f42-aa6a-2cb7e7c488bc -->