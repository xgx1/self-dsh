# self-dsh

DSH 技能分组仓：**self-dsh**

- **上游**：(本机自写)
- **说明**：本仓内容以本机实际使用的版本为准（可能已对上游做过改名/翻译/本机适配）。
  上游只作祖先与对照——**不要用上游覆盖本地**（见 MyAI `docs/adr/0006`）。

## 内容

- `add-software-feature`
- `browser-mcp-playwright`
- `cbm-graph-first`
- `cleanup-worktrees`
- `compile-feature`
- `dev-docs`
- `dotnet-backend-tdd`
- `dsh-extension-dev`
- `execute-feature-plan`
- `exp-simd-vectorization`
- `feature-inventory-docs-first`
- `fix-feature-issues`
- `git-merge-cleanup`
- `init-feature-dev`
- `installing-dsh-extensions`
- `make-feature-plan`
- `mcp-csharp-create`
- `mcp-csharp-debug`
- `mcp-csharp-publish`
- `mcp-csharp-test`
- `msbuild-server`
- `optimize-feature-code`
- `review-feature-code`
- `sdd-no-git-adaptation`
- `solidify-feature-lessons`
- `summarize-feature-work`
- `tdd-test-feature`
- `tdd-fanout`
- `unreal-editor-mcp-ops`
- `update-manual-test-doc`
- `write-feature-docs`
- `write-manual-test-doc`
- `writing-functional-docs`

由 `dsh-extensions/install-skill.sh` 软链进 `~/.dsh/skills/`。
## 2026-12-16 合并

- `tdd-write-feature` 已并入 `mattpocock-skills/skills/engineering/tdd/references/write-feature.md`；
  本组教程入口改为 `tdd`（正文）与 `tdd-fanout`（扇出路由）。
