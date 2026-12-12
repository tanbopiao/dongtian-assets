# dongtian-assets

[中文](README.md) | English

> **命名即种子（Naming as Seed）**：本仓从道统命名生长而来——名字承载「命名 → 逻辑本体 → 架构 → 算子」的映射，架构从名字里长出来。
> 理念全文：《[命名即种子：从道统长出的软件生长范式](https://www.huodouai.com/whitepaper/naming-as-seed-article-20261128.html)》 · 仓库全景：[开源窗户](https://www.huodouai.com/whitepaper/opensource-window-20261128.html)


> 保存网络锚点：[github.com/tanbopiao](https://github.com/tanbopiao)（网络枢纽）· [huodouai.com](https://huodouai.com)（维护者站点）· 对齐收编网络装修标准
**洞天资产 · Dongtian Assets**

洞中天地自成一体，资产登记造册、权属流转可溯——纯标准库实现的资产登记与
流转正本（Python >= 3.10）。

> 种子 v0.1 已落地：架构主干真实可运行，自测与回归全绿。

## 命名即种子（道统映射）

**洞天**：道教语汇中「洞中别有天」——自成一体的小世界，界内自足、界外不侵。
**资产**：登记造册之物，权属清晰、流转有据。合起来，这座仓要做的就是：
在一座独立的「洞天」里，把每件资产的登记、易主、验册做成可复算的正本。

| 道统意象 | 逻辑本体 | 架构落位 | 算子形态 |
|---|---|---|---|
| 洞天 | 独立命名空间 | `World`（资产不出界） | 界内自足，跨界即拒 |
| 资产 | 登记造册之物 | `Asset`（指纹＋属主＋出处） | 内容变则指纹变 |
| 造册 | 登记入册 | `register` | 重复登记拒收 |
| 流转 | 权属易主 | `transfer` | 凭空易主即拒 |
| 册 | 账册正本 | `Ledger` | 链式哈希，篡改现形 |

## 设计铁律

1. **资产不出界**——跨洞天流转一律拒绝，洞天自成一体；
2. **入册即留痕**——登记、转移全部入册，无册不认；
3. **凭空易主即拒**——转移必须出让人与在册属主一致；
4. **篡改现形**——账册逐环哈希相扣，任何改写可复算发现。

## Quick start / 快速开始

```bash
python3 dongtian_assets.py        # 种子自测：8/8 检查
python3 test_dongtian.py          # 回归测试：5/5
```

```python
from dongtian_assets import World

w = World("紫府洞天")
w.register("gu-001", "法器", {"material": "青玉"}, "赤松子")
w.transfer("gu-001", "赤松子", "云和夫人")
print(w.owner_of("gu-001"))       # 云和夫人
print(w.verify_ledger())          # True
```

## Roadmap

- v0.2：资产注销与出库（离册销号）
- v0.3：多洞天互通协议（凭信跨界）
- 更远：与 3D 资产格式（glTF 等）对接，登记件挂载真实模型文件

## License

Apache-2.0 — 见 [LICENSE](LICENSE)。

<!-- PORTAL:START (auto portal links, do not remove) -->

---

<p align="center">🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">魔搭 · ModelScope 作品页</a></p>
<!-- PORTAL:END -->


## Contact / 联系

- Email: [195162494@qq.com](mailto:195162494@qq.com)
- Website / 官网: [huodouai.com](https://www.huodouai.com)


## FAQ

**What is dongtian-assets?**
dongtian-assets (dongtian-assets) — 洞中天地自成一体，资产登记造册、权属流转可溯——纯标准库实现的资产登记与 流转正本（Python >= 3.10）。. It is an original work of the tanbopiao preservation network, aligned with the network's curation standard and actively maintained.

**Who maintains this repository?**
The [tanbopiao preservation network](https://github.com/tanbopiao) — maintainer site: [huodouai.com](https://huodouai.com).

**Is this part of a larger network?**
Yes. It belongs to the [tanbopiao preservation network](https://github.com/tanbopiao), whose curation standard this repository follows; see [huodouai.com](https://huodouai.com) for the maintainer site.
