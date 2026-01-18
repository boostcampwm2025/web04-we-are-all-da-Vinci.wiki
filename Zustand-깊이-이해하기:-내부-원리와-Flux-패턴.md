
>💡 <strong>이 글에서 다루는 내용</strong>
><ul>
><li>상태 관리가 왜 필요한지</li>
><li>Flux 패턴의 탄생 배경과 핵심 개념</li>
><li>Zustand가 Flux를 어떻게 단순화했는지</li>
><li>Zustand 내부 구현 원리 분석

</ul>
<h2>들어가며</h2>
<p>실시간 멀티 플레이어 유사하게 그림그리기 게임인 ‘우리 모두 다빈치’를 React로 개발하면서 소켓으로 받은 게임 상태를 프론트엔드에서 처리해야하는 과제가 있었습니다.</p>
<p>게임 특성상 하나의 페이지 위에서 각 페이즈에 따라 적합한 컴포넌트가 렌더되고 이에 맞는 상태를 업데이트해야했습니다.</p>
<p>리액트는 독립적인 컴포넌트 단위로 구성되어 있습니다. useState hook을 사용하여 하나의 컴포넌트에서 상태를 관리하고 props를 통해 부모-자식 간에 상태를 전파할 수 있습니다.</p>
<p>상태가 시작된 지점과 어떤 컴포넌트를 거쳐가는지, 모든 흐름을 이해하고 기억한다면 useState와 props를 사용하는데 무리가 없지만 한 page 내에서 phase에 따라 여러 개의 컴포넌트가 독립적으로 렌더링되야하는 프로젝트 특성상 전역적으로 상태를 관리하고 각 페이즈에 적절한 데이터만 전달하는 형식으로 설계하는 것이 필요하다고 생각했습니다.</p>
<p>여러 상태관리 툴을 비교했고, Recoil과 Jotai는 Context, Provider 그리고 Hook을 기반으로 가능한 작은 상태를 효율적으로 관리하는데 반해 Zustand는 Redux와 비슷하게 하나의 큰 스토어를 기반으로 상태를 관리합니다.</p>
<p>이 글에서는 Zustand를 제대로 이해하고 활용하기 위해, 그 뿌리가 되는 <strong>Flux 패턴</strong>부터 살펴보고, Zustand를 공부해보겠습니다.</p>
<h2><strong>1. 왜 상태 관리가 어려운가?</strong></h2>
<p>Facebook(현 Meta)이 Flux 패턴을 만들기 전, 많은 프레임워크들은 <strong>양방향 데이터 바인딩</strong>을 사용했습니다.</p>
<h3>1.1 양방향 데이터 바인딩의 문제</h3>
<p>Facebook(현 Meta)이 Flux 패턴을 만들기 전, 주로 <strong>양방향 데이터 바인딩</strong>을 사용했습니다.</p>
<pre><code>Model ⟷ View
</code></pre>
<p>언뜻 보면 편리해 보입니다. 모델이 바뀌면 뷰가 업데이트되고, 뷰에서 사용자 입력이 있으면 모델이 바뀌니까요. 하지만 애플리케이션이 커지면 문제가 발생합니다.</p>
<pre><code>Model A ⟷ View 1
    ↕
Model B ⟷ View 2
    ↕
Model C ⟷ View 3
</code></pre>
<p>모델과 뷰가 서로 복잡하게 연결되면, <strong>어떤 변경이 어디서 시작되어 어디에 영향을 미치는지</strong> 추적하기 어려워집니다.</p>
<h3><strong>1.2 해결책: 단방향 데이터 흐름</strong></h3>
<p>Facebook 엔지니어들은 이 문제를 해결하기 위해 데이터가 <strong>한 방향으로만 흐르도록</strong> 강제하는 아키텍처를 고안했습니다. 이것이 바로 <strong>Flux 패턴</strong>입니다.</p>
<h2><strong>2. Flux 패턴이란?</strong></h2>
<p>Flux는 다음 네 가지 요소로 구성됩니다:</p>
<pre><code class="language-mermaid">graph LR
    A[Action] --&gt; B[Dispatcher]
    B --&gt; C[Store]
    C --&gt; D[View]
    D --&gt;|User Interaction| A

