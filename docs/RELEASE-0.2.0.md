# 0.2.0 发布检查

`ppyj663/noise@0.2.0` 已发布到 mooncakes。本页保留当时的发布前清单，便于对照。仓库里随后的文档和 CI 修正不覆盖这个已发布版本。

## 已发布内容

- 版本：`moon.mod` 和 `lib.mbt` 的 `0.2.0`
- 模块：`ppyj663/noise`
- 仓库：https://github.com/ppyj663/noise.mbt
- 许可证：Apache-2.0
- 直接依赖：只有 `cc06b/mooncry@0.95.0`。`moonbitlang/async@0.22.9` 只写在 `example/tcp/moon.mod`
- 变更：`CHANGELOG.md`

## 包里应有的源码

库：`*.mbt`（不含测试专用逻辑以外的测试文件；MoonBit 模块发布通常连同仓库源码）。  
示例：`example/`、`example/pipe/`。`example/tcp/` 被根目录 `.moonignore` 排除，不进入 `moon package` 列出的库归档。  
测试与向量：`*_wbtest.mbt`、`vectors/`、`vectors_data.mbt`。  
预言机：`scripts/fallback_oracle.py`、`scripts/fallback_oracle.json`。  
基准：`bench/`、`scripts/bench.sh`、当次 `bench/results/`。  
文档：`README.md`、`docs/API.md`、`LICENSE`、`NOTICE`、`THIRD_PARTY.md`、`source-attribution.md`。

不应进入补丁或包的内容：`_build/`、`.mooncakes/`、`pkg.generated.mbti`、任何 token。

## 当时使用的命令

在已登录且 `moon login` 已保存的机器上，应用补丁并复测之后：

```bash
moon update
moon check --deny-warn --target native
moon test --target native
moon package --list
moon publish --dry-run
moon publish
```

`moon package --list` 不需要登录，用来确认归档里没有 `example/tcp` 和 async。`moon publish --dry-run` 在未登录时会停在 “Registry login is required”；不要为了干跑去读或打印凭据。

TCP 不随库发布。仓库里的单独命令是 `moon -C example/tcp test --target native --package ppyj663/noise-tcp-example`。与当前钉死的 `moonbitlang/async@0.22.9` 一起核验通过的是 moonc 0.10.20 和官方 `latest`。不带 `--package` 时，`example/tcp/moon.work` 会把库根也算进同一次 `moon test`。

## 发布前后仍要核对的事

- 复测日志是否仍是 944 条向量、5664 条消息、0 跳过。
- `python3 scripts/fallback_oracle.py --check` 的握手和传输转录是否仍与 `scripts/fallback_oracle.json` 一致。生成该 JSON 时是 cryptography 41.0.7；`--check` 比的是转录，不是版本字符串。
- 已发布模块以 mooncakes 注册表为准。
- GitHub Actions 只有在推送之后才会跑。提交 `331cbf7c656ee7879584842164dd917dc1b85575` 上的 CI 已经全绿，见 `docs/VERIFICATION.md`。
