## 1. 변경 배경

프로젝트 초기에는 사용자 알림을 위해 `alert`를 사용하고 있었습니다.

하지만 사용성 측면에서 다음과 같은 문제가 있었습니다.

- **중요하지 않은 알림까지 alert로 표시**
    - 단순 안내 메시지에도 alert가 노출됨
- **인터랙션 방해**
    - alert는 사용자 입력을 강제로 차단하여 흐름을 끊음
- **전반적인 사용성 저하**
    - 게임/실시간 서비스 특성과 맞지 않음

이에 따라 알림 방식을 **toast UI 기반 알림**으로 변경했습니다.

---

## 2. Toast 알림 도입 목적

- 화면 조작을 **방해하지 않는 알림 방식**
- 프로젝트 디자인 톤에 맞는 **자체 toast 컴포넌트 사용**
- 알림 종류에 따라 다른 UI 제공
    - 경고 / 안내 / 성공 등
    - 색상, 아이콘, 스타일을 구분하여 가독성 향상

> 외부 라이브러리는 사용하지 않고,
> 
> 
> 프로젝트 디자인에 맞는 자체 toast 컴포넌트를 구현했습니다.
> 

---

## 3. Toast 메시지를 어떻게 띄울 것인가?

Toast UI를 구현한 뒤,  이 toast 메시지를 어디서, 어떻게 띄워야 하는지에 대한 설계가 필요했습니다.

### 요구사항

- 서버 이벤트(소켓 이벤트) 수신 시 toast를 띄워야 함
- 소켓 관리는 `useGameSocket` 커스텀 훅에서 이루어지고 있음
- toast 알림은:
    - 여러 개가 동시에 발생할 수 있음
    - 화면 일부가 아닌 앱 전역에 대해 발생
    - 순서대로 쌓여야 함

---

## 4. 전역 상태 관리가 필요한 이유

### 1) 커스텀 훅 구조상의 제약

- 서버 이벤트는 `useGameSocket` 훅 내부에서 처리
- 하지만:
    - 훅 내부에서 또 다른 훅을 조건적으로 호출할 수 없음
    - 단순히 toast 로직을 또 다른 커스텀 훅으로 분리하기 어려움

→ 전역에서 접근 가능한 상태 관리 필요

---

### 2) Toast의 특성

- 동시에 여러 toast가 발생할 수 있음 → 배열 형태 관리 필요
- 특정 toast를 관리할 필요 있음 → 식별자(id) 필요
- 페이지/컴포넌트와 무관하게 표시되어야 함 → 전역 UI 요소

→ 로컬 상태보다는 **전역 상태 관리가 더 적합**하다고 판단

---

## 5. Zustand를 이용한 Toast 전역 상태 관리

위 요구사항을 만족하기 위해 Zustand를 사용해 toast 전용 전역 상태를 구성했습니다.

### 상태 설계

- toast는 여러 개가 쌓일 수 있으므로 **배열로 관리**
- 각 toast를 개별적으로 제어하기 위해 **UUID 기반 id 부여**

### 주요 액션

- `addToast`
    - 새로운 toast 알림 추가
- `removeToast`
    - 특정 toast 알림 제거

---

### Toast Store 구현 코드

```tsx
interface ToastItem extends Toast {
  id: string;
}

interface ToastState {
  toasts: ToastItem[];
  addToast: (message: string, type: ToastType, duration?: number) => void;
  removeToast: (id: string) => void;
}

export const useToastStore = create<ToastState>()(
  devtools(
    (set) => ({
      toasts: [],
      addToast: (message, type, duration = 2000) =>
        set((state) => {
          const newToast = {
            id: crypto.randomUUID(),
            message,
            type,
            duration,
          };
          return { toasts: [...state.toasts, newToast] };
        }),
      removeToast: (id: string) =>
        set((state) => ({
          toasts: state.toasts.filter((t) => t.id !== id),
        })),
    }),
    { name: 'Toast Store' },
  ),
);

```

---

## 6. Toast 컴포넌트 적용 위치

- Toast는 앱 전역에서 표시되어야 하므로
- 모든 화면을 감싸는 AppLayout 컴포넌트에 배치

### 구조 개요

- `AppLayout`
    - 전역 UI 영역
    - `ToastContainer` 렌더링
- 각 화면/훅/소켓 이벤트에서는
    - `useToastStore().addToast()` 호출만 수행

→ UI 표현과 알림 트리거 로직을 명확히 분리

---

## 7. 정리

- `alert` → `toast` 전환으로 사용자 경험 개선
- 실시간 게임 특성에 맞는 **비차단형 알림 방식 도입**
- 라이브러리 없이 **자체 toast UI 구현**
- 전역 상태(Zustand)를 통해 소켓 이벤트, 페이지 이동 등 어디서든 동일한 방식으로 알림 처리 가능