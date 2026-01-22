## 믹스패널?

### 이벤트 기반 모니터링 모델

- 믹스패널로 기록하는 데이터는 모두 `이벤트`와 `속성`으로 이루어짐

### 이벤트?

- 사용자가 수행하는 구체적인 행동

### 속성?

- 이벤트에 대한 부가 정보
- 이벤트 속성
    - 특정 행동이 일어난 시점의 정보
        - 어떤 요소에 대한 행동?
        - 어떤 정보를 취득?
        - 어떤 데이터 변경?
        - 등등
- 사용자 속성
    - 사용자의 상태 정보
        - userId?
        - 총 이벤트 발생 시킨 횟수?
        - 등등

## 도입 이유?

Sentry를 이용한 에러 모니터링 진행 중

- 에러 발생에 대한 기록과 에러 발생 시점에서 저장할 데이터 기록 용이
- 이벤트 수집도 믹스패널과 비슷한 세팅으로 사용 가능

🚫여기서 문제 발생🚫

1. 의미 있는 개선을 위한 통계 시각화 불가

<img width="880" height="91" alt="image" src="https://github.com/user-attachments/assets/190cafe0-b5de-4b76-838e-5f1c3c602c00" />

- 그림을 그리는 시간에 대한 기록을 목표로 라운드 시간과 해당 라운드 동안 그림을 그린 시간을 기록
- 해당 기록에 대한 평균 및 비율을 통해 사용자들이 그림 그리는 시간이 적절하다고 느낄 수 있을지 판단 하려고 함
- 해당 값들에 대한 평균과 빈도를 계산하여 대시보드에 차트로 보여지는 식으로 진행하려고 했으나
- 센트리에 커스텀 값들은 모두 String 형식이라 대시보드에서 Number로 활용할 수 없어서 avg와 같은 제공 메서드를 사용 불가

1. 에러 모니터링과 이벤트 수집을 한 곳에서 확인
- 에러가 발생했는지 모니터링하기 위한 Sentry에서 이벤트 수집까지 확인하려니 가독성 저하
- 두 가지를 분리해야겠다고 판단

💡 해결

`믹스패널` 도입

- 현재 가장 상용화된 프로덕션 이벤트 수집 로그
- 센트리가 에러 기반 모니터링 모델이라면 믹스패널은 이벤트 기반 모니터링 모델
- 2가지 도메인을 분리하여 관리 및 관리자 등록 가능

### 현재 세팅

```jsx
export const trackEvent = (
  eventName: string,
  properties?: Record<string, unknown>,
) => {
  if (isDisabledEnv()) return;

  mixpanel.track(eventName, properties);
};

export const registerUserProperties = (properties: Record<string, unknown>) => {
  if (isDisabledEnv()) return;

  mixpanel.register(properties);
};

```

- trackEvent 함수
    - eventName
        - 발생한 이벤트 명
    - properties
        - 이벤트 발생 시점에 함께 기록할 속성값
    - trackEvent함수를 onClick에 전달하는 사용자 인터렉션 함수에서 발생하도록 구현
- registerUserProperties
    - 서비스 회원가입 기능이 없기 때문에 작성한 닉네임을 기반으로 사용자 구분
    
    ```jsx
      useEffect(() => {
        const storedNickname = localStorage.getItem('nickname');
        if (storedNickname) {
          registerUserProperties({ nickname: storedNickname });
        }
      }, []);
    
      const handleSubmit = () => {
        if (nickname.trim()) {
          localStorage.setItem('nickname', nickname.trim());
          registerUserProperties({ nickname: nickname.trim() });
          setIsModalOpen(false);
        }
      };
    
    ```
    
    - useEffect로 이미 닉네임 입력이 완료된 사용자는 닉네임을 가져와서 사용자로 설정
    - 닉네임 없이 서비스 접속 후 닉네임을 저장한 사용자는 저장과 동시에 사용자로 등록

### 수집 목록

```jsx
export const MIXPANEL_EVENTS = {
  CLICK_DESCRIPTION_BTN: '설명서 버튼 클릭',
  CLICK_CREATEROOM_BTN: '방 만들기 버튼 클릭',
  CLICK_SETTINGROOM_BTN: '방 설정 버튼 클릭',
  CLICK_SETTINGROOM_PROPERTIES: '방 설정 속성',
  CLICK_COPYLINK_BTN: '링크 복사 버튼 클릭',
  DRAWING_TIME: '그림 그리기',
  CLICK_UNDO_BTN: '되돌리기 버튼 클릭',
  CLICK_CLEAR_BTN: '초기화 버튼 클릭',
  CLICK_COLOR_PROPERTIES: '색상 선택',
} as const;

```