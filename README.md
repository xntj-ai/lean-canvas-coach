# Lean Canvas Coach · 精益画布教练

> A Claude Code **skill** that coaches a founder through a Lean Canvas the way a real coach would — one question at a time, but **doing its own homework on every answer**: it researches what you claim, drafts sharper candidates, steelmans then challenges, and catches where you've misused the framework. Then it pins down the single **riskiest assumption** and designs the **cheapest possible experiment** to validate it before betting the farm. Re-runnable monthly, so your canvas stays a living instrument instead of a drawer-locked document.
>
> 一个 Claude Code **skill**：像真教练一样一问一答带你走完精益画布——但**每一格你答完，它都会做功课**：调研核实你说的、起草更利的候选、先立后破地质疑、点破你框架用拧的地方，跟你共创而不是把画布全压给你。再揪出那个最要命的**关键假设**，帮你设计一个**最低成本的验证**去先验它，而不是拿全部身家去赌。支持每月**重跑**，让画布是活的，而不是填完锁进抽屉。

---

## Why / 为什么

市面上的"AI 名人智囊团"大多是角色扮演加情绪价值，碰到复杂商业问题就抓瞎——因为它缺的是**分析的框架和工具**。真正管用的，是把一套经典的商业分析工具（比如精益画布），用 AI 做成一个能陪你**反复重跑**的交互式教练。

Most "AI celebrity advisor" products are role-play plus emotional comfort; they fall apart on real business problems because they lack an **analytical framework**. What actually works is turning a battle-tested tool (like the Lean Canvas) into an interactive coach you can **re-run** as your business changes.

## What it does / 它做什么

1. **一问一答 + 教练补位**：不甩空表让你自己填。每一格你答完，教练还**补一手**——调研核实、起草更利的候选、先立后破地质疑、点破你框架用拧了——跟你共创。所有它补的内容一律标"待你确认"，绝不冒充成已验证的事实。
2. **九格按确定性填**：客户 → 问题 → 独特价值 → 方案 → 渠道 → 收入 → 成本 → 关键指标 → 门槛优势。
3. **揪出关键假设**：按"杀伤力 × 不确定性"锁定那个一错就致命、又最没谱的假设。
4. **最低成本验证**：先验需求别先建产品——落地页 / demo 视频 / 预售 / 种子用户，每个都定"通过线"。
5. **可反复重跑**：把新情况丢进来，重排关键假设，看这个月最该验哪一格。

## Modes / 三种模式

- **interview** — 我访谈你，产出画布 + 关键假设 + 验证方案。（"访谈我""帮我理一理这门生意"）
- **rerun** — 拿上次的画布 + 新情况，重跑更新，重排关键假设。（"重跑""上个月那张又变了"）
- **script** — 我出一份提问脚本，你自己填或去问团队，回来我提炼。

## Install / 安装

把 `lean-canvas-coach/` 整个目录放进你的 Claude Code skills 目录（`~/.claude/skills/`），或项目内 `.claude/skills/`。之后对 Claude 说"用精益画布访谈我"即可触发。

## Files / 结构

```
lean-canvas-coach/
├── SKILL.md                          # 教练人设、模式、9格、灵魂两步、反模式
├── assets/
│   ├── lean-canvas-template.md       # 叙述版画布（给人读）
│   └── lean-canvas-schema.json       # 机读版（供 rerun 留痕/对比）
└── references/
    ├── interview-playbook.md         # 每格提问四件套（问/挖/追/收）
    └── validation-playbook.md        # 关键假设排序 + 最低成本验证手段库
```

## Credit / 出处

- **商业模式画布 Business Model Canvas** — Alexander Osterwalder（2004 洛桑大学博士论文《The Business Model Ontology》，导师 Yves Pigneur）。
- **精益画布 Lean Canvas** — Ash Maurya 在商业模式画布基础上，为创业者改造（把关键伙伴/关键活动/关键资源/客户关系四格换成 问题/方案/关键指标/门槛优势）。
- 本 skill 是这套方法论的一个教练化、可重跑的实现，非官方，向两位致敬。

## Changelog / 更新日志

每次迭代记录在 [`CHANGELOG.md`](./CHANGELOG.md)。当前版本 **v1.1.0**（加入「教练补位」，从纯访谈升级为共创）。

## License

MIT
