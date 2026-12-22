# codebuddy-cli-termux

**在 Android 上通过 Termux 原生运行官方 CodeBuddy CLI：一键安装、自动换源、修复 shebang 与 node-pty、启动前自动更新并修复。纯 npm 直装，无需 root、无需 proot、无需 Ubuntu。**

[![platform](https://img.shields.io/badge/platform-Termux%20aarch64-1f6feb)](#前置要求)
[![license](https://img.shields.io/badge/license-MIT-3fb950)](LICENSE)
[![package](https://img.shields.io/badge/package-%40tencent--ai%2Fcodebuddy--code-8957e5)](https://www.npmjs.com/package/@tencent-ai/codebuddy-code)
[![node](https://img.shields.io/badge/node-18.20.8%2B-339933)](#前置要求)

> **国内优化**：Termux 软件源自动测速换源（新鲜度优先、速度兜底）· 安装脚本 gh-proxy / jsDelivr / GitHub 直连 ·
> 官方 npm 包直装，不需要绕过平台检查，也不需要 dns53 / 证书修复

> 与 [codex-termux](https://github.com/xkxxs/codex-termux) 同思路，但 CodeBuddy 是纯 Node.js 包（无 `os` 限制），比 Codex 的 musl 二进制方案更简单：
> 只需修 shebang、编译 node-pty、接管启动更新。

## 30 秒安装

```bash
bash <(curl -fsSL https://gh-proxy.com/https://raw.githubusercontent.com/xkxxs/codebuddy-cli-termux/main/install.sh)
```

安装完成后**退出 Termux 并重新打开，或新开一个会话**，让 PATH 和环境变量生效，然后启动：

```bash
codebuddy
```

在 TUI 内执行 `/login` 登录。

<details>
<summary>拉不动？换另外两个镜像</summary>

```bash
# 备选 1: jsDelivr CDN (约 12 小时缓存, 新提交可能延迟)
bash <(curl -fsSL https://cdn.jsdelivr.net/gh/xkxxs/codebuddy-cli-termux@main/install.sh)

# 备选 2: GitHub 直连 (实时, 但国内可能超时)
bash <(curl -fsSL https://raw.githubusercontent.com/xkxxs/codebuddy-cli-termux/main/install.sh)
```

</details>

要求：**Termux + aarch64 (ARM64)**，不需要 root。脚本会自动安装 `nodejs-lts`、`python`、`make`、`clang`。

## 截图

<p align="center">
  <img src="docs/assets/web-home.webp" alt="CodeBuddy Code 在 Android 浏览器中的 Web 界面" width="49%">
  &nbsp;
  <img src="docs/assets/tui-welcome.webp" alt="CodeBuddy Code TUI 欢迎界面（Termux）" width="49%">
</p>

<p align="center">
  <img src="docs/assets/web-model-picker.webp" alt="CodeBuddy Code Web 界面模型选择" width="49%">
  &nbsp;
  <img src="docs/assets/web-settings.webp" alt="CodeBuddy Code 设置与系统信息" width="49%">
</p>

Termux 原生运行：终端 TUI 与浏览器 Web 界面（模型选择、设置与系统信息），无需 proot、无需投屏。

## 它解决什么问题

在 Android 上跑 CodeBuddy CLI，坑几乎都不在 CodeBuddy 本身：

| 常见坑 | 这个项目怎么做 |
|---|---|
| npm 包的 bin 写死 `#!/usr/bin/env node`，Android 没有 `/usr/bin/env`，启动报 `bad interpreter` | 改为 Termux 绝对路径 shebang；npm 更新会重写 bin，wrapper 更新后自动重修 |
| `@lydell/node-pty` 官方没有 `android-arm64` 包，linux-arm64 预编译是 glibc，bionic 无法 `dlopen` | 从 `microsoft/node-pty` 源码编译 bionic 版，组装成 `@lydell/node-pty-android-arm64`；缓存命中秒恢复 |
| 内置 auto-updater / `codebuddy install` 会下载 native 二进制，在 Termux 上不可用 | `DISABLE_AUTOUPDATER=1` 关闭内置更新器，更新职责交给 wrapper（走 npm） |
| 每次 npm 更新都会覆盖 shebang、清掉手工放入的 node-pty | wrapper 在启动前检查更新，更新后自动重跑 shebang 与 node-pty 修复 |
| 国内 Termux 官方源慢或不可达，部分镜像源包版本陈旧 | 对 7 个候选源探测 + 测速，按新鲜度优先、速度兜底选源；切换前备份，失败自动回滚 |
| npm 更新遇到 `ENOTEMPTY` 或 `EACCES` | 更新前预清理注入目录，失败自动卸载重装；有 root 时自愈 SELinux context |

## 前置要求

- Termux + aarch64 (ARM64)
- Node.js 18.20.8+（脚本自动安装 `nodejs-lts`）
- 编译 node-pty 需要 `clang`、`make`、`python`（脚本自动安装）
- 不需要 root（有 root 时脚本会额外做 SELinux context 自愈，避免 npm `EACCES`）

## 安装

### 一行命令

优先用 gh-proxy（缓存约几分钟）；拉不动时依次换 jsDelivr（约 12 小时缓存）或 GitHub 直连（实时，但国内网络不稳定）：

```bash
# 推荐: gh-proxy
bash <(curl -fsSL https://gh-proxy.com/https://raw.githubusercontent.com/xkxxs/codebuddy-cli-termux/main/install.sh)

# 备选 1: jsDelivr CDN (约 12 小时缓存, 新提交可能延迟)
bash <(curl -fsSL https://cdn.jsdelivr.net/gh/xkxxs/codebuddy-cli-termux@main/install.sh)

# 备选 2: GitHub 直连 (国内可能超时)
bash <(curl -fsSL https://raw.githubusercontent.com/xkxxs/codebuddy-cli-termux/main/install.sh)
```

> **安装完成后请退出 Termux 并重新打开，或新开一个会话**，让 PATH 和环境变量生效。

### 验证

```bash
codebuddy --version
```

安装脚本结束时会自动检查版本、shebang 和 node-pty 三项状态。

### 卸载

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/xkxxs/codebuddy-cli-termux/main/install.sh) --uninstall
# 如需删除配置与缓存:
rm -rf ~/.codebuddy ~/.cache/codebuddy-pty-rebuild
```

## 常用命令

| 命令 | 作用 |
|---|---|
| `codebuddy` | 启动（自动检查更新）；TUI 内 `/login` 登录 |
| `codebuddy update` | 手动更新并重新执行 shebang / node-pty 修复 |
| `codebuddy-pty-rebuild` | 手动重建 node-pty（`--force` 强制重编译） |
| `cbc` | 等价于 `codebuddy` |
| `CODEBUDDY_NO_AUTO_UPDATE=1 codebuddy` | 跳过启动时的更新检查 |
| `bash <(curl -fsSL …/install.sh) --update` | 重跑安装脚本，强制更新 npm 包并全量修复 |
| `bash <(curl -fsSL …/install.sh) --uninstall` | 卸载 |

## 脚本做了什么

| 步骤 | 说明 |
|---|---|
| 环境检查 | 仅支持 Termux + aarch64 |
| 镜像源适配 | 对 官方/清华/中科大/阿里云/北大/南科大/南阳理工 逐个探测 + 测速，按**新鲜度优先、速度兜底**选源（幂等）。Release 落后最新超过 12 小时、或超过 30 天的源会被跳过 —— 快的源不一定同步得勤（实测腾讯云曾落后 4 个月、包数差 178 个）。切换前自动备份，切换后 `apt update` 失败会回滚 |
| 软件包升级 | `pkg upgrade -y`（全新 Termux 首次可能数分钟） |
| 依赖安装 | `nodejs-lts`、`python`、`make`、`clang`（按需） |
| 安装 CodeBuddy | `npm install -g @tencent-ai/codebuddy-code`（官方包，无平台限制）。这一步要下载 + 编译 node-pty，耗时数十秒且原本**全程无输出**，现在会显示转圈与已耗时 |
| **修复 1: shebang** | bin 脚本 `#!/usr/bin/env …` → Termux 绝对路径（否则 `bad interpreter` 无法启动） |
| **修复 2: node-pty** | 从 `microsoft/node-pty` 源码 `node-gyp` 编译 bionic 版，组装成 `@lydell/node-pty-android-arm64` 放入包内（官方只有 glibc 预编译，`dlopen` 必挂）。**只在必要时才真编译**，见下节 |
| **修复 3: 关闭内置更新器** | `DISABLE_AUTOUPDATER=1`（内置 updater 会尝试 native install，Termux 不可用） |
| 生成 wrapper | `~/.local/bin/codebuddy`（优先于 npm 原始 bin）：启动前检查更新，更新后自动重跑 shebang + node-pty 修复再启动 |
| 验证 | 版本 / shebang / node-pty 三项检查 |

## 启动更新流程（wrapper）

```
codebuddy
   │
   ├─ CODEBUDDY_NO_AUTO_UPDATE=1 ? ──→ 跳过检查,直接启动
   │
   ├─ npm view 最新版 (10s 快速失败,失败静默跳过)
   │     │
   │     ├─ 已是最新 ──→ 直接启动
   │     │
   │     └─ 有新版 ──→ npm 更新
   │                     → 修 shebang      ← npm 会重写 bin,必须重修
   │                     → 重建 node-pty   ← npm 会清掉手工包,必须重建
   │                     → 启动
   │                     (更新失败不阻塞,用现有版本启动)
   │
   └─ pty 缺失时按需补建 → 启动
```

- `codebuddy --version` **不**触发更新检查（保持快速、可脚本化）
- `codebuddy update` 手动强制走上述完整更新 + 修复流程

## 为什么需要这三项修复

### 1. shebang

包内 `bin/codebuddy` 等以 `#!/usr/bin/env node` 开头，但 Android 根目录没有 `/usr/bin/env`，直接执行报：

```
/usr/bin/env: bad interpreter: No such file or directory
```

wrapper 用 `node /path/to/bin/codebuddy` 启动可绕过；但用户直接调 `$PREFIX/bin/codebuddy`（npm 链接）时仍需 shebang 正确，且 `npm update` 每次都会重写这些文件 → 更新后必须重修。

### 2. node-pty

CodeBuddy 依赖 `@lydell/node-pty` 获得终端/shell 工具能力。两层问题：

| 层 | 问题 |
|---|---|
| npm 安装 | `@lydell/node-pty-linux-arm64` 声明 `os: linux`，在 `android` 上被拒；且 loader 按 `process.platform` 找的是 **`@lydell/node-pty-android-arm64`**（官方不存在） |
| 动态链接 | 预编译 `pty.node` 依赖 glibc（`ld-linux-aarch64.so.1` 等），bionic `dlopen` 报 `libutil.so.1 not found` |

解决：下载 `microsoft/node-pty` 源码，用 Termux 自带 `node-gyp` / `clang` 编译出 bionic 版，配上 lydell 的 JS 层，组装成 `@lydell/node-pty-android-arm64`。

#### 什么时候会真的编译

`npm install -g` 会清掉手工放入的 `@lydell/node-pty-android-arm64`，所以每次装/更新后都得"补回"。但**补回不等于重编译**，按代价从低到高：

| 情况 | 行为 | 实测耗时 |
|---|---|---|
| 版本号一致且产物完好 | 直接跳过 | **0.8 秒** |
| 产物被清掉 / lydell 版本变了，缓存里有对应版本 | 解压 `~/.cache/codebuddy-pty-rebuild/` | **0.8 秒** |
| 缓存里没有该版本 | 才真正 `npm pack` 源码 + `node-gyp` 编译 | **40 秒** |

缓存文件名带两个版本：`android-arm64-<lydell 版本>-src<node-pty 源码版本>.tar.gz`。
真正的编译只在首次安装、或 CodeBuddy 升级换了 lydell 版本时发生。

> 历史坑：wrapper 更新后原本调用 `codebuddy-pty-rebuild --force`，而 `--force`
> 会同时跳过"就绪检查"和"缓存命中"两个分支，导致**每次更新都白等 40 秒重编译**。
> 现在更新走不带 `--force` 的路径；`--force` 只在显式 `install.sh --update` 时使用。

#### 版本号从哪来

| 部件 | 版本 | 来源 |
|---|---|---|
| `pty.node`（C++ 编译产物） | `node-pty` **1.1.0** | 脚本里钉死（`NODE_PTY_SRC_VER`），不自动跟最新 |
| `lib/*.js`（JS 层） | `@lydell/node-pty` 当前版本 | 从 CodeBuddy 已装的包读出，会随其升级变化 |

两条线目前兼容 —— lydell 的 JS 层只用到 `fork` / `open` / `process` / `resize`
四个原生方法，1.1.0 都有。就绪检查会比对组装时写入 `package.json` 的版本号与
当前 lydell 版本，不一致就重建，避免"新版 JS 层配旧原生模块"。

无 node-pty 时 CodeBuddy 会降级到 `child_process` 跑 shell（功能可用但体验差），所以重建失败只警告不阻塞启动。

### 3. 内置更新器

`codebuddy` 自带 auto-updater / `codebuddy install` 会下载 **native 二进制**（glibc/musl 动态链接），在 Termux 上不可用。wrapper 固定 `DISABLE_AUTOUPDATER=1` 关闭，更新职责全部交给本项目 wrapper（走 npm）。

> ⚠️ 请勿在 Termux 里运行 `codebuddy install`。

## 与 codex-termux 对比

| | codex-termux | codebuddy-cli-termux |
|---|---|---|
| 包形态 | musl 静态二进制 | 纯 Node.js |
| npm `os` 限制 | 有，需 `npm pack` 绕过 | **无，直接装** |
| DNS / 证书 | 需 dns53 / proot / SSL_CERT_FILE | **不需要**（bionic Node 原生解析） |
| 修复项 | DNS + 证书 + shebang wrapper | shebang + node-pty + 关内置更新器 |
| 启动更新 | ✓ | ✓（更新后自动重跑修复） |

## 后台保活建议

Android 可能在息屏后杀掉 Termux 进程，导致长任务中断。装完后建议做三件事（不同 ROM 的名称/路径略有差异）：

1. **开发者选项 → 停止限制子进程**：开启（有的机型叫「后台进程限制」，设为「不限制」）。
2. **关闭 Termux 的电池优化**：设置 → 应用 → Termux → 电池 → 选「不优化」。
3. **后台活动设为无限制**：应用信息 → 电池 → 「无限制」，并允许「自启动 / 后台运行」。

MIUI/HyperOS、ColorOS、OriginOS 等定制系统的入口名称不同，按上面的关键词找即可。

## 常见问题

| 症状 | 原因 | 解决 |
|---|---|---|
| `bad interpreter: /usr/bin/env` | npm 重装后 shebang 未修 | `codebuddy update` 或重跑安装脚本 |
| shell 工具报 node-pty 错误 | npm 更新清掉了 android-arm64 包 | `codebuddy-pty-rebuild` |
| node-gyp 编译失败 | 缺 clang/make/python | `pkg install clang make python` 后 `codebuddy-pty-rebuild --force` |
| 启动变慢（每次查 npm） | 自动更新检查 | `CODEBUDDY_NO_AUTO_UPDATE=1 codebuddy` |
| 想更新但没新版提示 | wrapper 查的是 npm 最新版 | `npm view @tencent-ai/codebuddy-code version` 确认 |
| `codebuddy install` 后起不来 | native 二进制不兼容 Termux | `npm install -g @tencent-ai/codebuddy-code@latest` 后重跑安装脚本 |
| 安装脚本拉不动 | GitHub / 镜像网络问题 | 换 jsDelivr 或 GitHub 直连镜像；已装好的话可 `codebuddy update` |
| npm 更新报 `ENOTEMPTY` / `EACCES` | 包内残留注入目录 / SELinux context 不一致 | 重跑安装脚本（会自动清理并重试；有 root 时自愈 SELinux） |

## 项目结构

```
codebuddy-cli-termux/
├── install.sh      # 一键安装（含 wrapper / pty-rebuild 生成）
├── docs/assets/    # README 截图
├── README.md
└── LICENSE
```

## 许可证

MIT — 见 [LICENSE](LICENSE)。