</code></pre>

구성 요소 | 역할 | 비유
-- | -- | --
Action | "무엇을 할지" 설명하는 객체 | 주문서
Dispatcher | 모든 액션을 받아 스토어로 전달 | 주방 관리자
Store | 상태와 비즈니스 로직 보관 | 주방 (실제 요리하는 곳)
View | 상태를 화면에 표시 | 서빙된 음식


<p>차이점은 <strong>명시성 vs 암묵성</strong>입니다. <strong>Redux는 모든 것을 명시적으로 선언하고, Zustand는 필요한 것만 드러냅니다.</strong></p>
<hr>
<h2>4. Zustand 내부 들여다보기</h2>
<h3>4.1 create 함수의 비밀</h3>
<p>Zustand의 <code>create</code> 함수가 반환하는 것은 <strong>React Hook이면서 동시에 Store</strong>입니다. 어떻게 가능할까요?</p>
<pre><code class="language-tsx">// 간략화된 Zustand 내부 구현
const createStore = (createState) =&gt; {
  let state; // 현재 상태
  const listeners = new Set(); // 구독자 목록

  // 상태 업데이트 함수
  const setState = (partial) =&gt; {
    // partial이 함수면 실행, 객체면 그대로 사용
    const nextState = typeof partial === &quot;function&quot; ? partial(state) : partial;

    // 실제로 변경되었는지 확인
    if (!Object.is(nextState, state)) {
      state = { ...state, ...nextState }; // 얕은 병합
      listeners.forEach((listener) =&gt; listener(state)); // 구독자들에게 알림
    }
  };

  // 현재 상태 반환
  const getState = () =&gt; state;

  // 구독 등록
  const subscribe = (listener) =&gt; {
    listeners.add(listener);
    return () =&gt; listeners.delete(listener); // 구독 해제 함수 반환
  };

  // 초기 상태 생성 (createState 함수에 set, get 전달)
  state = createState(setState, getState);

  return { setState, getState, subscribe };
};

</code></pre>
<h3>4.2 핵심 메커니즘 분석</h3>
<p><strong>① <code>set</code> 함수와 얕은 병합</strong></p>
<pre><code class="language-jsx">set({ count: 1 }); // 기존 상태와 병합됨
// { name: 'test', count: 0 } → { name: 'test', count: 1 }
</code></pre>
<p>Redux에서는 항상 전체 상태를 반환해야 했지만, Zustand는 변경할 부분만 전달합니다.</p>
<p><strong>② <code>Object.is()</code> 비교</strong></p>
<pre><code class="language-jsx">Object.is(1, 1); // true
Object.is({}, {}); // false (다른 참조)
Object.is(state, state); // true (같은 참조)
</code></pre>
<p>상태가 실제로 변경되었는지 참조 동등성으로 확인합니다. 이것이 불변성(Immutability)이 중요한 이유입니다.</p>
<p><strong>③ 구독 패턴</strong></p>
<pre><code class="language-jsx">// 컴포넌트가 마운트될 때
const unsubscribe = store.subscribe((state) =&gt; {
  // 상태가 변경되면 이 콜백이 호출됨
  forceRerender();
});

