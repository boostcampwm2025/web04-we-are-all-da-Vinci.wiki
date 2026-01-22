## 1. PR 리뷰에서 발견된 문제

강퇴 기능 PR을 올린 뒤 CodeRabbit으로부터 다음과 같은 리뷰를 받았습니다.

<img width="917" height="465" alt="image" src="https://github.com/user-attachments/assets/5392ec0b-2040-4177-ba11-3346d2fe52cd" />

리뷰 내용을 확인한 뒤, 실제 동작에 문제가 있는지 확인하기 위해

브라우저 개발자 도구를 열어 수신되는 이벤트를 점검했습니다.

그 결과, **퇴장된 유저는 이미 `room:kicked` 이벤트를 정상적으로 수신**하고 있었고,

겉보기에는 문제가 없어 보였습니다.

> 그렇다면 왜 이런 리뷰가 달린 것일까?
> 

원인을 분석한 결과, 현재 로직이 기능적으로는 동작하고 있지만 리뷰의 지적 또한 구조적으로 타당한 상황이었습니다.

그 이유는 다음과 같습니다.

> Socket.IO에서 말하는 “room”과
게임 로직에서 사용하는 “room(GameRoom)”은 서로 다른 개념이기 때문입니다.
> 

## 2. Socket.IO의 Room 개념

Socket.IO 공식 문서: https://socket.io/docs/v3/rooms/

Socket.IO에서 제공하는 room은 **서버에 연결된 소켓들을 논리적으로 묶는 그룹**입니다.

- 클라이언트 소켓은 `join()` 으로 특정 room에 참여
- `leave()` 로 room에서 나감
- 서버는 해당 room에 속한 소켓들만을 대상으로 한 이벤트를 브로드캐스트할 수 있음

<img width="688" height="331" alt="image" src="https://github.com/user-attachments/assets/285f5b5b-a4e1-46ac-b08e-63675b9a12ea" />


## 3. 게임 입장 시 수행되는 로직

사용자가 게임방에 입장할 때(`joinRoom`)는 다음 두 가지가 동시에 수행됩니다.

1. **GameRoom 참여**
    - `gameService.joinRoom`
    - Redis에 저장된 게임방(GameRoom)에 플레이어 정보 추가
2. **Socket.IO Room 참여**
    - `client.join(roomId)`
    - 해당 게임방 ID를 이름으로 하는 소켓 룸에 참여

```tsx
@SubscribeMessage(ServerEvents.USER_JOIN)
  async joinRoom(
    @ConnectedSocket() client: Socket,
    @MessageBody() payload: UserJoinDto,
  ): Promise<string> {
    const { nickname, roomId } = payload;
	  
	  // GameRoom에 참여 (Redis에 정보 저장)
    const room = await this.gameService.joinRoom(roomId, nickname, client.id);
    if (room) {
      this.logger.info(
        { clientId: client.id, ...payload },
        'Client Joined Game.',
      );

			// Socket.IO Room에 참여
      await client.join(room.roomId);
      
      this.broadcastMetadata(room);
    } else {
      this.logger.info(
        { clientId: client.id, ...payload },
        'Client Pushed Waiting queue',
      );
      client.emit(ClientEvents.USER_WAITLIST, { roomId });
    }

    return 'ok';
  }
```

## 4. GameRoom과 Socket.IO Room의 역할 차이

### Redis에 저장된 GameRoom

- 게임 상태, 방 설정, 플레이어 정보 저장
- 각 Service 레이어에서 관리
- 소켓 연결 여부와 무관하게 유지되는 데이터
- **비즈니스 로직 상의 방**

---

### Socket.IO Room

- 특정 그룹의 클라이언트에게 메시지를 전송하기 위한 단위
- Gateway(Server)에서 관리
- 브로드캐스트 대상 관리용
- **메시지 전달을 위한 주소록 역할**

## 5. 문제의 핵심: Kick 시 Socket Room에서 나가지 않음

강퇴 로직에서는:

- Redis에 저장된 GameRoom에서는 플레이어가 제거됨
- 그러나 **Socket.IO room에서는 여전히 남아있는 상태**

즉,

> “게임에서는 나갔지만, 소켓 그룹에는 남아 있어 이후 브로드캐스트 이벤트를 계속 수신할 수 있는 구조”
> 

이 때문에 CodeRabbit 리뷰에서 잠재적인 버그 가능성을 지적한 것이었습니다.

기존 로직이 정상 동작하여 실제 문제가 드러나지 않았던 이유는 다음과 같습니다.

- 클라이언트에서 `room:kicked` 이벤트 수신 시
    - 명시적으로 `socket.disconnect()` 처리를 수행 중이었음

이는 “클라이언트가 알아서 잘 끊어주겠지” 라는 낙관적인 가정에 의존한 구조였으며, 서버 측에서 강제적으로 소켓 room에서 제거하는 편이 훨씬 안전합니다.

## 6. 수정된 강제퇴장 로직

`user:kick` 처리 시:

1. Redis(GameRoom)에서 플레이어 제거
2. 대상 유저에게 개인 이벤트 전송
3. Socket.IO room에서 강제 leave
4. 남은 유저들에게 브로드캐스트

하도록 로직을 보완했습니다.

```tsx

  @SubscribeMessage(ServerEvents.USER_KICK)
  async kickUser(
    @ConnectedSocket() client: Socket,
    @MessageBody() payload: UserKickDto,
  ): Promise<string> {
    const { roomId, targetPlayerId } = payload;
    
    // game service에서 gameRoom(redis에 저장된 게임 방) 퇴장 처리
    const { updatedRoom, kickedPlayer } = await this.gameService.kickUser(
      roomId,
      client.id,
      targetPlayerId,
    );

		// 게임룸에서는 퇴장당했으나 소켓룸에는 남아있는 상태
		// 퇴장당한 유저에게 room_kicked를 개인적으로 전송
    this.server
      .to(targetPlayerId)
      .emit(ClientEvents.ROOM_KICKED, { roomId, kickedPlayer });
    this.broadcastMetadata(updatedRoom);

		// 퇴장당한 유저의 소켓을 소켓룸에서도 leave시킴
    const targetPlayerSocket = this.server.sockets.sockets.get(targetPlayerId);
    if (targetPlayerSocket) {
      await targetPlayerSocket.leave(roomId);
    }

		// 방에 남아있는 다른 유저들에게 room_kicked를 브로드캐스트
    this.server
      .to(roomId)
      .emit(ClientEvents.ROOM_KICKED, { roomId, kickedPlayer });
    this.broadcastMetadata(updatedRoom);

    this.logger.info({ clientId: client.id, ...payload }, 'User Kicked');
    return 'ok';
  }
```

## 7. 정리

- GameRoom(Redis)과 Socket.IO Room은 서로 다른 개념
- Kick 시 **양쪽에서 모두 제거**해야 안전
- 기존 구조는 클라이언트 동작에 의존한 취약한 방식
- 서버 주도로 상태 정합성을 보장하도록 개선
- 리뷰를 계기로 잠재 버그를 사전에 제거