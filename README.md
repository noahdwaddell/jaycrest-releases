<p align="center">
  <img src="assets/hero-banner-v2.svg" alt="Jaycrest — Hybrid Local & Cloud AI Workspace, by Ellijay Labs" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/noahdwaddell/jaycrest-releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/noahdwaddell/jaycrest-releases?style=for-the-badge&color=3B82F6&label=Release" alt="Latest Release" />
  </a>
  <a href="https://github.com/noahdwaddell/jaycrest-releases/releases">
    <img src="https://img.shields.io/github/downloads/noahdwaddell/jaycrest-releases/total?style=for-the-badge&color=10B981&label=Total%20Downloads" alt="Total Downloads" />
  </a>
  <img src="https://img.shields.io/badge/Platforms-Win%20%E2%80%A2%20Mac%20%E2%80%A2%20Linux-24C8DB?style=for-the-badge&logo=tauri&logoColor=white&labelColor=1E293B" alt="Platforms" />
  <img src="https://img.shields.io/badge/Local%20%2B%20Cloud-No%20Telemetry-0F172A?style=for-the-badge&labelColor=334155" alt="Local + Cloud, No Telemetry" />
</p>

<p align="center">
  <strong>One desktop AI workspace for cloud &amp; local.</strong><br />
  Connect frontier models across 11 BYOK cloud providers (many with free tiers) or run local LLMs &amp; image generation on everyday hardware — no Ollama, LM Studio, or Python setup required.<br />
  Switch seamlessly between cloud and local, or let <strong>Flock</strong> route every task automatically.
</p>

<p align="center">
  <a href="https://github.com/noahdwaddell/jaycrest-releases/releases/latest"><strong>⬇ Download Latest Release</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/noahdwaddell/jaycrest-releases/releases/tag/v0.3.1"><strong>📋 v0.3.1 Release Notes</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://buy.stripe.com/4gMaEW93E13i1NM96r8Ra06"><strong>⭐ Get Jaycrest Pro ($39 Launch)</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://ellijaylabs.com"><strong>🌐 Ellijay Labs</strong></a>
</p>

---

## Download `v0.3.1`

