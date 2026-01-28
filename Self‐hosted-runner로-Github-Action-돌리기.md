본 문서는 프로젝트에서 깃허브 액션을 돌리기 위한 러너로 **셀프 호스티드 러너**를 채택한 이유와 실제 적용 사례를 설명합니다.

## GitHub Actions Runner 개요

GitHub Actions Runner는 GitHub Actions의 workflow 작업을 실제로 수행하는 애플리케이션입니다.

Runner는 크게 **GitHub-Hosted Runner**와 **Self-Hosted Runner** 두 가지 방식으로 사용할 수 있습니다.

### GitHub-Hosted Runner

GitHub에서 제공하는 호스팅 VM으로, 운영체제와 주요 개발 도구가 사전에 설치된 상태로 제공됩니다.

VM 이미지에는 다음과 같은 요소가 포함되어 있습니다.

- OS
- 패키지 매니저
- 서드파티 저장소 및 패키지

운영체제별로 대표적으로 포함된 도구는 다음과 같습니다.

- Ubuntu: Docker, Git, MongoDB, Google Cloud CLI 등
- macOS: aws-cli v2, Azure/Bicep 등

커스텀 이미지를 사용할 수도 있으며, workflow 실행 시마다 완전히 초기화된 새 인스턴스가 생성되어 항상 동일한 환경에서 작업이 수행됩니다.

---

### Self-Hosted Runner

Self-Hosted Runner는 GitHub-Hosted Runner와 달리 사용자가 직접 호스팅하는 Runner입니다.

GitHub-Hosted Runner에 비해 다음과 같은 특징을 가집니다.

- 서버 환경에 대한 자유로운 설정과 제어가 가능합니다.
- 프로젝트 규모에 맞춰 하드웨어 구성을 조정할 수 있습니다.
- 물리 서버, 가상 머신, 컨테이너, 온프레미스, 클라우드 등 어떤 형태로든 구축할 수 있습니다.

다만, 운영체제 업데이트, 보안 패치 적용, 장애 대응 등 서버 운영에 대한 책임은 사용자에게 있습니다.

---

### GitHub-Hosted Runner vs Self-Hosted Runner

| 항목 | GitHub-Hosted Runner | Self-Hosted Runner |
|------|--------------------|------------------|
| 실행 위치 | GitHub가 제공하는 클라우드 VM | 사용자가 직접 운영하는 서버(NCP, EC2, 온프레미스 등) |
| 비용 구조 | 무료 할당량 초과 시 과금 | 서버 비용만 부담 (추가 러너 비용 없음) |
| 빌드 시간 | 매 실행마다 새 VM 프로비저닝 | 항상 켜진 서버에서 실행 → 빠름 |
| 네트워크 지연 | GitHub ↔ 서버 간 전송 필요 | 배포 대상 서버 내부 실행 가능 |
| 보안 | GitHub 인프라에 코드 전달됨 | 내부 서버에서만 코드 처리 |
| 환경 커스터마이징 | 사전 설치 도구 위주 | 자유롭게 설치 가능 |
| 배포 시나리오 | 원격 서버에 SSH 접속 후 배포 | 서버 내부에서 직접 Docker 실행 |
| 확장성 | 러너 자동 확장 가능 | 직접 러너 수평 확장 필요 |
| 운영 부담 | 거의 없음 | 러너 유지보수 필요 (업데이트, 장애 대응) |
| 장애 영향 범위 | GitHub 인프라 의존 | 러너 서버 장애 시 CI/CD 중단 |
| 주 사용 사례 | 테스트, 린트, 빌드 | 프로덕션 배포, 내부망 서비스 |

---

## Self-Hosted Runner 선택 이유

본 프로젝트에서는 다음과 같은 이유로 Self-Hosted Runner를 채택하였습니다.

- **비용 절감**: GitHub Actions 무료 플랜의 분 단위 제한을 회피하기 위함입니다.
- **빠른 배포**: NCP 서버 내부에서 직접 실행하여 네트워크 지연을 최소화합니다.
- **보안**: 외부 Runner로 코드가 전달되지 않고 자체 서버에서 처리됩니다.

---

## GitHub Actions Workflow

### .github/workflows/deploy-backend.yml
```yml
name: Deploy Backend to NCP

on:
  workflow_dispatch: # 수동 실행 지원
  push:
    branches:
      - main
      - MVP
      - develop
    paths:
      - "server/**"
      - ".github/workflows/deploy-backend.yml"

jobs:
  deploy:
    runs-on: self-hosted # NCP 서버에서 실행

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Pull latest changes
        run: |
          cd ~/web04-we-are-all-da-Vinci
          git pull origin ${{ github.ref_name }}

      - name: Build and deploy with Docker Compose
        run: |
          cd ~/deploy
          docker compose down
          docker compose up -d --build

      - name: Wait for container to be healthy
        run: |
          echo "Waiting for container to start..."
          sleep 10

      - name: Check container status
        run: |
          docker ps
          echo "Checking API health..."
          curl -f <http://localhost:3000> || exit 1

      - name: Show container logs
        if: always()
        run: |
          cd ~/deploy
          docker compose logs --tail=50
```

### 워크플로우 특징

| 항목 | 설정 |
| -- | -- |
| 트리거 브랜치 | main, MVP, dev |
| 수동 실행 | workflow_dispatch 지원 |
| Path 필터 | server/** 변경 시에만 실행 |
| 러너 | NCP 서버 내 Self-Hosted Runner |