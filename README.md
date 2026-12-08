# imaginary — 高性能 HTTP 图片处理微服务

**[高性能](#性能与基准)**、用 Go 编写的 **HTTP 图片处理 [微服务](http://microservices.io/patterns/microservices.html)**，底层依赖 [bimg](https://github.com/h2non/bimg) 和 [libvips](https://github.com/libvips/libvips)。

`imaginary` 可作为私有或公共 HTTP 服务，用于大规模图片处理，原生支持 **Docker** 部署。
它几乎零依赖，仅使用 Go 标准库 [`net/http`](https://pkg.go.dev/net/http)，不引入额外抽象，以获得更好的[性能](#性能与基准)。

通过简单的 [HTTP API](#http-api) 暴露多种[图片操作](#支持的图片操作)，并可选支持 **API Token 鉴权**、**URL 签名保护**、**HTTP 并发限流** 以及面向 Web 客户端的 **CORS**。

`imaginary` **可从 HTTP POST 请求体**、**服务器本地路径** 或 **远程 HTTP 服务器** 读取图片，支持 **JPEG**、**PNG**、**WEBP**、**HEIF**，在 `libvips` 编译了对应绑定的情况下还支持 **TIFF**、**PDF**、**GIF**、**SVG**。
输出格式支持 JPEG、PNG、WEBP，并可在它们之间透明转换。

此外还支持**占位图兜底**：即使发生处理错误或服务端异常，也能返回一张与请求尺寸/格式匹配的占位图，错误详情会以 JSON 形式写入响应头 `Error`。

> 本仓库为 **imaginary 的定制分叉版本**（fork），出于**信息安全管理（IS）** 的要求，基础镜像、依赖版本与构建流程均已固定，**请使用本 README 中的打包流程构建**，不要直接使用上游 `h2non/imaginary` 镜像。

## 目录

- [本仓库使用的组件与版本](#本仓库使用的组件与版本)
- [支持的图片操作](#支持的图片操作)
- [环境要求](#环境要求)
- [快速开始](#快速开始)
- [打包与发布流程](#打包与发布流程)
  - [方式一：Docker 镜像（推荐，生产使用）](#方式一docker-镜像推荐生产使用)
  - [方式二：本地编译二进制](#方式二本地编译二进制)
  - [方式三：Makefile 快捷命令](#方式三makefile-快捷命令)
  - [方式四：VS Code Dev Container / docker-compose](#方式四vs-code-dev-container--docker-compose)
  - [构建产物校验](#构建产物校验)
- [运行与部署](#运行与部署)
- [推荐资源配置](#推荐资源配置)
- [生产注意事项](#生产注意事项)
- [水平扩展](#水平扩展)
- [命令行参数](#命令行参数)
- [HTTP API](#http-api)
- [日志](#日志)
- [许可证](#许可证)

## 本仓库使用的组件与版本

以下版本由本仓库的 [`Dockerfile`](./Dockerfile)、[`go.mod`](./go.mod) 和 [`.devcontainer/Dockerfile`](./.devcontainer/Dockerfile) 锁定。**这些版本是 IS 审核通过并使用的版本，升级需经过 IS 重新评估。**

### 运行时与基础环境

| 组件 | 版本 | 说明 |
| --- | --- | --- |
| 构建镜像 | `golang:1.17-bullseye` | Dockerfile 第一节 `FROM` |
| 运行镜像 | `debian:bullseye-slim` | 只包含运行期依赖 |
| 目标架构 | `linux/amd64`（按构建机 `uname -m` 运行时加载 jemalloc） | 多架构构建需另行评估 |
| libvips | **8.12.2** | 从源码编译，`ARG LIBVIPS_VERSION=8.12.2` |
| golangci-lint | 1.29.0 | 预装在构建阶段，用于质量检查 |
| jemalloc | `libjemalloc2`（通过 `LD_PRELOAD` 加载） | 缓解内存碎片，降低常驻内存 |

### Go 依赖（go.mod）

| 模块 | 版本 | 用途 |
| --- | --- | --- |
| `github.com/h2non/bimg` | **v1.1.7** | libvips 的 Go 绑定，核心图片处理 |
| `github.com/h2non/filetype` | v1.1.0 | 根据文件头魔数识别图片类型 |
| `github.com/rs/cors` | v0.0.0-20170727213201-7af7a1e09ba3 | CORS 中间件 |
| `github.com/throttled/throttled/v2` | v2.15.0 | HTTP 并发限流 |

Go 模块版本：`go 1.12`（go.mod 声明），实际构建使用 Go 1.17。

### libvips 支持的图片格式（由 Dockerfile 安装的库决定）

JPEG（`libjpeg62-turbo`）、PNG（`libpng`）、WebP（`libwebp`）、TIFF（`libtiff5`）、GIF（`libgif`）、HEIF（`libheif`）、EXIF（`libexif`）、SVG（`librsvg2`）、PDF（`libpoppler-glib8`）、ImageMagick（`libmagickwand`）、文本水印（`libpango`）、ImageQuant 量化（`libimagequant`）等。

### 本分叉相对上游的改动

- **基础镜像源固定到 Debian 归档源**：`bullseye` 已迁移到 `archive.debian.org`，Dockerfile 中将 apt 源改写为归档地址并关闭 Release 有效期检查，避免安装时出现 404。
- **Go 模块代理设置为国内镜像**：构建阶段使用 `GOPROXY=https://goproxy.cn,direct` 加速依赖下载（如在外网环境可改为 `https://proxy.golang.org,direct`）。
- **构建时运行测试**：`go test ./... -test.v -race` 作为构建环节的一部分，测试不通过则镜像构建失败。
- **以非 root 用户运行**：运行阶段使用 `USER nobody`。
- **内存分配器**：运行阶段设置 `LD_PRELOAD=/usr/local/lib/libjemalloc.so`。

## 支持的图片操作

- 缩放（Resize）
- 放大（Enlarge）
- 裁剪（Crop）
- 智能裁剪（SmartCrop，基于 [libvips 内置算法](https://github.com/libvips/libvips/blob/master/libvips/conversion/smartcrop.c)）
- 旋转（Rotate，支持基于 EXIF 方向的自动旋转）
- 自动旋转（AutoRotate）
- 垂直翻转（Flip）／水平翻转（Flop）
- 缩放因子（Zoom）
- 缩略图（Thumbnail）
- 适应尺寸（Fit）
- 单次请求内执行多个操作的[流水线（Pipeline）](#get--post-pipeline)
- 区域截取（Extract）
- 图片外扩/补边（Embed/Extend，支持白、黑、镜像、复制或自定义背景色）
- 文本水印（Watermark）
- 图片水印（WatermarkImage）
- 自定义输出色彩空间
- 格式转换（可设置质量/压缩级别）
- 图片信息（尺寸、格式、方向、透明通道等）
- 出错时返回默认或自定义占位图
- 高斯模糊（Blur）

## 环境要求

### 仅运行 Docker 镜像

- Docker 20.10+（支持 `build-arg` 与多阶段构建）

### 本地编译二进制

- [libvips](https://github.com/libvips/libvips) **8.12.2**（建议与镜像保持完全一致，避免行为差异）
- 兼容 C 的编译器，如 gcc 4.6+ 或 clang 3.0+
- Go **1.17**
- `pkg-config`（编译 `bimg` 时需要）

安装 libvips（Debian/Ubuntu 等）：

```bash
# 与 Dockerfile 一致地从源码编译，确保版本为 8.12.2
sudo apt-get update
sudo apt-get install --no-install-recommends -y \
  ca-certificates automake build-essential curl pkg-config \
  libglib2.0-dev libjpeg62-turbo-dev libpng-dev libwebp-dev libtiff5-dev \
  libgif-dev libexif-dev libxml2-dev libpoppler-glib-dev swig \
  libmagickwand-dev libpango1.0-dev libmatio-dev libopenslide-dev \
  libcfitsio-dev libgsf-1-dev fftw3-dev liborc-0.4-dev librsvg2-dev \
  libimagequant-dev libheif-dev

curl -fsSLO https://github.com/libvips/libvips/releases/download/v8.12.2/vips-8.12.2.tar.gz
tar zvxf vips-8.12.2.tar.gz && cd vips-8.12.2
CFLAGS="-g -O3" CXXFLAGS="-D_GLIBCXX_USE_CXX11_ABI=0 -g -O3" \
  ./configure --disable-debug --disable-dependency-tracking \
  --disable-introspection --disable-static \
  --enable-gtk-doc-html=no --enable-gtk-doc=no --enable-pyvips8=no
make && sudo make install && sudo ldconfig
```

## 快速开始

拉取镜像（本仓库建议自行构建后推送到内部镜像仓库，见下文）：

```bash
docker run -p 9000:9000 h2non/imaginary -cors
```

- 容器默认监听 `9000` 端口（由 `ENV PORT=9000` 决定）。
- 开启远程 URL 取图（允许 `url=http://...` 参数）：

```bash
docker run -p 9000:9000 h2non/imaginary -p 9000 -enable-url-source
```

- 挂载本地目录作为图片来源（允许 `file=...` 参数）：

```bash
docker run -p 9000:9000 -v /宿主机/图片目录:/mnt/data \
  h2non/imaginary -p 9000 -mount /mnt/data
```

- 开启调试日志：

```bash
docker run -p 9000:9000 -e "DEBUG=*" h2non/imaginary
```

- 进入运行中的容器：

```bash
docker exec -it <容器ID或名称> bash
```

> 注意：运行阶段使用 `USER nobody`，挂载目录需保证 `nobody` 用户有读取权限。

## 打包与发布流程

### 方式一：Docker 镜像（推荐，生产使用）

本仓库的 [`Dockerfile`](./Dockerfile) 为**多阶段构建**：

1. **构建阶段**（`golang:1.17-bullseye`）
   - 切换 apt 源到 `archive.debian.org`；
   - 从源码编译并安装 **libvips 8.12.2**；
   - 安装 golangci-lint 1.29.0；
   - `go mod download`（使用 `GOPROXY=https://goproxy.cn,direct`）；
   - 复制源码，运行 `go test ./... -test.v -race`（**测试失败即终止构建**）；
   - `go build -ldflags="-s -w -h -X main.Version=<版本>"` 编译出 `imaginary` 二进制。
2. **运行阶段**（`debian:bullseye-slim`）
   - 仅复制 libvips 库文件、SSL 证书与 `imaginary` 二进制；
   - 安装最小运行期依赖并配置 jemalloc；
   - 以 `nobody` 用户运行，暴露 `9000` 端口。

#### 1. 确定版本号与镜像名

```bash
export IMAGINARY_VERSION=1.0.0                 # 建议与内部发布版本一致
export IMAGE_NAME=registry.internal/imaginary  # 内部镜像仓库地址
```

#### 2. 构建镜像

在仓库根目录执行：

```bash
docker buildx build -f Dockerfile --platform linux/amd64  -t hkccr.ccs.tencentyun.com/loklik-base/imaginary:latest .
```

#### 3. 验证镜像

```bash
# 启动
docker run -d --name imaginary-test -p 9000:9000 "${IMAGE_NAME}:${IMAGINARY_VERSION}"

# 健康检查与版本信息
curl -s http://localhost:9000/            # 返回 imaginary / bimg / libvips 版本 JSON
curl -s http://localhost:9000/health      # 返回 uptime、内存、goroutine、CPU 等
curl -s -o out.jpg "http://localhost:9000/resize?width=300&url=https://.../test.jpg"

# 清理
docker stop imaginary-test && docker rm imaginary-test
```

其中 `/` 返回的 `libvips` 应为 `8.12.2`、`bimg` 应为 `v1.1.7`，**若不一致说明构建产物不符合 IS 使用的版本，请勿发布**。

#### 4. Docker compose

```bash
version: "3"

services:
  imaginary:
    container_name: image
    image: hkccr.ccs.tencentyun.com/loklik-base/imaginary:latest
    restart: unless-stopped
    ports:
      - "9033:8088"
    environment:
      - PORT=8088
    command: -concurrency 50 -enable-url-source
    cpus: '2.0'           # 限制 CPU 使用上限（单位：核心数）
    mem_limit: 3G         # 限制内存使用上限（单位：B/KB/MB/GB）
```

#### 5. 归档与记录（IS 要求）

- 记录 `git commit`、`IMAGINARY_VERSION`、构建命令与构建时间；
- 保存镜像扫描结果（如 `trivy image "${IMAGE_NAME}:${IMAGINARY_VERSION}"`），高风险漏洞需评估后再发布；
- 使用**不可变标签**（如 `1.0.0`、`1.0.0-<commit>`）部署，避免使用漂移的 `latest`。

### 使用示例

- 读取本地图片（需启动时传入 `-mount=<目录>`）：

```bash
curl -O "http://localhost:8088/crop?width=500&height=400&file=foo/bar/image.jpg"
```

- 读取远程图片（需启动时传入 `-enable-url-source`）：

```bash
curl -O "http://localhost:8088/crop?width=500&height=400&url=https://raw.githubusercontent.com/h2non/imaginary/master/testdata/large.jpg"
```

- 通过 `gravity` 控制裁剪位置，`gravity=smart` 自动选择主体区域：

```bash
curl -O "http://localhost:8088/crop?width=500&height=200&gravity=smart&url=https://raw.githubusercontent.com/h2non/imaginary/master/testdata/smart-crop.jpg"
```

### 在线调试页面

启动后可访问 [`http://localhost:8088/form`](http://localhost:8088/form) 的 HTML 表单页面进行调试（仅用于测试）。

### 优雅关闭

集群环境下建议以可控方式结束容器进程：

```bash
ps auxw | grep 'bin/imaginary' | awk 'NR>1{print buf}{buf = $2}' | xargs kill -TERM > /dev/null 2>&1
```

## 推荐资源配置

Go 为多线程原生程序，CPU 核数越多可并发处理能力越强、性能越好。
在内存方面，低并发（<5 req/s）的小型服务 512MB 通常足够；处理大图或面临高并发时建议最高 2GB。

若需要将 `imaginary` 暴露为公网 HTTP 服务，强烈建议防护类似 DDoS 的攻击。`imaginary` 内置 HTTP 并发限流策略，可在必要时限制每秒并发请求数并缓存等待中的请求。

## 生产注意事项

生产环境强烈建议开启 HTTP 并发限流策略。

为保证性能，单服务推荐并发上限约为 **每秒 20 个请求**，可通过参数开启：

```bash
imaginary -concurrency 20
```

### 内存问题排查

如部署中出现持续未释放的内存问题，可尝试传入：

```bash
MALLOC_ARENA_MAX=2 imaginary -p 9000 -enable-url-source
```

本仓库镜像已通过 `LD_PRELOAD` 加载 jemalloc，可进一步缓解内存碎片。

### 水平扩展

大规模图片处理时，应将 `imaginary` 水平扩展，把 HTTP 负载分发到多台服务器。
例如需要稳定承载 100 req/s，较佳方案是使用前置负载均衡器（如 HAProxy）做流量控制与分发：

```
        |==============|
        |  前端流量    |
        |==============|
              ||||
        |==============|
        |   负载均衡   |
        |==============|
           |       |
          /         \
         /           \
        /             \
 /-----------\   /-----------\
 | imaginary |   | imaginary | (*n)
 \-----------/   \-----------/
```

## 命令行参数

完整帮助可通过 `imaginary -h` 查看。主要参数如下：

```
Usage:
  imaginary -p 80
  imaginary -cors
  imaginary -concurrency 10
  imaginary -path-prefix /api/v1
  imaginary -enable-url-source
  imaginary -disable-endpoints form,health,crop,rotate
  imaginary -enable-url-source -allowed-origins http://localhost,http://server.com,http://*.example.org
  imaginary -enable-url-source -enable-auth-forwarding
  imaginary -enable-url-source -authorization "Basic AwDJdL2DbwrD=="
  imaginary -enable-placeholder
  imaginary -enable-url-source -placeholder ./placeholder.jpg
  imaginary -enable-url-signature -url-signature-key 4f46feebafc4b5e988f131c4ff8b5997
  imaginary -enable-url-source -forward-headers X-Custom,X-Token
  imaginary -h | -help
  imaginary -v | -version

Options:
  -a <addr>                 Bind address [default: *]
  -p <port>                 Bind port [default: 8088]
  -h, -help                 Show help
  -v, -version              Show version
  -path-prefix <value>      Url path prefix to listen to [default: "/"]
  -cors                     Enable CORS support [default: false]
  -gzip                     Enable gzip compression (deprecated) [default: false]
  -disable-endpoints        Comma separated endpoints to disable. E.g: form,crop,rotate,health [default: ""]
  -key <key>                Define API key for authorization
  -mount <path>             Mount server local directory
  -http-cache-ttl <num>     The TTL in seconds. Adds caching headers to locally served files.
  -http-read-timeout <num>  HTTP read timeout in seconds [default: 60]
  -http-write-timeout <num> HTTP write timeout in seconds [default: 60]
  -enable-url-source        Enable remote HTTP URL image source processing (?url=http://..)
  -enable-placeholder       Enable image response placeholder to be used in case of error [default: false]
  -enable-auth-forwarding   Forwards X-Forward-Authorization or Authorization header to the image source server. -enable-url-source flag must be defined. Tip: secure your server from public access to prevent attack vectors
  -forward-headers          Forwards custom headers to the image source server. -enable-url-source flag must be defined.
  -enable-url-signature     Enable URL signature (URL-safe Base64-encoded HMAC digest) [default: false]
  -url-signature-key        The URL signature key (32 characters minimum)
  -allowed-origins <urls>   Restrict remote image source processing to certain origins (separated by commas). Note: Origins are validated against host *AND* path.
  -max-allowed-size <bytes> Restrict maximum size of http image source (in bytes)
  -max-allowed-resolution <megapixels> Restrict maximum resolution of the image [default: 18.0]
  -certfile <path>          TLS certificate file path
  -keyfile <path>           TLS private key file path
  -authorization <value>    Defines a constant Authorization header value passed to all the image source servers. -enable-url-source flag must be defined. This overwrites authorization headers forwarding behavior via X-Forward-Authorization
  -placeholder <path>       Image path to image custom placeholder to be used in case of error. Recommended minimum image size is: 1200x1200
  -placeholder-status <num> HTTP status returned when use -placeholder flag
  -concurrency <num>        Throttle concurrency limit per second [default: disabled]
  -burst <num>              Throttle burst max cache size [default: 100]
  -mrelease <num>           OS memory release interval in seconds [default: 30]
  -cpus <num>               Number of used cpu cores.
                            (default for current machine is 8 cores)
  -log-level                Set log level for http-server. E.g: info,warning,error [default: info].
                            Or can use the environment variable GOLANG_LOG=info.
  -return-size              Return the image size in the `imaginary-filesize` response header
```

## HTTP API

### 允许的来源（Allowed Origins）

通过 `-allowed-origins` 可限制哪些来源 URL 的图片允许被处理（会同时校验 host 与 path）：

| `allowed-origins` 配置 | 图片 URL | 是否有效 |
| ------------------------- | --------- | -------- |
| `-allowed-origins https://s3.amazonaws.com/some-bucket/` | `s3.amazonaws.com/some-bucket/images/image.png` | 有效 |
| `-allowed-origins https://s3.amazonaws.com/some-bucket/` | `s3.amazonaws.com/images/image.png` | 无效（path 不匹配） |
| `-allowed-origins https://s3.amazonaws.com/some-*` | `s3.amazonaws.com/some-bucket/images/image.png` | 有效 |
| `-allowed-origins https://*.amazonaws.com/some-bucket/` | `anysubdomain.amazonaws.com/some-bucket/images/image.png` | 有效 |
| `-allowed-origins https://*.amazonaws.com` | `anysubdomain.amazonaws.comimages/image.png` | 有效 |
| `-allowed-origins https://*.amazonaws.com` | `www.notaws.comimages/image.png` | 无效（host 不匹配） |
| `-allowed-origins https://*.amazonaws.com, foo.amazonaws.com/some-bucket/` | `bar.amazonaws.com/some-other-bucket/image.png` | 有效（匹配第一个条件） |

### 鉴权（Authorization）

支持简单的 Token 鉴权，启动时传入 `-key` 即启用。Token 可通过 HTTP 头 `API-Key` 或查询参数 `key` 传递。

```http
POST /crop HTTP/1.1
Host: localhost:8088
API-Key: secret
```

### URL 签名（URL signature）

通过请求参数 `sign` 提供签名。计算方式：对 URL path（含开头的 `/`）与按字母序排序并用 `&` 拼接后的查询参数做 HMAC-SHA256，再做 base64url 编码。

Go 示例：

```go
signKey  := "4f46feebafc4b5e988f131c4ff8b5997"
urlPath  := "/resize"
urlQuery := "file=image.jpg&height=200&type=jpeg&width=300"

h := hmac.New(sha256.New, []byte(signKey))
h.Write([]byte(urlPath))
h.Write([]byte(urlQuery))
buf := h.Sum(nil)

fmt.Println("sign=" + base64.RawURLEncoding.EncodeToString(buf))
```

### 错误响应（Errors）

`imaginary` 始终返回正确的 HTTP 状态码，并附带 JSON 错误详情：

```json
{
  "message": "Cannot read payload: no such file",
  "code": 1
}
```

预定义错误码见 [`error.go`](./error.go)。

#### 占位图（Placeholder）

当启用 `-enable-placeholder` 或 `-placeholder <路径>` 时，出错或请求非法将返回占位图，并尽量按请求的宽高与格式转换。错误详情写入响应头 `Error`（JSON）。极少数情况下占位图缩放失败会返回 `400` 及 `application/json`。

### 表单数据（Form data）

以 `multipart/form-data` 上传图片时（也可直接以 `image/*` 提交），至少需要一个名为 `file` 的字段承载原始图片数据（可通过 `field` 参数自定义字段名）。

### 通用参数（Params）

除非特别说明，图片尺寸单位均为像素。

- **width** `int` - 提取/缩放宽
- **height** `int` - 提取/缩放高
- **top** `int` - 裁剪区域上边缘，例：`100`
- **left** `int` - 裁剪区域左边缘，例：`100`
- **areawidth** `int` - 裁剪区域宽，例：`300`
- **areaheight** `int` - 裁剪区域高，例：`300`
- **quality** `int` - JPEG 质量 1-100，默认 `80`
- **compression** `int` - PNG 压缩级别，默认 `6`
- **palette** `bool` - 启用 8 位量化（仅 PNG），默认 `false`
- **rotate** `int` - 旋转角度，须为 `90` 的倍数，例：`180`
- **factor** `int` - 缩放倍数，例：`2`
- **margin** `int` - 水印文本边距，例：`50`
- **dpi** `int` - 水印 DPI，例：`150`
- **textwidth** `int` - 水印文本区域宽度，例：`200`
- **opacity** `float` - 水印不透明度，默认 `0.2`
- **flip** `bool` - 垂直翻转，默认 `false`
- **flop** `bool` - 水平翻转，默认 `false`
- **force** `bool` - 强制按目标尺寸变换，默认 `false`
- **nocrop** `bool` - 禁用裁剪，默认依操作而定
- **noreplicate** `bool` - 禁止水印文本平铺，默认 `false`
- **norotation** `bool` - 禁用基于 EXIF 方向的自动旋转，默认 `false`
- **noprofile** `bool` - 不写入 ICC 配置文件，默认 `false`
- **stripmeta** `bool` - 去除原始元数据（如 EXIF），默认 `false`
- **text** `string` - 水印文本内容，例：`copyright (c) 2189`
- **font** `string` - 字体类型与样式，例：`sans bold 12`
- **color** `string` - RGB 十进制颜色，例：`255,200,150`
- **image** `string` - 水印图片 URL
- **type** `string` - 输出格式：`jpeg`、`png`、`webp`、`auto`（按客户端 `Accept` 头选择）
- **gravity** `string` - 裁剪位置：`north`、`south`、`centre`、`west`、`east`、`smart`，默认 `centre`
- **file** `string` - 服务器本地路径取图（需 `-mount=<dir>`）
- **url** `string` - 远程 URL 取图（需 `-enable-url-source`）
- **colorspace** `string` - 输出色彩空间：`srgb` 或 `bw`
- **field** `string` - multipart 表单字段名，默认 `file`
- **extend** `string` - 边缘扩展方式：`black`、`copy`、`mirror`、`white`、`lastpixel`、`background`，默认 `mirror`。当为 `background` 时可通过 `background` 指定颜色，例：`?extend=background&background=250,20,10`
- **background** `string` - 透明 PNG 压平时的背景 RGB 颜色，例：`255,200,150`
- **sigma** `float` - 高斯模糊掩膜大小，例：`15.0`
- **minampl** `float` - 高斯滤波最小振幅，例：`0.5`
- **operations** `json` - URL 安全编码的 JSON 操作数组，见 [pipeline](#get--post-pipeline)
- **sign** `string` - URL 签名
- **interlace** `bool` - 输出渐进式/隔行扫描格式，默认 `false`
- **aspectratio** `string` - 按宽或高设置宽高比，例：`16:9`

### 接口（Endpoints）

#### GET /
`Content-Type: application/json`

返回当前 `imaginary`、`bimg`、`libvips` 版本：

```json
{
  "imaginary": "0.1.28",
  "bimg": "1.0.5",
  "libvips": "8.4.1"
}
```

> 本仓库构建应返回 `libvips: 8.12.2`、`bimg: 1.1.7`。

#### GET /health
`Content-Type: application/json`

返回服务器统计信息：

- **uptime** `number` - 运行时长（秒）
- **allocatedMemory** `number` - 当前内存占用（MB）
- **totalAllocatedMemory** `number` - 累计分配内存（MB）
- **goroutines** `number` - goroutine 数量
- **cpus** `number` - 使用的 CPU 核数

```json
{
  "uptime": 1293,
  "allocatedMemory": 5.31,
  "totalAllocatedMemory": 34.3,
  "goroutines": 19,
  "cpus": 8
}
```

#### GET /form
`Content-Type: text/html`

调试用 HTML 表单页面。

#### GET | POST /info
接受 `image/*`、`multipart/form-data`，返回 JSON 图片元信息：

```json
{
  "width": 550,
  "height": 740,
  "type": "jpeg",
  "space": "srgb",
  "hasAlpha": false,
  "hasProfile": true,
  "channels": 3,
  "orientation": 1
}
```

#### GET | POST /resize
按宽或高等比缩放（保持宽高比）。**必填**：`width`。可选：`height`、`nocrop`（默认 `true`）、`palette` 及其余通用参数。

#### GET | POST /enlarge
放大图片，**必填**：`width`、`height`；`nocrop` 默认 `false`。支持其余通用参数。

#### GET | POST /crop
按给定宽高等比裁剪，`gravity` 控制裁剪位置（`smart` 为智能裁剪）。支持其余通用参数。

#### GET | POST /smartcrop
基于 libvips 内置智能裁剪算法按宽高裁剪。支持其余通用参数。

#### GET | POST /extract
区域截取，**必填**：`top`、`areawidth`；`left`、`areaheight` 可选。支持其余通用参数。

#### GET | POST /zoom
按 `factor`（必填）缩放，支持 `nocrop` 等通用参数。

#### GET | POST /thumbnail
生成缩略图，**必填**：`width`、`height`。支持其余通用参数。

#### GET | POST /fit
在 `width`×`height` 的最大边界内等比缩放（不裁剪），**必填**：`width`、`height`。支持其余通用参数。

#### GET | POST /rotate
按 `rotate`（`90` 的倍数）旋转。支持其余通用参数。

#### GET | POST /autorotate
依据 EXIF 方向自动旋转。支持其余通用参数。

#### GET | POST /flip
垂直翻转。支持其余通用参数。

#### GET | POST /flop
水平翻转。支持其余通用参数。

#### GET | POST /convert
**必填**：`type`（`jpeg`/`png`/`webp`）。支持 `quality`、`compression` 等其余通用参数。

#### GET | POST /watermark
文本水印，**必填**：`text`；支持 `margin`、`dpi`、`textwidth`、`opacity`、`noreplicate`、`font`、`color` 等参数。

#### GET | POST /watermarkimage
图片水印，**必填**：`image`（水印图片 URL）；支持 `top`、`left`、`opacity` 等参数。

#### GET | POST /blur
高斯模糊，**必填**：`sigma`；可选 `minampl`、`width`、`height` 等参数。

#### GET | POST /pipeline
在单个 HTTP 请求内执行多个相互独立的操作，**当前最多允许 10 个操作**。内部按顺序将上一步结果传给下一步。

**必填**：`operations`（URL 安全编码的 JSON 数组）；可选 `file`（需 `-mount`）与 `url`（需 `-enable-url-source`）。

操作 JSON 结构：

```js
[
  {
    "operation": string, // 操作名称，必填
    "ignore_failure": boolean, // 失败时是否忽略并继续，可选
    "params": map[string]mixed // 该操作对应的参数，与各接口的查询参数一致
  }
]
```

支持的操作名：`crop`、`smartcrop`、`resize`、`enlarge`、`extract`、`rotate`、`autorotate`、`flip`、`flop`、`thumbnail`、`zoom`、`convert`、`watermark`、`watermarkImage`、`blur`。

示例：

```json
[
  { "operation": "crop", "params": { "width": 500, "height": 300 } },
  { "operation": "watermark", "params": { "text": "I need some coffee", "font": "Verdana", "textwidth": 100, "opacity": 0.8 } },
  { "operation": "rotate", "params": { "rotate": 180 } },
  { "operation": "convert", "params": { "type": "webp" } }
]
```

### POST 方式举例

- 直接上传图片二进制（`Content-Type: image/jpeg` 等）：

```bash
curl -X POST -H "Content-Type: image/jpeg" \
  --data-binary @image.jpg \
  "http://localhost:8088/resize?width=300" -o out.jpg
```

- 使用 multipart 表单（字段名 `file`）：

```bash
curl -X POST \
  -F "file=@image.jpg" \
  "http://localhost:8088/crop?width=300&height=200" -o out.jpg
```

## 客户端

- [node.js](https://github.com/h2non/node-imaginary)

如开发了其他语言客户端，欢迎提交 PR。

## 性能与基准

libvips 可能是最快的开源图片处理方案，性能对比可参考：

- [libvips speed and memory usage](https://github.com/libvips/libvips/wiki/Benchmarks)
- [bimg](https://github.com/h2non/bimg#Performance)

基准测试脚本见 [`benchmark.sh`](./benchmark.sh)。历史基准环境：Go 1.4.2、libvips-7.42.3、OSX i7 2.7GHz。

```
Requests  [total]       200
Duration  [total, attack, wait]   10.030639787s, 9.949499515s, 81.140272ms
Latencies [mean, 50, 95, 99, max]   83.124471ms, 82.899435ms, 88.948008ms, 95.547765ms, 104.384977ms
Bytes In  [total, mean]     23443800, 117219.00
Bytes Out [total, mean]     175517000, 877585.00
Success   [ratio]       100.00%
Status Codes  [code:count]      200:200
```

结论：在多核机器上 `imaginary` 可稳定处理约 20 req/s（对 5MB JPEG 裁剪，每请求耗时 < 100ms）。

高并发（> 20 req/s）下最昂贵的操作是图片放大。持续压测时该操作耗时会逐步上升，务必控制并发放大数量，避免性能瓶颈。

## 日志

`imaginary` 使用 Apache 兼容日志格式（见 [`log.go`](./log.go)），日志级别可通过 `-log-level` 或环境变量 `GOLANG_LOG` 设置（`info`、`warning`、`error`）。

### Fluentd 日志采集

可使用以下 fluentd 配置采集日志：

```
# use your own tag name (*.imaginary for this example)
<filter *.imaginary>
    @type parser
    key_name log
    reserve_data true

    <parse>
        @type multi_format
        # access logs parser
        <pattern>
            format regexp
            expression /^[^ ]* [^ ]* [^ ]* \[(?<time>[^\]]*)\] "(?<method>\S+)(?: +(?<path>[^ ]*) +\S*)?" (?<code>[^ ]*) (?<size>[^ ]*) (?<response_time>[^ ]*)$/
            types code:integer,size:integer,response_time:float
            time_key time
            time_format %d/%b/%Y %H:%M:%S
        </pattern>
        # warnings / error logs parser
        <pattern>
            format none
            message_key message
        </pattern>
    </parse>
</filter>

<match *.imaginary>
    @type rewrite_tag_filter

    # Logs with code field are access logs, and logs without are error logs
    <rule>
        key code
        pattern ^.+$
        tag ${tag}.access
    </rule>
    <rule>
        key code
        pattern ^.+$
        invert true
        tag ${tag}.error
    </rule>
</match>
```

最终访问日志标签为 `*.imaginary.access`，警告/错误日志标签为 `*.imaginary.error`。

## 许可证

MIT - Tomas Aparicio

原始项目：[h2non/imaginary](https://github.com/h2non/imaginary)
本仓库为基于该项目的定制分叉，请遵循原项目的 MIT 许可证使用。
