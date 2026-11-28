<div align="center">
  <h1>Minimal Pro UI Design</h1>
  <p><strong>A practical design system for clear, consistent AI-built interfaces.</strong></p>
  <p>让 AI 设计有章可循，让每次迭代保持一致。</p>
  <p>An open UI design Skill for web and app interfaces · By GLEESEASONS Inc.</p>
  <p>
    <a href="#installation">Installation</a> ·
    <a href="#usage">Usage</a> ·
    <a href="#advantages">Advantages</a> ·
    <a href="references/design-rules.md">Design rules</a> ·
    <a href="LICENSE">MIT license</a>
  </p>
  <p><a href="README.md">简体中文</a> | <strong>English</strong></p>
  <p><img src="assets/poster.jpg" alt="Minimal Pro UI Design — MPUD" width="100%" /></p>
</div>

---

**Minimal Pro UI Design (MPUD)** turns color, typography, icons, layout, interaction, and motion guidance into actionable design rules. It clarifies necessary preferences, maintains a project-level `MPUD.md`, and explains conflicts between user choices and the design baseline with practical alternatives.

Use it to build pages, refine existing interfaces, or review consistency with your existing frontend stack.

<a id="installation"></a>
## Installation

The repository root is the Skill directory. The installed directory is named `minimal-pro-ui-design`.

### Option 1: Clone with one command

Run in a macOS / Linux terminal with Git installed:

```bash
mkdir -p "$HOME/.agents/skills" && git clone --depth 1 https://github.com/gleeseasons/Minimal-Pro-UI-Design.git "$HOME/.agents/skills/minimal-pro-ui-design"
```

### Option 2: Ask your agent to install it

Send this message to a Skills-compatible agent, such as Codex:

```text
Install the minimal-pro-ui-design Skill from https://github.com/gleeseasons/Minimal-Pro-UI-Design. The Skill is at the repository root.
```

A repository URL is sufficient; no name mapping is required. Saying only `install minimal-pro-ui-design` does not reliably identify this repository. Restart Codex if the installed Skill does not appear.

See the [official Codex documentation](https://learn.chatgpt.com/docs/build-skills) for discovery paths. For other tools supporting `SKILL.md`, follow their installation conventions and keep the complete directory.

<a id="usage"></a>
## Usage

Once installed, invoke it in Codex:

```text
Use $minimal-pro-ui-design to build a project management dashboard.
Brand color: #0284C7. Use custom sans-serif fonts; no specific family required.
Include a project list, detail view, and creation form, with mobile layouts.
```

Or start with a short request:

```text
Use $minimal-pro-ui-design to build a photography portfolio.
Recommend the brand color and fonts for its purpose.
```

The agent asks when essential preferences are missing. Explicitly delegate choices to let it recommend and record them. Instructions are written in English; conversations, product copy, and generated project records follow the user's language or project conventions.

### Your project's MPUD.md

Concrete design, implementation, and review tasks create or update `MPUD.md` in the project root. It records color values, fonts, spacing, radii, component states, exceptions, and verification so future iterations can reuse decisions. Installation and conceptual Q&A do not create a project record. See the [template](assets/MPUD.template.md).

Default custom fonts: **Plus Jakarta Sans** for sans-serif, paired with Source Han Sans or Noto Sans SC for Chinese; open-source Source Han Serif or Noto Serif SC for serif. Users can choose system fonts or specify another family.

### When a choice conflicts with the baseline

The agent explains the rule conflict and likely impact, then offers alternatives. Accepted alternatives are implemented; new proposals are reassessed. If you explicitly insist after the explanation, your choice is implemented and recorded in `MPUD.md`.

Delivery notices count only confirmed exceptions still in use, for example:

**【This design retains 1 confirmed exception to the design baseline, which may affect visual consistency. If you would like to revisit it, tell me and I can suggest compliant refinements.】**

This notice appears only in the delivery reply, not the product UI. Resolved exceptions do not count.

<a id="advantages"></a>
## Advantages

Compared with Skills that provide only a style description or static checklist, MPUD connects design constraints, preference clarification, project records, and delivery checks into one workflow.

| Advantage | What it brings to a project |
| --- | --- |
| Concrete, checkable rules | Limits for color, gradients, radii, spacing, card nesting, and states reduce arbitrary interpretation. |
| Relevant questions only | Existing requests and project conventions are reused; a small edit does not become a site-wide questionnaire. |
| A maintained project record | MPUD.md preserves decisions for future conversations and iterations, reducing repeated choices and style drift. |
| Candid advice and informed choice | Conflicts receive practical alternatives; users can retain preferences after understanding their impact. |
| Evidence-based delivery | Active confirmed exceptions are counted accurately; verified results, unverified checks, and defects remain distinct. |
| Multilingual collaboration | English instructions support reading and contribution; conversations and records can follow the user's language, with script-aware font choices. |

<a id="license"></a>
## License

[MIT](LICENSE) © 2026 **GLEESEASONS Inc.**

Third-party fonts, icons, and other assets retain their own licenses. This Skill does not bundle font files.