// 컴포넌트가 언마운트될 때
unsubscribe();
</code></pre>
<h3>4.3 React와의 연결</h3>
<p>Zustand가 React Hook으로 동작하는 비밀은 <code>useSyncExternalStore</code>에 있습니다:</p>
<pre><code class="language-tsx">// 실제 Zustand의 useStore 구현 (간략화)
const useStore = (selector) =&gt; {
  return useSyncExternalStore(
    store.subscribe, // 구독 함수
    () =&gt; selector(store.getState()) // 스냅샷 가져오기
  );
};
</code></pre>
<p><code>useSyncExternalStore</code>는 React 18에서 도입된 Hook으로, 외부 저장소를 React와 안전하게 동기화합니다.</p>
<hr>
<h2>5. 공식 문서가 권장하는 패턴</h2>
<p>Zustand 공식 문서에서는 다음 세 가지를 권장합니다:</p>
<h3>5.1 단일 스토어</h3>
<blockquote>
<p>&quot;Your application's global state should be located in a single Zustand store.&quot;</p>
</blockquote>
<pre><code class="language-jsx">// ✅ 권장: 하나의 스토어
const useStore = create((set) =&gt; ({
  user: null,
  theme: &quot;light&quot;,
  setUser: (user) =&gt; set({ user }),
  setTheme: (theme) =&gt; set({ theme }),
}));
</code></pre>
<p>애플리케이션이 커지면 <strong>Slices 패턴</strong>으로 분리할 수 있습니다.</p>
<h3>5.2 <code>set</code>/<code>setState</code>로만 업데이트</h3>
<blockquote>
<p>&quot;Always use set (or setState) to perform updates to your store.&quot;</p>
</blockquote>
<pre><code class="language-jsx">// ❌ 잘못된 방법: 직접 수정
state.count = 1;

// ✅ 올바른 방법: set 사용
set({ count: 1 });
</code></pre>
<p><code>set</code>을 사용해야 구독자들에게 변경이 알려집니다.</p>
<h3>5.3 액션을 스토어에 함께 정의</h3>
<blockquote>
<p>&quot;These store actions can be added directly to the store.&quot;</p>
</blockquote>
<pre><code class="language-jsx">const useStore = create((set) =&gt; ({
  count: 0,
  // 액션도 상태와 함께 정의
  increment: () =&gt; set((state) =&gt; ({ count: state.count + 1 })),
  decrement: () =&gt; set((state) =&gt; ({ count: state.count - 1 })),
}));
</code></pre>
<hr>
<h2>6. 정리</h2>
<h3>Zustand가 특별한 이유</h3>
<ol>
<li><strong>Flux의 장점은 유지</strong>: 단방향 데이터 흐름, 예측 가능한 상태 변경</li>
<li><strong>보일러플레이트 제거</strong>: Action Types, Dispatcher, Reducers 불필요</li>
<li><strong>React 친화적</strong>: Hook으로 자연스럽게 사용</li>
<li><strong>작은 번들 크기</strong>: ~1KB (gzipped)</li>
<li><strong>Provider 불필요</strong>: Context API와 달리 래퍼 컴포넌트가 없음</li>
</ol>
<h3>핵심 개념 요약</h3>
<pre><code class="language-mermaid">graph TB
    subgraph &quot;Zustand의 핵심&quot;
        A[State] --&gt;|set으로만 변경| B[Immutable Update]
        B --&gt; C[Listeners에게 알림]
        C --&gt; D[Selector로 필터링]
        D --&gt; E[필요한 컴포넌트만 리렌더]
    end

</code></pre>
<hr>
<h2>참고 자료</h2>
<ul>
<li><a href="https://zustand.docs.pmnd.rs/">Zustand 공식 문서</a></li>
<li><a href="https://facebookarchive.github.io/flux/">Flux 아키텍처 소개 - Facebook</a></li>
<li><a href="https://react.dev/reference/react/useSyncExternalStore">useSyncExternalStore - React 문서</a></li>
</ul>
<!-- notionvc: 9c0be040-1a27-4f45-9ec5-5c3ab670ada8 --><aside>
💡

**이 글에서 다루는 내용**

- 상태 관리가 왜 필요한지
- Flux 패턴의 탄생 배경과 핵심 개념
- Zustand가 Flux를 어떻게 단순화했는지
- Zustand 내부 구현 원리 분석
</aside>

## 들어가며

실시간 멀티 플레이어 유사하게 그림그리기 게임인 ‘우리 모두 다빈치’를 React로 개발하면서 소켓으로 받은 게임 상태를 프론트엔드에서 처리해야하는 과제가 있었습니다.