| Platform | Package | Architecture | Notes |
| --- | --- | --- | --- |
| **Windows** | [`Jaycrest_0.3.1_x64-setup.exe`](https://github.com/noahdwaddell/jaycrest-releases/releases/download/v0.3.1/Jaycrest_0.3.1_x64-setup.exe) | x64 | **Recommended** NSIS installer |
| **Windows** | [`Jaycrest_0.3.1_x64_en-US.msi`](https://github.com/noahdwaddell/jaycrest-releases/releases/download/v0.3.1/Jaycrest_0.3.1_x64_en-US.msi) | x64 | Enterprise MSI installer |
| **macOS** | [`Jaycrest_0.3.1_aarch64.dmg`](https://github.com/noahdwaddell/jaycrest-releases/releases/download/v0.3.1/Jaycrest_0.3.1_aarch64.dmg) | Apple Silicon | **Unsigned preview** (Metal) |
| **Linux** | [`Jaycrest_0.3.1_amd64.AppImage`](https://github.com/noahdwaddell/jaycrest-releases/releases/download/v0.3.1/Jaycrest_0.3.1_amd64.AppImage) | x86_64 | Portable AppImage (Vulkan) |
| **Linux** | [`Jaycrest_0.3.1_amd64.deb`](https://github.com/noahdwaddell/jaycrest-releases/releases/download/v0.3.1/Jaycrest_0.3.1_amd64.deb) | x86_64 | Debian / Ubuntu package |
| **Linux** | [`Jaycrest-0.3.1-1.x86_64.rpm`](https://github.com/noahdwaddell/jaycrest-releases/releases/download/v0.3.1/Jaycrest-0.3.1-1.x86_64.rpm) | x86_64 | Fedora / RHEL package |

Verify Windows installer checksums with [`SHA256SUMS.txt`](https://github.com/noahdwaddell/jaycrest-releases/releases/download/v0.3.1/SHA256SUMS.txt).

> This repository hosts public **Jaycrest** installers, SHA-256 digests, and cryptographically signed auto-updater manifests (`latest.json`).

---

## Why Jaycrest?

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>⚡ Hybrid AI — Cloud (BYOK) &amp; Local</h3>
      Use <strong>11 built-in BYOK cloud providers</strong> (OpenRouter, Google AI Studio, Groq, Cerebras, SambaNova, Mistral, DeepSeek, xAI, Anthropic, OpenAI, NVIDIA) — including free-tier options and live <code>/quota</code> tracking — or run bundled <code>llama-server</code> (<code>llama.cpp</code> with Vulkan/Metal) locally with zero setup.
    </td>
    <td width="50%" valign="top">
      <h3>🛠️ Full Agentic Workspace &amp; Flock</h3>
      Built-in code editor &amp; inline diffs, embedded terminal, file/symbol/semantic search, approval-gated tools, MCP connectors (with OAuth 2.1), slash commands, and an interactive Help Center. Route tasks automatically across cloud &amp; local models or run parallel <code>/swarm</code> workers with <strong>Flock</strong>.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🦅 Talon — Desktop Vision &amp; Control</h3>
      Screen capture, click-through on-screen annotations, guarded OS control, and live voice streaming so Jaycrest can see your screen and help directly in context.
    </td>
    <td width="50%" valign="top">
      <h3>📱 Branch — Remote Control</h3>
      Control Jaycrest from your phone over an end-to-end encrypted Cloud Relay or local LAN / Tailscale with quick QR pairing.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🎨 Cloud &amp; Local Image Generation</h3>
      Generate images via BYOK cloud APIs (OpenAI, Google AI Studio, OpenRouter) or an on-demand <code>stable-diffusion.cpp</code> runtime (Vulkan/Metal) isolated from <code>llama-server</code> with automatic VRAM handoff — featuring <strong>SDXL Turbo 1.0</strong> and <strong>SD 1.5</strong>.
    </td>
    <td width="50%" valign="top">
      <h3>📄 Document, Data &amp; 3D Studio</h3>
      Preview and convert PDF, DOCX, XLSX, CSV, Markdown, Mermaid diagrams, SVGs, and 3D / Blender <code>.blend</code> assets right beside your chat.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🎯 Unified Model Hub</h3>
      Browse curated cloud models alongside local GGUF models (Qwen, Gemma, Llama, Phi, Mistral, DeepSeek, GPT-OSS, GLM). For local runs, Jaycrest scans your RAM, VRAM, and GPUs and scores every model <strong>0–100</strong> (<code>Instant</code>, <code>Smooth Hybrid</code>, <code>Usable</code>).
    </td>
    <td width="50%" valign="top">
      <h3>🔒 Private, Keychain-Secured &amp; Air-Gap Ready</h3>
      Zero telemetry. API keys live strictly in your OS keychain — never in <code>localStorage</code>. Want everything strictly on-device? Run local models on <code>127.0.0.1</code> and flip <strong>Air-Gap Lock</strong> to block all external traffic.
    </td>
  </tr>
</table>

---

## Free vs. Jaycrest Pro

BYOK cloud providers, local inference, hardware scanning, and the Model Hub are **free forever**. Jaycrest Pro is a **one-time purchase** with **no subscriptions** — verified 100% offline with Ed25519 keys.

| Feature | Free | Jaycrest Pro (`$39` launch · reg. `$59`) |
| --- | :---: | :---: |
| 11 BYOK cloud providers (OS keychain), `/quota` & Air-Gap Lock | ✅ | ✅ |
| Bundled local `llama.cpp` inference & hardware scan | ✅ | ✅ |
| Unified cloud & local Model Hub with resumable downloads | ✅ | ✅ |
| Cloud & local image generation | ✅ | ✅ |
| Code editor, diffs, terminal, Git & file/symbol search | ✅ | ✅ |
| Active project workspaces | 1 | **Unlimited** + semantic indexing |
| Document & Data Studio exports | Preview + 3 trial exports | **Unlimited** |
| Active MCP connectors | Up to 2 | **Unlimited** |
| Blender headless agent automation | Preview & detect | **Full automation** |
| Local project checkpoints | — | **Unlimited** |
| Perpetual fallback license | — | **2 years of updates**, keep forever |

---

## First-Run & Verification Notes

While code signing & SmartScreen reputation are being established, `v0.3.1` installers are unsigned (in-app auto-updates are still **cryptographically verified** against Jaycrest's embedded minisign public key via `latest.json`).

<details>
<summary><strong>Windows — SmartScreen prompt &amp; SHA-256 check</strong></summary>

SmartScreen may display *"Windows protected your PC"* on a brand-new release. You can verify the downloaded file first in PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 .\Jaycrest_0.3.1_x64-setup.exe
```

Compare the output against [`SHA256SUMS.txt`](https://github.com/noahdwaddell/jaycrest-releases/releases/download/v0.3.1/SHA256SUMS.txt), then click **More info → Run anyway**.
</details>

<details>
<summary><strong>macOS (Apple Silicon preview) — Gatekeeper</strong></summary>

Drag **Jaycrest.app** into **Applications**, then right-click → **Open** (or clear the quarantine attribute in Terminal):

```bash
xattr -cr /Applications/Jaycrest.app
```
</details>

<details>
<summary><strong>Linux — AppImage / deb / rpm</strong></summary>

For the portable AppImage:

```bash
chmod +x Jaycrest_0.3.1_amd64.AppImage
./Jaycrest_0.3.1_amd64.AppImage
```

On Debian/Ubuntu use `sudo dpkg -i Jaycrest_0.3.1_amd64.deb`, or on Fedora/RHEL use `sudo dnf install Jaycrest-0.3.1-1.x86_64.rpm`.
</details>

---

<p align="center">
  Built by <strong>Noah Waddell</strong> at <a href="https://ellijaylabs.com"><strong>Ellijay Labs</strong></a> · Support &amp; bug reports: <a href="mailto:noahwaddell@ellijaylabs.com">noahwaddell@ellijaylabs.com</a>
  <br />
  <sub>Jaycrest is proprietary software. Open-source components and the bundled <code>llama.cpp</code> sidecar are attributed in-app under <strong>Settings → About → Third-Party Licenses</strong>.</sub>
</p>
