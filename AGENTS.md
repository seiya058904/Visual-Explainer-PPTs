# PPT 项目指南

本文件仅保留长期可执行规则与任务路由，不写按时间堆叠的复盘。

## 0. 文档职责与路由
- 本仓库双规范入口：根目录 `PPT 高质量文案生成 Prompt｜精简优化版.md`（文案生成标准）与本文件（工程与交付规则）；冲突时工程/版面/验收以本文件为准，文案构思以 Prompt 为准。
- `docs/` 含 `build/`、`copy-drafts/`、`copy-analysis/`、`archive/`、`images/`、`maintenance/`。
- **按任务加载**：
  - **展示站维护（`site/`、`site/catalog.json`、封面、Pages）**：读 `docs/maintenance/gallery-maintenance.md`（视觉规范见根 `DESIGN.md`），不套用单份 PPT 制作流程。
  - **新建或修改 PPT 演示文稿**：读 `.agents/skills/ppt-deck-authoring/SKILL.md`。
  - **PPT 验收、单文件导出与发布检查**：读 `.agents/skills/ppt-deck-qa/SKILL.md`。

## 1. 项目边界、命名与审批门禁
- **唯一基线**：必须基于本地未跟踪的上游 `.codex/skills/guizang-ppt-skill/`（AGPL-3.0，严禁修改或提交上游安装目录），未经用户明确确认不得另建模板体系。
- **覆盖上游 7 问清单**：不要机械套用上游 `SKILL.md` 的 7 问澄清；仅当缺项会实质改变成品、引发数据丢失或不可逆操作时才一次性提问。
- **目录命名（覆盖上游）**：新作品放仓库根 `YYYY-MM-DD-topic-slug/`（全小写 kebab-case），主入口 `index.html`。
- **`5.9/` 禁令**：`5.9/` 为失败的旧 PPTX 方案，严禁作为参考、模板或基线。
- **`ppt-collection/` 单文件与审批红线**：`ppt-collection/` 仅存放经用户**明确拍板**的 Approved 单 HTML（必须经 `docs/build/export-standalone.py` 导出，严禁手工复制 `images/`）；技术 QA 通过 ≠ 认可，未经明确拍板不得将 Pending 移入 `ppt-collection/` 或在 `site/catalog.json` 标为 `approved`；保留源工作目录不删。
- **导出安全**：核验原文件已恢复前，严禁手工删除 `.standalone-*/recovery.json`。
- **展示站与外部发布**：正式展示站只构建 Approved 作品；本地构建/测试通过 ≠ 线上部署；推送、部署、发布或其他不可逆外部操作须获当次明确授权。

## 2. 验收、规则维护与 Git
- **结构校验通过 ≠ 成品通过**：所有新增或修改的 PPT 必须完成真实浏览器视觉验收后才交用户审阅；测试绝不篡改真实用户数据或生产状态。
- 仅在明确授权更新规则时修改本文件，新增经验合并进对应章节；只读审计仅提建议，修改用户级记忆须获明确要求。
- 演示文稿的 HTML、图片及本地资源纳入 Git；每次提交仅包含单份作品或单一维护主题。
