# Claude Code 安装与插件配置指南（可选）

> **重要提醒（严格二选一，切勿双装）**：
> 在 Claude Code 中，**方式 A（平铺技能模式）** 与 **方式 B（插件命名空间模式）** **只能选择其中一种**。若同时安装两者，Claude Code 会加载重复技能条目导致路由歧义。
>
> **环境变量说明**：若设置了 `CLAUDE_CONFIG_DIR`，请将下文中的 `~/.claude` 替换为 `$CLAUDE_CONFIG_DIR`。

**推荐安装方式（Agent 自主安装）**：直接让代理阅读 [docs/install-guide.md](../../docs/install-guide.md) 并说明选择平铺模式还是插件模式。

---

## 方式 A：平铺技能模式（默认推荐，与 DeepSeek Harness 等宿主一致）

将本仓库 `skills/` 下的 10 个目录直接复制到 `${CLAUDE_CONFIG_DIR:-~/.claude}/skills/`（全局）或 `<project>/.claude/skills/`（项目级），调用语法为 **`/ff-design`**、**`/ff-specwrite`**、**`/ff66ccff`**：

- 覆盖升级旧目录时，暂存与备份目录**必须放在 skills 目录之外**（不要在 `~/.claude/skills/` 内建 `.bak-*`）；
- 严禁跟随符号链接或 Windows Junction 递归删除源仓库内容。

---

## 方式 B：Claude Code 插件命名空间模式（与方式 A 互斥）

安装后会以单冒号插件命名空间 **`/ff66ccff:ff-design`**、**`/ff66ccff:ff66ccff`** 暴露命令（使用前确认 `${CLAUDE_CONFIG_DIR:-~/.claude}/skills/` 中未平铺安装 `ff66ccff` / `ff-*`）：

```text
<PLUGIN_DIR>/
├── .claude-plugin/
│   ├── plugin.json          # 来自 adapters/claude-code/plugin.json
│   └── marketplace.json     # 来自 adapters/claude-code/marketplace.json
└── skills/
    ├── ff66ccff/SKILL.md
    └── ff-*/                # 全部 10 个自包含目录（含 references/ 与 assets/，共 16 个文件）
```

### 官方校验与启用

- **macOS / Linux (bash/zsh)**：
  ```bash
  PLUGIN_DIR="${CLAUDE_CONFIG_DIR:-$HOME/.claude}/plugins/ff66ccff"
  claude plugin validate "$PLUGIN_DIR"
  claude --plugin-dir "$PLUGIN_DIR"
  ```
- **Windows (PowerShell)**：
  ```powershell
  $claudeRoot = if ($env:CLAUDE_CONFIG_DIR) { $env:CLAUDE_CONFIG_DIR } else { Join-Path $HOME ".claude" }
  $pluginDir = Join-Path $claudeRoot "plugins/ff66ccff"
  claude plugin validate "$pluginDir"
  claude --plugin-dir "$pluginDir"
  ```
