# WishCircuit

**说一句愿望，长一条电路。**

> 🚧 **Work in progress — 项目刚开坑，占位中，暂不能使用。**
> 2026-12-26 建仓，后续会持续迭代。欢迎 Star / Watch 关注进展。

WishCircuit 是一个面向硬件开发的开源 Agent Skill：把一句自然语言的硬件愿望，拆成结构化愿望卡，再通过经过验证的电路模块库，生成**可编辑的嘉立创EDA专业版（EasyEDA Pro）原理图工程、BOM 和 ERC 报告**。需求变更时，在原工程上做**增量改版**，保留已锁定的设计约束，并重新校验。

## What it will do (planned)

```text
一句话愿望
  → 愿望卡（电源 / 功能 / 接口 / 板框 / 成本上限 / 锁定项）
  → 已验证电路模块库（block library）
  → 确定性生成脚本
  → 可编辑 .eprj3 原理图 + BOM + ERC / DFM 检查报告
  → 追加需求 → 增量改版 → 锁定约束不变 → 复验
```

当前范围聚焦在**原理图级许愿**；PCB 侧只做器件布局与连接性检查，不承诺全自动布线。

## Status

- [x] 仓库初始化 + 占位 Skill
- [x] 放入官方 EasyEDA CLI Skill（`skills/easyeda-cli/`）
- [ ] 愿望卡 schema
- [ ] 第一批验证过的电路 block
- [ ] 第一个端到端案例：555 呼吸灯
- [ ] 增量改版 demo
- [ ] 3 个可运行测试案例 + 完整 README / 验收表

## Repository layout

```text
wishcircuit/
├─ README.md
├─ LICENSE
├─ skills/
│  ├─ wishcircuit/
│  │  └─ SKILL.md          # WishCircuit 占位 Skill（规划中）
│  └─ easyeda-cli/         # 官方 EasyEDA CLI Skill（第三方，Apache-2.0）
└─ docs/                   # 后续：愿望卡规范、案例、开发日志
```

## Third-party

`skills/easyeda-cli/` 是 [easyeda/easyeda-cli-skill](https://github.com/easyeda/easyeda-cli-skill) 的官方精简拷贝，保留其 `LICENSE`（Apache-2.0）与原始文件，用于在不重新造轮子的前提下驱动嘉立创EDA专业版桌面客户端。WishCircuit 自身不隶属于嘉立创EDA / EasyEDA。

## Author

Made by [Leo-Chengwu](https://github.com/Leo-Chengwu) · 2026

## License

MIT — see [LICENSE](LICENSE). Third-party licenses remain with their original authors.

---

#嘉立创EDA AI生态热身赛
