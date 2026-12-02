# 链取 Lianqu

> 自有 NAS / 服务器上的链接转存工具。粘贴公开分享链接，解析原始文件地址，保存到本地目录。

链取面向飞牛 NAS、x86 服务器与 ARM 设备提供网页端下载体验。解析与下载均运行在自有设备上，不需要手机 App，不需要注册账号。

## 功能

- 公开视频 / 图集分享链接解析
- 尽量获取平台原始文件地址，减少平台后加的分享标记
- 抖音公开内容：本地浏览器生成匿名 Cookie 与签名，获取真实 CDN 地址
- 其它公开视频站：使用 `yt-dlp` 解析下载
- `aria2c` 多连接分片下载、断点续传
- 极速 / 均衡 / 原画三种下载模式
- 自定义保存目录
- 任务状态、下载日志、文件列表
- 桌面端响应式管理界面
- 飞牛 FPK 安装
- Docker Hub 多架构镜像，支持 x86_64 / ARM64

## 平台支持

| 项目 | 支持情况 |
| --- | --- |
| 飞牛 NAS | FPK 安装 / Docker Compose |
| x86_64 / amd64 | 支持 |
| ARM64 / aarch64 | 支持 |
| Docker Hub 多架构 manifest | 支持 |
| 网页访问 | 支持 |
| 手机 App | 不需要 |

## 镜像

```text
xiaoluya/feiniu-media-extractor:1.0.8
xiaoluya/feiniu-media-extractor:latest
```

当前多架构 digest：

```text
sha256:a4a6491e36e259a4715c035d37292527cc7be2ad9df30d1e5297918a76e71656
```

Docker Hub：

```text
https://hub.docker.com/r/xiaoluya/feiniu-media-extractor
```

## 快速部署

新建 `docker-compose.yml`：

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
      PORT: "8765"
      DOWNLOAD_DIR: /downloads
      DEFAULT_SPEED_MODE: fast
      YTDLP_CONCURRENT_FRAGMENTS: "16"
      ARIA2_MAX_CONNECTION: "16"
      MAX_FILESIZE: "1500M"
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8765/api/health', timeout=5)"]
      interval: 30s
      timeout: 8s
      retries: 3
      start_period: 20s
```

启动：

```bash
docker compose up -d
```

访问：

```text
http://设备IP:8765
```

## 飞牛 FPK

飞牛应用中心对 `platform = all` 校验较严格。v1.0.9 使用本机官方 `fnpack create` / `fnpack build` 模板重打包，并按架构分别发布：

```text
Lianqu-1.0.9-x86-Feiniu.fpk
Lianqu-1.0.9-arm-Feiniu.fpk
```

下载：

```text
https://github.com/xiaolurenya/feiniu-media-extractor-public/releases/download/lianqu-v1.0.9/Lianqu-1.0.9-x86-Feiniu.fpk
https://github.com/xiaolurenya/feiniu-media-extractor-public/releases/download/lianqu-v1.0.9/Lianqu-1.0.9-arm-Feiniu.fpk
```

按 NAS 架构选择对应包。

FPK 特性：

- 使用官方 `fnpack` 模板构建
- `platform = x86` / `platform = arm` 明确分平台
- 去掉易触发校验问题的 `os_min_version`
- 固定高端口 `8765`
- `desktop_applaunchname = Lianqu.Application` 与 `ui/config` 完全一致
- `config/privilege` / `config/resource` 按官方模板格式
- ICON.PNG / ICON_256.PNG 均为 RGBA 透明圆角图标
- 绑定 Docker Hub 多架构 digest

## 下载模式

| 模式 | 说明 |
| --- | --- |
| `fast` | 极速，优先较小体积格式，16 分片 |
| `balanced` | 均衡，优先 1080P 内格式，12 分片 |
| `best` | 原画，取最高可用清晰度，16 分片 |

默认模式：

```text
DEFAULT_SPEED_MODE=fast
```

可在网页每次任务单独切换。

## 常用环境变量

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `PORT` | `8765` | 网页服务端口 |
| `DOWNLOAD_DIR` | `/downloads` | 默认保存目录 |
| `DEFAULT_SPEED_MODE` | `fast` | 默认下载模式 |
| `YTDLP_CONCURRENT_FRAGMENTS` | `16` | HLS / DASH 并发分片 |
| `ARIA2_MAX_CONNECTION` | `16` | aria2c 最大连接数 |
| `MAX_FILESIZE` | `1500M` | 单文件体积上限 |
| `TZ` | `Asia/Shanghai` | 时区 |

## 目录

```text
downloads/   下载文件
logs/        服务日志
```

Docker Compose 部署时，上述目录位于 compose 文件同级目录。FPK 安装时，由飞牛应用数据目录统一管理。

## 使用边界

- 仅处理公开可访问的视频 / 图集内容
- 不处理登录、会员、私密、付费或 DRM 内容
- 不承诺全平台支持；平台接口变化可能影响解析结果
- 不移除作者上传前已烧录进画面的 Logo、字幕或角标水印
- 下载能力受源站、网络环境与 `yt-dlp` 支持范围影响

## 仓库说明

本仓库用于发布镜像拉取方式、Compose 配置、FPK 下载与部署文档。核心解析实现保存在私有仓库，不随公开仓库发布。

## 链接

- Docker Hub：`https://hub.docker.com/r/xiaoluya/feiniu-media-extractor`
- FPK Release：`https://github.com/xiaolurenya/feiniu-media-extractor-public/releases/tag/lianqu-v1.0.9`
- 公开部署仓：`https://github.com/xiaolurenya/feiniu-media-extractor-public`
- 私有核心源码仓：`feiniu-media-extractor-src`
