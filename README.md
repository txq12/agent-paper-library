# agent-paper-library

Daily AI Agent Research Paper Library · 每日 AI Agent 论文阅读管理

独立静态站点，按推荐日期、研究方向、推荐等级及阅读状态浏览论文。

- 网站：https://txq12.github.io/agent-paper-library/ （需先启用 GitHub Pages）
- 数据：根目录 `papers.json`；每日归档 `daily/YYYY-MM-DD.json`。
- 前端：`index.html`，优先读取本仓库 main 分支的公开 JSON，失败时尝试站点同源数据，离线时使用内置数据及本地缓存。
- 个人已读状态、编辑、删除与新增记录保存在浏览器本地；不写入公开仓库。可通过 JSON 导出与导入备份。

## 发布

在 Settings → Pages 中选择 Deploy from a branch，main，/(root)，Save。等待 Pages 部署完成后访问上面的站点。根目录已提供 index.html 与 .nojekyll，无需构建脚本。

## 数据规范

`papers.json` 为对象，包含 version: 1、updatedAt（YYYY-MM-DD）与 papers 数组。条目字段：short、title、org、recommended、published、grade、primary、tags、status、summary、insight、url、code、data、project、resourceNote。方向 ID 为 harness/rsi/medical/trust/search，等级为 S/A+/A/B/专项关注。使用 arXiv ID（忽略版本号）、DOI 或规范化原始链接去重，保留原推荐日期。只写入公开论文元数据与通用学术简介，不包含私人资料。

历史数据迁移自 2026-12-04 至 2026-12-06 的阅读报告，共 30 篇；迁移时未重新联网核验各篇论文、实验、机构或代码。新论文应先核验原始来源再写入。
