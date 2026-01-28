본 문서는 플레이어 대기열 처리 과정에서 발생할 수 있는 Redis 동시성 문제를 Lua Script를 활용해 해결한 사례를 정리합니다.

---

## 문제 배경

방 입장 로직이 대기열을 거치도록 변경되면서 서버에서는 다음과 같은 흐름으로 처리가 이루어지고 있었습니다.

- 방 최대 인원과 현재 방 인원을 확인합니다.
- 자리가 있을 경우 방장 여부를 판단합니다.
- 방의 플레이어 정보를 업데이트합니다.
- 플레이어 캐시 정보를 업데이트합니다.
- 리더보드 캐시 정보를 업데이트합니다.

Redis는 단일 명령에 대해서는 원자성을 보장하지만, 위와 같은 로직은 여러 Redis 명령으로 나뉘어 실행되고 있어 하나의 작업 흐름 전체에 대한 원자성이 보장되지 않습니다.

---

## 발생 가능한 문제

위 구조에서는 다음과 같은 문제가 발생할 수 있습니다.

### 정원 초과 입장

- 여러 요청이 동시에 현재 인원을 조회할 경우, 모두 자리가 있다고 판단할 수 있습니다.
- 그 결과 방 최대 인원을 초과하여 플레이어가 입장할 가능성이 있습니다.

### 방장 중복 선정

- 여러 요청이 동시에 `players.length`를 확인할 경우 모두 첫 입장자라고 판단할 수 있습니다.
- 이로 인해 방장이 여러 명 지정될 수 있습니다.

---

## 해결 전략 검토

이러한 동시성 문제를 해결하기 위해 다음 두 가지 방안을 검토하였습니다.

- Redis `Lua Script`를 이용해 여러 명령을 하나의 원자적 작업으로 묶는 방법
- Redis `분산 락(Distributed Lock)`을 구현하는 방법

---

## Lua Script 개요

Lua는 가볍고 임베디드가 쉬운 스크립트 언어로, Redis 내부에서도 서버에 내장된 인터프리터를 통해 실행할 수 있습니다.

Lua 코드는 직접 인터프리트되지 않고 바이트코드로 컴파일되어 Lua 가상 머신에서 실행됩니다.

게임 개발 영역에서도 자주 사용됩니다.

---

## Redis에서의 Lua Scripting

Redis는 2.6.0 버전부터 Lua Script 실행을 지원합니다.

`EVAL` 또는 `EVALSHA` 명령을 통해 여러 Redis 명령을 하나의 스크립트로 실행할 수 있으며, Redis 서버는 해당 스크립트를 **단일 명령처럼 취급**합니다.

이로 인해 다음과 같은 특성을 가집니다.

- Redis는 싱글 스레드 이벤트 루프로 명령을 처리합니다.
- Lua Script 실행 동안 다른 클라이언트 요청이 끼어들 수 없습니다.
- 스크립트 전체가 원자적으로 실행됩니다.

Lua 자체가 원자성을 보장하는 것이 아니라, **Redis 서버가 Lua Script 실행을 원자적으로 보장합니다.**

---

## 분산 락 방식 검토

Redis 공식 문서에서 제안하는 분산 락 알고리즘은 `Redlock`입니다.

---

### 단일 인스턴스에서 락 획득

단일 Redis 인스턴스 환경에서는 다음 방식으로 락을 획득할 수 있습니다.

```lua
SET resource_name my_random_value NX PX 30000

```

- 키가 없을 때만 생성됩니다 (`NX`).
- TTL 30초 후 자동 삭제됩니다 (`PX 30000`).
- 값은 모든 클라이언트에서 고유해야 합니다.

락 해제 시에는 다음 스크립트를 사용하여 본인이 획득한 락만 해제하도록 합니다.

```lua
if redis.call("get",KEYS[1]) == ARGV[1] then
    return redis.call("del",KEYS[1])
else
    return 0
end

```

이 랜덤 값은 락 해제 시 안전성을 보장하는 서명(signature) 역할을 하며, 충돌 확률이 극히 낮은 값을 사용해야 합니다.

---

### 클러스터 환경에서 락 획득 (Redlock)

여러 Redis 마스터 노드가 존재하는 환경에서는 Redlock 알고리즘을 사용합니다.

락 획득 절차는 다음과 같습니다.

