# Handover

## 当前状态：v0.3.0 已发布，工作区有未提交的文档修正

- `main` 与 `origin/main` 同为 `81de2826324295432bbcc34ac1a48db1801e3dab`
  （v0.3.0 发布后的 README 更新）。
- `v0.3.0` annotated tag 指向 `c9d267742d7a33ab0f67add362be10a8a25f1a72`，已推送。
- 本机 Pi 已通过 `git:github.com/stones-hub/pi-project-orchestrator@v0.3.0`
  安装，checkout 为 `c9d2677`，Skill 可正常加载使用。
- 未提交：`skill/project-development-orchestrator/references/claude-code.md` 的
  文档修正，以及本文件更新。

## 本轮工作：run-claude 参数构造只读调查

使用 Claude Code（请求 `claude-opus-5-5-kiro`，响应证明 `claude-opus-5-5`，
session `1a7feace-3209-426f-9c7b-ab614f9ab1df`）通过 `run-claude --mode investigate`
只读调查 `scripts/run-claude` 的参数解析、校验、argv 构造、写锁和结果解析。
调用前后 Git 状态一致；Pi 已对照源码核对关键结论。

根据调查结果，Pi 修正了 `references/claude-code.md` 与源码不一致之处：

- 只读模式命令示例中 `--resume` 行缺续行反斜杠。
- `--model` 只拒绝缺失/空字符串，不 trim，纯空白不会被拦截。
- `canonicalModel` 不是字符串时才退回 key；空字符串会被采用。
- `executor_unavailable` 覆盖 `ENOENT`、`EACCES`、`ENOTDIR`。
- `usage` 同时作为摘要字段返回；`--resume ""` 视为未传。
- 新增"工作目录与退出码"：workspace 默认 `process.cwd()`，退出码 0/1/2/3，
  `blocked` 不产生证据文件。
- 修复 `is_error` 表格行跨行导致的 Markdown 表格断裂。

## 已知但未处理（源码/测试，需授权编码）

`tests/run-claude.test.ts` 未覆盖：investigate+resume、code 无 resume、review
完整 argv 顺序；mode/prompt/model/evidence-file 缺失报错；workspace 回退和不存在；
经 wrapper 的写锁冲突与释放；`canonicalModel` 缺失回退、无 `modelUsage`；非 JSON、
缺 `session_id`、JSON 合法但退出码非 0。另可考虑对纯空白 `--model` 做 trim 校验。

## 剩余风险

- Codex JSONL 无可靠实际模型字段，摘要 `model` 保持 `null`。
- 执行器 CLI 后续版本可能改变 argv 或输出形状；Claude Code 参数最初基于 2.1.260
  实测，本轮在 2.1.334 上只读调用正常。

## 下一步

1. 用户复核文档修正，单独授权 commit；commit 后再单独授权 push。
2. 需要时授权委派 Claude Code 补齐上面列出的 `run-claude` 测试。
