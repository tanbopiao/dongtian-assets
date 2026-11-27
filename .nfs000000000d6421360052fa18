"""洞天资产回归测试：跨洞天、批量登记、流转链与账册完整性。"""

import sys

from dongtian_assets import Asset, DongtianError, World, _fingerprint


def test_register_and_transfer_chain():
    """回归1：登记→多手流转→属主链完整。"""
    w = World("蓬莱洞天")
    w.register("jian-001", "飞剑", {"rank": "下品"}, "铸剑师")
    chain = ["铸剑师", "掌门", "首徒", "外门执事"]
    for src, dst in zip(chain, chain[1:]):
        w.transfer("jian-001", src, dst)
    assert w.owner_of("jian-001") == "外门执事", "流转链末端属主不符"


def test_batch_registry_unique():
    """回归2：批量登记百件，指纹互不相同。"""
    w = World("方寸洞天")
    fps = set()
    for i in range(100):
        a = w.register(f"asset-{i:03d}", "陈设", {"slot": i}, "洞主")
        fps.add(a.fingerprint)
    assert len(fps) == 100, "指纹出现碰撞，登记造册不可靠"


def test_fingerprint_deterministic():
    """回归3：同内容同指纹，与键序无关。"""
    f1 = _fingerprint({"a": 1, "b": 2})
    f2 = _fingerprint({"b": 2, "a": 1})
    assert f1 == f2, "指纹应与键序无关"


def test_ledger_tamper_any_position():
    """回归4：篡改账册任意一环都能现形。"""
    for pos in (0, 2, 4):
        w = World("兜率洞天")
        for i in range(5):
            w.register(f"x-{i}", "杂物", {"n": i}, "洞主")
        w._ledger[pos]["payload"] = {"tampered": True}
        assert w.verify_ledger() is False, f"第 {pos} 环篡改未现形"


def test_transfer_requires_registered_owner():
    """回归5：未登记资产、错误属主、自转全部拒绝。"""
    w = World("水帘洞天")
    w.register("pan-001", "石盘", {"weight": 9}, "美猴王")
    for fn in (
        lambda: w.transfer("ghost", "a", "b"),          # 未登记
        lambda: w.transfer("pan-001", "六耳", "c"),      # 错误属主
        lambda: w.transfer("pan-001", "美猴王", "美猴王"),  # 自转
    ):
        try:
            fn()
            raise AssertionError("应拒绝的操作未被拒绝")
        except DongtianError:
            pass


if __name__ == "__main__":
    tests = [test_register_and_transfer_chain, test_batch_registry_unique,
             test_fingerprint_deterministic, test_ledger_tamper_any_position,
             test_transfer_requires_registered_owner]
    failed = 0
    for t in tests:
        try:
            t()
            print(f"  [PASS] {t.__name__}")
        except AssertionError as e:
            failed += 1
            print(f"  [FAIL] {t.__name__}: {e}")
    print(f"regression: {len(tests) - failed}/{len(tests)}")
    sys.exit(1 if failed else 0)
