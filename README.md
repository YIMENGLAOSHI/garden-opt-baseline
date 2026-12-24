# K1 优化/RL 主张的预算对齐对照协议 · 千界花园（K 系）


> [!NOTE]
> **📌 仓库状态** · 🟢 活跃 · `Python` · 最近推送 2026-12-25 · 提交历史见 [commits](https://github.com/YIMENGLAOSHI/garden-opt-baseline/commits/main) · **千界花园 K1 系**
> 🏠 [账户主页](https://github.com/YIMENGLAOSHI) ｜ 🗂 [全目录 garden-index](https://github.com/YIMENGLAOSHI/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/YIMENGLAOSHI/garden-registry)

任何「我们的优化方法找到了更好的 X」主张必须附**同评估预算**的随机搜索/随机策略对照；预算口径预注册写定，收益报告为相对随机基线的增量。

## 仓库档案

| 项 | 值 |
|---|---|
| 一句话定位 | 优化/RL 主张的预算对齐对照协议 |
| 所属体系 | 千界花园 K1 系 |
| 主语言 | Python |
| 提交 / 最近推送 | 29 次提交 / 2026-12-10 |
| 当前状态 | 🟢 活跃 |
| 根目录内容 | `LICENSE` `NOTICE.md` `docs/` `ledger/` `patents/` `templates/` `tools/` |

> 本仓公开的是**方法、模板与可核对记录**，不是既成结论。判定与数字以带锚点的 `docs/` / `ledger/` 记录为准；未经外部复核的主张一律默认 **Suspended**，编译或自检通过不等于语义正确。

## 目录说明

| 目录 | 用途 |
|---|---|
| `tools/` | `random_search.py`：同预算随机搜索对照曲线生成器 |
| `docs/` | 判据协议 v1、立项说明书、数据纪律、复用矩阵 |
| `templates/` | 预注册模板、阶段门评审表 |
| `ledger/` | 追加式台账：每条判定的五态结论与原始文件哈希，只追加不改写 |
| `patents/` | 专利判定说明（不立/模板/草案） |

## 复现命令

```bash
# 自测（与 CI 一致）
python3 tools/random_search.py --selftest

# 生成 50 个同预算随机候选点（同种子可复现）
python3 tools/random_search.py --space '{"x":[0,1],"y":[0,1]}' --budget 50 --seed 7
```

未在本机验证：无。

## 🔗 关联项目

| 项目 | 关系 |
|---|---|
| [garden-sim2real](https://github.com/YIMENGLAOSHI/garden-sim2real) | 差距量化下游 |
| [garden-memristor](https://github.com/YIMENGLAOSHI/garden-memristor) | RL 主张对象 |

**完整目录**：[garden-index](https://github.com/YIMENGLAOSHI/garden-index)
