# FreePi Desktop 0.3.6 — Windows x64 build notes

Sumber: `FreePi-Desktop-mac-arm64.dmg` (UDIF, kompresi xz per blok, HFS+).
Repo upstream `dennisonbertram/freepi-desktop` hanya merilis build macOS (signed/notarized).

## Langkah yang dilakukan
1. DMG di-unpack: blkx UDIF (tipe 0x80000008 = xz) didekompresi per blok -> `hfs.img`,
   lalu isi HFS+ diekstrak dengan 7-Zip 23.01 (di WSL) => `FreePi Desktop.app`.
2. `Resources/app.asar` diekstrak dengan `@electron/asar` (analisis awal pakai REA:
   `rea analyze-javascript-application app.asar --source-path package.json --source-path lib/main.js`).
3. Rekonstruksi platform Windows:
   - Electron 44.7.0 win32-x64 (versi sama dengan `Electron Framework` di DMG).
   - Modul native darwin-arm64 diganti versi win32-x64 dari npm (sharp, koffi, ripgrep,
     node-addon-require-builtin, libreoffice-kit, node-pty prebuilds win32).
   - `dsh/desktop-runtime.json`: platform `win32`, arch `x64`, daftar `files` di-hash ulang.
   - `app.asar` di-pack ulang dengan `--unpack` brace-glob untuk semua paket native
     (menghasilkan `app.asar.unpacked`, 790 file).
   - `resources/runtime/primary-runtime`: Node 24.21.0 win-x64 (`bin/node.exe`),
     Python 3.12.10 embeddable (3.12.14 tidak punya build Windows; security-only)
     + wheels win_amd64 cp312 (numpy 2.3.5, pandas 3.0.1, dll. sesuai `runtime.json`),
     pnpm 11.28.5 dipakai apa adanya (JS murni). `runtime.json` diubah ke
     `platform: win32`, `arch: x64`, `python: 3.12.10`.
   - `resources/runtime/cli/bin/dsh.cmd` dibuat (launcher CLI Windows; di macOS pakai `dsh`).
   - `FreePi Desktop.exe` = electron.exe + icon & version info lewat rcedit 2.0.0.
   - `resources/tray.ico` dibuat dari `icon.png`; `app-update.yml` tidak disertakan
     (auto-update nonaktif).
4. Verifikasi:
   - App jalan: main + GPU + renderer + utility + host (5-6 proses), jendela sign-in
     "Sign in to FreePi" tampil, backend melaporkan `dsh web: http://127.0.0.1:<port>`.
   - `dsh.cmd --version` -> 0.3.6.
   - Validasi primary runtime lolos (`resolvePrimaryRuntime`), python.exe mengimpor
     numpy/pandas/PIL/lxml/docx/pptx/openpyxl/xlsxwriter.

## Catatan
- Banner log `No handler registered for 'dsh-desktop:mandatory-status'` berasal dari
  preload yang meminta status policy saat fitur mandatory update tidak dikonfigurasi
  (tidak memblokir; UI tetap tampil).
- Sign-in GitHub membutuhkan jaringan; belum diuji sampai workspace utama.

## Modifikasi: thinking levels (off..max)
- `lib/main.js` (di dalam `app.asar`) → `freepiOriginPatch`: setiap baris model
  `llm-pi-ai.providers.freepi.models` ditambah
  `reasoningEfforts: { off: null, minimal: minimal, low: low, medium: medium, high: high, xhigh: xhigh, max: max }`.
- Efek: `resolveModelReasoning` di `@deepseek-ai/dsh-llm-pi-ai` membuat
  `thinkingLevelMap` dengan 7 level; `getSupportedThinkingLevels` melaporkan semuanya
  sehingga UI menampilkan pilihan Off/Minimal/Low/Medium/High/Xhigh/Max.
- `app.asar` di-pack ulang dengan glob `--unpack` yang sama (790 file unpacked).
- Verifikasi: app boot → host siap (`dsh web: http://127.0.0.1:...`), `cordis.patch.yml`
  tertulis ulang dengan `reasoningEfforts` pada 33 model, tanpa error validasi.

## Modifikasi lanjutan: limit model + Context Used meter
- `lib/main.js` -> `PROFILE_MODEL_LIMITS` + `profileModelLimits`: contextWindow & maxTokens per model
  diambil dari https://freepi.ai/models (di-scrape 17 Des 2026) plus info Particle-1 (1,048,576 / 131,072).
  Fallback untuk model tanpa data: contextWindow 200,000, maxTokens 8,192 (32,768 untuk keluarga deepseek-v4(.1)-flash).
- `dsh/node_modules/@freepi/brand/lib/client.js`: `features.showConversationDetails = true` (sebelumnya false,
  komponen ring sudah ada tapi disembunyikan); baris Context used diubah dari "Z%" menjadi "X / Y (Z%)".
- Verifikasi: app boot, host siap, cordis.patch.yml berisi 33 model dengan nilai contextWindow/maxTokens baru
  (Particle-1 1048576/131072, deepseek-v4.1-flash 1048576/393216, gpt-oss-20b 131072/117964, dst).

## Update: Effort UI + always-visible Context Used meter (Dec 17)
- Patched `dsh/node_modules/@freepi/model-picker/lib/client.js`: added EFFORT pill row (Default + reasoning.efforts from model directory) in the model dropdown; trigger shows `· <effort>`. Verified via CDP in the running app: pills Default/Off/Minimal/Low/Medium/High/Xhigh/Max, selecting High updates trigger to `DeepSeek V4.1 Flash 1214 · High`; reset to Default.
- Patched `dsh/node_modules/@freepi/brand/lib/client.js`: ConversationDetails now injects `modelDirectories` store + reads `window.freepiModels.list()` (extended in `lib/main.js` modelInfo with `contextWindow`/`maxTokens` from `PROFILE_MODEL_LIMITS`), so the context ring is visible immediately and shows `Context used 0 / 1M (0%)` on an empty session; after messages it uses `contextPressure` as before.
- Repacked `resources/app.asar` and rebuilt `FreePi-Desktop-0.3.6-win-x64.zip`.
