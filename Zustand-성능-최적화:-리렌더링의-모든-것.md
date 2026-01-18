<blockquote>
<p>이 글에서 다루는 내용</p>
<ul>
<li>리렌더링이 발생하는 정확한 조건</li>
<li><code>useShallow</code>의 내부 동작 원리</li>
<li>실시간 게임에서의 최적화 전략</li>
<li>실제 코드 개선 예시</li>
</ul>
</blockquote>
<hr>
<h2>들어가며</h2>
<p>Zustand는 &quot;필요한 상태가 변경될 때만 컴포넌트가 리렌더링된다&quot;고 말합니다. 하지만 이 단순한 문장 뒤에는 이해해야 할 중요한 규칙들이 숨어있습니다.</p>
<p>특히 우리처럼 <strong>실시간 멀티플레이어 게임</strong>을 만든다면, 타이머가 매초 업데이트되고, 플레이어 점수가 실시간으로 변경됩니다.</p>
<p>최적화를 신경 쓰지 않으면 불필요한 리렌더링이 폭발적으로 증가할 수 있는 환경입니다.</p>
<p>이 글에서는 Zustand의 리렌더링 메커니즘을 깊이 이해하고, 실제 프로젝트에 적용할 수 있는 최적화 기법을 알아보겠습니다.</p>
<hr>
<h2>1. 리렌더링은 언제 발생하는가?</h2>
<h3>1.1 기본 규칙: 참조 동등성 비교</h3>
<p>Zustand는 내부적으로 <code>Object.is()</code>를 사용해 이전 상태와 새 상태를 비교합니다.</p>
<pre><code class="language-jsx">Object.is(1, 1); // true  → 리렌더링 안 함
Object.is(&quot;a&quot;, &quot;a&quot;); // true  → 리렌더링 안 함
Object.is(true, true); // true  → 리렌더링 안 함

Object.is({}, {}); // false → 리렌더링!
Object.is([], []); // false → 리렌더링!
</code></pre>
<p><strong>핵심</strong>: 원시값(숫자, 문자열, 불리언)은 값이 같으면 리렌더링 안 함. 객체/배열은 참조가 다르면 리렌더링!</p>
<h3>1.2 실제 예시로 이해하기</h3>
<pre><code class="language-tsx">const useStore = create((set) =&gt; ({
  count: 0,
  user: { name: &quot;Kim&quot; },
  increment: () =&gt; set((state) =&gt; ({ count: state.count + 1 })),
}));
</code></pre>
<p><strong>상태 변경 방법 1: 원시값 구독</strong></p>
<pre><code class="language-tsx">const count = useStore((state) =&gt; state.count);
// count가 0 → 1로 변경되면 리렌더링 ✅
// user가 변경되어도 count 컴포넌트는 리렌더링 안 함 ✅
</code></pre>
<p><strong>상태 변경 방법 2: 객체를 새로 생성하는 selector</strong></p>
<pre><code class="language-tsx">const data = useStore((state) =&gt; ({
  count: state.count,
  name: state.user.name,
}));
// count가 변경되든 user가 변경되든 상관없이
// 매 렌더마다 새 객체가 생성되므로 항상 리렌더링!
</code></pre>
<h3>1.3 리렌더링 발생 조건</h3>

selector 반환값 | 변경 시 리렌더링 조건
-- | --
원시값 (number, string, boolean) | 값이 다를 때
객체/배열 | 참조가 다를 때 (항상 새로 만들면 항상 리렌더링)
함수 | 참조가 다를 때


<p><strong>배열 예시:</strong></p>
<pre><code class="language-tsx">// ❌ 매번 새 배열 생성 → 항상 리렌더링
const topThree = useGameStore((state) =&gt; state.rankings.slice(0, 3));

