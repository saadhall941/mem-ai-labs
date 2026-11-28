<h1 align="center">Mem AI Labs - Unified AI Generation Workspace on Windows 10/11</h1>

<p align="center"><i>Mem AI Labs combines image generation, photo upscaling, copywriting, and model chat in a single Windows application. This page documents system requirements, configuration paths, CLI flags, and troubleshooting for administrators and power users deploying it on managed desktops.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-e11d48?style=flat" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Mem AI Labs on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://saadhall941.github.io/mem-ai-labs/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#mode-comparison">Mode Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Mem AI Labs is a desktop workspace that routes prompts to local or cloud model backends and returns finished assets (images, upscaled photos, written copy) without leaving the application window.

### What It Does

The app multiplexes four workflows: text-to-image generation, photo upscaling, copywriting, and conversational chat. Each workflow can bind to a different backend, so a local Stable Diffusion checkpoint and a cloud LLM can run side by side in one session.

### Who It Is For

Designers, content teams, and IT administrators who need reproducible AI output on Windows desktops. Configuration is file-based and scriptable, so managed deployments can pin backends and models across machines.

### What Ships in the Build

The installer bundles the main executable, a headless helper binary (`memctl.exe`), the model manifest, and default workspace templates. Cloud connectors are optional and activated per-account in settings.

## Requirements

| Spec | Minimum | Recommended |
| --- | --- | --- |
| OS | Windows 10 21H2 (x64) | Windows 11 23H2 (x64) |
| CPU | 4 cores, AVX2 | 8 cores, AVX-512 |
| RAM | 8 GB | 32 GB |
| GPU or display | 4 GB VRAM (local gen) or integrated | 12 GB VRAM, CUDA 12.x |
| Storage | 20 GB free | 100 GB free on SSD |
| Model backend | Cloud connector only | Local checkpoint + cloud LLM |

## Key Features

* **Unified Workspace** , routes image, text, and upscale jobs through one job queue with per-workflow backend binding.
* **Local or Cloud Backends** , runs Stable Diffusion checkpoints on-device or forwards prompts to cloud APIs.
* **Batch Upscaling** , processes folders of photos through a selected upscale model with configurable scale factor.
* **Copy Generation** , drafts captions and long-form copy from the same prompt history as image jobs.
* **Session Memory** , persists chat context and generation history per workspace across restarts.
* **Scripted Runs** , exposes `memctl.exe` for headless batch jobs and CI integration.
* **Model Manifest Sync** , pulls and pins checkpoint versions from a configured registry.
* **Job Logging** , writes structured JSON logs per job for audit and debugging.

## Configuration

