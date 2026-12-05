# gameguardian-mcp-server 模块入口

Go 实现的 GameGuardian 内存工具 MCP server（进程/模块、精确·区间·模糊·XOR 搜索、读写、冻结、监控、指针扫描等），`tangyanliang1/gameguardian-mcp-server` fork，跟踪 `develop` 分支。

[上游说明](README.md) · 消费方：`research/genshin/ggmcp/`（真机部署与验收，2026-11-12 记录 19/19 PASS）

## 不变量

- 真机部署路线：`research/genshin/ggmcp/deploy_ggmcp.sh` 把本仓库交叉编译成 arm64 静态二进制（`CGO_ENABLED=0 GOOS=linux GOARCH=arm64 -trimpath -ldflags='-s -w'`）→ `research/genshin/local/ggmcp/ggmcp` → Orange Pi 5 Max `/data/local/tmp/ggmcp/`。
- 内核级读写依赖 MemoryDriver KPM；设备无 KPM 时自动降级 process_vm_readv → /proc/<pid>/mem（root 即可用）——真机现状结论以 ggmcp README §0 为准，不要把"KPM 可用"写进未实测的文档。
- fork 改动走 `develop` 分支，再在父仓库 bump 指针。

## 验证

- 本地编译冒烟：本目录 `go build ./...`。
- 真机验收：`research/genshin/ggmcp/` 的 test_ggmcp.py（只读验证 + 工具面全量）。
