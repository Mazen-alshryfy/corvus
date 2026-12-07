---
description: "How to run Corvus behind a Cloudflare Tunnel without opening ports 80 or 443: Compose network setup, pointing the tunnel at https://corvus:443 to prevent redirect loops, DNS-01 certificates, and reading real visitor IPs with CF-Connecting-IP."
keywords: [Cloudflare Tunnel, cloudflared, CGNAT, reverse proxy, Corvus, CF-Connecting-IP, DNS-01, trusted proxies, Docker Compose]
---

# Corvus behind a Cloudflare Tunnel

If your server sits behind CGNAT or has no public IP address, run `cloudflared` alongside Corvus on a
shared Docker network. Cloudflare terminates public connections at its edge and forwards traffic
through the outbound tunnel to Corvus — so you do not need to forward ports `80` or `443` on your
router, and port `9443` stays local for the admin console.

## 1. Run `cloudflared` and Corvus on a shared Docker network

Give `cloudflared` and Corvus a shared Docker network with a dedicated subnet (for example
`172.30.0.0/24` with `cloudflared` at a fixed address, or the subnet itself if only `cloudflared`
and Corvus use that tunnel network):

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

Put your backend apps on `proxy` (see [First proxy host](../getting-started/first-host.md)), and
keep `cloudflared` on the dedicated `tunnel` network so **Trusted proxies** below trusts only
`cloudflared`. Keep port `9443` bound to `127.0.0.1` or reachable only from your LAN or VPN.

## 2. Issue a certificate with DNS-01

Let's Encrypt HTTP-01 checks port `80` from the internet, which fails when no public port forwards to
your server. Issue a certificate with **DNS-01** instead using a Cloudflare API token
(`dns_cloudflare_api_token`, needing **Zone → DNS → Edit** and **Zone → Read**; see
[Certificates — DNS-01](../proxy/certificates.md#dns-01)).

## 3. Point the tunnel at HTTPS, not HTTP

In Cloudflare Zero Trust (**Networks → Tunnels → Public Hostname**):

- Set **Service Type** to `HTTPS` and **URL** to `corvus:443` (not `http://corvus:80`).
- Under **Additional application settings → TLS**, set **Origin Server Name** to your public domain
  (for example `app.example.com`) so Corvus selects the matching certificate during the TLS
  handshake.

Why `https://corvus:443` matters: when **Force HTTPS** is enabled on a proxy host, Corvus redirects
any request that arrives over plain HTTP (`scheme = http`) to `https://`. If the tunnel sends
`http://corvus:80`, Cloudflare receives a `301` redirect to `https://`, reconnects to the tunnel over
HTTP again, and causes an infinite redirect loop.

## 4. Configure real visitor IPs

Through a tunnel, Corvus receives TCP connections from the `cloudflared` container rather than from
Cloudflare's published edge IP ranges. Choosing **Client IP → Cloudflare** on the proxy host will not
extract the visitor's address because the source IP is the container's Docker address, not a
Cloudflare edge CIDR.

Instead, configure **Trusted proxies**:

1. Open **Network**:
   - Under **Trusted proxy CIDRs**, add `cloudflared`'s fixed IP (for example `172.30.0.10/32`, or
     the dedicated `tunnel` subnet).
   - Set **Real IP header** to `CF-Connecting-IP`.
2. Edit your proxy host in **Proxy hosts** and set **Client IP** to **Trusted proxies**.

!!! warning
    A wrong trusted-proxy setting lets clients spoof their IP and bypass rate limits and access
    lists. Only list the dedicated `cloudflared` address or subnet, and make sure `cloudflared` runs
    with no public ports of its own (see [Proxy hosts — Client IP](../proxy/proxy-hosts.md#client-ip)).

## 5. Verify visitor IPs

Open your public domain in a browser, then open **Traffic monitor → Request logs** in Corvus.
Requests should show visitors' real public IP addresses rather than `172.30.0.10`.
