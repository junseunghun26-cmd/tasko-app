# Tasko

A Windows desktop agent you talk to by chat or voice. Ask for a task and Tasko picks a tool, shows you what it is about to do, and does it on your PC.

> Status: early preview. Windows x64 only. The app is available in Korean and English.

## What it can do

- Find, read, rename and organize files, and undo file moves
- Write tables and documents, and read PDF and Office attachments
- Open apps and websites, search the web and read pages
- Read and operate windows on your screen
- Read Gmail, Drive and Calendar, and send mail, after you sign in with your own Google client
- Connect MCP servers and add your own skills
- Listen for a hotkey, or for its name when you turn that on. Speech is recognized on your PC, and Tasko does not talk back

## Install

1. Download the installer from [Releases](https://github.com/junseunghun26-cmd/tasko-app/releases). You need Windows 10 or 11 (x64).
2. Run it. It is not code-signed yet, so Windows may show a warning. Check the SHA-256 on the release page first.
3. Connect an AI in Settings.

### Install with PowerShell

This downloads the newest installer, compares its SHA-256 with the one GitHub lists, and opens it only if they match. Open PowerShell, paste all of it and press Enter. It works from any folder.

```powershell
& {
  $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue'
  $release = (Invoke-RestMethod 'https://api.github.com/repos/junseunghun26-cmd/tasko-app/releases')[0]
  $asset = $release.assets | Where-Object name -like 'Tasko-Setup-*.exe' | Select-Object -First 1
  $file = Join-Path $env:TEMP $asset.name
  Invoke-WebRequest $asset.browser_download_url -OutFile $file -UseBasicParsing
  $hash = (Get-FileHash $file -Algorithm SHA256).Hash
  if ("sha256:$hash" -ne $asset.digest) { Remove-Item $file; throw 'Checksum mismatch. The file was deleted.' }
  Write-Host "Checksum OK: $($asset.name)"
  Start-Process $file
}
```

### Check a file you already downloaded

Change the path if you saved it somewhere else, then compare the result with the SHA-256 on the release page.

```powershell
Get-FileHash "$HOME\Downloads\Tasko-Setup-*.exe" | Format-List
```

Voice models are downloaded the first time you turn voice on. To use Google sign-in, enter your own Google Cloud "Desktop app" OAuth client in Settings.

## Connect an AI

Tasko does not include an AI. Choose one in Settings:

| Connection | What you need |
|---|---|
| Claude | An Anthropic API key |
| OpenAI | An OpenAI API key |
| Google Gemini | A Gemini API key |
| Ollama | Ollama and a model on this PC, no key |

API use is billed to your own account. Your messages, attachments, and any file or screen content Tasko reads for a task are sent to the AI you choose. With Ollama on this PC, they are not sent to a cloud AI.

## Safety

You choose how much Tasko may do on its own:

| Level | Behavior |
|---|---|
| Minimum | Looks things up only |
| Medium (default) | Asks before deleting, sending, installing or opening apps. Ordinary clicks and typing run without asking unless you turn that off |
| Maximum | Works across the whole PC, mostly without asking |

Maximum can change or permanently delete files without a prompt. Use it only if you accept that risk.

At every level:

- Sending mail always asks first
- System folders, app data, password managers, sign-in and security windows, and password fields are blocked
- Text from web pages, mail, files and the screen is treated as data. After reading any of it, Tasko asks before high-risk actions, even at Maximum
- API keys are encrypted, stay on this PC and are masked in logs
- Actions are written to a local log

These measures lower the risk but can't remove it. An AI can misunderstand a request or be misled by what it reads. Keep backups.

## Security

See [SECURITY.md](SECURITY.md). Please do not report vulnerabilities in public issues.

## License

Copyright © 2026 Tasko Labs. All rights reserved. The source code is not published here.

Third-party software and voice models keep their own licenses. See [licenses/](licenses/).
