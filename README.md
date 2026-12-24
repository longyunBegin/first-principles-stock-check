# first-principles-stock-check

**第一性原理股票体检**：一个通用的 AI Agent Skill，用于判断一家上市公司的生意质量、财务安全和价格隐含的预期。

A general-purpose agent skill for checking any public company from first principles: business quality from the financial statements, balance-sheet safety, valuation multiples, reverse-engineered market expectations, and stress tests. Educational only, not investment advice.

## 它解决什么问题

常见的“看 P/E 判断贵贱”只回答了价格，没有回答利润是否真实、公司能否扛过坏年份、以及当前价格要求未来发生什么。本 Skill 把这些问题串成一条流程：

> **证据 → 生意质量 → 财务安全 → 价格初筛 → 价格隐含预期 → 压力测试 → 可证伪结论**

核心问题始终是：**要让今天这个价格算“便宜”，未来必须发生什么？这些前提有多可信？什么证据能证明它错了？**

## 统一框架

| 阶段 | 内容 | 回答的问题 |
|---|---|---|
| 1. 证据 | 优先读年报/季报原文，标注来源与日期 | 数字从哪来，可信吗？ |
| 2. 生意质量 | 五大数字：营收增长及来源、毛利率、营业利润率、FCF vs 净利润、现金 vs 债务；资本配置；四个红旗 | 生意在变好还是变差？利润是真现金吗？ |
| 3. 财务安全 | 净现金/净负债、利息覆盖、到期债务、稀释 | 能扛过一个坏年份吗？ |
| 4. 价格初筛 | P/E、与大盘/增长(PEG)/同行/自身历史比较；EV/EBIT、EV/FCF 校正；亏损公司看 P/S | 市场在为什么付钱？ |
| 5. 隐含预期 | 反推当前价格所需的未来利润增速，并找出市场在担心什么 | 必须相信什么？ |
| 6. 压力测试 | 价值陷阱三问、利润腰斩测试、周期均值回归、资产负债表压力 | 便宜是不是陷阱？有多少犯错空间？ |
| 7. 结论 | 输出“必须相信的前提”和可在未来财报中核对的证伪信号 | 下一步看什么？ |

适用于科技、消费、工业以及半导体等周期行业。金融公司（银行、保险）需改用 ROE、P/B、资本充足率等口径，Skill 中有说明。

## 安装与使用

Skill 主体是 [`SKILL.md`](./SKILL.md)，任何支持 Agent Skills 格式（带 YAML frontmatter 的 Markdown）的助手都可以使用。

**Cursor**
```bash
git clone https://github.com/longyunBegin/first-principles-stock-check.git
mkdir -p ~/.cursor/skills/first-principles-stock-check
cp first-principles-stock-check/SKILL.md ~/.cursor/skills/first-principles-stock-check/
```
也可以放到项目内的 `.cursor/skills/` 目录。

**Claude Code**
```bash
mkdir -p ~/.claude/skills/first-principles-stock-check
cp SKILL.md ~/.claude/skills/first-principles-stock-check/
```

**Grok Bot / 其他支持 Skill 的助手**
把 `SKILL.md` 导入或上传到该助手的技能库即可。

**使用示例**
- “用第一性原理体检一下 NVDA”
- “这家公司 P/E 很低，是便宜还是价值陷阱？”
- “现在的价格隐含了怎样的增长预期？”

## 输出

每次分析都按 `SKILL.md` 第 7 节的模板输出：一句话结论、五大数字表、财务安全、倍数对比表、隐含预期、压力测试情景表、必须相信的前提与可证伪信号、未核实事项。

## 来源与致谢 / Attribution

本 Skill 的思路受 @Finance_Nerd_ 在 X 上发布的三篇“10 分钟”图文指南启发，并在此基础上加入第一性原理的扩展（EV 口径、自由现金流、周期均值回归、隐含预期反推、可证伪信号）：

1. [How to read any company's financial statements in 10 minutes](https://x.com/Finance_Nerd_/status/2133673379634749927)
2. [How to read the Bitcoin white paper in 10 minutes](https://x.com/finance_nerd_/status/2134726173141643488) —— 借鉴其方法论：用证据代替信任、先读原文再信总结
3. [How to tell if a stock is cheap or expensive in 10 minutes](https://x.com/Finance_Nerd_/status/2135758022551179670)

原文内容版权归原作者所有；本仓库只包含重新组织的分析流程，不包含原文图文。

## 免责声明

仅供学习与研究，不构成任何投资建议。

## License

[MIT](./LICENSE) © 2026 longyunBegin
