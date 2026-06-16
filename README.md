# saas-illustrations.skill

一个用于 Codex 的 SaaS 风格中文解释配图 Skill。

它把中文长文、课程文案、岗位指南、方法论文章里的判断、流程、对比、诊断和行动路径，转成 16:9 横版配图。默认视觉语言是：

- SaaS 扁平矢量 / Motion 插画感
- 白底圆角图表卡片
- 钴蓝主色，少量青绿、橙、紫、草绿辅助
- 轻量图表结构：顺序图、对比图、四象限、阶梯图、环形图、路线图、甘特图
- 线描人物只做关键动作：拖拽、标记、推动、检查、整理、连接

核心方法是：先抽文章结构，再选择图表形态，最后加入人物动作。

## Preview

| Diagnostic | Business Accounts |
|---|---|
| ![Diagnostic](examples/images/revised-01-diagnostic-chart.png) | ![Business accounts](examples/images/revised-02-business-accounts-chart.png) |

| Layer Map | Job Radar |
|---|---|
| ![Layer map](examples/images/revised-03-layer-stair-chart.png) | ![Job radar](examples/images/revised-04-job-radar-chart.png) |

| Quadrant | Portfolio Conversion |
|---|---|
| ![Quadrant diagnosis](examples/images/revised-05-quadrant-diagnosis-chart.png) | ![Portfolio conversion](examples/images/revised-06-portfolio-conversion-chart.png) |

| Gantt | Roadmap |
|---|---|
| ![Gantt](examples/images/revised-07-gantt-chart.png) | ![Roadmap](examples/images/revised-08-roadmap-judgement-chart.png) |

## Install

Clone this repository:

```bash
git clone https://github.com/helloianneo/saas-illustrations.skill.git
cd saas-illustrations.skill
```

Copy the skill folder into your Codex skills directory:

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R ./saas-illustrations "${CODEX_HOME:-$HOME/.codex}/skills/"
```

On Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.codex\skills"
Copy-Item -Recurse -Force .\saas-illustrations "$env:USERPROFILE\.codex\skills\"
```

Restart Codex after installation.

## Usage

```text
Use $saas-illustrations 为这篇中文文章规划并生成 16:9 SaaS 风格解释配图。
```

You can also ask for planning only:

```text
Use $saas-illustrations 先不要生成图片，请分析这篇文章适合配哪些图，输出 shot list。
```

## What It Produces

- 文章结构提炼
- 4-10 张正文配图 shot list
- 单张 16:9 SaaS 图表解释配图
- 甘特图、路线图、四象限、对比图、阶梯图、雷达图等图表型输出

## Design Rules

This skill avoids loose decorative illustration. It prefers a compact chart-card composition:

1. Use one central chart structure.
2. Keep labels short and readable.
3. Add one human action near the key point.
4. Use cobalt blue as the visual anchor.
5. Preserve intentional whitespace around the main block.

## Example Article Test

See [docs/article-shotlist-example.md](docs/article-shotlist-example.md) for a sample shot list generated from an AIGC career guide article.

## License

MIT
