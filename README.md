# view-to-render

- 学生：裴恩泽
- 学号：1250026786

## Purpose
依据建筑视图底图制作材质与光照表达图，记录锁定对象、允许的设计变化、人物规则和可核验结果。不适用于自由概念创作或未获用户要求的几何改造。

## Requirements
本次在 Codex 桌面环境整理项目；用户通过 Gemini 桌面应用生成日夜效果图；macOS `sips` 将日景 JPEG 编码源文件转换为真实 PNG。Rhino 8 用于导出 AXO/平行投影视图底图，本会话未能稳定读取 Rhino 窗口。未使用或记录 API Key。

## Skill Location
`.agents/skills/view-to-render/SKILL.md`

## Inputs and Outputs
- 输入底图：`examples/input/source-axo.png`，PNG，2800 × 1867，Rhino 平行投影视图。
- T1 日景：`examples/output/run-01-day.png`，PNG，1408 × 768。
- T2 夜景：`examples/output/run-02-night.png`，PNG，512 × 279。用户确认接受当前清晰度。
- `run-01.jpeg`、`run-02.jpeg` 是早期 JPEG 文件证据，不作为 PNG 输出。

## How to Run
在 Gemini 上传底图，说明必须保留的核心建筑与视向，并明确允许新增或调整的元素（本项目允许道路/交通空间表达）；分别请求日景和夜景。用 Gemini 图片的全尺寸下载功能保存结果。用 `file` 检查真实格式和尺寸，再按 Skill 检查锁定对象、允许变化、投影和人物规则。不能只根据扩展名判断格式。

## Testing
见 `tests/test-log.md`。T1/T2 按用户确认的设计意图记录为 PASS，并注明生成式细节和锚点核验限制。T3 缺项停止机制已按规则进行文本级模拟，未调用图像工具。

## Limitations and Sources
本项目仅有 AXO/平行投影视图，没有 Plan、Section 或 Elevation 输入。Gemini 对话显示输入名为 `image_0.png`，但无法独立确认其与仓库底图完全相同。生成图并非 Rhino 原生几何渲染，建筑细节未逐锚点验证；图中未见可辨认人物。本地测试记录依据用户提供的 Gemini 对话截图与图像文件。
