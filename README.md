# 轻影 · 公开部署仓库

本仓库只提供 Docker Compose 部署说明，用于拉取 Docker Hub 多架构镜像运行。**核心 Git 源码不公开**。

## Docker Hub 多架构镜像

```text
xiaoluya/feiniu-media-extractor:1.0.8
xiaoluya/feiniu-media-extractor:latest
```

支持：

```text
x86_64 / amd64
ARM64 / aarch64
```

多架构 digest：

```text
sha256:a4a6491e36e259a4715c035d37292527cc7be2ad9df30d1e5297918a76e71656
```

## docker-compose.yml

```yaml
services:
  media-extractor:
    image: xiaoluya/feiniu-media-extractor:1.0.8@sha256:a4a6491e36e259a4715c035d37292527cc7be2ad9df30d1e5297918a76e71656
    container_name: feiniu-media-extractor
    restart: unless-stopped
    ports:
      - "8765:8765"
    volumes:
      - ./downloads:/downloads
      - ./logs:/app/logs
    environment:
      TZ: Asia/Shanghai
      DEFAULT_SPEED_MODE: fast
      YTDLP_CONCURRENT_FRAGMENTS: "16"
      ARIA2_MAX_CONNECTION: "16"
```

## 飞牛 FPK

```text
Qingying-1.0.8-Feiniu.fpk
```

支持 x86_64 / ARM64 飞牛 NAS。
