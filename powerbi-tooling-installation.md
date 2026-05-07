# Power BI Tooling Installation

This guide installs the command-line tools used with this Power BI Project repo:

- `pbi-tools` Desktop CLI
- `pbi-tools.core` automation CLI
- Power BI CLI, exposed as `pbicli`
- PBIP JSON tooling, exposed as `pbip-tools`, `json-clean`, and `json-smudge`

These steps install at user scope under the current Windows user profile.

## Prerequisites

- Windows 64-bit.
- Power BI Desktop 64-bit installed.
- Node.js and npm available on `PATH`.
- Python available on `PATH`.
- Internet access to GitHub, npm, and PyPI.

Check the basics:

```powershell
node --version
npm --version
python --version
```

## Install pbi-tools

Run this from PowerShell:

```powershell
$ErrorActionPreference = "Stop"

$toolsRoot = Join-Path $env:USERPROFILE "Tools"
$pbiRoot = Join-Path $toolsRoot "pbi-tools"
$desktopDir = Join-Path $pbiRoot "desktop"
$coreDir = Join-Path $pbiRoot "core"
$tempRoot = Join-Path $env:TEMP ("pbi-tools-install-" + [guid]::NewGuid().ToString("N"))

New-Item -ItemType Directory -Force -Path $desktopDir, $coreDir, $tempRoot | Out-Null

$release = Invoke-RestMethod `
  -Uri "https://api.github.com/repos/pbi-tools/pbi-tools/releases/latest" `
  -Headers @{ "User-Agent" = "powerbi-tooling-install" }

$desktopAsset = $release.assets |
  Where-Object { $_.name -match "^pbi-tools\.[0-9].*\.zip$" -and $_.name -notmatch "core|net[0-9]|linux|alpine" } |
  Select-Object -First 1

$coreAsset = $release.assets |
  Where-Object { $_.name -match "^pbi-tools\.core\..*_win-x64\.zip$" } |
  Select-Object -First 1

if (-not $desktopAsset) { throw "Could not find the pbi-tools Desktop Windows ZIP asset." }
if (-not $coreAsset) { throw "Could not find the pbi-tools Core Windows ZIP asset." }

$desktopZip = Join-Path $tempRoot $desktopAsset.name
$coreZip = Join-Path $tempRoot $coreAsset.name

Invoke-WebRequest -Uri $desktopAsset.browser_download_url -OutFile $desktopZip
Invoke-WebRequest -Uri $coreAsset.browser_download_url -OutFile $coreZip
Unblock-File -Path $desktopZip, $coreZip

Expand-Archive -LiteralPath $desktopZip -DestinationPath $desktopDir -Force
Expand-Archive -LiteralPath $coreZip -DestinationPath $coreDir -Force

Remove-Item -LiteralPath $tempRoot -Recurse -Force
```

## Install Power BI CLI

The installed command is `pbicli`.

```powershell
npm install -g @powerbi-cli/powerbi-cli
```

## Install PBIP JSON Tools

The installed commands are `pbip-tools`, `json-clean`, and `json-smudge`.

```powershell
python -m pip install --user --upgrade pbip-tools
```

## Update User PATH

Run this once after installing:

```powershell
$entries = @(
  (Join-Path $env:USERPROFILE "Tools\pbi-tools\desktop"),
  (Join-Path $env:USERPROFILE "Tools\pbi-tools\core"),
  ((npm config get prefix).Trim()),
  (Join-Path $env:APPDATA "Python\Python314\Scripts"),
  (Join-Path ((python -m site --user-base).Trim()) "Scripts")
) | Where-Object { $_ -and (Test-Path $_) } | Select-Object -Unique

$userPath = [Environment]::GetEnvironmentVariable("Path", "User")
$current = @()
if ($userPath) {
  $current = $userPath -split ";" | Where-Object { $_ }
}

foreach ($entry in $entries) {
  if ($current -notcontains $entry) {
    $current += $entry
  }
}

[Environment]::SetEnvironmentVariable("Path", ($current -join ";"), "User")
```

Restart PowerShell after updating `PATH`.

## Verify Installation

Open a new PowerShell session and run:

```powershell
Get-Command pbi-tools, pbi-tools.core, pbicli, pbip-tools, json-clean, json-smudge

pbi-tools info
pbi-tools.core info
pbicli --help
pbip-tools --help
json-clean --help
json-smudge --help
npm list -g --depth=0 @powerbi-cli/powerbi-cli
python -m pip show pbip-tools
```

Expected command names:

- `pbi-tools`
- `pbi-tools.core`
- `pbicli`
- `pbip-tools`
- `json-clean`
- `json-smudge`

## Notes

- The Power BI CLI command is `pbicli`, not `powerbi`.
- `pbicli --version` may not work in the community CLI package; use `npm list -g --depth=0 @powerbi-cli/powerbi-cli` to confirm the installed package version.
- The `pbi-tools` Desktop CLI may need access to local Power BI Desktop processes. If `pbi-tools info` fails with an access error in a restricted shell, rerun PowerShell normally or as an account that can inspect local processes.
- `pbi-tools.core` does not require Power BI Desktop and is the better option for automation checks.
