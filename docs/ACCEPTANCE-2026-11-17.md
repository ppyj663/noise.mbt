# 2026-11-17 验收核对

## 后续状态（2026-11-28）

该文件原先描述 `71fe9cf0d38ff6509ab34e719ead8e228d7aa6a5` 之上尚未提交的工作区。这些改动后来已推到 `main`，当时的头部提交是 `331cbf7c656ee7879584842164dd917dc1b85575`。该提交上 GitHub Actions 的 5 个 job（库：Ubuntu latest、Ubuntu `0.10.17+d971670cd`、Windows latest；TCP：Ubuntu latest、Windows latest）全部成功。`ppyj663/noise@0.2.0` 已发布到 mooncakes。2026-11-30 起，仓库主线把最低编译器定为 moonc 1.0.0-rc1，默认 CI 矩阵不再包含低于 rc1 的必过作业。下面的抓取记录仍是 2026-11-17 的原文，没有重新抓取章程页面。

## 当时的工作区说明

基线提交：`71fe9cf0d38ff6509ab34e719ead8e228d7aa6a5`。撰写当时这些改动还在工作区里，尚未推送到 `origin/main`，所以当时不能声称 GitHub Actions 全绿。

## 抓取过的页面

1. https://moonbitlang.github.io/Hackathon2026/  
   抓取日期：2026-11-17。页面当时能读到的原句包括：

   - 「当前赛季：十一月赛」
   - 「请以赛事官方发布为准」
   - 「以 MoonBit 作为项目主要实现语言。」
   - 「保留连续、可追踪的提交与开发记录。」
   - 「提供清晰 README、可运行示例与必要测试。」
   - 「已有项目必须包含本期完成的实质新增工作。」
   - 「使用认可的开源许可证，并说明移植或参考来源。」
   - 「可以使用 AI 辅助，但目标、路径与质量必须由参赛者掌握。」
   - 「重复提交、拆分项目或仅做简单修改，不计入验收与奖励。」
   - 「本期为十一月赛，报名与验收截止时间为 以赛事官方通知为准。」
   - 「参赛选手必须加入赛事交流群，并将群昵称改为自己的 GitHub ID，否则将影响奖金发放。」
   - 「具体详情以正式章程为准。」

2. https://moonbitlang.github.io/OSC2026/  
   2026-11-17 再次抓取时正文为空，没有得到章程条款。不能把这份空页面当成已核对的章程。

3. https://noiseprotocol.org/noise.html  
   2026-11-17 抓取，页内修订记录为 revision 34。DH 条款见第 4.1、12.1、12.2 和 14 节。

## 未核实

- 本期报名和验收的具体截止时刻。
- 用户是否已加入赛事交流群，以及群通知里有没有额外材料。
- 完成支持的表单、邮件和账号审核。
- Gitlink 是否仍是本季必交项。公开黑客松页面的验收条目没有单独写成 Gitlink 必交；空的 OSC2026 页面也不能用来肯定或否定。没有创建 Gitlink 账号或镜像。
- 同名 mooncakes 包在发布当时是否仍不存在。2026-11-17 的 `moon search ppyj663/noise --limit 3` 曾返回 `No modules found.`，发布前需要在登录后的机器上再查一次。

## 对照

| 条目 | 结果 |
| --- | --- |
| MoonBit 主实现 | 是。状态机、模式、示例和测试是 MoonBit。TCP 是独立模块，调用官方 async，不进入库依赖 |
| README / 示例 / 测试 | 有 `example`、`example/pipe`、`example/tcp`。测试结果以当次 `moon test` 日志为准 |
| 实质新增 | 有。fallback、DH 策略、边界计数、TCP 回环、逐样本基准 |
| 许可证与来源 | Apache-2.0。见 `LICENSE`、`NOTICE`、`source-attribution.md`、`THIRD_PARTY.md` |
| 独立安全审计 | 没有做，文档也不声称做过 |
| CI 全绿 | 撰写当时未核实。后续已推送，见上方 2026-11-28 状态 |
