![Adobe Express - KakaoTalk_20260126_025924767](https://github.com/user-attachments/assets/34426ffb-bc8b-44e2-a092-2738fa826d09)

## 프로젝트 소개

> 가장 유사하게 그린 사람이 이기는 실시간 드로잉 게임 "우리 모두 다빈치"

부스트캠프에서 팀 회의를 시작할 때, 혹은 잠깐의 휴식 이후 다시 모였을 때 어색한 침묵이 흐른 경험이 있나요?

특히 비대면 모임을 진행하던 도중 회의 중간 지친 분위기를 다시 끌어올리는 데 시간이 걸리곤 합니다.

저희는 이 순간을 부담 없는 웃음으로 풀 수 있는 방법을 고민했고, 그 답을 '게임'에서 찾았습니다.

복잡한 설정 없이 링크 하나로 시작하는 기억력 기반 그리기 게임, **우리 모두 다빈치**를 소개합니다.

---

## 주요 기능

| 카테고리 | 기능 |
|---------|------|
| 방 초대 & 참여 | 링크 하나로 방에 팀원을 초대하거나 참여 |
| 실시간 유사도 랭킹 확인 | 게임 진행 중, 유사도 점수 및 랭킹 실시간 확인 |
| 채팅 | 게임 진행 중 참여자들과 실시간으로 채팅 |
| 중도 입장 & 연습하기 | 게임 진행 중인 방에 입장 시, 대기하는 동안 혼자 연습하기 |
| 예외 처리 | 플레이어 이탈 등의 상황 발생 시에도 안정적으로 게임 진행 |

---

## 기술 스택

### Frontend

<div>
  <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/TailwindCSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="TailwindCSS" />
  <img src="https://img.shields.io/badge/Zustand-000000?style=for-the-badge&logo=react&logoColor=white" alt="Zustand" />
  <img src="https://img.shields.io/badge/Socket.io-010101?style=for-the-badge&logo=socketdotio&logoColor=white" alt="Socket.io" />
  <img src="https://img.shields.io/badge/React_Router-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white" alt="React Router" />
  <img src="https://img.shields.io/badge/Sentry-362D59?style=for-the-badge&logo=sentry&logoColor=white" alt="Sentry" />
</div>

### Backend

<div>
  <img src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" alt="NestJS" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Socket.io-010101?style=for-the-badge&logo=socketdotio&logoColor=white" alt="Socket.io" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis" />
</div>

### Testing & Development Tools

<div>
  <img src="https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white" alt="Vitest" />
  <img src="https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white" alt="Jest" />
  <img src="https://img.shields.io/badge/ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white" alt="ESLint" />
  <img src="https://img.shields.io/badge/Prettier-F7B93E?style=for-the-badge&logo=prettier&logoColor=black" alt="Prettier" />
  <img src="https://img.shields.io/badge/Artillery-FF6C37?style=for-the-badge&logo=artillery&logoColor=white" alt="Artillery" />

</div>

---

## 프로젝트 구조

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

## 인프라 구조

<img width="1000" height="639" alt="image" src="https://github.com/user-attachments/assets/468d34b3-b29c-41be-bacf-56423bdf36ba" />

---

## 팀 소개

팀명 : 캠핑처럼⛺ <br><br>
부스트캠프에서 진짜 캠프처럼 즐겁게 프로젝트를 해보자!<br>
큰 목표를 향해 천천히, 하지만 꾸준히 나아가고 있습니다.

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


---
## 관련 문서

- [배포 링크](https://wlldv.art/)
- [팀 노션](https://clean-toy-3dc.notion.site/Web04_-_we-are-all-da-Vinci-2c32e762b5c48092a073c8f6f11b169c?source=copy_link)
- [제품 백로그](https://clean-toy-3dc.notion.site/Product-Backlog-2d12e762b5c481939f7de58ebc36332b?pvs=73)
- [피그마](https://www.figma.com/design/xtjWjxDsGRfLEFU0fCfZc3/web04-boostcamp?node-id=0-1&t=zdBGXzgd5KJbuOb3-1)