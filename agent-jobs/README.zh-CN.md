# agent-jobs

[English](./README.md) | 简体中文

用于在终端中统一监控与管理 AI 编程 Agent 所创建后台服务的 TUI 仪表盘。

面向日常使用 Claude Code、Cursor、Copilot、OpenClaw 等 AI 编程助手的开发者——这些工具经常会在后台拉起常驻进程、定时任务和系统服务，时间一长很容易失控。`agent-jobs` 提供单一视图，让你看清本机跑着什么服务、它从哪来，并直接控制它们。

## 功能特性

### 四路并发数据源

`agent-jobs` 同时聚合以下 4 类服务来源：

| 来源 | 捕获内容 | 实现方式 |
|------|---------|---------|
| **Registered（已登记）** | AI 编程会话期间创建的服务 | PostToolUse Hook 自动识别服务创建模式 |
| **Live（实时端口）** | 当前正在监听端口的运行中进程 | `lsof -i -P -n -sTCP:LISTEN` 扫描 |
| **Cron（定时任务）** | Claude Code 定时任务 | 读取 `~/.claude/scheduled_tasks.json` |
| **Launchd（系统代理）** | macOS LaunchAgent 服务 | 通过 `plutil` 扫描 `~/Library/LaunchAgents/*.plist` |

### 检测规则（17 种模式）

PostToolUse Hook 覆盖两类工具共 **17 种常见后台服务启动模式**：

**Bash 命令：**

| 模式 | 示例 |
|------|------|
| `launchctl load/bootstrap` | `launchctl load ~/Library/LaunchAgents/com.app.plist` |
| `pm2 start` | `pm2 start server.js` |
| `systemctl enable/start` | `systemctl start my-service` |
| `docker run -d` | `docker run -d --name api nginx` |
| `docker-compose up -d` | `docker-compose up -d` |
| `uvicorn` / `gunicorn` | `uvicorn app:main --port 8000` |
| `flask run` | `flask run --port 5000` |
| `npx serve/http-server` | `npx serve ./dist` |
| `next/nuxt/vite dev/start` | `next dev --port 3000` |
| `nohup ... &` | `nohup node worker.js &` |
| `node script.js` | `node server.js`（伴随服务监听输出） |
| `python script.py` | `python api.py`（伴随服务监听输出） |
| `deno run` / `bun run` | `deno run --allow-net server.ts` |

**文件写入（Write/Edit）：**

| 模式 | 示例 |
|------|------|
| `*.plist` | 创建 launchd plist 文件 |
| `docker-compose.yml` | 编写 compose 编排文件 |
| `*.service` | 创建 systemd 服务单元文件 |

### 仪表盘界面

- **标签页筛选** —— All / Registered / Live / Active / Errors，实时显示数量
- **9 列表格** —— Status、Service、Agent、Source、Schedule、Last Run、Result、Created
- **行内详情展开** —— 展开任意一行查看完整命令、所属项目、端口、PID、调度规则与运行历史
- **自动刷新** —— 监听 `jobs.json`、`hidden.json`、`scheduled_tasks.json`（300ms 防抖）；每 10 秒重扫一次实时端口进程
- **全屏备用屏幕** —— 干净的 TUI 画布，退出时完整还原终端内容（类似 `htop`）

### 交互操作

| 按键 | 操作 | 作用范围 |
|------|------|---------|
| `s` | **停止**（需 y/n 二次确认） | Registered：标记为 stopped；Live：发送 SIGTERM；Launchd：执行 `launchctl stop` |
| `x` | 从仪表盘**隐藏** | 写入 `~/.agent-jobs/hidden.json`；已登记任务同时从 `jobs.json` 移除 |

### Agent 来源识别

自动推断服务由哪款 AI 工具创建：

| Agent | 识别规则 |
|-------|---------|
| Claude Code | 命令包含 `"claude"` |
| Cursor | 命令包含 `"cursor"` |
| GitHub Copilot | 命令包含 `"copilot"` |
| OpenClaw | 命令包含 `"openclaw"` 或 `"claw"` |
| Manual | 未匹配到上述工具时的兜底分类 |

