# Experience Prompts

> 记录我在不同领域踩过的坑、真实解决方法，以及由此沉淀出的可分享 AI Agent 提示词。  
> **极简规范**：每个专题只放 2 个文件——`README.md`（真实情况与解决方法）+ `prompt.md`（可直接分享的提示词）。

---

## 专题索引

| 专题 | 领域标签 | 内容简介 | 文件 |
| :--- | :--- | :--- | :--- |
| **Windows、双场景显示与高刷鼠标全链路优化** | `Windows` `硬件` `显卡` `显示配置` `高刷鼠标` `FPS 灵敏度` | 一次完整的 Windows 11 + 混合大小核 + 中端 A 卡 + 双显示器（240Hz 竞技 / 4K 单机）+ 无线高刷鼠标与 CS2 灵敏度调校排障实录与 Agent 提示词 | [实际情况与解法](topics/windows-gaming-display-optimizer/README.md) · [可分享提示词](topics/windows-gaming-display-optimizer/prompt.md) |

---

## 目录结构

```text
experience-prompts/
├── README.md                                 # 总索引
└── topics/
    └── <topic-name>/                         # 按专题独立存放（任意领域）
        ├── README.md                         # 本次遇到的实际情况与解决方法
        └── prompt.md                         # 可直接分享给他人使用的 Agent 提示词
```
