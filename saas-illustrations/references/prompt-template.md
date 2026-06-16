# 生图提示词模板

每张图单独生成，不要多图拼版。

```text
Create one standalone 16:9 horizontal SaaS-style Chinese explainer illustration.

Visual style:
Pure white background, lots of white space, thin black line-art human character, clean modern SaaS editorial illustration, minimal facial features, professional and friendly, not cute. Use vivid cobalt blue as the only main accent color. Use very pale blue only for background symbolic shapes such as grid, city skyline, document outline, dashboard outline, path line, or question marks. No gradients, no shadows, no texture, no realistic UI screenshots, no dense PPT infographic, no complex architecture diagram, no mascot poster, no children's cartoon.

Theme:
{配图主题}

Core idea:
{这张图表达的一个核心判断}

Article context:
{对应段落或文章结构}

Composition pattern:
{诊断镜头 / 蓝色机器 / 三层台阶 / 对比切面 / 路径与落点 / 目标反馈环 / 大物件隐喻}

Composition:
{具体画面：人物在哪里，正在做什么，蓝色主物件是什么，输入/输出或前后关系如何呈现}

Chinese labels:
{短标签1} / {短标签2} / {短标签3} / {可选短标签4}

Constraints:
One image explains only one core idea. Use one dominant blue object or blue path. The human character must perform the key conceptual action, not merely stand beside the diagram. Keep labels short and readable. Keep the main subject around 45%-65% of the canvas. Do not include long paragraphs, tables, dense cards, UI screenshots, complex node graphs, or multiple unrelated scenes. Make it feel like a polished SaaS onboarding or consulting-report illustration for a Chinese knowledge article.
```

## 常用改图提示

收敛杂乱页面：

```text
Regenerate this idea as a cleaner SaaS explainer illustration. Replace dense cards and table-like content with one human action and one dominant cobalt-blue metaphor object. Keep only 3-5 short Chinese labels. Preserve the core argument, but simplify the composition.
```

减少 PPT 感：

```text
Make it less like a PPT infographic and more like a modern SaaS editorial illustration. Remove dense boxes, grid tables, and excessive arrows. Use a person interacting with one blue object to explain the idea.
```

## 图表型提示词模板

用于排期、矩阵、对比、环形、路线图等结构化内容。

```text
Create one standalone 16:9 horizontal SaaS-style Chinese chart explainer.

Visual style:
Pure white background, focused central composition, rounded lightweight chart container, thin black line details, cobalt blue as the main accent, pale blue for background grid and secondary guides, optional muted cyan/orange/purple/green only for grouped categories. Modern SaaS flat vector motion illustration mixed with a clean consulting-report chart. Not a dense PPT template, not Excel, no heavy shadows, no 3D, no complex gradients.

Chart type:
{甘特图 / 顺序流程 / 时间轴 / 四象限 / 对比图 / 列表卡片 / 环形闭环 / 阶梯图 / 路线图 / 雷达图}

Theme:
{主题}

Core idea:
{核心判断}

Data / structure:
{节点、阶段、时间、分类或对比关系}

SaaS character integration:
Add one small-to-medium black-line SaaS vector human character performing a relevant action: checking, tagging, dragging a pin, pushing a progress bar, arranging cards, or marking the current stage. The character has modern motion-illustration proportions, clean long limbs, minimal face, a little cobalt-blue clothing or object accent. The character supports the chart and must not block readability.

Chinese labels:
{短标签列表}

Constraints:
Keep all labels short and readable. Use a clear hierarchy. Do not include long paragraphs. Do not overload the chart with too many nodes. Preserve the accuracy of time ranges or category relationships. Avoid scattered composition: cluster the main chart into one strong visual block, with intentional blank space around it.
```
