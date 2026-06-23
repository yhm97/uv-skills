# opencode 插件迁移：Astral Python 工具技能（v2）

> 原始来源：[astral-sh/claude-code-plugins](https://github.com/astral-sh/claude-code-plugins)
> 许可证：Apache-2.0 / MIT（见 `LICENSE-APACHE`、`LICENSE-MIT`）
> 目标平台：[opencode](https://opencode.ai)

本目录将 Astral 的 Claude Code 插件（`astral`）迁移为 opencode 兼容形态，保存了相关文件与配置，**未直接安装**。下方为手动配置说明。

---

## 目录结构

`uv-skills-v2/`
├── `skills/`                       # 三个 opencode 兼容技能
│   ├── `uv/SKILL.md`               # uv：Python 包/项目管理
│   ├── `ruff/SKILL.md`            # ruff：Linting + 格式化
│   └── `ty/SKILL.md`              # ty：类型检查 + 语言服务器
├── `opencode.example.json`         # opencode 配置示例（skills + LSP）
├── `AGENTS.md.snippet`             # 可粘贴进 AGENTS.md 的提示片段
├── `LICENSE-APACHE` / `LICENSE-MIT`
└── `SETUP.md`                      # 本文件

技能文件本身就是上游的 `SKILL.md`，其 frontmatter（`name` + `description`）已符合 opencode 的技能加载规范（`opencode/skills/<name>/SKILL.md`，递归扫描 `**/SKILL.md`），无需改动。

---

## 技能列表

| 技能   | 用途             | 替代工具                            |
| ------ | ---------------- | ----------------------------------- |
| `uv`   | 包/项目管理      | pip, pip-tools, pipx, poetry, pyenv |
| `ruff` | Linting + 格式化 | Flake8, isort, Black, pyupgrade     |
| `ty`   | 类型检查（+LSP） | mypy, Pyright                       |

---

## 1. 启用技能

opencode 通过 `skills.paths` 递归扫描目录中的 `**/SKILL.md`。任选一种方式：

### 方式 A：引用本目录（不复制，推荐）

在项目根的 `opencode.json` 中直接指向本目录：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "skills": {
    "paths": ["./uv-skills-v2/skills"]
  }
}
```

也可放在 `~/.config/opencode/opencode.json` 中作为全局生效（用绝对路径）。

### 方式 B：复制到 opencode 约定目录（与其它技能统一管理）

```bash
# 项目级
mkdir -p .opencode/skills
cp -r uv-skills-v2/skills/uv    .opencode/skills/
cp -r uv-skills-v2/skills/ruff  .opencode/skills/
cp -r uv-skills-v2/skills/ty    .opencode/skills/
```

```bash
# 或全局级
mkdir -p ~/.config/opencode/skills
cp -r uv-skills-v2/skills/uv    ~/.config/opencode/skills/
cp -r uv-skills-v2/skills/ruff ~/.config/opencode/skills/
cp -r uv-skills-v2/skills/ty    ~/.config/opencode/skills/
```

### 方式 C：复用 Claude Code / 通用 skills 路径

opencode 还会自动扫描 `~/.claude/skills/` 与 `~/.agents/skills/`（除非用 `OPENCODE_DISABLE_CLAUDE_CODE_SKILLS=1` 等关闭），可把技能复制到那里与其它工具共享。

> 注意：放到非 opencode 约定目录时，需通过方式 A 的 `skills.paths` 显式登记，或位于上述自动扫描路径之一，否则不会被发现。

---

## 2. 配置 ty LSP（可选）

上游插件还附带 ty 语言服务器（`.py`/`.pyi` 实时类型检查，依赖 `uvx`）。opencode 的 `lsp` 配置形式与 Claude Code 不同，**不要**使用 `args` / `extensionToLanguage` 字段。opencode 中 `command` 是字符串数组，语言映射用 `extensions`：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "lsp": {
    "ty": {
      "command": ["uvx", "ty@latest", "server"],
      "extensions": [".py", ".pyi"]
    }
  }
}
```

完整示例见 `opencode.example.json`（同时启用技能与 LSP）。

前置依赖：

```bash
# 确认 uvx 可用（随 uv 安装）
uvx --version
```

若不想启用 LSP，把 `lsp` 字段省略即可（技能仍可在会话中用 `ty check` 做类型检查）。

---

## 3. 在 AGENTS.md 中提示代理主动使用技能

opencode 会按 `description` 自动选择技能，但显式提示更稳妥。把 `AGENTS.md.snippet` 内容粘贴进项目或全局的 `AGENTS.md`：

```
## Python 工具规范

处理 Python 代码时遵循：
- 包管理使用 uv（不要用 pip / poetry / pipx）
- Linting 与格式化使用 ruff
- 类型检查使用 ty
遇到相关任务时主动调用对应的 uv / ruff / ty 技能。
```

---

## 4. 重启 opencode 使配置生效

opencode 在启动时一次性加载配置，**不会热重载**。完成上述改动后退出并重新启动 opencode 会话，新技能与 LSP 才会被识别。

---

## 5. 验证

启动后在会话内用自然语言触发：

```
用 uv 给当前项目添加 requests 依赖
用 ruff 格式化 src/
用 ty 检查 src/ 的类型
```

若代理调用相应技能/命令即说明配置成功。技能名也可通过 opencode 的 `/skills`（或对应入口）查看是否列出 `uv`、`ruff`、`ty`。

---

## 调试与回滚

- 配置无效导致 opencode 无法启动时，用环境变量绕过排查：
  - `OPENCODE_DISABLE_PROJECT_CONFIG=1` 启动时跳过项目级 `opencode.json`
  - `OPENCODE_CONFIG=/path/to/test.json` 加载指定配置文件验证
- 想临时禁用 LSP：在 `lsp.ty` 上加 `"enabled": false` 是不被 schema 允许的；正确做法是把 `lsp.ty` 整段删除或设 `"disabled": true`。

---

## 与 v1 (`uv-skills/`) 的差异

| 项                    | v1                          | v2                                    |
| --------------------- | --------------------------- | ------------------------------------- |
| 技能文件               | 扁平 `uv-ruff-ty/` 三目录    | `skills/<name>/SKILL.md` 标准布局      |
| `skills.paths` 登记   | 缺失                        | 在示例配置中显式登记                    |
| LSP 配置形式          | 误用 Claude Code 的 `args`/`extensionToLanguage` | 改用 opencode 的 `command` 数组 + `extensions` |
| 许可证文件            | 无                          | 附带 Apache-2.0 / MIT                  |
| AGENTS.md 提示        | 在 SETUP 中描述              | 额外提供 `AGENTS.md.snippet` 片段      |

---

## 来源

原始内容来自 [astral-sh/claude-code-plugins](https://github.com/astral-sh/claude-code-plugins)，按 opencode 配置规范适配。技能正文未改动；配置示例与本文档为迁移产物。