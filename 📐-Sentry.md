# Sentry란?

## Sentry

- `실시간 로그 취합 및 분석 도구이자 모니터링 플랫폼` 이다.
- 애플리케이션의 **오류 추적과 성능 모니터링**을 제공하는 강력한 APM 도구

💡 APM 도구란?

- Application Performance Monitoring 도구
- 애플리케이션 성능 모니터링
- 센트리는 Error Monitoring 도구이자 APM인 것

## 왜 나왔나?

`프로덕션 환경에서 실제로 터지는 오류를 개발자가 알 수 없기 때문`

`에러도 관측 대상이라는 인식이 등장하면서 Sentry가 그 표준 도구로 자리잡음`

### 1. 기존 문제 상황

1. 개발 환경 중심 디버깅의 한계
    - 로컬 환경 디버깅
    - QA
    - 테스트 코드
- 보통 위에서만 확인
- 하지만 실제 사용자 환경은 천차만별
- 제 컴퓨터에서는 오류 안나는데용?

1. 프로덕션 오류는 로그로만 추적
    - 서버
        - 로그 파일 뒤져보기
        - 수동 분석
    - 클라이언트
        - 사용자 제보 없이는 오류 인지 불가
    - 오류는 이미 사용자에게 발생 BUT 개발자는 이후에 알게됨

1. 오류의 맥락 부족
    - 기존 로그는 정보가 부족했음
        - 어떤 유저가?
        - 어떤 행동을 했을 때?
        - 어떤 브라우저/OS에서?
        - 어떤 요청 파라미터로?
    - 재현이 불가능한 경우 다수

### 2. 핵심 문제

- 실제 사용자 환경에서 발생한 오류를 상황 재현 없이 바로 원인을 알 수 없을까

### 3. 문제 해결 아이디어

- 프로덕션 중심 에러 트래킹
    - 실제 사용자가 사용하는 프로덕션에서 에러가 발생하는 즉시 수집
    - 서버 / 브라우저 / 앱 모두 대상
- Stack Trace + Context 자동 수집
    - 에러 하나에 다음 정보가 담김
        - stack trace
            - 💡 stack trace? ⇒ 에러가 발생했을 때, 그 에러가 발생하기까지 거쳐온 함수 호출 경로
            - 위에서 아래로 읽으면
                - 맨 위는 에러가 실제로 발생한 함수
                - 아래는 그 함수들을 호출한 상위 함수들
            
            ```bash
            Stack Trace:
              at calculateTotal (order.js:2:10)      ← 실제 에러 발생 위치
              at processOrder (order.js:6:17)        ← 여기서 calculateTotal 호출
              at checkout (order.js:10:10)           ← 여기서 processOrder 호출
              at main (app.js:45:5)                  ← 여기서 checkout 호출
            
            ```
            
        - 사용자 행동 breadcrumb
        - 브라우저, os, 디바이스
        - request / response 정보
        - release 버전
- 개발자 경험 개선
    - 중복 에러 자동 그룹화
    - Slack, Email, Jira 연동 가능
    - Source map 기반 프론트엔드 디버깅
    - 에러 추적이 노가다에서 워크플로우가 될 수 있음

## 특징

- 개발자 친화적인 에러 리포트
    - 정확한 에러 발생 위치와 stack trace 제공
    - 소스맵 지원으로 실제 코드 라인 추적 가능
    - 에러 발생 시점의 상태와 환경 정보 상세 제공
- 실시간성
    - 에러 발생 즉시 알림 가능
    - 이슈의 발생 빈도와 영향도 실시간 모니터링
    - 신속한 대응이 가능한 환경 제공
- 개발 워크플로우 통합
    - Github 등 개발 도구들과의 쉬운 연동
    - CI/CD 파이프라인에 통합 가능
    - 팀 협업 도구들과의 원활한 연동

## ⭐도입 이유⭐

**1. 에러 추적의 어려움**

- 사용자가 신고하기 전까지 에러 파악 불가
- 에러 발생 상황과 맥락 파악이 어려움
- 재현이 힘든 버그들의 존재

로컬이나 개발 환경에서는 발생하지 않던 에러들이 프로덕션 환경에서 발생하는 경우가 비일비재
좀 더 효과적인 추적 방법 필요

