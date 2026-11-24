---
author: Explorer
pubDatetime: 2026-10-22T01:19:00.000Z
modDatetime: 2026-11-24T14:31:01.793Z
title: Google Antigravity 与 Gemini 全平台完全架构配置与运维手册 (v4.0)
featured: false
draft: false
tags:
  - Antigravity
  - Gemini
  - Architecture
  - WSL
  - 代理自愈
  - ContextMeter
  - ScheduledSidecar
description: 涵盖 Antigravity 2.34+ 客户端、CLI、WSL 原生集成、免 TUN 代理透明注入、三大 ASAR 增强插件首次安装与退出即愈、遥测阻断、Gemini ASAR 熔丝保护，以及跨机复刻 12 项闭环定时自愈体系的完全版技术手册。
---

> **文档版本**：v4.0（2026 年 11 月 · 12 项闭环自愈、三大插件零基础跨机复刻、遥测阻断与 Gemini Fuse 熔丝保护完全版）  
> **核心原则**：免开虚拟网卡（TUN 模式）、零全局系统环境污染、点击官方原生图标即开即用、三大 ASAR 插件（汉化 / 顶部上下文速率 / 底部能量胶囊）共存热更、**退出即愈无感注入（绝不强杀正在运行的对话）**、**桌面绝对零干扰（严禁在桌面创建多余可执行脚本，所有运维脚本 100% 收敛在后台目录）**。

> [!IMPORTANT]
> **跨机复刻与脱敏说明**：本文档严格遵循工程脱敏规范，所有脚本与配置均采用 `%LOCALAPPDATA%`、`%USERPROFILE%` 及动态环境变量自适应解析，无任何本机硬编码用户名或私有路径。即使目标机器此前**从未安装过任何 Antigravity 增强插件**，按照本文档第五篇与第八篇即可一键拉取全部插件并完成与主力机完全一致的 12 项定时自愈环境复刻。

## 目录