1. 현재 시간을 기록합니다.
2. 모든 Redis 인스턴스에 동일한 키와 랜덤 값으로 락을 요청합니다.
3. 과반수(N/2 + 1) 이상의 노드에서 락을 획득했고, 소요 시간이 TTL보다 짧다면 성공으로 판단합니다.
4. 실패 시 이미 획득한 락은 모두 해제합니다.

---

## 문제 해결 방법 선택

본 서비스는 Redis 싱글 인스턴스 환경에서 운영되고 있으며, 현재 문제는 분산 서버 간 경쟁이 아니라 하나의 작업 흐름이 여러 Redis 명령으로 나뉘어 실행되는 구조에서 발생하고 있었습니다.

따라서 분산 락 구현보다는, **Lua Script로 전체 로직을 하나의 원자적 작업으로 묶는 방식이 적합하다고 판단하였습니다.**

또한 다음과 같은 환경적 특성을 고려하였습니다.

- 싱글 인스턴스 Redis 사용
- 복제 및 고가용성(HA) 미사용
- 서버 장애 발생률이 낮음

이에 따라 Lua Script 적용만으로도 현재 수준의 동시성 문제는 해결 가능하다고 판단하였습니다.

---

## 구현 내용

기존 입장 로직을 Lua Script 기반의 원자적 처리 방식으로 변경하였습니다.

```tsx
async popAndAddPlayerAtomically(roomId: string): Promise<Player | null> {
  const client = this.redisService.getClient();
  const roomKey = this.getRoomKey(roomId);
  const playerListKey = this.getPlayerListKey(roomId);
  const waitlistKey = `waiting:${roomId}`;

  const luaScript = `
    local roomKey = KEYS[1]
    local playerListKey = KEYS[2]
    local waitlistKey = KEYS[3]
    local ttl = tonumber(ARGV[1])

    local settingsJson = redis.call('HGET', roomKey, 'settings')
    if not settingsJson then return nil end

    local settings = cjson.decode(settingsJson)
    local maxPlayer = tonumber(settings.maxPlayer)
    local currentCount = redis.call('LLEN', playerListKey)

    if currentCount < maxPlayer then
        local playerJson = redis.call('LPOP', waitlistKey)
        if playerJson then
            local player = cjson.decode(playerJson)
            player.isHost = (currentCount == 0)
            local updatedJson = cjson.encode(player)
            redis.call('RPUSH', playerListKey, updatedJson)
            redis.call('EXPIRE', playerListKey, ttl)
            return updatedJson
        end
    end
    return nil
  `;

  const result = await client.eval(luaScript, {
    keys: [roomKey, playerListKey, waitlistKey],
    arguments: [String(REDIS_TTL)],
  });

  return result ? JSON.parse(result as string) : null;
}

```

---

## Lua 문법 요약

- `local`: 지역 변수 선언
- `tonumber()`: 문자열을 숫자로 변환
- `redis.call()`: Lua에서 Redis 명령 실행 (에러 발생 시 중단)
- `if not ... then ... end`: 조건문
- `nil`: null
- `cjson.decode / encode`: JSON 파싱
- `LLEN`, `LPOP`, `RPUSH`: Redis 리스트 명령

---

## 원자적으로 수행되는 작업

해당 스크립트는 다음 과정을 하나의 명령으로 처리합니다.

- 방 설정(settings) 조회
- 최대 인원 확인
- 현재 플레이어 수 조회
- 대기열에서 플레이어 Pop
- 첫 입장자일 경우 방장 지정
- 플레이어 리스트에 추가
- TTL 갱신
- 결과 JSON 반환

---

## 향후 고려 사항

### 성능 영향

- Lua Script는 실행 중 Redis 서버의 이벤트 루프를 점유합니다.
- 스크립트가 길거나 복잡해질 경우 성능 저하 가능성이 있습니다.
- 현재 사용 중인 연산은 단순하여 즉각적인 문제는 없을 것으로 판단합니다.

---

### NCP Cloud DB for Cache 환경 호환성

- 공식 문서상 `EVAL` 사용 제한이 명시되어 있지 않아 사용 가능할 것으로 판단하였습니다.
- EVAL 테스트 명령어 수행 결과 정상 동작을 확인하였습니다.

---

## 참고 자료

- https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/
- https://redis.io/docs/latest/develop/programmability/eval-intro/
- https://www.lua.org/docs.html
- https://helloworld.kurly.com/blog/distributed-redisson-lock/
- https://engineering.linecorp.com/ko/blog/atomic-cache-stampede-redis-lua-script/