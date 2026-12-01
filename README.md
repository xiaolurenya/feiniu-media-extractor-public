# 媒资下载台 · 公开部署仓库
本仓库只提供 Docker Compose 部署说明，用于拉取 Docker Hub 镜像运行。**核心 Git 源码不公开**。
## Docker Hub 镜像
```text
xiaoluya/feiniu-media-extractor:1.0.7
xiaoluya/feiniu-media-extractor:latest
```
镜像 digest：
```text
sha256:ce8917f0d8d629344fd064ed71760837fc517b3be9ef965960e0751abeaddce5
```
仓库地址：
```text
https://hub.docker.com/r/xiaoluya/feiniu-media-extractor
```
## docker-compose.yml
把下面内容保存为 `docker-compose.yml`：
```yaml
services:
  media-extractor:
    image: xiaoluya/feiniu-media-extractor:1.0.7
    container_name: feiniu-media-extractor
    restart: unless-stopped
    ports:
      - "8765:8765"
    volumes:
      - ./downloads:/downloads
      - ./logs:/app/logs
    environment:
      TZ: Asia/Shanghai
      PORT: "8765"
      DOWNLOAD_DIR: /downloads
      FFMPEG_PATH: /usr/bin/ffmpeg
      NODE_BIN: node
      CHROMIUM_PATH: /usr/bin/chromium
      DEFAULT_SPEED_MODE: fast
      YTDLP_CONCURRENT_FRAGMENTS: "16"
      ARIA2_MAX_CONNECTION: "16"
      MAX_FILESIZE: "1500M"
      YTDLP_FORMAT: "best[height<=720]/best"
      YTDLP_EXTRA: ""
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen("http://127.0.0.1:8765/api/health", timeout=5)"]
      interval: 30s
      timeout: 8s
      retries: 3
      start_period: 20s
```
## 启动
```bash
docker compose pull
docker compose up -d
```
打开：
```text
http://设备IP:8765
```
## 下载模式
- `fast`：极速，720P 内，aria2c 16 分片；
- `balanced`：均衡，1080P 内，12 分片；
- `best`：原画，最高可用清晰度，16 分片。
默认模式由 `DEFAULT_SPEED_MODE` 控制，也可以在网页里每次任务单独选择。
## 说明
- 仅处理公开可访问的视频 / 图集分享链接；
- 下载结果通常来自平台原始媒体地址，不含平台后加的分享水印；
- 不会去除作者上传前烧进画面的 Logo / 字幕水印；
- 支持自定义下载目录；
- 抖音使用浏览器获取真实 CDN 地址后走 aria2c 多连接分片，失败自动回退 yt-dlp；
- 私有核心 Git 源码仓库：`feiniu-media-extractor-src`（不公开）。

