---
description: "포트 80·443을 열지 않고 Cloudflare Tunnel 뒤에서 Corvus를 운영하는 방법: 공유 Docker 네트워크 구성, 리디렉션 루프를 막기 위한 https://corvus:443 연결, DNS-01 인증서, CF-Connecting-IP로 실제 방문자 IP 읽기."
keywords: [Cloudflare Tunnel, cloudflared, CGNAT, 리버스 프록시, Corvus, CF-Connecting-IP, DNS-01, 신뢰 프록시, Docker Compose]
---

# Cloudflare Tunnel 뒤에서 Corvus 운영하기

서버가 CGNAT 뒤에 있거나 공인 IP가 없다면 Corvus 옆에 `cloudflared`를 같은 Docker 네트워크로 띄우면
됩니다. Cloudflare가 엣지에서 공개 접속을 받아 아웃바운드 터널로 Corvus에 전달하므로, 공유기에서
`80`·`443` 포트를 포트 포워딩할 필요가 없고 관리자 콘솔용 `9443` 포트도 로컬에만 둘 수 있습니다.

## 1. 공유 Docker 네트워크에 `cloudflared`와 Corvus 띄우기

`cloudflared`와 Corvus가 함께 쓰는 전용 Docker 네트워크(예: `172.30.0.0/24` 대역과 `cloudflared`의
고정 IP)를 구성합니다.

```yaml
services:
  corvus:
    image: 'ghcr.io/corvus-gateway/gateway:latest'
    restart: unless-stopped
    ports:
      - '127.0.0.1:9443:9443'
    volumes:
      - ./data:/data
    networks:
      - tunnel
      - proxy

  cloudflared:
    image: 'cloudflare/cloudflared:latest'
    restart: unless-stopped
    command: tunnel --no-autoupdate run
    environment:
      TUNNEL_TOKEN: '${CLOUDFLARE_TUNNEL_TOKEN}'
    networks:
      tunnel:
        ipv4_address: 172.30.0.10

  app:
    image: 'your-app:latest'
    networks:
      - proxy

networks:
  tunnel:
    ipam:
      config:
        - subnet: 172.30.0.0/24
  proxy:
    external: true
```

백엔드 앱은 `proxy` 네트워크에 두고([첫 프록시 호스트](../getting-started/first-host.md) 참고), 아래의
**신뢰 프록시**가 `cloudflared`만 신뢰하도록 `cloudflared`는 전용 `tunnel` 네트워크에 둡니다.
`9443` 포트는 `127.0.0.1`에 바인딩하거나 LAN·VPN에서만 접근하도록 제한하세요.

## 2. DNS-01으로 인증서 발급받기

Let's Encrypt HTTP-01은 인터넷에서 80 포트로 들어오는 검증 요청이 필요하므로 터널만 사용하는
서버에서는 실패합니다. Cloudflare API 토큰(`dns_cloudflare_api_token`, **Zone → DNS → Edit** 및
**Zone → Read** 권한 필요)으로 **DNS-01** 인증서를 발급받으세요
([인증서 — DNS-01](../proxy/certificates.md#dns-01) 참고).

## 3. 터널 대상을 HTTP가 아닌 HTTPS로 지정하기

Cloudflare Zero Trust(**Networks → Tunnels → Public Hostname**)에서 다음처럼 설정합니다.

- **Service Type**을 `HTTPS`, **URL**을 `http://corvus:80`이 아닌 `corvus:443`으로 지정합니다.
- **Additional application settings → TLS**에서 **Origin Server Name**에 공개 도메인(예:
  `app.example.com`)을 입력해 Corvus가 TLS 핸드셰이크 시 알맞은 인증서를 선택하도록 합니다.

`https://corvus:443`이어야 하는 이유: 프록시 호스트에 **HTTPS로 강제 이동**이 켜져 있으면 Corvus는
일반 HTTP(`scheme = http`)로 도착한 모든 요청을 `https://`로 리디렉션합니다. 터널이
`http://corvus:80`으로 연결하면 Cloudflare가 `301` 리디렉션을 받고 다시 터널을 통해 HTTP로
요청하면서 무한 리디렉션 루프에 빠집니다.

## 4. 실제 방문자 IP 설정하기

터널을 통해 들어오는 요청은 Cloudflare 공식 엣지 IP 대역이 아니라 `cloudflared` 컨테이너에서
직접 TCP 연결이 옵니다. 따라서 프록시 호스트에서 **클라이언트 IP → Cloudflare**를 고르면 출발지 IP가
Docker 컨테이너 IP라서 방문자 IP를 읽지 못합니다.

대신 **신뢰 프록시**를 설정하세요.

1. **네트워크**를 엽니다.
   - **신뢰 프록시 CIDR**에 `cloudflared`의 고정 IP(예: `172.30.0.10/32` 또는 전용 `tunnel` 서브넷)를
     넣습니다.
   - **실제 IP 헤더**를 `CF-Connecting-IP`로 고릅니다.
2. **프록시 호스트**에서 해당 호스트를 편집해 **클라이언트 IP**를 **신뢰 프록시**로 바꿉니다.

!!! warning
    신뢰 프록시를 잘못 지정하면 클라이언트가 IP를 위조해 Rate Limit과 접근 목록을 우회할 수 있습니다.
    전용 `cloudflared` 주소나 서브넷만 등록하고, `cloudflared` 자체에는 외부 공개 포트를 열지 마세요
    ([프록시 호스트 — 클라이언트 IP](../proxy/proxy-hosts.md#client-ip) 참고).

## 5. 방문자 IP 확인하기

브라우저에서 공개 도메인으로 접속한 뒤 Corvus의 **트래픽 관제 → 요청 로그**를 엽니다.
요청 기록에 `172.30.0.10`이 아니라 방문자의 실제 공인 IP가 보이면 정상입니다.
