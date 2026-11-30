# 示例索引

六份完整示例，覆盖全部主流程，每个都带一份通过 `evals/` 校验的 `payload`。
它们是本技能"该长什么样"的基准：读法比读规则快。

| # | 文件 | 场景 | flow | 模式 | 看点 |
|---|---|---|---|---|---|
| 1 | [example-vertical.md](example-vertical.md) | 要不要花 6800 报一个剪辑课 | `vertical`（单线到底） | lean · 可逆 · 单方 | 可逆的小决策要快，但"快"不等于"不做根" |
| 2 | [example-defensive.md](example-defensive.md) | 要不要辞职全职做账号 | `spiral` + `defensive` + `premortem` | deep · **不可逆** · 多方 | 最坏情况占 60% > 天花板 50%，直接把最优选项打掉——本仓库最核心的一次演示 |
| 3 | [example-diagnose.md](example-diagnose.md) | 我的视频号做不起来 | `diagnose`（追根 + 找缝隙） | lean | 支点必须可测、压必须带三件套 |
| 4 | [example-retro.md](example-retro.md) | 上一个项目为什么会失败 | `retro` + `failure_list` | deep（强制） | 找最早失效点，不是最显眼的那个 |
| 5 | [example-structure.md](example-structure.md) | 这个剧本第二幕塌了 | `structure`（两头中间法） | lean | 结果倒推路径：先定弧线两头，再填中间 |
| 6 | [example-insufficient.md](example-insufficient.md) | 有公司在挖我，要不要去 | `INSUFFICIENT`（拒答） | — | 缺的那格会改变结论时，问 ≤2 个问题，然后停 |

## 怎么用这些示例

- **学输出格式**：只看每份的 `## answer` 与 payload 注释之后那段 YAML。
- **对齐判断质量**：看 `root_chain` 里被 `rejected` 掉的候选根，以及 `why` 写得多具体——这才是本技能与"AI 味总结"的分界线。
- **加新示例**：必须同时更新 `evals/cases.jsonl`（若引入新路由组合）并让 `python evals/run.py` 通过，见仓库根目录 `CONTRIBUTING.md`。
