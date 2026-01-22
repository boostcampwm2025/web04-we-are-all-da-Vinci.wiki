## 1. Redis 도입 배경

본 프로젝트는 **실시간 멀티플레이어 게임** 서비스로, 다음과 같은 요구사항을 충족하기 위해 Redis를 도입했습니다.

- **속도와 응답성**
    - 실시간 게임 특성상 낮은 지연 시간과 빠른 읽기/쓰기 성능이 필수
- **게임 상태의 안정적인 유지**
    - 백엔드 서버에 장애가 발생하더라도, 게임 진행 상태(방 정보, 플레이어 상태 등)를 별도로 유지할 필요
- **확장성 고려**
    - 추후 트래픽 증가로 서버가 수평 확장될 경우
    - 여러 백엔드 서버가 동일한 게임 상태를 공유할 수 있는 중앙 상태 저장소 필요

이러한 요구사항을 고려하여 **인메모리 기반의 고성능 Key-Value 저장소인 Redis**를 게임 상태 관리용으로 선택했습니다.

---

## 2. Cloud DB for Cache(NCP) 선택 이유

Redis 운영 환경으로는 **NCP Cloud DB for Cache**를 사용했습니다.

### 선택 이유

- **빠른 초기 구성**
    - 배포 서버를 타겟 그룹(VPC / Subnet 내부)으로 바로 연결 가능
    - Redis 설치, 네트워크 보안 설정 등 초기 인프라 작업을 직접 구성할 필요 없음
- **관리 편의성**
    - 스케일 업 지원
    - 자동 백업 및 장애 대응 옵션 제공
    - 모니터링 및 운영 부담 감소
- **비용 측면에서의 합리성**
    - 희망 규모 기준 비용 계산 시 월 **6만 원 이하**
    - 현재 배포 서버가 1대인 상황에서 비용 부담이 크지 않다고 판단

---

## 3. 희망 서비스 규모

- **동시 접속 유저**: 약 200명
- **동시 게임 방 수**: 최소 50개 이상

---

## 4. Redis에 저장할 데이터 및 메모리 사용량 추정

### 저장 대상 데이터

- 게임방 메타데이터
- 플레이어 목록
- 게임 진행 상태
- (추가) 라운드별 그림 데이터, 채팅 히스토리, 세션 정보 등

### 실제 데이터 구조 예시

```jsx
{
  roomId: "QW!4dMe$",                    // ~10 bytes
  players: [                              // 최대 8명
    {
      socketId: "socketId_123456",       // ~20 bytes
      nickname: "HANNI",                 // ~10 bytes (한글 기준 ~20 bytes)
      isHost: true                       // ~5 bytes
    }
    // × 8명 = ~280 bytes (한글 닉네임 기준 ~360 bytes)
  ],
  phase: "DRAWING",                      // ~10 bytes
  currentRound: 3,                       // ~5 bytes
  settings: {
    drawingTime: 40,                     // ~5 bytes
    totalRounds: 4,                      // ~5 bytes
    maxPlayer: 8                         // ~5 bytes
  }                                      // ~15 bytes
}

```

### 게임방 1개 기준 메모리 사용량

- JSON 데이터: **약 400 ~ 500 bytes**
- Redis Hash 오버헤드: **약 100 ~ 200 bytes**
- **총합: 약 600 ~ 700 bytes / room**

---

### 총 메모리 사용량 계산 (100개 방 기준)

```
실제 사용량:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
게임방 데이터:
- 100개 방 × 700 bytes           = 70 KB
- Redis Key 오버헤드              = 10 KB
- Set 인덱스 (방 목록 관리)       = 5 KB
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
기본 필요량:                      = 85 KB

추가 고려사항:
- 라운드별 그림 데이터 임시 저장   = 50 ~ 100 KB
- 채팅 히스토리 (최근 100개)      = 20 ~ 30 KB
- 세션 정보                       = 10 ~ 20 KB
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
여유 포함 총합:                   ≈ 200 ~ 250 KB

```

→ **Cloud DB for Cache 최소 용량(1.5GB)** 으로도 충분

→ 메모리 **확장은 가능**, 축소는 불가하므로 최소 스펙 선택

---

## 5. Redis 서버 타입 선택: Cluster vs Classic

### Cluster 방식

- 여러 개의 **Master 노드(Shard)** 로 구성
- 키가 여러 샤드에 분산 저장됨
    - → 키 관리 및 구조 설계 난이도 증가
- 일부 노드 장애 발생 시에도 서비스 지속 가능
- 수평 확장 가능
- NCP Redis Cluster 특징
    - 기본 10개 샤드
    - 샤드당 최대 5개 Replica 지원
    - 샤드 = Master
    - Replica = Slave(복제본)

### Classic 방식

- 단일 Master 노드 구조
- 수평 확장 불가
- 구조가 단순하고 비용이 저렴함

---

## 6. 서버 요금 계산 방식

### 기본 계산식

```
시간당 비용 × 24 × 30 × 샤드 수 × (Master + Replica 수)
```

### 예시

- 서버 스펙: 6.4GB
- 샤드: 3개
- Replica: 1개
- 월 기준

```
204원 × 24 × 30 × 3 × 2 = 881,280원

```

---

## 7. 예상 요금 비교 (NCP 계산기 기준)

> https://www.ncloud.com/charge/calc/ko?category=database#cloudDbCache
> 

### 최소 스펙 (1.5GB G3) 기준

- **Cluster**
    - 최소 샤드 3개 + Replica 1개
    - 백업 없음
    - 약 **34만 원**
- **Classic**
    - 약 **5만 6천 원**
    - 고가용성(HA) 사용 시 약 **11만 원**

### 백업 및 HA 사용 여부

- 게임방 데이터는 **영속 보관이 필요 없는 데이터**
    - 게임 진행 중에만 유지되면 충분
- 자동 백업은 필수 요건 아님
- HA 사용 시:
    - Standby Master 추가
    - 자동 장애 복구 가능
    - 비용 약 2배 증가

→ **Classic + (필요 시 HA)** 구조가 현재 프로젝트에 가장 적합하다고 판단

---

## 8. DB 서버 생성 시 트러블슈팅

### 이슈

- Cloud DB for Cache는 **Private Subnet에서만 생성 가능**
- 외부(Local PC)에서 직접 접근 불가

### 대응 방법

- **개발 환경**
    - 로컬 Redis 설치 또는 Docker 기반 Redis 사용
- **운영 환경**
    - NCP Cloud DB for Cache 사용

### 로컬 개발 환경: Docker Compose로 Redis 실행

```yaml
name: daVinci-local-infra

services:
  redis:
    image: redis:7.2
    container_name: daVinci-redis
    ports:
      - "6379:6379"
    volumes:
      - daVinci-redis-data:/data
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "redis-cli ping | grep PONG"]
      interval: 5s
      timeout: 30s
      retries: 3

volumes:
  daVinci-redis-data:

```

- 운영 환경과 최대한 동일한 Redis 환경 사용
- 로컬 개발 및 테스트 용도로 활용