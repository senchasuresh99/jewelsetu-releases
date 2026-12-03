# JewelSetu v1.0.0 — Windows Production Packaging & Licensing Guide

## Step 1: Extract ZIP into `G:\JewelSetu-Tauri\`
Extract `JewelSetu_Production_v1.0.0_Full.zip` directly into `G:\JewelSetu-Tauri\` (overwrites `src/`, adds `scripts/` and `src-tauri/icons/jewelsetu-icon.png`).

## Step 2: Rebrand Identity & Generate Windows Icons (PowerShell)
```powershell
cd G:\JewelSetu-Tauri
.\scripts\setup-packaging.ps1
```

## Step 3: Generate Your Private Ed25519 Keypair for `JS3` Keys
```powershell
node scripts/keygen-js3.mjs --init
```
- Saves your private key safely outside Git at `G:\JewelSetu-Keys\js3_private.pem`.
- Automatically embeds the 64-char HEX public key into `src/core/licensing/ed25519.js`.

## Step 4: Set Up Tauri Auto-Updater Signing Key (GitHub Releases)
```powershell
npx tauri signer generate -w G:\JewelSetu-Keys\tauri_updater.key
```
Copy the printed public key string into `src-tauri\tauri.conf.json` -> `plugins.updater.pubkey`.

## Step 5: Run Zero-Warning Automated E2E Tests
```powershell
npm test
```

## Step 6: Build Signed Windows Installer (`.exe`)
```powershell
$env:TAURI_SIGNING_PRIVATE_KEY = (Get-Content G:\JewelSetu-Keys\tauri_updater.key -Raw)
$env:TAURI_SIGNING_PRIVATE_KEY_PASSWORD = ""
npm run tauri build
.\scripts\generate-latest-json.ps1 -Version "1.0.0" -Notes "JewelSetu v1.0.0 Initial Release"
```

## Issuing a Customer `JS3` License Key Later
```powershell
node scripts/keygen-js3.mjs --phone 9876543210 --device ABCD1234 --days 365 --plan 1YR
```