게임 특성상 하나의 페이지 위에서 각 페이즈에 따라 적합한 컴포넌트가 렌더되고 이에 맞는 상태를 업데이트해야했습니다.

리액트는 독립적인 컴포넌트 단위로 구성되어 있습니다. useState hook을 사용하여 하나의 컴포넌트에서 상태를 관리하고 props를 통해 부모-자식 간에 상태를 전파할 수 있습니다.

상태가 시작된 지점과 어떤 컴포넌트를 거쳐가는지, 모든 흐름을 이해하고 기억한다면 useState와 props를 사용하는데 무리가 없지만 한 page 내에서 phase에 따라 여러 개의 컴포넌트가 독립적으로 렌더링되야하는 프로젝트 특성상 전역적으로 상태를 관리하고 각 페이즈에 적절한 데이터만 전달하는 형식으로 설계하는 것이 필요하다고 생각했습니다.

여러 상태관리 툴을 비교했고, Recoil과 Jotai는 Context, Provider 그리고 Hook을 기반으로 가능한 작은 상태를 효율적으로 관리하는데 반해 Zustand는 Redux와 비슷하게 하나의 큰 스토어를 기반으로 상태를 관리합니다.

이 글에서는 Zustand를 제대로 이해하고 활용하기 위해, 그 뿌리가 되는 **Flux 패턴**부터 살펴보고, Zustand를 공부해보겠습니다.

## **1. 왜 상태 관리가 어려운가?**

Facebook(현 Meta)이 Flux 패턴을 만들기 전, 많은 프레임워크들은 **양방향 데이터 바인딩**을 사용했습니다.

### 1.1 양방향 데이터 바인딩의 문제

Facebook(현 Meta)이 Flux 패턴을 만들기 전, 주로 **양방향 데이터 바인딩**을 사용했습니다.

```
Model ⟷ View
```

언뜻 보면 편리해 보입니다. 모델이 바뀌면 뷰가 업데이트되고, 뷰에서 사용자 입력이 있으면 모델이 바뀌니까요. 하지만 애플리케이션이 커지면 문제가 발생합니다.

```
Model A ⟷ View 1
    ↕
Model B ⟷ View 2
    ↕
Model C ⟷ View 3
```

모델과 뷰가 서로 복잡하게 연결되면, **어떤 변경이 어디서 시작되어 어디에 영향을 미치는지** 추적하기 어려워집니다.

### **1.2 해결책: 단방향 데이터 흐름**

Facebook 엔지니어들은 이 문제를 해결하기 위해 데이터가 **한 방향으로만 흐르도록** 강제하는 아키텍처를 고안했습니다. 이것이 바로 **Flux 패턴**입니다.

## **2. Flux 패턴이란?**

Flux는 다음 네 가지 요소로 구성됩니다:

```mermaid
graph LR
    A[Action] --> B[Dispatcher]
    B --> C[Store]
    C --> D[View]
    D -->|User Interaction| A

```

| 구성 요소 | 역할 | 비유 |
| --- | --- | --- |
| **Action** | "무엇을 할지" 설명하는 객체 | 주문서 |
| **Dispatcher** | 모든 액션을 받아 스토어로 전달 | 주방 관리자 |
| **Store** | 상태와 비즈니스 로직 보관 | 주방 (실제 요리하는 곳) |
| **View** | 상태를 화면에 표시 | 서빙된 음식 |

### **2.2 왜 "단방향"인가?**

핵심은 **역방향 흐름이 없다**는 것입니다:

- View는 Store를 직접 수정하지 않습니다
- View가 무언가 변경하고 싶으면, 반드시 Action을 발생시킵니다
- Action → Dispatcher → Store → View 순서가 항상 지켜집니다

이렇게 하면 버그가 발생했을 때 **데이터 흐름을 따라가면** 원인을 찾을 수 있습니다.

### 2.3 Flux의 한계

Flux는 역할을 분리해 데이터흐름이 명확해져서 좋은 아이디어였지만, 실제 구현은 번거로웠습니다:

