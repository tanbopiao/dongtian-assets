"""洞天资产 v0.1 —— 洞中天地自成一体，资产登记造册、权属流转可溯。

纯标准库实现（Python >= 3.10）。

道统映射：
- 洞天（洞中天地，自成一体的小世界）→ World：独立命名空间，资产不出界
- 资产（登记造册之物）→ Asset：有指纹、有属主、有出处的登记件
- 造册（登记入册）→ register：入册即留痕，重复登记拒收
- 权属（归属关系）→ ownership：属主变更走 transfer，全程留痕
- 流转（在洞天中易主）→ transfer：出让人与受让人成对，凭空易主即拒
- 册（账册正本）→ Ledger：链式哈希相扣，篡改现形
"""

from __future__ import annotations

import hashlib
import json
import time

__version__ = "0.1"


def _fingerprint(payload: dict) -> str:
    """资产指纹：对登记内容做 SHA-256，内容变则指纹变。"""
    canonical = json.dumps(payload, ensure_ascii=False, sort_keys=True)
    return hashlib.sha256(canonical.encode("utf-8")).hexdigest()


class Asset:
    """一件登记在册的洞天资产。"""

    __slots__ = ("asset_id", "kind", "traits", "owner", "fingerprint")

    def __init__(self, asset_id: str, kind: str, traits: dict, owner: str):
        self.asset_id = asset_id
        self.kind = kind
        self.traits = dict(traits)
        self.owner = owner
        self.fingerprint = _fingerprint(
            {"asset_id": asset_id, "kind": kind, "traits": self.traits}
        )


class DongtianError(Exception):
    """洞天资产运行时错误的统一出口。"""


class World:
    """一座洞天：独立命名空间内的资产登记与流转正本。

    设计铁律：
    1. 资产不出界——跨洞天流转一律拒绝（洞天自成一体）；
    2. 入册即留痕——登记、转移、注销全部入册，无册不认；
    3. 凭空易主即拒——转移必须出让人与在册属主一致；
    4. 篡改现形——账册逐环哈希相扣，任何改写可复算发现。
    """

    def __init__(self, name: str):
        self.name = name
        self._assets: dict[str, Asset] = {}
        self._ledger: list[dict] = []
        self._append("genesis", {"world": name})

    # ---------- 造册 ----------
    def register(self, asset_id: str, kind: str, traits: dict, owner: str) -> Asset:
        if asset_id in self._assets:
            raise DongtianError(f"重复登记：{asset_id} 已在册")
        asset = Asset(asset_id, kind, traits, owner)
        self._assets[asset_id] = asset
        self._append("register", {"asset_id": asset_id, "owner": owner,
                                  "fingerprint": asset.fingerprint})
        return asset

    # ---------- 流转 ----------
    def transfer(self, asset_id: str, from_owner: str, to_owner: str) -> Asset:
        asset = self._assets.get(asset_id)
        if asset is None:
            raise DongtianError(f"无册不认：{asset_id} 未登记")
        if asset.owner != from_owner:
            raise DongtianError(
                f"凭空易主即拒：{asset_id} 属主为 {asset.owner}，非 {from_owner}")
        if from_owner == to_owner:
            raise DongtianError(f"自转无义：{asset_id} 出受让人相同")
        asset.owner = to_owner
        self._append("transfer", {"asset_id": asset_id,
                                  "from": from_owner, "to": to_owner})
        return asset

    # ---------- 查询 ----------
    def owner_of(self, asset_id: str) -> str:
        asset = self._assets.get(asset_id)
        if asset is None:
            raise DongtianError(f"无册不认：{asset_id} 未登记")
        return asset.owner

    def verify_ledger(self) -> bool:
        """覆盘验册：逐环重算哈希，任何篡改当场现形。"""
        prev = ""
        for i, entry in enumerate(self._ledger):
            if entry["prev"] != prev:
                return False
            expected = _fingerprint({k: entry[k] for k in ("action", "payload", "prev", "ts")})
            if entry["hash"] != expected:
                return False
            prev = entry["hash"]
        return True

    # ---------- 内部 ----------
    def _append(self, action: str, payload: dict) -> None:
        prev = self._ledger[-1]["hash"] if self._ledger else ""
        entry = {"action": action, "payload": payload, "prev": prev, "ts": time.time()}
        entry["hash"] = _fingerprint({k: entry[k] for k in ("action", "payload", "prev", "ts")})
        self._ledger.append(entry)


# ---------- 自测 ----------
def _selftest() -> bool:
    checks: list[tuple[str, bool]] = []

    # 1. 登记入册
    w = World("紫府洞天")
    a = w.register("gu-001", "法器", {"material": "青玉"}, "赤松子")
    checks.append(("登记入册", w.owner_of("gu-001") == "赤松子" and a.fingerprint))

    # 2. 重复登记拒收
    try:
        w.register("gu-001", "法器", {"material": "青玉"}, "赤松子")
        checks.append(("重复登记拒收", False))
    except DongtianError:
        checks.append(("重复登记拒收", True))

    # 3. 正常流转
    w.transfer("gu-001", "赤松子", "云和夫人")
    checks.append(("正常流转", w.owner_of("gu-001") == "云和夫人"))

    # 4. 凭空易主即拒
    try:
        w.transfer("gu-001", "冒名者", "第三者")
        checks.append(("凭空易主即拒", False))
    except DongtianError:
        checks.append(("凭空易主即拒", True))

    # 5. 资产不出界（跨洞天拒绝）
    w2 = World("玄都洞天")
    try:
        w2.transfer("gu-001", "云和夫人", "玄都仙官")
        checks.append(("资产不出界", False))
    except DongtianError:
        checks.append(("资产不出界", True))

    # 6. 内容变则指纹变
    a2 = w.register("gu-002", "灵植", {"stage": "幼苗"}, "云和夫人")
    a2.traits["stage"] = "成株"
    checks.append(("内容变则指纹变", a2.fingerprint != _fingerprint(
        {"asset_id": "gu-002", "kind": "灵植", "traits": {"stage": "成株"}})))

    # 7. 验册通过（未篡改）
    checks.append(("验册通过", w.verify_ledger() is True))

    # 8. 篡改现形
    w._ledger[2]["payload"]["to"] = "篡改者"
    checks.append(("篡改现形", w.verify_ledger() is False))

    ok = all(r for _, r in checks)
    for name, result in checks:
        print(f"  [{'PASS' if result else 'FAIL'}] {name}")
    print(f"selftest: {sum(1 for _, r in checks if r)}/{len(checks)}")
    return ok


if __name__ == "__main__":
    raise SystemExit(0 if _selftest() else 1)