**2. 선제적 대응 필요성**

- 사용자 경험 향상을 위한 빠른 버그 픽스
- 에러 패턴 분석을 통한 예방적 조치

단순히 에러를 수집하는 것을 넘어, 지속적인 모니터링을 통해 빠른 개선이 필요

## Sentry 초기화 함수

### `initSentry()`

- 서비스에 Sentry를 설치해서 초기화하는 함수
- 앱 **최상단에서 한 번만 실행**

```tsx
export function initSentry(config: SentryConfig) {
  const { dsn, environment, release } = config;

  if (!dsn) {
    console.warn('Sentry DSN값을 환경변수에서 찾지 못함.');
    return;
  }

  Sentry.init({
    dsn,
    environment,
    release,
    integrations: [
      Sentry.browserTracingIntegration(),
      Sentry.replayIntegration({
        maskAllText: false,
        blockAllMedia: false,
      }),
    ],
    tracesSampleRate: 1.0,
    tracePropagationTargets: ['localhost', /^https:\/\/yourserver\.io\/api/], // BASE URL 생기면 수정
    replaysSessionSampleRate: 0.1,
    replaysOnErrorSampleRate: 1.0,
    // enableLogs: true => 콘솔에 출력되는 메시지들도 sentry로 전송하는 코드 넣을지 말지?
  });
}

```

---

## 핵심 설정 값 설명

### `dsn`

- Sentry 프로젝트 고유 ID

### `environment`

- 실행 환경 명시
- 예: `production`, `development`

### `release`

- 배포 버전 명시

### 사용 목적

- 어떤 버전에서 에러가 많이 발생했는지 추적 가능
- 배포 이후 에러 증가 시 **문제 릴리즈 즉시 파악 가능**

### release 사용 예시

```
1.0.0 => 에러 0개
1.1.0 => 에러 1285개 (이 버전에서 대량 발생)
1.2.0 => 에러 2개 (문제 해결 확인 가능)

```

---

### ❓ 왜 위 3가지는 props로 받을까?

- `dsn`
    - 노출되면 안 되는 고유 ID 값
- `environment`
    - `production` / `development`
- `release`
    - 현재 배포 버전

👉 **고정 값이 아니거나 외부 노출이 위험한 정보**이기 때문

👉 `import.meta.env`로 환경변수를 가져와 초기화 시 전달하는 구조

---

## integrations (확장 기능)

### `browserTracingIntegration()`

- 페이지 로드 시간 측정
- API 요청 시간 측정

### 사용 목적

- 페이지 로딩 성능 분석
- API 병목 구간 파악
- 성능 개선 지표 확보

### `replayIntegration()`

- 사용자 **세션 녹화 기능 활성화**
- 일종의 **CCTV 개념**

### 💡 세션이란?

- 사용자가 서비스를 들어와서 나갈 때까지의 모든 과정
- 브라우저를 닫기 전까지 하나의 세션
- 새로고침해도 세션은 유지됨

## 성능 및 추적 관련 옵션

### `tracesSampleRate`

- 성능 추적 비율
- `browserTracingIntegration()`과 함께 사용

### 설명

- `1.0` → 모든 요청 100% 추적
- 프로덕션 환경 권장 값: **0.1 ~ 0.3**

```
🤔 왜 0.1 ~ 0.3?

- 너무 많은 데이터 저장 시 Sentry 용량 부담
- 트랜잭션 추적은 수 KB 수준으로 가벼움
- 100%도 가능하지만 안전하게 0.1~0.3 권장
- 모든 사용자의 행동 패턴은 대체로 유사

```

---

### `tracePropagationTargets`

- 어떤 서버 요청을 성능 추적할지 설정
- 백엔드 API의 baseURL 작성
- 현재는 `localhost` + 실제 서버 주소 사용

---

## 세션 리플레이 관련 옵션

### `replaysSessionSampleRate`

- **일반 사용자 세션 녹화 비율**

### `replaysOnErrorSampleRate`

- **에러 발생 사용자 세션 녹화 비율**

---

## 💡 에러 세션은 어떻게 녹화되는가?

```
replaysSessionSampleRate: 0.1
→ 전체 사용자 중 10%만 전체 세션 저장

replaysOnErrorSampleRate: 1.0
→ 에러 발생자는 100% 저장

```