```jsx
// 전통적인 Flux 스타일 (장황함)
const ADD_TODO = "ADD_TODO";

// Action Creator
function addTodo(text) {
  return {
    type: ADD_TODO,
    payload: { text }, 
  };
}

// Dispatcher에 등록된 콜백
TodoStore.dispatchToken = Dispatcher.register((action) => {
  switch (action.type) {
    case ADD_TODO:
      _todos.push(action.payload.text);
      TodoStore.emitChange();
      break;
  }
});

// 사용
Dispatcher.dispatch(addTodo("코딩 테스트문제 풀기"));
```

하나의 상태를 변경하기 위해 많은 보일러플레이트 코드가 필요하다는 단점이 있습니다.

## 3. Zustand: Flux의 현대적 재해석

### 3.1 Zustand의 철학

Zustand 공식 문서에서는 이렇게 설명합니다:

> "In Zustand, state can be updated without the use of dispatched actions and reducers found in other Flux libraries."
> 
> 
> (Zustand에서는 다른 Flux 라이브러리에서 볼 수 있는 dispatch된 액션과 리듀서 없이 상태를 업데이트할 수 있습니다.)
> 

즉, Zustand는 Flux의 **핵심 아이디어(단방향 흐름, 예측 가능한 상태 변경)**는 유지하면서, 불필요한 복잡성(Dispatcher, Action Types, Reducers)은 제거했습니다.

### 3.2 Flux vs Zustand 비교

```jsx
// Redux (전통적 Flux 구현)
// 1. Action Type 정의
const INCREMENT = "INCREMENT";

// 2. Action Creator
const increment = () => ({ type: INCREMENT });

// 3. Reducer
const counterReducer = (state = 0, action) => {
  switch (action.type) {
    case INCREMENT:
      return state + 1;
    default:
      return state;
  }
};

// 4. Store 생성
const store = createStore(counterReducer);

// 5. 사용
store.dispatch(increment());

```

```jsx
// Zustand
import { create } from "zustand";

const useCounter = create((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 })),
}));

// 사용
const { count, increment } = useCounter();

```

액션과 리듀서가 사라지니 더 직관적이고 코드가 줄어드는 효과를 볼 수 있습니다!

### 3.3 그래도 Flux인가?

네, 맞습니다. Zustand는 넓은 의미에서 Flux 패턴을 따릅니다:

| Flux 개념 | Zustand 대응 |
| --- | --- |
| Action | 스토어 내 함수 호출 (암묵적) |
| Dispatcher | `set` 함수 |
| Store | `create()`로 생성된 스토어 |
| View | `useStore()`로 구독하는 컴포넌트 |

차이점은 **명시성 vs 암묵성**입니다. **Redux는 모든 것을 명시적으로 선언하고, Zustand는 필요한 것만 드러냅니다.**

---

## 4. Zustand 내부 들여다보기

### 4.1 create 함수의 비밀

Zustand의 `create` 함수가 반환하는 것은 **React Hook이면서 동시에 Store**입니다. 어떻게 가능할까요?

```tsx
// 간략화된 Zustand 내부 구현
const createStore = (createState) => {
  let state; // 현재 상태
  const listeners = new Set(); // 구독자 목록

  // 상태 업데이트 함수
  const setState = (partial) => {
    // partial이 함수면 실행, 객체면 그대로 사용
    const nextState = typeof partial === "function" ? partial(state) : partial;

    // 실제로 변경되었는지 확인
    if (!Object.is(nextState, state)) {
      state = { ...state, ...nextState }; // 얕은 병합
      listeners.forEach((listener) => listener(state)); // 구독자들에게 알림
    }
  };

  // 현재 상태 반환
  const getState = () => state;

  // 구독 등록
  const subscribe = (listener) => {
    listeners.add(listener);
    return () => listeners.delete(listener); // 구독 해제 함수 반환
  };

  // 초기 상태 생성 (createState 함수에 set, get 전달)
  state = createState(setState, getState);

  return { setState, getState, subscribe };
};

```

