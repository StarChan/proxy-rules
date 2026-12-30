# Proxy Routing Rules (V3.0.0)

Updated: `2026-12-30` · Digest: `0552fbfd44f7e57b`

Sanitized generic routing rules compiled for **Shadowrocket (iOS)** and **Mihomo / Clash Verge Rev / FlClash (Windows & Android)**. Contains zero server addresses, credentials, or personal domains.

## Required Node Names

- `ASIA-MAIN`
- `ORACLE-TOKYO`
- `GCP-US`

Daily groups (`OVERSEAS`, `STREAMING`, `CRYPTO`, `TELEGRAM`, `DEVELOPER`) use `fallback` failover (`ASIA-MAIN` -> `ORACLE-TOKYO`). `AI` uses manual `select` pinned to `GCP-US` to prevent IP drift.

## Subscription URLs

- **Shadowrocket (iOS)**: https://raw.githubusercontent.com/StarChan/proxy-rules/main/shadowrocket/Shadowrocket-MultiNode-AI.conf
- **Mihomo Override (Clash Verge Rev / FlClash)**: https://raw.githubusercontent.com/StarChan/proxy-rules/main/mihomo/MultiNode-AI-Override.yaml
- **Mihomo Profile Template**: https://raw.githubusercontent.com/StarChan/proxy-rules/main/mihomo/MultiNode-AI-Profile.template.yaml