## 安装

```bash
npm install -g agent-jobs
```

`postinstall` 脚本会自动将 PostToolUse Hook 注入 `~/.claude/settings.json`；卸载时 `preuninstall` 会自动清理。

### 环境要求

- Node.js >= 18
- macOS（用于 launchd 扫描；其余能力跨平台可用）

## 使用方式

```bash
# 启动 TUI 仪表盘（默认命令）
agent-jobs

# 以纯文本非交互方式列出已登记任务
agent-jobs list

# 手动安装 / 卸载 PostToolUse Hook
agent-jobs setup
agent-jobs teardown

# 查看版本
agent-jobs --version

# 查看帮助
agent-jobs help
```

### 快捷键

| 按键 | 操作 |
|------|------|
| `q` | 退出 |
| `r` | 手动刷新 |
| `d` / `Enter` | 展开 / 收起详情 |
| `Esc` | 关闭详情 |
| `s` | 停止服务（带确认） |
| `x` | 隐藏服务 |
| `Up` / `Down` | 上下选择任务 |
| `Left` / `Right` | 切换标签页 |

## 架构设计

```
┌─────────────────────────────────────────────────────────┐
│  CLI Entry (cli/index.ts)                               │
│  setup | teardown | detect | dashboard | list | help    │
└───────────┬─────────────────────────┬───────────────────┘
            │                         │
   ┌────────▼────────┐      ┌────────▼────────┐
   │  PostToolUse     │      │  TUI Dashboard   │
   │  Hook Pipeline   │      │  (Ink + React)   │
   │                  │      │                  │
   │  detect.ts       │      │  app.tsx         │
   │  17 patterns     │      │  components/     │
   │  atomic write    │      │    header        │
   │  file lock       │      │    tab-bar       │
   └────────┬─────────┘      │    job-table     │
            │                │    job-detail    │
            │                │    footer        │
   ┌────────▼─────────┐      └────────┬─────────┘
   │ ~/.agent-jobs/    │               │
   │   jobs.json       │◄──────────────┤ fs.watch
   │   hidden.json     │               │
   └──────────────────┘      ┌────────▼─────────┐
                             │  Data Loader      │
                             │  loader.ts        │
                             │                   │
                             │  4 parallel scans: │
                             │  ├ registered     │
                             │  ├ live (lsof)    │
                             │  ├ cron (claude)  │
                             │  └ launchd (plist)│
                             └───────────────────┘
```

### 数据流

1. **Hook 登记**：Claude Code 执行 Bash / Write / Edit 工具后，PostToolUse Hook（`detect.ts`）经 stdin 接收输入输出，按 17 种特征规则匹配，通过文件锁与原子写入将发现的服务追加至 `~/.agent-jobs/jobs.json`。
2. **仪表盘加载**：启动时（及之后每 10 秒）并行执行 4 路扫描——读取 `jobs.json`、通过 `lsof` 扫描实时 TCP 监听端口、读取 `~/.claude/scheduled_tasks.json`、扫描 `~/Library/LaunchAgents/*.plist`。
3. **响应式更新**：`fs.watch` 监听 `jobs.json`、`hidden.json` 与 `scheduled_tasks.json`（300ms 防抖），有改动即触发刷新。

### 关键设计取舍

- **原子写入** —— 所有 JSON 写入均采用“写临时文件再 rename”策略，避免并发损坏。
- **文件锁** —— 检测 Hook 使用独占锁文件（`jobs.lock`）与过期锁回收，避免多次 Hook 并发竞态。
- **备用屏幕缓冲** —— TUI 启动时切入 `\x1b[?1049h`，在退出或收到 SIGINT/SIGTERM 时恢复终端。
- **优雅降级** —— 任意单路扫描异常时返回 `[]`，不会拖垮整个仪表盘。
- **极简运行时依赖** —— 运行期仅依赖 `ink` 与 `react`，所有扫描直接基于 Node.js 内置能力与系统命令。

