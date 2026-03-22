내가 느낀 문제

<img width="1369" height="701" alt="image" src="https://github.com/user-attachments/assets/665732e5-1dec-4892-b4b2-a596b4197339" />


- 서비스 첫 진입 시(캐시 없음) 초기 로딩이 너무 느림
- 네트워크 탭을 확인하니까 너무 많은 파일들이 다 로드된 뒤에 Home이 마운트 되기 때문에 렌더링 속도가 느린 것을 확인
- 그렇다면 어떻게 해결을 할까

## 1. 왜 필요했는가? (문제)

**"우리 모두 다빈치"** 프로젝트는 실시간 드로잉 게임으로, 다음과 같은 구조

- `Home 페이지 (/) → 방 생성/참여`
- `Game 페이지 (/game/:roomId) → 6개 Phase (WAITING, DRAWING, PROMPT, ...)`

**기존 상황**:

- 모든 코드가 **단일 번들(1,041KB)**로 합쳐짐
    - Vite 빌드 tool은 빌드 결과물을 index와 vendor 2가지로 나눠서 생성
    - vendor에 모든 비즈니스 로직, 라이브러리가 담겨있음

🚨  **문제**

1. Home 페이지만 보려 해도 **Game의 모든 코드**를 다운로드해야 함
2. Canvas 렌더링, 유사도 계산, [Socket.io](http://socket.io/) 등 **무거운 코드**가 초기 로드에 포함
3. 빌드 시 **라이브러리와 앱 코드가 하나의 vendor 덩어리로 묶여**
    - 작은 코드 변경에도 vendor 해시가 매번 바뀌어
    - **변경되지 않은 무거운 라이브러리까지 매번 재다운로드**
- 결과: **느린 초기 로딩**, Lighthouse 성능 점수 77점
    
    ---
    

### 2. 어떤 작업이 필요했는가? (해결 방향)

| 문제 | 해결 방향 |
| --- | --- |
| 모든 코드가 하나의 번들 | **청크 분할**로 필요한 코드만 로드 |
| 라이브러리가 앱 코드와 섞임 | **Vendor 청크 분리**로 캐싱 효율 개선 |
| Game 페이지가 항상 로드됨 | **페이지 레벨 lazy loading** |
| 무거운 Phase가 항상 로드됨 | **Phase 레벨 lazy loading** |

---

### 3. 어떤 작업을 했는가? (구현 내용)

### Step 1: Vendor 청크 분할

**파일**: vite.config.ts

```jsx
manualChunks: {
  'vendor-react': ['react', 'react-dom', 'react-router-dom'],
  'vendor-analytics': ['@sentry/react', 'mixpanel-browser'],
  'vendor-socket': ['socket.io-client'],
}
```

<img width="465" height="266" alt="image" src="https://github.com/user-attachments/assets/ddead31a-c3ec-4462-bd32-796968c9bae7" />

→ 라이브러리를 분리하여 앱 업데이트 시에도 재다운로드 불필요


- index, vendor 2개의 청크였던 dist 결과물이 그룹핑대로 번들 파일이 생기는 것을 확인
- 해당 파일들은 업데이트가 되지 않으면 파일 명이 바뀌지 않음
- 이걸 안하면?
    - 브라우저는 같은 페이지에 접속해도 바뀌지 않은 코드들도 초기에 한 번에 전부 다운로드 해야 하는 문제 발생

<img width="359" height="819" alt="image" src="https://github.com/user-attachments/assets/614d6e4d-c663-4109-96a7-c72ca9728f94" />


- 내가 manual에 넣지 않은 파일들도 생기는데, 이 번들 결과물은 뭐지?
    - lazy loading으로 인해 필요한 곳에서만 로드하기 위해 Vite가 자동으로 나눈 것
    - or manual에 넣거나 lazy loading으로 나눠진 결과물에서 중복적으로 필요한 의존성 코드들도 Vite가 자동으로 나눈 것
- 웹 게임에서 라이브러리 청크 분리?
    - 웹 게임 특성상 사람들이 한 번 들어오고 마는 것이 아닌, 정보 제공 서비스에 비해서 서비스 접속률이 높을 수 밖에 없음
    - 그런 상황에서 청크 분리를 안한다면?
        - 개발자가 새로 배포를 했을 때
            - 사용자는 새로 배포된 빌드 결과물을 브라우저에서 로드하여 접속해야 함
            - 게임 특성상 사소한 패치노트가 많음
            - 그런 상황에서 청크 분리를 안한다면?
                - 불필요 alert 제거!와 같은 간단한 패치노트라도
                - 사용자는 바뀌지 않은 다른 모든 파일들도 한 번에 다운해야 하는 문제 발생
- 그래서 웹 게임에서는 청크 분리가 필수다

---

### Step 2: 페이지 레벨 Code Splitting

**파일**: router.tsx

```jsx
const Game = lazy(() => import('@/pages/game/Game'));

// Suspense로 로딩 상태 처리
<Suspense fallback={<PageLoading />}>
  <Game />
</Suspense>
```

Home 페이지 접속 시 Game 코드를 로드하지 않음

- 이걸 안하면?
    - Home을 진입하는데도 Game에서 필요한 코드들을 전부 로드함

---

### Step 3: Phase 레벨 Code Splitting

**파일**: Game.tsx

```jsx
// 진입 시 필요한 Phase는 eager loading
import { Waiting } from '@/widgets/waiting';

// 초기에 안쓰는 Phase만 lazy loading
const Drawing = lazy(() =>
  import('@/widgets/drawing').then((m) => ({ default: m.Drawing })),
);
const Prompt = lazy(() =>
  import('@/widgets/prompt').then((m) => ({ default: m.Prompt })),
);
const RoundReplay = lazy(() =>
  import('@/widgets/roundReplay').then((m) => ({ default: m.RoundReplay })),
);
const RoundStanding = lazy(() =>
  import('@/widgets/roundStanding').then((m) => ({ default: m.RoundStanding })),
);
const GameEnd = lazy(() =>
  import('@/widgets/gameEnd').then((m) => ({ default: m.GameEnd })),
);

// prefetch
const prefetchAllPhases = () => {
  import('@/widgets/drawing');
  import('@/widgets/prompt');
  import('@/widgets/roundReplay');
  import('@/widgets/roundStanding');
  import('@/widgets/gameEnd');
};
```

WAITING은 eager Loading

- Game 진입 시 바로 보여야 할 페이지
- /game 링크 접속 시 Waiting 컴포넌트 로드
- 나머지 phase component는 lazy 로딩 ⇒ /game 링크 접속 시 전부 로드 하지 않도록
- Waiting이 마운트 되면 그때 prefetch로 병렬적으로 다운로드
    - 이 작업을 안하면 Waiting이 마운트 되기 전에 모든 phase 코드를 로드 하고 나서 마운트 되기 때문에 느림
- 모든 것을 prefetch로 로드하는 이유?
    - 웹 게임 특성상 페이즈 전환이 될 때마다 로드하게 되면 로드 시간이 오래걸려 사용자에게 로딩 창을 보여짐

🚨🚨🚨🚨 트러블

Prefetch로 나머지 phase들을 Waiting 컴포넌트 마운트 후에 병렬 다운해도, 페이즈 넘어갈 때 loading이 생기는 것을 확인

- prefetch가 언제 끝날지 몰라서 사용자에게 페이즈 넘어갈 때마다 loading을 하는 상황이 꽤나 생김
- 게임 특성상 게임을 즐기는 중간에 로딩이 생기는 것이 초기 렌더링이 느린 것보다 안좋다고 판단

💡해결

- 제거

---

### 4. 결과 비교

### Lighthouse 성능

npm run build

npm run preview

| 지표 | 개선 전 | 개선 후 | 변화 |
| --- | --- | --- | --- |
| **Performance** | 77 | **92** | +15점 |
| **FCP** | 1.4초 | **0.7초** | -50% |
| **LCP** | 2.0초 | **0.9초** | -55% |
| **TBT** | 50ms | **0ms** | -100% |
| **Speed Index** | 15.4초 | **1.0초** | -93% |

<img width="611" height="490" alt="image" src="https://github.com/user-attachments/assets/f729482f-3eb8-4cf3-9bbd-5ebc9655dc45" />

<img width="741" height="595" alt="image" src="https://github.com/user-attachments/assets/16c0e295-c62e-457f-aadc-cfffb918947a" />


### 번들 크기

| 지표 | 개선 전 | 개선 후 | 변화 |
| --- | --- | --- | --- |
| **초기 JS** | 1,041 KB | 264 KB | **-75%** |
| **청크 개수** | 1개 | 10개 | 필요한 것만 로드 |

### 개선 전

```jsx
dist/index.html                    2.32 kB │ gzip:   0.90 kB
dist/assets/index-BmlJ8nwR.css    43.41 kB │ gzip:   8.54 kB
dist/assets/index-W1DUb0sq.js  1,041.07 kB │ gzip: 332.07 kB │ map: 4,759.49 kB
```

### 개선 후

```jsx
dist/index.html                                2.58 kB │ gzip:   0.96 kB
dist/assets/index-BmlJ8nwR.css                43.41 kB │ gzip:   8.54 kB
dist/assets/DrawingReplayCanvas-BuVSidfS.js    3.08 kB │ gzip:   1.45 kB │ map:    10.55 kB
dist/assets/index-DVT3M8Cr.js                  5.74 kB │ gzip:   2.05 kB │ map:    14.73 kB
dist/assets/index-BqqH7aYf.js                  6.42 kB │ gzip:   2.43 kB │ map:    15.62 kB
dist/assets/index-Dgfk0WMi.js                 14.62 kB │ gzip:   5.87 kB │ map:    72.73 kB
dist/assets/Game-D3vnPrem.js                  23.53 kB │ gzip:   8.45 kB │ map:    85.14 kB
dist/assets/vendor-socket-BBIc0eyj.js         42.40 kB │ gzip:  13.30 kB │ map:   188.11 kB
dist/assets/vendor-react-B0PHHcFl.js          97.13 kB │ gzip:  32.98 kB │ map:   575.71 kB
dist/assets/index-Bvjv9OoT.js                264.14 kB │ gzip:  87.47 kB │ map: 1,045.08 kB
dist/assets/vendor-analytics-CW5j-N45.js     590.55 kB │ gzip: 184.87 kB │ map: 2,739.49 kB
```

- 청크가 나눠졌기 때문에 초기 진입(Home)시 필요한 청크만 로드

---

### 적용된 최적화

1. **Vendor 청크 분할** - React, Analytics, [Socket.io](http://socket.io/) 분리
2. **페이지 레벨 Code Splitting** - Game 페이지 lazy loading