### ❓ 에러 발생자는 어떻게 구분할까?

🔑 **핵심: 메모리 버퍼**

- 모든 사용자의 **최근 60초 세션을 메모리 버퍼에 임시 저장**
- 실제 영상이 아닌 **이벤트 로그 형태**

```tsx
{ time: 1234, type: 'click', x: 100, y: 200 }
{ time: 1235, type: 'input', value: 'cat' }

```

- 크기: 약 2~5MB
- 실제 영상은 **Sentry 서버에서 자동 변환**

---

## 에러 발생 시 저장 흐름

### 전체 흐름 요약

1. 모든 사용자 → 최근 60초 세션을 메모리 버퍼에 저장
2. 에러 발생 시
    - 해당 시점 **이전 60초 + 이후 전체 세션** 저장
3. Sentry로 전송
4. 에러 전후 영상 확인 가능

---

```bash
## 🫅 시나리오 예시

### 👮 유저 A (에러 없음, 당첨)

1. 접속
2. 랜덤 추첨 (10%)
3. 당첨 → 실시간 Sentry 전송
4. 세션 종료
5. 영상 확인 가능

---

### 🥷 유저 B (에러 없음, 탈락)

1. 접속
2. 랜덤 추첨 (10%)
3. 탈락 → 메모리 버퍼에만 저장
4. 세션 종료
5. 영상 확인 불가

---

### 👰 유저 C (에러 발생)

1. 접속
2. 랜덤 추첨 탈락
3. 메모리 버퍼에 60초 저장
4. 에러 발생 🚨
5. `replaysOnErrorSampleRate: 1.0`
6. 이전 60초 세션 전송
7. 이후 세션 전체 전송
8. 에러 전후 영상 확인 가능
```

---

## 왜 이런 구조로 설계했을까?

### 문제

```
❌ 에러를 미리 예측할 수 없음
"이 유저 5분 후에 에러 나니까 미리 녹화"
→ 불가능
```

### 해결

```
✅ 모든 사용자 최근 60초는 임시 저장
✅ 에러 발생 시 버퍼 내용 즉시 전송
✅ 이후 세션은 전부 저장

```

---

## 기타 옵션

### `enableLogs`

- 콘솔에 찍히는 로그도 Sentry로 전송
- `true` / `false` 설정 가능
- Sentry.captureConsoleIntegration({ levels: ['error', 'warn'] }), 같이 사용해서 어떤 등급의 콘솔을 찍을 것인지 커스텀 가능
- throw Error ⇒ 자동 캡쳐
- captureException ⇒ 수동 및 커스텀 캡쳐
- throw Error로 처리해놓을 경우 자동으로 센트리에 기록되지만 그렇지 않은 경우를 파악하기 위해 error level 콘솔을 기록하면 처리하지 않은 에러까지도 기록할 수 있음


## 센트리 그룹핑

기본 그룹핑 방식

- Sentry는 기본적으로 다음 정보를 기반으로 자동 그룹핑
    1. **에러 타입** (Error, TypeError, HttpError 등)
    2. **스택 트레이스** (함수 호출 경로)
    3. **에러 메시지** (일부)
- 문제는 에러 메시지에 **동적 값**이 포함되면 같은 종류의 에러도 다른 Issue로 분류된다는 점
- ex)
    - `throw new httpError(${customMessage});`
    - 에러 메시지를 작성하면 같은 http error라도 다른 에러로 취급하고 캡쳐
- 하나의 이슈로 묶어서 담당자를 정하거나 해당 에러 발생 목록을 확인하는 것이 중요하기 때문에 커스텀 그룹핑 필요

### 커스텀 그룹핑 방법

**`⭐Finger Print⭐`**

- finger print를 적용하면 Sentry에서 해당 설정으로 그룹핑을 적용
- 같은 finger print 값을 가진 에러들끼리 하나의 이슈로 묶여서 기록
- ex)
    - http 에러 + error status ( 400 ~ 500 )
    - fetch 에러 ( 통신 에러 )
    - 소켓 연결 에러
    - 소켓 내부 에러 ( 소켓 통신 내부에서 발생하는 에러 )