## 项目结构

```
agent-jobs/
├── src/
│   ├── cli/
│   │   ├── index.ts          CLI 路由（setup/teardown/detect/dashboard/list/help）
│   │   ├── detect.ts         PostToolUse Hook：规则匹配与服务登记
│   │   ├── setup.ts          向 ~/.claude/settings.json 注入 Hook
│   │   └── setup.test.ts     安装/卸载测试
│   ├── components/
│   │   ├── header.tsx        带状态计数的顶部栏
│   │   ├── tab-bar.tsx       标签筛选栏（All/Registered/Live/Active/Errors）
│   │   ├── job-table.tsx     表头与任务行
│   │   ├── job-detail.tsx    可展开的行内详情面板
│   │   └── footer.tsx        底部快捷键提示
│   ├── app.tsx               主 App 组件（状态、键盘事件、布局）
│   ├── app.test.tsx          App 组件测试
│   ├── index.tsx             Ink 渲染入口与备用屏幕设置
│   ├── ink-instance.ts       共享 Ink 实例引用
│   ├── loader.ts             数据加载与 fs.watch 监听
│   ├── loader.test.ts        Loader 测试
│   ├── scanner.ts            实时进程 / Claude 定时任务 / launchd 扫描器
│   ├── scanner.test.ts       Scanner 测试
│   ├── store.ts              原子持久化（jobs.json、hidden.json）
│   ├── store.test.ts         Store 测试
│   ├── types.ts              TypeScript 类型与常量
│   ├── utils.ts              格式化辅助函数（时间、cron、名称、图标）
│   ├── utils.test.ts         Utils 测试
│   ├── fixtures.ts           共享测试样例
│   └── job-table.test.tsx    JobTable 组件测试
├── package.json
├── tsconfig.json             严格 TypeScript 配置（ES2022、NodeNext）
├── tsup.config.ts            双目标构建：CLI（带 shebang）+ TUI 入口
├── vitest.config.ts          测试配置（85% 覆盖率门槛）
├── CHANGELOG.md
└── CONTRIBUTING.md
```

## 技术栈

| 层级 | 技术 |
|------|------|
| **运行时** | Node.js >= 18，ES Modules |
| **语言** | TypeScript（严格模式，禁用 `any`） |
| **UI 框架** | [Ink](https://github.com/vadimdemedes/ink) 5（面向终端的 React） |
| **React** | React 18（函数式组件、Hooks） |
| **构建** | [tsup](https://github.com/egoist/tsup)（ESM、sourcemap、类型声明） |
| **测试** | [Vitest](https://vitest.dev/) + [ink-testing-library](https://github.com/vadimdemedes/ink-testing-library) |
| **覆盖率** | v8 provider，语句/行/函数 85%，分支 75% |

## 本地开发

```bash
git clone https://github.com/MashellHan/agent-jobs.git
cd agent-jobs
npm install

npm run dev            # 使用 tsx 的监听开发模式
npm run build          # 通过 tsup 构建生产包
npm test               # 运行测试
npm run test:watch     # 监听模式运行测试
npm run test:coverage  # 生成覆盖率报告
```

### 构建产物

`tsup` 输出两个构建目标：

1. **`dist/cli/index.js`** + **`dist/cli/detect.js`** —— 带 `#!/usr/bin/env node` shebang 的 CLI 入口
2. **`dist/index.js`** —— TUI 入口（无 shebang，由 CLI 路由导入）

## 数据存储

全部本地数据存放在 `~/.agent-jobs/`：

| 文件 | 用途 |
|------|------|
| `jobs.json` | 已登记的服务（由 PostToolUse Hook 捕获） |
| `hidden.json` | 用户手动隐藏的服务 ID 列表 |
| `jobs.lock` | Hook 并发写入时的独占锁文件 |

## 许可

MIT
