<!-- LIANGSHUYUAN:BADGE:START -->
<div align="center">

[![量枢院](https://img.shields.io/static/v1?label=%E9%87%8F%E6%9E%A2%E9%99%A2&message=Quant+Pivot+Academy&color=0f172a&style=for-the-badge)](https://lsy.quant789.com/)
[![期次](https://img.shields.io/static/v1?label=%E6%9C%9F%E6%AC%A1&message=%E9%87%8F%E6%9E%A2%E9%99%A2%E4%BA%8C%E6%9C%9F&color=0e6ba8&style=for-the-badge)](https://github.com/quantskills/LiangShuYuan)
[![成员](https://img.shields.io/static/v1?label=%E9%87%8F%E6%9E%A2%E9%99%A2%E6%88%90%E5%91%98&message=%E6%9E%97%E6%9C%A8%E8%8C%82%E7%9B%9B%F0%9F%8C%B3&color=d97706&style=for-the-badge)](https://lsy.quant789.com/honors)

**🏛️ 量枢院（Quant Pivot Academy）共创成果** · **量枢院二期（2026年7月）** · 编号 `JUL-09` · 作者：**林木茂盛🌳**

量枢院是 PandaAI 生态中的 AI 量化研究共建社区 · [🏛️ 量枢院官网](https://lsy.quant789.com/) · [🏆 公开荣誉榜](https://lsy.quant789.com/honors) · [📚 全部往期成果](https://github.com/quantskills/LiangShuYuan) · [🌐 三平台策略展厅](https://quantskills.github.io/LiangShuYuan/)

</div>

---
<!-- LIANGSHUYUAN:BADGE:END -->

# skill-etf-flow-radar

Claude Code skill for a daily post-market ETF net-creation/redemption radar. See `SKILL.md` for full usage. Design lives in `docs/superpowers/specs/2026-07-22-etf-flow-radar-design.md`; implementation plan in `docs/superpowers/plans/2026-07-22-etf-flow-radar.md`.

## Quick start

```bash
export PANDA_DATA_USERNAME=...
export PANDA_DATA_PASSWORD=...
pip install -r requirements.txt
pytest tests/                                     # unit tests
python -m scripts.data --self-check --date 20260721   # field self-check
python scripts/radar.py --date 20260721                # single-day scan
```

Outputs land in `output/radar_YYYYMMDD.csv` + `.md`.

## 跨境 ETF 说明

扫描结果可能包含跨境/QDII ETF。基金详情接口可用时，报告会识别并列出 QDII 候选；
接口不可用时会明确提示未完成逐只标注，但不会影响资金流信号。

国内普通股票 ETF 的二级市场买入份额通常按 T+1 可卖出；跨境 ETF 的 T+0 仅指二级市场买入后当日卖出的常见交易口径；申购/赎回的份额确认、
可卖出/可赎回时间和资金到账日不由本 radar 推断，必须以具体基金公告、交易所和券商规则为准。
详见 [SKILL.md](SKILL.md) 的“跨境 ETF 与 T+0/T+1 口径”章节。

## 发行与维护

本发行包按 [GPL-3.0-only](LICENSE) 分发。第三方依赖和数据仍受各自条款约束。QuantSkills 发布维护者为 [abgyjaguo](https://github.com/abgyjaguo)。

[English](README.en.md) · [Cursor、Claude Code、Codex、Hermes 与 OpenClaw 加载说明](agents/portable-loader.md)
