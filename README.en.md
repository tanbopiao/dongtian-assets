# Dongtian Assets (洞天)

> **Naming as Seed**: This repository grew out of Dao-tradition naming — the name carries the mapping of "naming → logical ontology → architecture → operators", and the architecture grows out of the name.
> Full article: [Naming as Seed: A Software Growth Paradigm Grown from the Dao Tradition](https://www.huodouai.com/whitepaper/naming-as-seed-article-20261128.html) · Repository panorama: [The Open-Source Window](https://www.huodouai.com/whitepaper/opensource-window-20261128.html)

**Dongtian Assets · 洞天资产**

A "dongtian" (grotto-heaven) is a world unto itself: assets are registered in a ledger, and ownership transfers remain traceable — a pure-standard-library ledger for asset registration and transfer (Python >= 3.10).

> Seed v0.1 landed: the architecture trunk really runs, with all self-tests and regression checks green.

## Naming as Seed (Dao-tradition mapping)

**Dongtian (洞天)**: in Daoist vocabulary, "a heaven within the cave" — a self-contained little world, self-sufficient inside its boundary, unbreached from outside.
**Assets (资产)**: things entered into a register, with clear ownership and documented transfers. Put together, what this repository does is:
within one independent "dongtian", make the registration, transfer and verification of every asset into a recomputable ledger of record.

| Dao-tradition image | Logical ontology | Architecture | Operator form |
|---|---|---|---|
| Dongtian (洞天) | Independent namespace | `World` (assets never leave the boundary) | Self-sufficient within; cross-boundary transfers rejected |
| Asset (资产) | A thing entered in the register | `Asset` (fingerprint + owner + provenance) | Change the content and the fingerprint changes |
| Registration (造册) | Entering into the register | `register` | Duplicate registration rejected |
| Transfer (流转) | Change of ownership | `transfer` | Transfer without provenance rejected |
| Ledger (册) | The ledger of record | `Ledger` | Chained hashes; tampering shows itself |

## Design iron rules

1. **Assets never leave the boundary** — cross-dongtian transfers are always rejected; a dongtian is a world unto itself;
2. **Entry leaves a trace** — registrations and transfers all go into the ledger; nothing off the ledger is recognized;
3. **Ownership cannot appear from nowhere** — a transfer requires the grantor to match the registered owner;
4. **Tampering shows itself** — the ledger is hash-chained link by link; any rewrite can be found by recomputation.

## Quick start

```bash
python3 dongtian_assets.py        # seed self-test: 8/8 checks
python3 test_dongtian.py          # regression tests: 5/5
```

```python
from dongtian_assets import World

w = World("紫府洞天")  # "Zifu Grotto-Heaven"
w.register("gu-001", "法器", {"material": "青玉"}, "赤松子")
# "法器" = ritual instrument; "青玉" = green jade; "赤松子" = Chi Songzi
w.transfer("gu-001", "赤松子", "云和夫人")  # "云和夫人" = Lady Yunhe
print(w.owner_of("gu-001"))       # 云和夫人 (Lady Yunhe)
print(w.verify_ledger())          # True
```

## Roadmap

- v0.2: asset deregistration and checkout (removal from the ledger)
- v0.3: multi-dongtian interconnection protocol (crossing boundaries with tokens of trust)
- Further: integration with 3D asset formats (glTF etc.), mounting real model files onto registered entries

## License

Apache-2.0 — see [LICENSE](LICENSE).

<!-- PORTAL:START (auto portal links, do not remove) -->

---

<p align="center">🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">ModelScope · Works page</a></p>
<!-- PORTAL:END -->
