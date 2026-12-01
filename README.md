# Hand-painted Poster Skill

一个用于设计、生成、修改和审查手绘海报的中文 Codex Skill。适合季节风景、绘本小景和带短标题的插画，也支持用同一构图制作半手绘、半照片质感的海报，或上半保留照片、下半绘制同主题纸面小景。

## 安装

将 `SKILL.md` 放入个人技能目录 `~/.codex/skills/hand-painted-poster/`。也可放入项目的 `.agents/skills/hand-painted-poster/`。如果已有同名技能，可先备份现有文件，再替换。

## 调用

- `$hand-painted-poster 生成一张 3:4 秋日海报，标题为「山里的秋天」，四周留暖白纸边。`
- `$hand-painted-poster 以这张图为底稿，标题缩小一点，上下留白也少一点。`
- `$hand-painted-poster 把插画右半改成照片质感，在中线对齐屋檐和地面。`

- `$hand-painted-poster 用这张照片做上下对照海报，下面画成小幅水彩，标题写「院子里的光」。`

照片对照模式支持水彩小景与丙烯感平涂两种画法。默认 3:4 竖版，上下等高，每张源照片单独交付。

生成和编辑成图需要当前会话有图像工具。设计方案和审图规则见 [SKILL.md](SKILL.md)。

## 许可

[MIT](LICENSE)
