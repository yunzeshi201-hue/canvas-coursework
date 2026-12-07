# Canvas Coursework

一个面向 Canvas 课程作业的 Codex skill。可以让它看题、讨论大纲、检查已有文件，也可以指定核查后提交。它会按当前作业的要求选择资料、写作和文件处理工具。

## 安装

将仓库中的 `skills/canvas-coursework` 整个目录复制到个人 Codex 技能目录 `~/.codex/skills/` 下。若已设置 `CODEX_HOME`，则放入该目录的 `skills/`。安装后应能找到 `skills/canvas-coursework/SKILL.md`。在新对话中输入 `$canvas-coursework` 即可调用。

Canvas 可通过已授权的连接或浏览器访问，也可以直接提供题单、评分标准和草稿。研究、语言编辑和文件处理技能均按需使用，安装本技能无需提供 Canvas 密码或 API 密钥。

## 使用示例

- “用 `$canvas-coursework` 看这份作业的原题和评分标准。从可选题中挑一个有公开资料支撑的，列出来源和大纲给我看。”
- “这是我写的报告和题目。检查每条引用能否支撑对应结论，按老师的口径核对字数，再看导出的 PDF 有没有缺页。”
- “这是我确认的最终版。核查文件和 AI 使用说明后交到这项作业，告诉我 Canvas 显示的提交结果。”

默认把 AI 写作辅助用于查找资料和讨论大纲，具体执行范围取决于课程规定和用户授权。AI 声明应与当前版本的实际制作过程一致。[完整工作流](skills/canvas-coursework/SKILL.md)

## 许可证

本项目使用 [MIT 许可证](LICENSE)。
