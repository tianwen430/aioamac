# AIOA 协同工作台（AIOA Workbench）

> 一个**纯本地**的桌面应用：填自己的 API Key，选模型，与模型流式对话；Agent 可在本机读写文件、调用 MCP 工具。同时把「AI 协同工作流_可复制套件」的 8 工位工作流做成了一键安装、需求投递、指令复制和**内置循环监听**的控制台。
>
> **不登录、不中转、不收费。** 所有请求由你的电脑直接发往模型服务商。

当前版本：**v2.4.1**（Windows / macOS）

---

## 功能一览

### 本地 AI 对话
- 内置 DeepSeek / OpenAI / Anthropic / Gemini / 智谱 / 阿里百炼 / Moonshot / 硅基流动 / OpenRouter / Ollama 十家服务商，也支持自定义（OpenAI 兼容或 Anthropic 原生协议）。
- 流式输出；API Key 默认只存内存，勾选「记住」后才用系统加密（DPAPI）落盘，可一键清除。
- Agent 自带本地文件工具：读 / 列 / 搜索 / 写 / 编辑，全部限定在指定的「工作区」目录内。
- 权限三档：`只读` / `询问`（默认，写入前弹窗确认）/ `自动`；`运行命令` 默认关闭，需单独开启。
- 手动「压缩历史」：消息超过 10 条后可把较早消息摘要成背景、保留最近 8 条，摘要失败不改动原历史。

### 8 工位协同工作流
把「多 AI 分工」变成文件驱动的一条流水线：

```
人类 → 总控 → 实施布置 → 高级代码 / 代码员工 / 美工 → Debug → 部署 → 人类
```

- **标准模式**：8 工位模板只读、不可改，出问题好排查。
- **自定义模式（v2.0+）**：核心 4 人固定，03 部门经理 / 08 顾问可开关，06 设计 / 07 运维不带，最多新增 3 个角色；职责包经 AI 规范化 + 校验 + diff 确认后生成角色卡，可导出/导入模板。
- **内置循环监听**：工作台自己就是工位窗口——没有文件时 **0 模型调用**，有文件才交给 Agent 处理，处理完自动继续。
- **MCP 支持**：可导入工作流自带的 `file-watcher`，也可手动添加任意本地 stdio 服务；工具以 `mcp_服务名_工具名` 形式进入 Agent。
- 需求投递、汇报终端、快捷指令（角色卡+上班 / 上班 / 下班 / 暂停全部 / 恢复全局 等）一键复制。

---

## 快速开始

### 方式一：直接用打包好的程序（推荐）

| 平台 | 文件 | 说明 |
|---|---|---|
| Windows 单文件 | `AIOA-Workbench-2.4.1-portable.exe` | 一个文件走天下，双击即用 |
| Windows 目录版 | `win-unpacked\AIOA Workbench.exe` | 整个 `win-unpacked` 文件夹一起拷走 |
| macOS | `AIOA-Workbench-2.4.1-mac-<arch>.dmg` / `.zip` | 见下方「macOS 安装包」 |

Windows 程序在本仓库的 **Releases** 页面下载；macOS 未签名，按下方说明打开即可。

### 方式二：从源码运行

```bash
# 环境：Windows 10/11 x64 或 macOS 11+，Node.js 22 推荐
npm ci            # 已配置 npmmirror 镜像，无需科学上网
npm start         # 开发运行
```

其他命令：

```bash
npm test          # 离线测试（26 项：规范化/自定义拓扑/校验/MCP/监听循环）
npm run smoke     # 自动 UI 冒烟，截图在 test/*.png
npm run pack      # 产出目录版 exe
npm run build     # 产出 portable 单文件 exe
```

MCP 类工具需要本机 Python 3.10+（应用会自检并给出 `pip install mcp watchdog` 命令；不装也能用内置监听）。

---

## macOS 安装包

macOS 安装包（dmg / zip）必须在 macOS 上打包。两种方式：

**A. 用 GitHub Actions 免费打包（推荐，无需 Mac）**

1. 在本仓库点 **Actions → build-mac → Run workflow**（或推送 `v*` 标签自动触发）。
2. 等 10–20 分钟，在运行结果的 **Artifacts** 里按芯片下载：
   - `AIOA-Workbench-mac-arm64`：Apple Silicon（M 系列）
   - `AIOA-Workbench-mac-x64`：Intel Mac
3. 包内含 dmg / zip 与 `SHA256SUMS-mac.txt`。

**B. 借一台 Mac 本地打包**

```bash
npm ci
npm run build:mac          # 同时构建 x64 + arm64
npm run build:mac:arm64    # Apple Silicon
npm run build:mac:x64      # Intel
```

产物在 `release/`。Mac 用户首次打开（未签名/未公证）：

```bash
xattr -dr com.apple.quarantine "/Applications/AIOA Workbench.app"
bash scripts/verify-mac.sh "/Applications/AIOA Workbench.app"   # 若提示"已损坏"
```

更多排错见 [`docs/打包与Mac版说明.md`](docs/打包与Mac版说明.md)。

---

## 文档

- [`使用说明.md`](使用说明.md) — 完整使用说明：运行、对话、工作流、MCP 与循环监听、自定义工作流、数据位置、打包分发。
- [`docs/角色与流程配置方案.md`](docs/角色与流程配置方案.md) — 角色/流程配置的设计方案与已定决策（P1–P3 实施状态）。
- [`docs/打包与Mac版说明.md`](docs/打包与Mac版说明.md) — 打包、签名、Gatekeeper 排错、体积说明。
- 随应用分发的套件副本在 `assets/kit/`：协议总纲、8 张角色卡、操作手册、工具脚本、消息模板。

---

## 目录结构

```
.
├── main/                  # Electron 主进程：Agent、MCP、文件工具、监听、工作流引擎
├── renderer/              # 界面：index.html / styles.css / js / vendor
├── assets/
│   ├── icon.*             # 应用图标（png/ico/icns）
│   └── kit/               # 随应用分发的「工作流套件」副本
├── docs/                  # 设计与打包文档
├── scripts/               # 打包辅助脚本（after-pack / verify-mac）
├── test/                  # 离线测试与 UI 冒烟截图
├── .github/workflows/     # build-mac.yml：GitHub Actions 打包 macOS 安装包
├── package.json
└── 使用说明.md
```

---

## 数据与安全

- 设置 / 对话：应用数据目录（设置页「关于」里有完整路径）。
- API Key：默认不落盘；勾选「记住」后加密存于 `secrets.json`，绑定本机账户，换机器无法解密。
- 工作流：你选择的根目录；随应用的套件副本在安装包 `resources/kit`。
- 代码已打进 `app.asar`，并启用 Electron fuses（禁止把 exe 当 Node 运行、禁止调试注入、asar 完整性校验），打包版禁用 DevTools。**asar 不是加密**，详见使用说明的「代码保护」一节。

---

## License

MIT © AIOA