// ✅ useShallow로 배열 요소 비교
const topThree = useGameStore(
  useShallow((state) =&gt; state.rankings.slice(0, 3))
);
</code></pre>
<hr>
<h2>3. 액션 구독의 함정</h2>
<h3>3.1 액션도 상태</h3>
<p>Zustand에서 액션(함수)도 스토어의 일부입니다:</p>
<pre><code class="language-tsx">const useStore = create((set) =&gt; ({
  count: 0,
  increment: () =&gt; set((s) =&gt; ({ count: s.count + 1 })), // 액션
}));
</code></pre>
<pre><code class="language-tsx">const increment = useStore((state) =&gt; state.increment);
</code></pre>
<p>액션을 참조하는 것도 구독입니다! 다만 액션 함수의 참조는 변하지 않으므로 리렌더링을 유발하지는 않습니다.</p>
<h3>3.2 그래도 비효율적인 이유</h3>
<p><strong>useGameSocket.ts의 현재 코드:</strong></p>
<pre><code class="language-tsx">const setConnected = useGameStore((state) =&gt; state.setConnected);
const updateRoom = useGameStore((state) =&gt; state.updateRoom);
const setTimer = useGameStore((state) =&gt; state.setTimer);
// ... 9개의 구독
</code></pre>
<p><strong>문제점:</strong></p>
<ol>
<li><strong>구독 오버헤드</strong>: 9개의 리스너가 스토어에 등록됨</li>
<li><strong>매 렌더마다 selector 실행</strong>: <code>(state) =&gt; state.setTimer</code>가 계속 호출됨</li>
<li><strong>메모리 사용</strong>: 9개의 구독 해제 함수가 메모리에 유지됨</li>
</ol>
<h3>3.3 해결책: <code>getState()</code> 사용</h3>
<p>액션 함수는 스토어가 생성될 때 한 번 만들어지고 변하지 않습니다. 따라서 구독할 필요가 없습니다:</p>
<pre><code class="language-tsx">useEffect(() =&gt; {
  // 구독 없이 액션 가져오기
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

  socket.on(&quot;connect&quot;, () =&gt; {
    setConnected(true);
    socket.emit(SERVER_EVENTS.USER_JOIN, { roomId, nickname });
  });

  // ... 나머지 이벤트 핸들러
}, [roomId, nickname, navigate]);

</code></pre>
<p><strong>장점:</strong></p>
<ul>
<li>구독 0개 (리렌더링과 무관)</li>
<li>더 가벼운 컴포넌트</li>
<li>이벤트 핸들러에서 직접 호출 가능</li>
</ul>
<hr>
<h2>4. 고빈도 업데이트 상태 처리</h2>
<h3>4.1 타이머의 도전</h3>
<p>우리 게임에서 <code>timer</code>는 매초 업데이트됩니다:</p>
<pre><code class="language-tsx">// 서버에서 매초 이벤트 발생
socket.on(CLIENT_EVENTS.ROOM_TIMER, ({ timeLeft }) =&gt; {
  setTimer(timeLeft); // 매초 상태 변경!
});
</code></pre>
<p><code>timer</code>를 구독하는 모든 컴포넌트가 <strong>매초 리렌더링</strong>됩니다.</p>
<h3>4.2 현재 timer 구독 현황</h3>
<pre><code class="language-tsx">// Timer.tsx - 필수 ✅
const timer = useGameStore(selectTimer);

// DrawingCanvas.tsx - 자동 제출용 ⚠️
const timer = useGameStore((state) =&gt; state.timer);

// GameEnd.tsx - 대기 시간 표시용 ⚠️
const timer = useGameStore((state) =&gt; state.timer);
</code></pre>
<p><code>DrawingCanvas</code>와 <code>GameEnd</code>가 매초 리렌더링됩니다.</p>
<h3>4.3 최적화 전략 1: 로직 분리</h3>
<p><code>DrawingCanvas</code>가 <code>timer</code>가 필요한 이유는 자동 제출 로직 때문입니다:</p>
<pre><code class="language-tsx">useEffect(() =&gt; {
  if (phase === 'DRAWING' &amp;&amp; timer === 0 &amp;&amp; hasTimerStartedRef.current) {
    // 자동 제출 로직
    getSocket().emit(SERVER_EVENTS.USER_DRAWING, { ... });
  }
}, [timer, phase, ...]);
</code></pre>
<p><strong>해결책: 로직을 별도 컴포넌트로 분리</strong></p>
<pre><code class="language-tsx">// AutoSubmitHandler.tsx - UI가 없는 로직 컴포넌트
const AutoSubmitHandler = () =&gt; {
  const timer = useGameStore(selectTimer);
  const phase = useGameStore(selectPhase);
  const roomId = useGameStore(selectRoomId);

  useEffect(() =&gt; {
    if (phase === 'DRAWING' &amp;&amp; timer === 0) {
      // 자동 제출
    }
  }, [timer, phase, roomId]);

  return null;  // UI 없음 → 리렌더링 비용 최소
};

// DrawingCanvas.tsx - timer 구독 제거
const DrawingCanvas = () =&gt; {
  // timer 구독 없이도 동작!
  return (
    &lt;&gt;
      &lt;AutoSubmitHandler /&gt;
      &lt;canvas ... /&gt;
    &lt;/&gt;
  );
};
</code></pre>
<h3>4.4 최적화 전략 2: 렌더링 범위 최소화</h3>
<p>타이머를 구독하는 컴포넌트의 크기를 최소화합니다:</p>
<pre><code class="language-tsx">// ❌ 전체 컴포넌트가 리렌더링
const BigComponent = () =&gt; {
  const timer = useGameStore(selectTimer);
  return (
    &lt;div&gt;
      &lt;Header /&gt;
      &lt;Timer value={timer} /&gt; {/* 타이머 */}
      &lt;HeavyCanvas /&gt; {/* 무거운 캔버스도 리렌더링 */}
      &lt;Sidebar /&gt;
    &lt;/div&gt;
  );
};

