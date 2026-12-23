# 仓库写入规范

1. **公开安全红线**：本仓为公开仓库，严禁写入任何公司内部信息、未公开项目名、内网链接、凭证或设备序列号。
2. **分层存储**：
   - `raw/YYYY-MM-DD-<slug>.md`：记录原文标题、URL、作者/日期及干净正文或核心摘录。
   - `notes/YYYY-MM-DD-<slug>.md`：记录讨论沉淀，顶部固定带 YAML Frontmatter：
     ```yaml
     ---
     title: 简短标题
     source: https://...
     raw: ../raw/YYYY-MM-DD-<slug>.md
     tags: [ai, ...]
     actionable: true   # true=值得对照本地环境落地；false=纯归档
     created: YYYY-MM-DD
     ---
     ```
   - `notes/` 正文只留 4 个短节：`## 核心机制与结论`（≤3 条）、`## 值得借鉴的点`、`## 局限或不适配场景`、`## 下一步可验证想法`。
3. **触发方式**：先和我讨论文章，等我说「沉淀一下」或「写入笔记」时再落盘 `raw/` 与 `notes/` 并提交推送。
