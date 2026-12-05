# Experience Prompts

> 一个**基于真实踩坑与实战复盘**沉淀而成的个人 AI Agent 提示词库。  
> 不收录空泛的“万能模板”，每一套提示词都来自真实的排障、调优或项目实践，目标是让 AI Agent 提前避开隐藏盲区，**考虑更全、执行更稳、结果可验证**。

---

## 目录索引

| 专题 | 领域标签 | 核心用途 | 入口 |
| :--- | :--- | :--- | :--- |
| **Windows 与双场景游戏显示优化** | `Windows` `硬件` `显卡` `显示配置` `游戏` | 让 Agent 全面体检系统/BIOS/网卡/显卡驱动，并安全、可回滚地分场景配置高刷竞技 FPS 与 4K 高画质单机 | [进入专题](topics/windows-gaming-display-optimizer/README.md) · [完整 Agent 提示词](topics/windows-gaming-display-optimizer/full-agent-prompt.md) · [踩坑手册](topics/windows-gaming-display-optimizer/pitfalls-and-lessons.md) |

*(持续补充中：后续将陆续收录开发工程、系统运维、效率工具、数据分析等不同领域的实战经验提示词。)*

---

## 仓库结构

```text
experience-prompts/
├── README.md                                  # 仓库总索引与维护规范
├── _template/                                 # 新增专题的标准模板（复制即用）
│   └── README.md
├── topics/                                    # 所有实战提示词专题（按领域独立目录存放）
│   └── windows-gaming-display-optimizer/      # 示例专题：Windows 与双场景游戏显示优化
│       ├── README.md                          # 专题说明与快速上手
│       ├── full-agent-prompt.md               # 完整版 Agent 提示词（带工具/终端/GUI 能力）
│       ├── quick-chat-prompt.md               # 精简对话版提示词（纯网页对话大模型）
│       └── pitfalls-and-lessons.md            # 实战踩坑与排障经验库
└── LICENSE                                    # MIT License
```

---

## 本仓库的提示词编写原则

1. **来自真实实践**：每一条约束、检查项和反例都源于真实踩过的坑，拒绝拍脑袋拼凑。
2. **先观察后行动**：强调让 Agent 先做只读检查、摸清上下文，再给出分级方案由人确认。
3. **可回滚与可验证**：涉及本机修改、线上配置或代码重构时，强制要求备份/回滚机制与变更后实测复核。
4. **严格脱敏**：所有提示词与案例均剔除个人路径、隐私标识、密钥、账号 ID 与公司内部信息。

---

## 如何新增一个专题

1. 复制 `_template/` 到 `topics/<你的专题英文名>/`（例如 `topics/docker-prod-troubleshooting/`）；
2. 按需编写该专题下的 `README.md`、`full-agent-prompt.md`（或 `prompt.md`）与 `pitfalls-and-lessons.md`；
3. 在本根 `README.md` 的「目录索引」表中追加一行即可。
