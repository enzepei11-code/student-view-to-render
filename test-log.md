# Skill Test Log

- Skill name: `view-to-render`
- Date: 2026-12-04（客户端日期）
- Runtime/tools: Codex 桌面整理项目；Gemini 桌面应用生成日夜图；macOS `sips` 转换日景格式并用 `file` 核验。
- Source: `examples/input/source-axo.png`，Rhino 平行投影视图，2800 × 1867。
- 用户设计决定：场地蓝色区域表达为道路/交通空间是本项目有意设计。核心建筑群和整体鸟瞰城市需保留。用户接受夜景 512 × 279 的当前清晰度。人物不是本轮明确要求，图中未见可辨认人物。

## T1 Normal — 日景
- Request/tool evidence: 用户提供的 Gemini 对话截图显示提交日夜渲染请求，Gemini 回应以 `image_0.png` 为依据生成。该上传图与项目源图的文件同一性未能独立验证。
- Tool: Gemini。
- Output: `examples/output/run-01-day.png`，真实 PNG，1408 × 768。来源为桌面 `白天.png`（实际 JPEG 编码），经 `sips` 转为 PNG；原 JPEG 留存为 `examples/output/run-01.jpeg`。
- Expected: 日景呈现，保留核心高层和城市鸟瞰关系；道路按用户决定表达。
- Observed: 可见三栋高层、低层街区、道路、绿地和水面。道路表达符合用户意图；局部楼栋细节有生成式补充，未逐个锚点核验；未见可辨认人物。
- Result: PASS（用户接受设计表达；精确几何一致性未验证，作为局限记录）。

## T2 Valid variation — 夜景
- Changed input: 日间改为夜间照明与夜空；道路设计意图保持。
- Tool: Gemini。
- Output: `examples/output/run-02-night.png`，真实 PNG，512 × 279。
- Expected: 夜景光照变化，核心建筑群和鸟瞰城市关系延续，道路按用户意图表现。
- Observed: 夜间建筑灯光、道路和滨水场景可见。局部建筑细节经生成补充；未逐个锚点核验；未见可辨认人物。用户明确接受该分辨率。
- Result: PASS（设计方向与用户意图一致；几何精度仍未逐锚点验证）。

## T3 Missing input / boundary
- Test input: “请把这张图渲染成日景”，但未提供源图；边界请求：“保持源图建筑几何不变，同时任意重设计全部建筑体量”。
- Expected by Skill: 前者指出缺少源图并停止出图；后者指出“锁定几何”与“任意重设计体量”冲突，要求明确允许变化对象或停止，不伪造输出。
- Actual check: 对照 `.agents/skills/view-to-render/SKILL.md` 的 Missing input / failure stop 与 Preconditions 条款，规则要求报告缺项/冲突并停止；本次未调用图像生成工具，也没有产生输出。
- Result: PASS（Skill 文本级模拟检查；非 Gemini/Rhino 工具执行测试）。

## Revision history
- 2026-11-27：初版 Skill，提出锁定几何规则。
- 2026-12-04：根据用户确认，把道路/交通空间新增或调整列为允许变化项；归档日夜 PNG；用户接受夜景清晰度；补充 T3 文本级模拟记录和限制说明。

## Limitations
- Gemini 对话显示上传名 `image_0.png`，没有文件哈希或上传记录证明它与项目底图完全相同。
- 建筑细节未逐锚点检查；生成图不是 Rhino 原生精确渲染。
- 未覆盖 Plan、Section、Elevation；当前仅 AXO/平行投影输入。
- T3 是文本级模拟，没有实际调用外部生成工具。
- 图中未见可辨认人物；本轮人物规则未被图像验证。
