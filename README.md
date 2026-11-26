# WorkBuddy for Linux（非官方移植）

把腾讯 macOS 版 WorkBuddy 的应用代码嫁接到官方 Linux deb 的 Electron 运行时与原生模块上，产出 `.deb` 与便携 `tar.gz`。

## 优先使用官方版本

腾讯现已发布原生 Linux 版，当前 **5.11.6**，高于本工程所基于的 macOS 上游 5.11.3。日常使用请直接安装官方包：

```
https://download.codebuddy.cn/workbuddy/saas/linux-x64-deb/WorkBuddy-linux-x64-deb-5.11.6.44396970-0f347fd9.deb
```

官方版本已领先，本工程不再具备版本优势，现作为历史记录与技术参考保留。需要构建产物时可到 [Releases](https://github.com/guoxiaoqiao/workbuddy-linux/releases) 下载，但请先确认没有更合适的官方版本。

## 工作原理

`scripts/build.py` 是唯一构建入口，一次完成：

1. **取源**：从 `copilot.tencent.com` 更新接口拉取 macOS zip 与 Linux deb 元数据（URL/版本/sha256 严格校验，二进制按哈希缓存）。
2. **拆包**：自研 ASAR 解包器还原 macOS 应用代码；完整镜像 `app.asar.unpacked` 中未登记进索引的 sidecar 文件（daemon 扩展 preload、`@genie/im-channels*` 等），避免扩展服务启动失败（`EXTENSION_PRELOAD_MISSING`，影响「手机控制」等端云能力）。
3. **换运行时**：按 macOS `Info.plist` 的 Electron 版本，从官方 Linux deb 嫁接严格匹配的腾讯定制运行时（保留 `workbuddyStorage` API 与 loading fuses）。
4. **打补丁**：企业 IM SDK 走上游 headless/unavailable 回退（原生件仅 Mach-O/Windows）；「内置运行时」默认关闭。
5. **补依赖**：按 Electron ABI 安装 better-sqlite3 / koffi / node-pty / agent-harness / sandbox-cli，校验完整性。
6. **打包**：便携 `tar.gz` + `.deb`，附 `.sha256`，`port-manifest.json` 记录全链路溯源。

### Debian 包对齐官方

细节见 [AGENTS.md](AGENTS.md)。原则是「资产提取优先、差异用补丁实现、全部 fail-fast 可溯源」：

- **直接提取**：hicolor 全部 9 个尺寸图标、四个维护脚本、`changelog.gz`、desktop 模板、官方包 `resources/` 下的桌面集成资源。
- **补丁差异**：官方 postrm 无条件删除 `/usr/bin/workbuddy`，已加 `$1` 守卫；postinst 增加启动器自愈；Maintainer 从构建者的 `remote.origin.url` 自动派生，不冒充腾讯。
- **有意偏离**：不打包官方内置的 `resources/runtime`（node/python，约 600MB），control 相应增加 `nodejs` 依赖；「内置运行时」默认关闭但可手动开启。
- **质量件**：生成 `md5sums` 支持 `dpkg --verify`，xz 压缩对齐官方。

## 安装

产物名 `workbuddy_<上游版本>_base<官方deb版本>_unofficial_<时间戳>_<提交号>_<架构>.deb`，时间戳与提交号均写入包内 `port-manifest.json`。

```bash
sudo apt install ./workbuddy_<上游版本>_base<官方deb版本>_unofficial_<时间戳>_<提交号>_amd64.deb
```

安装路径 `/opt/WorkBuddy`，命令行入口 `workbuddy`，配置目录 `~/.workbuddy`。

注意：官方版 5.11.6 高于本工程产物，从官方版覆盖安装本包属于版本降级，apt 会拒绝，需要 `--allow-downgrades`。没有特定兼容需求时不必安装本包。

## 运行时说明

包内不含 node/python 运行时（比官方包小约 1/3）。解析顺序：

1. **已注册版本**：`~/.workbuddy/binaries/` 中已注册的运行时，先校验可执行性，失效跳过。
2. **系统解释器**：系统 `nodejs`（deb 依赖自动安装，N-API 模块对 node 22/24 均兼容）与 `python3`。
3. **按需下载**：仅当组件需要特定版本且上述均不满足时，从腾讯 COS 下载到 `~/.workbuddy/binaries/`。
4. **Electron 兜底**：daemon 等组件最终回退到 Electron 自带 Node。

UI 与 daemon 使用 Electron 自带 Node，无需系统 node 即可运行；系统 `nodejs` 主要服务 Agent/CLI。设置 → 安全中心的「内置运行时」默认关闭，只影响部分组件（PATH 注入、Playwright 托管 node），核心解析链不读它。

从旧版官方 deb（如 5.6.2，曾内置 runtime）切换到本包时，`~/.workbuddy/binaries/` 可能残留指向已移除的 `/opt/WorkBuddy/resources/runtime` 的符号链接；应用会自动跳过，介意者可删除这些链接并清空 `~/.workbuddy/binaries/.cache/registry.json` 中的 `binaries` 条目。

## 质量保障

- `npm test`：ASAR 安全、sidecar 镜像、补丁守卫、运行时版本匹配、打包字段等单元测试。
- `verify-native.cjs`：在 Electron 与 CLI Node 两种环境实测 SQLite/FFI/PTY。
- `smoke-test.mjs`：Xvfb 下真实启动，确认渲染与 daemon ready，采样空闲 CPU。

## 已知限制

- 开发与验证环境为 Ubuntu 26.04，其他发行版未验证。
- 企业 IM 使用上游回退实现（无原生 SDK）。
- 构建必须在目标架构上进行，当前 CI 仅 amd64。

## 关于本项目

本项目 fork 自 [acgq/workbuddy-linux](https://github.com/acgq/workbuddy-linux)，构建代码源自原作者 acgq。仓库脚本与文档由 AI 开发维护，未经充分人工审查，使用前请自行验证。非官方项目，与腾讯无隶属关系；应用及资源版权归腾讯所有，本仓库 MIT 许可仅覆盖打包脚本。
