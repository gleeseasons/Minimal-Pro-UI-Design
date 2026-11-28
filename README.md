<div align="center">
  <h1>Minimal Pro UI Design</h1>
  <p><strong>让 AI 设计有章可循，让每次迭代保持一致。</strong></p>
  <p>A practical design system for clear, consistent AI-built interfaces.</p>
  <p>面向网页与应用的开放 UI 设计 Skill · 由 GLEESEASONS Inc. 发布</p>
  <p>
    <a href="#installation">安装</a> ·
    <a href="#usage">如何使用</a> ·
    <a href="#advantages">优势</a> ·
    <a href="references/design-rules.md">设计规范</a> ·
    <a href="LICENSE">MIT 许可证</a>
  </p>
  <p><strong>简体中文</strong> | <a href="README.en.md">English</a></p>
  <p><img src="assets/poster.jpg" alt="Minimal Pro UI Design — MPUD" width="100%" /></p>
</div>

---

**Minimal Pro UI Design（MPUD）** 将配色、字体、图标、排版、交互和动画整理成可执行的设计规范，帮助 AI 创建简洁、专业的界面。它会询问必要的偏好，在项目中维护 `MPUD.md`，并在用户选择与规范冲突时说明原因、给出替代方案。

适合新建页面、改造现有界面和检查设计一致性；不绑定前端框架。

<a id="installation"></a>
## 安装

Skill 位于仓库根目录，安装后的目录名为 `minimal-pro-ui-design`。

### 方式一：一行命令拉取

在 macOS / Linux 终端执行（需要 Git）：

```bash
mkdir -p "$HOME/.agents/skills" && git clone --depth 1 https://github.com/gleeseasons/Minimal-Pro-UI-Design.git "$HOME/.agents/skills/minimal-pro-ui-design"
```

### 方式二：让 Agent 安装

将下面这句话发送给支持 Skills 的 Agent（如 Codex）：

```text
请从 https://github.com/gleeseasons/Minimal-Pro-UI-Design 安装 minimal-pro-ui-design Skill。Skill 位于仓库根目录。
```

提供仓库地址即可，无需配置名称映射。仅说 `install minimal-pro-ui-design` 不能保证找到这个仓库。安装后若没有出现，请重启 Codex。

安装位置与发现机制参考 [Codex 官方文档](https://learn.chatgpt.com/docs/build-skills)。其他支持 `SKILL.md` 的工具可按各自规则安装，保留完整目录。

<a id="usage"></a>
## 如何使用

安装后，在 Codex 中调用：

```text
使用 $minimal-pro-ui-design 做一个项目管理后台。
主题色 #0284C7，使用自定义无衬线字体，没有指定字体。
需要项目列表、详情和新建表单，同时适配手机端。
```

也可以从一句简单需求开始：

```text
使用 $minimal-pro-ui-design 做一个摄影作品展示页。
主题色和字体请根据用途推荐。
```

未提供必要偏好时，模型会主动询问；明确说“你决定”则由模型推荐并记录依据。执行规则使用英文，沟通、页面文案和生成的项目档案跟随用户语言或项目约定。

### 项目中的 MPUD.md

每次具体设计、实现或审查任务，模型都会创建或更新项目根目录的 `MPUD.md`，记录主题色 HEX、字体、间距、圆角、组件状态、规范外设定及验证情况，便于后续迭代沿用。安装或纯概念问答不会创建它。参见 [档案模板](assets/MPUD.template.md)。

默认自定义字体：无衬线使用 **Plus Jakarta Sans**，中文搭配思源黑体或 Noto Sans SC；衬线使用开源思源宋体或 Noto Serif SC。用户也可以选择系统字体或指定其他字体。

### 当你的选择与规范冲突

模型会指出具体冲突和可能影响，并给出替代方案。你接受替代方案，就按替代方案执行；提出新方案，就重新评估；知情后仍坚持原方案，就按你的选择执行，并在 `MPUD.md` 中记录。

交付时，只对最终保留的规范外设定给出提醒，例如：

**【本次设计保留了你确认的 1 项规范外设定，可能影响视觉一致性。如需调整，可继续告诉我，我会提供符合规范的优化方案。】**

提醒仅出现在交付说明中，不会加入产品页面；已经恢复合规的选择不计入。

<a id="advantages"></a>
## 优势

相较于只提供风格描述或静态规则清单的 Skill，MPUD 把设计约束、需求确认、项目记录和交付检查串成完整流程。

| 优势 | 对实际项目的帮助 |
| --- | --- |
| 可检查的具体规则 | 覆盖颜色数量、渐变、圆角、间距、卡片层级、交互状态等，减少模糊描述带来的随意发挥。 |
| 只问必要的问题 | 复用已有需求与项目配置；主题色、字体等确有缺项时再问，局部修改不变成整站问卷。 |
| 持续维护项目档案 | 设计选择保存在 MPUD.md 中，后续对话和迭代可以继续读取，减少重复决策与样式漂移。 |
| 直说冲突，尊重决定 | 提供专业建议，也支持用户在了解影响后保留偏好，并准确记录例外。 |
| 按实际结果交付 | 只统计仍在使用的已确认例外；区分真实验证、未验证和待修复问题。 |
| 面向多语言协作 | 英文规则便于阅读和贡献；用户沟通与项目档案可使用自己的语言，并考虑字体字符覆盖。 |

<a id="license"></a>
## 许可证

[MIT](LICENSE) © 2026 **GLEESEASONS Inc.**

项目中使用的第三方字体、图标及其他素材，适用各自的许可证。本 Skill 不内置字体文件。
