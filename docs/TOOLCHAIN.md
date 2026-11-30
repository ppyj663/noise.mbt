# 工具链与发布排障

本页说明本仓库的主线 / 验收工具链、CI 如何安装它，以及 Windows 上 `moon publish` 遇到命令行过长时的处理办法。不记录某台机器的私有路径，也不改写 `bench/results` 里已有的基准数字。本页不保证外部验收通过。

## 官方来源

- 下载页：<https://www.moonbitlang.com/download/>
- `moon` 命令文档（含 `moon upgrade`）：<https://docs.moonbitlang.com/en/stable/toolchain/moon/commands.html>
- Unix 安装脚本：<https://cli.moonbitlang.com/install/unix.sh>
- Windows 安装脚本：<https://cli.moonbitlang.com/install/powershell.ps1>
- 官方默认通道 `latest`：<https://cli.moonbitlang.com/binaries/latest/>。2026-11-17 核验时它安装的是 moonc 0.10.20+65efd5b93。2026-11-28 起，同一通道给出 moonc v1.0.0-rc1+3c0520448（moon 0.1.20261126）。2026-11-30 复核时，该通道 linux-x86_64 归档的 SHA-256 与 `1.0.0-rc1+3c0520448` 完全一致。因此不要把“跑官方 latest”写成“最新稳定工具链”：它当前是 1.0.0 的预发布候选，不是已发布的稳定 1.0。

文档里的 `moon upgrade`（不要加 `--dev`）对应默认通道，但在非交互环境可能因“not a terminal”失败。这种情况下使用上面的官方 installer，默认同样是 `latest`。若需要钉死 2026-11-30 已核验的预发布版本，请使用完整版本串 `1.0.0-rc1+3c0520448`。

## 本仓库的主线最低版本

库根和 TCP 示例的主线 / 验收最低编译器是 **moonc 1.0.0-rc1**。CI 默认矩阵只安装官方 `latest`，不再把低于 rc1 的编译器作为必过作业。

- **库根**（`moon check` / `moon test --target native`、两个根目录 example）不依赖 `moonbitlang/async`。
- **TCP 示例**（`example/tcp`）需要工具链附带的 `moonbitlang/core/async`。与当前钉死的 `moonbitlang/async@0.22.9` 一起，在官方 `latest`（moonc 1.0.0-rc1）上核验通过。

安装脚本接受 `latest`，也接受带完整修订号的版本串，例如：

```bash
curl -fsSL https://cli.moonbitlang.com/install/unix.sh | bash -s latest
curl -fsSL https://cli.moonbitlang.com/install/unix.sh | bash -s "1.0.0-rc1+3c0520448"
```

Windows 可以把同样的字符串赋给 `MOONBIT_INSTALL_VERSION`，再执行官方 `powershell.ps1`。这些版本已对 `https://cli.moonbitlang.com/binaries/<version>/` 做过存在性检查（`+` 在 URL 里编码为 `%2B`）。

## CI 实际做什么

`.github/workflows/ci.yml` 只用上述官方 installer，不会安装 nightly。

- 库 job：Ubuntu 与 Windows 都只跑官方 `latest`。每条作业在检查前打印 `moon version --all`。Windows 原生编译会先启用 MSVC 开发者环境。向 GITHUB_PATH 追加路径时，Windows 必须写原生路径（例如 `%USERPROFILE%\.moon\bin`）；若写成 Git Bash 的 `/c/Users/...`，后续默认的 PowerShell 步骤会找不到 `moon`。
- TCP job：只在 Ubuntu 与 Windows 的官方 `latest` 上跑。

默认矩阵不再包含低于 1.0.0-rc1 的编译器。0.2.1 发布时的 CI 曾额外跑过旧编译器兼容作业，那只是当时的记录，不再作为主线下限。

本地可用 `scripts/accept.sh` 或 `scripts/accept.ps1` 复测当前工具链。脚本会跑库检查、两个根 example，并在存在 `core/async` 时跑 TCP，在 Python 能导入 `cryptography` 时跑 `scripts/fallback_oracle.py --check`。失败返回非 0。可选环境变量：

- `MOON_HOME`：MoonBit 安装根目录，默认是用户主目录下的 `.moon`。
- `NOISE_ORACLE_PYTHON`：用来跑预言机的 Python 解释器。
- `MOONC_OVERRIDE`：若已设置，脚本只打印这个路径，不会改持久环境。

## Windows：`moonc` 命令行过长

在 Windows 上，`moon publish` 或其它会拉起一次很长 `moonc` 命令的步骤，可能失败并提示 `The command line is too long.` 这是 **cmd.exe 约 8191 字符的命令行限制**，不是注册表拒绝。

官方安装布局里，有时会出现一个 `moonc.cmd` 兼容包装，内容相当于用 Node 转调真正的编译器（`node run-tool.js moonc %*`）。如果当前进程的 `MOONC_OVERRIDE`（或实际被调用的 `moonc`）指向这个 `.cmd` 包装，整条命令会走 cmd.exe，就容易撞上 8191 限制。真正的 `moonc.exe` 不经过这条限制；官方 `moonc` 也支持 `@` 响应文件 / `-rsp-file`，可以把参数放到文件里。

建议的处理顺序（都是进程级，不要改未知的自定义 shim 文件，也不要跳过校验或复制凭据）：

1. 确认 `moon` 和 `moonc` 来自官方安装目录的 `bin`，例如用户主目录下的 `.moon\bin\moon.exe` 与 `.moon\bin\moonc.exe`。
2. 若必须绕过 `.cmd` 包装，只在当前终端设置：

   ```powershell
   $env:MOONC_OVERRIDE = Join-Path $env:USERPROFILE ".moon\bin\moonc.exe"
   ```

   先 `Get-Command moonc` 和 `moon version --all`，确认新的 shell 用的是这份 `moonc.exe`，再重试 `moon publish --dry-run` 或实际发布。
3. 不要编辑 `moonc.cmd`，不要把凭据文件复制到别的位置，也不要用 `subst` 指望缩短路径：Windows 可能会把盘符规范化回原来的长路径，命令仍然超长。
4. 发布后如不再需要覆盖，关掉该终端即可。不要把本机绝对路径写进仓库或 issue。

`ppyj663/noise@0.2.1` 是当前发布版本。本页若再有尚未发布的仓库说明，不会自动覆盖已发布包。