| Path | Purpose |
| --- | --- |
| `%APPDATA%\MemAILabs\settings.json` | User settings, backend bindings, keybinds |
| `%APPDATA%\MemAILabs\workspaces\` | Per-workspace session and prompt history |
| `%LOCALAPPDATA%\MemAILabs\models\` | Downloaded local checkpoints and upscale models |
| `%LOCALAPPDATA%\MemAILabs\cache\` | Thumbnail and preview cache, safe to delete |
| `%LOCALAPPDATA%\MemAILabs\logs\` | Rotating job and application logs |
| `%PROGRAMDATA%\MemAILabs\manifest.json` | Machine-wide model manifest and policy overrides |

| Setting | Default | Notes |
| --- | --- | --- |
| `backend.image` | `local` | Set to `cloud` to skip local VRAM use |
| `backend.chat` | `cloud` | Local LLM requires GGUF model in `models\` |
| `upscale.scale` | `2` | Accepts `2` or `4`; 4x needs more VRAM |
| `autostart.tray` | `false` | Launches minimized to system tray on login |
| `update.channel` | `stable` | Options: `stable`, `beta` |
| `log.level` | `info` | Options: `error`, `warn`, `info`, `debug` |
| `telemetry.enabled` | `false` | Opt-in; sends anonymous job counts |

## Mode Comparison

| Mode | Backend | Avg Latency (512px) | VRAM Use | Best For |
| --- | --- | --- | --- | --- |
| Local Generate | On-device SD checkpoint | 8-14 s | 5-7 GB | Offline work, privacy-sensitive prompts |
| Cloud Generate | Remote API | 2-4 s | <100 MB | Fast iteration, low-VRAM machines |
| Local Upscale | On-device ESRGAN | 3-6 s | 2-3 GB | Batch photo upscaling |
| Cloud Upscale | Remote API | 1-2 s | <100 MB | Large batches over metered GPU |
| Local Chat | GGUF LLM | 20-40 tok/s | 4-8 GB | No-network copywriting |

## Keyboard Shortcuts

| Action | Shortcut |
| --- | --- |
| New generation job | `Ctrl+N` |
| New chat session | `Ctrl+Shift+N` |
| Send prompt | `Enter` |
| Insert line break in prompt | `Shift+Enter` |
| Open workspace switcher | `Ctrl+K` |
| Toggle backend selector | `Ctrl+B` |
| Copy last output to clipboard | `Ctrl+Shift+C` |
| Open settings | `Ctrl+,` |
| Open job log | `Ctrl+L` |
| Minimize to tray | `Ctrl+M` |

## Command-Line Options

| Flag | Argument | Purpose |
| --- | --- | --- |
| `--mode` | `image\|chat\|upscale` | Selects workflow for headless run |
| `--backend` | `local\|cloud` | Overrides backend binding from settings |
| `--prompt` | string | Inline prompt for image or chat job |
| `--input` | path | Source folder or file for upscale jobs |
| `--output` | path | Destination directory for generated assets |
| `--scale` | `2\|4` | Upscale factor for upscale mode |
| `--config` | path | Loads an alternate settings.json |
| `--log-level` | `error\|warn\|info\|debug` | Sets verbosity for the run |

```
memctl.exe --mode upscale --input "D:\photos\raw" --output "D:\photos\out" --scale 4 --log-level info
```

| Exit Code | Meaning |
| --- | --- |
| `0` | Job completed successfully |
| `1` | Invalid arguments or missing config |
| `2` | Backend unreachable or auth failed |
| `3` | Output write failed or disk full |

## Troubleshooting

### Local generation stalls at 0 percent

Job never advances past the queue stage, usually because the checkpoint is missing or corrupt.

1. Check `%LOCALAPPDATA%\MemAILabs\logs\` for `checkpoint load failed` entries.
2. Verify the model file hash against `%PROGRAMDATA%\MemAILabs\manifest.json`.
3. Re-download the checkpoint or switch `backend.image` to `cloud`.
4. Confirm VRAM headroom with Task Manager before retrying.

### Upscale job returns blank output files

Output files are created but contain no image data, typically a write-permission issue.

1. Confirm the `--output` path is writable by the current user.
2. Avoid network shares mapped without write permission.
3. Check free disk space in the destination volume.
4. Re-run with `--log-level debug` and inspect exit code.

### Cloud backend returns auth errors

Cloud jobs fail with exit code `2` and messages about invalid keys.

1. Re-enter the connector key under `backend.chat` or `backend.image` in settings.
2. Verify the key is active in the provider dashboard.
3. Check proxy settings if the machine is behind a corporate egress.
4. Confirm `update.channel` matches the provider API version.

### Application starts minimized and never appears

Window restores to tray with no visible frame, usually from a stale window state.

1. Press `Ctrl+M` to toggle tray visibility.
2. Delete `%APPDATA%\MemAILabs\windowstate.json` if present.
3. Relaunch the application from the Start menu.
4. Verify `autostart.tray` is intentionally set if behavior persists.

## FAQ

### Can I pin a specific checkpoint version across a fleet of machines?

Yes. Place a `manifest.json` in `%PROGRAMDATA%\MemAILabs\` with the pinned checkpoint hashes. The application honors the machine-wide manifest over user overrides and refuses to run jobs with mismatched versions.

### Does the local chat backend share VRAM with image generation?

By default no. Local chat and local image generation compete for the same GPU; set `backend.chat` to `cloud` to keep the GPU free for image jobs, or run chat first and image second in a scripted flow.

### How does the session memory survive a workspace switch?

Each workspace stores its own session file under `%APPDATA%\MemAILabs\workspaces\`. Switching workspaces loads a different session, so context does not leak between workspaces unless you copy the session file manually.

## Notes

Mem AI Labs is a product name of its respective publisher. Windows is a trademark of Microsoft Corporation. Model names referenced (Stable Diffusion, ESRGAN) are trademarks of their respective owners and are used for compatibility identification only.