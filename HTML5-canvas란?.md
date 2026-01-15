# Canvas (HTML)

## 개요

Canvas는 HTML5에서 도입된 비트맵 기반 그래픽 API로, JavaScript를 통해 웹 페이지에 동적으로 그래픽을 렌더링할 수 있는 요소이다. 2D 및 3D(WebGL) 그래픽을 픽셀 단위로 제어할 수 있다.

<br />

## canvas?? 왜 등장했나?

### 1. 배경: HTML/CSS의 한계
HTML과 CSS는 원래 문서를 구조화하고 꾸미기 위한 정적 도구였기 때문에, 동적 그래픽 표현에는 한계가 있었습니다.

당시 불가능했던 것들
- 애니메이션 (GIF 제외)
- 동영상 재생
- 게임
- 실시간 그래픽
- 사용자 그림 그리기

#### 🔎 당시 동적 컨텐츠를 만들려던 시도들

1. GIF 애니메이션 (Graphics Interchange Format) 
    - 이미지 파일 포맷인데, 여러 프레임을 담을 수 있음
    - 브라우저가 자동으로 순차 재생 → 애니메이션처럼 보임
    
    기술적 한계
    
    - 파일 크기 문제(정지된 이미지들을 붙여야한다)
    - 이어지는 문제로 프레임이 낮다 → 이미지가 많을 수록 부드럽지만 파일 크기 문제
    - 인터렉션 불가능 → 단순 반복 재생만 가능

<br />


### 2. 동적 렌더링을 위한 Flash의 등장

#### Flash란?
> 브라우저용 프로그램 실행 플랫폼

배경
> 기존 웹(HTML/CSS)은 글·이미지·링크를 보여주는 문서 중심 시스템
> Flash는 이 한계를 넘어, 웹 안에서 애니메이션·게임·동영상 플레이어·버튼 UI·채팅·드래그 같은 인터랙션을 포함한 ‘앱 수준의 동작’을 가능하게 만들었다.

```
<embed src="game.swf" width="800" height="600">
```
- 브라우저: "여긴 Flash 영역이야, 너가 알아서 해"
- Flash Player: "OK, 내가 애니메이션/게임 다 처리할게" 
    → 동적 그래픽 가능!

문제
> flash를 사용하기 위해 별도 프로그램을 설치해야했다
1. 설치해야 함 (귀찮음)
2. 브라우저랑 따로 놂 (느림, 메모리 2배)
3. 보안 구멍 (별도 프로세스라 통제 어려움)
4. 모바일 안 됨 (배터리, 성능)

대표적인 사용 예시
- 2010년도 까지도 youtube는 Flash Player로 웹에서 동영상을 재생했었다
    그러나 위에 문제 4번과 같이 모바일 트래픽 급증으로 문제 발생

<br />

### 3.HTML5 등장

> HTML5 철학 : 플러그인 없이, 브라우저 자체에 각 기능을 오픈 표준으로 내장하자

W3C는 HTML5를 통해 Flash가 담당하던 기능들을 브라우저 네이티브 기술로 표준화하기 시작했다.

#### Flash 기능의 표준화

Flash가 하던 일들을 HTML5 표준 기술로 대체

| Flash의 역할 | HTML5 대체 기술 | 설명 |
|-------------|----------------|------|
| 동영상 재생 | `<video>` | 플러그인 없이 동영상 재생 |
| 오디오 재생 | `<audio>` | 네이티브 오디오 컨트롤 |
| 실시간 통신 | WebSocket | 양방향 실시간 데이터 전송 |
| 로컬 저장 | LocalStorage | 브라우저 내 데이터 저장 |
| **그래픽/애니메이션** | **`<canvas>`** | **비트맵 그래픽 렌더링** |
| 벡터 그래픽 | SVG | 확장 가능한 벡터 이미지 |

<br />

## Canvas

HTML5의 여러 기술 중에서, Flash의 "동적 그래픽" 영역을 대체한 것이 바로 Canvas입니다.

### Canvas란?

