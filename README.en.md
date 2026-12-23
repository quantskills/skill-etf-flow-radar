# skill-etf-flow-radar

[简体中文](README.md)

每日盘后 ETF 资金流雷达 —— 用户问「今天/最近 ETF 有什么异动」「ETF 资金流看下」「哪些 ETF 在被大量申购/赎回」「ETF 净申赎异动」类问题时触发。扫描主流权益 ETF，输出三类信号（净申赎异动 / 折溢价背离 / 连续多日大额同向），以「样式② 结构化播报」呈现给用户。

## Usage

Read the [SKILL.md](SKILL.md) for the input schema, parameter choices, commands and expected outputs. Follow the examples in the [project guide](README.md) with data you are authorized to use. Verify timestamps, coverage, units and missing values before interpreting a result.

## Limitations

This community project supports research and education. Its results depend on data availability, assumptions and sample selection. Historical results cannot establish future returns. This is not investment advice.

## Distribution and maintenance

This distribution uses [GPL-3.0-only](LICENSE). Third-party data and dependencies retain their own terms. The QuantSkills release is maintained by [abgyjaguo](https://github.com/abgyjaguo).

[Runtime instructions for Cursor, Claude Code, Codex, Hermes and OpenClaw](agents/portable-loader.md)
