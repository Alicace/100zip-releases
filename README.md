<div align="center">

<img src="ICON_256.PNG" alt="100zip" width="128" />

# 100zip

**NAS 本地压缩、解压与包内预览工具**

飞牛 fnOS 可选原生 FPK。其他支持 Linux 容器的 NAS 和服务器可使用独立 Docker 版。

[![Latest release](https://img.shields.io/github/v/release/Alicace/100zip-releases?display_name=tag)](https://github.com/Alicace/100zip-releases/releases)
[![Downloads](https://img.shields.io/github/downloads/Alicace/100zip-releases/total)](https://github.com/Alicace/100zip-releases/releases)
![fnOS](https://img.shields.io/badge/fnOS-x86__64%20%7C%20arm64-2ea44f)
![Docker](https://img.shields.io/badge/Docker-amd64%20%7C%20arm64-2496ED)
[![License](https://img.shields.io/badge/License-Proprietary-red.svg)](LICENSE)

[下载最新版本](https://github.com/Alicace/100zip-releases/releases) · [飞牛安装](#飞牛原生安装) · [Docker 安装](#docker-离线安装) · [查看更新日志](CHANGELOG.md) · [问题反馈](https://github.com/Alicace/100zip-releases/issues)

</div>

---

## v0.6.0 新版亮点

- **解压密码**　打开加密包时直接从弹窗选取已保存的密码，不用关闭窗口再返回。
- **批量扫描**　默认将普通压缩包与 ISO 分开。处理 ISO 时勾选「光盘镜像」，重新扫描后手动选择。新增整理预览、批次结果导出和可选的三层嵌套解压。
- **压缩与校验**　新增 9 种预设、ZIP Zstandard、Lzip 读取、校验清单、格式转换和损坏 ZIP 部分提取。
- **任务中心**　按阶段查看速度和失败原因，按批次调整并发。新增目录监控和定时压缩，新规则默认暂停。
- **跨平台安装**　提供 amd64 和 arm64 两种 Docker 离线镜像。文件在设备本机处理，桌面和手机均可通过浏览器操作。

## 飞牛原生安装

**已安装应用中心版的用户请注意**　部分 fnOS 系统会阻止手动 FPK 覆盖应用中心版。遇到“请先卸载应用中心版本”提示时，建议保留现有安装并等待应用中心更新。更换渠道前请先备份密码库、对应密钥及配置，避免丢失数据。

1. 在 [Releases](https://github.com/Alicace/100zip-releases/releases) 下载与设备匹配的 `100zip_0.6.0_x86_64.fpk` 或 `100zip_0.6.0_arm64.fpk`。
2. 打开 fnOS「应用中心 → 手动安装」，选择下载的 FPK。
3. 从飞牛桌面打开 **100zip**，按需授权目录。原生版沿用飞牛身份，与 Docker 版分别保存配置。

## Docker 离线安装

适用于能运行 Linux 容器的 NAS 或服务器。在 [Releases](https://github.com/Alicace/100zip-releases/releases) 中按**运行 Docker 的设备**选一个 ZIP。包内已有镜像、`compose.yaml`、安装说明和校验清单，安装无需源码或镜像仓库。

| 设备架构 | 下载文件 |
| --- | --- |
| Intel / AMD 64 位，`x86_64` 或 `amd64` | `100zip-0.6.0-Docker-amd64.zip` |
| ARM 64 位，`aarch64` 或 `arm64` | `100zip-0.6.0-Docker-arm64.zip` |

[查看 Compose 文件](docker/compose.yaml) · [环境变量示例](docker/.env.example) · [安装和回退说明](docker/安装说明.md)

**安装顺序**　先导入镜像、准备目录并初始化管理员，再从 Compose、`docker run`、NAS 图形界面、Portainer 中选一种方式启动。图形界面用户首次也需在宿主机终端初始化一次，可通过 SSH 操作。

### 1. 导入本地镜像

解开外层 ZIP，核对下载页的 SHA-256。以下命令在 NAS 或服务器的 Bash 终端、解压后的目录中执行。两种架构都使用 `100zip:0.6.0`，每台设备只导入匹配的一份。

```bash
(
  set -e
  case "$(uname -m)" in
    x86_64|amd64) arch=amd64 ;;
    aarch64|arm64) arch=arm64 ;;
    *) echo "没有匹配的镜像"; exit 1 ;;
  esac
  sha256sum -c SHA256SUMS
  docker load -i "100zip-0.6.0-linux-$arch.tar.gz"
  docker image inspect --format '{{.Os}}/{{.Architecture}}' 100zip:0.6.0
)
```

也可在 NAS 的「镜像 → 导入」或 Portainer 的 [Images → Import](https://docs.portainer.io/user/docker/images/import) 中选包内的 `.tar.gz`。如果面板只接收 `.tar`，先去掉 gzip 压缩层，保留完整的 tar 文件。确认目标主机的镜像列表出现 `100zip:0.6.0` 后再继续。

### 2. 准备三个独立目录

在宿主机预先建好三个目录，互不包含，目录下不要嵌套其他挂载。使用一个有相应权限的非 root 账号。把下面的示例改成该设备的绝对路径和数字 UID/GID，在 `compose.yaml` 旁新建 `.env`，仅填写运行参数。

```dotenv
ZIP_CONFIG=/data/100zip/config
ZIP_INPUT=/data/100zip/input
ZIP_OUTPUT=/data/100zip/output
ZIP_UID=1000
ZIP_GID=1000
ZIP_PORT=8737
ZIP_TZ=Asia/Shanghai
```

| 宿主目录 | 容器路径 | 权限与用途 |
| --- | --- | --- |
| `ZIP_CONFIG` | `/config` | 读写，私有保存账号、密码库、偏好和任务记录 |
| `ZIP_INPUT` | `/input` | **只读**，放入要处理的文件 |
| `ZIP_OUTPUT` | `/output` | 读写，保存压缩和解压结果 |

文件选择器只显示 `/input`、`/output` 及其子目录。Docker 版保留源文件。定时规则按 `ZIP_TZ` 运行。

### 3. 首次设置管理员

账号为 `admin`，没有通用初始密码。密码至少 **8 个字符**，首尾空白不计入最低长度，最多 1024 字节，不可换行或全部重复同一字符。已有配置请跳过初始化。请勿将密码写入 `.env`、Compose 或面板环境变量。

在 Bash 中定义下列临时函数，它只在当前终端有效，输入密码时不回显。

```bash
init_100zip_admin() (
  set +x
  set +a
  unset zip_password
  IFS= read -r -s -p '设置 admin 密码 ' zip_password || exit 1
  printf '\n' >&2
  printf '%s\n' "$zip_password" | "$@"
)
```

**已安装 Docker Compose** 的用户可直接执行下方初始化命令，成功后任选第 4 步中的一种方式启动。

```bash
docker compose config --quiet &&
  init_100zip_admin docker compose run --rm --no-deps -T zip --init-admin
```

<details>
<summary>没有 Compose，或准备使用 docker run 启动</summary>

在同一终端运行下面这段，仅读取刚才自己填写的 `.env`。这些参数在新终端中需重新设置。

```bash
. ./.env
zip_opts=(
  --pull=never --user "$ZIP_UID:$ZIP_GID" --env "TZ=$ZIP_TZ"
  --read-only --cap-drop ALL --security-opt no-new-privileges=true
  --cpus 2 --memory 2g --pids-limit 256
  --tmpfs /tmp:rw,nosuid,nodev,noexec,size=256m,mode=1777
  --mount "type=bind,src=$ZIP_CONFIG,dst=/config"
  --mount "type=bind,src=$ZIP_INPUT,dst=/input,readonly"
  --mount "type=bind,src=$ZIP_OUTPUT,dst=/output"
)
```

只有**尚未初始化**的新配置才执行一次下面的命令。

```bash
init_100zip_admin docker run --rm -i "${zip_opts[@]}" 100zip:0.6.0 --init-admin
```

</details>

### 4. 选择一种启动方式

**Docker Compose（推荐）**　在随包文件所在目录执行，使用已导入的镜像。

```bash
docker compose up -d --no-build --wait --wait-timeout 120 zip
docker compose ps
```

旧版 Compose 如不支持等待参数，可用 `docker compose up -d --no-build zip`。通过 `docker compose ps` 等待服务显示 `healthy` 后再访问。若一直未就绪，检查 `docker compose logs --tail=50 zip`。

<details>
<summary>docker run</summary>

先按第 3 步展开说明设置 `zip_opts`，保留同一个 Bash 终端。

```bash
docker run -d --name 100zip --restart unless-stopped --stop-timeout 60 \
  -p "127.0.0.1:$ZIP_PORT:8737" "${zip_opts[@]}" 100zip:0.6.0
docker inspect --format '{{.State.Health.Status}}' 100zip
```

若状态仍为 `starting`，稍后再执行最后一条命令。等到 `healthy` 后再访问。

</details>

<details>
<summary>NAS 图形界面</summary>

1. 在 NAS 容器管理器的本地镜像中选择 `100zip:0.6.0` 创建容器。保留镜像默认入口和启动命令，关闭自动拉取。
2. 按第 2 步绑定三个目录，沿用初始化时的 UID/GID。将环境变量 `TZ` 设为所选时区，端口映射为 `127.0.0.1:8737:8737`（TCP）。
3. 参照随包 Compose 设置只读根文件系统、可写 `/tmp` 临时盘和资源限制，启动后检查健康状态。若面板无法设置只读挂载、运行用户或绑定地址，请用面板的 Compose 项目功能或上面的终端方式。

</details>

<details>
<summary>Portainer Stack</summary>

1. 选择刚导入镜像并初始化账号的同一个 Docker Standalone 环境，打开 [Stacks → Add stack](https://docs.portainer.io/user/docker/stacks/add)。
2. 填写名称 `100zip`，用 Web editor 粘贴随包 `compose.yaml` 或选 Upload 上传文件。在 Environment variables 中加载自己的 `.env`，也可逐项填写。路径以目标 Docker 主机为准。
3. 保留 `pull_policy: never`，关闭强制拉取，点击 Deploy the stack。确认 `zip` 服务健康，且配置挂载与初始化时一致。

</details>

### 5. 在浏览器中打开

默认端口绑定到 [Docker 宿主机的回环地址](https://docs.docker.com/engine/network/port-publishing/)。如果改过 `ZIP_PORT`，请替换下方的 `8737`。

- **浏览器就在 Docker 主机上**　打开 [http://127.0.0.1:8737/](http://127.0.0.1:8737/)。
- **从另一台电脑访问 NAS**　在电脑终端执行下方命令，替换 SSH 用户名和 NAS 地址。保持连接，再在电脑浏览器打开 [http://127.0.0.1:18737/](http://127.0.0.1:18737/)。直接访问 `NAS地址:8737` 通常无法连接。

```bash
ssh -N -L 127.0.0.1:18737:127.0.0.1:8737 用户名@NAS地址
```

也可在 NAS 宿主机配置 HTTPS 反向代理，转发至 `http://127.0.0.1:8737` 并保留原始 Host。请勿直接向公网开放 HTTP 端口。首次登录后，用一个小 ZIP 验证能从 `/input` 读取并解到 `/output`。

**更新与备份**　等任务完成后停服，备份整个私有 `/config`、`.env`、Compose 文件和旧镜像。导入新镜像，核对新版本标签和原有绑定，再重建容器。保留密码库和配套密钥，切勿重复初始化或让多个实例共用同一份配置。

## 产品截图

### Docker 独立版 v0.6.0

<table><tr><td width="74%"><img src="docs/screenshots/docker-060-converted.png" alt="桌面格式转换与报告导出" width="100%" /></td><td><img src="docs/screenshots/docker-060-direct-mobile.png" alt="手机端直接解压到可写目录" width="100%" /></td></tr></table>

以下为 v0.5.23 飞牛原生版截图，供参考。

### 网页端

<table>
<tr>
<td><img src="docs/screenshots/web-01-extract-light.png" alt="网页端解压工作台" width="100%" /></td>
<td><img src="docs/screenshots/web-02-compress-light.png" alt="网页端压缩工作台" width="100%" /></td>
</tr>
<tr>
<td><img src="docs/screenshots/web-03-batch-light.png" alt="网页端批量解压页面" width="100%" /></td>
<td><img src="docs/screenshots/web-04-settings-light.png" alt="网页端设置页面" width="100%" /></td>
</tr>
</table>

### 手机端

<p align="center">
  <img src="docs/screenshots/mobile-01-extract-light.png" alt="手机端解压工作台" width="31%" />
  <img src="docs/screenshots/mobile-02-compress-light.png" alt="手机端压缩工作台" width="31%" />
  <img src="docs/screenshots/mobile-03-settings-light.png" alt="手机端设置页面" width="31%" />
</p>

## 核心功能

| 模块 | 能力 |
| --- | --- |
| 解压工作台 | 选择压缩包、切换加密多卷包、选择部分文件、指定输出目录、覆盖/跳过策略、自动创建子目录 |
| 压缩工作台 | 选择文件或文件夹、设置压缩文件名、ZIP/7z/TAR 等格式、压缩等级、分卷大小、密码和文件名加密 |
| 批量处理 | 多个压缩包批量解压并自动隔离目录。多个文件或文件夹批量生成相互独立的压缩文件 |
| 多卷支持 | 识别 `.7z.001`、`.zip.001`、`.z01`、`.part1.rar`、`.r00` 等命名方式，缺少卷时给出明确提示 |
| 包内浏览 | 展示目录树、文件名、大小、类型和路径。双击打开预览，支持放大、全屏和滚动 |
| 文件预览 | 图片、视频、音频、TXT/普通文本、PDF、DOC/DOCX、XLS/XLSX、PPT/PPTX 等常用格式 |
| 中文文件名 | 自动识别常见代码页，修复 GBK、Big5、日文等压缩包中的乱码文件名 |
| 密码库 | 保存常用密码、选择密码尝试、显示/隐藏明文、加密包切换后自动重新加载预览 |
| 任务中心 | 排队、并发数设置、实时速度、剩余时间、取消、重试、历史记录和失败详情 |
| 移动端 | 手机屏幕下的 Tab、任务卡片、预览区域、操作栏和弹窗自适应布局 |

## 支持格式

### 可解压

`7z` · `ZIP` · `RAR` · `TAR` · `GZ` · `BZ2` · `XZ` · `ZST` · `LZ4` · `BR (Brotli)` · `Lzip / TAR.LZ` · `DZIP / DZ` · `ISO` · `CAB` · `WIM` · `VHD/VHDX` · `ARJ` · `LZH` · `CPIO` 等。

### 可创建

`7z` · `ZIP (AES-256)` · `TAR` · `tar.gz` · `tar.bz2` · `tar.xz` · `tar.zst` · `tar.lz4` · `tar.br` · `gz` · `bz2` · `xz` · `zst` · `lz4` · `br`。

嵌套解压默认关闭，含外层最多三层，累计限 8 GiB、10 万项。遇到不同密码或内层分卷，请从输出目录单独打开保留的内包。部分特殊磁盘镜像可能无法解析。

RAR 和 Lzip 仅支持读取。ZIP 默认使用 Deflate，可选 Zstandard（方法 93）。方法 93 需要接收方工具支持，不能与加密或分卷组合使用。

## 快速上手

### 解压

1. 在“解压”页选择压缩包或多卷压缩包。
2. 如果是加密包，输入密码或从密码库选择。
3. 选择目标目录和覆盖策略。
4. 点击开始，任务会进入任务中心并显示进度。

### 压缩

1. 在“压缩”页添加文件或文件夹。
2. 在“格式与选项”中设置压缩文件名、格式、等级、分卷和密码。
3. 选择目标目录并开始任务。

### 预览

打开压缩包后选择文件即可预览。图片、PDF 和 Office 文档支持放大与滚动。视频和音频使用浏览器内置播放器播放。

## 更新与发布

- [最新 Release](https://github.com/Alicace/100zip-releases/releases)
- [完整更新日志](CHANGELOG.md)
- [版本清单](version.json)
- [SHA-256 校验和](SHA256SUMS)

飞牛版通过公开的 `version.json` 和 GitHub Releases 检查版本。Docker 版请下载对应架构的新镜像包，备份后更新。

## 隐私与安全

- 文件处理在 NAS 本机完成，不上传文件内容。
- 飞牛版按用户授权目录，密码库与任务记录按账号隔离。
- Docker 版使用独立管理员账号，只访问显式挂载的目录。请限制配置目录及备份的访问权限。
- 诊断报告可能包含文件名、路径和任务参数，分享前请先检查内容。

## 问题反馈

请在 [Issues](https://github.com/Alicace/100zip-releases/issues) 中提供以下信息。

- NAS 系统版本、CPU 架构和安装方式（飞牛 FPK 或 Docker）
- 100zip 版本
- 压缩格式以及是否加密/分卷
- 复现步骤和任务错误信息

不要在公开 Issue 中提交密码、隐私文件名或完整 NAS 路径。

## 许可证

自 **v0.5.23** 起，100zip 自研代码采用 [100zip Proprietary License](LICENSE)，未经版权持有人书面许可不得复制、修改、再发布、销售或制作衍生作品。v0.5.22 及更早版本以各版本随附的 MIT License 为准。随安装包分发的 7-Zip 引擎、Phosphor Icons 等第三方组件继续遵循各自许可证。

本仓库是公开下载与发行说明渠道，不包含 100zip 产品源码。源码仓库为私有仓库。
