# AccOps - AGENTS.md

Google 账号批量管理系统：Python 3.11+（FastAPI / SQLAlchemy / PostgreSQL / uv）+ React 19（TypeScript / Ant Design 6 / Vite 7 / pnpm）+ DrissionPage 登录与重验证 + httpx Google Family RPC。

## 常用命令

```bash
# 一键启停（推荐，默认后端 17893 / 前端 17894，可由 BACKEND_PORT / FRONTEND_PORT 覆盖）
./start.sh
./stop.sh
tail -f /tmp/accops-backend.log
tail -f /tmp/accops-frontend.log

# 手动启动
cd backend && uv run python run.py --reload
cd frontend && pnpm dev --host 127.0.0.1 --port 17894 --strictPort

# 健康检查
curl -s http://127.0.0.1:17893/docs | head -5
curl -s http://127.0.0.1:17894 | head -5

# 清理残留进程（勿用 lsof | xargs kill，杀不净 StatReload 子进程）
pkill -9 -f "uvicorn app:app" 2>/dev/null; pkill -9 -f "run.py" 2>/dev/null; pkill -9 -f "node.*vite" 2>/dev/null
```

## 环境变量

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `GAM_DATABASE_URL` | 见 `.env.example` | PostgreSQL 连接串 |
| `GAM_SECRET_KEY` | 见 `.env.example` | JWT 签名密钥 |
| `GAM_TOKEN_EXPIRE_MINUTES` | `480` | Token 有效期（分钟） |
| `GAM_HOST` / `GAM_PORT` | `127.0.0.1` / `17893`（`start.sh`） | 后端监听地址与端口（直接起 `config.py` 默认 8000） |
| `GAM_CORS_ORIGINS` | `start.sh` 自动注入前端端口 | CORS 允许源，逗号分隔 |
| `BACKEND_PORT` / `FRONTEND_PORT` | `17893` / `17894` | `start.sh` 端口覆盖 |

## 架构与红线

- **自动化入口**：REST（`backend/routers/automation.py`）和 WS（`backend/routers/automation_ws.py`）统一调用 `backend/services/automation/`；换号编排在 `services/automation/orchestrator/swap.py`；`routers/automation_helpers.py` 仅为兼容 re-export。
- **配置单向依赖**：跨层运行时配置统一走 `backend/services/runtime_config.py`（30s TTL），禁止 `services/` 反向 import `routers/`。
- **热重载**：`backend/run.py --reload` 已限定只监听代码目录，避免遍历 `.browser_profiles` 触发崩溃；Codex 环境下 `start.sh` 会优先通过 tmux 后台启动。
- **浏览器登录**：Google 自动登录强制 `headless=False`，服务器环境需配合 Xvfb。
- **数据模型边界**：数据库迁移在应用启动时通过 Alembic 自动执行；账号分类用多对多 `tags`/`account_tags`（非历史 `group_name`）；号池功能已移除，换号需显式提供 `specific_emails`。
- **凭据安全**：切勿将数据库密码、JWT 密钥、账号密码/Cookie/OAuth 凭据或接码 API Key 写入入库文件或日志。

## 按需参考文档

修改特定模块时再按节读取，不要在无关任务中通读：

- 模块分层与前后端结构 → [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
- 自动化函数、4 级 discover 回退、FamilyAPI RPC / `rapt`、换号、OAuth/接码、CLIProxyAPI、设置与标签 API → [docs/AUTOMATION_REFERENCE.md](docs/AUTOMATION_REFERENCE.md)（开头有目录）
- Google Family 接口研究细节 → [docs/FAMILY_GROUP_API.md](docs/FAMILY_GROUP_API.md)

## 工作方式

- 常规功能与修复直接完成并自验，不要在可安全推进时中途停下等审批。
- 涉及数据库迁移、凭据/环境改动或针对真实 Google 账号的批量写操作前，先向用户确认。
