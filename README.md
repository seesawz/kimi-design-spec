[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/LICENSE)

# Kimi Design Spec

Kimi（月之暗面 Moonshot AI）产品设计规范技能，覆盖色彩、字体排印、间距、圆角、阴影、动效和核心组件样式。

仓库提供两份独立版本，请按所用 Agent 安装对应目录。

```text
codex/kimi-design-spec/SKILL.md    # Codex
claude/kimi-design-spec/SKILL.md   # Claude Code
```

## 安装到 Codex

```bash
mkdir -p ~/.codex/skills/kimi-design-spec && curl -fsSL https://raw.githubusercontent.com/seesawz/kimi-design-spec/main/codex/kimi-design-spec/SKILL.md -o ~/.codex/skills/kimi-design-spec/SKILL.md
```

## 安装到 Claude Code

```bash
mkdir -p ~/.claude/skills/kimi-design-spec && curl -fsSL https://raw.githubusercontent.com/seesawz/kimi-design-spec/main/claude/kimi-design-spec/SKILL.md -o ~/.claude/skills/kimi-design-spec/SKILL.md
```

## 使用

在需求中提及「Kimi 风格」「Kimi UI 规范」「Kimi design system」或「月之暗面设计」，Agent 会加载相应设计规范。Claude Code 也可通过 `/kimi-design-spec` 手动调用。
