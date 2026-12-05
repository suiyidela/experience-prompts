# Windows 游戏主机与双场景显示配置优化

> 本专题沉淀自一次完整的 **Windows 11 + 混合大小核 CPU + 中端 AMD 显卡 + 双显示器（1080p 240Hz 竞技 / 4K 动作单机）** 系统优化、驱动排障与画面调校实战。  
> 目标是让 AI Agent 像资深硬件与系统工程师一样：**先全面只读体检、再分级确认、全程可回滚、双场景精准分流、实机二次验收**。

---

## 文件清单

- **[full-agent-prompt.md](full-agent-prompt.md)**（推荐）：完整版 AI Agent 提示词，适用于 Antigravity、Claude Code、Codex、Cursor 等具备命令行/文件/GUI 能力的 Agent。
- **[quick-chat-prompt.md](quick-chat-prompt.md)**：精简对话版提示词，适用于网页版 ChatGPT / Gemini / Claude 等纯对话模型。
- **[pitfalls-and-lessons.md](pitfalls-and-lessons.md)**：12 条真实踩坑与排障避险实战总结（ReBAR 检测盲区、JEDEC vs XMP 时序、Intel RST 蓝屏红线、FreeSync OSD/MPRT 互斥、AMD 最小版在线更新损坏、`-high` 启动项与 MPO 切屏卡死等）。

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

1. 打开 [full-agent-prompt.md](full-agent-prompt.md)（或网页对话用 [quick-chat-prompt.md](quick-chat-prompt.md)）复制全部内容；
2. 填写文末「我的本机场景」模板中的游戏与显示器信息；
3. 发送给 Agent，等它完成第一阶段只读体检后，按分级清单勾选确认即可安全执行。
