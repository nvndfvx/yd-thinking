# YD Thinking

**一个会拒绝的决策分析技能（agent skill）· 中文优先**

![license](https://img.shields.io/badge/license-CC%20BY%204.0%20%2B%20MIT-blue.svg)
![format](https://img.shields.io/badge/format-agent%20skill-6f42c1.svg)
![works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%C2%B7%20Codex%20%C2%B7%20DSH-informational.svg)

> 追是方向，压是力度，判要能推翻。

问 AI「我要不要辞职做独立开发」，你大概会拿到一段听起来对、但什么也决定不了的话。

这个技能只做一件事：把一个真实问题，逼成一份**能执行、能验、能回炉**的判断。它给**最稳解**，不给最优解；信息不够时它宁可拒答，也不硬编一个完整的错答案。

## 它跟"思维模型合集"差在哪

| | 思维模型合集 | 本技能 |
|---|---|---|
| 怎么选方法 | 给你 12 个模型自己挑 | 先答 4 个 yes/no，路由只出一条路径，不许挑 |
| 输出什么 | 一段话（读完就忘） | `answer`（≤200 字，第一句就是结论）+ `payload`（YAML 契约，可续接、可校验） |
| 怎么知道它错了 | 不知道 | 七道门禁交证据、`kill_criteria` 写死改主意的条件、`reentry` 写死回来看的时间 |
| 能不能测 | 不能 | 17 条路由用例 + 5 份 payload 契约校验，无需 LLM，CI 每次 push 都跑 |

## 30 秒看它做了什么

输入：我的视频号做了 8 个月还是起不来。

别的工具会回"多拍、蹭热点、优化封面"。本技能会回：

```
结论：不是拍得少，是没有一个「看完想找你」的落点。补落点，别加频率。
第一步：今天列完播率最高的 3 条，写下它们各自是写给谁的。
改主意的条件：连续 10 条都写给具体的人，完播率仍低于 25%。
```

区别不在结论，在**这个结论被追过根、排过权重、还附了一个能推翻它的条件**。

## 它什么时候会跟你说"信息不够"

这是本技能的第一条纪律：**宁可说"信息不够"，不要给一个听起来完整但悬空的判断。**

当缺的那一格会改变结论时，它只问 ≤2 个问题，然后停下等你，不猜。

`examples/example-insufficient.md` 是一份完整的拒答示例。

## 安装

**Claude Code**

```bash
git clone https://github.com/nvndfvx/yd-thinking.git ~/.claude/skills/yd-thinking
```

Windows PowerShell：

```powershell
git clone https://github.com/nvndfvx/yd-thinking.git "$env:USERPROFILE\.claude\skills\yd-thinking"
```

**Codex / 其他 CLI agent**：把整个目录放进它的 skills 目录；若运行时不支持目录式技能，直接把 `SKILL.md` 作为系统提示词即可 —— 六条公理、四轴路由、七道门禁全部内联，单文件也能跑。

**DSH 等本地 skills 目录**：把目录放进你的 skills 根目录（`<skills-root>/yd-thinking/`），并在技能索引里登记一行。

## 怎么触发

说出这类句子，它就会被调用：

- 「我要不要 / 该不该选 X」「值不值得投入 / 学」
- 「这件事为什么做不起来」「我该怎么突破」
- 「帮我追根因」「这个方案有什么风险」
- 「帮我复盘这次失败」「为什么我总是三分钟热度」
- 「这个剧本 / 内容第二幕塌了」

**不用于**：知识问答、情绪陪聊、写文档、单纯要一份文案。

## 输出长什么样

人能只读 `answer` 就做决定，agent 能只读 `payload` 就续接。下面是 `examples/example-vertical.md` 的片段：

```yaml
answer:
  verdict: "报首期，第三周没出成片就退"
  why:
    - "卡的是交付感不是技术，需要产出倒逼"
    - "6800 占可用现金 8%，最坏情况可承受"
    - "真实风险是买了不看，判定点放在第 3 周"
  first_step: "今天 20:00 前付首期 6800，拿到课表与作业入口"
  what_would_change_my_mind: "开课后发现作业点评是 AI 批的，且没有公布点评排期"

decision:
  confidence: mid
  kill_criteria:
    - "第 3 周结束还没有交出第一条完整成片"
    - "开课后发现作业点评由 AI 批量生成且无排期"
```

## 仓库结构

```
SKILL.md                    入口：六条公理 + 四轴路由 + 加载顺序 + 七道门禁
kernel/principles.md        公理长版（含可证伪要求）
router/axes.yaml            四轴路由表（机器可读）
router/fallback.md          轴判不出来时的降级与拒答
orchestrator/state-machine.md
compiler/schema.yaml        输出契约（唯一真相）
templates/output.md         输出模板（由 schema 派生，不单独改）
guardrails/checklist.yaml   七道门禁的可检验定义
operators/
  verbs/                    frame / decompose / weigh / trace / collide / choose
  flows/                    vertical / spiral / diagnose / retro / structure（+ defensive 叠加器）
  lenses/                   failure-list / premortem
  loop/                     feedback
examples/                   6 个跨域完整示例（含 1 个拒答）
evals/                      cases.jsonl + run.py + CI（无需 LLM 的结构自检）
```

## 它靠什么不腐烂

不是靠 code review，是靠**准入条件**（见 `CONTRIBUTING.md`）：新增或修改算子必须同时满足 5 条 —— 有轴能选中它、契约里有它的位置、有回归用例、与现有 verb 不重复、CHANGELOG 记一笔。少一条，PR 不合并。

配套的自动检查：

```bash
pip install -r evals/requirements.txt
python evals/run.py
```

- **路由一致性**：17 条用例从四轴重新推导 flow / modifiers / mode，与用例期望逐条比对，防止规则表与实现漂移
- **契约校验**：`examples/` 里每份 `payload` 按 `compiler/schema.yaml` 验必填字段与可证伪规则（如"权重最高 ≥ 最低 ×2""`kill_criteria` 不许写'感觉不对'"）
- CI 在每次 push 和 PR 上跑同一套检查

## 已知边界

- **中文优先**：`SKILL.md` 目前是中文。英文版欢迎 PR（`README.en.md` 是给英文读者的入口，不是技能本体）。
- **只验结构，不验判断质量**：`evals/` 能抓住"字段缺失、平均用力、写不可观测的措辞"，抓不住"这个根追得对不对"。后者只能靠 `examples/` 对齐和人工 review。
- **不替代专业判断**：医疗、法务、具体投资标的的结论，它只帮你把问题问清楚，不替你下结论。

## 路线图

- `v0.3`：英文 `SKILL.md`、`payload` 的 JSON Schema 版本、按行业补例子（工程 / 医疗 / 法务）
- `v1.0`：契约稳定、算子准入跑满一轮社区 PR 之后

## 许可

双许可：文档与技能内容 **CC BY 4.0**，代码 **MIT**。转载或改编请署名并保留仓库链接，详见 [LICENSE](LICENSE)。

English: [README.en.md](README.en.md)
