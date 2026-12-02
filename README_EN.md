<div align="center">

<img src="docs/icon.svg" alt="Kiro Windows Autonomy" width="80" height="80" />

# Kiro Windows Autonomy

**Rule-driven user permissions for Kiro IDE, Windows 11 / PowerShell engineering steering rules, and an automated regression test suite.**

Eliminate probabilistic prompt fatigue — routine builds and read-only checks run silently, while credentials, OS directories, and destructive commands pause for explicit confirmation.

[![CI Tests](https://img.shields.io/github/actions/workflow/status/YOIMIYA66/kiro-windows-autonomy/ci.yml?branch=main&style=flat-square&label=CI&color=2ea043)](https://github.com/YOIMIYA66/kiro-windows-autonomy/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-3b82f6?style=flat-square)](LICENSE)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011%2024H2-1f232b?style=flat-square)](#installation--verification)
[![PowerShell](https://img.shields.io/badge/PowerShell-5.1%20%7C%207+-0078D4?style=flat-square)](#steering-rules)
[![Companion: AI-Net-Guard](https://img.shields.io/badge/Companion-AI--Net--Guard-059669?style=flat-square)](https://github.com/YOIMIYA66/AI-Net-Guard)

[简体中文](README.md) · **English**

[Advantages](#key-advantages) · [Decision Flow](#permission-decision-flow) · [Guarded Matrix](#what-is-guarded) · [Steering Rules](#steering-rules) · [AI-Net-Guard](#defense-in-depth-with-ai-net-guard) · [Install & Test](#installation--verification)

</div>

> [!IMPORTANT]
> **Scope & Intent**: This configuration is a **convenience guardrail against accidental agent actions**, NOT a security sandbox or OS security boundary. Pair it with OS permissions and kernel-level network isolation (such as [AI-Net-Guard](https://github.com/YOIMIYA66/AI-Net-Guard)) for real security boundaries.

---

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Zero-Interruption Routine Workflow</strong><br />
      Replaces noisy probabilistic <code>evaluate</code> prompts with an <code>all: allow</code> baseline so builds, unit tests, and <code>Get-*</code> diagnostics run silently.
    </td>
    <td width="50%" valign="top">
      <strong>Explicit Confirmation on Secrets &amp; Destructive Ops</strong><br />
      Guards SSH/AWS/<code>.env</code> credentials, OS folders, and destructive commands across <code>fs_read</code>, <code>fs_write</code>, and <code>shell</code> — including lowercase PowerShell mirrors to mitigate case-sensitivity bypasses.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>Windows / PowerShell Steering Hygiene</strong><br />
      Four modular <code>steering/*.md</code> files enforce PS 5.1 compatibility, UTF-8 BOM / ASCII <code>.bat</code> encodings, evidence-first debugging, and <code>PSScriptAnalyzer</code> checks.
    </td>
    <td width="50%" valign="top">
      <strong>9 Automated Regression Tests + CI Gate</strong><br />
      Every change to <code>permissions.yaml</code> is validated by <code>tests/test_permissions.py</code> and GitHub Actions CI so guardrails never silently regress.
    </td>
  </tr>
</table>

---

## Key Advantages

| Pain Point | Default Behavior | With Kiro Windows Autonomy |
| :--- | :--- | :--- |
| **Prompt Fatigue** | Probabilistic `evaluate` classifier interrupts builds and read-only checks | `all: allow` baseline keeps routine work silent, pausing only on high-risk actions |
| **Secret Boundaries** | Opaque classifier heuristics around credentials and OS folders | Explicit `fs_read` + `fs_write` `ask` lists guard keys, tokens, and core Windows paths |
| **Case Bypass Pitfall** | Case-sensitive `shell` rules miss lowercase `set-acl` when `Set-Acl *` is listed | Mirrors common PowerShell cmdlets in lowercase plus `cmd /c` / `/C` wrappers |
| **Windows Encoding** | Agents mix PS 7 syntax or write BOM-less UTF-8 scripts that break on CP936 | Enforces **PS 5.1**, **UTF-8 BOM / ASCII `.bat`**, and `PSScriptAnalyzer` verification |
| **Maintainability** | Hand-editing YAML rules can silently break glob matches | Protected by **9 `unittest` regression checks + GitHub Actions CI** |

---

## Permission Decision Flow

Kiro evaluates tool calls with **`deny > ask > allow > evaluate`** precedence. Routine actions pass silently while risky calls hit explicit `ask` rules:

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/archify-workflow-dark-en.png" />
    <source media="(prefers-color-scheme: light)" srcset="docs/archify-workflow-light-en.png" />
    <img src="docs/archify-workflow-light-en.png" alt="Kiro Windows Autonomy Permission Decision Flow" width="100%" />
  </picture>
</p>

<sub>Adapts automatically to light/dark themes · Open <a href="docs/kiro-workflow-en.html"><code>docs/kiro-workflow-en.html</code></a> locally for the interactive trace.</sub>

```powershell
# Runs silently (allow)
git status; git diff; git restore --staged .
go test ./...; pytest; Get-NetFirewallRule

# Pauses for confirmation (ask)
cat ~/.ssh/id_ed25519        # Reading private keys
remove-item -recurse ./src   # File deletion (lowercase bypass mitigated)
git reset --hard HEAD~1      # Discarding working-tree history
cmd /C "del /f /q *"         # Inline interpreter wrapper
```

---

## What Is Guarded

| Capability | Prompts for Confirmation (`ask`) | Runs Silently (`allow` / `exclude`) |
| :--- | :--- | :--- |
| **Read Secrets (`fs_read`)** | SSH / AWS / Kube / Docker credentials, `.env`, private keys/certs (`.pem`/`.key`/`.pfx`/`.p12`), Git & `gh` credentials | `.env.example`, regular source code and docs |
| **Write OS / Config (`fs_write`)** | All credential paths above, `~/.gitconfig`, `C:/Windows`, `Program Files`, `ProgramData` (plus optional protected dirs) | `.env.example`, workspace code (and e.g. `logs/**` if opted in) |
| **System & Net (`shell`)** | Destructive file ops (`rm` / `Remove-Item` / `robocopy /MIR`), disk/boot/power, registry/ACL (`Set-Acl` / `icacls`), services, firewall/DNS/route edits (incl. lowercase mirrors) | Read-only diagnostics (`Get-*`, `netsh ... show`, `reg query`), builds & tests |
| **Git & Wrappers (`shell`)** | `git reset --hard` / `clean` / `push --force` / `restore --worktree`, `taskkill` / `Stop-Process`, `RunAs`, `powershell -Command/-EncodedCommand`, `cmd /c` & `/C` | `git restore --staged *`, `git status` / `diff` / `commit` |

> [!WARNING]
> **Known Limitations (Not a Security Sandbox)**:
> - **Case-sensitivity**: Lowercase mirrors mitigate known all-lowercase bypasses, but Kiro's case-sensitive glob matching still leaves mixed-case variants (`sEt-aCl`) uncovered.
> - **Static text matching**: Inspects command text only; cannot audit script internals, aliased/full-path binaries, or variable indirection.
> - **Network isolation**: Per [Kiro's permissions docs](https://kiro.dev/docs/permissions/), `capability: all` **does not include `sandbox_network`**.

---

## Steering Rules

Four modular files under [`steering/`](steering/) enforce Windows-aware engineering discipline:

| File | Scope | Key Rules |
| :--- | :--- | :--- |
| [`engineering-principles.md`](steering/engineering-principles.md) | `always` | Evidence-first diagnosis; no swallowed errors (`catch {}`, `2>$null`); no faking tests; backup before editing configs |
| [`powershell-and-batch.md`](steering/powershell-and-batch.md) | `*.ps1` / `*.bat` | Enforces **PowerShell 5.1** compatibility; UTF-8 BOM for `.ps1`, ASCII+CRLF for `.bat`; `PSScriptAnalyzer` on every edit |
| [`windows-environment.md`](steering/windows-environment.md) | `always` | Prohibits wrapping commands in `pwsh -Command` / `cmd /c`; CP936 console guidance; read-only firewall/proxy boundaries |
| [`personal-preferences.md`](steering/personal-preferences.md) | `always` | Simplified Chinese replies (keeping code/paths verbatim); plan before ≥3 files or system edits; verification report format |

<details>
<summary><strong>View built-in PowerShell verification commands from <code>powershell-and-batch.md</code></strong></summary>

```powershell
# 1. Syntax parse check
$errs = $null
[void][System.Management.Automation.Language.Parser]::ParseFile('<file>', [ref]$null, [ref]$errs)
$errs

# 2. Lint and PowerShell 5.1 / 7.0 compatibility check
Invoke-ScriptAnalyzer -Path '<file>' -Severity Warning,Error
Invoke-ScriptAnalyzer -Path '<file>' -Settings @{
    IncludeRules = @('PSUseCompatibleSyntax')
    Rules = @{ PSUseCompatibleSyntax = @{ Enable = $true; TargetVersions = @('5.1', '7.0') } }
}
```

</details>

---

## Defense-in-Depth with AI-Net-Guard

Since `permissions.yaml` inspects Kiro-level command text only, pairing it with **[AI-Net-Guard](https://github.com/YOIMIYA66/AI-Net-Guard)** (zero-resident Windows 11 kernel WFP static firewall & DNS/IPv6 leak shield) provides real kernel-level network enforcement alongside TUN proxies. Uncomment these lines under `fs_write` in [`settings/permissions.yaml`](settings/permissions.yaml) to guard its runtime folder:

```yaml
      - "C:/AI-Net-Guard/**"
    exclude:
      - "**/.env.example"
      - "C:/AI-Net-Guard/logs/**"
```

---

## Installation & Verification

### Option A: One-Shot AI Setup Prompt

<details open>
<summary><strong>Copy this prompt to Kiro or another local coding agent</strong></summary>

```text
Please install and adapt https://github.com/YOIMIYA66/kiro-windows-autonomy for my Windows machine:
1. Back up my existing `%USERPROFILE%\.kiro\settings` and `steering` folders as `.bak-YYYYMMDD`.
2. Clone the repo and install `settings/permissions.yaml` and `steering/*.md` into `%USERPROFILE%\.kiro\`.
3. Inspect my actually installed toolchain (Git/Go/Python/Node/etc.) to customize `windows-environment.md` (no missing tools or secrets), confirm any extra protected directories and reply-language preference with me, and remind me about `${CONTEXT7_API_KEY}` first-use approval if using MCP.
4. Run `python -B -m unittest discover -s tests -v`, validate the installed YAML syntax, and report backup paths, changed files, and test results.
```

</details>

<details>
<summary><strong>Option B: Manual PowerShell Installation &amp; Regression Tests</strong></summary>

```powershell
# 1. Back up existing configuration with timestamp
$kiroDir = "$env:USERPROFILE\.kiro"
$stamp = Get-Date -Format "yyyyMMdd-HHmmss"
if (Test-Path "$kiroDir\settings") { Copy-Item -Recurse "$kiroDir\settings" "$kiroDir\settings.bak-$stamp" }
if (Test-Path "$kiroDir\steering") { Copy-Item -Recurse "$kiroDir\steering" "$kiroDir\steering.bak-$stamp" }

# 2. Clone and install
git clone https://github.com/YOIMIYA66/kiro-windows-autonomy.git
cd kiro-windows-autonomy
New-Item -ItemType Directory -Force -Path "$kiroDir\settings", "$kiroDir\steering" | Out-Null
Copy-Item .\settings\permissions.yaml "$kiroDir\settings\permissions.yaml"
Copy-Item .\steering\*.md "$kiroDir\steering\"

# 3. Run all 9 regression tests (requires PyYAML)
python -m pip install pyyaml
python -B -m unittest discover -s tests -v
```

After installing, tailor `windows-environment.md` to your local toolchain and protected directories. See [`settings/mcp.example.json`](settings/mcp.example.json) for env-var MCP setup and [`settings/kiroignore.example`](settings/kiroignore.example) for ignoring local sensitive files.

</details>

---

## License

Released under the [MIT License](LICENSE).
