# self-dsh

DSH 技能分组仓：**self-dsh**

- **上游**：(本机自写)
- **说明**：本仓内容以本机实际使用的版本为准（可能已对上游做过改名/翻译/本机适配）。
  上游只作祖先与对照——**不要用上游覆盖本地**（见 MyAI `docs/adr/0006`）。

## 内容

- `add-software-feature`
- `cache-notes`
- `cbm-graph-first`
- `cleanup-worktrees`
- `compile-feature`
- `dev-docs`
- `dotnet-backend-tdd`
- `dsh-extension-dev`
- `enable-project-skills`
- `execute-feature-plan`
- `exp-simd-vectorization`
- `feature-inventory-docs-first`
- `fill-participants`
- `fix-feature-issues`
- `git-merge-cleanup`
- `graph-query-first-prompt`
- `init-feature-dev`
- `installing-dsh-extensions`
- `json-canvas`
- `m3-expressive`
- `make-feature-plan`
- `material-3`
- `material-design-3-ui`
- `mcp-csharp-create`
- `mcp-csharp-debug`
- `mcp-csharp-publish`
- `mcp-csharp-test`
- `meeting`
- `msbuild-server`
- `obsidian-cli`
- `obsidian-markdown`
- `obsidian-yaml-frontmatter`
- `optimize-feature-code`
- `option-spectrum`
- `pdf`
- `qmd`
- `recap`
- `review-feature-code`
- `role-templates`
- `sdd-no-git-adaptation`
- `solidify-feature-lessons`
- `speak-human`
- `summarize-feature-work`
- `tdd-fanout`
- `token-generous`
- `tool-ui-ux`
- `unreal-editor-mcp-ops`
- `write-feature-docs`
- `write-manual-test-doc`
- `writing-functional-docs`

由 `dsh-extensions/install-skill.sh` 软链进 `~/.dsh/skills/`。
## 2026-12-16 合并

- `tdd-write-feature` 已并入 `mattpocock-skills/skills/engineering/tdd/references/write-feature.md`，
  原目录按「不设暂存区」规则删除（正文见 git 历史与此 reference）；
  本组教程入口改为 `tdd`（正文）与 `tdd-fanout`（扇出路由）。
- 「内容」清单已按目录重生成（原来 4 条列了已删目录、19 条漏列）。
