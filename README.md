# 媒资下载台 · 公开部署仓库

本仓库只提供 Docker Compose 部署说明，用于拉取镜像运行。**核心解析源码不公开**。

## 使用

```bash
cp .env.example .env
docker compose up -d
```

打开：

```text
http://设备IP:8765
```

## 说明

- 仅处理公开可访问的视频 / 图集分享链接；
- 下载结果通常来自平台原始媒体地址，不含平台后加的分享水印；
- 不会去除作者上传前烧进画面的 Logo / 字幕水印；
- 支持自定义下载目录；
- 私有核心源码仓库：`feiniu-media-extractor-src`（不公开）。

镜像地址：

```text
ghcr.io/xiaolurenya/feiniu-media-extractor:latest
```
