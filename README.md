<div align="center">

<img src="docs/icon.svg" alt="Kiro Windows Autonomy" width="80" height="80" />

# Kiro Windows Autonomy

**规则驱动的 Kiro IDE 用户级权限护栏、Windows 11 / PowerShell 工程规范与自动化回归测试套件。**

告别概率弹窗疲劳——日常构建与只读排查零打扰放行，关键凭据、系统目录与破坏性命令精准确认。

[![CI Tests](https://img.shields.io/github/actions/workflow/status/YOIMIYA66/kiro-windows-autonomy/ci.yml?branch=main&style=flat-square&label=CI&color=2ea043)](https://github.com/YOIMIYA66/kiro-windows-autonomy/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-3b82f6?style=flat-square)](LICENSE)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011%2024H2-1f232b?style=flat-square)](#手动安装与验证)
[![PowerShell](https://img.shields.io/badge/PowerShell-5.1%20%7C%207+-0078D4?style=flat-square)](#steering-工程规范)
[![Companion: AI-Net-Guard](https://img.shields.io/badge/Companion-AI--Net--Guard-059669?style=flat-square)](https://github.com/YOIMIYA66/AI-Net-Guard)

**简体中文** · [English](README_EN.md)

[核心优势](#核心优势) · [权限决策流](#权限决策流) · [拦截清单](#拦截与放行清单) · [Steering 规范](#steering-工程规范) · [联动 AI-Net-Guard](#搭配-ai-net-guard-联动防护) · [安装与测试](#安装与验证)

</div>

> [!IMPORTANT]
> **定位边界**：本配置是**防误操作的便利性护栏（convenience guardrail）**，而非系统级安全沙箱或硬隔离边界。系统层网络隔离请搭配操作系统权限与内核防火墙（如 [AI-Net-Guard](https://github.com/YOIMIYA66/AI-Net-Guard)）。

---

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>日常开发零打扰放行</strong><br />
      以 <code>all: allow</code> 替代高频误报的概率分类器（<code>evaluate</code>），构建、单测与 <code>Get-*</code> 只读诊断全程静默执行。
    </td>
    <td width="50%" valign="top">
      <strong>凭据、系统盘与高危命令显式刹车</strong><br />
      通过 <code>fs_read</code> / <code>fs_write</code> / <code>shell</code> 显式 <code>ask</code> 清单守护 SSH/AWS/<code>.env</code> 密钥、系统目录与破坏性命令，并内置常见 PowerShell 小写镜像缓解绕过。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>Windows / PowerShell 工程规范</strong><br />
      4 份模块化 <code>steering/*.md</code> 强制兼容 PS 5.1、UTF-8 BOM / ASCII <code>.bat</code>、先取证后修 Bug 与 <code>PSScriptAnalyzer</code> 校验。
    </td>
    <td width="50%" valign="top">
      <strong>9 项回归测试 + CI 自动守门</strong><br />
      每次修改 <code>permissions.yaml</code> 均可通过 <code>tests/test_permissions.py</code> 与 GitHub Actions CI 自动验证规则语法与拦截命中。
    </td>
  </tr>
</table>

---

## 核心优势

| 痛点 | 默认行为 | 使用 Kiro Windows Autonomy 后 |
| :--- | :--- | :--- |
| **弹窗疲劳** | `evaluate` 概率分类器频繁打断构建与只读排查 | 基线 `all: allow` 实现日常开发静默放行，仅高危动作刹车确认 |
| **凭据与系统边界** | 敏感文件与 OS 目录边界不透明 | `fs_read` + `fs_write` 显式 `ask` 清单守护密钥、Token 与系统目录 |
| **大小写绕过** | `shell` 规则区分大小写，`Set-Acl *` 漏拦小写 `set-acl` | 内置常用 PowerShell 全小写镜像与 `cmd /c` / `/C` 拦截 |
| **Windows 编码踩坑** | AI 写出 PS 7 语法或无 BOM 中文脚本，CP936 下乱码报错 | 强制兼容 **PS 5.1**、**UTF-8 BOM / ASCII `.bat`**，并跑 `PSScriptAnalyzer` |
| **规则可维护性** | 手改 YAML 后难以及时发现匹配失效 | 自带 **9 项 `unittest` 回归测试 + GitHub Actions CI** 自动守护 |

---

## 权限决策流

Kiro 按 **`deny > ask > allow > evaluate`** 优先级裁决工具调用。常规动作走基线放行，高危路径由显式 `ask` 规则接管：

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/archify-workflow-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="docs/archify-workflow-light.png" />
    <img src="docs/archify-workflow-light.png" alt="Kiro Windows Autonomy 权限决策流" width="100%" />
  </picture>
</p>

<sub>自动适配深色 / 浅色模式 · 本地浏览器可打开 <a href="docs/kiro-workflow-zh.html"><code>docs/kiro-workflow-zh.html</code></a> 查看完整交互式链路图。</sub>

```powershell
# 全程静默放行（allow）
git status; git diff; git restore --staged .
go test ./...; pytest; Get-NetFirewallRule

# 命中高危规则，弹窗确认（ask）
cat ~/.ssh/id_ed25519        # 读取私钥凭据
remove-item -recurse ./src   # 删除文件（含小写镜像缓解）
git reset --hard HEAD~1      # 抹除工作区历史
cmd /C "del /f /q *"         # 内联解释器包装调用
```

---

## 拦截与放行清单

| 能力维度 | 弹窗确认 (`ask`) | 静默放行 (`allow` / `exclude`) |
| :--- | :--- | :--- |
| **读取凭据 (`fs_read`)** | SSH / AWS / Kube / Docker 凭据、`.env`、私钥证书（`.pem`/`.key`/`.pfx`/`.p12`）、Git 与 `gh` 凭据 | `.env.example`、常规项目源码与文档 |
| **写入系统 (`fs_write`)** | 上述凭据、`~/.gitconfig`、`C:/Windows`、`Program Files`、`ProgramData`（及可选受保护目录） | `.env.example`、工作区源码（可按需放开 `logs/**`） |
| **系统与网络 (`shell`)** | 文件销毁（`rm` / `Remove-Item` / `robocopy /MIR`）、磁盘与关机、注册表/ACL（`Set-Acl` / `icacls`）、服务与防火墙/DNS/路由修改（含常见小写镜像） | `Get-*`、`netsh ... show`、`reg query` 等只读诊断与构建测试 |
| **Git 与包装 (`shell`)** | `git reset --hard` / `clean` / `push --force` / `restore --worktree`、`taskkill` / `Stop-Process`、`RunAs`、`powershell -Command/-EncodedCommand`、`cmd /c` & `/C` | `git restore --staged *`、`git status` / `diff` / `commit` |

> [!WARNING]
> **已知局限（非安全沙箱）**：
> - **大小写限制**：小写镜像仅缓解已知全小写绕过；因匹配器区分大小写，混合大小写变体（如 `sEt-aCl`）仍可能漏网。
> - **静态文本匹配**：仅检查命令字符串，无法审计脚本文件内部、别名/绝对路径调用或变量间接传参。
> - **网络隔离独立**：按 [Kiro 权限文档](https://kiro.dev/docs/permissions/)，`capability: all` **不包含 `sandbox_network`**。

---

## Steering 工程规范

[`steering/`](steering/) 下的四份规范共同约束 AI 在 Windows 环境下的编码、排障与交付习惯：

| 规范文件 | 生效范围 | 核心约束 |
| :--- | :--- | :--- |
| [`engineering-principles.md`](steering/engineering-principles.md) | `always` | 先复现取证再修 Bug；禁止空 `catch {}` / `2>$null` 吞错；禁止改测试凑通过；改配置前先备份 |
| [`powershell-and-batch.md`](steering/powershell-and-batch.md) | `*.ps1` / `*.bat` | 默认兼容 **PowerShell 5.1**；规范 `.ps1` UTF-8 BOM 与 `.bat` ASCII+CRLF；改动后跑 `PSScriptAnalyzer` |
| [`windows-environment.md`](steering/windows-environment.md) | `always` | 禁止用 `pwsh -Command` / `cmd /c` 包装命令；CP936 乱码排查；防火墙与代理目录只读红线 |
| [`personal-preferences.md`](steering/personal-preferences.md) | `always` | 简体中文回复（保留路径与代码）；改动 ≥3 个文件或系统设置前先出方案；结项附验证证据 |

<details>
<summary><strong>查看 <code>powershell-and-batch.md</code> 内置的 PowerShell 语法与兼容性校验命令</strong></summary>

```powershell
# 1. 语法解析检查
$errs = $null
[void][System.Management.Automation.Language.Parser]::ParseFile('<file>', [ref]$null, [ref]$errs)
$errs

# 2. Lint 与 PowerShell 5.1 / 7.0 双版本兼容性检查
Invoke-ScriptAnalyzer -Path '<file>' -Severity Warning,Error
Invoke-ScriptAnalyzer -Path '<file>' -Settings @{
    IncludeRules = @('PSUseCompatibleSyntax')
    Rules = @{ PSUseCompatibleSyntax = @{ Enable = $true; TargetVersions = @('5.1', '7.0') } }
}
```

</details>

---

## 搭配 AI-Net-Guard 联动防护

`permissions.yaml` 仅管控应用层命令文本；在 Windows 11 搭配 TUN 代理时，推荐配合 **[AI-Net-Guard](https://github.com/YOIMIYA66/AI-Net-Guard)**（零驻留内核 WFP 静态防火墙与 DNS/IPv6 防泄漏盾）形成应用层 + 内核层纵深防护。在 [`settings/permissions.yaml`](settings/permissions.yaml) 的 `fs_write` 中取消注释即可保护防火墙脚本不被 AI 擅改：

```yaml
      - "C:/AI-Net-Guard/**"
    exclude:
      - "**/.env.example"
      - "C:/AI-Net-Guard/logs/**"
```

---

## 安装与验证

### 方式 A：复制提示词让 AI 自动备份并安装

<details open>
<summary><strong>一键安装提示词（复制给 Kiro 或其他本地 AI 助手）</strong></summary>

```text
请帮我安装并适配 https://github.com/YOIMIYA66/kiro-windows-autonomy 的 Kiro Windows 配置：
1. 先将我现有的 `%USERPROFILE%\.kiro\settings` 和 `steering` 备份为 `.bak-YYYYMMDD`。
2. 克隆该仓库，安装 `settings/permissions.yaml` 和 `steering/*.md` 到 `%USERPROFILE%\.kiro\`。
3. 检测我本机实际安装的工具链（Git/Go/Python/Node 等）并定制 `windows-environment.md`（勿写入密钥或缺失工具），向我确认是否需要保护特定服务目录及回复语言偏好；如用到 MCP，提醒我 `${CONTEXT7_API_KEY}` 的首次审批提示。
4. 运行 `python -B -m unittest discover -s tests -v` 并校验安装后的 YAML 语法，最后向我汇报备份路径、改动文件与测试结果。
```

</details>

<details>
<summary><strong>方式 B：PowerShell 手动安装、目录结构与本地回归测试</strong></summary>

```powershell
# 1. 带时间戳备份原有配置
$kiroDir = "$env:USERPROFILE\.kiro"
$stamp = Get-Date -Format "yyyyMMdd-HHmmss"
if (Test-Path "$kiroDir\settings") { Copy-Item -Recurse "$kiroDir\settings" "$kiroDir\settings.bak-$stamp" }
if (Test-Path "$kiroDir\steering") { Copy-Item -Recurse "$kiroDir\steering" "$kiroDir\steering.bak-$stamp" }

# 2. 克隆并安装
git clone https://github.com/YOIMIYA66/kiro-windows-autonomy.git
cd kiro-windows-autonomy
New-Item -ItemType Directory -Force -Path "$kiroDir\settings", "$kiroDir\steering" | Out-Null
Copy-Item .\settings\permissions.yaml "$kiroDir\settings\permissions.yaml"
Copy-Item .\steering\*.md "$kiroDir\steering\"

# 3. 运行 9 项权限规则回归测试（需 PyYAML）
python -m pip install pyyaml
python -B -m unittest discover -s tests -v
```

安装后按本机环境更新 `windows-environment.md` 中的工具链与受保护目录；如需 MCP 环境变量模板或敏感文件忽略模板，可参考 [`settings/mcp.example.json`](settings/mcp.example.json) 与 [`settings/kiroignore.example`](settings/kiroignore.example)。

</details>

---

## 开源许可证

本项目基于 [MIT License](LICENSE) 开源。
