본 문서는 프로젝트에서 Nginx를 리버스 프록시로 사용하여 HTTPS 종단 처리, 포트 통합, 백엔드 보호 및 WebSocket 통신을 구성한 방식을 설명합니다.

## Nginx 도입 목적

본 프로젝트에서는 다음과 같은 목적을 위해 Nginx 리버스 프록시를 도입하였습니다.

- **HTTPS 지원**: Let's Encrypt 무료 SSL 인증서를 이용한 보안 통신을 제공합니다.
- **포트 통합**: 80, 443 포트로 모든 트래픽을 처리합니다.
- **보안 강화**: 백엔드 포트(3000)를 외부에 직접 노출하지 않습니다.
- **WebSocket 지원**: Socket.io의 WSS(Secure WebSocket) 연결을 지원합니다.

---

## 전체 아키텍처

```
[개발자 PC]
    ↓ git push (main/MVP/dev 브랜치)
[GitHub Repository]
    ↓ webhook trigger
[GitHub Actions Self-Hosted Runner (NCP 서버 내부)]
    ↓ 자동 빌드 & 배포
[Docker Container - NestJS Backend]
    ↑ proxy_pass (내부 통신)
[Nginx Reverse Proxy (:80, :443)]
    ↑ HTTPS 요청
[Internet - Netlify Frontend]

```

---

## 트래픽 흐름

```
사용자 → https://도메인.com (443)
    → Nginx (SSL 종료)
    → localhost:3000 (Docker 컨테이너)
    → NestJS 애플리케이션
```

---

## nginx.conf 구성 (Reverse Proxy + SSL)

다음은 실제 운영 환경에서 사용 중인 Nginx 설정 파일입니다.

```
# HTTP → HTTPS 리다이렉트
server {
    listen 80;
    server_name 도메인.com;

    # Let's Encrypt 인증서 발급용
    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    # 나머지 요청은 HTTPS로 리다이렉트
    location / {
        return 301 https://$host$request_uri;
    }
}

# HTTPS 서버
server {
    listen 443 ssl http2;
    server_name 도메인.com;

    # SSL 인증서 (Let's Encrypt)
    ssl_certificate /etc/letsencrypt/live/도메인.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/도메인.com/privkey.pem;

    # 보안 헤더
    add_header Strict-Transport-Security "max-age=63072000" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;

    # API 요청 프록시
    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # WebSocket 프록시 ([Socket.io](http://socket.io/))
    location /socket.io/ {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_connect_timeout 7d;
    }
}

```

---

## 설정 이유

각 설정은 다음 목적을 가지고 있습니다.

- **HTTP/2 지원**: 멀티플렉싱과 헤더 압축을 통해 성능을 향상시킵니다.
- **HSTS 헤더**: 브라우저가 HTTPS 연결만 사용하도록 강제합니다.
- **WebSocket 전용 location**: Socket.io 기반 실시간 통신을 안정적으로 지원합니다.
- **X-Forwarded-Proto**: 백엔드 애플리케이션이 HTTPS 요청임을 인지할 수 있도록 전달합니다.

---

## 운영 및 관리

### 일상적인 운영 명령어

```bash
cd ~/deploy

# 컨테이너 관리
docker compose up -d          # 시작
docker compose down           # 중지
docker compose restart        # 재시작
docker compose up -d --build  # 재빌드 및 시작

# 로그 확인
docker compose logs -f backend
docker compose logs --tail=100 backend

# Nginx 관리
sudo nginx -t
sudo systemctl reload nginx

```

---

### SSL 인증서 관리

```bash
sudo certbot certificates      # 인증서 확인
sudo certbot renew             # 수동 갱신
```