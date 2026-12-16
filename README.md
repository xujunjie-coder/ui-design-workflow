# UI 设计工作流

面向 AI 编码助手的前端 UI 设计 skill：**先出 UI 图，用户确认后再生成前端代码。**

适用于网站、管理后台、仪表盘和应用页面的新建与改版，也支持直接根据用户提供并确认的设计图实现。

## 工作流程

1. **理解需求**：梳理产品、用户、核心任务、页面和目标设备，读取已有项目规范。
2. **生成 UI 图**：制作核心页面效果图，按需补充移动端或其他页面，保存设计说明与版本。
3. **评审与修改**：展示真实图片，按反馈修改；用户确认具体版本和范围后进入实现。
4. **生成前端代码**：沿用项目技术栈，将获批设计转成真实组件、文字与交互。
5. **运行与对照**：检查实际页面与设计图的一致性、响应式和关键操作，如实说明未验证项。

确认前不先写临时页面再截图。确认可以按页面分批进行；已确认的同一范围无需重复批准。

## 六条视觉原则

- 降低内容密度。
- 建立明确的主视觉焦点。
- 强化信息层级，增加合理留白。
- 减少冗余文字和非必要装饰。
- 统一字体、色彩及视觉语言。
- 避免元素堆砌与过度设计。

同时包含克制的圆角规范和同组并列区域对齐规范。精简保留任务必需的信息与功能，风格根据产品和用户要求调整。

## 安装到 Codex

将此仓库克隆到个人技能目录中名为 `ui-design-workflow` 的子目录。若目标已经存在，先检查现有改动，再决定如何合并。

macOS / Linux shell 示例：

```sh
git clone https://github.com/xujunjie-coder/ui-design-workflow.git ~/.codex/skills/ui-design-workflow
```

Windows PowerShell 示例：

```powershell
git clone https://github.com/xujunjie-coder/ui-design-workflow.git "$env:USERPROFILE\.codex\skills\ui-design-workflow"
```

仓库仅包含 skill 指令和参考资料。

## 使用

```text
使用 $ui-design-workflow 为我的项目设计管理后台。
先生成 UI 效果图给我看，等我确认后再开始写前端代码。
```

提供产品用途、核心功能、参考图片和已有项目路径，可以帮助工作流贴合实际需求。

## 工具要求与边界

- 出图阶段需要实际可用的图片生成或编辑工具；没有工具时说明阻碍，不伪造图片，不自动切换付费 API。
- 实现阶段使用项目已有技术栈；浏览器不可用时，不声称已完成视觉或交互验收。
- `brief.md`、`state.json` 和图片保存在用户项目中，不写入 skill 安装目录。
- 当前完成了技能结构校验；尚未完成统一样例的端到端效果评测。

## 文件

- [SKILL.md](SKILL.md)：主工作流与设计约定。
- [出图指导](references/design-and-images.md)：设计判断与图片提示词。
- [状态与确认](references/approval.md)：版本、用户批准与恢复规则。
- [实现与核验](references/implementation.md)：设计到代码及验收。
- [借鉴来源](references/sources.md)：上游参考与使用边界。
- [Codex 元数据](agents/openai.yaml)：名称、默认提示和发现策略。