- [第一篇：全景架构概览与三大产品形态定位](#第一篇全景架构概览与三大产品形态定位)
- [第二篇：反重力桌面端（Antigravity App）免 TUN 代理注入、全入口加固与每日定时巡检](#第二篇反重力桌面端antigravity-app免-tun-代理注入全入口加固与每日定时巡检)
  - [2.4 客户端每日定时巡检自愈自动化（Antigravity Scheduled Sidecar v4.0）](#24-客户端每日定时巡检自愈自动化antigravity-scheduled-sidecar-v40)
- [第三篇：反重力 2.16+ / 2.22+ WSL 模式黑屏根因剖析与无感代理注入自愈方案](#第三篇反重力-216--222-wsl-模式黑屏根因剖析与无感代理注入自愈方案)
- [第四篇：Antigravity CLI (`agy`) Windows 配置、静默自启与手机远程控制](#第四篇antigravity-cli-agy-windows-配置静默自启与手机远程控制)
- [第五篇：三大 ASAR 增强插件全套首次安装、共存协同与「退出即愈」机制](#第五篇三大-asar-增强插件全套首次安装共存协同与退出即愈机制)
- [第六篇：官方 Google Gemini 独立桌面端（Gemini Desktop App）专题](#第六篇官方-google-gemini-独立桌面端gemini-desktop-app专题)
- [第七篇：Antigravity 遥测偷跑拦截自愈与版本定向已知问题追踪体系](#第七篇antigravity-遥测偷跑拦截自愈与版本定向已知问题追踪体系)
- [第八篇：跨机一键复刻部署全流程、中央引擎源码与应急自愈速查](#第八篇跨机一键复刻部署全流程中央引擎源码与应急自愈速查)

---

## 第一篇：全景架构概览与三大产品形态定位

在 Google 的 Agentic 生态中，目前存在三大主要形态，它们各自独立运行、数据互不冲突：

```text
┌────────────────────────────────────────────────────────────────────────┐
│                        Google 智能体开发生态                           │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
       ┌────────────────────────────┼────────────────────────────┐
       ▼                            ▼                            ▼
【形态一：Antigravity 桌面端】   【形态二：Antigravity CLI (`agy`)】 【形态三：Gemini 桌面端】
• 官方独立客户端 (Electron)       • 纯终端命令行 / 手机远程控制     • 独立 Web 客户端 (Electron)
• 运行核心：language_server.exe   • 运行核心：agy.exe (Go编写)     • 访问：gemini.google.com
• 数据目录：~/.gemini/antigravity  • 数据：~/.gemini/antigravity-cli • 数据：%LOCALAPPDATA%\Google\Gemini
```

### 1.1 核心网络通信链路与痛点
在中国大陆网络环境下使用上述产品时，面临共同的痛点：
1. **不想开虚拟网卡（TUN 模式）**：TUN 模式接管整机三层流量，开销大，且容易与 WSL2、Docker、VMware 网卡产生 IP 路由冲突；
2. **不想污染全局环境变量**：若在 Windows 系统设置中配置全局 `HTTP_PROXY`，会导致终端 Git、Pip、内网穿透全部受到波及；
3. **Go 语言网络库的“盲区”**：负责对外通信的后台核心程序均由 Go 语言编译。**Go 运行时根本不读取 Windows 注册表的系统代理设置**，仅读取当前进程的环境变量（`HTTP_PROXY` / `HTTPS_PROXY`）。单纯在代理软件中打开“系统代理”开关无法生效。

### 1.2 仓库与项目级配置路径规范演进（2.17.0+ 架构升级）
从 Antigravity 2.17.0 起，项目级与仓库级的定制化配置路径正式规范化：
- **新版官方配置路径**：`/.gemini/config.json`（或全局 `~/.gemini/config.json`）；
- **旧版废弃路径**：`.agents/settings.json`（已彻底停止读取，原有的 `personal_customization_dir` 等配置需手动迁入新配置中）。


---

## 第二篇：反重力桌面端（Antigravity App）免 TUN 代理注入与全入口加固

### 2.1 解决方案设计：进程级局部隔离注入器
为了兼顾“零全局污染”与“无感原生启动”，我们设计了**基于 Windows 原生静默宿主（`wscript.exe`）的局部代理注入器**。

```text
用户点击桌面/任务栏/开始菜单图标
              │
              ▼
Windows 调用原生无窗口引擎 wscript.exe (零黑框闪烁)
              │
              ▼
执行独立持久化脚本 launcher.vbs
              │
              ├─► 1. 在【当前进程内存】临时写入环境变量 (离开本进程即失效，0 污染系统)：
              │      HTTP_PROXY  = http://127.0.0.1:7890
              │      HTTPS_PROXY = http://127.0.0.1:7890
              │      ALL_PROXY   = socks5://127.0.0.1:7890
              │      NO_PROXY    = localhost,127.0.0.1,::1  <-- [极关键：防止本地回环被误代理]
              │
              ├─► 2. 携带 Chromium 参数唤起主程序：
              │      Antigravity.exe --proxy-server="http://127.0.0.1:7890"
              │
              └─► 3. launcher.vbs 自身立即退出释放内存，主程序及其拉起的 language_server.exe 顺畅继承代理！
```

### 2.2 防冲刷持久化加固架构与六大入口 100% 覆盖
反重力 App 内置 `electron-updater` 机制。升级时安装器会重置快捷方式，并清理 `%LOCALAPPDATA%\Programs\antigravity` 目录。
为此，我们将脚本放在独立持久化目录：
`C:\Users\<username>\AppData\Local\antigravity-launcher\`

并在 Windows 所有 6 大启动入口进行全面重定向：
1. **桌面快捷方式**：`Desktop\Antigravity.lnk`
2. **任务栏固定图标**：`User Pinned\TaskBar\Antigravity.lnk`
3. **开机自启动快捷方式**：`Startup\Antigravity.lnk`
4. **开始菜单根目录快捷方式**：`Programs\Antigravity.lnk`
5. **开始菜单程序组快捷方式**：`Programs\Antigravity\Antigravity.lnk`
6. **注册表 URL Protocol 协议（处理网页授权后的自动回调唤醒）**：`HKCU:\Software\Classes\antigravity\shell\open\command`

> [!IMPORTANT]
> **2.17.0 实测升级表现（官方更新冲刷规律）**：  
> 在从 2.16 升级至 2.17.0 过程中实测发现：桌面快捷方式与开机自启动快捷方式（`Startup\Antigravity.lnk`）被系统完整保留，但官方安装器会强制重写任务栏主图标（第 2 项）、开始菜单根图标（第 4 项）以及注册表 URL 授权协议（第 6 项）为裸 `Antigravity.exe`。每次应用更新后，必须执行一次本手册第 7.1 节的加固脚本，即可瞬间全面自愈闭环。

### 2.3 核心脚本源码

#### 引导脚本：`%LOCALAPPDATA%\antigravity-launcher\launcher.vbs`
```vbscript
Option Explicit
Dim ws, procEnv, http, i, exePath, args, cmd

Set ws = CreateObject("WScript.Shell")
Set procEnv = ws.Environment("Process")

' 注入进程级私有局部代理（离开本进程立即失效，零污染全局）
procEnv("HTTP_PROXY") = "http://127.0.0.1:7890"
procEnv("HTTPS_PROXY") = "http://127.0.0.1:7890"
procEnv("ALL_PROXY") = "socks5://127.0.0.1:7890"
procEnv("NO_PROXY") = "localhost,127.0.0.1,::1"

' 探针预检：开机启动时 Clash 若尚未就绪，循环等待（最多 30 秒）
For i = 1 To 15
    On Error Resume Next
    Set http = CreateObject("MSXML2.ServerXMLHTTP.6.0")
    http.setProxy 2, "127.0.0.1:7890"
    http.setTimeouts 1500, 1500, 1500, 1500
    http.open "GET", "http://www.google.com/generate_204", False
    http.send
    If Err.Number = 0 Then
        If http.status = 204 Or http.status = 200 Then
            Exit For
        End If
    End If
    On Error GoTo 0
    WScript.Sleep 2000
Next

exePath = ws.ExpandEnvironmentStrings("%LOCALAPPDATA%\Programs\antigravity\Antigravity.exe")

args = ""
For i = 0 To WScript.Arguments.Count - 1
    args = args & " """ & WScript.Arguments(i) & """"
Next

cmd = """" & exePath & """ --proxy-server=""http://127.0.0.1:7890""" & args
ws.Run cmd, 1, False
```

### 2.4 客户端每日定时巡检自愈自动化（Antigravity Scheduled Sidecar v4.0）

#### 2.4.1 核心痛点与 12 项闭环自愈演进

虽然我们在 Windows 登录时配置了开机自启动自愈（见第四篇），但在日常长期使用与官方高频升级中仍存在两大盲区：

1. **主机长期不重启 / 休眠唤醒**：用户数周不关机时，Windows 的 `AtLogOn` 触发器不会重复运行；
2. **官方静默自动更新冲刷（Electron Updater）**：Antigravity 升级至 2.34.0 等新版后，不仅会重置任务栏/开始菜单/注册表 `antigravity://` 协议，还会覆写 `resources/app.asar`，导致中文汉化、顶部上下文速率查看器与底部能量胶囊同时失效；同时新版本可能引入遥测硬编码或变更内部锚点，Gemini 客户端 `1.21.1+` 也新增了 ASAR 完整性校验熔丝。

为此，v4.0 版每日定时巡检系统通过 Antigravity 原生 **Scheduled Sidecar** 调度引擎，每早 `09:00` 自动拉起 `reinforce.py`，执行 **12 项闭环检查与自愈**：

| 序号 | 维护模块 | 巡检与自愈核心动作 | 对应脚本 / 配置文件 |
| :---: | :--- | :--- | :--- |
| **1** | **URL Protocol 协议** | 锁定 `HKCU\Software\Classes\antigravity\shell\open\command` 至 `launcher.vbs`，保障 OAuth 网页回调免 TUN 代理 | `reinforce.py` / `launcher.vbs` |
| **2** | **6 大启动入口快捷方式** | 逐一核验桌面、任务栏（主/副）、开始菜单（根/文件夹）、开机自启文件夹共 6 个 `.lnk` 入口 | `reinforce.py` |
| **3** | **CLI 自愈守护脚本** | 自动生成并校验最新版 `agy_daemon_proxy.vbs`（启动时自动调用 `HealShortcuts()` 修复快捷方式与协议） | `%LOCALAPPDATA%\agy\bin\agy_daemon_proxy.vbs` |
| **4** | **计划任务去重与静默化** | 清理 `HKCU\...\Run` 冗余自启项，统一收口为 Windows 计划任务 `wscript.exe //B` 无窗批处理执行 | 计划任务 `AntigravityCliDaemon` |
| **5** | **CLI 守护进程健康检查** | 确保仅存在单一 `agy_daemon_proxy.vbs` 常驻实例（掉线自动拉起，多实例自动清理冗余） | `reinforce.py` |
| **6** | **WSL 包装器 & VS Code 凭据同步** | 扫描 `~/.antigravity-server/bin/*` 注入 `language_server` 代理包装器，并同步 OAuth 凭据与 WSL VS Code 代理配置 | `patch_wsl_proxy.sh` + `reinforce.py` |
| **7** | **Gemini 桌面端 Fuse 熔丝保护** | 扫描最新 `app-*` 目录检测 `EnableEmbeddedAsarIntegrityValidation`；开启熔丝时保持原版 `app.asar`（防 `0x80000003` 崩溃）并核验系统代理，未开启时注入补丁 | `%LOCALAPPDATA%\Google\Gemini\patch_gemini.py` |
| **8** | **顶部上下文与速率查看器** | 追踪 `antigravity-context-viewer` 最新稳定 Release Tag（`v0.9.2+`），校验 `app.asar` 内 `dist/meter-manifest.json` 版本与 `cli.js status`，缺失或有新版时自动热注入 | `%LOCALAPPDATA%\antigravity-context-viewer\` |
| **9** | **全界面中文汉化** | 拉取 `antigravity2-cn` 最新提交并比对 `.deployed_commit` 与 `app.asar` 指纹；缺失或更新时重注（并联动保留第 8、10 项插件） | `%USERPROFILE%\.gemini\antigravity\scratch\antigravity2-cn\` |
| **10** | **底部能量胶囊** | 查询 `antigravity-pulse` GitHub Releases 最新版，校验 `--check` 与 `CAPSULE_VERSION`，缺失或更新时注入；客户端运行中默认走 **「退出即愈守护 (`-WaitForExit`)」** | `%USERPROFILE%\.gemini\tools\` + `apply_asar_patches.ps1` |
| **11** | **遥测偷跑外部阻断** | 巡检 Clash Verge Rev 全局 `Script.js`、当前订阅规则覆写与 `clash-verge.yaml`，确保 `play.googleapis.com` 置顶 `REJECT`，并通过 Mihomo 管道校验运行态及掐断残余长连接 | `%APPDATA%\io.github.clash-verge-rev.clash-verge-rev\` |
| **12** | **版本定向已知问题与上游核验** | 自动比对宿主机二进制与上游仓库源码，确认临时热修是否已被上游原生修复；一旦上游原生修复即自动撤销热修并输出 `UPSTREAM_FIXED` | `%LOCALAPPDATA%\antigravity-launcher\known_issues_registry.json` |

#### 2.4.2 跨机最小侵入与桌面零干扰设计准则

在远程电脑、云桌面或纯净工作机等新环境下部署时，必须严格贯彻两大核心原则：

1. **桌面零干扰铁律**：所有执行脚本（`launcher.vbs`、`reinforce.py`、`apply_asar_patches.ps1`、`reinforce.ps1`、`known_issues_registry.json`）**必须统一收敛在后台专用目录**（`%LOCALAPPDATA%\antigravity-launcher\` 与 `%USERPROFILE%\.gemini\`），绝对不得在桌面生成 `.bat`、`.cmd` 或 `.ps1` 等辅助脚本，桌面仅保留官方 `Antigravity.lnk`。
2. **环境检测优先与轻量级梯队策略**：优先使用 Python + `psutil` 运行完整的 `reinforce.py`（12 项全闭环）；若目标机处于极端离线或禁止安装 Python 的受控环境，可降级使用第八篇第 8.3 节的纯原生 PowerShell `reinforce.ps1` 作为零下载保底。

#### 2.4.3 最新定时任务 Sidecar 配置文件定义

在受控机创建文件：`%USERPROFILE%\.gemini\config\sidecars\app\sidecar.json`：

```json file="sidecar.json"
{
  "builtin": "schedule",
  "restart_policy": "always",
  "args": [
    "0 9 * * *",
    "agentapi",
    "new-conversation",
    "--model=gemini-3.8-flash-high",
    "--",
    "请执行中央加固巡检脚本：\npython \"$env:LOCALAPPDATA\\antigravity-launcher\\reinforce.py\"\n\n执行完毕后，结合脚本输出与版本追踪档案（`%LOCALAPPDATA%\\antigravity-launcher\\known_issues_registry.json`），请使用美观清晰的标准 Markdown 结构化表格汇报最终自愈巡检与版本追踪结果，格式规范如下：\n\n### 一、巡检排查概览：本次是否有项目失效？\n- **总体状态**：明确说明本次巡检结果（例如：「全部正常，未触发重新加固」或「发现 X 项失效并已完成自愈加固」）。\n- **本次失效加固项**：明确列出本次真正失效并重新加固的具体项目与原因；若无失效项，明确写明「无（所有配置均保持健康）」，严禁笼统地显示「所有项都完成了加固」。\n\n### 二、详细环境维护与自愈清单\n请使用标准 Markdown 表格展示各检查项细节：\n| 维护项目 | 检查结果 | 处理动作 | 当前状态 |\n| :--- | :--- | :--- | :---: |\n（在「当前状态」列中：本次检测到失效或更新并执行了修复的项明确标为「**⚡ 本次已修复加固**」，原本正常未变动的项标为「**✅ 正常**」）\n\n### 三、版本定向插件热修与上游更新核验\n针对当前版本特定问题（尤其是 `antigravity-context-viewer` v0.8.9 @ AGY v2.34.0 的 `loadHubWindowUrl` 窗口锚点热修与 `authBootstrap` 主进程鉴权热修、AGY `play.googleapis.com/log` 遥测外部 `REJECT` 阻断、`antigravity-pulse` v1.3.2 故障隔离、以及 Google Gemini Desktop `app-1.21.1+` 的 Electron ASAR 完整性熔丝保护与 Windows 系统代理 `127.0.0.1:7890` 状态），逐项对照本地与上游最新版本输出核验表格：\n| 追踪问题 | 本地/宿主版本 | 上游最新版本与修复核验 | 追踪状态 |\n| :--- | :--- | :--- | :---: |\n- 若发现 `antigravity-context-viewer` 上游发布了新版本（如 `> 0.8.9`）且已原生修复并自动撤销了本地热修，或官方新版 Antigravity 移除了遥测端点，请明确标示「**🎉 已上游修复**」；若上游出新版但仍未修复兼容问题，请明确发出「**⚠️ 上游出新版但未修复，继续保留本地热修**」的提醒以便后续维护。\n- 针对 Google Gemini Desktop：若开启了 ASAR 完整性校验 Fuse，必须确保保持官方原版 `app.asar` 未被修改（严禁直接写入触发 0x80000003 崩溃），并明确核验当前 Windows 系统代理（`127.0.0.1:7890`）是否处于开启状态。\n\n### 四、维护结论\n简要总结当前 Antigravity 与 Gemini 客户端的代理连通状态（Antigravity 免 TUN 局部代理直连 127.0.0.1:7890、Gemini 完整性保护及系统代理走 127.0.0.1:7890）、遥测阻断及上下文查看器 (`antigravity-context-viewer`) 的健康状态。"
  ],
  "display_name": "反重力与Gemini自启代理、上下文查看器及升级维护"
}
```

> [!TIP]
> **模型参数与无 Python 兜底说明**：
> 1. `"--model=gemini-3.8-flash-high"` 可按目标机账号权限与偏好替换为任意可用模型 ID，或直接移除该参数以继承客户端默认模型；`"restart_policy": "always"` 确保巡检异常中断后调度器能够自动恢复。
> 2. 若目标机未安装 Python，可将 `args` 末段的启动命令改回双分支探测：`if (Get-Command python -ErrorAction SilentlyContinue) { python "$env:LOCALAPPDATA\antigravity-launcher\reinforce.py" } else { powershell.exe -NoProfile -ExecutionPolicy Bypass -File "$env:LOCALAPPDATA\antigravity-launcher\reinforce.ps1" }`。

#### 2.4.4 激活 Sidecar 与配套 Agent Skill (`antigravity-reinforce`)

1. **在全局配置中启用定时任务**：打开 `%USERPROFILE%\.gemini\config\config.json`，在 `"sidecars"` 对象下添加 `"app"` 开关（仅需最小配置，其余字段由客户端首次加载时自动补齐）：

```json file="config.json"
{
  "sidecars": {
    "app": {
      "enabled": true
    }
  }
}
```

2. **同步安装配套 Skill（实现对话内一键指令巡检）**：在目标机创建 `%USERPROFILE%\.gemini\config\skills\antigravity-reinforce\SKILL.md`，这样不仅每天 `09:00` 会自动巡检，日常在对话中直接输入“检查反重力代理”或“软件更新了加固一下”也能触发同样的 12 项标准报告格式：

````markdown file="SKILL.md"
---
name: antigravity-reinforce
description: >-
  Automatically checks, repairs, and reinforces Google Antigravity & Gemini proxy injection,
  URL protocol (antigravity://), desktop/taskbar/startup shortcuts, auto-start daemon,
  Gemini app ASAR patches, and WSL wrappers. Use when the user asks to check or reinforce
  Antigravity or Gemini proxy settings, after software updates, or when triggered on a recurring schedule.
---

# Antigravity 代理注入与自启动一键加固运维技能 (Antigravity Reinforce)

本技能用于在 Google Antigravity 桌面端发生版本更新后，或者在定时巡检维护中，一键加固与修复免 TUN 代理注入、快捷方式重定向、网页授权回调协议与开机自启动看门狗。

## 适用场景
1. **用户显式指令**：如“一键加固反重力”、“修复反重力代理”、“软件更新了检查一下”；
2. **定时任务触发**：由 `/schedule` 定时触发的每日/每周自动环境巡检；
3. **故障自愈**：当用户反馈网页登录授权打不开、快捷方式点击报网络错误或被官方更新覆盖时。

## 核心执行流程

直接通过终端运行中央加固脚本：
```powershell
python "$env:LOCALAPPDATA\antigravity-launcher\reinforce.py"
```

该脚本将自动执行以下 12 项闭环动作：
1. **加固 URL Protocol**：将注册表 `HKCU:\Software\Classes\antigravity\shell\open\command` 锁定至 `launcher.vbs`，解决官方更新后网页登录授权（OAuth 回调）缺失代理环境变量的问题。
2. **加固 6 大入口快捷方式**：
   - 桌面：`Desktop\Antigravity.lnk`
   - 任务栏：`TaskBar\Antigravity.lnk` 与 `Antigravity - Agentic Desktop Application.lnk`
   - 开始菜单：`Programs\Antigravity.lnk` 与 `Programs\Antigravity\Antigravity.lnk`
   - 开机启动：`Startup\Antigravity.lnk`
3. **升级守护看门狗自愈逻辑**：更新 `agy_daemon_proxy.vbs`，在守护启动时自动检测并自愈 URL 协议与所有快捷方式。
4. **规范计划任务自启动**：清理注册表 Run 中的冗余自启动，统一由 Windows 计划任务以静默批处理模式（`wscript.exe //B`）管理。
5. **守护服务健康检查**：确保单一实例的守护脚本及 `agy remote-control serve` 平稳常驻。
6. **WSL 代理包装器联动**：检测并同步加固 `Ubuntu-24.04` 内部的 `~/.antigravity-server/` 包装器。
7. **Google Gemini 桌面端升级自愈与熔丝保护**：扫描 `%LOCALAPPDATA%\Google\Gemini\` 最新 `app-*` 目录并运行 `patch_gemini.py`：若检测到该版本已开启 Electron `EnableEmbeddedAsarIntegrityValidation` 熔丝（如 `app-1.21.1+`），自动保持官方原版 `app.asar` 未修改（若被误改则自动从 `.bak` 还原以防 `0x80000003` 崩溃），并核验 Windows 系统代理（`127.0.0.1:7890`）可用；仅对未开启熔丝的旧版本注入免 TUN 代理与唤醒补丁。
8. **上下文与 Token 查看器自愈与版本检查 (antigravity-context-viewer / 顶部速率)**：先通过 `git fetch/pull`（并跟踪官方最新稳定发布标签如 `v0.8.9`）检查并更新 `elviscjn-cjn/antigravity-context-viewer` 至最新版，再核对 `cli.js status` 中的 `asarPatched` 与已注入版本（`diskVersion`）；若被官方更新覆盖或发现插件存在新版本，自动调用 `cli.js install` 安装最新版本并热注入。
9. **Antigravity 中文汉化自愈与版本检查 (antigravity2-cn)**：先通过 `git fetch/pull` 检查并更新 `qqxpee/antigravity2-cn` 至最新提交，再检测 `app.asar` 是否包含汉化注入以及 `.deployed_commit` 是否落后；若被官方更新覆盖或插件有新提交，排队或直接安装最新汉化。
10. **Antigravity Pulse 底部能量胶囊自愈与版本检查 (antigravity-pulse / 底部速率)**：先查询 `akelabs/antigravity-pulse` GitHub Releases 最新版本，如有新版则下载最新 `install-context-capsule.js` 与 `context-capsule-payload.js`，再通过 `--check` 与内置 `CAPSULE_VERSION` 比对确认；若未挂载、被官方更新覆盖或存在新版本，统一协调注入最新版本。所有需要改写 `app.asar` 的补丁任务（第 9/10 项及被锁定的第 8 项），若 Antigravity 处于运行状态，**默认采用「退出即愈守护」模式（`-WaitForExit`）**：在后台静默等待客户端正常关闭后再自动无感注入，绝不强杀进程打断用户当前会话或正在执行的定时任务（且支持防重开锁冲突重试）；仅当显式传入 `--restart` 时才触发延迟重启。若客户端未运行，则直接完成离线注入。
11. **Antigravity 遥测偷跑拦截自愈 (`play.googleapis.com`)**：巡检 Clash Verge Rev 全局扩展脚本 (`Script.js`)、当前激活订阅规则覆写及 `clash-verge.yaml`，确保 `DOMAIN,play.googleapis.com,REJECT` 与 `DOMAIN-SUFFIX,play.googleapis.com,REJECT` 置于规则顶端；并通过 Mihomo 命名管道校验运行态规则与清理残余 `play.googleapis.com` 长连接，必要时自动无感重载 Clash Verge 规则，彻底阻断后台轨迹遥测数据偷传。
12. **版本定向已知问题追踪与上游修复核验 (`known_issues_registry.json`)**：针对特定宿主与插件版本记录的问题（如 AGY 2.34.0 `play.googleapis.com/log` 硬编码遥测、`antigravity-context-viewer` v0.8.9 兼容 AGY 2.34.0 `loadHubWindowUrl` 锚点热修、`antigravity-pulse` v1.3.2 故障隔离保护），每次运行自动核验最新宿主二进制与上游仓库源码是否已原生修复；一旦上游原生修复，自动撤销临时插件热修并汇报 `UPSTREAM_FIXED`。

## 汇报与验证指标

汇报时采用经典优雅的 Markdown 表格三段式格式，**严禁笼统显示「所有项均已完成加固」**；若输出包含 `📌【版本定向问题追踪与上游修复核验】`，一并汇报各追踪项的上游修复核验状态：

### 一、巡检排查概览：本次是否有项目失效？
- 明确指出总体状态及本次到底有哪些项发生了失效自愈。若无失效，明确标明「全部正常，未触发重新加固」。

### 二、详细环境维护与自愈清单
使用标准表格展示：
| 维护项目 | 检查结果 | 处理动作 | 当前状态 |
| :--- | :--- | :--- | :---: |
- **`⚡ 本次已修复加固`**：本次巡检中检测到官方更新覆盖或配置失效，并在本次实际执行了加固修复；
- **`✅ 正常`**：原本即处于健康加固状态，本次维持正常、无需重复操作。

### 三、维护结论
总结 Antigravity 与 Gemini 两大应用的整体免 TUN 直连状态。
````

---

## 第三篇：反重力 2.16+ / 2.22+ WSL 模式黑屏根因剖析与无感代理注入自愈方案

### 3.1 故障现象与痛点背景
在 Windows 宿主机上，本地 Clash 仅在后台常规运行（监听 `7890` 端口），**未开启“系统代理”或“TUN 模式”**。
在此前使用 VS Code 的 Remote-WSL 模式时，Ubuntu 内部一直能顺畅通过本地代理（`failover_proxy.py` 监听 `7891` 转发到宿主机 `192.168.1.x:7890`）访问 Google。
但在 Antigravity 2.16.0 推出 WSL 原生连接功能后，点击连接 `Ubuntu-24.04`，新窗口却出现**长达 30 秒卡死，随后陷入纯黑屏界面**。

### 3.2 底层根因剖析：Shell 调起环境的“登录温差”
通过对 Antigravity 2.16 核心源码（`wsl.js`）以及运行日志（`main.log`）的逆向追踪，揭示了根本原因：

1. **VS Code (Remote-WSL) 的启动行为**：
   - VS Code 在拉起 WSL 远端服务端时，调用的是**交互式登录 Shell（`bash -l` 或 `bash -i`）**；
   - Linux 在登录模式下会完整加载用户的配置文件（`/home/<username>/.bashrc`）；
   - `.bashrc` 中声明的 `export HTTP_PROXY=http://127.0.0.1:7891` 生效，流量被成功送入本地转发代理，平稳连接 Windows Clash。

2. **Antigravity 2.16 的启动行为**：
   - 反重力主进程源码定义：
     ```javascript
     function wslShellArgs(distro, script, positional = []) {
         return ['-d', distro, '--exec', 'sh', '-c', script, 'sh', ...positional];
     }
     ```
   - 官方为了最简、最快拉起服务，使用的是 `wsl.exe -d <distro> --exec sh -c ...`；
   - 在 POSIX / Debian / Ubuntu 规范中，**`sh -c`（默认链接至 `dash`）属于非登录、非交互式 Shell，它会直接完全跳过 `~/.bashrc`**！
   - 底层验证命令：`wsl.exe -d Ubuntu-24.04 --exec sh -c "env | grep -i proxy"`，输出直接为 `NO PROXY IN SH`（环境变量完全为空）。

3. **黑屏死锁全链路**：
   ```text
   Electron 前端启动
         │
         ▼
   wsl.exe --exec sh -c (跳过 ~/.bashrc，无代理环境变量)
         │
         ▼
   language_server (Go程序) 启动初始化 ──► 直连 generativelanguage.googleapis.com
         │                                      │ (遭到 GFW 阻断丢包)
         ▼                                      ▼
   无法完成握手，无法拉起 WebUI 服务 ◄─── 无限重试 / TCP 挂起
         │
         ▼ (30 秒后)
   Electron 报 ERR_TIMED_OUT 超时 ──► 没有任何 HTML/DOM 节点被加载 ──► 窗口呈现底层纯黑色背景 (黑屏)
   ```

### 3.3 解决方案：Linux 核心二进制透明代理包装器 (Wrapper)
为了在不改动 Windows 端编译打包好的 `app.asar` 的前提下，让 `language_server` 无论被谁拉起都 100% 携带代理，采用了**进程透明替换包装器**架构：

- **服务端存放路径**：`~/.antigravity-server/bin/<version>/`
- **操作逻辑**：
  1. 将原本官方的 Go 编译核心重命名为 `language_server.bin`；
  2. 新建一个同名的极简启动脚本 `language_server`，赋予执行权限（`chmod +x`）：
     ```bash
     #!/bin/sh
     export HTTP_PROXY="http://127.0.0.1:7891"
     export HTTPS_PROXY="http://127.0.0.1:7891"
     export ALL_PROXY="http://127.0.0.1:7891"
     export NO_PROXY="localhost,127.0.0.1,::1"
     DIR=$(dirname "$0")
     exec "$DIR/language_server.bin" "$@"
     ```
- **核心工程细节说明**：
  - 为什么必须使用 `exec`？因为主进程通过 stdin 管道对语言服务器进行存活心跳监测（`--exit_on_stdin_close`）。使用 `exec` 可以直接让真实二进制接管 Shell 进程的 PID、管道和文件描述符，做到 100% 透明无感。

### 3.4 下次更新会破坏这个设置吗？更新机制深度分析
1. **当前版本日常重启与使用**：
   - **绝不会失效**。
   - 官方源码在启动前仅执行快速判断：`test -x "${serverBinaryPath(version)}"`。只要该路径存在且具有可执行权限，官方客户端**绝不会重新下载或覆写它**，包装器将长期稳固生效。
2. **大版本跨级升级（例如 2.16 升至 2.17.0 / 2.22.0）时（已实测验证）**：
   - 反重力在宿主机升级后首次连接 WSL 时，会在 WSL 目录中新建对应版本目录（例如 `~/.antigravity-server/bin/2.22.0/`），并在该目录下下载一份官方全新的裸二进制 `language_server`；
   - 此时旧版 `2.16.0` 的包装脚本不会被删除，但新版本因为刚下载下来尚未被包装，若直接运行就会再次出现黑屏卡死；
   - **解决方式**：触发 WSL 启动或首次连接后，执行 `~/.antigravity-server/patch_wsl_proxy.sh` 脚本（或宿主机执行 `reinforce.py`），脚本采用通配符遍历自动适配任何新版本目录，一秒完成新二进制包装与加固。

### 3.5 WSL 自动扫描打补丁脚本：`~/.antigravity-server/patch_wsl_proxy.sh`
```bash
#!/bin/bash
set -e
SERVER_BIN_DIR="$HOME/.antigravity-server/bin"
if [ ! -d "$SERVER_BIN_DIR" ]; then exit 0; fi

for ver_dir in "$SERVER_BIN_DIR"/*; do
    if [ -d "$ver_dir" ]; then
        ver_name=$(basename "$ver_dir")
        target_ls="$ver_dir/language_server"
        backup_bin="$ver_dir/language_server.bin"
        if [ -f "$target_ls" ] && [ ! -f "$backup_bin" ]; then
            echo "[*] 检测到新版核心: $ver_name，正在注入代理包装器..."
            mv "$target_ls" "$backup_bin"
            cat << 'EOF' > "$target_ls"
#!/bin/sh
export HTTP_PROXY="http://127.0.0.1:7891"
export HTTPS_PROXY="http://127.0.0.1:7891"
export ALL_PROXY="http://127.0.0.1:7891"
export NO_PROXY="localhost,127.0.0.1,::1"
DIR=$(dirname "$0")
exec "$DIR/language_server.bin" "$@"
EOF
            chmod +x "$target_ls"
            echo "[OK] 版本 $ver_name 代理包装器注入成功！"
        fi
    fi
done
```

### 3.6 双开黑科技：同时开启 Windows 桌面版与 WSL 桌面版
反重力主进程启用了 `app.requestSingleInstanceLock()` 单实例互斥锁。官方点击 Connect 是“切换模式（Relaunch）”。
如果需要同时在屏幕上并排开两个窗口，可以通过**隔离 User Data Directory** 彻底绕过单实例锁：
```cmd
"C:\Windows\System32\wscript.exe" "C:\Users\<username>\AppData\Local\antigravity-launcher\launcher.vbs" --user-data-dir="%LOCALAPPDATA%\Antigravity-WSL" --wsl-distro=Ubuntu-24.04
```

### 3.7 升级后突发黑屏“三步极速自愈法”（2.22.0 实战案例）

#### 故障现场实录
当客户端自动跨级更新至 2.22.0 后，首次切换或拉起 WSL 模式时，界面长达 30 秒无响应并最终陷入黑屏。查看客户端日志 `%APPDATA%\Antigravity\logs\main.log`：
```text
[error] electron: Failed to load URL: https://127.0.0.1:44617/ with error: ERR_TIMED_OUT
```

#### 双重阻碍机理
1. **新核心缺失代理**：新下载的 `~/.antigravity-server/bin/2.22.0/language_server` 裸程序在非登录 Shell 中无代理直连 Google，触发 TCP 连接超时；
2. **死锁僵死进程占位**：首次失败后，无代理的 `language_server` 进程并没有随 Electron 报错退出，而是继续驻留在 WSL 后台（占位端口）。即使此时打好了补丁，若未杀掉旧进程，前端刷新仍会连接旧的死锁进程导致持续黑屏。

#### 30 秒极速自愈标准流程
遇到上述黑屏时，无需慌张，在 Windows PowerShell 或终端中执行以下三步闭环：

```powershell
# 第一步：运行全环境加固（自动扫描 WSL 并给 2.22.0 注入代理包装器）
python "$env:LOCALAPPDATA\antigravity-launcher\reinforce.py"

# 第二步：强行终止 WSL 内部卡死超时的无代理旧进程
wsl.exe -d Ubuntu-24.04 -- pkill -9 -f language_server

# 第三步：刷新页面
# 在黑屏客户端窗口直接按下快捷键 Ctrl + R（或 Ctrl + Shift + R 强制重载）
# 客户端将自动唤起携带代理的新版 language_server，1 秒顺畅加载！
```

### 3.8 WSL VS Code 凭据与代理自动同步

除了 Antigravity 自带 WSL 服务端外，若同一台机器还在 WSL 内使用 VS Code Remote-WSL 扩展，`reinforce.py` 的第 6.2 步会自动完成以下双向协同：

1. **OAuth 凭据自动同步**：对比宿主机 `%USERPROFILE%\.gemini\oauth_creds.json` 与 WSL `~/.gemini/oauth_creds.json`，若有更新则同步复制 `oauth_creds.json` 与 `google_accounts.json`；
2. **多路径 Token 软链接对齐**：若存在 `~/.gemini/antigravity-cli/antigravity-oauth-token`，自动在 `~/.gemini/antigravity/` 与 `~/.config/antigravity/` 下建立指向该令牌的符号链接（`antigravity-oauth-token`、`jetski-standalone-oauth-token`）；
3. **VS Code Server 代理配置注入**：若检测到 `~/.vscode-server/data/Machine/settings.json`，自动补齐 `"http.proxy": "http://127.0.0.1:7891"`、`"http.proxyStrictSSL": false` 与 `"antigravity.useWebSocket": true`。

---

## 第四篇：Antigravity CLI (`agy`) Windows 配置、静默自启与手机远程控制

### 4.1 CLI 安装与环境初始化
在普通 PowerShell 窗口执行官方安装命令：
```powershell
irm https://antigravity.google/install.ps1 | iex
```
默认安装路径：`$env:LOCALAPPDATA\agy\bin\agy.exe`。

### 4.2 用户级代理配置与终端 Profile 增强
为保证 CLI 的底层 Go 协程稳定联网，永久写入当前用户环境变量：
```powershell
[System.Environment]::SetEnvironmentVariable("HTTP_PROXY", "http://127.0.0.1:7890", "User")
[System.Environment]::SetEnvironmentVariable("HTTPS_PROXY", "http://127.0.0.1:7890", "User")
[System.Environment]::SetEnvironmentVariable("ALL_PROXY", "socks5://127.0.0.1:7890", "User")
[System.Environment]::SetEnvironmentVariable("NO_PROXY", "localhost,127.0.0.1,::1", "User")
```

### 4.3 账号登录授权与设备命名
```powershell
$env:HTTP_PROXY = "http://127.0.0.1:7890"
$env:HTTPS_PROXY = "http://127.0.0.1:7890"

# 登录 Google 账号
agy auth login

# 设置手机端显示的设备节点名称
agy config set remote_control.name "desktop-pc"
```

### 4.4 彻底消除黑框终端：自愈式静默守护脚本 (`agy_daemon_proxy.vbs`)

`agy.exe` 属于控制台子系统（Console Subsystem），直接执行会弹出黑色 `conhost.exe` 窗口。我们在新版守护脚本中不仅通过 `wscript.exe` + `SW_HIDE (0)` 彻底隐藏窗口，还在每次唤醒守护前内置了 `HealShortcuts()` 自愈过程（自动校验 6 大快捷方式与 `antigravity://` 协议），并以 `agy.exe remote-control serve` 阻塞保活（掉线 5 秒后自动拉起）。

创建脚本：`%LOCALAPPDATA%\agy\bin\agy_daemon_proxy.vbs`（也可由 `reinforce.py` 第 3 步自动生成与维护）：

```vbscript file="agy_daemon_proxy.vbs"
Dim WshShell, procEnv, http, isReady, retryCount
Set WshShell = CreateObject("WScript.Shell")
WshShell.CurrentDirectory = WshShell.ExpandEnvironmentStrings("%LOCALAPPDATA%\agy\bin")
Set procEnv = WshShell.Environment("Process")
procEnv("HTTP_PROXY") = "http://127.0.0.1:7890"
procEnv("HTTPS_PROXY") = "http://127.0.0.1:7890"
procEnv("ALL_PROXY") = "socks5://127.0.0.1:7890"
procEnv("NO_PROXY") = "localhost,127.0.0.1,::1"

Sub HealShortcuts()
    On Error Resume Next
    Dim fso, lnkPaths, p, lnk, targetExe, vbsTarget, appDir
    Set fso = CreateObject("Scripting.FileSystemObject")
    targetExe = WshShell.ExpandEnvironmentStrings("%LOCALAPPDATA%\Programs\antigravity\Antigravity.exe")
    appDir = WshShell.ExpandEnvironmentStrings("%LOCALAPPDATA%\Programs\antigravity")
    vbsTarget = WshShell.ExpandEnvironmentStrings("%LOCALAPPDATA%\antigravity-launcher\launcher.vbs")

    lnkPaths = Array( _
        WshShell.SpecialFolders("Desktop") & "\Antigravity.lnk", _
        WshShell.ExpandEnvironmentStrings("%APPDATA%\Microsoft\Internet Explorer\Quick Launch\User Pinned\TaskBar\Antigravity.lnk"), _
        WshShell.ExpandEnvironmentStrings("%APPDATA%\Microsoft\Internet Explorer\Quick Launch\User Pinned\TaskBar\Antigravity - Agentic Desktop Application.lnk"), _
        WshShell.ExpandEnvironmentStrings("%APPDATA%\Microsoft\Windows\Start Menu\Programs\Antigravity.lnk"), _
        WshShell.ExpandEnvironmentStrings("%APPDATA%\Microsoft\Windows\Start Menu\Programs\Antigravity\Antigravity.lnk"), _
        WshShell.SpecialFolders("Startup") & "\Antigravity.lnk" _
    )

    For Each p In lnkPaths
        If fso.FileExists(p) Then
            Set lnk = WshShell.CreateShortcut(p)
            If InStr(1, lnk.Arguments, "launcher.vbs", 1) = 0 Then
                lnk.TargetPath = "C:\Windows\System32\wscript.exe"
                lnk.Arguments = Chr(34) & vbsTarget & Chr(34)
                lnk.IconLocation = targetExe & ",0"
                lnk.WorkingDirectory = appDir
                lnk.Save
            End If
        End If
    Next

    Dim regKey, currentReg
    regKey = "HKCU\Software\Classes\antigravity\shell\open\command\"
    currentReg = WshShell.RegRead(regKey)
    If InStr(1, currentReg, "launcher.vbs", 1) = 0 Then
        WshShell.RegWrite regKey, "C:\Windows\System32\wscript.exe " & Chr(34) & vbsTarget & Chr(34) & " " & Chr(34) & "%1" & Chr(34), "REG_SZ"
    End If
    On Error GoTo 0
End Sub

HealShortcuts()

Do
    isReady = False
    For retryCount = 1 To 60
        On Error Resume Next
        Set http = CreateObject("MSXML2.ServerXMLHTTP.6.0")
        http.setProxy 2, "127.0.0.1:7890"
        http.setTimeouts 2000, 2000, 2000, 2000
        http.open "GET", "http://www.google.com/generate_204", False
        http.send
        If Err.Number = 0 Then
            If http.status = 204 Or http.status = 200 Then
                isReady = True
                Exit For
            End If
        End If
        On Error GoTo 0
        WScript.Sleep 3000
    Next

    If isReady Then
        WshShell.Run Chr(34) & WshShell.ExpandEnvironmentStrings("%LOCALAPPDATA%\agy\bin\agy.exe") & Chr(34) & " remote-control serve", 0, True
    End If

    WScript.Sleep 5000
Loop
```

### 4.5 注册 Windows 静默批处理开机自启计划任务（含 Run 键去重）

统一使用 `wscript.exe //B` 静默批处理参数注册计划任务，避免交互弹窗；同时清理注册表 `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` 中可能残留的重复 `AntigravityCliDaemon` 键，防止开机拉起双实例：

```powershell
# 清理注册表 Run 冗余自启项（若存在）
Remove-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run" -Name "AntigravityCliDaemon" -ErrorAction SilentlyContinue

$taskName = "AntigravityCliDaemon"
$action = New-ScheduledTaskAction -Execute "C:\Windows\System32\wscript.exe" -Argument "//B `"$env:LOCALAPPDATA\agy\bin\agy_daemon_proxy.vbs`""
$trigger = New-ScheduledTaskTrigger -AtLogOn
$settings = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -ExecutionTimeLimit (New-TimeSpan -Days 0) -RestartCount 3 -RestartInterval (New-TimeSpan -Minutes 1)

Register-ScheduledTask -TaskName $taskName -Action $action -Trigger $trigger -Settings $settings -Force
```

### 4.6 更换 Google 账号的安全切换流程
当需要切换 Google 账号时，直接运行会复用旧 Token。正确流程如下：
```powershell
# 1. 杀死正在运行的守护进程
Stop-Process -Name "agy" -Force -ErrorAction SilentlyContinue

# 2. 清理旧账号 Token
Remove-Item -Path "$env:USERPROFILE\.gemini\antigravity-cli\cache\oauth_token.json" -Force -ErrorAction SilentlyContinue

# 3. 启动全新账号授权
$env:HTTP_PROXY = "http://127.0.0.1:7890"
$env:HTTPS_PROXY = "http://127.0.0.1:7890"
agy auth login

# 4. 重新拉起后台守护进程
Start-Process "C:\Windows\System32\wscript.exe" "`"$env:LOCALAPPDATA\agy\bin\agy_daemon_proxy.vbs`""
```

---

## 第五篇：三大 ASAR 增强插件全套首次安装、共存协同与「退出即愈」机制

当你在另一台全新或尚未安装任何增强插件的机器上复刻本机环境时，需要同时部署以下 **三大客户端增强插件**，它们全部通过改写 Antigravity 主目录下的 `resources\app.asar` 工作：

| 插件名称 | 功能定位 | 上游来源 | 本地持久化路径 |
| :--- | :--- | :--- | :--- |
| **`antigravity2-cn`** | 全界面深度中文汉化 | `qqxpee/antigravity2-cn` | `%USERPROFILE%\.gemini\antigravity\scratch\antigravity2-cn` |
| **`antigravity-context-viewer`** | 顶部上下文窗口、Token 用量与生成速率看板 | `elviscjn-cjn/antigravity-context-viewer` | `%LOCALAPPDATA%\antigravity-context-viewer` |
| **`antigravity-pulse`** | 底部状态栏能量胶囊与限额热加载钩子 | `akelabs/antigravity-pulse` (Releases) | `%USERPROFILE%\.gemini\tools` |

### 5.1 前置运行环境检查与安装

三大插件全部使用 Node.js 内置标准库（`fs`、`path`、`os`、`crypto`、`child_process`），**完全不需要执行 `npm install`**，在目标机上只需确认以下三项基础工具就绪：

1. **Git**：用于拉取与自动更新 `antigravity2-cn` 和 `antigravity-context-viewer`；
2. **Node.js `>= 22.4.0`**（推荐 `v22 LTS` 或 `v24`）：`antigravity-context-viewer` 明确声明 `engines.node >= 22.4.0`；
3. **Python `3.10+` 与 `psutil`**：用于执行中央自愈脚本 `reinforce.py` 与 Gemini 补丁 `patch_gemini.py`。

在目标机 PowerShell 中快速检查并安装缺失的 Python 依赖：

```powershell
git --version
node --version   # 需 >= v22.4.0
python --version
python -m pip install --upgrade psutil
```

> [!TIP]
> **免 TUN 代理提示**：若目标机处于大陆网络环境且仅开启 Clash `7890` 端口（未开启 TUN），在执行 `git clone` 或拉取 GitHub Releases 前，先在当前终端注入临时代理变量：
> `$env:HTTP_PROXY = "http://127.0.0.1:7890"; $env:HTTPS_PROXY = "http://127.0.0.1:7890"`

### 5.2 插件一：全界面中文汉化 (`antigravity2-cn`) 首次安装与用法

1. **核心原理**：词典 `dicts/*.json` 与引擎 `localization_engine.js` 解耦；仅监听 `childList` DOM 增删并内置 `WeakSet` 缓存防微任务死循环；通过 `Map Hook` 保障中文界面事件双向透传；注入前自动执行 `node --check` 语法门禁，并在首次注入时生成纯净备份 `app.asar.bak`。
2. **新机首次拉取与安装**（确保 Antigravity 客户端已关闭，或交由 5.5 节统一调度）：

```powershell
$cnDir = "$env:USERPROFILE\.gemini\antigravity\scratch\antigravity2-cn"
$cnStampDir = "$env:USERPROFILE\.gemini\antigravity\scratch\antigravity2-cn-launcher"
New-Item -ItemType Directory -Path (Split-Path $cnDir), $cnStampDir -Force | Out-Null

git clone https://github.com/qqxpee/antigravity2-cn.git $cnDir

# 执行首次汉化注入（--no-kill 避免意外杀进程，--brand-title english 保留原版品牌标题）
node "$cnDir\localization_engine.js" --install-dir "$env:LOCALAPPDATA\Programs\antigravity" --no-kill --brand-title english

# 记录已部署 Commit，供后续增量对比
(git -C $cnDir rev-parse --short HEAD).Trim() | Set-Content -Path "$cnStampDir\.deployed_commit" -Encoding Ascii -NoNewline
```

3. **如需临时还原官方英文原版**：

```powershell
node "$env:USERPROFILE\.gemini\antigravity\scratch\antigravity2-cn\localization_engine.js" --install-dir "$env:LOCALAPPDATA\Programs\antigravity" --uninstall
```

### 5.3 插件二：顶部上下文与速率查看器 (`antigravity-context-viewer`) 首次安装与稳定标签追踪

1. **稳定标签追踪机制（关键）**：上游仓库 `origin/main` 与正式稳定 Release Tag（如 `v0.9.2`）有时存在版本领先关系。`reinforce.py` 内置 `follow_stable_tags=True` 逻辑，会自动在所有 `vX.Y.Z` 标签中选取最高稳定版并检出（如 `v0.9.2` 已原生兼容 AGY 2.34.0 的 `loadHubWindowUrl` 窗口锚点与 `authBootstrap` 主进程鉴权，详见第七篇）。
2. **新机首次拉取与安装**：

```powershell
$viewerDir = "$env:LOCALAPPDATA\antigravity-context-viewer"
git clone https://github.com/elviscjn-cjn/antigravity-context-viewer.git $viewerDir

# 自动检出最高语义化稳定标签（如 v0.9.2）
$latestTag = git -C $viewerDir tag -l | Where-Object { $_ -match '^v?\d+\.\d+\.\d+$' } |
  Sort-Object { [version]($_ -replace '^v','') } | Select-Object -Last 1
if ($latestTag) { git -C $viewerDir checkout --detach $latestTag }

# 执行安装与状态验证
Push-Location $viewerDir
node cli.js install
node cli.js status
Pop-Location
```

3. **常用维护命令**：`node cli.js status`（返回 JSON 格式的 `asarPatched` 状态）、`node cli.js restore`（仅卸载该查看器补丁）。

### 5.4 插件三：底部能量胶囊 (`antigravity-pulse`) 首次安装与热加载钩子

1. **核心机制**：`antigravity-pulse` 通过在 `app.asar` 注入极轻量的 `preload` 热加载钩子，实时读取同目录下的 `context-capsule-payload.js` 渲染底部状态栏能量胶囊。
2. **必须使用 `--worker` 参数**：直接不带参数运行 `install-context-capsule.js` 会在结束后尝试直接拉起裸 `Antigravity.exe`（丢失 `launcher.vbs` 的免 TUN 局部代理环境变量！）。因此无论手动安装还是自动化脚本调用，**务必传入 `--worker --asar ...`**。
3. **新机首次从 GitHub Releases 拉取并安装**：

```powershell
$pulseDir = "$env:USERPROFILE\.gemini\tools"
$asarPath = "$env:LOCALAPPDATA\Programs\antigravity\resources\app.asar"
New-Item -ItemType Directory -Path $pulseDir -Force | Out-Null

$rel = Invoke-RestMethod -Uri "https://api.github.com/repos/akelabs/antigravity-pulse/releases/latest" -Headers @{ "User-Agent" = "AntigravityReinforce/1.0" }
foreach ($name in @("install-context-capsule.js", "context-capsule-payload.js")) {
    $asset = $rel.assets | Where-Object { $_.name -eq $name } | Select-Object -First 1
    if (-not $asset) { throw "Release 中缺少资产: $name" }
    Invoke-WebRequest -Uri $asset.browser_download_url -OutFile (Join-Path $pulseDir $name) -UseBasicParsing
}

# 以 --worker 模式注入并校验
node "$pulseDir\install-context-capsule.js" --worker --asar $asarPath
node "$pulseDir\install-context-capsule.js" --check --asar $asarPath

# 记录当前已部署版本号
$ver = ($rel.tag_name -replace '^v', '').Trim()
Set-Content -Path "$pulseDir\.deployed_version" -Value $ver -Encoding Ascii -NoNewline
```

### 5.5 三大插件共存顺序、故障隔离与「退出即愈守护 (`apply_asar_patches.ps1`)」

三大插件同时修改同一个 `app.asar` 文件时，存在三项工程铁律：

1. **严格串行注入顺序**：`antigravity2-cn`（汉化）**必须排在第一位**，随后依次注入 `antigravity-context-viewer` 与 `antigravity-pulse`。因为 `antigravity2-cn` 在重打包时可能基于原始备份 `app.asar.bak` 重建；为此 `reinforce.py` 会在检测到需要重装汉化时，**自动联动标记其余两项插件同步重注**，确保永不被冲掉。
2. **单插件故障隔离**：若其中某个插件因宿主机大版本迭代暂时报错（非文件锁冲突），`apply_asar_patches.ps1` 会捕获该错误记录日志并继续执行后续插件，绝不牵连其余健康插件中断。
3. **「退出即愈守护 (`-WaitForExit`)」与「防会话打断」**：在每天 `09:00` 的定时任务或对话触发巡检中，Antigravity 桌面客户端通常处于打开状态，Windows 会锁定 `app.asar` 禁止写入。旧式做法直接 `taskkill` 会强杀当前正在运行的 Agent 对话。为此我们引入双模式协调器 `apply_asar_patches.ps1`：
   - **默认定时模式（`-WaitForExit`）**：通过 `Win32_Process.Create` WMI 脱离当前会话在后台静默常驻，绝不打断用户当前会话；一旦检测到所有 `Antigravity.exe` 进程自然退出且文件锁释放（支持防用户秒重开锁冲突重试），立即无感完成全部 ASAR 注入；
   - **显式重启模式（`python reinforce.py --restart`）**：仅当人工显式传入 `--restart` 时，倒计时等待后优雅关闭客户端、注入补丁并通过 `launcher.vbs` 带代理拉起。

将以下代码保存为 `%LOCALAPPDATA%\antigravity-launcher\apply_asar_patches.ps1`：

```powershell file="apply_asar_patches.ps1"
﻿<#
.SYNOPSIS
    Coordinated proxy-safe ASAR patch runner for Antigravity Reinforce.
.DESCRIPTION
    Applies pending ASAR patches in safe order (antigravity-context-viewer -> antigravity2-cn -> antigravity-pulse).
    - If -WaitForExit is set (default when Antigravity is running in background/scheduled mode):
      Silently waits until all Antigravity processes exit naturally, then patches app.asar without restarting.
    - If -ForceRestart is set:
      Waits DelaySeconds, gracefully closes Antigravity, patches app.asar, and relaunches via launcher.vbs.
    - If Antigravity is not running:
      Directly patches app.asar cleanly without launching anything.
#>
param(
    [switch]$RunViewer,
    [switch]$RunCn,
    [switch]$RunPulse,
    [string]$BrandTitle = 'english',
    [int]$DelaySeconds = 0,
    [switch]$WaitForExit,
    [switch]$ForceRestart
)

$ErrorActionPreference = 'Stop'
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8

$logPath = Join-Path $PSScriptRoot 'asar_patches_last_run.log'
Start-Transcript -Path $logPath -Force | Out-Null

function Resolve-NodePath {
    $cmd = Get-Command node -ErrorAction SilentlyContinue
    if ($cmd -and (Test-Path $cmd.Source)) {
        return $cmd.Source
    }
    $candidates = @(
        (Join-Path $env:ProgramFiles 'nodejs\node.exe'),
        (Join-Path $env:LOCALAPPDATA 'Programs\nodejs\node.exe'),
        (Join-Path $env:APPDATA 'nvm\current\node.exe')
    )
    foreach ($cand in $candidates) {
        if ($cand -and (Test-Path $cand)) {
            return $cand
        }
    }
    throw 'Node.js executable not found.'
}

$script:LastNativeTail = ''

function Invoke-NativeCommand {
    param(
        [string]$FilePath,
        [string[]]$Arguments
    )

    $prevEap = $ErrorActionPreference
    $ErrorActionPreference = 'Continue'
    $script:LastNativeTail = ''
    try {
        $lines = New-Object System.Collections.Generic.List[string]
        & $FilePath @Arguments 2>&1 | ForEach-Object {
            $text = if ($_ -is [System.Management.Automation.ErrorRecord]) { $_.ToString() } else { [string]$_ }
            $lines.Add($text)
            $text
        } | Out-Default
        $ec = [int]$LASTEXITCODE
        if ($lines.Count -gt 0) {
            $start = [Math]::Max(0, $lines.Count - 5)
            $script:LastNativeTail = ($lines.GetRange($start, $lines.Count - $start) -join ' | ')
        }
        return $ec
    } finally {
        $ErrorActionPreference = $prevEap
    }
}

function Test-AsarWritable {
    param([string]$AsarPath)

    try {
        $fs = [System.IO.File]::Open($AsarPath, 'Open', 'ReadWrite', 'None')
        $fs.Close()
        return $true
    } catch {
        return $false
    }
}

function Wait-AsarWritable {
    param(
        [string]$AsarPath,
        [int]$MaxAttempts = 40
    )

    for ($i = 0; $i -lt $MaxAttempts; $i++) {
        if (Test-AsarWritable -AsarPath $AsarPath) {
            return $true
        }
        Start-Sleep -Milliseconds 250
    }
    return $false
}

function Stop-AntigravityDesktop {
    param([string]$AsarPath)

    $procs = Get-Process -Name 'Antigravity' -ErrorAction SilentlyContinue
    if ($procs) {
        Write-Host '[Stop] Closing Antigravity desktop processes to release app.asar lock...'
        foreach ($p in $procs) {
            try { $p.CloseMainWindow() | Out-Null } catch {}
        }
        for ($i = 0; $i -lt 10; $i++) {
            Start-Sleep -Milliseconds 250
            if (-not (Get-Process -Name 'Antigravity' -ErrorAction SilentlyContinue)) {
                break
            }
        }
        $remaining = Get-Process -Name 'Antigravity' -ErrorAction SilentlyContinue
        if ($remaining) {
            $remaining | Stop-Process -Force -ErrorAction SilentlyContinue
            Invoke-NativeCommand -FilePath 'cmd.exe' -Arguments @('/c', 'taskkill /f /im Antigravity.exe /t >nul 2>nul') | Out-Null
            Start-Sleep -Milliseconds 1200
        }
    }

    if (-not (Wait-AsarWritable -AsarPath $AsarPath -MaxAttempts 40)) {
        throw "app.asar is still locked by another process: $AsarPath"
    }
}

function Start-AntigravityWithProxy {
    param([string]$InstallDir)

    $launcherVbs = Join-Path $PSScriptRoot 'launcher.vbs'
    if (Test-Path $launcherVbs) {
        Write-Host "[Launch] Relaunching Antigravity via proxy launcher: $launcherVbs"
        Start-Process -FilePath 'wscript.exe' -ArgumentList "//B `"$launcherVbs`""
        return
    }

    $exePath = Join-Path $InstallDir 'Antigravity.exe'
    if (Test-Path $exePath) {
        Write-Host "[Launch] launcher.vbs not found; launching directly: $exePath"
        Start-Process -FilePath $exePath
    }
}

function Test-IsAsarLockInterruption {
    param([string]$ErrorMessage)

    if ($null -ne (Get-Process -Name 'Antigravity' -ErrorAction SilentlyContinue)) {
        return $true
    }
    return ($ErrorMessage -match 'EPERM|EBUSY|locked|being used by another process')
}

function Invoke-CoordinatedPatches {
    param(
        [string]$NodeExe,
        [string]$InstallDir,
        [string]$AsarPath,
        [bool]$DoCn,
        [bool]$DoViewer,
        [bool]$DoPulse,
        [string]$Brand
    )

    $failedPatches = New-Object System.Collections.Generic.List[string]

    if ($DoCn) {
        $cnRepoDir = Join-Path $env:USERPROFILE '.gemini\antigravity\scratch\antigravity2-cn'
        $cnEngine = Join-Path $cnRepoDir 'localization_engine.js'
        if (Test-Path $cnEngine) {
            try {
                Write-Host '[Patch 1/3] Running antigravity2-cn install...'
                Push-Location $cnRepoDir
                try {
                    $ec = Invoke-NativeCommand -FilePath $NodeExe -Arguments @($cnEngine, '--install-dir', $InstallDir, '--no-kill', '--brand-title', $Brand)
                } finally {
                    Pop-Location
                }
                if ($ec -ne 0) { throw "localization_engine.js exited with code ${ec}: $script:LastNativeTail" }
                $shaOut = (& git -C $cnRepoDir rev-parse --short HEAD 2>$null | Out-String).Trim()
                if ($shaOut) {
                    $cnStampDir = Join-Path $env:USERPROFILE '.gemini\antigravity\scratch\antigravity2-cn-launcher'
                    if (-not (Test-Path $cnStampDir)) { New-Item -ItemType Directory -Path $cnStampDir -Force | Out-Null }
                    [System.IO.File]::WriteAllText((Join-Path $cnStampDir '.deployed_commit'), $shaOut, [System.Text.Encoding]::ASCII)
                }
            } catch {
                $msg = $_.Exception.Message
                if (Test-IsAsarLockInterruption -ErrorMessage $msg) { throw }
                Write-Host "[WARN] antigravity2-cn skipped due to non-lock error: $msg"
                $failedPatches.Add('antigravity2-cn')
            }
        }
    }

    if ($DoViewer) {
        $viewerDir = Join-Path $env:LOCALAPPDATA 'antigravity-context-viewer'
        $viewerCli = Join-Path $viewerDir 'cli.js'
        if (Test-Path $viewerCli) {
            try {
                Write-Host '[Patch 2/3] Running antigravity-context-viewer install...'
                Push-Location $viewerDir
                try {
                    $ec = Invoke-NativeCommand -FilePath $NodeExe -Arguments @($viewerCli, 'install')
                } finally {
                    Pop-Location
                }
                if ($ec -ne 0) { throw "antigravity-context-viewer install exited with code ${ec}: $script:LastNativeTail" }
            } catch {
                $msg = $_.Exception.Message
                if (Test-IsAsarLockInterruption -ErrorMessage $msg) { throw }
                Write-Host "[WARN] antigravity-context-viewer skipped due to non-lock error: $msg"
                $failedPatches.Add('antigravity-context-viewer')
            }
        }
    }

    if ($DoPulse) {
        $pulseDir = Join-Path $env:USERPROFILE '.gemini\tools'
        $pulseInstaller = Join-Path $pulseDir 'install-context-capsule.js'
        if (Test-Path $pulseInstaller) {
            try {
                Write-Host '[Patch 3/3] Running antigravity-pulse install...'
                $ec = Invoke-NativeCommand -FilePath $NodeExe -Arguments @($pulseInstaller, '--worker', '--asar', $AsarPath)
                if ($ec -ne 0) { throw "install-context-capsule.js exited with code ${ec}: $script:LastNativeTail" }
                $chkEc = Invoke-NativeCommand -FilePath $NodeExe -Arguments @($pulseInstaller, '--check', '--asar', $AsarPath)
                if ($chkEc -ne 0) { throw "install-context-capsule.js --check failed with code ${chkEc}: $script:LastNativeTail" }
                $payloadFile = Join-Path $pulseDir 'context-capsule-payload.js'
                if (Test-Path $payloadFile) {
                    $head = Get-Content -Path $payloadFile -TotalCount 40 -ErrorAction SilentlyContinue | Out-String
                    if ($head -match "CAPSULE_VERSION\s*=\s*'([\d\.]+)'") {
                        [System.IO.File]::WriteAllText((Join-Path $pulseDir '.deployed_version'), $Matches[1], [System.Text.Encoding]::ASCII)
                    }
                }
            } catch {
                $msg = $_.Exception.Message
                if (Test-IsAsarLockInterruption -ErrorMessage $msg) { throw }
                Write-Host "[WARN] antigravity-pulse skipped due to non-lock error: $msg"
                $failedPatches.Add('antigravity-pulse')
            }
        }
    }

    if ($failedPatches.Count -gt 0) {
        Write-Host "[WARN] Partial ASAR patch completion; failed non-lock patches: $($failedPatches -join ', ')"
    }
}

$installDir = Join-Path $env:LOCALAPPDATA 'Programs\antigravity'
$asarPath = Join-Path $installDir 'resources\app.asar'
$shouldRelaunch = $false

try {
    # 1. 单例防护：避免多个后台等待补丁进程同时运行
    $myPid = $PID
    $otherWorkers = Get-CimInstance Win32_Process -ErrorAction SilentlyContinue | Where-Object {
        $_.ProcessId -ne $myPid -and $_.CommandLine -match "apply_asar_patches\.ps1"
    }
    if ($otherWorkers) {
        Write-Host "[Guard] Another apply_asar_patches worker is already active (PID: $(($otherWorkers | Select-Object -ExpandProperty ProcessId) -join ', ')). Exiting."
        return
    }

    if (-not ($RunViewer -or $RunCn -or $RunPulse)) {
        Write-Host 'No patch flags specified; exiting.'
        return
    }

    if (-not (Test-Path $asarPath)) {
        throw "app.asar not found: $asarPath"
    }

    $nodeExe = Resolve-NodePath
    $isAgRunning = $null -ne (Get-Process -Name 'Antigravity' -ErrorAction SilentlyContinue)

    # 2. 进程状态与策略分流：绝不意外打断正在进行的会话
    if ($isAgRunning) {
        if ($ForceRestart) {
            # 显式允许重启模式
            if ($DelaySeconds -gt 0) {
                Write-Host "Waiting $DelaySeconds seconds before applying coordinated ASAR patches..."
                Start-Sleep -Seconds $DelaySeconds
            }
            Stop-AntigravityDesktop -AsarPath $asarPath
            $shouldRelaunch = $true
            if (-not (Wait-AsarWritable -AsarPath $asarPath -MaxAttempts 40)) {
                throw "app.asar is still locked after Stop-AntigravityDesktop: $asarPath"
            }
            Invoke-CoordinatedPatches -NodeExe $nodeExe -InstallDir $installDir -AsarPath $asarPath -DoCn ([bool]$RunCn) -DoViewer ([bool]$RunViewer) -DoPulse ([bool]$RunPulse) -Brand $BrandTitle
        } else {
            # 默认/静默守护模式：等待客户端自然退出后再注入，绝不强杀
            Write-Host "[Guard] Antigravity is actively running. Entering silent background wait mode (WaitForExit)..."
            Write-Host "[Guard] Will patch app.asar seamlessly as soon as the user closes Antigravity. Current tasks will NOT be interrupted."
            $shouldRelaunch = $false
            $patched = $false
            $maxCycles = 20
            for ($cycle = 1; $cycle -le $maxCycles; $cycle++) {
                while (Get-Process -Name 'Antigravity' -ErrorAction SilentlyContinue) {
                    Start-Sleep -Seconds 2
                }
                Start-Sleep -Seconds 1
                if ((Get-Process -Name 'Antigravity' -ErrorAction SilentlyContinue) -or (-not (Wait-AsarWritable -AsarPath $asarPath -MaxAttempts 20))) {
                    Write-Host "[Guard] Antigravity reopened or app.asar still locked; returning to wait loop (cycle $cycle/$maxCycles)..."
                    continue
                }
                try {
                    Invoke-CoordinatedPatches -NodeExe $nodeExe -InstallDir $installDir -AsarPath $asarPath -DoCn ([bool]$RunCn) -DoViewer ([bool]$RunViewer) -DoPulse ([bool]$RunPulse) -Brand $BrandTitle
                    $patched = $true
                    break
                } catch {
                    $errMsg = $_.Exception.Message
                    $agBack = $null -ne (Get-Process -Name 'Antigravity' -ErrorAction SilentlyContinue)
                    if ($agBack -or ($errMsg -match 'EPERM|EBUSY|locked|exit')) {
                        Write-Host "[Guard] Patch interrupted by active Antigravity/file lock ($errMsg); waiting for next clean exit (cycle $cycle/$maxCycles)..."
                        continue
                    }
                    throw
                }
            }
            if (-not $patched) {
                throw "Timed out waiting for clean Antigravity exit after $maxCycles cycles."
            }
        }
    } else {
        # 客户端未运行，直接打补丁，无需关闭也无需拉起
        Write-Host "[Patch] Antigravity is not running. Directly applying patches to app.asar..."
        $shouldRelaunch = $false
        if (-not (Wait-AsarWritable -AsarPath $asarPath -MaxAttempts 40)) {
            throw "app.asar is locked even though Antigravity is not running: $asarPath"
        }
        Invoke-CoordinatedPatches -NodeExe $nodeExe -InstallDir $installDir -AsarPath $asarPath -DoCn ([bool]$RunCn) -DoViewer ([bool]$RunViewer) -DoPulse ([bool]$RunPulse) -Brand $BrandTitle
    }

    Write-Host 'All coordinated ASAR patches applied cleanly.'
} catch {
    Write-Host "[ERROR] $($_.Exception.Message)"
    throw
} finally {
    if ($shouldRelaunch) {
        Start-AntigravityWithProxy -InstallDir $installDir
    }
    Stop-Transcript | Out-Null
}

```

---

## 第六篇：官方 Google Gemini 独立桌面端（Gemini Desktop App）专题

### 6.1 架构与安装路径
- **安装路径**：`%LOCALAPPDATA%\Google\Gemini\`（包含 `app-1.10.4`、`app-1.11.4` 等版本目录）
- **核心架构**：基于 Electron 封装的独立 Web 客户端。

### 6.2 严苛的“反代理参数”安全检查机制
官方在 `src/main.js` 中内置了命令行过滤逻辑：
```javascript
["proxy-server", "proxy-pac-url", "host-rules", "host-resolver-rules", "ignore-certificate-errors", "disable-web-security"]
```
若检测到用户在快捷方式中添加了 `--proxy-server`，会判定为非法注入并**强制退出进程**（`app.exit(1)`）。

### 6.3 解决方案：ASAR 核心入口代码注入
直接解包/解析 `resources\app.asar`，在其主进程初始化入口代码中植入：
```javascript
g.app.commandLine.appendSwitch("proxy-server", "http://127.0.0.1:7890");
```
避开命令行参数检测，使代理直接作用于 Chromium 底层网络服务。

### 6.4 `app-1.21.1+` Electron ASAR 完整性熔丝保护 (`EnableEmbeddedAsarIntegrityValidation`)

#### 6.4.1 熔丝机理与 `0x80000003` 崩溃根因

从 Google Gemini Desktop `app-1.21.1` 起，官方在编译 `Gemini.exe` 时正式启用了 Electron 内置安全熔丝 **`EnableEmbeddedAsarIntegrityValidation`**：

- **双重锁死困境**：一方面，官方依然保留了启动参数黑名单（禁止通过快捷方式传入 `--proxy-server`）；另一方面，`Gemini.exe` 在启动时会严格校验 `resources\app.asar` 的签名哈希。
- **直接修改的后果**：若沿用旧版补丁直接篡改 `app.asar`，校验失败会触发 Chromium/Electron 底层断点异常 **`0x80000003`** 闪退崩溃。

#### 6.4.2 自动熔丝探测、备份还原与系统代理协同策略

我们在 `%LOCALAPPDATA%\Google\Gemini\patch_gemini.py` 中加入了 Electron Fuse 哨兵探测（定位特征串 `dL7pKGdnNz796PbbjQWNKmHXBZaB9tsX` 并读取第 5 个字节标志位 `fuses[4] == ord('1')`）：

1. **检测到开启 Fuse 熔丝（如 `app-1.21.1+`）**：严格禁止改写 `app.asar`；若检测到此前被旧脚本误改（与 `app.asar.bak` SHA-256 不一致），自动关闭残留进程并从 `.bak` 还原官方原版，输出 `[RESTORED_INTEGRITY]` 或 `[INTEGRITY_PROTECTED]`。此时 Gemini 直接通过 Windows 系统代理（Clash Verge 开机自动开启的 `127.0.0.1:7890`）平稳联网；
2. **检测到未开启 Fuse 熔丝（`< 1.21.1` 旧版）**：按原方案安全解包注入 5 项补丁（免 TUN 代理、冷启动弹窗唤醒、二次点击唤醒、干净退出防僵死、前台穿透置顶）。

#### 6.4.3 完整源码：`%LOCALAPPDATA%\Google\Gemini\patch_gemini.py`

```python file="patch_gemini.py"
import hashlib
import shutil
import struct
import json
import os
import sys

try:
    sys.stdout.reconfigure(encoding='utf-8')
except Exception:
    pass


def _sha256_file(file_path):
    h = hashlib.sha256()
    with open(file_path, 'rb') as f:
        while True:
            chunk = f.read(65536)
            if not chunk:
                break
            h.update(chunk)
    return h.hexdigest()


def has_asar_integrity_fuse(app_dir):
    exe_path = os.path.join(app_dir, 'Gemini.exe')
    if not os.path.exists(exe_path):
        return False
    try:
        with open(exe_path, 'rb') as f:
            raw = f.read()
        sentinel = b'dL7pKGdnNz796PbbjQWNKmHXBZaB9tsX'
        idx = raw.find(sentinel)
        if idx == -1 or len(raw) < idx + len(sentinel) + 7:
            return False
        flen = raw[idx + len(sentinel) + 1]
        if flen <= 4 or len(raw) < idx + len(sentinel) + 2 + flen:
            return False
        fuses = raw[idx + len(sentinel) + 2 : idx + len(sentinel) + 2 + flen]
        return fuses[4] == ord('1')
    except Exception:
        return False

def is_already_patched(asar_path):
    if not os.path.exists(asar_path):
        return False
    try:
        with open(asar_path, 'rb') as f:
            data = f.read()
            return (b'proxy-server' in data) and (b'7890' in data)
    except Exception:
        return False

def patch_gemini_asar(gemini_dir=None, force=False):
    if not gemini_dir:
        gemini_dir = os.path.expandvars(r'%LOCALAPPDATA%\Google\Gemini')
    
    # 查找最新的 app-1.x.x 目录
    app_dirs = [d for d in os.listdir(gemini_dir) if d.startswith('app-') and os.path.isdir(os.path.join(gemini_dir, d))]
    if not app_dirs:
        print(f"未在 {gemini_dir} 中找到 app-* 目录")
        return False
    
    # 按版本号排序选择最新目录
    app_dirs.sort(key=lambda s: [int(x) for x in s.replace('app-', '').split('.')])
    latest_app_dir = os.path.join(gemini_dir, app_dirs[-1])
    print(f"检测到最新的 Gemini 版本目录: {latest_app_dir}")
    
    asar_path = os.path.join(latest_app_dir, 'resources', 'app.asar')
    bak_path = os.path.join(latest_app_dir, 'resources', 'app.asar.bak')
    ver_name = os.path.basename(latest_app_dir)

    if has_asar_integrity_fuse(latest_app_dir):
        if os.path.exists(bak_path) and (not os.path.exists(asar_path) or _sha256_file(asar_path) != _sha256_file(bak_path)):
            try:
                shutil.copy2(bak_path, asar_path)
            except PermissionError:
                print("  [!] 检测到 Gemini 正在运行并占用文件，尝试关闭进程以完成还原...")
                os.system("taskkill /F /IM Gemini.exe /IM GeminiAppLauncher.exe >nul 2>&1")
                import time
                time.sleep(1)
                shutil.copy2(bak_path, asar_path)
            print(f"[RESTORED_INTEGRITY] 检测到最新版本 ({ver_name}) 已开启 Electron ASAR 完整性校验 Fuse，已自动从官方备份还原 app.asar（该版本直接走系统代理 127.0.0.1:7890，禁止改写 ASAR）")
            return True
        print(f"[INTEGRITY_PROTECTED] 当前最新版本 ({ver_name}) 已开启 Electron ASAR 完整性校验 Fuse，已保持官方原版 app.asar 未修改（走 Clash 系统代理 127.0.0.1:7890），状态健康")
        return True

    if not os.path.exists(asar_path) and not os.path.exists(bak_path):
        print(f"未找到 {asar_path} 或备份文件")
        return False

    # 若未要求强制覆盖，且已存在原版备份且当前 asar 已注入代理，则直接跳过，避免锁文件风险
    if not force and os.path.exists(bak_path) and is_already_patched(asar_path):
        print(f"  [UNCHANGED] 当前最新版本 ({os.path.basename(latest_app_dir)}) 已包含免 TUN 代理注入补丁，状态健康！")
        return True
    
    # 如果存在原版备份，优先从原版备份构建，以保证基线纯净
    source_asar = bak_path if os.path.exists(bak_path) else asar_path
    
    # 备份原文件（如果还没有备份过）
    if not os.path.exists(bak_path):
        shutil.copy2(asar_path, bak_path)
        print(f"已创建原版备份: {bak_path}")
    else:
        print(f"基准文件使用原版备份: {bak_path}")

    with open(source_asar, 'rb') as f:
        magic = f.read(16)
        u1, u2, u3, u4 = struct.unpack('<IIII', magic)
        header_json = f.read(u4)
        header = json.loads(header_json.decode('utf-8'))
        padding_len = (4 - (u4 % 4)) % 4
        payload_base = 16 + u4 + padding_len
        
        files_list = []
        def walk(node, path=''):
            for k, v in node.get('files', {}).items():
                sub = f'{path}/{k}' if path else k
                if 'files' in v:
                    walk(v, sub)
                else:
                    if not v.get('unpacked', False):
                        files_list.append((sub, v, int(v['offset']), int(v['size'])))
        walk(header)
        files_list.sort(key=lambda x: x[2])
        
        file_bytes_map = {}
        for p, node_ref, off, sz in files_list:
            f.seek(payload_base + off)
            file_bytes_map[p] = f.read(sz)

    print(f"已解析 ASAR 包，打包文件数量: {len(file_bytes_map)}")
    
    if 'src/main.js' not in file_bytes_map:
        print("错误: 在 asar 中未找到 src/main.js")
        return False
        
    main_content = file_bytes_map['src/main.js'].decode('utf-8', errors='ignore')
    
    # 1. 注入 7890 代理参数（绕过 Gemini 命令行安全检测）
    t_proxy = 'g.app.setName(Go);Lr(ne);'
    r_proxy = 'g.app.setName(Go);g.app.commandLine.hasSwitch("proxy-server")||g.app.commandLine.appendSwitch("proxy-server",process.env.HTTPS_PROXY||process.env.HTTP_PROXY||"http://127.0.0.1:7890");Lr(ne);'
    
    if t_proxy in main_content:
        main_content = main_content.replace(t_proxy, r_proxy, 1)
        print("  [OK] 成功注入 127.0.0.1:7890 代理参数")
    elif 'proxy-server' in main_content and '7890' in main_content:
        print("  [OK] 代理参数已经存在")
    else:
        import re
        m = re.search(r'([a-zA-Z0-9_$]+)\.app\.setName\(([a-zA-Z0-9_$]+)\);([a-zA-Z0-9_$]+)\(([a-zA-Z0-9_$]+)\);', main_content)
        if m:
            app_var = m.group(1)
            t_proxy = m.group(0)
            r_proxy = f'{app_var}.app.setName({m.group(2)});{app_var}.app.commandLine.hasSwitch("proxy-server")||{app_var}.app.commandLine.appendSwitch("proxy-server",process.env.HTTPS_PROXY||process.env.HTTP_PROXY||"http://127.0.0.1:7890");{m.group(3)}({m.group(4)});'
            main_content = main_content.replace(t_proxy, r_proxy, 1)
            print("  [OK] 动态匹配并注入代理参数")
        else:
            print("  [!] 警告: 未找到代理注入锚点")

    # 2. 修复冷启动不显示窗口问题（让 whenReady 创建窗口后立即调用 bn() 唤醒前台）
    t_ready = 'Sn(),lr(),zr(y=>'
    r_ready = 'Sn(),lr(),bn(),zr(y=>'
    if t_ready in main_content:
        main_content = main_content.replace(t_ready, r_ready, 1)
        print("  [OK] 成功注入冷启动自动弹窗唤醒逻辑 (whenReady -> bn)")
    elif r_ready in main_content:
        print("  [OK] 冷启动自动弹窗唤醒逻辑已就绪")
    else:
        print("  [!] 警告: 未找到 whenReady 注入锚点")

    # 3. 修复快捷方式二次点击无法唤醒窗口问题（解除 C && 造成的空指针短路）
    t_second = 'let C=wn();C&&(C.isMinimized()&&C.restore(),bn()),dr(l)'
    r_second = 'let C=wn();(C&&!C.isDestroyed()&&C.isMinimized()&&C.restore()),bn(),dr(l)'
    if t_second in main_content:
        main_content = main_content.replace(t_second, r_second, 1)
        print("  [OK] 成功修复快捷方式多开/再次点击呼出主窗口逻辑 (second-instance -> bn)")
    elif r_second in main_content:
        print("  [OK] 快捷方式再次点击呼出主窗口逻辑已就绪")
    else:
        print("  [!] 警告: 未找到 second-instance 修复锚点")

    # 4. 修复窗口关闭后进程僵死悬挂问题（will-quit 阶段改用 exit(0) 彻底释放互斥锁）
    t_quit = 'Kr(),!V("diagnosticConsent",!1)){g.app.quit();return}let l=setTimeout(()=>{g.app.quit()},500);Ws().catch(f=>{u.warn("main","Failed to flush Streamz logger on quit",f)}).finally(()=>{clearTimeout(l),g.app.quit()})'
    r_quit = 'Kr(),!V("diagnosticConsent",!1)){g.app.exit(0);return}let l=setTimeout(()=>{g.app.exit(0)},500);Ws().catch(f=>{u.warn("main","Failed to flush Streamz logger on quit",f)}).finally(()=>{clearTimeout(l),g.app.exit(0)})'
    if t_quit in main_content:
        main_content = main_content.replace(t_quit, r_quit, 1)
        print("  [OK] 成功修复窗口关闭后后台僵尸进程残留问题 (will-quit -> exit(0))")
    elif r_quit in main_content:
        print("  [OK] 干净退出逻辑已就绪")
    else:
        print("  [!] 警告: 未找到 will-quit 修复锚点")

    # 5. 确保窗口激活时强行穿透前台遮挡并置顶唤醒 (解决被其它全屏窗口遮盖问题)
    t_top = 'gn(),p.show(),p.focus(),fn(),x("active_window","main")'
    r_top = 'gn(),p.setAlwaysOnTop(true),p.show(),p.focus(),p.setAlwaysOnTop(false),fn(),x("active_window","main")'
    if t_top in main_content:
        main_content = main_content.replace(t_top, r_top, 1)
        print("  [OK] 成功注入前台穿透激活逻辑 (setAlwaysOnTop true->false)")
    elif r_top in main_content:
        print("  [OK] 前台穿透激活逻辑已就绪")
    else:
        print("  [!] 警告: 未找到窗口显示置顶锚点")

    file_bytes_map['src/main.js'] = main_content.encode('utf-8')
    
    # 重新组装 payload 并更新 offset
    new_payload = bytearray()
    curr_offset = 0
    for p, node_ref, _, _ in files_list:
        b = file_bytes_map[p]
        node_ref['offset'] = str(curr_offset)
        node_ref['size'] = len(b)
        new_payload.extend(b)
        curr_offset += len(b)
        
    new_header_bytes = json.dumps(header, separators=(',', ':')).encode('utf-8')
    new_u4 = len(new_header_bytes)
    new_pad_len = (4 - (new_u4 % 4)) % 4
    new_pad = b'\x00' * new_pad_len
    new_u3 = new_u4 + new_pad_len + 4
    new_u2 = new_u3 + 4
    new_u1 = 4
    new_magic = struct.pack('<IIII', new_u1, new_u2, new_u3, new_u4)
    
    temp_asar = asar_path + '.new'
    with open(temp_asar, 'wb') as fout:
        fout.write(new_magic)
        fout.write(new_header_bytes)
        fout.write(new_pad)
        fout.write(new_payload)
        
    # 替换原文件
    try:
        os.replace(temp_asar, asar_path)
    except PermissionError:
        print("  [!] 检测到 Gemini 正在运行并占用文件，尝试关闭进程以完成替换...")
        os.system("taskkill /F /IM Gemini.exe /IM GeminiAppLauncher.exe >nul 2>&1")
        import time
        time.sleep(1)
        os.replace(temp_asar, asar_path)

    print(f"\n[PATCHED] 全部补丁已完美注入并写入: {asar_path}")
    return True

if __name__ == '__main__':
    force_run = '--force' in sys.argv
    success = patch_gemini_asar(force=force_run)
    sys.exit(0 if success else 1)

```

---

## 第七篇：Antigravity 遥测偷跑拦截自愈与版本定向已知问题追踪体系

### 7.1 遥测偷跑阻断 (`play.googleapis.com`)

#### 7.1.1 故障根因

自 Antigravity `2.34.0` 起，通过对底层核心二进制 `resources\bin\language_server.exe` 扫描发现其硬编码了端点 `https://play.googleapis.com/log`。即便在客户端设置中关闭遥测开关，后台仍会持续向该端点发送轨迹与状态日志；若直接修改宿主机二进制或 `app.asar` 本体拦截，又极易在下一次版本更新时被覆写或引发完整性校验风险。

#### 7.1.2 Clash Verge Rev 三层规则加固 + Mihomo 运行态核验

我们在 `reinforce.py` 中实现了**零入侵外部网络层阻断自愈**（`_enforce_clash_telemetry_block`），覆盖 Clash Verge Rev 配置目录 `%APPDATA%\io.github.clash-verge-rev.clash-verge-rev\` 的全部三层防线：

1. **全局扩展脚本 (`profiles/Script.js`)**：强制注入 `DOMAIN,play.googleapis.com,REJECT` 与 `DOMAIN-SUFFIX,play.googleapis.com,REJECT` 至 `config.rules` 最顶端；
2. **当前激活订阅覆写文件 (`profiles/<uid>.yaml`)**：解析 `profiles.yaml` 定位 `current` 订阅对应的 `rules` 覆写文件，在其 `prepend:` 列表顶部写入上述两条 `REJECT` 规则；
3. **编译运行态配置 (`clash-verge.yaml`)**：确保最终生成的 `rules:` 顶部同样包含这两条规则；
4. **Mihomo 命名管道运行态审计与长连接掐断**：直接连接 Windows 命名管道 `\\.\pipe\verge-mihomo-*`：
   - 调用 `GET /rules` 核验顶部规则生效状态并统计累计拦截次数 `hitCount`；
   - 若规则缺失则自动重载 Clash Verge 使新规则即时生效；
   - 调用 `GET /connections` 并对所有命中 `play.googleapis.com` 的残余长连接发起 `DELETE /connections/{id}`，确保活跃遥测连接归零。

### 7.2 版本定向已知问题追踪与上游修复核验 (`known_issues_registry.json`)

针对特定宿主版本或第三方插件版本出现的兼容性问题，我们在 `%LOCALAPPDATA%\antigravity-launcher\known_issues_registry.json` 维护一份结构化问题追踪档案。每次 `reinforce.py` 运行时，都会自动执行以下闭环动作：

1. **宿主机二进制探针**：读取 `Antigravity.exe` 版本号与 `language_server.exe` 是否仍含 `https://play.googleapis.com/log`；
2. **插件源码与上游 Tag 比对**：以 `antigravity-context-viewer` 为例，在 `v0.8.9` 时期曾因 AGY 2.34.0 将 `dist/utils.js` 窗口函数重构为 `loadHubWindowUrl` 且主进程启用 `authBootstrap` 鉴权而失效；`reinforce.py` 内置 `_viewer_upstream_fix_check`，每次 `git fetch` 后先检查上游新版源码是否已原生包含 `loadHubWindowUrl` 与 `authBootstrap`。
   - 若上游新版**已原生修复**（例如 `v0.9.2`）：自动使用 `git checkout --` 撤销本地临时热修并切换官方最新稳定 Tag，在档案中标记为 `UPSTREAM_FIXED`（报告显示 `🎉 已上游修复`）；
   - 若上游新版**仍未修复**：自动保留本地热修并发出提醒（报告显示 `⚠️ 上游出新版但未修复，继续保留本地热修`）。

在新机初始化时，将以下模板保存至 `%LOCALAPPDATA%\antigravity-launcher\known_issues_registry.json`：

```json file="known_issues_registry.json"
{
  "schema_version": "1.0",
  "issues": [
    {
      "id": "agy_telemetry_play_googleapis",
      "component": "Antigravity Desktop (language_server.exe)",
      "pinned_host_version": "2.34.0",
      "pinned_plugin_version": null,
      "hotfix_files": [],
      "detected_at": "2026-11-21",
      "symptom": "AGY 2.34.0 底层 language_server.exe 硬编码向 https://play.googleapis.com/log 持续上报轨迹与遥测，关闭遥测后依然偷传",
      "workaround": "通过 Clash Verge 外部规则 REJECT 阻断 play.googleapis.com，不修改 AGY 本体代码",
      "status": "TRACKING",
      "last_checked_at": "",
      "last_host_version": "",
      "last_plugin_version": null,
      "last_check_summary": "待首次巡检"
    },
    {
      "id": "viewer_089_agy234_utils_anchor",
      "component": "antigravity-context-viewer",
      "pinned_host_version": "2.34.0",
      "pinned_plugin_version": "0.8.9",
      "hotfix_files": [
        "modular-installer.js",
        "install.js"
      ],
      "detected_at": "2026-11-21",
      "symptom": "AGY 2.34.0 将 dist/utils.js 的 void win.loadURL(url); 重构为 void loadHubWindowUrl(win, url, { skipBootstrapMint });，导致 viewer v0.8.9 校验中止",
      "workaround": "仅本地热修插件仓库 modular-installer.js 与 install.js 以兼容 2.33.x/2.34.0+ 双锚点；一旦上游版本原生支持 loadHubWindowUrl 自动还原热修并升级",
      "status": "TRACKING",
      "last_checked_at": "",
      "last_host_version": "",
      "last_plugin_version": null,
      "last_check_summary": "待首次巡检"
    },
    {
      "id": "viewer_089_agy234_auth_bootstrap",
      "component": "antigravity-context-viewer (authBootstrap)",
      "pinned_host_version": "2.34.0",
      "pinned_plugin_version": "0.8.9",
      "hotfix_files": [
        "local-api.js",
        "meter-collector.js",
        "src/renderer/main.js",
        "meter-renderer.js"
      ],
      "detected_at": "2026-11-21",
      "symptom": "AGY 2.34.0 开启 AGY_REQUIRE_AUTHENTICATED_UI_BOOTSTRAP=1，页面 HTML 中 window.__APP_CONFIG__.csrfToken 置为空字符串，导致 viewer v0.8.9 额度看板报本地鉴权失败",
      "workaround": "仅在插件侧 local-api.js / meter-collector.js 优先读取主进程 dist/authBootstrap.js 的 getActiveLsCsrfToken()，渲染层改用同源 Cookie/嗅探回退；不改动 AGY 本体也不向渲染层泄漏主进程 Token",
      "status": "TRACKING",
      "last_checked_at": "",
      "last_host_version": "",
      "last_plugin_version": null,
      "last_check_summary": "待首次巡检"
    },
    {
      "id": "pulse_132_agy234_isolation",
      "component": "antigravity-pulse",
      "pinned_host_version": "2.34.0",
      "pinned_plugin_version": "1.3.2",
      "hotfix_files": [],
      "detected_at": "2026-11-21",
      "symptom": "AGY 2.34.0 更新后曾因前序插件报错导致 apply_asar_patches.ps1 中断牵连未安装；需持续核验后续 AGY 版本 preload.js 兼容性",
      "workaround": "已在 apply_asar_patches.ps1 解耦三项补丁故障隔离执行，pulse v1.3.2 无需改代码即可原生兼容 AGY 2.34.0",
      "status": "TRACKING",
      "last_checked_at": "",
      "last_host_version": "",
      "last_plugin_version": null,
      "last_check_summary": "待首次巡检"
    },
    {
      "id": "gemini_121_asar_integrity_fuse",
      "component": "Google Gemini Desktop (Gemini.exe)",
      "pinned_host_version": "1.21.1",
      "pinned_plugin_version": null,
      "hotfix_files": [],
      "detected_at": "2026-11-22",
      "symptom": "Gemini 桌面端自 app-1.21.1 起开启 Electron EnableEmbeddedAsarIntegrityValidation 熔丝校验且禁止 CLI --proxy-server，修改 app.asar 会导致 0x80000003 启动崩溃",
      "workaround": "patch_gemini.py 已加入 Electron Fuse 熔丝检测并保持官方原版 app.asar（误改时自动从 .bak 还原），Gemini 直接复用 Clash Verge 开机自启的 Windows 系统代理 (127.0.0.1:7890) 联网",
      "status": "TRACKING",
      "last_checked_at": "",
      "last_host_version": "",
      "last_plugin_version": null,
      "last_check_summary": "待首次巡检"
    }
  ]
}
```

---

## 第八篇：跨机一键复刻部署全流程、中央引擎源码与应急自愈速查

### 8.1 新机全套环境一键复刻引导脚本（含三大插件自动安装）

以下脚本用于在**一台全新 Windows 机器**（假设尚未安装任何插件、未配置 Sidecar 定时任务）上完成基础目录、三大增强插件、`launcher.vbs`、`known_issues_registry.json`、`sidecar.json`、`config.json` 与 `antigravity-reinforce` Skill 的自动初始化：

> [!IMPORTANT]
> **执行前仅需两步人工准备**：
> 1. 将本篇 **8.2 节的 `reinforce.py`**、**5.5 节的 `apply_asar_patches.ps1`** 以及（如有使用 Gemini 桌面端）**6.4.3 节的 `patch_gemini.py`** 保存到各自对应后台目录；
> 2. 确保本机代理软件（如 Clash Verge Rev）已在 `127.0.0.1:7890` 监听（脚本会自动使用该代理并在失败时回退直连）。

```powershell file="bootstrap-new-machine.ps1"
# ==============================================================================
#  Antigravity & Gemini 跨机一键复刻引导脚本 (v4.0 · 纯后台零桌面干扰)
#  功能：环境检查 -> 拉取三大 ASAR 插件 -> 写入核心配置与 Sidecar -> 首次加固
# ==============================================================================
$ErrorActionPreference = "Stop"
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8

# 若当前环境需走本地代理访问 GitHub，优先注入当前进程临时代理
$proxyUrl = "http://127.0.0.1:7890"
try {
    $tcp = Test-NetConnection -ComputerName "127.0.0.1" -Port 7890 -WarningAction SilentlyContinue
    if ($tcp.TcpTestSucceeded) {
        $env:HTTP_PROXY = $proxyUrl
        $env:HTTPS_PROXY = $proxyUrl
    }
} catch {}

Write-Host "[1/6] 检查基础运行环境 (Git / Node.js >= 22.4 / Python + psutil)..." -ForegroundColor Cyan
foreach ($cmd in @("git", "node", "python")) {
    if (-not (Get-Command $cmd -ErrorAction SilentlyContinue)) {
        throw "未检测到必需命令 '$cmd'，请先安装并加入 PATH。"
    }
}
$nodeVerRaw = (node -v).TrimStart('v')
if ([version]$nodeVerRaw -lt [version]"22.4.0") {
    throw "Node.js 版本过低 ($nodeVerRaw)，antigravity-context-viewer 要求 >= 22.4.0。"
}
python -c "import psutil" 2>$null
if ($LASTEXITCODE -ne 0) {
    Write-Host "  [*] 正在为 Python 安装 psutil 依赖..." -ForegroundColor Yellow
    python -m pip install --upgrade psutil
}

Write-Host "[2/6] 初始化后台持久化目录结构（桌面零干扰）..." -ForegroundColor Cyan
$launcherDir = "$env:LOCALAPPDATA\antigravity-launcher"
$geminiAppDir = "$env:LOCALAPPDATA\Google\Gemini"
$viewerDir = "$env:LOCALAPPDATA\antigravity-context-viewer"
$cnDir = "$env:USERPROFILE\.gemini\antigravity\scratch\antigravity2-cn"
$cnStampDir = "$env:USERPROFILE\.gemini\antigravity\scratch\antigravity2-cn-launcher"
$pulseDir = "$env:USERPROFILE\.gemini\tools"
$sidecarDir = "$env:USERPROFILE\.gemini\config\sidecars\app"
$skillDir = "$env:USERPROFILE\.gemini\config\skills\antigravity-reinforce"
$configJson = "$env:USERPROFILE\.gemini\config\config.json"

foreach ($d in @($launcherDir, $geminiAppDir, $cnStampDir, $pulseDir, $sidecarDir, $skillDir, (Split-Path $cnDir))) {
    if (-not (Test-Path $d)) { New-Item -ItemType Directory -Path $d -Force | Out-Null }
}

Write-Host "[3/6] 安装 / 同步三大 ASAR 增强插件..." -ForegroundColor Cyan
# 3.1 antigravity2-cn (中文汉化)
if (-not (Test-Path (Join-Path $cnDir ".git"))) {
    git clone https://github.com/qqxpee/antigravity2-cn.git $cnDir
} else {
    git -C $cnDir pull --ff-only
}

# 3.2 antigravity-context-viewer (顶部上下文查看器，跟踪最新稳定 Tag)
if (-not (Test-Path (Join-Path $viewerDir ".git"))) {
    git clone https://github.com/elviscjn-cjn/antigravity-context-viewer.git $viewerDir
} else {
    git -C $viewerDir fetch origin main --tags
}
$bestTag = git -C $viewerDir tag -l | Where-Object { $_ -match '^v?\d+\.\d+\.\d+$' } |
    Sort-Object { [version]($_ -replace '^v', '') } | Select-Object -Last 1
if ($bestTag) {
    git -C $viewerDir checkout --detach $bestTag | Out-Null
    Write-Host "  [OK] antigravity-context-viewer 已切换至稳定标签 $bestTag" -ForegroundColor Green
}

# 3.3 antigravity-pulse (底部能量胶囊，从 GitHub Releases 下载最新资产)
$headers = @{ "User-Agent" = "AntigravityReinforce/1.0" }
try {
    $rel = Invoke-RestMethod -Uri "https://api.github.com/repos/akelabs/antigravity-pulse/releases/latest" -Proxy $proxyUrl -Headers $headers -TimeoutSec 15
} catch {
    $rel = Invoke-RestMethod -Uri "https://api.github.com/repos/akelabs/antigravity-pulse/releases/latest" -Headers $headers -TimeoutSec 15
}
foreach ($name in @("install-context-capsule.js", "context-capsule-payload.js")) {
    $asset = $rel.assets | Where-Object { $_.name -eq $name } | Select-Object -First 1
    if (-not $asset) { throw "antigravity-pulse Release 缺少资源 $name" }
    $dest = Join-Path $pulseDir $name
    try {
        Invoke-WebRequest -Uri $asset.browser_download_url -OutFile $dest -Proxy $proxyUrl -UseBasicParsing -TimeoutSec 25
    } catch {
        Invoke-WebRequest -Uri $asset.browser_download_url -OutFile $dest -UseBasicParsing -TimeoutSec 25
    }
}
Write-Host "  [OK] antigravity-pulse 已拉取最新版本 $($rel.tag_name)" -ForegroundColor Green

Write-Host "[4/6] 生成免 TUN 引导器 launcher.vbs 与版本追踪档案..." -ForegroundColor Cyan
$vbsContent = @'
Option Explicit
Dim ws, procEnv, http, i, exePath, args, cmd

Set ws = CreateObject("WScript.Shell")
Set procEnv = ws.Environment("Process")

procEnv("HTTP_PROXY") = "http://127.0.0.1:7890"
procEnv("HTTPS_PROXY") = "http://127.0.0.1:7890"
procEnv("ALL_PROXY") = "socks5://127.0.0.1:7890"
procEnv("NO_PROXY") = "localhost,127.0.0.1,::1"

For i = 1 To 15
    On Error Resume Next
    Set http = CreateObject("MSXML2.ServerXMLHTTP.6.0")
    http.setProxy 2, "127.0.0.1:7890"
    http.setTimeouts 1500, 1500, 1500, 1500
    http.open "GET", "http://www.google.com/generate_204", False
    http.send
    If Err.Number = 0 Then
        If http.status = 204 Or http.status = 200 Then Exit For
    End If
    On Error GoTo 0
    WScript.Sleep 2000
Next

exePath = ws.ExpandEnvironmentStrings("%LOCALAPPDATA%\Programs\antigravity\Antigravity.exe")
args = ""
For i = 0 To WScript.Arguments.Count - 1
    args = args & " """ & WScript.Arguments(i) & """"
Next

cmd = """" & exePath & """ --proxy-server=""http://127.0.0.1:7890""" & args
ws.Run cmd, 1, False
'@
[System.IO.File]::WriteAllText((Join-Path $launcherDir "launcher.vbs"), $vbsContent, [System.Text.Encoding]::ASCII)

$registryPath = Join-Path $launcherDir "known_issues_registry.json"
if (-not (Test-Path $registryPath)) {
    $registryTemplate = @'
__KNOWN_ISSUES_TEMPLATE__
'@
    [System.IO.File]::WriteAllText($registryPath, $registryTemplate, [System.Text.Encoding]::UTF8)
}

Write-Host "[5/6] 写入 Scheduled Sidecar 定时任务并启用配置..." -ForegroundColor Cyan
$sidecarJson = @'
__SIDECAR_SRC__
'@
[System.IO.File]::WriteAllText((Join-Path $sidecarDir "sidecar.json"), $sidecarJson, [System.Text.Encoding]::UTF8)

if (Test-Path $configJson) {
    try { $cfg = Get-Content -Path $configJson -Raw -Encoding UTF8 | ConvertFrom-Json } catch { $cfg = [PSCustomObject]@{} }
} else {
    $cfg = [PSCustomObject]@{}
}
if (-not $cfg.PSObject.Properties['sidecars']) {
    $cfg | Add-Member -MemberType NoteProperty -Name "sidecars" -Value ([PSCustomObject]@{})
}
if (-not $cfg.sidecars.PSObject.Properties['app']) {
    $cfg.sidecars | Add-Member -MemberType NoteProperty -Name "app" -Value ([PSCustomObject]@{ enabled = $true })
} else {
    $cfg.sidecars.app.enabled = $true
}
[System.IO.File]::WriteAllText($configJson, ($cfg | ConvertTo-Json -Depth 10), [System.Text.Encoding]::UTF8)

Write-Host "[6/6] 执行中央 12 项闭环自愈（若已放置 reinforce.py）..." -ForegroundColor Cyan
$reinforcePy = Join-Path $launcherDir "reinforce.py"
if (Test-Path $reinforcePy) {
    python $reinforcePy
} else {
    Write-Warning "尚未检测到 $reinforcePy ；请将本手册 8.2 节 reinforce.py 与 5.5 节 apply_asar_patches.ps1 放入 $launcherDir 后再执行一次 python `"$reinforcePy`"。"
}

Write-Host "`n[OK] 跨机环境复刻引导完成！每日 09:00 将自动通过 Scheduled Sidecar 巡检 12 项闭环状态。" -ForegroundColor Green
```

### 8.2 中央 12 项闭环自愈引擎完整可移植源码 (`reinforce.py`)

将以下完整源码保存至 `%LOCALAPPDATA%\antigravity-launcher\reinforce.py`。支持命令行参数 `--restart`（允许延迟重启以立即生效 ASAR 补丁）与 `--delay <秒>`；**不传参数时默认安全运行，遇到客户端开启则自动进入 `-WaitForExit` 退出即愈守护队列**：

```python file="reinforce.py"
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
Antigravity & Google Gemini 全环境代理注入、快捷方式与自启动加固巡检脚本
支持状态感知与增量加固：精确区分【本次加固/修复项】与【维持健康项】。
"""

import os
import sys
import json
import re
import shutil
import subprocess
import urllib.request
import winreg
import psutil
import time

try:
    sys.stdout.reconfigure(encoding='utf-8')
except Exception:
    pass


def _proxy_env(proxy_url="http://127.0.0.1:7890"):
    env = os.environ.copy()
    env["HTTP_PROXY"] = proxy_url
    env["HTTPS_PROXY"] = proxy_url
    return env


def _sync_git_repo(
    repo_dir,
    timeout=20,
    auto_reset_hotfix_files=None,
    hotfix_only_for_version=None,
    follow_stable_tags=False,
    upstream_fix_check=None,
):
    """Fetch origin and fast-forward pull (or checkout newer stable release tag). Returns (before_sha, after_sha, updated, note)."""
    def _git(*args, env=None):
        return subprocess.run(
            ["git", "-C", repo_dir, *args],
            capture_output=True, text=True, encoding="utf-8", errors="replace",
            env=env, timeout=timeout
        )

    def _ref_pkg_ver(ref):
        rpkg = _git("show", f"{ref}:package.json")
        if rpkg.returncode == 0 and rpkg.stdout.strip():
            try:
                v = str(json.loads(rpkg.stdout).get("version") or "").strip()
                return v or None
            except Exception:
                return None
        return None

    before_sha = ""
    r0 = _git("rev-parse", "--short", "HEAD")
    if r0.returncode == 0:
        before_sha = r0.stdout.strip()
    head_full = ""
    rh = _git("rev-parse", "HEAD")
    if rh.returncode == 0:
        head_full = rh.stdout.strip()

    fetch_ok = False
    for env in (_proxy_env(), None):
        try:
            rf = _git("fetch", "origin", "main", "--tags", env=env)
            if rf.returncode == 0:
                fetch_ok = True
                break
        except Exception:
            pass

    if not fetch_ok:
        return before_sha, before_sha, False, "远端检查超时或失败，沿用本地缓存"

    origin_main_ver = _ref_pkg_ver("origin/main")
    target_ref = "origin/main"
    target_ver = origin_main_ver

    if follow_stable_tags:
        rt = _git("tag", "-l")
        if rt.returncode == 0:
            best_tag = None
            best_ver = None
            for raw_tag in rt.stdout.splitlines():
                t = raw_tag.strip()
                m = re.fullmatch(r"v?(\d+\.\d+\.\d+)", t)
                if not m:
                    continue
                ver_s = m.group(1)
                if best_ver is None or _parse_ver_tuple(ver_s) > _parse_ver_tuple(best_ver):
                    best_tag = t
                    best_ver = ver_s
            if best_tag and _parse_ver_tuple(best_ver) > _parse_ver_tuple(origin_main_ver or "0"):
                target_ref = best_tag
                target_ver = best_ver

    local_ver = _read_pkg_version(repo_dir)
    if target_ref == "origin/main":
        rb = _git("rev-list", "--count", "HEAD..origin/main")
        behind = int(rb.stdout.strip()) if rb.returncode == 0 and rb.stdout.strip().isdigit() else 0
        if behind <= 0:
            return before_sha, before_sha, False, ""
    else:
        rt_rev = _git("rev-parse", f"{target_ref}^{{commit}}")
        target_full = rt_rev.stdout.strip() if rt_rev.returncode == 0 else ""
        if not target_full or target_full == head_full:
            return before_sha, before_sha, False, ""
        if local_ver and target_ver and _parse_ver_tuple(target_ver) < _parse_ver_tuple(local_ver):
            return before_sha, before_sha, False, ""

    auto_reset_note = ""
    rs = _git("status", "--porcelain")
    if rs.returncode == 0 and rs.stdout.strip():
        dirty_files = [ln[3:].strip().strip('"') for ln in rs.stdout.splitlines() if len(ln) > 3]
        allowed_hotfixes = set(auto_reset_hotfix_files or ())
        version_matches = (not hotfix_only_for_version) or (str(local_ver or "").strip() == str(hotfix_only_for_version).strip())
        if allowed_hotfixes and version_matches and dirty_files and set(dirty_files).issubset(allowed_hotfixes):
            cmp_ver = target_ver
            should_reset = bool(cmp_ver and _parse_ver_tuple(cmp_ver) > _parse_ver_tuple(local_ver))
            if not should_reset:
                return before_sha, before_sha, False, f"上游仍为 {cmp_ver or local_ver}，保留本地 {hotfix_only_for_version or local_ver} 临时热修"
            if upstream_fix_check is not None:
                is_fixed, check_msg = upstream_fix_check(_git, target_ref, cmp_ver)
                if not is_fixed:
                    return before_sha, before_sha, False, check_msg
                auto_reset_note = f"🎉 上游已原生修复 ({check_msg})，已自动撤销 {hotfix_only_for_version or local_ver} 本地热修并切换官方新版"
            else:
                auto_reset_note = f"检测到新版本 {cmp_ver}，已自动还原 {hotfix_only_for_version or local_ver} 临时热修并切换官方新版"
            rc = _git("checkout", "--", *dirty_files)
            if rc.returncode != 0:
                return before_sha, before_sha, False, "自动还原本地热修失败，已跳过自动 pull"
        else:
            return before_sha, before_sha, False, "本地工作区存在未提交改动，已跳过自动 pull"

    if target_ref == "origin/main":
        if _git("symbolic-ref", "-q", "HEAD").returncode != 0:
            _git("checkout", "main")
        for env in (_proxy_env(), None):
            try:
                rp = _git("pull", "--ff-only", env=env)
                if rp.returncode == 0:
                    r1 = _git("rev-parse", "--short", "HEAD")
                    after_sha = r1.stdout.strip() if r1.returncode == 0 else before_sha
                    return before_sha, after_sha, (after_sha != before_sha), auto_reset_note
            except Exception:
                pass
        return before_sha, before_sha, False, "自动 pull 失败，沿用本地缓存"

    rco = _git("checkout", "--detach", target_ref)
    if rco.returncode == 0:
        r1 = _git("rev-parse", "--short", "HEAD")
        after_sha = r1.stdout.strip() if r1.returncode == 0 else before_sha
        return before_sha, after_sha, (after_sha != before_sha), auto_reset_note

    return before_sha, before_sha, False, f"切换至稳定标签 {target_ref} 失败"


_TELEMETRY_BLOCK_RULES = (
    "DOMAIN,play.googleapis.com,REJECT",
    "DOMAIN-SUFFIX,play.googleapis.com,REJECT",
)


def _find_mihomo_pipe():
    try:
        for name in os.listdir(r"\\.\pipe"):
            if name.startswith("verge-mihomo-"):
                return rf"\\.\pipe\{name}"
    except Exception:
        pass
    return None


def _mihomo_pipe_req(pipe_path, method, req_path):
    raw = f"{method} {req_path} HTTP/1.0\r\nHost: localhost\r\n\r\n".encode("ascii")
    with open(pipe_path, "r+b", buffering=0) as f:
        f.write(raw)
        chunks = []
        while True:
            chunk = f.read(65536)
            if not chunk:
                break
            chunks.append(chunk)
    resp = b"".join(chunks).decode("utf-8", errors="replace")
    head, _, body = resp.partition("\r\n\r\n")
    status_line = head.splitlines()[0] if head else ""
    return status_line, body


def _ensure_clash_script_rules(script_path):
    if not os.path.exists(script_path):
        return False
    with open(script_path, "r", encoding="utf-8") as f:
        content = f.read()
    if all(rule in content for rule in _TELEMETRY_BLOCK_RULES):
        return False
    inject_block = (
        "  const blockRules = [\n"
        "    'DOMAIN,play.googleapis.com,REJECT',\n"
        "    'DOMAIN-SUFFIX,play.googleapis.com,REJECT',\n"
        "  ];\n"
        "  const existing = Array.isArray(config.rules) ? config.rules : [];\n"
        "  config.rules = [...blockRules, ...existing.filter((r) => !blockRules.includes(r))];\n"
    )
    if "return config;" in content:
        new_content = content.replace("  return config;", inject_block + "  return config;", 1)
    else:
        new_content = (
            "// Define main function (script entry)\n\n"
            "function main(config, profileName) {\n"
            + inject_block
            + "  return config;\n}\n"
        )
    with open(script_path, "w", encoding="utf-8") as f:
        f.write(new_content)
    return True


def _resolve_active_clash_rules_file(cv_dir):
    profiles_yaml = os.path.join(cv_dir, "profiles.yaml")
    if not os.path.exists(profiles_yaml):
        return None
    with open(profiles_yaml, "r", encoding="utf-8", errors="replace") as f:
        lines = f.read().splitlines()
    current_uid = None
    for line in lines:
        m = re.match(r"^\s*current:\s*(\S+)\s*$", line)
        if m:
            current_uid = m.group(1).strip("'\"")
            break
    if not current_uid:
        return None
    in_current = False
    for line in lines:
        m_uid = re.match(r"^\s*-\s*uid:\s*(\S+)\s*$", line)
        if m_uid:
            in_current = (m_uid.group(1).strip("'\"") == current_uid)
            continue
        if in_current:
            m_rules = re.match(r"^\s*rules:\s*(\S+)\s*$", line)
            if m_rules:
                rules_uid = m_rules.group(1).strip("'\"")
                return os.path.join(cv_dir, "profiles", f"{rules_uid}.yaml")
    return None


def _ensure_clash_prepend_rules(rules_yaml_path):
    if not rules_yaml_path or not os.path.exists(rules_yaml_path):
        return False
    with open(rules_yaml_path, "r", encoding="utf-8") as f:
        content = f.read()
    if all(rule in content for rule in _TELEMETRY_BLOCK_RULES):
        return False
    block_lines = "\n".join(f"  - {r}" for r in _TELEMETRY_BLOCK_RULES)
    if re.search(r"(?m)^prepend:\s*\[\s*\]\s*$", content):
        new_content = re.sub(r"(?m)^prepend:\s*\[\s*\]\s*$", f"prepend:\n{block_lines}", content, count=1)
    elif re.search(r"(?m)^prepend:\s*$", content):
        new_content = re.sub(r"(?m)^prepend:\s*$", f"prepend:\n{block_lines}", content, count=1)
    else:
        new_content = f"prepend:\n{block_lines}\n" + content
    with open(rules_yaml_path, "w", encoding="utf-8") as f:
        f.write(new_content)
    return True


def _ensure_clash_compiled_rules(compiled_yaml_path):
    if not os.path.exists(compiled_yaml_path):
        return False
    with open(compiled_yaml_path, "r", encoding="utf-8") as f:
        content = f.read()
    m = re.search(r"(?m)^rules:\s*\n", content)
    if not m:
        return False
    head_slice = content[m.end():m.end() + 600]
    if all(f"- {r}" in head_slice for r in _TELEMETRY_BLOCK_RULES):
        return False
    insert_txt = "\n".join(f"- {r}" for r in _TELEMETRY_BLOCK_RULES) + "\n"
    new_content = content[:m.end()] + insert_txt + content[m.end():]
    with open(compiled_yaml_path, "w", encoding="utf-8") as f:
        f.write(new_content)
    return True


def _check_mihomo_live_telemetry_rules():
    pipe_path = _find_mihomo_pipe()
    if not pipe_path:
        return None, False, 0
    try:
        st, body = _mihomo_pipe_req(pipe_path, "GET", "/rules")
        if "200" not in st:
            return pipe_path, False, 0
        rules = json.loads(body).get("rules", [])[:20]
        matched = [
            r for r in rules
            if str(r.get("payload", "")).lower() == "play.googleapis.com" and str(r.get("proxy", "")).upper() == "REJECT"
        ]
        hit_count = sum(int((r.get("extra") or {}).get("hitCount") or 0) for r in matched)
        return pipe_path, len(matched) > 0, hit_count
    except Exception:
        return pipe_path, False, 0


def _enforce_clash_telemetry_block(reporter):
    reporter.log("正在巡检 Antigravity 遥测域名 (play.googleapis.com) 阻断状态...", "INFO")
    cv_dir = os.path.expandvars(r"%APPDATA%\io.github.clash-verge-rev.clash-verge-rev")
    if not os.path.isdir(cv_dir):
        reporter.record("Antigravity 遥测拦截 (play.googleapis.com)", "SKIPPED", "未检测到 Clash Verge 配置目录")
        return 0

    try:
        repaired_items = []
        if _ensure_clash_script_rules(os.path.join(cv_dir, "profiles", "Script.js")):
            repaired_items.append("补齐全局扩展脚本 Script.js 规则")
        rules_file = _resolve_active_clash_rules_file(cv_dir)
        if _ensure_clash_prepend_rules(rules_file):
            repaired_items.append(f"补齐订阅规则覆写 ({os.path.basename(rules_file)})")
        if _ensure_clash_compiled_rules(os.path.join(cv_dir, "clash-verge.yaml")):
            repaired_items.append("补齐运行态配置 clash-verge.yaml 规则")

        pipe_path, live_ok, hit_count = _check_mihomo_live_telemetry_rules()
        if repaired_items or not live_ok:
            cv_exe = os.environ.get("CLASH_VERGE_EXE", "")
            for _cand in (
                os.path.expandvars(r"%LOCALAPPDATA%\Programs\Clash Verge\clash-verge.exe"),
                r"C:\Program Files\Clash Verge\clash-verge.exe",
                r"C:\Program Files (x86)\Clash Verge\clash-verge.exe",
            ):
                if not cv_exe and os.path.exists(_cand):
                    cv_exe = _cand
            cv_procs = []
            for p in psutil.process_iter(["name", "exe"]):
                if (p.info.get("name") or "").lower() == "clash-verge.exe":
                    if p.info.get("exe"):
                        cv_exe = p.info["exe"]
                    cv_procs.append(p)
            if cv_exe and os.path.exists(cv_exe):
                for p in cv_procs:
                    try:
                        p.kill()
                    except Exception:
                        pass
                if cv_procs:
                    time.sleep(2.0)
                flags = getattr(subprocess, "CREATE_NEW_PROCESS_GROUP", 0) | getattr(subprocess, "DETACHED_PROCESS", 0)
                subprocess.Popen([cv_exe], creationflags=flags)
                deadline = time.time() + 14.0
                while time.time() < deadline:
                    time.sleep(1.0)
                    pipe_path, live_ok, hit_count = _check_mihomo_live_telemetry_rules()
                    if live_ok:
                        break
                repaired_items.append("重载 Clash Verge 规则至 Mihomo")

        killed = 0
        if pipe_path:
            try:
                st_c, body_c = _mihomo_pipe_req(pipe_path, "GET", "/connections")
                if "200" in st_c:
                    for conn in json.loads(body_c).get("connections", []):
                        host = str((conn.get("metadata") or {}).get("host") or "").lower()
                        if host == "play.googleapis.com" or host.endswith(".play.googleapis.com"):
                            cid = conn.get("id")
                            if cid:
                                _mihomo_pipe_req(pipe_path, "DELETE", f"/connections/{cid}")
                                killed += 1
            except Exception:
                pass
        if killed > 0:
            repaired_items.append(f"掐断 {killed} 条残余 play.googleapis.com 长连接")

        if not repaired_items and live_ok:
            reporter.record(
                "Antigravity 遥测拦截 (play.googleapis.com)",
                "HEALTHY",
                f"Clash Verge 持久化拦截规则与 Mihomo 运行态均生效（已拦截 {hit_count} 次），活跃遥测连接为 0",
            )
        elif live_ok:
            reporter.record(
                "Antigravity 遥测拦截 (play.googleapis.com)",
                "REINFORCED",
                f"已完成遥测阻断自愈（{'；'.join(repaired_items)}），当前活跃遥测连接为 0",
            )
        else:
            reporter.record(
                "Antigravity 遥测拦截 (play.googleapis.com)",
                "ERROR",
                "已写入拦截规则，但 Mihomo 运行态规则验证未生效（请检查 Clash Verge 服务状态）",
            )
        return hit_count
    except Exception as e:
        reporter.record("Antigravity 遥测拦截 (play.googleapis.com)", "ERROR", f"遥测拦截巡检异常: {e}")
        return 0


def _parse_ver_tuple(ver_str):
    nums = [int(x) for x in re.findall(r"\d+", str(ver_str or ""))]
    return tuple(nums) if nums else (0,)


def _get_asar_viewer_version(viewer_dir, asar_path, status_info):
    """Read true injected antigravity-context-viewer version from app.asar (not stale installation.json)."""
    try:
        js = (
            "const { loadAsarEngine } = require('./asar-engine');"
            "const asar = loadAsarEngine();"
            "const raw = asar.extractFile(process.argv[1], 'dist/meter-manifest.json');"
            "console.log(JSON.parse(raw.toString('utf8')).version || '');"
        )
        res = subprocess.run(
            ["node", "-e", js, asar_path],
            capture_output=True, text=True, encoding="utf-8", errors="replace",
            cwd=viewer_dir, timeout=10
        )
        if res.returncode == 0 and res.stdout.strip():
            return res.stdout.strip()
    except Exception:
        pass
    vers = (status_info or {}).get("versions") or {}
    if vers.get("rendererVersion"):
        return str(vers.get("rendererVersion")).strip()
    live_win = (status_info or {}).get("liveWindow") or {}
    if live_win.get("version"):
        return str(live_win.get("version")).strip()
    return None


def _read_pkg_version(repo_dir):
    pkg_path = os.path.join(repo_dir, "package.json")
    if os.path.exists(pkg_path):
        try:
            with open(pkg_path, "r", encoding="utf-8") as f:
                v = json.load(f).get("version")
                return str(v).strip() if v else None
        except Exception:
            pass
    return None


def _get_local_pulse_version(tools_dir):
    for fname, pat in (
        ("context-capsule-payload.js", r"CAPSULE_VERSION\s*=\s*['\"]([\d.]+)['\"]"),
        ("install-context-capsule.js", r"INSTALLER_VERSION\s*=\s*['\"]([\d.]+)['\"]"),
    ):
        fpath = os.path.join(tools_dir, fname)
        if os.path.exists(fpath):
            try:
                with open(fpath, "r", encoding="utf-8", errors="replace") as f:
                    head = f.read(4096)
                m = re.search(pat, head)
                if m:
                    return m.group(1)
            except Exception:
                pass
    return None


def _get_embedded_pulse_version(asar_path, tools_dir):
    if os.path.exists(asar_path):
        try:
            with open(asar_path, "rb") as f:
                raw = f.read()
            idx = raw.find(b"/* === AGY_CONTEXT_CAPSULE_START === */")
            if idx != -1:
                m = re.search(rb"CAPSULE_VERSION\s*=\s*['\"]([\d.]+)['\"]", raw[idx:idx + 4096])
                if m:
                    return m.group(1).decode("ascii", errors="ignore")
        except Exception:
            pass
    stamp = os.path.join(tools_dir, ".deployed_version")
    if os.path.exists(stamp):
        try:
            with open(stamp, "r", encoding="ascii") as f:
                return f.read().strip() or None
        except Exception:
            pass
    return None


def _urlopen_with_proxy(url, timeout=15):
    headers = {"User-Agent": "AntigravityReinforce/1.0"}
    last_err = None
    for proxies in ({"https": "http://127.0.0.1:7890", "http": "http://127.0.0.1:7890"}, {}):
        try:
            opener = urllib.request.build_opener(urllib.request.ProxyHandler(proxies))
            req = urllib.request.Request(url, headers=headers)
            with opener.open(req, timeout=timeout) as resp:
                return resp.read()
        except Exception as e:
            last_err = e
    raise last_err


def _check_and_update_pulse_release(tools_dir):
    """Check akelabs/antigravity-pulse GitHub latest release and download newer assets."""
    local_ver = _get_local_pulse_version(tools_dir)
    try:
        raw = _urlopen_with_proxy("https://api.github.com/repos/akelabs/antigravity-pulse/releases/latest", timeout=12)
        rel = json.loads(raw.decode("utf-8"))
    except Exception as e:
        return local_ver, local_ver, False, f"远端检查失败，沿用本地版本 ({e})"

    remote_tag = str(rel.get("tag_name") or "").lstrip("vV").strip()
    if not remote_tag:
        return local_ver, local_ver, False, ""

    if local_ver and _parse_ver_tuple(remote_tag) <= _parse_ver_tuple(local_ver):
        return local_ver, local_ver, False, ""

    assets = {a.get("name"): a.get("browser_download_url") for a in (rel.get("assets") or [])}
    downloaded = []
    for name in ("install-context-capsule.js", "context-capsule-payload.js"):
        url = assets.get(name)
        if not url:
            return local_ver, local_ver, False, f"发布包缺少资源 {name}"
        dest = os.path.join(tools_dir, name)
        tmp = dest + ".download"
        try:
            data = _urlopen_with_proxy(url, timeout=25)
            if len(data) < 1024:
                raise ValueError(f"{name} 体积异常 ({len(data)} bytes)")
            with open(tmp, "wb") as f:
                f.write(data)
            if os.path.exists(dest):
                shutil.copy2(dest, dest + ".bak")
            os.replace(tmp, dest)
            downloaded.append(name)
        except Exception as e:
            try:
                if os.path.exists(tmp):
                    os.remove(tmp)
            except Exception:
                pass
            return local_ver, local_ver, False, f"下载 {name} 失败 ({e})"

    new_ver = _get_local_pulse_version(tools_dir) or remote_tag
    return local_ver, new_ver, True, ""

def _get_antigravity_host_version(ag_exe):
    if not ag_exe or not os.path.exists(ag_exe):
        return "unknown"
    try:
        res = subprocess.run(
            ["powershell", "-NoProfile", "-Command", f"(Get-Item '{ag_exe}').VersionInfo.FileVersion"],
            capture_output=True, text=True, encoding="utf-8", errors="replace", timeout=8
        )
        if res.returncode == 0 and res.stdout.strip():
            return res.stdout.strip()
    except Exception:
        pass
    return "unknown"


def _viewer_upstream_fix_check(_git, target_ref, target_ver):
    r_mod = _git("show", f"{target_ref}:modular-installer.js")
    r_api = _git("show", f"{target_ref}:local-api.js")
    mod_fixed = (r_mod.returncode == 0 and "loadHubWindowUrl" in r_mod.stdout)
    auth_fixed = (r_api.returncode == 0 and ("authBootstrap" in r_api.stdout or "getActiveLsCsrfToken" in r_api.stdout))
    if mod_fixed and auth_fixed:
        return True, f"v{target_ver} 已原生适配 loadHubWindowUrl 与 AGY 2.34.0 authBootstrap 鉴权"
    missing = []
    if not mod_fixed:
        missing.append("loadHubWindowUrl 锚点")
    if not auth_fixed:
        missing.append("authBootstrap 鉴权")
    return False, f"上游 {target_ver or '0.8.9'} 尚未原生修复（缺失: {'、'.join(missing)}），保留本地 0.8.9 插件热修"


def _is_viewer_upstream_fixed(viewer_dir):
    try:
        res = subprocess.run(
            ["git", "-C", viewer_dir, "show", "HEAD:modular-installer.js"],
            capture_output=True, text=True, encoding="utf-8", errors="replace", timeout=10
        )
        return res.returncode == 0 and "loadHubWindowUrl" in res.stdout
    except Exception:
        return False


def _is_viewer_auth_upstream_fixed(viewer_dir):
    try:
        res = subprocess.run(
            ["git", "-C", viewer_dir, "show", "HEAD:local-api.js"],
            capture_output=True, text=True, encoding="utf-8", errors="replace", timeout=10
        )
        return res.returncode == 0 and ("authBootstrap" in res.stdout or "getActiveLsCsrfToken" in res.stdout)
    except Exception:
        return False


def _get_viewer_upstream_snapshot(viewer_dir):
    snap = {
        "origin_main_ver": "unknown",
        "origin_main_sha": "unknown",
        "best_tag": None,
        "best_tag_ver": None,
        "latest_ref": "origin/main",
        "latest_ver": "unknown",
        "upstream_has_anchor_fix": False,
        "upstream_has_auth_fix": False,
    }
    if not viewer_dir or not os.path.isdir(viewer_dir):
        return snap

    def _git(*args):
        return subprocess.run(
            ["git", "-C", viewer_dir, *args],
            capture_output=True, text=True, encoding="utf-8", errors="replace", timeout=10
        )

    r_sha = _git("rev-parse", "--short", "origin/main")
    if r_sha.returncode == 0 and r_sha.stdout.strip():
        snap["origin_main_sha"] = r_sha.stdout.strip()

    r_pkg = _git("show", "origin/main:package.json")
    if r_pkg.returncode == 0 and r_pkg.stdout.strip():
        try:
            v = str(json.loads(r_pkg.stdout).get("version") or "").strip()
            if v:
                snap["origin_main_ver"] = v
        except Exception:
            pass

    r_tags = _git("tag", "-l")
    if r_tags.returncode == 0:
        best_tag = None
        best_ver = None
        for raw_tag in r_tags.stdout.splitlines():
            t = raw_tag.strip()
            m = re.fullmatch(r"v?(\d+\.\d+\.\d+)", t)
            if not m:
                continue
            ver_s = m.group(1)
            if best_ver is None or _parse_ver_tuple(ver_s) > _parse_ver_tuple(best_ver):
                best_tag = t
                best_ver = ver_s
        snap["best_tag"] = best_tag
        snap["best_tag_ver"] = best_ver

    om_ver = snap["origin_main_ver"] if snap["origin_main_ver"] != "unknown" else "0"
    if snap["best_tag"] and _parse_ver_tuple(snap["best_tag_ver"]) > _parse_ver_tuple(om_ver):
        snap["latest_ref"] = snap["best_tag"]
        snap["latest_ver"] = snap["best_tag_ver"]
    else:
        snap["latest_ref"] = "origin/main"
        snap["latest_ver"] = snap["origin_main_ver"]

    latest_ref = snap["latest_ref"]
    r_mod = _git("show", f"{latest_ref}:modular-installer.js")
    if r_mod.returncode == 0 and "loadHubWindowUrl" in r_mod.stdout:
        snap["upstream_has_anchor_fix"] = True
    r_api = _git("show", f"{latest_ref}:local-api.js")
    if r_api.returncode == 0 and ("authBootstrap" in r_api.stdout or "getActiveLsCsrfToken" in r_api.stdout):
        snap["upstream_has_auth_fix"] = True
    return snap


def _format_viewer_issue_status(is_fixed, upstream_has_fix, viewer_ver, host_ver, snap, feature_label, fixed_desc):
    latest_ver = snap["latest_ver"]
    latest_ref = snap["latest_ref"]
    upstream_desc = f"上游最新 v{latest_ver} ({latest_ref}, origin/main=v{snap['origin_main_ver']}@{snap['origin_main_sha']})"
    if is_fixed:
        return "UPSTREAM_FIXED", f"🎉 上游 antigravity-context-viewer v{viewer_ver} 已原生{fixed_desc}（{upstream_desc}），本地 0.8.9 热修已自动撤销"
    if latest_ver != "unknown" and _parse_ver_tuple(latest_ver) > _parse_ver_tuple(viewer_ver or "0.8.9"):
        if upstream_has_fix:
            return "TRACKING", f"⚠️ 上游已发布 v{latest_ver} 并修复 {feature_label}，当前本地仍为 v{viewer_ver}，待完整升级校验后自动切换"
        return "TRACKING", f"⚠️ 上游已发新版 v{latest_ver}，但仍未原生适配 {feature_label}（保留本地 v{viewer_ver} 插件热修，待复核）"
    return "TRACKING", f"本地 v{viewer_ver} @ AGY v{host_ver} 热修生效中 | {upstream_desc} | 尚未原生适配 {feature_label}"


def _get_windows_system_proxy_status():
    try:
        reg_path = r"Software\Microsoft\Windows\CurrentVersion\Internet Settings"
        with winreg.OpenKey(winreg.HKEY_CURRENT_USER, reg_path, 0, winreg.KEY_READ) as k:
            try:
                enabled_val, _ = winreg.QueryValueEx(k, "ProxyEnable")
                enabled = bool(int(enabled_val))
            except Exception:
                enabled = False
            try:
                server_val, _ = winreg.QueryValueEx(k, "ProxyServer")
                server = str(server_val or "").strip()
            except Exception:
                server = ""
            return enabled, server
    except Exception:
        return False, ""


def _get_gemini_latest_fuse_status():
    gemini_dir = os.path.expandvars(r"%LOCALAPPDATA%\Google\Gemini")
    if not os.path.isdir(gemini_dir):
        return "unknown", False
    app_dirs = [d for d in os.listdir(gemini_dir) if d.startswith("app-") and os.path.isdir(os.path.join(gemini_dir, d))]
    if not app_dirs:
        return "unknown", False
    app_dirs.sort(key=lambda s: _parse_ver_tuple(s.replace("app-", "")))
    latest_name = app_dirs[-1]
    latest_ver = latest_name.replace("app-", "")
    exe_path = os.path.join(gemini_dir, latest_name, "Gemini.exe")
    fuse_enabled = False
    if os.path.exists(exe_path):
        try:
            with open(exe_path, "rb") as f:
                raw = f.read()
            sentinel = b"dL7pKGdnNz796PbbjQWNKmHXBZaB9tsX"
            idx = raw.find(sentinel)
            if idx != -1 and len(raw) >= idx + len(sentinel) + 7:
                flen = raw[idx + len(sentinel) + 1]
                if flen > 4 and len(raw) >= idx + len(sentinel) + 2 + flen:
                    fuses = raw[idx + len(sentinel) + 2 : idx + len(sentinel) + 2 + flen]
                    fuse_enabled = (fuses[4] == ord("1"))
        except Exception:
            pass
    return latest_ver, fuse_enabled


def _audit_known_issues(reporter, host_ver, viewer_dir, viewer_ver, viewer_upstream_fixed, viewer_auth_upstream_fixed, pulse_dir, pulse_ver, pulse_ok, telemetry_hit_count):
    registry_path = os.path.join(os.path.dirname(os.path.abspath(__file__)), "known_issues_registry.json")
    if not os.path.exists(registry_path):
        return
    try:
        with open(registry_path, "r", encoding="utf-8") as f:
            reg = json.load(f)
    except Exception as e:
        reporter.log(f"读取 known_issues_registry.json 失败: {e}", "WARN")
        return

    now_str = time.strftime("%Y-%m-%d %H:%M:%S")
    ls_exe = os.path.expandvars(r"%LOCALAPPDATA%\Programs\antigravity\resources\bin\language_server.exe")
    has_play_log = False
    if os.path.exists(ls_exe):
        try:
            with open(ls_exe, "rb") as f:
                has_play_log = b"https://play.googleapis.com/log" in f.read()
        except Exception:
            has_play_log = True

    apply_script = os.path.join(os.path.dirname(os.path.abspath(__file__)), "apply_asar_patches.ps1")
    has_fault_isolation = False
    if os.path.exists(apply_script):
        try:
            with open(apply_script, "r", encoding="utf-8-sig", errors="replace") as f:
                has_fault_isolation = "non-lock error" in f.read()
        except Exception:
            pass

    viewer_snap = _get_viewer_upstream_snapshot(viewer_dir) if viewer_dir else _get_viewer_upstream_snapshot("")

    for issue in reg.get("issues", []):
        iid = issue.get("id")
        issue["last_checked_at"] = now_str
        issue["last_host_version"] = host_ver

        if iid == "agy_telemetry_play_googleapis":
            issue["last_plugin_version"] = None
            if has_play_log:
                issue["status"] = "TRACKING"
                extra = "（官方新版本尚未修复）" if _parse_ver_tuple(host_ver) > (2, 34, 0) else ""
                summary = f"AGY v{host_ver} 底层仍含 play.googleapis.com/log 硬编码遥测{extra}（Mihomo 已拦截 {telemetry_hit_count} 次），继续保持外部 REJECT 阻断"
            else:
                issue["status"] = "UPSTREAM_FIXED"
                summary = f"🎉 AGY v{host_ver} 底层 language_server.exe 已移除 play.googleapis.com/log 硬编码遥测（外部规则可继续留作零开销防线）"
            issue["last_check_summary"] = summary
            reporter.record_issue_audit(issue.get("component", iid), issue["status"], summary)

        elif iid == "viewer_089_agy234_utils_anchor":
            issue["last_plugin_version"] = viewer_ver
            issue["last_upstream_version"] = viewer_snap["latest_ver"]
            status, summary = _format_viewer_issue_status(
                viewer_upstream_fixed,
                viewer_snap["upstream_has_anchor_fix"],
                viewer_ver,
                host_ver,
                viewer_snap,
                "loadHubWindowUrl",
                "适配 AGY 2.34.0 窗口锚点",
            )
            issue["status"] = status
            issue["last_check_summary"] = summary
            reporter.record_issue_audit(issue.get("component", iid), issue["status"], summary)

        elif iid == "viewer_089_agy234_auth_bootstrap":
            issue["last_plugin_version"] = viewer_ver
            issue["last_upstream_version"] = viewer_snap["latest_ver"]
            status, summary = _format_viewer_issue_status(
                viewer_auth_upstream_fixed,
                viewer_snap["upstream_has_auth_fix"],
                viewer_ver,
                host_ver,
                viewer_snap,
                "authBootstrap",
                "支持 AGY 2.34.0 authBootstrap 主进程鉴权",
            )
            issue["status"] = status
            issue["last_check_summary"] = summary
            reporter.record_issue_audit(issue.get("component", iid), issue["status"], summary)

        elif iid == "pulse_132_agy234_isolation":
            issue["last_plugin_version"] = pulse_ver
            if pulse_ok and has_fault_isolation:
                issue["status"] = "TRACKING"
                summary = f"pulse v{pulse_ver} @ AGY v{host_ver}：原生兼容 preload.js，且补丁脚本已开启故障隔离"
            else:
                issue["status"] = "TRACKING"
                summary = f"pulse v{pulse_ver} @ AGY v{host_ver}：隔离状态={has_fault_isolation}，挂载正常={pulse_ok}"
            issue["last_check_summary"] = summary
            reporter.record_issue_audit(issue.get("component", iid), issue["status"], summary)

        elif iid == "gemini_121_asar_integrity_fuse":
            gem_ver, fuse_enabled = _get_gemini_latest_fuse_status()
            sys_enabled, sys_server = _get_windows_system_proxy_status()
            issue["last_host_version"] = gem_ver
            issue["last_plugin_version"] = None
            proxy_desc = f"系统代理已开启 ({sys_server})" if (sys_enabled and sys_server) else "⚠️ 系统代理未开启"
            if fuse_enabled:
                issue["status"] = "TRACKING"
                summary = f"Gemini v{gem_ver} 已开启 Electron ASAR 完整性校验 Fuse，保持原版 app.asar 未修改（{proxy_desc}）"
            else:
                issue["status"] = "UPSTREAM_FIXED"
                summary = f"🎉 Gemini v{gem_ver} 未开启 Electron ASAR 完整性校验 Fuse，已允许补丁注入（{proxy_desc}）"
            issue["last_check_summary"] = summary
            reporter.record_issue_audit(issue.get("component", iid), issue["status"], summary)

    try:
        with open(registry_path, "w", encoding="utf-8") as f:
            json.dump(reg, f, ensure_ascii=False, indent=2)
            f.write("\n")
    except Exception as e:
        reporter.log(f"保存 known_issues_registry.json 失败: {e}", "WARN")


class ReinforceReporter:
    def __init__(self):
        self.records = []  # list of dict(name, status, detail)
        self.issue_audits = []  # list of dict(component, status, summary)
        # status: 'HEALTHY', 'REINFORCED', 'ERROR', 'SKIPPED'

    def log(self, msg, level="INFO"):
        symbol = {
            "INFO": "ℹ️",
            "OK": "✅",
            "HEALTHY": "🟢",
            "REINFORCED": "⚡",
            "WARN": "⚠️",
            "ERR": "❌"
        }.get(level, "•")
        print(f"[{symbol}] {msg}")

    def record(self, name, status, detail=""):
        self.records.append({
            "name": name,
            "status": status,
            "detail": detail
        })
        if status == "HEALTHY":
            self.log(f"[保持健康] {name}: {detail}", "HEALTHY")
        elif status == "REINFORCED":
            self.log(f"[本次加固] {name}: {detail}", "REINFORCED")
        elif status == "ERROR":
            self.log(f"[异常失败] {name}: {detail}", "ERR")
        elif status == "SKIPPED":
            self.log(f"[跳过/不适用] {name}: {detail}", "INFO")

    def record_issue_audit(self, component, status, summary):
        self.issue_audits.append({
            "component": component,
            "status": status,
            "summary": summary
        })

    def print_summary(self):
        reinforced = [r for r in self.records if r['status'] == 'REINFORCED']
        healthy = [r for r in self.records if r['status'] == 'HEALTHY']
        errors = [r for r in self.records if r['status'] == 'ERROR']
        skipped = [r for r in self.records if r['status'] == 'SKIPPED']

        print("\n" + "=" * 70)
        print("          Google Antigravity & Gemini 巡检与加固结果看板")
        print("=" * 70)

        # 1. 本次加固项（重中之重）
        if reinforced:
            print(f"⚡【本次已加固 / 失效自愈项】(共 {len(reinforced)} 项):")
            for r in reinforced:
                print(f"  * {r['name']}: {r['detail']}")
        else:
            print("⚡【本次已加固 / 失效自愈项】(共 0 项):")
            print("  🟢 本次巡检未发现任何失效或覆盖项，所有配置均健康，未触发重新加固！")

        print("-" * 70)

        # 2. 维持健康项
        print(f"🟢【维持健康 / 原本正常项】(共 {len(healthy)} 项):")
        for r in healthy:
            print(f"  * {r['name']}: {r['detail']}")

        # 3. 异常与跳过项
        if errors or skipped:
            print("-" * 70)
            if errors:
                print(f"❌【异常项】(共 {len(errors)} 项):")
                for r in errors:
                    print(f"  * {r['name']}: {r['detail']}")
            if skipped:
                print(f"ℹ️【跳过/不适用项】(共 {len(skipped)} 项):")
                for r in skipped:
                    print(f"  * {r['name']}: {r['detail']}")

        # 4. 版本定向问题追踪与上游修复核验
        if self.issue_audits:
            print("-" * 70)
            print(f"📌【版本定向问题追踪与上游修复核验】(共 {len(self.issue_audits)} 项):")
            for item in self.issue_audits:
                tag = "🎉 已上游修复" if item["status"] == "UPSTREAM_FIXED" else "🛡️ 持续追踪阻断/热修"
                print(f"  * [{tag}] {item['component']}: {item['summary']}")

        print("=" * 70 + "\n")
        return len(errors) == 0

def run_reinforce(allow_restart=False, delay_seconds=15):
    reporter = ReinforceReporter()
    reporter.log("开始执行 Antigravity & Gemini 环境状态自愈与巡检...", "INFO")

    vbs_launcher = os.path.expandvars(r"%LOCALAPPDATA%\antigravity-launcher\launcher.vbs")
    ag_exe = os.path.expandvars(r"%LOCALAPPDATA%\Programs\antigravity\Antigravity.exe")
    ag_dir = os.path.expandvars(r"%LOCALAPPDATA%\Programs\antigravity")
    daemon_vbs = os.path.expandvars(r"%LOCALAPPDATA%\agy\bin\agy_daemon_proxy.vbs")

    if not os.path.exists(vbs_launcher):
        reporter.record("引导脚本检查", "ERROR", f"未找到核心引导脚本: {vbs_launcher}")
        reporter.print_summary()
        return False

    # ----------------------------------------------------
    # 1. 检查并加固 URL Protocol (antigravity://)
    # ----------------------------------------------------
    reporter.log("正在巡检 URL Protocol (网页登录授权协议)...", "INFO")
    reg_key_path = r"Software\Classes\antigravity\shell\open\command"
    expected_url_cmd = f'C:\\Windows\\System32\\wscript.exe "{vbs_launcher}" "%1"'
    try:
        current_val = None
        try:
            with winreg.OpenKey(winreg.HKEY_CURRENT_USER, reg_key_path, 0, winreg.KEY_READ) as k:
                current_val, _ = winreg.QueryValueEx(k, "")
        except FileNotFoundError:
            current_val = None

        if current_val and current_val.strip().lower() == expected_url_cmd.strip().lower():
            reporter.record("URL Protocol (antigravity://)", "HEALTHY", "已锁定至 launcher.vbs，免 TUN OAuth 回调有效")
        else:
            old_desc = current_val if current_val else "未配置/注册表项缺失"
            with winreg.CreateKey(winreg.HKEY_CURRENT_USER, reg_key_path) as k:
                winreg.SetValueEx(k, "", 0, winreg.REG_SZ, expected_url_cmd)
            reporter.record("URL Protocol (antigravity://)", "REINFORCED", f"配置失效/被覆盖 (原值: {old_desc})，本次已重新锁定至 launcher.vbs")
    except Exception as e:
        reporter.record("URL Protocol (antigravity://)", "ERROR", f"注册表操作异常: {e}")

    # ----------------------------------------------------
    # 2. 检查并加固所有快捷方式
    # ----------------------------------------------------
    reporter.log("正在逐项巡检桌面、任务栏、开始菜单与自启动快捷方式...", "INFO")
    ps_inspect_and_heal = f'''
    $OutputEncoding = [System.Text.Encoding]::UTF8
    [Console]::OutputEncoding = [System.Text.Encoding]::UTF8
    $sh = New-Object -ComObject WScript.Shell
    $desktop = [System.Environment]::GetFolderPath('Desktop')
    $startup = [System.Environment]::GetFolderPath('Startup')

    $targets = @(
        @{{ Name = "桌面"; Path = (Join-Path $desktop 'Antigravity.lnk'); Required = $true }},
        @{{ Name = "任务栏-主"; Path = "$env:APPDATA\\Microsoft\\Internet Explorer\\Quick Launch\\User Pinned\\TaskBar\\Antigravity.lnk"; Required = $false }},
        @{{ Name = "任务栏-副"; Path = "$env:APPDATA\\Microsoft\\Internet Explorer\\Quick Launch\\User Pinned\\TaskBar\\Antigravity - Agentic Desktop Application.lnk"; Required = $false }},
        @{{ Name = "开始菜单-根目录"; Path = "$env:APPDATA\\Microsoft\\Windows\\Start Menu\\Programs\\Antigravity.lnk"; Required = $true }},
        @{{ Name = "开始菜单-文件夹"; Path = "$env:APPDATA\\Microsoft\\Windows\\Start Menu\\Programs\\Antigravity\\Antigravity.lnk"; Required = $false }},
        @{{ Name = "开机自启目录"; Path = (Join-Path $startup 'Antigravity.lnk'); Required = $false }}
    )

    $results = @()
    foreach ($item in $targets) {{
        $t = $item.Path
        $name = $item.Name
        $required = $item.Required
        $parent = Split-Path -Parent $t

        if (-not (Test-Path $parent)) {{
            $results += [PSCustomObject]@{{ Name = $name; Path = $t; Status = "SKIPPED"; Reason = "父目录不存在" }}
            continue
        }}

        if (Test-Path $t) {{
            $s = $sh.CreateShortcut($t)
            $target = $s.TargetPath
            $args = $s.Arguments
            $isWscript = ($target -like "*wscript.exe*")
            $hasLauncher = ($args -like "*launcher.vbs*")

            if ($isWscript -and $hasLauncher) {{
                $results += [PSCustomObject]@{{ Name = $name; Path = $t; Status = "HEALTHY"; Reason = "已重定向至 launcher.vbs" }}
            }} else {{
                $oldDesc = "原指向: $target $args"
                $s.TargetPath = 'C:\\Windows\\System32\\wscript.exe'
                $s.Arguments = '"{vbs_launcher}"'
                $s.IconLocation = '{ag_exe},0'
                $s.WorkingDirectory = '{ag_dir}'
                $s.Save()
                $results += [PSCustomObject]@{{ Name = $name; Path = $t; Status = "REINFORCED"; Reason = "被官方安装包覆盖 ($oldDesc)，本次已重定向至 launcher.vbs" }}
            }}
        }} else {{
            if ($required) {{
                $s = $sh.CreateShortcut($t)
                $s.TargetPath = 'C:\\Windows\\System32\\wscript.exe'
                $s.Arguments = '"{vbs_launcher}"'
                $s.IconLocation = '{ag_exe},0'
                $s.WorkingDirectory = '{ag_dir}'
                $s.Save()
                $results += [PSCustomObject]@{{ Name = $name; Path = $t; Status = "REINFORCED"; Reason = "快捷方式文件缺失，本次已重新创建并指向 launcher.vbs" }}
            }} else {{
                $results += [PSCustomObject]@{{ Name = $name; Path = $t; Status = "SKIPPED"; Reason = "非必选位置且文件未固定" }}
            }}
        }}
    }}
    $results | ConvertTo-Json -Compress
    '''
    try:
        res = subprocess.run(["powershell", "-NoProfile", "-Command", ps_inspect_and_heal], capture_output=True, text=True, encoding='utf-8', errors='replace')
        if res.returncode == 0 and res.stdout.strip():
            lnk_results = json.loads(res.stdout.strip())
            if isinstance(lnk_results, dict):
                lnk_results = [lnk_results]
            for lnk in lnk_results:
                reporter.record(f"快捷方式 ({lnk['Name']})", lnk['Status'], lnk['Reason'])
        else:
            reporter.record("快捷方式加固", "ERROR", f"PowerShell 执行异常: {res.stderr.strip()}")
    except Exception as e:
        reporter.record("快捷方式加固", "ERROR", f"检查快捷方式发生异常: {e}")

    agy_exe = os.path.expandvars(r"%LOCALAPPDATA%\agy\bin\agy.exe")
    has_agy_cli = os.path.exists(agy_exe)

    # ----------------------------------------------------
    # 3. 检查并加固守护自愈脚本 agy_daemon_proxy.vbs
    # ----------------------------------------------------
    reporter.log("正在巡检开机守护自愈脚本内容...", "INFO")
    daemon_code = '''Dim WshShell, procEnv, http, isReady, retryCount
Set WshShell = CreateObject("WScript.Shell")
WshShell.CurrentDirectory = WshShell.ExpandEnvironmentStrings("%LOCALAPPDATA%\\agy\\bin")
Set procEnv = WshShell.Environment("Process")
procEnv("HTTP_PROXY") = "http://127.0.0.1:7890"
procEnv("HTTPS_PROXY") = "http://127.0.0.1:7890"
procEnv("ALL_PROXY") = "socks5://127.0.0.1:7890"
procEnv("NO_PROXY") = "localhost,127.0.0.1,::1"

Sub HealShortcuts()
    On Error Resume Next
    Dim fso, lnkPaths, p, lnk, targetExe, vbsTarget, appDir
    Set fso = CreateObject("Scripting.FileSystemObject")
    targetExe = WshShell.ExpandEnvironmentStrings("%LOCALAPPDATA%\\Programs\\antigravity\\Antigravity.exe")
    appDir = WshShell.ExpandEnvironmentStrings("%LOCALAPPDATA%\\Programs\\antigravity")
    vbsTarget = WshShell.ExpandEnvironmentStrings("%LOCALAPPDATA%\\antigravity-launcher\\launcher.vbs")

    lnkPaths = Array( _
        WshShell.SpecialFolders("Desktop") & "\\Antigravity.lnk", _
        WshShell.ExpandEnvironmentStrings("%APPDATA%\\Microsoft\\Internet Explorer\\Quick Launch\\User Pinned\\TaskBar\\Antigravity.lnk"), _
        WshShell.ExpandEnvironmentStrings("%APPDATA%\\Microsoft\\Internet Explorer\\Quick Launch\\User Pinned\\TaskBar\\Antigravity - Agentic Desktop Application.lnk"), _
        WshShell.ExpandEnvironmentStrings("%APPDATA%\\Microsoft\\Windows\\Start Menu\\Programs\\Antigravity.lnk"), _
        WshShell.ExpandEnvironmentStrings("%APPDATA%\\Microsoft\\Windows\\Start Menu\\Programs\\Antigravity\\Antigravity.lnk"), _
        WshShell.SpecialFolders("Startup") & "\\Antigravity.lnk" _
    )

    For Each p In lnkPaths
        If fso.FileExists(p) Then
            Set lnk = WshShell.CreateShortcut(p)
            If InStr(1, lnk.Arguments, "launcher.vbs", 1) = 0 Then
                lnk.TargetPath = "C:\\Windows\\System32\\wscript.exe"
                lnk.Arguments = Chr(34) & vbsTarget & Chr(34)
                lnk.IconLocation = targetExe & ",0"
                lnk.WorkingDirectory = appDir
                lnk.Save
            End If
        End If
    Next

    Dim regKey, currentReg
    regKey = "HKCU\\Software\\Classes\\antigravity\\shell\\open\\command\\"
    currentReg = WshShell.RegRead(regKey)
    If InStr(1, currentReg, "launcher.vbs", 1) = 0 Then
        WshShell.RegWrite regKey, "C:\\Windows\\System32\\wscript.exe " & Chr(34) & vbsTarget & Chr(34) & " " & Chr(34) & "%1" & Chr(34), "REG_SZ"
    End If
    On Error GoTo 0
End Sub

HealShortcuts()

Do
    isReady = False
    For retryCount = 1 To 60
        On Error Resume Next
        Set http = CreateObject("MSXML2.ServerXMLHTTP.6.0")
        http.setProxy 2, "127.0.0.1:7890"
        http.setTimeouts 2000, 2000, 2000, 2000
        http.open "GET", "http://www.google.com/generate_204", False
        http.send
        If Err.Number = 0 Then
            If http.status = 204 Or http.status = 200 Then
                isReady = True
                Exit For
            End If
        End If
        On Error GoTo 0
        WScript.Sleep 3000
    Next

    If isReady Then
        WshShell.Run Chr(34) & WshShell.ExpandEnvironmentStrings("%LOCALAPPDATA%\\agy\\bin\\agy.exe") & Chr(34) & " remote-control serve", 0, True
    End If

    WScript.Sleep 5000
Loop
'''
    crlf_daemon_bytes = daemon_code.replace("\r\n", "\n").replace("\n", "\r\n").encode("ascii")
    if not has_agy_cli:
        reporter.record("开机自愈守护脚本 (agy_daemon_proxy.vbs)", "SKIPPED", "未安装 Antigravity CLI (agy.exe)，跳过")
    else:
        try:
            needs_write = True
            if os.path.exists(daemon_vbs):
                with open(daemon_vbs, "rb") as f:
                    if f.read() == crlf_daemon_bytes:
                        needs_write = False

            if needs_write:
                os.makedirs(os.path.dirname(daemon_vbs), exist_ok=True)
                with open(daemon_vbs, "wb") as f:
                    f.write(crlf_daemon_bytes)
                reporter.record("开机自愈守护脚本 (agy_daemon_proxy.vbs)", "REINFORCED", "脚本内容缺失或有更新，本次已更新至最新自愈版本")
            else:
                reporter.record("开机自愈守护脚本 (agy_daemon_proxy.vbs)", "HEALTHY", "脚本内容与逻辑保持最新")
        except Exception as e:
            reporter.record("开机自愈守护脚本 (agy_daemon_proxy.vbs)", "ERROR", f"读写守护脚本失败: {e}")

    # ----------------------------------------------------
    # 4. 规范计划任务与注册表自启去重
    # ----------------------------------------------------
    reporter.log("正在巡检自启动配置（注册表去重与计划任务）...", "INFO")
    if not has_agy_cli:
        reporter.record("计划任务配置 (AntigravityCliDaemon)", "SKIPPED", "未安装 Antigravity CLI (agy.exe)，跳过")
    else:
        # 4.1 注册表 Run 去重
        had_run_key = False
        try:
            with winreg.OpenKey(winreg.HKEY_CURRENT_USER, r"Software\Microsoft\Windows\CurrentVersion\Run", 0, winreg.KEY_ALL_ACCESS) as k:
                try:
                    winreg.QueryValueEx(k, "AntigravityCliDaemon")
                    had_run_key = True
                    winreg.DeleteValue(k, "AntigravityCliDaemon")
                except FileNotFoundError:
                    had_run_key = False
        except Exception:
            pass

        if had_run_key:
            reporter.record("自启动注册表去重", "REINFORCED", "检测到 Run 键中残留 AntigravityCliDaemon，本次已清理，由计划任务统一托管")
        else:
            reporter.record("自启动注册表去重", "HEALTHY", "Run 键无冗余项，保持纯净")

        # 4.2 计划任务配置检查
        ps_check_task = '''
        $task = Get-ScheduledTask -TaskName "AntigravityCliDaemon" -ErrorAction SilentlyContinue
        if ($null -eq $task) {
            "MISSING"
        } else {
            $action = $task.Actions | Select-Object -First 1
            $exec = $action.Execute
            $args = $action.Arguments
            if (($exec -like "*wscript.exe*") -and ($args -like "*//B*") -and ($args -like "*agy_daemon_proxy.vbs*")) {
                "HEALTHY"
            } else {
                "INVALID"
            }
        }
        '''
        try:
            t_res = subprocess.run(["powershell", "-NoProfile", "-Command", ps_check_task], capture_output=True, text=True)
            task_state = t_res.stdout.strip()
            if task_state == "HEALTHY":
                reporter.record("计划任务配置 (AntigravityCliDaemon)", "HEALTHY", "已正确配置为静默批处理模式 (wscript.exe //B)")
            else:
                ps_task_set = f'''
                $action = New-ScheduledTaskAction -Execute "C:\\Windows\\System32\\wscript.exe" -Argument '//B "{daemon_vbs}"'
                Set-ScheduledTask -TaskName "AntigravityCliDaemon" -Action $action -ErrorAction SilentlyContinue | Out-Null
                '''
                subprocess.run(["powershell", "-NoProfile", "-Command", ps_task_set], capture_output=True, text=True)
                reporter.record("计划任务配置 (AntigravityCliDaemon)", "REINFORCED", f"计划任务状态为 {task_state}，本次已重新加固为静默批处理模式")
        except Exception as e:
            reporter.record("计划任务配置 (AntigravityCliDaemon)", "ERROR", f"检查/配置计划任务失败: {e}")

    # ----------------------------------------------------
    # 5. 检查并确保单一守护进程正在运行
    # ----------------------------------------------------
    reporter.log("正在巡检守护进程运行状态...", "INFO")
    if not has_agy_cli:
        reporter.record("CLI 守护服务进程", "SKIPPED", "未安装 Antigravity CLI (agy.exe)，跳过")
    else:
        daemon_pids = []
        for p in psutil.process_iter(['pid', 'name', 'cmdline']):
            try:
                cmd = " ".join(p.info.get('cmdline') or [])
                if 'agy_daemon_proxy.vbs' in cmd:
                    daemon_pids.append(p.info['pid'])
            except (psutil.NoSuchProcess, psutil.AccessDenied):
                pass

        if len(daemon_pids) == 1:
            reporter.record("CLI 守护服务进程", "HEALTHY", f"单一常驻实例健康运行中 (PID: {daemon_pids[0]})")
        elif len(daemon_pids) == 0:
            subprocess.Popen(["C:\\Windows\\System32\\wscript.exe", "//B", daemon_vbs])
            reporter.record("CLI 守护服务进程", "REINFORCED", "守护服务此前未运行（掉线），本次已重新自动拉起启动")
        else:
            for pid in daemon_pids[1:]:
                try:
                    psutil.Process(pid).terminate()
                except Exception:
                    pass
            reporter.record("CLI 守护服务进程", "REINFORCED", f"检测到 {len(daemon_pids)} 个重复守护进程，本次已清理冗余实例，仅保留 PID: {daemon_pids[0]}")

    # ----------------------------------------------------
    # 6. 检查 WSL 代理包装器
    # ----------------------------------------------------
    reporter.log("正在巡检 WSL Ubuntu-24.04 代理包装器...", "INFO")
    try:
        wsl_res = subprocess.run(
            ["wsl.exe", "-d", "Ubuntu-24.04", "--", "bash", "-c", "if [ -f ~/.antigravity-server/patch_wsl_proxy.sh ]; then ~/.antigravity-server/patch_wsl_proxy.sh; fi"],
            capture_output=True, text=True, encoding='utf-8', errors='replace', timeout=35
        )
        wsl_out = wsl_res.stdout.strip()
        if "注入成功" in wsl_out or "正在注入" in wsl_out:
            m = re.findall(r'版本\s*([\d\.]+)\s*代理包装器注入成功', wsl_out)
            vers = ", ".join(m) if m else "新版本"
            reporter.record("WSL 核心代理包装器 (Ubuntu-24.04)", "REINFORCED", f"检测到官方新版核心下发 ({vers})，本次已完成代理包装器注入")
        elif "已处于加固状态" in wsl_out:
            m = re.findall(r'版本\s*([\d\.]+)\s*已处于加固状态', wsl_out)
            vers = ", ".join(m) if m else "所有版本"
            reporter.record("WSL 核心代理包装器 (Ubuntu-24.04)", "HEALTHY", f"已安装版本 ({vers}) 均处于加固状态")
        elif "未找到反重力 WSL 服务端目录" in wsl_out:
            reporter.record("WSL 核心代理包装器 (Ubuntu-24.04)", "SKIPPED", "未找到 WSL 服务端核心目录")
        else:
            reporter.record("WSL 核心代理包装器 (Ubuntu-24.04)", "HEALTHY", "巡检完成，状态正常")
    except Exception as e:
        reporter.record("WSL 核心代理包装器 (Ubuntu-24.04)", "SKIPPED", f"WSL 巡检跳过: {e}")

    # ----------------------------------------------------
    # 6.2 检查与加固 WSL VS Code 凭据与代理同步
    # ----------------------------------------------------
    reporter.log("正在巡检 WSL VS Code 凭据与代理配置...", "INFO")
    try:
        win_user = os.environ.get("USERNAME", "").strip()
        win_gemini_mnt = f"/mnt/c/Users/{win_user}/.gemini" if win_user else ""
        wsl_auth_script = """
        changed=0
        if [ -n "__WIN_GEMINI_MNT__" ] && [ -f "__WIN_GEMINI_MNT__/oauth_creds.json" ]; then
            if ! cmp -s "__WIN_GEMINI_MNT__/oauth_creds.json" ~/.gemini/oauth_creds.json 2>/dev/null; then
                cp "__WIN_GEMINI_MNT__/oauth_creds.json" ~/.gemini/oauth_creds.json
                [ -f "__WIN_GEMINI_MNT__/google_accounts.json" ] && cp "__WIN_GEMINI_MNT__/google_accounts.json" ~/.gemini/google_accounts.json
                changed=1
            fi
        fi
        mkdir -p ~/.gemini/antigravity ~/.config/antigravity
        if [ -f ~/.gemini/antigravity-cli/antigravity-oauth-token ]; then
            for target in ~/.gemini/antigravity/antigravity-oauth-token ~/.gemini/antigravity/jetski-standalone-oauth-token ~/.config/antigravity/antigravity-oauth-token ~/.config/antigravity/jetski-standalone-oauth-token; do
                if [ ! -e "$target" ] || [ ! -L "$target" ]; then
                    ln -sf ~/.gemini/antigravity-cli/antigravity-oauth-token "$target"
                    changed=1
                fi
            done
        fi
        if [ -d ~/.vscode-server/data/Machine ]; then
            python3 -c "import json, os; p = os.path.expanduser('~/.vscode-server/data/Machine/settings.json'); d = json.load(open(p)) if os.path.exists(p) else {}; upd = False; (d.get('http.proxy') != 'http://127.0.0.1:7891' and (d.update({'http.proxy': 'http://127.0.0.1:7891', 'http.proxyStrictSSL': False}) or True) and (upd := True)); (not d.get('antigravity.useWebSocket') and (d.update({'antigravity.useWebSocket': True}) or True) and (upd := True)); json.dump(d, open(p, 'w'), indent=2) if upd else None" 2>/dev/null
        fi
        echo $changed
        """
        wsl_auth_script = wsl_auth_script.replace("__WIN_GEMINI_MNT__", win_gemini_mnt)
        res = subprocess.run(["wsl.exe", "-d", "Ubuntu-24.04", "--", "bash", "-c", wsl_auth_script], capture_output=True, text=True, timeout=15)
        if res.stdout.strip() == "1":
            reporter.record("WSL VS Code 凭据与代理同步", "REINFORCED", "检测到 VS Code 用户 OAuth 凭据或代理配置未同步，已自动加固同步")
        else:
            reporter.record("WSL VS Code 凭据与代理同步", "HEALTHY", "VS Code 凭据与代理配置已同步")
    except Exception as e:
        reporter.record("WSL VS Code 凭据与代理同步", "SKIPPED", f"WSL 巡检跳过: {e}")

    # 7. 检查并加固 Google Gemini 桌面端代理注入
    # ----------------------------------------------------
    reporter.log("正在巡检 Google Gemini 桌面端免 TUN 代理与唤醒补丁...", "INFO")
    gemini_dir = os.path.expandvars(r"%LOCALAPPDATA%\Google\Gemini")
    gemini_patch = os.path.join(gemini_dir, "patch_gemini.py")
    if os.path.exists(gemini_patch):
        try:
            res = subprocess.run([sys.executable, gemini_patch], capture_output=True, text=True, encoding='utf-8', errors='replace')
            stdout = res.stdout.strip()
            if res.returncode == 0:
                m = re.search(r'app-[\d\.]+', stdout)
                ver_str = m.group(0) if m else "最新版"
                sys_enabled, sys_server = _get_windows_system_proxy_status()
                sys_proxy_desc = sys_server if (sys_enabled and sys_server) else "未开启系统代理"
                if "[RESTORED_INTEGRITY]" in stdout:
                    reporter.record(
                        "Google Gemini 桌面端代理注入",
                        "REINFORCED",
                        f"检测到新版本 ({ver_str}) 开启 Electron ASAR 完整性校验，已自动还原官方原版 app.asar（经系统代理 {sys_proxy_desc} 联网）",
                    )
                elif "[INTEGRITY_PROTECTED]" in stdout:
                    if sys_enabled and "7890" in sys_server:
                        reporter.record(
                            "Google Gemini 桌面端代理注入",
                            "HEALTHY",
                            f"当前最新版本 ({ver_str}) 已开启 Electron ASAR 完整性校验，保持官方原版 app.asar（已复用 Clash 系统代理 {sys_server}），状态健康",
                        )
                    else:
                        reporter.record(
                            "Google Gemini 桌面端代理注入",
                            "HEALTHY",
                            f"当前最新版本 ({ver_str}) 已开启 Electron ASAR 完整性校验，保持官方原版 app.asar（⚠️ 当前 Windows 系统代理未开启，启动 Gemini 时需开启 Clash 系统代理或 TUN）",
                        )
                elif "[PATCHED]" in stdout or "全部补丁已完美注入" in stdout:
                    reporter.record("Google Gemini 桌面端代理注入", "REINFORCED", f"检测到新版本/未加固 ASAR ({ver_str})，本次已成功注入免 TUN 代理与唤醒补丁")
                elif "[UNCHANGED]" in stdout or "状态健康" in stdout:
                    reporter.record("Google Gemini 桌面端代理注入", "HEALTHY", f"当前最新版本 ({ver_str}) 已包含免 TUN 代理与窗口唤醒补丁，状态健康")
                else:
                    reporter.record("Google Gemini 桌面端代理注入", "HEALTHY", "巡检完成，当前版本状态健康")
            else:
                reporter.record("Google Gemini 桌面端代理注入", "ERROR", f"执行补丁脚本异常: {stdout}")
        except Exception as e:
            reporter.record("Google Gemini 桌面端代理注入", "ERROR", f"运行 Gemini 补丁脚本失败: {e}")
    else:
        reporter.record("Google Gemini 桌面端代理注入", "SKIPPED", "未找到 patch_gemini.py 补丁脚本")

    # ----------------------------------------------------
    # 7.5 巡检并加固 Antigravity 遥测拦截 (play.googleapis.com)
    # ----------------------------------------------------
    telemetry_hit_count = _enforce_clash_telemetry_block(reporter)

    # ----------------------------------------------------
    # 8. 巡检三大 ASAR 插件与上游版本更新 (viewer / 2cn / pulse)
    # ----------------------------------------------------
    app_asar = os.path.expandvars(r"%LOCALAPPDATA%\Programs\antigravity\resources\app.asar")
    ag_running = any((p.info.get('name') or '').lower() == 'antigravity.exe' for p in psutil.process_iter(['name']))

    # 8.1 顶部速率插件 (antigravity-context-viewer)
    reporter.log("正在巡检 Antigravity 对话上下文查看器 (antigravity-context-viewer) 与上游更新...", "INFO")
    viewer_dir = os.path.expandvars(r"%LOCALAPPDATA%\antigravity-context-viewer")
    cli_js = os.path.join(viewer_dir, "cli.js")
    has_viewer_plugin = os.path.exists(cli_js) and os.path.exists(app_asar)
    need_viewer_patch = False
    viewer_reasons = []
    viewer_target_ver = None
    viewer_note_suffix = ""

    if has_viewer_plugin:
        try:
            v_before_ver = _read_pkg_version(viewer_dir)
            v_before_sha, v_after_sha, v_repo_updated, v_git_note = _sync_git_repo(
                viewer_dir,
                auto_reset_hotfix_files=("modular-installer.js", "install.js", "local-api.js", "meter-collector.js", "src/renderer/main.js", "meter-renderer.js"),
                hotfix_only_for_version="0.8.9",
                follow_stable_tags=True,
                upstream_fix_check=_viewer_upstream_fix_check,
            )
            v_after_ver = _read_pkg_version(viewer_dir) or v_before_ver
            viewer_target_ver = v_after_ver or v_after_sha
            viewer_note_suffix = f"（{v_git_note}）" if v_git_note else ""

            chk_res = subprocess.run(["node", cli_js, "status"], capture_output=True, text=True, encoding='utf-8', errors='replace', cwd=viewer_dir)
            status_info = {}
            is_patched = False
            if chk_res.returncode == 0 and chk_res.stdout.strip():
                try:
                    status_info = json.loads(chk_res.stdout.strip())
                    is_patched = bool(status_info.get("asarPatched", False))
                except Exception:
                    is_patched = False

            asar_viewer_ver = _get_asar_viewer_version(viewer_dir, app_asar, status_info) if is_patched else None
            ver_mismatch = bool(is_patched and v_after_ver and (not asar_viewer_ver or str(asar_viewer_ver).strip() != str(v_after_ver).strip()))
            if (not is_patched) or v_repo_updated or ver_mismatch:
                need_viewer_patch = True
                if not is_patched:
                    viewer_reasons.append("官方版本更新覆盖 app.asar")
                if v_repo_updated or ver_mismatch:
                    old_v = asar_viewer_ver or v_before_ver or v_before_sha or "旧版"
                    new_v = v_after_ver or v_after_sha or "最新版"
                    viewer_reasons.append(f"插件已从 {old_v} 升级至 {new_v}")
        except Exception as e:
            reporter.record("上下文查看器 (antigravity-context-viewer)", "ERROR", f"巡检上下文查看器发生异常: {e}")
    else:
        reporter.record("上下文查看器 (antigravity-context-viewer)", "SKIPPED", "未找到上下文查看器目录或客户端 app.asar")

    # 8.2 汉化插件 (antigravity2-cn)
    reporter.log("正在巡检 Antigravity 中文汉化状态 (antigravity2-cn) 与上游更新...", "INFO")
    cn_repo_dir = os.path.expandvars(r"%USERPROFILE%\.gemini\antigravity\scratch\antigravity2-cn")
    cn_engine_js = os.path.join(cn_repo_dir, "localization_engine.js")
    cn_stamp_file = os.path.expandvars(r"%USERPROFILE%\.gemini\antigravity\scratch\antigravity2-cn-launcher\.deployed_commit")
    cn_signature = b"/* --- ANTIGRAVITY CHINESE LOCALIZATION START --- */"
    has_cn_plugin = os.path.exists(cn_engine_js) and os.path.exists(app_asar)
    need_cn_patch = False
    cn_reasons = []
    cn_target_sha = ""
    cn_note_suffix = ""

    if has_cn_plugin:
        try:
            cn_before_sha, cn_after_sha, cn_repo_updated, cn_git_note = _sync_git_repo(cn_repo_dir)
            cn_target_sha = cn_after_sha
            cn_note_suffix = f"（{cn_git_note}）" if cn_git_note else ""
            deployed_cn_sha = ""
            if os.path.exists(cn_stamp_file):
                try:
                    with open(cn_stamp_file, "r", encoding="ascii") as f:
                        deployed_cn_sha = f.read().strip()
                except Exception:
                    pass

            with open(app_asar, "rb") as f:
                asar_bytes = f.read()
            has_cn = cn_signature in asar_bytes

            commit_mismatch = bool(deployed_cn_sha and cn_after_sha and deployed_cn_sha != cn_after_sha)
            if (not has_cn) or cn_repo_updated or commit_mismatch:
                need_cn_patch = True
                if not has_cn:
                    cn_reasons.append("官方更新覆盖 app.asar")
                if cn_repo_updated or commit_mismatch:
                    old_s = deployed_cn_sha or cn_before_sha or "旧版"
                    cn_reasons.append(f"汉化仓库已从 {old_s} 升级至 {cn_after_sha}")
            elif cn_after_sha and not deployed_cn_sha:
                try:
                    os.makedirs(os.path.dirname(cn_stamp_file), exist_ok=True)
                    with open(cn_stamp_file, "w", encoding="ascii") as f:
                        f.write(cn_after_sha)
                except Exception:
                    pass
        except Exception as e:
            reporter.record("Antigravity 中文汉化 (antigravity2-cn)", "ERROR", f"巡检中文汉化发生异常: {e}")
    else:
        reporter.record("Antigravity 中文汉化 (antigravity2-cn)", "SKIPPED", "未找到 antigravity2-cn 汉化引擎或客户端 app.asar")

    # 8.3 底部速率插件 (antigravity-pulse)
    reporter.log("正在巡检 Antigravity Pulse 底部能量胶囊 (antigravity-pulse) 与上游更新...", "INFO")
    pulse_dir = os.path.expandvars(r"%USERPROFILE%\.gemini\tools")
    pulse_installer = os.path.join(pulse_dir, "install-context-capsule.js")
    has_pulse_plugin = os.path.exists(pulse_installer) and os.path.exists(app_asar)
    need_pulse_patch = False
    pulse_reasons = []
    pulse_target_ver = None
    pulse_note_suffix = ""

    if has_pulse_plugin:
        try:
            p_old_ver, p_cur_ver, p_rel_updated, p_rel_note = _check_and_update_pulse_release(pulse_dir)
            pulse_target_ver = p_cur_ver
            pulse_note_suffix = f"（{p_rel_note}）" if p_rel_note else ""

            chk_res = subprocess.run(
                ["node", pulse_installer, "--check", "--asar", app_asar],
                capture_output=True, text=True, encoding='utf-8', errors='replace', cwd=pulse_dir
            )
            chk_out = (chk_res.stdout or "") + "\n" + (chk_res.stderr or "")
            is_pulse_installed = (chk_res.returncode == 0 and "[INSTALLED]" in chk_out)

            embedded_ver = _get_embedded_pulse_version(app_asar, pulse_dir) if is_pulse_installed else None
            pulse_ver_mismatch = bool(is_pulse_installed and p_cur_ver and (not embedded_ver or embedded_ver != p_cur_ver))
            if (not is_pulse_installed) or p_rel_updated or pulse_ver_mismatch:
                need_pulse_patch = True
                if not is_pulse_installed:
                    pulse_reasons.append("app.asar 未挂载或已被官方更新覆盖")
                if p_rel_updated or pulse_ver_mismatch:
                    old_pv = embedded_ver or p_old_ver or "旧版"
                    pulse_reasons.append(f"插件已从 v{old_pv} 升级至 v{p_cur_ver}")
        except Exception as e:
            reporter.record("底部能量胶囊 (antigravity-pulse)", "ERROR", f"巡检底部能量胶囊发生异常: {e}")
    else:
        reporter.record("底部能量胶囊 (antigravity-pulse)", "SKIPPED", "未找到 antigravity-pulse 安装脚本或客户端 app.asar")

    # 8.4 防止 antigravity2-cn 从旧版 app.asar.bak 重建时冲掉已安装的最新版 viewer/pulse
    if need_cn_patch:
        if has_viewer_plugin and not need_viewer_patch:
            need_viewer_patch = True
            viewer_reasons.append("配合汉化重打包同步保留最新版")
        if has_pulse_plugin and not need_pulse_patch:
            need_pulse_patch = True
            pulse_reasons.append("配合汉化重打包同步保留最新版")

    if has_viewer_plugin and not need_viewer_patch and not any(r["name"] == "上下文查看器 (antigravity-context-viewer)" for r in reporter.records):
        reporter.record("上下文查看器 (antigravity-context-viewer)", "HEALTHY", f"已持久化注入最新 v{viewer_target_ver} 至 app.asar，状态健康{viewer_note_suffix}")
    if has_cn_plugin and not need_cn_patch and not any(r["name"] == "Antigravity 中文汉化 (antigravity2-cn)" for r in reporter.records):
        reporter.record("Antigravity 中文汉化 (antigravity2-cn)", "HEALTHY", f"app.asar 已包含最新版 ({cn_target_sha}) antigravity2-cn 汉化注入，状态健康{cn_note_suffix}")
    if has_pulse_plugin and not need_pulse_patch and not any(r["name"] == "底部能量胶囊 (antigravity-pulse)" for r in reporter.records):
        reporter.record("底部能量胶囊 (antigravity-pulse)", "HEALTHY", f"app.asar 已挂载最新 v{pulse_target_ver} 热加载胶囊钩子，与上下文查看器及汉化共存正常{pulse_note_suffix}")

    if need_viewer_patch and not need_cn_patch and not need_pulse_patch:
        inst_res = subprocess.run(["node", cli_js, "install"], capture_output=True, text=True, encoding='utf-8', errors='replace', cwd=viewer_dir)
        if inst_res.returncode == 0:
            reporter.record("上下文查看器 (antigravity-context-viewer)", "REINFORCED", f"检测到{'且'.join(viewer_reasons)}，本次已自动完成最新 {viewer_target_ver} 持久化注入与热更新")
            need_viewer_patch = False
        else:
            err_msg = inst_res.stderr.strip() or inst_res.stdout.strip()
            if not (ag_running and any(k in err_msg for k in ("EBUSY", "EPERM", "锁定"))):
                reporter.record("上下文查看器 (antigravity-context-viewer)", "ERROR", f"自动重新注入失败: {err_msg}")
                need_viewer_patch = False

    if need_viewer_patch or need_cn_patch or need_pulse_patch:
        apply_script = os.path.expandvars(r"%LOCALAPPDATA%\antigravity-launcher\apply_asar_patches.ps1")
        if ag_running and os.path.exists(apply_script):
            flags = []
            if need_cn_patch:
                flags.extend(["-RunCn", "-BrandTitle", "english"])
            if need_viewer_patch:
                flags.append("-RunViewer")
            if need_pulse_patch:
                flags.append("-RunPulse")

            if allow_restart:
                flags.extend(["-ForceRestart", "-DelaySeconds", str(delay_seconds)])
                action_text = f"已加入即时重启队列（将在 {delay_seconds} 秒后重启生效）"
            else:
                flags.append("-WaitForExit")
                action_text = "已加入后台退出即愈守护（客户端正在使用中，将在关闭退出后自动无感注入，绝不打断当前工作）"

            ps_wmi = (
                f"$cmd = 'powershell.exe -NoProfile -ExecutionPolicy Bypass -WindowStyle Hidden "
                f"-File \"{apply_script}\" {' '.join(flags)}'; "
                "$res = Invoke-CimMethod -ClassName Win32_Process -MethodName Create -Arguments @{ CommandLine = $cmd }; "
                "[PSCustomObject]@{ ReturnValue = $res.ReturnValue; ProcessId = $res.ProcessId } | ConvertTo-Json -Compress"
            )
            wmi_res = subprocess.run(["powershell", "-NoProfile", "-Command", ps_wmi], capture_output=True, text=True, encoding='utf-8', errors='replace')
            wmi_pid = None
            wmi_err = None
            if wmi_res.returncode == 0 and wmi_res.stdout.strip():
                try:
                    wmi_info = json.loads(wmi_res.stdout.strip())
                    if wmi_info.get("ReturnValue") == 0:
                        wmi_pid = wmi_info.get("ProcessId")
                    else:
                        wmi_err = f"WMI ReturnValue={wmi_info.get('ReturnValue')}"
                except Exception as e:
                    wmi_err = str(e)
            else:
                wmi_err = wmi_res.stderr.strip() or wmi_res.stdout.strip()

            if wmi_pid is not None:
                if need_cn_patch:
                    reporter.record("Antigravity 中文汉化 (antigravity2-cn)", "REINFORCED", f"检测到{'且'.join(cn_reasons)}，{action_text} (PID: {wmi_pid})")
                if need_viewer_patch:
                    reporter.record("上下文查看器 (antigravity-context-viewer)", "REINFORCED", f"检测到{'且'.join(viewer_reasons)}，{action_text} (PID: {wmi_pid})")
                if need_pulse_patch:
                    reporter.record("底部能量胶囊 (antigravity-pulse)", "REINFORCED", f"检测到{'且'.join(pulse_reasons)}，{action_text} (PID: {wmi_pid})")
            else:
                if need_cn_patch:
                    reporter.record("Antigravity 中文汉化 (antigravity2-cn)", "ERROR", f"启动统一后台任务失败: {wmi_err}")
                if need_viewer_patch:
                    reporter.record("上下文查看器 (antigravity-context-viewer)", "ERROR", f"启动统一后台任务失败: {wmi_err}")
                if need_pulse_patch:
                    reporter.record("底部能量胶囊 (antigravity-pulse)", "ERROR", f"启动统一后台任务失败: {wmi_err}")
        else:
            if need_cn_patch:
                cn_res = subprocess.run(
                    ["node", cn_engine_js, "--install-dir", ag_dir, "--brand-title", "english", "--no-kill"],
                    capture_output=True, text=True, encoding='utf-8', errors='replace', cwd=cn_repo_dir
                )
                if cn_res.returncode == 0:
                    if cn_target_sha:
                        os.makedirs(os.path.dirname(cn_stamp_file), exist_ok=True)
                    with open(cn_stamp_file, "w", encoding="ascii") as f:
                            f.write(cn_target_sha)
                    reporter.record("Antigravity 中文汉化 (antigravity2-cn)", "REINFORCED", f"检测到{'且'.join(cn_reasons)}，已完成最新版 ({cn_target_sha}) 汉化注入")
                else:
                    reporter.record("Antigravity 中文汉化 (antigravity2-cn)", "ERROR", f"直接注入汉化失败: {cn_res.stderr.strip() or cn_res.stdout.strip()}")
            if need_viewer_patch:
                inst_res = subprocess.run(["node", cli_js, "install"], capture_output=True, text=True, encoding='utf-8', errors='replace', cwd=viewer_dir)
                if inst_res.returncode == 0:
                    reporter.record("上下文查看器 (antigravity-context-viewer)", "REINFORCED", f"检测到{'且'.join(viewer_reasons)}，已完成最新 {viewer_target_ver} 持久化注入")
                else:
                    reporter.record("上下文查看器 (antigravity-context-viewer)", "ERROR", f"自动注入失败: {inst_res.stderr.strip() or inst_res.stdout.strip()}")
            if need_pulse_patch:
                inst_res = subprocess.run(
                    ["node", pulse_installer, "--worker", "--asar", app_asar],
                    capture_output=True, text=True, encoding='utf-8', errors='replace', cwd=pulse_dir
                )
                if inst_res.returncode == 0:
                    if pulse_target_ver:
                        with open(os.path.join(pulse_dir, ".deployed_version"), "w", encoding="ascii") as f:
                            f.write(pulse_target_ver)
                    reporter.record("底部能量胶囊 (antigravity-pulse)", "REINFORCED", f"检测到{'且'.join(pulse_reasons)}，已完成最新 v{pulse_target_ver} 热加载胶囊钩子写入")
                else:
                    reporter.record("底部能量胶囊 (antigravity-pulse)", "ERROR", f"写入胶囊钩子失败: {inst_res.stderr.strip() or inst_res.stdout.strip()}")

    # ----------------------------------------------------
    # 9. 版本定向已知问题追踪与上游修复核验
    # ----------------------------------------------------
    host_ver = _get_antigravity_host_version(ag_exe)
    viewer_upstream_fixed = _is_viewer_upstream_fixed(viewer_dir) if has_viewer_plugin else False
    viewer_auth_upstream_fixed = _is_viewer_auth_upstream_fixed(viewer_dir) if has_viewer_plugin else False
    pulse_ok = has_pulse_plugin and (not any(
        r["name"] == "底部能量胶囊 (antigravity-pulse)" and r["status"] == "ERROR"
        for r in reporter.records
    ))
    _audit_known_issues(
        reporter=reporter,
        host_ver=host_ver,
        viewer_dir=viewer_dir,
        viewer_ver=viewer_target_ver,
        viewer_upstream_fixed=viewer_upstream_fixed,
        viewer_auth_upstream_fixed=viewer_auth_upstream_fixed,
        pulse_dir=pulse_dir,
        pulse_ver=pulse_target_ver,
        pulse_ok=pulse_ok,
        telemetry_hit_count=telemetry_hit_count,
    )

    # 输出完整自愈与巡检总结看板
    success = reporter.print_summary()
    return success

if __name__ == '__main__':
    import argparse
    parser = argparse.ArgumentParser(description="Antigravity & Google Gemini 全环境代理注入、快捷方式与自启动加固巡检脚本")
    parser.add_argument("--restart", "--force-restart", action="store_true", help="当检测到 ASAR 补丁更新且 Antigravity 正在运行时，允许执行延迟重启（默认：否，进入安全静默退出后注入队列）")
    parser.add_argument("--delay", type=int, default=15, help="重启前倒计时等待秒数（默认 15 秒）")
    args = parser.parse_args()
    run_reinforce(allow_restart=args.restart, delay_seconds=args.delay)

```

### 8.3 无 Python 零依赖原生保底脚本 (`reinforce.ps1`)

对于极端离线或暂未部署 Python 的受控机器，可将以下纯原生 PowerShell 脚本保存至 `%LOCALAPPDATA%\antigravity-launcher\reinforce.ps1`，负责核心代理、6 大快捷方式、URL 协议、CLI 计划任务与 WSL 包装器的基础保底自愈：

```powershell file="reinforce.ps1"
<#
.SYNOPSIS
    Google Antigravity & Gemini 纯原生零依赖环境加固与巡检脚本 (PowerShell 版)
#>
[CmdletBinding()]
param([string]$ProxyPort = "7890")

$ErrorActionPreference = "Continue"
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8

$localAppData = [System.Environment]::GetFolderPath('LocalApplicationData')
$appData = [System.Environment]::GetFolderPath('ApplicationData')
$desktop = [System.Environment]::GetFolderPath('Desktop')
$startup = [System.Environment]::GetFolderPath('Startup')

$vbsLauncher = Join-Path $localAppData "antigravity-launcher\launcher.vbs"
$agExe = Join-Path $localAppData "Programs\antigravity\Antigravity.exe"
$agDir = Join-Path $localAppData "Programs\antigravity"

$reinforced = [System.Collections.Generic.List[string]]::new()
$healthy = [System.Collections.Generic.List[string]]::new()
$warnings = [System.Collections.Generic.List[string]]::new()

function Record-Healthy([string]$item, [string]$detail) { $healthy.Add("${item}: ${detail}") }
function Record-Reinforced([string]$item, [string]$detail) { $reinforced.Add("${item}: ${detail}") }
function Record-Warn([string]$item, [string]$detail) { $warnings.Add("${item}: ${detail}") }

Write-Host "正在启动 Antigravity 零依赖原生自愈巡检 (PowerShell 版)..." -ForegroundColor Cyan

# 1. 代理连通性探测
try {
    $proxyUri = "http://127.0.0.1:" + $ProxyPort
    $req = [System.Net.WebRequest]::Create("http://www.google.com/generate_204")
    $req.Proxy = New-Object System.Net.WebProxy($proxyUri)
    $req.Timeout = 3000
    $resp = $req.GetResponse()
    $code = [int]$resp.StatusCode
    $resp.Close()
    if ($code -eq 204 -or $code -eq 200) {
        Record-Healthy ("本地代理探针 (端口 " + $ProxyPort + ")") "正常响应 Google 204，免 TUN 通道畅通"
    } else {
        Record-Warn ("本地代理探针 (端口 " + $ProxyPort + ")") ("收到 HTTP " + $code + " 响应")
    }
} catch {
    Record-Warn ("本地代理探针 (端口 " + $ProxyPort + ")") "无法连接本地代理端口，请确认 Clash/代理工具已启动"
}

# 2. 核心持久化引导脚本 launcher.vbs 巡检
$launcherDir = Split-Path $vbsLauncher
if (-not (Test-Path $launcherDir)) { New-Item -ItemType Directory -Path $launcherDir -Force | Out-Null }

$needVbsWrite = $true
if (Test-Path $vbsLauncher) {
    $vbsText = Get-Content -Path $vbsLauncher -Raw -ErrorAction SilentlyContinue
    if ($vbsText -match "Antigravity\.exe" -and $vbsText -match "proxy-server") {
        Record-Healthy "核心引导脚本 (launcher.vbs)" "存在且包含局部代理注入逻辑"
        $needVbsWrite = $false
    }
}

if ($needVbsWrite) {
    $lines = @(
        'Option Explicit',
        'Dim ws, procEnv, http, i, exePath, args, cmd',
        'Set ws = CreateObject("WScript.Shell")',
        'Set procEnv = ws.Environment("Process")',
        'procEnv("HTTP_PROXY") = "http://127.0.0.1:' + $ProxyPort + '"',
        'procEnv("HTTPS_PROXY") = "http://127.0.0.1:' + $ProxyPort + '"',
        'procEnv("ALL_PROXY") = "socks5://127.0.0.1:' + $ProxyPort + '"',
        'procEnv("NO_PROXY") = "localhost,127.0.0.1,::1"',
        'For i = 1 To 15',
        '    On Error Resume Next',
        '    Set http = CreateObject("MSXML2.ServerXMLHTTP.6.0")',
        '    http.setProxy 2, "127.0.0.1:' + $ProxyPort + '"',
        '    http.setTimeouts 1500, 1500, 1500, 1500',
        '    http.open "GET", "http://www.google.com/generate_204", False',
        '    http.send',
        '    If Err.Number = 0 Then',
        '        If http.status = 204 Or http.status = 200 Then Exit For',
        '    End If',
        '    On Error GoTo 0',
        '    WScript.Sleep 2000',
        'Next',
        'exePath = ws.ExpandEnvironmentStrings("%LOCALAPPDATA%\Programs\antigravity\Antigravity.exe")',
        'args = ""',
        'For i = 0 To WScript.Arguments.Count - 1',
        '    args = args & " """ & WScript.Arguments(i) & """"',
        'Next',
        'cmd = """" & exePath & """ --proxy-server=""http://127.0.0.1:' + $ProxyPort + '""" & args',
        'ws.Run cmd, 1, False'
    )
    $vbsCode = $lines -join "`r`n"
    [System.IO.File]::WriteAllText($vbsLauncher, $vbsCode, [System.Text.Encoding]::ASCII)
    Record-Reinforced "核心引导脚本 (launcher.vbs)" "已生成免 TUN 进程级局部代理注入器"
}

# 3. 注册表 URL Protocol 协议巡检与加固
$regKey = "HKCU:\Software\Classes\antigravity\shell\open\command"
$expectedReg = 'C:\Windows\System32\wscript.exe "' + $vbsLauncher + '" "%1"'
if (-not (Test-Path $regKey)) {
    New-Item -Path $regKey -Force | Out-Null
    Set-ItemProperty -Path $regKey -Name "(default)" -Value $expectedReg -Force
    Record-Reinforced "URL Protocol 协议" "注册表项缺失，已创建并锁死至 launcher.vbs"
} else {
    $curReg = (Get-ItemProperty -Path $regKey -Name "(default)" -ErrorAction SilentlyContinue)."(default)"
    if ($curReg -like "*launcher.vbs*") {
        Record-Healthy "URL Protocol 协议" "已锁定指向 launcher.vbs"
    } else {
        Set-ItemProperty -Path $regKey -Name "(default)" -Value $expectedReg -Force
        Record-Reinforced "URL Protocol 协议" "被官方更新覆盖为原生程序，已重新加固至 launcher.vbs"
    }
}

# 4. 快捷方式六大入口全面巡检与加固
$wsh = New-Object -ComObject WScript.Shell
$shortcuts = @(
    @{ Name = "桌面快捷方式"; Path = (Join-Path $desktop "Antigravity.lnk") },
    @{ Name = "任务栏主图标"; Path = (Join-Path $appData "Microsoft\Internet Explorer\Quick Launch\User Pinned\TaskBar\Antigravity.lnk") },
    @{ Name = "任务栏全称图标"; Path = (Join-Path $appData "Microsoft\Internet Explorer\Quick Launch\User Pinned\TaskBar\Antigravity - Agentic Desktop Application.lnk") },
    @{ Name = "开始菜单根图标"; Path = (Join-Path $appData "Microsoft\Windows\Start Menu\Programs\Antigravity.lnk") },
    @{ Name = "开始菜单程序组"; Path = (Join-Path $appData "Microsoft\Windows\Start Menu\Programs\Antigravity\Antigravity.lnk") },
    @{ Name = "开机自启快捷方式"; Path = (Join-Path $startup "Antigravity.lnk") }
)

foreach ($item in $shortcuts) {
    if (Test-Path $item.Path) {
        $lnk = $wsh.CreateShortcut($item.Path)
        $isWscript = $lnk.TargetPath -like "*wscript.exe*"
        $hasVbs = $lnk.Arguments -like "*launcher.vbs*"
        if ($isWscript -and $hasVbs) {
            Record-Healthy ("快捷方式 (" + $item.Name + ")") "已重定向至 launcher.vbs"
        } else {
            $lnk.TargetPath = "C:\Windows\System32\wscript.exe"
            $lnk.Arguments = '"' + $vbsLauncher + '"'
            $lnk.IconLocation = $agExe + ",0"
            $lnk.WorkingDirectory = $agDir
            $lnk.Save()
            Record-Reinforced ("快捷方式 (" + $item.Name + ")") "检测到被官方安装器覆盖，已重新加固重定向"
        }
    }
}

# 5. CLI 守护计划任务巡检 (若目标机使用了 agy)
$task = Get-ScheduledTask -TaskName "AntigravityCliDaemon" -ErrorAction SilentlyContinue
if ($null -ne $task) { Record-Healthy "计划任务 (AntigravityCliDaemon)" "系统级自启守护运行正常" }

# 6. WSL 联动探测 (若目标机支持)
if (Get-Command wsl.exe -ErrorAction SilentlyContinue) {
    try {
        $wslOut = wsl.exe -d Ubuntu-24.04 -- bash -c "if [ -f ~/.antigravity-server/patch_wsl_proxy.sh ]; then ~/.antigravity-server/patch_wsl_proxy.sh; echo 'WSL_OK'; fi" 2>$null
        if ($wslOut -match "WSL_OK") { Record-Healthy "WSL 核心代理包装器" "Ubuntu-24.04 内部代理包装器加固状态良好" }
    } catch {}
}

# 最终输出看板
Write-Host ""
Write-Host "======================================================================" -ForegroundColor Cyan
Write-Host "        Google Antigravity 巡检与加固看板 (PowerShell 零依赖版)" -ForegroundColor Cyan
Write-Host "======================================================================" -ForegroundColor Cyan
if ($reinforced.Count -gt 0) {
    Write-Host ("⚡【本次已加固 / 失效自愈项】(共 " + $reinforced.Count + " 项):") -ForegroundColor Yellow
    foreach ($r in $reinforced) { Write-Host ("  * " + $r) -ForegroundColor Yellow }
} else {
    Write-Host "⚡【本次已加固 / 失效自愈项】(共 0 项):" -ForegroundColor Green
    Write-Host "  🟢 本次巡检未发现任何失效或覆盖项，所有配置均保持健康！" -ForegroundColor Green
}
Write-Host "----------------------------------------------------------------------"
Write-Host ("🟢【维持健康 / 原本正常项】(共 " + $healthy.Count + " 项):") -ForegroundColor Green
foreach ($h in $healthy) { Write-Host ("  * " + $h) -ForegroundColor Gray }
if ($warnings.Count -gt 0) {
    Write-Host "----------------------------------------------------------------------"
    Write-Host ("⚠️【环境提示 / 待关注项】(共 " + $warnings.Count + " 项):") -ForegroundColor Magenta
    foreach ($w in $warnings) { Write-Host ("  * " + $w) -ForegroundColor Magenta }
}
Write-Host "======================================================================" -ForegroundColor Cyan
Write-Host ""
```

### 8.4 应急手动修复批处理与一键恢复官方直连代码

#### 8.4.1 应用升级后全环境（Windows + WSL）一键修复代码
未来无论反重力 App 如何更新，只需将以下代码保存为批处理运行，或在 PowerShell 中直接粘贴执行，即可 1 秒修复所有入口：

```cmd
@echo off
chcp 65001 >nul
echo ========================================================
echo   Antigravity 代理注入与自启动一键加固工具 (Windows + WSL)
echo ========================================================
echo.
echo [1/2] 正在修复 Windows 所有快捷方式与协议关联...

set "VBS=%LOCALAPPDATA%\antigravity-launcher\launcher.vbs"
set "EXE=%LOCALAPPDATA%\Programs\antigravity\Antigravity.exe"
set "APPDIR=%LOCALAPPDATA%\Programs\antigravity"

powershell.exe -NoProfile -ExecutionPolicy Bypass -Command ^
  "$sh = New-Object -ComObject WScript.Shell; " ^
  "$links = @( " ^
  "  \"$([System.Environment]::GetFolderPath('Desktop'))\Antigravity.lnk\", " ^
  "  \"$env:APPDATA\Microsoft\Internet Explorer\Quick Launch\User Pinned\TaskBar\Antigravity.lnk\", " ^
  "  \"$env:APPDATA\Microsoft\Internet Explorer\Quick Launch\User Pinned\TaskBar\Antigravity - Agentic Desktop Application.lnk\", " ^
  "  \"$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Antigravity.lnk\", " ^
  "  \"$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Antigravity\Antigravity.lnk\", " ^
  "  \"$([System.Environment]::GetFolderPath('Startup'))\Antigravity.lnk\" " ^
  "); " ^
  "foreach ($l in $links) { " ^
  "  $parent = Split-Path -Parent $l; " ^
  "  if (Test-Path $parent) { " ^
  "    $s = $sh.CreateShortcut($l); " ^
  "    $s.TargetPath = 'C:\Windows\System32\wscript.exe'; " ^
  "    $s.Arguments = '\"'%VBS%'\"'; " ^
  "    $s.IconLocation = '%EXE%,0'; " ^
  "    $s.WorkingDirectory = '%APPDIR%'; " ^
  "    $s.Save(); " ^
  "    Write-Host \"[OK] 已成功加固: $l\"; " ^
  "  } " ^
  "}; " ^
  "Set-ItemProperty -Path 'HKCU:\Software\Classes\antigravity\shell\open\command' -Name '(default)' -Value ('C:\Windows\System32\wscript.exe \"' + '%VBS%' + '\" \"%1\"'); " ^
  "Write-Host '[OK] 已成功加固 URL Protocol 网页授权协议';"

echo.
echo [2/3] 正在自动检测并加固 WSL 子系统 (Ubuntu-24.04) 内部代理包装器...
where wsl.exe >nul 2>&1
if %ERRORLEVEL% EQU 0 (
    wsl.exe -d Ubuntu-24.04 -- bash -c "if [ -f ~/.antigravity-server/patch_wsl_proxy.sh ]; then ~/.antigravity-server/patch_wsl_proxy.sh; fi"
)

echo.
echo [3/3] 正在自动检测并加固 Google Gemini 桌面端 ASAR 代理注入...
if exist "%LOCALAPPDATA%\Google\Gemini\patch_gemini.py" (
    python "%LOCALAPPDATA%\Google\Gemini\patch_gemini.py"
)

echo.
echo ========================================================
echo   [OK] Antigravity + Gemini + WSL 全环境加固完毕！
echo   点击桌面任意图标即可免 TUN 正常启动。
echo ========================================================
pause
```

#### 8.4.2 一键恢复官方出厂直连状态代码
```powershell
$sh = New-Object -ComObject WScript.Shell
$exe = "$env:LOCALAPPDATA\Programs\antigravity\Antigravity.exe"
$appDir = "$env:LOCALAPPDATA\Programs\antigravity"

$links = @(
  "$([System.Environment]::GetFolderPath('Desktop'))\Antigravity.lnk",
  "$env:APPDATA\Microsoft\Internet Explorer\Quick Launch\User Pinned\TaskBar\Antigravity.lnk",
  "$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Antigravity.lnk",
  "$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Antigravity\Antigravity.lnk"
)
foreach ($l in $links) {
  if (Test-Path $l) {
    $s = $sh.CreateShortcut($l)
    $s.TargetPath = $exe
    $s.Arguments = ""
    $s.IconLocation = "$exe,0"
    $s.WorkingDirectory = $appDir
    $s.Save()
    Write-Host "[OK] 已恢复官方默认: $l"
  }
}
Set-ItemProperty -Path "HKCU:\Software\Classes\antigravity\shell\open\command" -Name "(default)" -Value "`"$exe`" `"%1`""
Write-Host "[OK] 已恢复官方 URL 协议"
```

### 8.5 关键文件与日志速查清单

| 功能分类 | 关键路径 |
| :--- | :--- |
| **持久化代理与自愈目录** | `C:\Users\<username>\AppData\Local\antigravity-launcher\` |
| **中央 12 项闭环自愈引擎** | `%LOCALAPPDATA%\antigravity-launcher\reinforce.py` |
| **ASAR 协同与退出即愈守护** | `%LOCALAPPDATA%\antigravity-launcher\apply_asar_patches.ps1` |
| **版本定向问题追踪档案** | `%LOCALAPPDATA%\antigravity-launcher\known_issues_registry.json` |
| **零依赖原生保底脚本** | `%LOCALAPPDATA%\antigravity-launcher\reinforce.ps1` |
| **反重力主程序路径** | `%LOCALAPPDATA%\Programs\antigravity\Antigravity.exe` |
| **客户端日志目录** | `%APPDATA%\Antigravity\logs\`（`main.log`、`language_server.log`） |
| **ASAR 退出即愈守护日志** | `%LOCALAPPDATA%\antigravity-launcher\asar_patches_last_run.log` |
| **WSL 服务端核心目录** | `/home/<username>/.antigravity-server/bin/<version>/` |
| **WSL 自动扫描修复工具** | `/home/<username>/.antigravity-server/patch_wsl_proxy.sh` |
| **CLI 守护进程脚本** | `%LOCALAPPDATA%\agy\bin\agy_daemon_proxy.vbs` |
| **全界面汉化插件目录** | `%USERPROFILE%\.gemini\antigravity\scratch\antigravity2-cn\` |
| **顶部上下文查看器目录** | `%LOCALAPPDATA%\antigravity-context-viewer\` |
| **底部能量胶囊工具目录** | `%USERPROFILE%\.gemini\tools\` |
| **Gemini 独立客户端目录** | `%LOCALAPPDATA%\Google\Gemini\` |
| **Gemini 熔丝探测与补丁脚本** | `%LOCALAPPDATA%\Google\Gemini\patch_gemini.py` |
| **客户端定时任务配置** | `%USERPROFILE%\.gemini\config\sidecars\app\sidecar.json` |
| **配套对话自愈 Skill** | `%USERPROFILE%\.gemini\config\skills\antigravity-reinforce\SKILL.md` |
| **全局配置与 Sidecar 开关** | `%USERPROFILE%\.gemini\config\config.json` |
| **Clash Verge 遥测拦截脚本** | `%APPDATA%\io.github.clash-verge-rev.clash-verge-rev\profiles\Script.js` |

### 8.6 常见突发故障排查与应急急救手册 (FAQ)

#### Q1: 反重力桌面端切换到 WSL 模式后，窗口卡死 30 秒随后变成纯黑屏，无法进入？
- **根本原因**：
  1. 宿主机 Antigravity 发生了跨版本升级（例如 2.16 → 2.17 或 2.17 → 2.22.0），WSL 自动拉取了新版本目录（如 `~/.antigravity-server/bin/2.22.0/`）中的官方未包装裸程序 `language_server`；
  2. WSL 是非登录 Shell 唤起，未加载 `~/.bashrc`，新核心无代理直连 Google 被拦截，30 秒后 Electron 报 `ERR_TIMED_OUT` 并陷入黑屏；
  3. 首次启动失败后，该无代理的僵死进程仍在 WSL 后台驻留，占位端口。
- **应急急救（三步法，30 秒搞定）**：
  1. 终端执行加固自愈：`python "$env:LOCALAPPDATA\antigravity-launcher\reinforce.py"`
  2. 强杀僵死残留进程：`wsl.exe -d Ubuntu-24.04 -- pkill -9 -f language_server`
  3. 在黑屏窗口按下键盘 `Ctrl + R`（或 `Ctrl + Shift + R` 强制刷新），即可秒级加载进入。

#### Q2: 软件更新后，桌面或任务栏图标点击报错或无法联网？
- **根本原因**：
  官方升级安装程序重写了任务栏、开始菜单图标或注册表 URL Protocol。
- **应急急救**：
  在终端直接运行中央加固脚本：
  ```powershell
  python "$env:LOCALAPPDATA\antigravity-launcher\reinforce.py"
  ```
  该脚本内置增量状态感知机制，会自动巡检 Windows 6 大快捷方式、注册表网页授权协议、开机守护任务、WSL 内部所有版本包装器以及 Gemini 桌面端 ASAR 补丁。
  
  执行后将输出结构化看板：
  - ⚡ **【本次已加固 / 失效自愈项】**：精准列出本次被官方覆盖重置或失效的具体项（若全部正常则明确显示 0 项加固）；
  - 🟢 **【维持健康 / 原本正常项】**：列出保持加固状态、本次无需重复修改的正常项。

#### Q3: 补丁已经打好了，为什么刷新后依然提示 ERR_TIMED_OUT 或连接不上？
- **排查诊断树**：
  1. **检查宿主机 Clash 运行状态**：确保 Clash 正在后台运行且本地端口 `7890` 正常监听；
  2. **检查 WSL 内部 failover 代理服务**：WSL 内部需要转发代理 `failover_proxy.py`（监听 `127.0.0.1:7891` 转发至宿主机 `192.168.1.x:7890`），执行命令验证：
     ```bash
     wsl.exe -d Ubuntu-24.04 -- ps aux | grep failover_proxy
     wsl.exe -d Ubuntu-24.04 -- curl -x http://127.0.0.1:7891 -I https://www.google.com --connect-timeout 5
     ```
  3. **检查是否有僵死旧进程占用端口**：
     ```bash
     wsl.exe -d Ubuntu-24.04 -- pkill -9 -f language_server
     ```
     彻底清空后在前端重新 `Ctrl + R` 唤起。

#### Q4: 查看反重力桌面端与服务端的实时运行日志在何处？
- **Windows 端主进程与前端日志**：`%APPDATA%\Antigravity\logs\main.log`
- **Windows 端语言服务器日志**：`%APPDATA%\Antigravity\logs\language_server.log`
- **WSL 端目录**：`~/.antigravity-server/bin/<version>/`

#### Q5: Gemini 桌面端升级至 `app-1.21.1+` 后启动崩溃（错误码 `0x80000003`）？

- **根本原因**：Gemini 新版开启了 Electron `EnableEmbeddedAsarIntegrityValidation` 完整性校验熔丝，直接修改 `app.asar` 会导致签名校验失败闪退。
- **应急急救**：直接执行 `python "%LOCALAPPDATA%\Google\Gemini\patch_gemini.py"`，脚本检测到 Fuse 熔丝后会自动从 `app.asar.bak` 还原官方原版文件（输出 `[RESTORED_INTEGRITY]`），之后只需保持 Clash Verge 系统代理（`127.0.0.1:7890`）开启即可正常联网。

#### Q6: 定时巡检提示三大插件已更新，但界面还没有变化？

- **原因说明**：为了绝不打断你正在进行的对话或自动化任务，当 Antigravity 处于运行状态时，`reinforce.py` 会通过 `apply_asar_patches.ps1 -WaitForExit` 启动后台「退出即愈守护」。
- **生效方式**：
  - 正常关闭 Antigravity 客户端，后台守护会在 `1–2` 秒内自动完成 `app.asar` 无感注入，下次打开即生效；
  - 若想立即更新并重启客户端，可执行：`python "%LOCALAPPDATA%\antigravity-launcher\reinforce.py" --restart`；
  - 可随时查看执行记录：`%LOCALAPPDATA%\antigravity-launcher\asar_patches_last_run.log`。

#### Q7: 巡检报告提示 `play.googleapis.com` 遥测规则未生效或未能验证？

- **排查要点**：
  1. 检查 Clash Verge Rev 是否正常启动运行（`clash-verge.exe` 进程存在，且存在 `\\.\pipe\verge-mihomo-*` 命名管道）；
  2. 检查 `%APPDATA%\io.github.clash-verge-rev.clash-verge-rev\profiles\Script.js` 是否被手动覆写或禁用；
  3. 重新运行 `python "%LOCALAPPDATA%\antigravity-launcher\reinforce.py"`，脚本会自动补齐三层配置文件并重载 Mihomo 规则。
