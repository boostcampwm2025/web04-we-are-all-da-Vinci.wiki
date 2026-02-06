## 문제 상황

라운드가 끝나고 순위가 바뀔 때, **플레이어의 재미와 몰입도를 높이고 싶었습니다.**

단순히 순위를 보여주는 것보다, 순위가 변하는 과정을 시각적으로 보여주면 훨씬 더 게임스럽고 흥미진진할 것 같았습니다. 특히 "내가 몇 등으로 올라갔다!" 같은 순간을 부드러운 애니메이션으로 표현하고 싶었죠.

그래서 라운드 스탠딩에서 **기존 순위에서 새 순위로 바뀌는 듯한 UI**를 만들기로 했습니다.

시나리오는 이랬습니다:
1. 1라운드 종료 후 순위: `[Jay, Hanni, Mizi]`
2. 2라운드 스탠딩 화면 진입
3. 먼저 1라운드 순위를 보여줌
4. 1.5초 후 점수가 올라가면서 순위 재정렬 → `[Mizi, Jay, Hanni]`

**구현해보니... 순간이동했습니다. 😱**
```typescript
// 1.5초 후 새 순위로 상태 변경
setTimeout(() => {
  setDisplayResults(newResults);  // [Jay, Hanni, Mizi] → [Mizi, Jay, Hanni]
}, 1500);
```

React가 리렌더링하면서 리스트 순서가 바뀌는데, Mizi가 갑자기 **팡!** 하고 맨 위로 튀어 올라갔습니다.

부드럽게 슥- 올라가는 게 아니라, 순간이동하는 것처럼 보였어요.

<br />

## 🤔 왜 일반 방법으로는 안 될까?

### 시도 1: CSS transition

"그냥 CSS transition 쓰면 되지 않나?" 싶었습니다.
```css
.ranking-row {
  transition: all 0.7s ease;
}
```

**결과:** 여전히 순간이동 😢

**이유:** 리스트 **순서 변경**은 DOM 재배치라서 CSS transition이 작동하지 않습니다.

React가 리렌더링하면:
- `<div key="mizi">` 요소가 3번째 → 1번째 위치로 **즉시 이동**
- CSS는 이걸 "이동"이 아니라 그냥 "새로운 위치"로만 인식

<br />

### 시도 2: 위치를 직접 계산?

"그럼 각 요소의 `top` 값을 직접 계산해서 애니메이션 주면 되지 않을까?"
```typescript
// 이런 식으로...?
<div style={{ top: `${index * 80}px`, transition: 'top 0.7s' }}>
```

**문제점:**
- 모든 요소를 `position: absolute`로 만들어야 함
- 높이 계산이 복잡해짐
- 반응형 처리 어려움

너무 복잡하고 유지보수가 힘들 것 같았습니다.

<br />

## 💡 해결책: FLIP 기법

고민하다가 AI에게 물어보니 **"FLIP"** 이라는 애니메이션 기법을 추천해줬습니다.

**FLIP = First → Last → Invert → Play**

1. **First** → 이전 위치 저장
2. **Last** → 새로운 상태로 DOM 업데이트
3. **Invert** → 위치 차이 계산해서 시각적으로 원위치
4. **Play** → `transform` 제거하면서 부드럽게 이동

**핵심 아이디어:**  
DOM은 이미 바뀌었지만, `transform`으로 **시각적으로만** 천천히 움직이는 것처럼 속입니다. 🪄

<br />

## 🛠️ useFlipAnimation 구현

### 핵심 자료구조
```typescript
const rowRefs = useRef(new Map<string, HTMLDivElement>());
```

- `Map`: `socketId` → 각 플레이어 행의 DOM 요소를 저장
- 용도: "어떤 플레이어가 화면 어디에 있는지" 추적

<br />

### 함수 1: setRowRef - DOM 요소 등록
```typescript
const setRowRef = (key: string) => (el: HTMLDivElement | null) => {
  if (el) {
    rowRefs.current.set(key, el);
  } else {
    rowRefs.current.delete(key);
  }
};
```

**사용법:**
```tsx
<div ref={setRowRef(player.socketId)}>
  <StandingRow player={player} />
</div>
```

각 플레이어 카드의 실제 DOM을 Map에 저장합니다.

<br />

### 함수 2: playFlip - FLIP 애니메이션 실행
```typescript
const playFlip = (
  onUpdate: (next: PlayerScore[]) => void,  // setState 함수
  next: PlayerScore[],                      // 새로운 정렬된 데이터
) => {
  // FLIP 4단계 실행
}
```

<br />

## 📐 FLIP 4단계 상세 설명

### 1단계: FIRST (변경 전 위치 저장)
```typescript
const prevRects = new Map<string, DOMRect>();

rowRefs.current.forEach((el, id) => {
  prevRects.set(id, el.getBoundingClientRect());  // 현재 위치 저장
});
```

각 플레이어가 **지금 어디에 있는지** 기록합니다.

예: Mizi의 위치 = `{ top: 160px, ... }`

<br />

### 2단계: LAST (상태 업데이트)
```typescript
onUpdate(next);  // setDisplayResults(newResults)
```