// ✅ 타이머만 리렌더링
const SmallTimerComponent = () =&gt; {
  const timer = useGameStore(selectTimer);
  return &lt;Timer value={timer} /&gt;;
};

const BigComponent = () =&gt; {
  return (
    &lt;div&gt;
      &lt;Header /&gt;
      &lt;SmallTimerComponent /&gt; {/* 이것만 매초 리렌더링 */}
      &lt;HeavyCanvas /&gt; {/* 리렌더링 안 함 */}
      &lt;Sidebar /&gt;
    &lt;/div&gt;
  );
};

</code></pre>
<hr>
<h2>5. Selector 최적화</h2>
<h3>5.1 인라인 vs 사전 정의</h3>
<pre><code class="language-tsx">// 인라인 selector - 매 렌더마다 새 함수 생성
const timer = useGameStore((state) =&gt; state.timer);

// 사전 정의된 selector - 같은 함수 재사용
export const selectTimer = (state: GameState) =&gt; state.timer;
const timer = useGameStore(selectTimer);
</code></pre>
<p>성능 차이는 미미하지만, 사전 정의가 권장되는 이유:</p>
<ol>
<li><strong>재사용성</strong>: 여러 컴포넌트에서 같은 selector 사용</li>
<li><strong>테스트 용이성</strong>: selector를 별도로 테스트 가능</li>
<li><strong>코드 일관성</strong>: 모든 selector가 한 곳에 모여있음</li>
</ol>
<h3>5.2 파생 상태와 <code>useMemo</code></h3>
<p>selector에서 계산이 필요한 경우:</p>
<pre><code class="language-tsx">// ❌ 매 렌더마다 filter 실행
const activeP = useGameStore((state) =&gt;
  state.players.filter((p) =&gt; p.isActive)
);

// ✅ useMemo로 메모이제이션
const players = useGameStore(selectPlayers);
const activePlayers = useMemo(
  () =&gt; players.filter((p) =&gt; p.isActive),
  [players]
);
</code></pre>
<hr>
<h2>6. 성능 측정하기</h2>
<h3>6.1 React DevTools Profiler</h3>
<ol>
<li>React DevTools 설치</li>
<li>Profiler 탭으로 이동</li>
<li>Record 버튼 클릭</li>
<li>앱 조작 (타이머 대기, 그림 그리기 등)</li>
<li>Record 중지 후 분석</li>
</ol>
<p><strong>확인할 것:</strong></p>
<ul>
<li>어떤 컴포넌트가 자주 렌더링되는가?</li>
<li>렌더링 시간이 오래 걸리는 컴포넌트는?</li>
<li>불필요한 리렌더링이 있는가?</li>
</ul>
<h3>6.2 커스텀 렌더 카운터</h3>
<p>개발 중 리렌더링을 추적하고 싶다면:</p>
<pre><code class="language-tsx">// hooks/useRenderCount.ts
export const useRenderCount = (componentName: string) =&gt; {
  const count = useRef(0);
  count.current++;

  useEffect(() =&gt; {
    console.log(`🔄 ${componentName}: ${count.current}번 렌더링`);
  });
};

// 사용
const Timer = () =&gt; {
  useRenderCount(&quot;Timer&quot;);
  // ...
};
</code></pre>
<h3>6.3 Why Did You Render 라이브러리</h3>
<p>더 상세한 분석이 필요하다면:</p>
<pre><code class="language-bash">npm install @welldone-software/why-did-you-render --save-dev
</code></pre>
<hr>
<h2>정리</h2>
<p>Zustand의 성능 최적화는 결국 &quot;누가 무엇을 구독하는가&quot;를 이해하는 것.</p>
<ol>
<li><strong>원시값</strong>은 값이 같으면 리렌더링 안 함</li>
<li><strong>객체/배열</strong>은 참조가 같아야 리렌더링 안 함</li>
<li><strong>새 객체를 만드는 selector</strong>는 <code>useShallow</code> 필수</li>
<li><strong>액션</strong>은 구독하지 말고 <code>getState()</code>로 가져오기</li>
<li><strong>고빈도 상태</strong>는 최소 범위로 구독</li>
</ol>
<!-- notionvc: 60efa45b-cd5d-480b-a551-32bb2e5ad4c8 -->