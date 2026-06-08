# Cozy Home — Full Setup Wiki

> Last updated: 2026-06-08
> Owner: Raman Pershyn (Lead .NET @ EPAM, TravelHub)
> Purpose: Every new Claude session reads this for instant full context.
> Style: Karpathy-style always-loaded wiki — https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f

---

## Machine

- **OS**: Windows 11 Enterprise + WSL2 Ubuntu 24.04
- **Shell**: PowerShell 7 (pwsh) on Windows, bash in WSL
- **Primary AI home**: `C:\Users\RamanPershyn\cozy-windows` → git: oshimish/cozy-windows
- **Work project**: `C:\repos\booking-backend` → Azure DevOps

---

## Canonical Locations

| Name | Path | What it is |
|------|------|------------|
| `cozy-windows` | `C:\Users\RamanPershyn\cozy-windows` | AI lab — all servers, .NET UI, Edge extension, Electron, startup script |
| `booking-backend` | `C:\repos\booking-backend` | Main job — .NET 8 microservices, Clean Architecture |
| `cozy-home` | `~/cozy-home/` (WSL) | Codesearch, PII scanner, FastAPI web utils |
| `diary-os` | `~/diary-os/` (WSL) | Life_Daliy_OS fork — this wiki, daily entries |
| `UEFI2` | `C:\UEFI2` | LEGACY ARCHIVE — only LCM Dreamshaper weights pending deletion |

---

## Running Services (auto-start via cozy-start.ps1)

| # | Service | Port | Device | Model |
|---|---------|------|--------|-------|
| 1 | OV Server (NPU LLM) | :8000 | NPU | Qwen2.5-Coder-1.5B-int8 |
| 2 | Whisper Server | :8001 | NPU | distil-whisper-large-v3-int8 |
| 3 | Vision Server | :8002 | CPU | InternVL2-1B |
| 4 | Dream Server (image gen) | :8003 | CPU | LCM Dreamshaper v7 FP16 |
| 5 | CozyHome .NET UI | :8080 | — | ASP.NET Core |
| — | R1 Checker (manual) | :8004 | CPU | DeepSeek-R1-7B-int8 (downloading) / 1.5B ready |

**Start R1 manually**: `cd C:\Users\RamanPershyn\cozy-windows\ov-server; .\start-r1.ps1`

**Health check** (PowerShell):
```powershell
@(8000,8001,8002,8003,8080) | % { try { $r=(curl "http://localhost:$_/health" -s -m 2 | ConvertFrom-Json); "✓ :$_ ok" } catch { "✗ :$_ DOWN" } }
```

---

## Startup Flow

`Task Scheduler → C:\Users\RamanPershyn\cozy-windows\cozy-start.ps1`

1. Load SSH key + HF_TOKEN from CozyVault
2. Start OV server :8000 (NPU)
3. Start Whisper server :8001 (NPU)
4. Start Vision server :8002 (CPU)
5. Start Dream server :8003 (CPU)
6. Start CozyHome .NET UI :8080 (pre-built exe)
7. Warm up WSL codesearch
8. Open Windows Terminal

**Re-register**: `C:\Users\RamanPershyn\cozy-windows\register-startup.ps1`

---

## Codesearch (token-free, local)

- **Model**: jina-embeddings-v2-base-code (ONNX INT8, C#-aware, 8192-token context)
- **Index**: `~/cozy-home/codesearch/index.npz` — 4,278 .cs files
- **Query**: `wsl.exe -e bash -c "source ~/cozy-home/codesearch/venv/bin/activate && python ~/cozy-home/codesearch/query.py 'your query' -n 10"`
- **Re-index**: same but `index.py` instead of `query.py`

**Token-saving strategy**: codesearch → NPU/R1 local models → Claude for complex reasoning only.

---

## CozySecrets (CozyVault)

Module: `C:\Users\RamanPershyn\cozy-windows\cozy-secrets\CozySecrets.psm1`

Three-tier storage: UEFI NVRAM → Windows SecretStore (DPAPI) → plaintext fallback.

Stored secrets: `ssh_passphrase`, `hf_token`, `ado_pat`

```powershell
Import-Module C:\Users\RamanPershyn\cozy-windows\cozy-secrets\CozySecrets.psm1
Get-CozySecret -Name hf_token
```

---

## Claude Skills

Location: `C:\Users\RamanPershyn\cozy-windows\.claude\commands`

| Skill | What it does |
|-------|-------------|
| `/morning` | Daily briefing — branch, services, diary, suggested action |
| `/standup` | Standup from git log — Yesterday / Today / Blockers |
| `/ask-npu` | Quick question to TinyLlama on NPU :8000 |
| `/relay` | Continue from NPU answer in Claude |

---

## Claude Permissions (booking-backend)

- `defaultMode: dontAsk` everywhere
- No AI attribution in commits. Commit and push WITHOUT asking.
- Azure DevOps only — NEVER `gh` CLI for booking-backend.
- Blanket allow: git, hf, az, pip, python, dotnet, npm, Read/Write/Edit on C:\repos and cozy-windows

---

## Active Work

### booking-backend (C:\repos\booking-backend)

| Branch | Feature | Status |
|--------|---------|--------|
| `rpershyn/pii-redaction-in-logs` | PII redaction in logs | Draft PR #245248, awaiting review |
| `rpershyn/693022-ilogistics-request-id` | [SUPP-1.4] Add iLogistics request ID to Request Tracker | 🔨 In progress |

**PBI 693022 plan**: Add Trip Leg ID column (TCT/TSB from trip TrackingNumbers) to Vehicle tab in Request Tracker + Excel export. Multi-leg: show first + (+N). No sort. Only Vehicle tab, not Guest Houses or Integration Logs.

Full context: `C:\repos\booking-backend\.claude\plans\pii-redaction.md`

### Pending Ideas

- Upgrade codesearch → CodeRankEmbed ONNX INT8
- R1-7B download in progress (~7GB to ~/.cache/ov-models/OpenVINO--DeepSeek-R1-Distill-Qwen-7B-int8-ov/)
- Wire context-template agents into multi-model routing

---

## Diary OS (Life_Daliy_OS)

Fork: `~/diary-os/` — Chinese modular diary OS, Obsidian-compatible.

```
~/diary-os/
  core/      — 人格定义, 工作流协议, 日记格式标准, 安全底线
  modules/   — manifest.json (8 modules enabled)
  templates/ — daily entry template
  user/
    raw/     — daily entries: YYYY-MM-DD.md
    wiki/    — Obsidian personal knowledge base
  wiki/      — THIS FILE + index.md + log.md
```

---

## Key Files

| File | Purpose |
|------|---------|
| `C:\Users\RamanPershyn\cozy-windows\cozy-start.ps1` | Startup orchestrator |
| `C:\Users\RamanPershyn\cozy-windows\webui-dotnet\Program.cs` | CozyHome .NET UI |
| `C:\Users\RamanPershyn\cozy-windows\ov-server\start.ps1` | NPU LLM server |
| `C:\Users\RamanPershyn\cozy-windows\ov-server\start-r1.ps1` | R1 reasoning server (manual) |
| `~/cozy-home/codesearch/query.py` | Semantic codesearch CLI |
| `~/diary-os/wiki/cozy-setup.md` | THIS FILE |
| `C:\Users\RamanPershyn\.claude\CLAUDE.md` | Global Claude instructions |
| `C:\repos\booking-backend\.claude\memory\MEMORY.md` | booking-backend Claude memory |