### 4.2 핵심 메커니즘 분석

**① `set` 함수와 얕은 병합**

```jsx
set({ count: 1 }); // 기존 상태와 병합됨
// { name: 'test', count: 0 } → { name: 'test', count: 1 }
```

Redux에서는 항상 전체 상태를 반환해야 했지만, Zustand는 변경할 부분만 전달합니다.

**② `Object.is()` 비교**

```jsx
Object.is(1, 1); // true
Object.is({}, {}); // false (다른 참조)
Object.is(state, state); // true (같은 참조)
```

상태가 실제로 변경되었는지 참조 동등성으로 확인합니다. 이것이 불변성(Immutability)이 중요한 이유입니다.

**③ 구독 패턴**

```jsx
// 컴포넌트가 마운트될 때
const unsubscribe = store.subscribe((state) => {
  // 상태가 변경되면 이 콜백이 호출됨
  forceRerender();
});

// 컴포넌트가 언마운트될 때
unsubscribe();
```

### 4.3 React와의 연결

Zustand가 React Hook으로 동작하는 비밀은 `useSyncExternalStore`에 있습니다:

```tsx
// 실제 Zustand의 useStore 구현 (간략화)
const useStore = (selector) => {
  return useSyncExternalStore(
    store.subscribe, // 구독 함수
    () => selector(store.getState()) // 스냅샷 가져오기
  );
};
```

`useSyncExternalStore`는 React 18에서 도입된 Hook으로, 외부 저장소를 React와 안전하게 동기화합니다.

---

## 5. 공식 문서가 권장하는 패턴

Zustand 공식 문서에서는 다음 세 가지를 권장합니다:

### 5.1 단일 스토어

> "Your application's global state should be located in a single Zustand store."
> 

```jsx
// ✅ 권장: 하나의 스토어
const useStore = create((set) => ({
  user: null,
  theme: "light",
  setUser: (user) => set({ user }),
  setTheme: (theme) => set({ theme }),
}));
```

애플리케이션이 커지면 **Slices 패턴**으로 분리할 수 있습니다.

### 5.2 `set`/`setState`로만 업데이트

> "Always use set (or setState) to perform updates to your store."
> 

```jsx
// ❌ 잘못된 방법: 직접 수정
state.count = 1;

// ✅ 올바른 방법: set 사용
set({ count: 1 });
```

`set`을 사용해야 구독자들에게 변경이 알려집니다.

### 5.3 액션을 스토어에 함께 정의

> "These store actions can be added directly to the store."
> 

```jsx
const useStore = create((set) => ({
  count: 0,
  // 액션도 상태와 함께 정의
  increment: () => set((state) => ({ count: state.count + 1 })),
  decrement: () => set((state) => ({ count: state.count - 1 })),
}));
```

---

## 6. 정리

### Zustand가 특별한 이유

1. **Flux의 장점은 유지**: 단방향 데이터 흐름, 예측 가능한 상태 변경
2. **보일러플레이트 제거**: Action Types, Dispatcher, Reducers 불필요
3. **React 친화적**: Hook으로 자연스럽게 사용
4. **작은 번들 크기**: ~1KB (gzipped)
5. **Provider 불필요**: Context API와 달리 래퍼 컴포넌트가 없음

### 핵심 개념 요약

```mermaid
graph TB
    subgraph "Zustand의 핵심"
        A[State] -->|set으로만 변경| B[Immutable Update]
        B --> C[Listeners에게 알림]
        C --> D[Selector로 필터링]
        D --> E[필요한 컴포넌트만 리렌더]
    end

```

---

## 참고 자료

- [[Zustand 공식 문서](https://zustand.docs.pmnd.rs/)](https://zustand.docs.pmnd.rs/)
- [[Flux 아키텍처 소개 - Facebook](https://facebookarchive.github.io/flux/)](https://facebookarchive.github.io/flux/)
- [[useSyncExternalStore - React 문서](https://react.dev/reference/react/useSyncExternalStore)](https://react.dev/reference/react/useSyncExternalStore)