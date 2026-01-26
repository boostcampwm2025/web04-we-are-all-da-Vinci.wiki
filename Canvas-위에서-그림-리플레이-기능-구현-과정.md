## 배경

그림을 그리며 진행되는 게임 특성상, 라운드가 끝난 뒤 다른 사용자가 어떤 과정을 거쳐 그림을 완성했는지를 보여주는 것은 게임의 재미를 크게 높여줄 수 있는 요소라고 생각했다.

하지만 Canvas는 픽셀 기반 비트맵 렌더링 방식이기 때문에 화면에는 최종 결과만 남고, 선이 어떤 순서로 그려졌는지에 대한 정보는 유지되지 않는다.

즉, 그림을 다시 보여주기 위해서는 완성된 이미지를 저장하는 방식이 아니라 그림을 그리는 과정 자체를 기록하고 재생해야 했다.


<br />

## 문제 정의

Canvas는 상태를 저장하지 않는다.

한 번 그려진 픽셀은 화면에 남지만,  그 픽셀이 **언제, 어떤 순서로, 어떤 경로를 통해 그려졌는지**에 대한 정보는 사라진다.

따라서 리플레이를 구현하기 위해서는 Canvas 결과가 아닌, **Canvas에 그리기까지의 입력 데이터**를 기준으로 접근해야 했다

<br />

### 현재 가지고 있는 데이터의 성격

우리 시스템은 그림의 유사도 검사를 위해 이미 그림을 선(stroke) 단위로 관리하고 있었다.

```ts
strokes = [
  [point, point, ...],
  [point, point, ...]
]
```
- stroke: 사용자가 마우스를 누른 상태에서 떼기까지의 하나의 연속적인 드로잉 동작
- point: 드로잉 중 마우스 이동 이벤트가 발생할 때마다 기록된 좌표


<br />


## 기본 아이디어

`strokes`는 이미 “그리는 경로” 그 자체였다.
따라서 이 점들을 같은 순서로, 같은 방식으로 다시 그리기만 하면 그림 리플레이를 구현할 수 있다고 판단했다.
```
point1 → point2 → point3 → …
```
일정한 시간 간격으로 point들을 하나씩 이어 그리고, 하나의 stroke가 끝나면 다음 stroke의 시작점에서 다시 그리기를 이어가는 방식이다.

<br />

## 구현 접근 – 점 단위 재생

리플레이의 기본 흐름은 다음과 같다.
```
1. Canvas 초기화
2. strokes 순회
3. 각 stroke 내부의 point들을 순서대로 하나씩 그리기
4. 이 과정을 시간 간격을 두고 반복
```
결국 핵심은 “point 하나를 그리는 코드”를 일정한 간격으로 반복 실행하는 것이었다.



## JS 코드 실행 타이밍 제어

Canvas에 선을 그리는 행위는 결국 `ctx.lineTo`, `ctx.stroke` 같은 자바스크립트 코드의 실행이다.

따라서 다음 질문으로 이어졌다.

> JS에서 코드를 일정한 간격으로 실행하는 방법에는 무엇이 있을까?



#### 1. setInterval

```ts
setInterval(() => {
  drawNextPoint()
}, 16)
```
- 일정한 시간 간격으로 콜백을 반복 실행하는 타이머 기반 방식
- 실행 주기는 보장되지만, 화면 렌더링 타이밍은 고려하지 않는다

<br />

#### 2. setTimeout
```ts
function loop() {
  drawNextPoint()
  setTimeout(loop, frameTime)
}
loop()
```
- 한 번 실행한 뒤 다음 실행을 직접 예약하는 재귀적 타이머 방식
- 실행 간격을 유연하게 제어할 수 있지만, 렌더링 타이밍과는 분리되어 있다

<br />


#### 3. requestAnimationFrame
```ts
function loop() {
  drawNextPoint()
  requestAnimationFrame(loop)
}
loop()
```
- 브라우저의 화면 갱신 주기에 맞춰 콜백을 실행하는 렌더링 동기화 방식
- JS 코드 실행과 실제 화면 업데이트가 자연스럽게 동기화된다

<br />

### 선택한 방식과 이유

`setInterval`과 `setTimeout`은  “정해진 시간마다 JS 코드를 실행”하는 데 초점이 맞춰져 있다.

이 방식으로 Canvas에 계속 선을 그리면 코드 실행과 화면 갱신 타이밍이 어긋나 선이 끊기거나 일부 점이 건너뛰어 보일 수 있다.

반면 `requestAnimationFrame`은 “브라우저가 화면을 다시 그리기 직전에 실행”되는 방식이기 때문에 JS 실행과 렌더링 타이밍이 자연스럽게 맞춰진다.

그 결과  
- 선이 가장 부드럽게 이어져 보이고
- 불필요한 연산도 줄일 수 있다

이런 이유로 그림 리플레이 구현에는 `requestAnimationFrame`이 가장 적합하다고 판단했다.


<br />

## 구현 방식

그림 리플레이는 역할을 분리한 구조로 구현했다.

DrawingReplayCanvas (캔버스가 들어있는 컴포넌트)
↓
useDrawingReplay (Hook)
↓
animateDrawing (애니메이션 로직)
↓
requestAnimationFrame (브라우저 API)


<br />

#### 1. DrawingReplayCanvas

- 실제 `<canvas>` 요소를 렌더링하는 역할
- canvas ref를 생성하고, 리플레이에 필요한 strokes 데이터를 전달한다
- 애니메이션 로직은 직접 가지지 않고 Hook에 위임한다

→ **UI와 로직을 분리하기 위한 컴포넌트**

<br />

#### 2. useDrawingReplay

- 리플레이의 전체 흐름을 관리하는 Custom Hook
- 현재 재생 중인 stroke / point 인덱스를 상태로 관리
- 시작, 중지, 초기화 같은 제어 로직을 담당한다
- canvas context와 애니메이션 함수(animateDrawing)를 연결한다

→ **상태 + 제어 로직의 중심**

<br />

#### 3. animateDrawing

- strokes 데이터를 따라 실제로 선을 그리는 순수 애니메이션 함수
- 한 프레임마다 다음 point를 계산하고
- `ctx.lineTo`, `ctx.stroke` 등을 호출해 점을 하나씩 이어 그린다
- 하나의 stroke가 끝나면 다음 stroke로 자연스럽게 넘어간다

→ **“점 → 선 → 그림”을 만드는 핵심 로직**

<br />

#### 4. requestAnimationFrame

- animateDrawing을 브라우저의 화면 갱신 주기에 맞춰 반복 호출
- 불필요한 호출을 줄이고, 선이 끊기지 않도록 렌더링과 동기화한다

→ **Canvas 리플레이를 부드럽게 만드는 기반**