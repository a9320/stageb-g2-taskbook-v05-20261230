# GPT建议88 → G2 任务书 v0.5 落实对照 · 2026-12-30

## P1 partial clone 实际过滤行为的证据标准

| GPT建议88 要求 | v0.5 落点 |
|---|---|
| 服务端过滤能力必须有实际协议证据（packet trace 或等效可审计记录；不仅凭本地配置值推断） | §2.3 第 1 条（`GIT_TRACE_PACKET=1` 输出到文件或等效可审计记录，确认服务端实际接受/响应 filter 请求） |
| 区分初始 fetch 与 checkout 懒加载 | §2.3 第 2 条（初始 fetch 符合 blob:none 预期，记录返回对象/pack 统计；checkout 懒加载单独记录） |
| 明确允许获取的 blob 范围 | §2.3 第 3 条（允许懒加载对象必须属于固定 commit 下 literal pathspec 目标目录；不得获取目录外 blob） |
| 完成 checkout 后复核 | §2.3 第 4 条（缺失目标文件对象/目标范围外对象获取/清单外域名访问） |
| 证据不足即停止，不得将配置存在当作过滤成功 | §2.3 第 5 条（标记无法验证并停止上报）+ §四 停止条件 1/2 |
| packet trace 等原始日志纳入脱敏与泄漏检查流程 | §2.3 第 6 条 + §2.6（两对象泄漏检查 + 不输出敏感内容） |
| 保存项增加 packet trace/区分记录 | §2.3 保存项（packet trace 证据（脱敏后）与初始 fetch/checkout 懒加载区分记录） |

## 文档清理

| GPT建议88 建议 | v0.5 落点 |
|---|---|
| §七 仍保留 v0.3 终审旧问题表述 → 改为 v0.4/当前版四问 | §七 改为 v0.5 四问（去除 v0.3 旧表述） |

## 保持不变（GPT建议88 已 PASS 项）

- literal pathspec（`:(literal)` + 空结果即停 + 不退回宽泛匹配）
- `.git/` 排除口径
- partial clone 三项 fetch 前显式配置
- non-cone sparse checkout 命令序列/递归 tree 比对/类型拒绝策略
- 三类数据隔离、prompt.txt manifest（3 文件 files_scanned=3）、ZIP 内部成员扫描、G1 完整监督体系、allowlist 恢复复验
- 范围/禁止项不变；G2 通过不自动授权 G3；G2 执行需用户单独明确授权

---

*ZCode 主会话，2026-12-30；GPT建议88 落实对照。*
