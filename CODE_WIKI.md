# CC Switch Code Wiki

> CC Switch 是一款基于 Tauri 2 + React + TypeScript + Rust 构建的桌面应用，用于统一管理 Claude Code、Codex、Gemini CLI、OpenCode 和 OpenClaw 五款 AI 编程工具的配置。

## 目录

- [项目概述](#项目概述)
- [项目架构](#项目架构)
- [核心模块职责](#核心模块职责)
- [数据库设计](#数据库设计)
- [前端架构](#前端架构)
- [后端架构](#后端架构)
- [代理服务模块](#代理服务模块)
- [依赖关系](#依赖关系)
- [项目运行方式](#项目运行方式)

---

## 项目概述

### 项目信息

| 属性 | 值 |
|------|-----|
| 项目名称 | CC Switch |
| 当前版本 | 3.12.3 |
| 技术栈 | Tauri 2.8 + React 18 + TypeScript + Rust |
| 许可证 | MIT |
| 仓库地址 | https://github.com/farion1231/cc-switch |

### 核心功能

1. **多应用支持**：统一管理 5 款 CLI 工具的配置
2. **供应商管理**：50+ 内置供应商预设，支持自定义配置
3. **代理服务**：本地代理、热切换、故障转移、熔断器
4. **MCP 管理**：跨应用统一管理 MCP 服务器
5. **Prompts 管理**：Markdown 编辑器，跨应用同步
6. **Skills 管理**：GitHub 仓库一键安装，符号链接支持
7. **会话管理**：浏览、搜索、恢复对话历史
8. **用量统计**：支出追踪、Token 统计、自定义定价
9. **云同步**：WebDAV 多设备同步
10. **Deep Link**：URL 快速导入配置

---

## 项目架构

### 整体架构图

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              CC Switch 应用                                  │
├─────────────────────────────────┬───────────────────────────────────────────┤
│        Frontend (React + TS)    │           Backend (Tauri + Rust)        │
│  ┌────────────────────────────┐ │  ┌────────────────────────────────────┐  │
│  │   Components (UI 层)       │ │  │   Commands (API 层)                 │  │
│  │   ├── providers/           │ │  │   ├── provider.rs                 │  │
│  │   ├── mcp/                 │ │  │   ├── mcp.rs                      │  │
│  │   ├── prompts/            │ │  │   ├── proxy.rs                     │  │
│  │   ├── skills/             │ │  │   ├── settings.rs                 │  │
│  │   ├── proxy/              │ │  │   └── ...                          │  │
│  │   └── ui/ (shadcn/ui)     │ │  └────────────────────────────────────┘  │
│  └────────────────────────────┘ │                     │                     │
│               │                 │                     ▼                     │
│  ┌────────────────────────────┐ │  ┌────────────────────────────────────┐  │
│  │   Hooks (业务逻辑层)        │ │  │   Services (业务层)                 │  │
│  │   ├── useProviderActions   │ │  │   ├── ProviderService              │  │
│  │   ├── useMcp.ts           │ │  │   ├── McpService                   │  │
│  │   └── ...                 │ │  │   ├── ProxyService                  │  │
│  └────────────────────────────┘ │  │   └── ...                           │  │
│               │                 │  └────────────────────────────────────┘  │
│               ▼                 │                     │                     │
│  ┌────────────────────────────┐ │                     ▼                     │
│  │   TanStack Query (缓存)    │ │  ┌────────────────────────────────────┐  │
│  │   + Tauri IPC             │ │  │   Database (DAO 层)                 │  │
│  └────────────────────────────┘ │  │   ├── providers.rs                 │  │
└─────────────────────────────────┘  │   ├── mcp.rs                       │  │
                                      │   └── ...                           │  │
                                      └────────────────────────────────────┘  │
                                                       │                       │
                                                       ▼                       │
                                      ┌────────────────────────────────────┐  │
                                      │   SQLite Database                  │  │
                                      │   (~/.cc-switch/cc-switch.db)     │  │
                                      └────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 技术栈

#### 前端技术栈

| 技术 | 版本 | 用途 |
|------|------|------|
| React | 18.2+ | UI 框架 |
| TypeScript | 5.3+ | 类型系统 |
| Vite | 7.3+ | 构建工具 |
| TailwindCSS | 3.4+ | CSS 框架 |
| TanStack Query | 5.90+ | 数据缓存与同步 |
| react-i18next | 16.0+ | 国际化 |
| react-hook-form | 7.65+ | 表单管理 |
| zod | 4.1+ | 数据验证 |
| shadcn/ui | - | UI 组件库 |
| @dnd-kit | 6.3+ | 拖拽排序 |
| framer-motion | 12.23+ | 动画 |
| recharts | 3.5+ | 图表 |

#### 后端技术栈

| 技术 | 版本 | 用途 |
|------|------|------|
| Rust | 1.85+ | 系统编程语言 |
| Tauri | 2.8.2 | 桌面应用框架 |
| tokio | 1.0+ | 异步运行时 |
| rusqlite | 0.31+ | SQLite 数据库 |
| serde | 1.0+ | 序列化/反序列化 |
| reqwest | 0.12+ | HTTP 客户端 |
| axum | 0.7+ | HTTP 服务器 |
| hyper | 1.0+ | HTTP 协议 |

---

## 核心模块职责

### 前端核心模块

#### 组件层 (`src/components/`)

| 目录 | 职责 | 关键组件 |
|------|------|----------|
| `providers/` | 供应商管理 UI | ProviderList, AddProviderDialog, EditProviderDialog |
| `mcp/` | MCP 服务器管理 | UnifiedMcpPanel, McpFormModal, McpWizardModal |
| `prompts/` | 提示词管理 | PromptPanel, PromptFormModal, PromptListItem |
| `skills/` | Skills 管理 | SkillsPage, UnifiedSkillsPanel, SkillCard |
| `sessions/` | 会话管理 | SessionManagerPage, SessionItem |
| `proxy/` | 代理控制面板 | ProxyPanel, FailoverToggle, CircuitBreakerConfig |
| `settings/` | 应用设置 | SettingsPage, LanguageSettings, ThemeSettings |
| `usage/` | 用量统计 | UsageDashboard, ModelStatsTable, RequestLogTable |
| `universal/` | 统一供应商 | UniversalProviderPanel |
| `openclaw/` | OpenClaw 配置 | EnvPanel, ToolsPanel, AgentsDefaultsPanel |
| `deeplink/` | Deep Link 导入 | McpConfirmation, PromptConfirmation |
| `ui/` | 基础 UI 组件 | shadcn/ui 组件库 |

#### Hooks 层 (`src/hooks/`)

| 文件 | 职责 |
|------|------|
| `useProviderActions.ts` | 供应商增删改查、切换核心逻辑 |
| `useMcp.ts` | MCP 服务器 CRUD 操作封装 |
| `useProxyStatus.ts` | 代理状态监听 |
| `useSettings.ts` | 设置读取与保存 |
| `useOpenClaw.ts` | OpenClaw 健康检查 |
| `useSkills.ts` | Skills 安装/卸载/同步 |
| `usePromptActions.ts` | 提示词管理 |
| `useBackupManager.ts` | 备份管理 |

#### API 层 (`src/lib/api/`)

| 文件 | 职责 |
|------|------|
| `providers.ts` | 供应商 CRUD API 封装 |
| `mcp.ts` | MCP API 封装 |
| `prompts.ts` | Prompts API 封装 |
| `skills.ts` | Skills API 封装 |
| `proxy.ts` | 代理 API 封装 |
| `usage.ts` | 用量统计 API 封装 |
| `settings.ts` | 设置 API 封装 |
| `copilot.ts` | Copilot OAuth 认证 |
| `auth.ts` | 托管认证 API |

### 后端核心模块

#### Commands 层 (`src-tauri/src/commands/`)

| 文件 | 职责 |
|------|------|
| `provider.rs` | 供应商管理命令 |
| `mcp.rs` | MCP 管理命令 |
| `proxy.rs` | 代理控制命令 |
| `settings.rs` | 设置管理命令 |
| `skill.rs` | Skills 管理命令 |
| `session_manager.rs` | 会话管理命令 |
| `usage.rs` | 用量统计命令 |
| `auth.rs` | 认证命令 |
| `copilot.rs` | Copilot 认证命令 |
| `openclaw.rs` | OpenClaw 专属命令 |
| `deeplink.rs` | Deep Link 处理命令 |
| `import_export.rs` | 导入导出命令 |

#### Services 层 (`src-tauri/src/services/`)

| 文件 | 职责 |
|------|------|
| `provider/mod.rs` | 供应商核心服务 |
| `mcp/mod.rs` | MCP 服务 |
| `proxy/mod.rs` | 代理服务 |
| `skill/mod.rs` | Skills 服务 |
| `prompt/mod.rs` | Prompts 服务 |
| `usage_stats/mod.rs` | 用量统计服务 |
| `stream_check/mod.rs` | 流检查服务 |
| `speedtest/mod.rs` | 端点测速服务 |
| `webdav_sync/mod.rs` | WebDAV 同步服务 |
| `config.rs` | 配置管理服务 |

#### 数据库 DAO 层 (`src-tauri/src/database/dao/`)

| 文件 | 职责 |
|------|------|
| `providers.rs` | 供应商数据访问 |
| `mcp.rs` | MCP 数据访问 |
| `prompts.rs` | Prompts 数据访问 |
| `skills.rs` | Skills 数据访问 |
| `settings.rs` | 设置数据访问 |
| `proxy.rs` | 代理配置数据访问 |
| `failover.rs` | 故障转移队列 |
| `usage_rollup.rs` | 用量聚合 |

---

## 数据库设计

### 数据库概览

- **位置**：`~/.cc-switch/cc-switch.db`
- **引擎**：SQLite with Rusqlite
- **Schema 版本**：6

### 核心表结构

#### 1. providers 表

```sql
CREATE TABLE providers (
    id TEXT NOT NULL,
    app_type TEXT NOT NULL,          -- claude/codex/gemini/opencode/openclaw
    name TEXT NOT NULL,
    settings_config TEXT NOT NULL,    -- JSON 配置
    website_url TEXT,
    category TEXT,                     -- official/cn_official/cloud_provider/aggregator
    created_at INTEGER,
    sort_index INTEGER,
    notes TEXT,
    icon TEXT,
    icon_color TEXT,
    meta TEXT NOT NULL DEFAULT '{}',  -- JSON 元数据
    is_current BOOLEAN NOT NULL DEFAULT 0,
    in_failover_queue BOOLEAN NOT NULL DEFAULT 0,
    PRIMARY KEY (id, app_type)
);
```

#### 2. mcp_servers 表

```sql
CREATE TABLE mcp_servers (
    id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    server_config TEXT NOT NULL,      -- JSON 配置
    description TEXT,
    homepage TEXT,
    docs TEXT,
    tags TEXT NOT NULL DEFAULT '[]',
    enabled_claude BOOLEAN NOT NULL DEFAULT 0,
    enabled_codex BOOLEAN NOT NULL DEFAULT 0,
    enabled_gemini BOOLEAN NOT NULL DEFAULT 0,
    enabled_opencode BOOLEAN NOT NULL DEFAULT 0
);
```

#### 3. prompts 表

```sql
CREATE TABLE prompts (
    id TEXT NOT NULL,
    app_type TEXT NOT NULL,
    name TEXT NOT NULL,
    content TEXT NOT NULL,
    description TEXT,
    enabled BOOLEAN NOT NULL DEFAULT 1,
    created_at INTEGER,
    updated_at INTEGER,
    PRIMARY KEY (id, app_type)
);
```

#### 4. skills 表

```sql
CREATE TABLE skills (
    id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    description TEXT,
    directory TEXT NOT NULL,
    repo_owner TEXT,
    repo_name TEXT,
    repo_branch TEXT DEFAULT 'main',
    readme_url TEXT,
    enabled_claude BOOLEAN NOT NULL DEFAULT 0,
    enabled_codex BOOLEAN NOT NULL DEFAULT 0,
    enabled_gemini BOOLEAN NOT NULL DEFAULT 0,
    enabled_opencode BOOLEAN NOT NULL DEFAULT 0,
    installed_at INTEGER NOT NULL DEFAULT 0
);
```

#### 5. proxy_config 表

```sql
CREATE TABLE proxy_config (
    app_type TEXT PRIMARY KEY,
    proxy_enabled INTEGER NOT NULL DEFAULT 0,
    listen_address TEXT NOT NULL DEFAULT '127.0.0.1',
    listen_port INTEGER NOT NULL DEFAULT 15721,
    enable_logging INTEGER NOT NULL DEFAULT 1,
    enabled INTEGER NOT NULL DEFAULT 0,
    auto_failover_enabled INTEGER NOT NULL DEFAULT 0,
    max_retries INTEGER NOT NULL DEFAULT 3,
    streaming_first_byte_timeout INTEGER NOT NULL DEFAULT 60,
    streaming_idle_timeout INTEGER NOT NULL DEFAULT 120,
    non_streaming_timeout INTEGER NOT NULL DEFAULT 600,
    circuit_failure_threshold INTEGER NOT NULL DEFAULT 4,
    circuit_success_threshold INTEGER NOT NULL DEFAULT 2,
    circuit_timeout_seconds INTEGER NOT NULL DEFAULT 60,
    circuit_error_rate_threshold REAL NOT NULL DEFAULT 0.6,
    circuit_min_requests INTEGER NOT NULL DEFAULT 10
);
```

#### 6. proxy_request_logs 表

```sql
CREATE TABLE proxy_request_logs (
    request_id TEXT PRIMARY KEY,
    provider_id TEXT NOT NULL,
    app_type TEXT NOT NULL,
    model TEXT NOT NULL,
    input_tokens INTEGER NOT NULL DEFAULT 0,
    output_tokens INTEGER NOT NULL DEFAULT 0,
    cache_read_tokens INTEGER NOT NULL DEFAULT 0,
    cache_creation_tokens INTEGER NOT NULL DEFAULT 0,
    total_cost_usd TEXT NOT NULL DEFAULT '0',
    latency_ms INTEGER NOT NULL,
    status_code INTEGER NOT NULL,
    error_message TEXT,
    created_at INTEGER NOT NULL
);
```

#### 7. model_pricing 表

```sql
CREATE TABLE model_pricing (
    model_id TEXT PRIMARY KEY,
    display_name TEXT NOT NULL,
    input_cost_per_million TEXT NOT NULL,
    output_cost_per_million TEXT NOT NULL,
    cache_read_cost_per_million TEXT NOT NULL DEFAULT '0',
    cache_creation_cost_per_million TEXT NOT NULL DEFAULT '0'
);
```

### Schema 迁移策略

- **版本控制**：通过 `PRAGMA user_version` 管理
- **当前版本**：6
- **迁移方向**：支持从 v0 到 v6 的逐步迁移
- **备份机制**：每次迁移前自动备份数据库

---

## 前端架构

### 状态管理

前端使用 **TanStack Query** 进行服务端状态管理，结合 React Context 管理 UI 状态。

```typescript
// 查询配置 (src/lib/query/queryClient.ts)
export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 1000 * 60 * 5,  // 5 分钟过期
      gcTime: 1000 * 60 * 30,    // 30 分钟垃圾回收
      retry: 1,
    },
  },
});
```

### 核心类型定义

```typescript
// src/types.ts

// 应用类型
type AppId = "claude" | "codex" | "gemini" | "opencode" | "openclaw";

// 供应商类型
interface Provider {
  id: string;
  name: string;
  settingsConfig: Record<string, any>;
  category?: ProviderCategory;
  sortIndex?: number;
  meta?: ProviderMeta;
}

// MCP 服务器
interface McpServer {
  id: string;
  name: string;
  server: McpServerSpec;
  apps: McpApps;
}

// Skills
interface InstalledSkill {
  id: string;
  name: string;
  directory: string;
  apps: SkillApps;
}
```

### 国际化

```typescript
// src/i18n/index.ts
import i18n from 'i18next';
import { initReactI18next } from 'react-i18next';
import en from './locales/en.json';
import zh from './locales/zh.json';
import ja from './locales/ja.json';

i18n
  .use(initReactI18next)
  .init({
    resources: { en: { translation: en }, zh: { translation: zh }, ja: { translation: ja } },
    lng: 'zh',
    fallbackLng: 'en',
  });
```

---

## 后端架构

### 应用入口

```rust
// src-tauri/src/lib.rs
#[cfg_attr(mobile, tauri::mobile_entry_point)]
pub fn run() {
    tauri::Builder::default()
        .plugin(tauri_plugin_deep_link::init())
        .plugin(tauri_plugin_process::init())
        .plugin(tauri_plugin_dialog::init())
        .setup(|app| {
            // 初始化数据库
            let db = Database::init()?;
            // 注册命令
            app.manage(AppState::new(db));
            Ok(())
        })
        .invoke_handler(tauri::generate_handler![...])
        .run();
}
```

### 核心数据结构

```rust
// src-tauri/src/app_config.rs

// 应用类型枚举
pub enum AppType {
    Claude,
    Codex,
    Gemini,
    OpenCode,
    OpenClaw,
}

// MCP 服务器应用状态
pub struct McpApps {
    pub claude: bool,
    pub codex: bool,
    pub gemini: bool,
    pub opencode: bool,
}

// Skills 应用状态
pub struct SkillApps {
    pub claude: bool,
    pub codex: bool,
    pub gemini: bool,
    pub opencode: bool,
}
```

### 全局状态管理

```rust
// src-tauri/src/store.rs
pub struct AppState {
    pub db: Arc<Database>,
    pub proxy_service: ProxyService,
}

// Tauri 状态注入
app.manage(AppState::new(db));
```

---

## 代理服务模块

### 代理架构

代理服务是 CC Switch 的核心功能之一，提供本地 HTTP 代理，支持多 Provider 故障转移。

```
┌──────────────────────────────────────────────────────────────────────┐
│                        Proxy Service Architecture                      │
├──────────────────────────────────────────────────────────────────────┤
│                                                                       │
│   Client Request ──► Server ──► Router ──► Provider Adapter          │
│                                       │                              │
│                                       ▼                              │
│                              ┌─────────────────┐                    │
│                              │ Circuit Breaker  │                    │
│                              │ + Failover Queue │                   │
│                              └─────────────────┘                    │
│                                       │                              │
│                                       ▼                              │
│                              ┌─────────────────┐                    │
│                              │ Usage Logger    │                    │
│                              │ + Response Proc │                    │
│                              └─────────────────┘                    │
│                                       │                              │
│                                       ▼                              │
│                              Upstream Provider                       │
│                                                                       │
└──────────────────────────────────────────────────────────────────────┘
```

### 核心组件 (`src-tauri/src/proxy/`)

| 文件 | 职责 |
|------|------|
| `server.rs` | HTTP 服务器，监听本地请求 |
| `router.rs` | 请求路由，选择目标 Provider |
| `providers/mod.rs` | Provider 适配器（Claude/Codex/Gemini） |
| `circuit_breaker.rs` | 熔断器，防止级联故障 |
| `failover_switch.rs` | 故障转移逻辑 |
| `response_handler.rs` | 响应处理（流式/非流式） |
| `usage/calculator.rs` | 用量计算 |
| `thinking_rectifier.rs` | 思维预算修正 |
| `body_filter.rs` | 响应体过滤 |

### 代理配置

```rust
// 代理服务器配置
pub struct ProxyConfig {
    pub listen_address: String,        // 监听地址
    pub listen_port: u16,               // 监听端口
    pub max_retries: u32,               // 最大重试次数
    pub circuit_failure_threshold: u32,  // 熔断失败阈值
    pub circuit_success_threshold: u32, // 熔断恢复成功数
    pub circuit_timeout_secs: u64,       // 熔断超时
    pub streaming_timeout: u64,          // 流式超时
    pub non_streaming_timeout: u64,      // 非流式超时
}
```

---

## 依赖关系

### 前端依赖 (package.json)

```json
{
  "dependencies": {
    "@tauri-apps/api": "^2.8.0",
    "@tauri-apps/plugin-*": "^2.0.0",
    "@tanstack/react-query": "^5.90.3",
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "i18next": "^25.5.2",
    "react-hook-form": "^7.65.0",
    "zod": "^4.1.12",
    "recharts": "^3.5.1"
  }
}
```

### 后端依赖 (Cargo.toml)

```toml
[dependencies]
tauri = { version = "2.8.2", features = ["tray-icon", "protocol-asset"] }
serde = { version = "1.0", features = ["derive"] }
serde_json = { version = "1.0", features = ["preserve_order"] }
rusqlite = { version = "0.31", features = ["bundled"] }
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
reqwest = { version = "0.12", features = ["rustls-tls", "json", "stream"] }
axum = "0.7"
hyper = { version = "1.0", features = ["full"] }
chrono = { version = "0.4", features = ["serde"] }
uuid = { version = "1.11", features = ["v4"] }
```

---

## 项目运行方式

### 环境要求

| 组件 | 版本要求 |
|------|----------|
| Node.js | 18+ |
| pnpm | 8+ |
| Rust | 1.85+ |
| Tauri CLI | 2.8+ |

### 开发命令

```bash
# 安装依赖
pnpm install

# 开发模式（热重载）
pnpm dev

# 类型检查
pnpm typecheck

# 代码格式化
pnpm format

# 运行前端测试
pnpm test:unit

# 构建应用
pnpm build
```

### Rust 后端开发

```bash
cd src-tauri

# 格式化代码
cargo fmt

# Clippy 检查
cargo clippy

# 运行测试
cargo test

# 构建调试版本
cargo build --debug
```

### 项目配置目录

| 用途 | 路径 |
|------|------|
| 数据库 | `~/.cc-switch/cc-switch.db` |
| 设置 | `~/.cc-switch/settings.json` |
| 日志 | `~/.cc-switch/logs/cc-switch.log` |
| 备份 | `~/.cc-switch/backups/` |
| Skills | `~/.cc-switch/skills/` |

### Tauri 配置

```json
// src-tauri/tauri.conf.json
{
  "productName": "CC Switch",
  "version": "3.12.3",
  "identifier": "com.ccswitch.desktop",
  "build": {
    "devtools": true
  }
}
```

---

## 关键设计模式

### 1. SSOT (Single Source of Truth)

- 所有配置数据存储在 SQLite 数据库
- Live 配置文件作为只读引用
- 编辑时从 Live 回填，切换时写入 Live

### 2. 原子写入

- 使用临时文件 + 重命名模式
- 防止意外中断导致配置损坏
- 自动备份机制

### 3. 分层架构

```
Commands (API) → Services (业务) → DAO (数据访问) → Database
```

### 4. 并发安全

- 数据库连接使用 Mutex 包装
- 异步操作使用 tokio 运行时
- 事件驱动状态同步

---

## 附录：文件结构

```
cc-switch/
├── src/                              # 前端 (React + TypeScript)
│   ├── components/
│   │   ├── providers/                 # 供应商管理
│   │   ├── mcp/                     # MCP 面板
│   │   ├── prompts/                 # Prompts 管理
│   │   ├── skills/                  # Skills 管理
│   │   ├── sessions/                # 会话管理
│   │   ├── proxy/                   # 代理面板
│   │   ├── openclaw/                # OpenClaw 配置
│   │   ├── settings/                # 设置页面
│   │   ├── deeplink/                # Deep Link
│   │   ├── universal/               # 统一供应商
│   │   ├── usage/                   # 用量统计
│   │   └── ui/                      # shadcn/ui 组件
│   ├── hooks/                        # 自定义 Hooks
│   ├── lib/
│   │   ├── api/                     # Tauri API 封装
│   │   ├── query/                   # TanStack Query 配置
│   │   └── utils/                   # 工具函数
│   ├── i18n/                        # 国际化
│   ├── config/                      # 预设配置
│   └── types/                       # 类型定义
├── src-tauri/                       # 后端 (Rust)
│   └── src/
│       ├── commands/                 # Tauri 命令
│       ├── services/                 # 业务服务
│       ├── database/                # 数据库层
│       │   ├── dao/                 # 数据访问对象
│       │   ├── schema.rs           # 表结构
│       │   ├── migration.rs         # 迁移逻辑
│       │   └── backup.rs            # 备份
│       ├── proxy/                   # 代理服务
│       ├── session_manager/         # 会话管理
│       ├── deeplink/               # Deep Link
│       └── app_config.rs            # 应用配置
├── tests/                           # 前端测试
├── docs/                            # 用户文档
└── assets/                         # 静态资源
```
