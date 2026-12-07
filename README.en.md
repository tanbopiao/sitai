# sitai

[中文](README.md) | English

**MEM-04 forgetting pruning: prune stale memories and redundancy.**

> The name is the seed: Sitai (司汰) — 「汰」 comes from the *History of Song·Electoral Treatise* ("weeding out redundant officials"), and the underlying principle from the *Tao Te Ching*: "in learning, add daily; in the Tao, subtract daily." The logic and architecture grow out of this name.

## Name mapping (principle → architecture)

| Principle | Meaning | Operator |
|----|----|------|
| 汰 (prune) | Weeding out the redundant — remove stale memories (`valid=False`) | `Tai`, the pruning official |
| 金 (gold) | Panning gold from sand — equivalence deduplication, keep only one | `Jin`, the gold-keeping official |
| 册 (ledger) | Every pruning must be recorded — an append-only, never-overwrite pruning journal, replayable | `Ce`, the ledger official |

Core logic: **a memory store stays fresh by constant pruning — cut the stale, wash out the redundant, and record every cut in a replayable ledger.**
It is not about reminding the pruner not to miss entries; structurally, every cut is automatically journaled, append-only and never overwritten.

## Installation

Zero third-party dependencies: Python 3.10+ standard library only.

```bash
git clone https://github.com/tanbopiao/sitai.git
cd sitai
python -m unittest discover -s tests -v   # self-test
python examples/demo_prune.py             # end-to-end demo
```

## Usage

```python
from sitai import Sitai

gate = Sitai()

memories = [
    {"id": 1, "text": "用户偏好深色主题"},
    {"id": 1, "text": "用户偏好深色主题"},          # redundant
    {"id": 2, "text": "旧版接口已下线", "valid": False},  # stale
    {"id": 3, "text": "周三例会改到周四"},
]

kept = gate.prune(memories, ledger_id="MEM-04-001")
print(gate.report())          # {'pruned': 2, 'kept': 2}
print(gate.replay("prune"))   # ledger replay: what was pruned and kept each time
```

Note: sample memory texts in the code above keep their original Chinese form (e.g. "用户偏好深色主题" = "user prefers dark theme", "旧版接口已下线" = "legacy API retired", "周三例会改到周四" = "Wednesday meeting moved to Thursday").

The original single-file skeleton API (`describe()` / `prune()` / `report()`) is preserved as collected, behavior unchanged.

## Self-test

```bash
python -m unittest discover -s tests -v
```

## License

MIT

<!-- PORTAL:START (auto portal links, do not remove) -->

---

<p align="center">
  🌐 <a href="https://www.huodouai.com">火斗云智 AIOS · 官网</a> ｜
  🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">魔搭 · ModelScope</a> ｜
  🧭 <a href="https://github.com/tanbopiao#从这里开始--start-here">更多作品 · 门面导航</a>
</p>

<p align="center"><sub>Portal links auto-appended · 只增不覆盖 · Powered by YUANSHU</sub></p>
<!-- PORTAL:END -->