> **HTML5의 비트맵 그래픽 API**
> 
> 픽셀 단위로 조작 가능한 캔버스 위에 JavaScript로 도형, 텍스트, 이미지를 그릴 수 있다. SVG와 함께 웹 프론트엔드 시각화의 기초 기술이다.

### HTML 요소
```html
<canvas width="300" height="150"></canvas>
```

**주요 속성:**
- `width`: 캔버스 해상도의 너비 (기본값: 300px)
- `height`: 캔버스 해상도의 높이 (기본값: 150px)

> ⚠️ **중요**: `width`/`height` 속성은 내부 좌표계 크기(실제 해상도)를 정의한다. CSS `width`/`height`와는 다르다!



### 렌더링 컨텍스트
```javascript
const canvas = document.getElementById('myCanvas');
const ctx = canvas.getContext('2d'); // 2D 컨텍스트
```

### 기본 그리기
```javascript
// 사각형
ctx.fillStyle = 'red';
ctx.fillRect(10, 10, 100, 100);

// 원
ctx.beginPath();
ctx.arc(200, 200, 50, 0, Math.PI * 2);
ctx.fill();

// 선
ctx.beginPath();
ctx.moveTo(0, 0);
ctx.lineTo(300, 300);
ctx.stroke();
```

<br />

## 렌더링 컨텍스트

### 2D Context
```javascript
const ctx = canvas.getContext('2d');
```

**주요 기능:**
- 도형 그리기 (사각형, 원, 경로)
- 텍스트 렌더링
- 이미지 처리 및 변환
- 그라디언트, 패턴
- 픽셀 조작

### WebGL Context (3D)
```javascript
const gl = canvas.getContext('webgl');
```
OpenGL ES 기반의 3D 그래픽 렌더링을 지원한다.

<br />

### 활용 분야

#### 게임 개발
- 2D 게임 엔진 (Phaser, PixiJS)
- 실시간 렌더링

#### 데이터 시각화
- 차트 라이브러리 (Chart.js, D3.js)
- 대시보드, 그래프

#### 이미지 편집
- 필터 적용
- 크롭, 리사이즈
- 실시간 효과

#### 멀티미디어
- 동영상 프레임 처리
- 오디오 비주얼라이저
- 실시간 카메라 효과

#### 드로잉 애플리케이션
- 화이트보드
- 서명 패드
- 페인팅 툴

<br />

### Canvas vs SVG

| 항목 | Canvas | SVG |
|------|--------|-----|
| 렌더링 방식 | 비트맵 (즉시 모드) | 벡터 (유지 모드) |
| DOM 통합 | 단일 요소 | 개별 DOM 요소 |
| 이벤트 처리 | 수동 구현 필요 | 개별 요소 이벤트 가능 |
| 성능 | 많은 객체 유리 | 적은 객체 유리 |
| 확대/축소 | 픽셀 깨짐 | 선명 유지 |
| 접근성 | 제한적 | 우수 |
| 적합 용도 | 게임, 실시간 그래픽 | UI, 아이콘, 다이어그램 |

<br />

### 한계점

#### 접근성
DOM과 분리되어 있어 스크린 리더 등 보조 기술 지원이 제한적이다.

**해결책:**
- ARIA 속성 사용
- 대체 텍스트 제공
- 키보드 내비게이션 구현

#### 개별 요소 관리
Canvas는 픽셀 기반이므로 그려진 객체를 개별적으로 추적하거나 이벤트를 처리할 수 없다.

**해결책:**
- 객체 배열을 별도로 관리
- 마우스 좌표를 통한 충돌 감지 구현

#### SEO
Canvas 내용은 검색 엔진이 인덱싱할 수 없다.


<br />

## 참고자료

- [MDN Web Docs - Canvas API](https://developer.mozilla.org/ko/docs/Web/API/Canvas_API)
- [HTML Living Standard - Canvas](https://html.spec.whatwg.org/multipage/canvas.html)
- [W3C - HTML5 Canvas](https://www.w3.org/TR/2dcontext/)
