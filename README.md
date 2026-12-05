# Gaming PC & Display Optimizer Prompt

> 一套经过真实 Windows 11 + 双场景（高刷竞技 FPS + 4K UE5 动作单机）调校与排障实战打磨的 **AI Agent 提示词项目**。  
> 旨在让你的 AI Agent 像资深硬件与系统工程师一样：**先全面体检、再分级确认、全程可回滚、精准避坑、实机复核**。

---

## 为什么需要这个提示词？

市面上大量“Windows 游戏优化教程”或泛泛的 AI 回复，往往存在以下致命问题：
- **盲目套模板**：不区分“240Hz 竞技 FPS（低延迟优先）”和“4K 动作单机（画质 + 弹反跟手优先）”，一套参数毁掉两种体验；
- **只改表面不查底层**：忽略了 BIOS 的 Resizable BAR、JEDEC 松时序 vs XMP 紧时序、2.5G 网卡降速跑百兆、VBS 后台损耗、Steam 启动项 `-high` 在大小核上的负优化等真正的大头；
- **容易把系统改炸**：不备份直接删服务、在现有 NVMe 系统下误导用户开 Intel RST 导致蓝屏、硬改显卡驱动底层配置导致假生效、盲目欠压导致掉驱动代码 22。

本项目将一整套**真实踩坑并实机验证闭环**的方法论，提炼为可直接喂给 AI Agent 的结构化系统提示词。

---

## 项目结构

```text
gaming-pc-optimizer-prompt/
├── README.md                        # 项目说明与快速上手
├── prompts/
│   ├── full-agent-prompt.md         # 【推荐】完整版 AI Agent 提示词（适用于具备终端/文件/GUI 能力的 Agent）
│   └── quick-chat-prompt.md         # 精简对话版提示词（适用于纯网页聊天式大模型）
├── docs/
│   └── pitfalls-and-lessons.md      # 12 个真实硬件/驱动/显示/游戏排障避坑实战总结
└── LICENSE                          # MIT License
```

---

## 核心覆盖能力

| 模块 | 核心关注点 |
| :--- | :--- |
| **1. 只读深度体检** | CPU 架构/步进、内存双通道与真实 XMP 时序、`cfgmgr32` 真测 ReBAR/SAM、显示器 EDID 读取 VRR 范围、网卡协商速率、VBS/休眠/页面文件/后台服务 |
| **2. 安全与可回滚** | 严守白名单（杀毒/声卡/耳机/手柄/反作弊/常用工具）、执行前强制创建系统还原点 + JSON 备份 + 一键回滚脚本 |
| **3. 竞技游戏调校** | 高刷低延迟（CS2 / Valorant / PUBG / 永劫等）：原生 Anti-Lag 2 / Reflex 防叠加、阴影/对比度刚需保留、粒子/AO/MSAA 精准减负、排查 `-high` 等过时启动项 |
| **4. 单机大作调校** | 4K/2K 高画质单机（UE5 / 动作类）：大显存吃满贴图材质、精准压低 GI/阴影/反射/动态模糊、FSR/DLSS + 驱动 RIS 锐化黄金搭配、帧生成延迟取舍 |
| **5. 显示与切屏稳态** | 独占全屏 vs Win11 无边框全屏（窗口化游戏优化）、MPO（`OverlayTestMode=5`）的作用/副作用与控制变量、4:3 拉伸去黑边、FreeSync/OSD/MPRT 互斥排障 |
| **6. 显卡与 BIOS 避坑** | 驱动控制面板版本错位修复、MSI 1618 冲突排障、欠压稳定性红线、掉驱动代码 22/31 无损急救（不盲目重装）、严防 BIOS 误开 Intel RST 蓝屏 |

---

## 快速使用

### 方式一：给具备本机操作能力的 AI Agent（推荐）
适用于 **Antigravity、Claude Code、Codex、Cursor** 等可运行命令行或操作 GUI 的 Agent：
1. 复制 [prompts/full-agent-prompt.md](prompts/full-agent-prompt.md) 的全部内容；
2. 填写文末的「我的需求与场景模板」（告诉 Agent 你常玩的竞技游戏、单机游戏、显示器分辨率/刷新率）；
3. 直接发送，Agent 会先进行**只读全机体检**，给出分级清单由你勾选确认，再安全执行并附带一键回滚脚本。

### 方式二：给普通网页版 AI 对话
适用于网页版 ChatGPT / Gemini / Claude：
1. 复制 [prompts/quick-chat-prompt.md](prompts/quick-chat-prompt.md)；
2. 填入你的硬件配置与常玩游戏列表发送，即可获得避免常见坑点的定制调校方案。

---

## 免责声明

系统服务、注册表、BIOS 及显卡调频涉及软硬件环境差异。本提示词内置了“先只读诊断、分级确认、自动备份与回滚”的安全约束，但在执行管理员操作或 BIOS 修改前，仍建议核对每一项与你个人日常软件的依赖关系。
