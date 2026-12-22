# AccOps 架构与业务参考

> 本文件为按需参考文档，仅在修改对应模块时读取相关章节。日常开发命令与硬约束见根目录 [AGENTS.md](../AGENTS.md)。

目录：[1 自动化架构与 RPC](#1-自动化架构与-rpc) · [2 统一换号流程](#2-统一换号流程) · [3 OAuth 与自动接码验证](#3-oauth-与自动接码验证) · [4 浏览器与接码管理](#4-浏览器与接码管理) · [5 订阅状态与 CLIProxyAPI 集成](#5-订阅状态与-cliproxyapi-集成) · [6 系统设置项](#6-系统设置项) · [7 账号标签系统](#7-账号标签系统)

## 1 自动化架构与 RPC

### 整体架构

浏览器（DrissionPage）只负责两件事：
1. **登录** → 提取 cookies
2. **密码/TOTP 重验证** → 获取 `rapt` token

家庭组的所有实际操作通过 **httpx + batchexecute RPC**（`backend/services/family_api.py`）完成，不需要浏览器页面交互。

### 同步流程（discover）4 级回退

1. 数据库保存的 cookies → 直接查询（最快）
2. 过期 → 运行中浏览器的 cookies 重试
3. 仍过期或浏览器未运行 → 自动启动浏览器（强制 `headless=False`）→ 登录刷新 cookies → 查询 → 关闭浏览器
4. 登录失败 → 报错提示

### StepTracker 日志追踪器

- 记录每个自动化步骤状态（`ok` / `fail` / `skip` / `info`），支持 `on_step` 回调经 WebSocket 实时推送。
- `debug_mode=True` 时输出详细日志（设置存于数据库 `config` 表）。

### 核心自动化函数（均配对应 `run_xxx()` 异步包装器）

| 函数 | 说明 | 方式 |
| --- | --- | --- |
| `auto_login_sync()` | 自动登录 Google 账号 | DrissionPage |
| `create_family_group_sync()` | 创建家庭组 | RPC: `nKULBd` → `Wffnob` → `c5gch` |
| `send_family_invite_sync()` | 发送家庭组邀请 | RPC: `B3vhdd` → `xN05r` |
| `accept_family_invite_sync()` | 接受家庭组邀请 | RPC: `SZ903d` |
| `remove_family_member_sync()` | 移除家庭组成员 | rapt + RPC: `Csu7b` |
| `leave_family_group_sync()` | 退出/删除家庭组 | rapt + RPC: `Csu7b` / `hQih3e` |
| `discover_family_group_sync()` | 发现家庭组关系 | RPC: `V2esPe` |
| `discover_family_by_cookies()` | 纯 cookies 发现 + 自动登录刷新 | httpx + DrissionPage 回退 |
| `oauth_sync()` | OAuth 自动授权 + API 探测 + 自动接码验证 | DrissionPage + httpx |
| `auto_phone_verify_sync()` | Google 手机号验证（接码平台自动完成） | DrissionPage + HeroSMS/SMS-Bus |
| `_handle_family_swap()` | 统一换号编排 | RPC + DrissionPage |

### 家庭组 RPC 与 rapt 机制（`services/family_api.py`）

- **纯 HTTP 操作（仅需 cookies）**：`query_status`（`DmVhMc`）、`query_members`（`V2esPe`）、`query_subscription`（GET `/subscriptions`）、`create_family`、`send_invite`、`accept_invite`。
- **需 `rapt` token 的敏感操作**：`remove_member`（`Csu7b`）、`leave_family`（`Csu7b` + `"me"`）、`delete_family`（`hQih3e`）。
- **`rapt` 特性**：敏感操作触发密码重验证后 URL 附带 `?rapt=xxx`，同一 token 几分钟内跨 remove/delete/leave 共享。
- **Google 家庭组限制**：最多 6 成员（管理员 + 5 名额）；成员 12 个月内只能切换一次家庭组。

## 2 统一换号流程

入口：`backend/services/automation/orchestrator/swap.py`（`family-swap`）。

1. 自动启动浏览器（如未运行）
2. 批量移除旧子号（rapt + RPC）
3. 接收手动指定的新子号邮箱列表（`specific_emails`，必填）
4. 批量邀请新子号
5. 登录子号刷新 cookies
6. 用 cookies 自动接受邀请
7. 执行完整 `discover_family_by_cookies` + `sync_group_from_discover`，确保数据库与 Google 实际状态一致

`Account.status` 取值：`""`（正常）/ `"unusable"`（手工标记不可用）/ `"retired"`（被移出家庭组）。

## 3 OAuth 与自动接码验证

入口：`backend/services/oauth.py`。

- **OAuth 流程**：构建 OAuth URL（Antigravity `client_id`）→ 浏览器自动同意授权 → 提取 authorization code 换 `access_token` / `refresh_token` → 获取 `project_id`（`loadCodeAssist` / `onboardUser`）→ `probe_api()` 发测试请求（`streamGenerateContent`）→ 若返回 403 `VALIDATION_REQUIRED` 则提取 `validation_url` 进入自动接码验证。
- **自动接码验证（`auto_phone_verify_sync`）**：打开 `validation_url` → 选 "Verify your phone number" → 默认接码商购号 → 输入带 `+` 完整号码 → 轮询验证码 → 填码确认 → URL 含 `auth_success` 或 `gemini-code-assist` 判成功。
- **关键页面选择器**：手机号 `#phoneNumberId`、验证码 `#idvAnyPhonePin`、确认按钮 `#idvanyphoneverifyNext`。

## 4 浏览器与接码管理

- **浏览器管理（`services/browser.py`）**：`BrowserManager.launch(profile, headless=None)`、`login_sync()`、`handle_reauth_sync()`、`get_rapt_sync()`、`get_cookies()`（优先级 `myaccount` > `accounts` > `.google.com`）；页面重试工具见 `services/page_wait.py`。
- **接码管理（`services/sms_api.py` / `routers/sms.py`）**：`SmsProviderBase` 抽象基类 + `HeroSmsProvider`（SMS-Activate 兼容）+ `SmsBusProvider` + `create_provider(type, api_key)` 工厂。

## 5 订阅状态与 CLIProxyAPI 集成

- **订阅状态检测**：GET `/subscriptions` 搜 `"AI Ultra"`，正则解析 `Renews on ...`；主号 Ultra 自动传播给同组子号，移出/退出/删组时清除。
- **CLIProxyAPI 集成（`services/cliproxy.py` / `routers/cliproxy.py`）**：
  - `POST /api/v1/cliproxy/upload`（`{ account_ids: [int] }`）：读 `Account.oauth_credential_json`，补齐 `email` 与 `type: "antigravity"`，经 `httpx.AsyncClient` 并发 `POST {base_url}/v0/management/auth-files?name={email}.json`（Bearer 认证，同名覆盖）。
  - `GET /api/v1/cliproxy/status`：测试连接；未配置 `cliproxy_base_url` / `cliproxy_api_key` 时上传返回 400。

## 6 系统设置项

存于数据库 `config` 表（key-value），跨层通过 `services/runtime_config.py` 读取（30s TTL）：

| 设置项 | 说明 |
| --- | --- |
| `debug_mode` | 自动化步骤详细日志 |
| `headless_mode` | 无头模式（Google 自动登录不支持，登录时强制关闭） |
| `age_verify_enabled` | 年龄认证开关（默认关闭） |
| `default_sms_provider_id` | 默认接码提供商 ID |
| `cliproxy_base_url` | CLIProxyAPI 地址（含 `https://`，无尾斜杠） |
| `cliproxy_api_key` | CLIProxyAPI Bearer 密钥 |

## 7 账号标签系统

- **数据模型**：`tags`（`id` / 唯一 `name` 1-32 字符 / `sort_order` / 时间戳）+ `account_tags` 多对多关联表（复合主键 + 双向 `ON DELETE CASCADE`，索引 `ix_account_tags_tag_id`）。
- **API**：`GET/POST /api/v1/tags`、`PUT/DELETE /api/v1/tags/{id}`、`POST /api/v1/accounts/batch-tags`（`mode`: `add` | `replace` | `remove`，`replace` 时需传 `replace_from_id`）；`GET /api/v1/accounts?tag_ids=1,2,3` 支持 OR 筛选；创建/更新账号传 `tag_ids: [int]` 全量替换，传 `null` 不动。
