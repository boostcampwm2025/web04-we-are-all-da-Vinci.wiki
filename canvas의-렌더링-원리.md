## Canvas를 선택하게 된 배경

게임 기획 상, 플레이어가 마우스를 이용해 자유롭게 그림을 그리는 기능이 필요했다.  
이 기능은 단순히 도형을 배치하는 수준이 아니라,  마우스 이동에 따라 실시간으로 선이 그려지고 즉각적으로 화면에 반영되는 인터랙션이 핵심이었다.

처음에는 DOM 요소나 SVG 기반 구현도 고려했지만, 다수의 선분이 빠르게 갱신되는 구조에서는 성능 부담이 커질 수 있고 렌더링 흐름을 직접 제어하기 어렵다고 판단했다.

그래서 픽셀 단위로 화면을 제어할 수 있는 Canvas를 선택했고,  단순한 사용을 넘어서 Canvas가 어떻게 렌더링되는지와 내부 동작 원리를 이해할 필요가 있다고 느꼈다.

이를 위해 Canvas가 메모리를 사용하고  JavaScript 코드가 화면에 표시되는 과정을 중심으로 렌더링 구조부터 정리했다.

<br />


## canvas 렌더링

> 💡 JavaScript로 메모리의 픽셀 배열을 직접 수정 → 화면 표시

### **1단계 - Canvas 생성**

```html
<canvas id="myCanvas" width="400" height="400"></canvas>
```

브라우저

- HTMLCanvasElement DOM 객체 생성
- width: 400, height: 400 저장
- 화면에 빈 영역 표시

<img width="500" alt="image" src="https://github.com/user-attachments/assets/7cba2199-ef80-49f1-ab3d-5eb7382ad60e" />

<br /><br />

### **2단계 - 그리기 도구 얻기**


> Canvas는 공간만 제공하고, 실제로 그림을 그리는 건 CanvasRenderingContext라는 친구가 한다


- Context란?
    
    어떠한 작업을 하기 위해 필요한 정보를 가지고 있는 것을 Context라고 통칭해 부른다
    

```jsx
const ctx = canvas.getContext('2d');
```

> 🖌️ Canvas의 픽셀을 조작하는 메서드와 상태 등을 담은 JavaScript 객체

<img width="1200" alt="image" src="https://github.com/user-attachments/assets/5cdb5ef8-0293-47f3-a8c0-aa0b4a425f02" />


**getContext('2d') 호출 시 내부 동작**

1. **비트맵 버퍼 메모리** 할당
    - 크기: 400× 400 × 4 =  640,000 바이트 할당
    - 각 픽셀: RGBA 4바이트
    - [R, G, B, A, R, G, B, A, R, G, B, A, ...]
2. 초기화
    - 모든 픽셀 = (0, 0, 0, 0) 투명
3. CanvasRenderingContext2D 객체3단계: 그리기 명령 반환

**(참고)** Canvas는 여러가지 방식의 그래픽을 그릴 수 있게 지원한다

    
[궁금해서 직접 돌려본 canvas 2d vs 3d]

https://github.com/user-attachments/assets/fc4e1615-58a5-4525-85aa-365faf229070

<br />

### 3단계 - 픽셀 조작(그리기)


- 점은 좌측 상단(0, 0)입니다.

**(예시) 간단한 빨간 사각형 그리기**

```jsx
ctx.fillStyle = 'red';
ctx.fillRect(10, 10, 100, 50);
//           x   y   너비 높이
```

**1. fillStyle = 'red'**

```jsx
// 'red' → RGBA 숫자로 변환 후 저장
ctx.fillColor = { R: 255, G: 0, B: 0, A: 255 }
```

→ 채울 색 상태만 저장, 아직 아무것도 안 그림

**2. fillRect(10, 10, 100, 50)**

- x=10, y=10부터 너비 100, 높이 50 사각형
- 총 5,000개 픽셀 (100×50)

**정리**
JavaScript 메서드 호출
  ↓
픽셀 루프
  ↓
메모리 위치 계산: (y × width + x) × 4
  ↓
RGBA 값 쓰기
  ↓
비트맵 버퍼 업데이트 완료

<br />

### 4단계 - 화면 표시



이제 메모리(비트맵 버퍼)에 렌더링 해야할 값들이 들어있다

**Canvas는 Paint 단계에서**
Paint 단계

- DOM 요소 그리기 (<div>, <p>...)
- Canvas 비트맵 복사  ← 이미지처럼 취급
- 기타 이미지 그리기

Canvas 내부 그림(사각형, 원)은 몰라

→ 그냥 400×400 이미지로 취급


<br />

## 참고자료

https://velog.io/@alsgud8311/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80%EC%9D%98-%EB%A0%8C%EB%8D%94%EB%A7%81-%EA%B3%BC%EC%A0%95%EC%9D%84-%ED%86%B5%ED%95%B4-%EC%BA%94%EB%B2%84%EC%8A%A4-%EC%84%B1%EB%8A%A5-%EC%82%B4%ED%8E%B4%EB%B3%B4%EA%B8%B0

https://idchoi2.medium.com/javascript-%EB%8F%84%ED%98%95-%EA%B7%B8%EB%A6%AC%EA%B8%B0-html-vs-svg-vs-canvas-%EC%84%B1%EB%8A%A5-%EB%B9%84%EA%B5%90-9e1ce2396fcd