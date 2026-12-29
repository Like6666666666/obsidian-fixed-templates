# 固定模板 Fixed Templates

一套固定的中文笔记模板，一条命令建好一篇结构完整的笔记，不用每次从空白页想起。

Obsidian plugin: twenty fixed Chinese note templates (daily, meeting, project, reading, code, study, troubleshooting, weekly, idea, web clip, monthly review, retro, requirement, interview, content, quarterly goals, task, API, release checklist, travel) with variable rendering.

当前版本 **v1.2.1** · 最低 Obsidian 1.4.0 · 插件 ID `ob-fixed-templates`

## 命令

| 命令 | 产物 |
| --- | --- |
| 新建日记 | `日记/2026-12-08.md` |
| 新建会议纪要 | `会议/2026-12-08 会议主题.md` |
| 新建项目笔记 | `项目/项目名.md` |
| 新建读书笔记 | `读书/书名.md` |
| 新建代码笔记 | `代码/标题.md` |
| 新建学习笔记 | `学习/标题.md` |
| 新建排障记录 | `排障/2026-12-08 标题.md` |
| 新建周报 | `周报/2026-W50.md` |
| 新建灵感速记 | `灵感/2026-12-08-1830 标题.md` |
| 新建网页剪藏 | `剪藏/标题.md` |
| 新建月度总结 | `月度/2026-12 月度总结.md` |
| 新建项目复盘 | `复盘/2026-12-10 标题.md` |
| 新建需求评审 | `需求/标题.md` |
| 新建面试记录 | `面试/2026-12-10 标题.md` |
| 新建内容选题 | `选题/标题.md` |
| 新建季度目标 | `目标/2026-Q4 目标.md` |
| 新建任务清单 | `任务/2026-12-10 任务.md` |
| 新建接口记录 | `接口/标题.md` |
| 新建发布检查清单 | `发布/2026-12-10 标题 发布.md` |
| 新建旅行计划 | `旅行/2026-12-10 标题.md` |
| 新建笔记（选择模板） | 弹窗里搜索模板 |
| 在光标处插入模板正文 | 只插正文，不建文件 |
| 初始化 / 补齐模板库 | 把缺失的模板写进 `模板/` |
| 打开模板文件夹 | 直接跳过去改 |

## 模板变量

`{{title}} {{date}} {{time}} {{datetime}} {{week}} {{weekday}} {{year}} {{month}} {{day}} {{quarter}} {{tags}} {{tag}} {{source}} {{author}} {{published}} {{url}} {{content}} {{summary}}`，另支持 `{{date:YYYY-MM-DD}}` 自定义格式。

模板存在 `<仓库>/模板/`，随时可以改；插件只在文件不存在时写入，不会覆盖你的修改。

## 安装

手动：把 `main.js`、`manifest.json` 放进 `<仓库>/.obsidian/plugins/ob-fixed-templates/`，重启 Obsidian 后在「设置 → 第三方插件」启用。

## 配套

- `ob-office-hub`：侧边栏面板 + 右键菜单，把这些命令做成按钮
- `ob-code-assist`：代码片段与代码块工具
- `ob-web-clipper`：网页 → Markdown

完整仓库（含源码、构建脚本、测试）：https://github.com/Like6666666666/obsidian-office-toolkit

## English

### Installation & Usage

1. Copy `main.js` and `manifest.json` into `<vault>/.obsidian/plugins/ob-fixed-templates/`.
2. Restart Obsidian and enable **Fixed Templates** in Settings → Community plugins.
3. Run `New daily note` (or any of the other nineteen templates) from the command palette and press Enter — the note is created in the matching folder with title, date, tags and headings filled in. Version 1.2.1 ships twenty templates (1.2.0 added ten more: monthly review, retro, requirement review, interview notes, content ideas, quarterly goals, task list, API notes, release checklist and travel plan).

Templates are written to `<vault>/模板/` and are plain Markdown; edit them freely, the plugin never overwrites your edits. Variables such as `{{date}}`, `{{title}}` and `{{date:YYYY-MM-DD}}` are rendered when a note is created.

## 许可

MITNC-1.1（MIT + No Capture），详见 [LICENSE](LICENSE)。