React가 리렌더링하면서 DOM이 **새로운 순서로 즉시 재배치**됩니다.
```
기존: [Jay(0px), Hanni(80px), Mizi(160px)]
     ↓ setState 호출
새로: [Mizi(0px), Jay(80px), Hanni(160px)]  ← DOM은 이미 바뀜!
```

<br />

### 3단계: INVERT (역계산)
```typescript
requestAnimationFrame(() => {
  rowRefs.current.forEach((el, id) => {
    const prev = prevRects.get(id);  // 이전 위치
    const current = el.getBoundingClientRect();  // 현재 위치
    const dy = prev.top - current.top;  // 이동 거리
    
    // 시각적으로 원래 자리로 순간이동
    el.style.transform = `translateY(${dy}px)`;
    el.style.transition = 'transform 0s';
  });
});
```

**Mizi 기준:**
- 이전 위치: 160px (3등)
- 현재 위치: 0px (1등)
- 이동 거리: `160 - 0 = 160px`
- `transform: translateY(160px)` → 시각적으로 다시 160px 위치로

**핵심:** DOM은 0px에 있지만, 사용자 눈에는 여전히 160px에 있는 것처럼 보임

<br />

### 4단계: PLAY (애니메이션 재생)
```typescript
requestAnimationFrame(() => {
  rowRefs.current.forEach((el) => {
    el.style.transform = '';  // transform 제거
    el.style.transition = 'transform 700ms cubic-bezier(0.34,1.56,0.64,1)';
  });
});
```

`transform`을 제거하면 DOM 원래 위치(0px)로 **0.7초 동안 부드럽게 이동**합니다.

<br />

## 🎬 실제 작동 예시

**Mizi가 3등(y=160px) → 1등(y=0px)으로 올라갈 때:**
```
1. FIRST:   "Mizi는 지금 160px에 있어" 기록
2. LAST:    setState() → DOM이 0px로 재배치 (순간이동!)
3. INVERT:  transform: translateY(160px) 
            → "어? 아직 160px에 있는 것처럼 보여"
4. PLAY:    transform: '' 
            → 0.7초 동안 160px → 0px로 슥- 이동
```

사용자 눈에는 "Mizi가 위로 슥- 올라가는 것"처럼 보이지만, 실제로는:
1. DOM은 이미 위에 있고 (LAST)
2. `transform`으로 잠깐 아래에 있는 것처럼 속이고 (INVERT)
3. `transform` 제거하면서 원래 위치로 돌아가는 것 (PLAY)

<br />

## 📝 사용 예시
```typescript
const { setRowRef, playFlip } = useFlipAnimation();
const [displayResults, setDisplayResults] = useState<PlayerScore[]>([]);

// 1.5초 후 순위 정렬
useEffect(() => {
  const timer = setTimeout(() => {
    playFlip(setDisplayResults, newResults);  // ← 이제 부드럽게 이동!
  }, 1500);
  
  return () => clearTimeout(timer);
}, [newResults]);

// 렌더링
return (
  <div>
    {displayResults.map((player) => (
      <div key={player.socketId} ref={setRowRef(player.socketId)}>
        <StandingRow player={player} />
      </div>
    ))}
  </div>
);
```

<br />

## ⚠️ 주의사항

### requestAnimationFrame을 2번 호출하는 이유
```typescript
requestAnimationFrame(() => {
  // INVERT: transform 적용
  el.style.transform = `translateY(${dy}px)`;
  
  requestAnimationFrame(() => {
    // PLAY: transform 제거
    el.style.transform = '';
  });
});
```

**왜 2번?**

1번째 rAF: 브라우저에게 "다음 프레임에 transform 적용해줘"  
2번째 rAF: 브라우저에게 "그다음 프레임에 transform 제거해줘"

→ 같은 프레임에서 적용하고 제거하면 브라우저가 변화를 감지하지 못해 transition이 작동 안 함!

<br />

## 💡 배운 점

**리스트 순서 변경은 특별하다**

일반 CSS transition으로는 불가능하고, FLIP 같은 기법이 필요합니다.

**transform의 힘**

DOM 위치는 바뀌었지만 `transform`으로 시각적으로만 조작할 수 있다는 게 신기했습니다.

**타이밍이 중요하다**

INVERT와 PLAY를 각각 다른 프레임에서 실행해야 브라우저가 변화를 감지하고 transition을 적용합니다.

"순간이동"에서 "부드러운 이동"으로 바꾸는 과정에서, 애니메이션은 단순히 CSS만의 문제가 아니라 **DOM 조작 타이밍과 브라우저 렌더링 원리**를 이해해야 한다는 걸 배웠습니다! 🎉




https://github.com/user-attachments/assets/be1560b9-06d6-4835-a96e-4ead38ca530f



<br />

## 📚 참고 자료

- [GSAP Flip Plugin](https://gsap.com/docs/v3/Plugins/Flip/)
- FLIP 기법은 라이브러리 없이도 구현 가능하지만, 복잡한 애니메이션은 GSAP 같은 라이브러리 사용 권장