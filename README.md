# 硬表面建模 · Blender × Codex

这套中文 Codex 技能适用于 Blender 工业硬表面建模。从参考图校准比例、拆分结构，到排查装配干涉、检查倒角高光、分区制作磨损，都可以单独使用。也可以按同一套流程规划白模、布线、爆炸回装和材质解析短片。

**[下载硬表面建模 ZIP](https://github.com/pxxmr888-create/blender-hard-surface-skill/raw/refs/heads/main/blender-hard-surface-skill.zip)** · 约 29 KB · 含中文说明和 5 个 Blender Python 脚本

## 安装

1. 点击上方的下载链接，保存 `blender-hard-surface-skill.zip`。
2. 解压并查看脚本。确认内容可信后，将整个 `blender-mechanical-assembly` 文件夹放入个人技能目录。已有同名文件夹时，先备份原版本。
3. 在 Codex 中打开一个新对话，输入下方示例。运行辅助脚本需要本机安装 Blender，建议使用 Blender 4.x。

| 系统 | 安装后主文件的位置 |
| --- | --- |
| Windows | `%USERPROFILE%\.agents\skills\blender-mechanical-assembly\SKILL.md` |
| macOS / Linux | `~/.agents/skills/blender-mechanical-assembly/SKILL.md` |

## 从一个小区域开始

把下面任意一条发给 Codex，并指定工程副本或参考图。

> 用 `$blender-mechanical-assembly` 检查这个工程的平滑、倒角和穿插。先给出可疑零件和复查角度，保持原文件不变。

> 只在外壳选一小块试做轻微掉漆。让容易碰到的凸角出现断续磨损，受保护的内件保持干净。用同一机位给我远景和近景对比。

> 用当前视口规划一镜到底的制作解析，依次展示局部成形、真实布线、整机白模、爆炸回装和材质。先拍屏预览。

## 包内工具

| 脚本 | 用途 |
| --- | --- |
| `check_assembly.py` | 筛查相交、包埋和刚性运动干涉 |
| `check_surface.py` | 检查平滑、法线和 UV，比较两个版本 |
| `contact_mask.py` | 估算外物可接触范围，生成磨损初始遮罩 |
| `fixed_view.py` | 固定视口截图或拍屏 |
| `three_views.py` | 输出同尺度正交三视图 |

具体运行方式、限制和可选视口预设见包内 `references/tools.md`。建议先在工程副本上运行。相交候选需要结合装配关系复核，快速运动还需检查帧间姿态。

包内不含模型、贴图、音乐或视频素材。

**ZIP 的 SHA-256** `fbadd66a7618033981390860cc1595d0b7357117051812b0ae49d4ec0332f16b`
