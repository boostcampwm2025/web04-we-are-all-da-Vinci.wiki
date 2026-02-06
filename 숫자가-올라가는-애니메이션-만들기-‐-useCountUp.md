## 왜 만들었나?

게임에서 라운드 결과를 보여줄 때, 점수가 그냥 바로 바뀌는 것보다 **점점 올라가는 애니메이션**을 넣으면 더 재미있을 것 같았습니다.

예를 들어
- `0점` → `1250점`으로 바로 바뀌는 것보다
- `0 → 100 → 500 → 1000 → 1250` 이렇게 숫자가 증가하는 게 훨씬 더 역동적으로 느껴집니다.

지난주에 `requestAnimationFrame`(rAF)을 사용해봤으니, 원하는 시간 동안 숫자가 점진적으로 올라가도록 구현하면 가능하겠다고 판단했습니다.

<br />

## 🛠️ 구현 아이디어

**핵심 개념:**
- 시작 점수(`start`) → 끝 점수(`end`)
- 애니메이션 시간(`duration`, ms)
- 점수가 `start → end`로 자연스럽게 증가
```typescript
const [count, setCount] = useState(start); // 현재 표시할 점수 상태
```

위 상태를 기준으로 rAF 루프 안에서 **경과 시간**과 **진행도**를 계산합니다.

<br />

## ✨ Easing 곡선 적용

처음에는 단순히 일정한 속도로 숫자가 증가하도록 구현했지만, 실제로는 숫자가 갑자기 확 올라가거나 멈추는 느낌이 들어 자연스럽지 않았습니다.

AI 리뷰를 참고하고 여러 실험을 해본 결과, easeOutQuad를 적용하면 훨씬 부드러운 애니메이션을 만들 수 있다는 것을 알게 되었습니다.

#### 왜 easeOutQuad를 선택했나?

> outQuad는 시작은 빠르게, 끝으로 갈수록 천천히 증가하는 곡선

- 점수가 목표치에 가까워질수록 천천히 멈추기 때문에, 플레이어가 점수 변화 과정을 직관적으로 느낄 수 있음

- 단순 선형 증가보다 더 역동적이고 자연스러운 상승감을 제공

- 게임에서 점수 애니메이션은 빠르게 증가하다가 끝에서 부드럽게 멈추는 느낌이 가장 적합했음


<img width="221" height="208" alt="image" src="https://github.com/user-attachments/assets/9b73912a-b5e2-4e00-8a9f-2f6ee693c814" />





**easeOutQuad 공식**
```typescript
const eased = 1 - (1 - progress) * (1 - progress);
```

이 수식을 적용하면
- `progress = 0` → `eased = 0` (시작)
- `progress = 0.5` → `eased = 0.75` (빠르게 증가)
- `progress = 1` → `eased = 1` (천천히 도달)

<br />

## 📝 전체 코드
```typescript
import { useEffect, useState } from 'react';

export const useCountUp = (
  start: number,
  end: number,
  duration = 1000,
  delay = 0,
) => {
  const [count, setCount] = useState(start);

  useEffect(() => {
    const timeout = setTimeout(() => {
      setCount(start);
      const startTime = Date.now(); // 애니메이션 시작 시각
      const diff = end - start; // 총 이동해야 할 값

      const animate = () => {
        const elapsed = Date.now() - startTime; // 경과 시간
        const progress = Math.min(elapsed / duration, 1); // 진행도 (0~1)
        const eased = 1 - (1 - progress) * (1 - progress); // easeOutQuad
        setCount(start + eased * diff);

        if (progress < 1) requestAnimationFrame(animate);
      };

      requestAnimationFrame(animate);
    }, delay);

    return () => clearTimeout(timeout);
  }, [start, end, duration, delay]);

  return count;
};
```

<br />

## 작동 원리

### 1. 초기 상태 설정
```typescript
const [count, setCount] = useState(start);
```
화면에 표시될 현재 점수를 상태로 관리합니다.

### 2. 애니메이션 시작
```typescript
const startTime = Date.now();
const diff = end - start;
```
- 애니메이션 시작 시각을 기록
- 총 이동해야 할 값(`diff`)을 계산

### 3. 매 프레임마다 업데이트
```typescript
const animate = () => {
  const elapsed = Date.now() - startTime; // 얼마나 시간이 지났나?
  const progress = Math.min(elapsed / duration, 1); // 진행도 (0~1)
  const eased = 1 - (1 - progress) * (1 - progress); // easing 적용
  setCount(start + eased * diff); // 점수 업데이트

  if (progress < 1) requestAnimationFrame(animate); // 계속 반복
};
```

**예시:**
- `start = 0`, `end = 1000`, `duration = 1000ms`
- 500ms 경과 → `progress = 0.5` → `eased = 0.75` → `count = 750`
- 1000ms 경과 → `progress = 1` → `eased = 1` → `count = 1000`

### 4. delay 옵션
```typescript
setTimeout(() => { ... }, delay);
```
필요하면 애니메이션 시작을 지연시킬 수 있습니다.

<br />

## 🎮 사용 예시
```typescript
const RoundStanding = ({ score }: { score: number }) => {
  const displayScore = useCountUp(0, score, 1000, 500);
  
  return <div>점수: {Math.round(displayScore)}</div>;
};
```

- `0`부터 시작
- `score`까지 1초 동안 증가
- 0.5초 후 시작

<br />

## 결과



https://github.com/user-attachments/assets/ceedb925-c1c5-476d-a5b6-30a19aaf1ea4



https://private-user-images.githubusercontent.com/112786665/539231697-239ca69d-969f-40df-b8f0-30ec5aace151.mp4

숫자가 처음에는 빠르게 올라가다가 목표 점수에 가까워질수록 천천히 증가하면서 부드럽게 멈춥니다.

easing 곡선을 적용하니 단순히 일정한 속도로 증가하는 것보다 훨씬 자연스럽고 게임스러운 느낌이 났습니다! 🎉