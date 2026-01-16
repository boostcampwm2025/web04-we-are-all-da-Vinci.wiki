<img src="https://i.pinimg.com/originals/5e/a5/f6/5ea5f682ef3c1acf0d878ce4fac93b88.gif" alt="배너"  width=1280>

## 프로젝트

> "우리 모두 다빈치"

## 프로젝트 소개

> [!NOTE]
> 부스트캠프에서 팀 회의를 시작할 때, 혹은 잠깐의 휴식 이후 다시 모였을 때 어색한 침묵이 흐른 경험이 있나요?
특히 비대면 모임을 진행하던 도중 회의 중간 지친 분위기를 다시 끌어올리는 데 시간이 걸리곤 합니다.
저희는 이 순간을 부담 없는 웃음으로 풀 수 있는 방법을 고민했고, 그 답을 ‘게임’에서 찾았습니다
복잡한 설정 없이 링크 하나로 시작하는, 기억력 기반 그리기 게임 "우리 모두 다빈치"를 소개합니다. 

<img width="1919" height="548" alt="image" src="https://github.com/user-attachments/assets/f51614a8-75d2-416e-9044-e1c535108e83" />


---

## 목차


- [주요 기능](#주요-기능)
- [팀원 소개](#팀원-소개)
- [프로젝트 구조](#프로젝트-구조)
- [기술 스택](#기술-스택)
- [프로젝트 일정](#프로젝트-일정)

---

## 주요 기능

| 카테고리 | 기능 |
|---------|------|
| 방 관리 | 방 생성 (방 ID, 초대 링크 생성) |
| 방 관리 | 방 설정 변경 (인원, 라운드, 시간) |
| 방 관리 | 플레이어 초대 및 방 입장 |
| 방 관리 | 게임 시작 |
| 게임 진행 | 제시 그림 공개 (5초) |
| 게임 진행 | 그림 그리기 및 실시간 유사도 계산 |
| 게임 진행 | 라운드 결과 표시 (점수, 순위) |
| 게임 진행 | 타임랩스 재생 (1등 플레이어) |
| 게임 진행 | 다음 라운드 전환 |
| 게임 종료 | 최종 결과 표시 (최종 순위, 우승자) |
| 예외 처리 | 플레이어 이탈 처리 (점수 초기화, 게임 종료/계속) |
| 예외 처리 | 방장 이탈 처리 (새 방장 자동 지정) |
| 예외 처리 | 중간 접속 처리 (관전 후 다음 라운드 참여) |
| 기술 요소 | 실시간 유사도 업데이트 (WebSocket / SSE) |
| 기술 요소 | 플레이어 상태 동기화 |
| 기술 요소 | 드로잉 / 게임 기록 데이터 저장 |

---

## 팀원 소개

<table>
  <tbody>
    <tr>
      <td align="center"><b>J023 길연형</b></td>
      <td align="center"><b>J030 김동권</b></td>
      <td align="center"><b>J068 김준서</b></td>
      <td align="center"><b>J256 조천산</b></td>
      <td align="center"><b>J271 최재영</b></td>
    </tr>
    <tr>
      <td align="center">
        <a href="https://github.com/avocado8">
          <img width="120px;" alt="image" src="https://github.com/user-attachments/assets/d36b8a8f-8a7c-4408-b9ba-dff4f59c25cf" /><br />
          <b>Miji</b>
        </a>
      </td>
      <td align="center">
        <a href="https://github.com/kwon204">
          <img width="120px;" height="120px;" alt="image" src="https://github.com/user-attachments/assets/6c3ca6c6-463e-47ce-bacb-c190fab1f4b4" /><br />
          <b>DK</b>
        </a>
      </td>
      <td align="center">
        <a href="https://github.com/oesnuj">
          <img src="https://github.com/user-attachments/assets/2e2e5951-93fa-4665-bff6-3aedc0d2b1b3" width="120px;" alt=""/><br />
          <b>dylan</b>
        </a>
      </td>
      <td align="center">
        <a href="https://github.com/joarthvr">
          <img src="https://avatars.githubusercontent.com/u/58281476?v=4" width="120px;" alt=""/><br />
          <b>Arthur</b>
        </a>
      </td>
      <td align="center">
        <a href="https://github.com/cjy3458">
          <img src="https://github.com/user-attachments/assets/fc5e505d-2dc7-451f-8083-c172bfc62423" width="120px;" alt=""/><br />
          <b>HANNI</b>
        </a>
      </td>
    </tr>
  </tbody>
</table>

### 우리 팀 소개

팀명 : 캠핑처럼⛺ <br><br>
부스트캠프에서 진짜 캠프처럼 즐겁게 프로젝트를 해보자!.<br>
큰 목표를 향해 천천히, 하지만 꾸준히 나아가고 있습니다!

---


## 프로젝트 구조

> 주 단위로 수정될 부분입니다.

### Client
```
client/src/
├── app/
│   ├── config/
│   └── ui/
├── entities/
│   ├── alert/
│   ├── drawing/
│   ├── gameResult/
│   ├── gameRoom/
│   ├── gameSettings/
│   ├── gameStart/
│   ├── player/
│   ├── ranking/
│   ├── roundResult/
│   ├── similarity/
│   └── timer/
├── features/
│   ├── drawingCanvas/
│   ├── drawingToolbar/
│   ├── liveRanking/
│   ├── nickname/
│   ├── playerList/
│   ├── replayingCanvas/
│   ├── roomCode/
│   ├── roomSettings/
│   ├── similarity/
│   ├── socket/
│   └── waitingRoomActions/
├── pages/
│   ├── game/
│   └── home/
├── shared/
│   ├── api/
│   ├── config/
│   ├── lib/
│   ├── model/
│   └── ui/
├── test/
└── widgets/
    ├── drawing/
    ├── gameEnd/
    ├── main/
    ├── prompt/
    ├── roundEnd/
    └── waiting/
```

### Server

```
server/src/
├── common/
│   ├── constants/
│   ├── exceptions/
│   └── types/
├── game/
│   └── dto/
├── play/
│   └── dto/
├── redis/
│   └── cache/
├── round/
│   └── dto/
└── timer/
```



---

## 프로젝트 일정

---

## 인프라 구조

<img width="1000" height="639" alt="image" src="https://github.com/user-attachments/assets/468d34b3-b29c-41be-bacf-56423bdf36ba" />



---
## 관련 문서

---

_마지막 업데이트: 2025.12.15_
