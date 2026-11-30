# TCP 回环示例

这是独立模块 `ppyj663/noise-tcp-example`，不是 `ppyj663/noise` 的依赖，也不会打进库的发布包。

它使用 `moonbitlang/async` 0.22.9。该版本导入 `moonbitlang/core/async`。本示例的主线工具链是官方 `latest`（2026-11-30 与 moonc `1.0.0-rc1+3c0520448` 为同一套二进制），不是低于 1.0.0-rc1 的编译器。

`moon.work` 把本目录和仓库根列为成员。`moon.mod` 里的 `ppyj663/noise@0.2.2` 因此使用旁边的本地库，版本号不从 mooncakes 解析。库根的 `moon.mod` 不引用本模块。

```bash
moon -C example/tcp update
moon -C example/tcp check --deny-warn --target native
moon -C example/tcp test --target native --package ppyj663/noise-tcp-example
moon -C example/tcp run --target native .
```

`moon test` 应看到 3 项：完整 XX 回环、截断帧不产生明文、超过 65535 字节的帧被拒绝。监听地址是 `127.0.0.1` 的临时端口。每条 Noise 消息前是 16 位大端长度。
