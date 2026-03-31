## 개요

기존 세션 cleanup 로직은 `setTimeout` 기반으로 동작했으며, 이 구조는 블루-그린 배포에서 정상적으로 동작하지 않을 문제가 있었습니다. 

이를 해결하기 위해 Redis 기반의 중앙 스케줄링 구조로 개선했습니다. 

이를 통해:

- 서버 재배포 시에도 cleanup을 보장합니다.
- cleanup 안정성을 확보합니다.

## 문제

### 1. `setTimeout`의 한계

기존 구조:

- `setTimeout`으로 일정 시간 후 cleanup 수행

문제점:

- 서버 메모리에 종속됨.
- 서버 종료 시 callback 실행되지 않음.

### 2. 재배포 환경 문제

블루-그린 배포 상황:

- A 서버의 `setTimeout`이 실행되지 않음.
- cleanup이 누락
- 유령 플레이어이 남을 가능성

## 해결 방법

### Redis Sorted Set 기반 스케줄링 도입

구조:

- score: 만료 timestamp
- value: { playerId, roomId, socketId }

### cleanup 방식 변경

기존:

- `setTimeout` -> 단일 서버

변경:
<img alt="image (2)" src="https://github.com/user-attachments/assets/08797280-d654-4a16-8d2d-7bb58d719882" />


- `setInterval` (1초 주기)
- Redis에서 만료된 세션 조회
- 모든 서버가 동일 로직 수행


## 결과

- 서버 재배포 시에도 cleanup 보장
- cleanup 누락 문제 해결
- 세션 관리 안정성 향상

## 한계 및 고려 사항

- polling 기반으로 인해 미세한 지연이 발생할 수 있습니다. 