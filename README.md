# 硬表面建模 · Blender × Codex

一套用于 Blender 的中文硬表面建模技能。适合拿着一张主设定和几张辅助图，从简模做到一体外壳、可动装配和材质，也能单独检查轮廓、穿插、倒角与平滑，或制作白模、布线和爆炸回装展示。

**[下载硬表面建模 ZIP](https://github.com/pxxmr888-create/blender-hard-surface-skill/raw/refs/heads/main/blender-hard-surface-skill.zip)** · 约 40 KiB · 中文指南、5 个 Blender 脚本和 1 个离线对照网页工具

## 从设定图到成品

1. **定主图和透视。** 主图决定造型，辅图补盲区。通常从 35 mm 透视起步，明显半身和全身分别从 50 mm、80 mm 起步。有现成机位时优先沿用。
2. **画两层轮廓。** 先对整件剪影，再核每个大件的边界、直段、弧顶、轴心和遮挡。有姿势的参考保留伸直建模版与同姿势对照版，共用一套几何。
3. **从大到小搭简模。** 先辨认连续壳体与活动关节。一体凸台从壳体截面做出。决定剪影的大圆弧早做，等各级轮廓通过再卡线、倒角，最后补小螺丝和刻线。
4. **同一件也要分软硬。** 翻边保留大圆弧，台阶收成窄亮边，槽口留清晰转折。用同一光线看全图和近景，再查两种姿势的装配间隙。
5. **先看完整图，再看局部。** 把主设定、当前版和可选的上一版放到同一个离线网页里，滑动对照、半透明叠加、同步放大，还可加载手绘的内外轮廓。

## 安装

1. 点击上方的下载链接，保存 `blender-hard-surface-skill.zip`。
2. 解压并查看脚本。确认内容可信后，将整个 `blender-mechanical-assembly` 文件夹放入个人技能目录。已有同名文件夹时，先备份原版本。
3. 在 Codex 中打开一个新对话，输入下方示例。建模和拍屏建议使用 Blender 4.x。离线对照工具单独使用 Python 3.10 或更高版本，无需安装第三方包。

| 系统 | 安装后主文件的位置 |
| --- | --- |
| Windows | `%USERPROFILE%\.agents\skills\blender-mechanical-assembly\SKILL.md` |
| macOS / Linux | `~/.agents/skills/blender-mechanical-assembly/SKILL.md` |

## 可以直接这样说

把下面任意一条发给 Codex，并指定工程副本或参考图。

> 用 `$blender-mechanical-assembly` 按左侧斜前主图搭简模，右图补厚度。先给完整主视图和内外轮廓对比网页，暂时不做刻线与小螺丝。

> 壳顶的圆弧保留，下面两级台阶太软。只收紧台阶和槽口，给我同一机位的修改前后整图和近景。

> 用 `$blender-mechanical-assembly` 检查这个工程的平滑、倒角和穿插。先给出可疑零件和复查角度，保持原文件不变。

> 只在外壳选一小块试做轻微掉漆。让容易碰到的凸角出现断续磨损，受保护的内件保持干净。用同一机位给我远景和近景对比。

> 用当前视口规划一镜到底的制作解析，依次展示局部成形、真实布线、整机白模、爆炸回装和材质。先拍屏预览。

## 包内工具

| 脚本 | 用途 |
| --- | --- |
| `check_assembly.py` | 筛查相交、包埋和刚性运动干涉 |
| `check_surface.py` | 检查平滑、法线和 UV，比较两个版本 |
| `contact_mask.py` | 估算外物可接触范围，生成磨损初始遮罩 |
| `fixed_view.py` | 锁定工程中的透视相机或指定焦距拍屏 |
| `three_views.py` | 按需输出同尺度正交三视图 |
| `compare_views.py` | 将已对齐的图片和可选线稿打包成单文件 HTML |

在解压后的 `blender-mechanical-assembly` 目录中，用两张已对齐的图片生成网页。第三张图可用 `--previous before.png` 加入。

```sh
python scripts/compare_views.py compare.html --reference reference.png --model current.png
```

新版 `fixed_view.py` 用 `--scene-camera` 沿用工程的透视构图。自建机位默认使用 35 mm 透视。沿用旧命令拍正交图时请加 `--ortho`。

相机和轮廓核对见 `references/matching.md`，倒角分区和表面诊断见 `references/surface.md`。具体运行方式、限制和可选视口预设见包内 `references/tools.md`。建议先在工程副本上运行。相交候选需要结合装配关系复核，快速运动还需检查帧间姿态。

包内不含模型、贴图、音乐或视频素材。

**ZIP 的 SHA-256** `34c8bd849ca5b3531d52e2b571f223dd06a3fee50fc78139ee11d4e5959403b4`
