# 验证记录

当前远程 `main` 在 0.2.1 发布前的文档与兼容性修正之后，包版本是 `ppyj663/noise@0.2.1`。此前文档修正之前的 `main` 是 `331cbf7c656ee7879584842164dd917dc1b85575`，当时的已发布包仍是 `0.2.0`。

## 测试（2026-11-28 复测）

本机工具链：`moon 0.1.20261029`（ee2274c），`moonc v0.10.19+97801ee1b`。时区 UTC+8。

- 库根 `moon check --deny-warn --target native`：通过。
- 库根 `moon test -v --target native`：49 通过，0 失败。日志里没有 TCP 测试。其中 `cacophony vectors for supported suites` 通过，断言仍是加载 944、执行 944、跳过 0、消息比较 5664。
- `moon check --target wasm-gc`：通过（只做类型检查，与 CI 库 job 相同）。
- `moon fmt --check`：通过。
- `moon run --target native example` 与 `moon run --target native example/pipe`：通过。
- `python3 scripts/fallback_oracle.py --check`：四组握手和传输转录与 `scripts/fallback_oracle.json` 一致。本机 cryptography 是 43.0.0，JSON 生成时记录的是 41.0.7。
- TCP：本机 moonc 0.10.19 与钉死的 `moonbitlang/async@0.22.9` 不能通过 typecheck，报错在该依赖的 deprecated 扩展方法，不在本仓库源码。TCP 以 GitHub Actions 在官方 `latest` 上的结果为准。不带 `--package` 时，`example/tcp/moon.work` 会把库根测试也算进去。

## CI

提交 `331cbf7c656ee7879584842164dd917dc1b85575` 的 GitHub Actions 运行 [44059183989](https://github.com/ppyj663/noise.mbt/actions/runs/44059183989) 已完成，5 个 job 全部成功：

- library（ubuntu-latest, latest）
- library（ubuntu-latest, 0.10.17+d971670cd）
- library（windows-latest, latest）
- tcp（ubuntu-latest, latest）
- tcp（windows-latest, latest）

库 job 不跑 TCP。TCP job 只在官方 `latest` 上运行。完成时间是 2026-11-17 17:54（UTC+8）。
