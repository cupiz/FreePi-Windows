# FreePi Desktop 0.3.0-rc.4 — build notes (Windows x64 + Linux x64)

Sumber: `deepseek-ai/deepseek-harness` tag `dsh-v0.3.0-rc.4` (commit `22a53e17`), bukan rebase file
`app.asar` FreePi 0.3.6. Toolchain: Node 26.15.0, pnpm 11.28.5, PowerShell 7 (Windows build),
WSL2 Ubuntu 22.04 + WSLg (Linux build), Electron 44.11.5.

## Perubahan pada source DSH

1. **Plugin FreePi ter-bundle**
   - `dsh-free-pi-official@0.1.0-beta.3` di-vendor di `apps/desktop/extras/free-pi-official`
     (diambil dari npm pack), lalu di-overlay saat `prepare:dsh` (`runtime:freepi-plugin`).
   - Ditambahkan sebagai dependency `apps/cli/package.json` (`@deepseek-ai/dsh`) dan
     `apps/desktop-host/package.json`; tanpa dependency di CLI, `createRuntimeResolution` melewati
     plugin pada profil baru.
   - `apps/desktop/src/project-manager.ts`: bundle `dsh-free-pi-official` masuk daftar profil desktop
     baru maupun profil lama.
   - `index.js` plugin: tabel `MODEL_LIMITS` (~30 model) + fallback per keluarga model,
     `REASONING_EFFORTS = [off, minimal, low, medium, high, xhigh, max]`, `resolveModel` mengisi
     `context.contextWindow`, `defaultMaxTokens`, `reasoning.defaultEffort = 'medium'`.
   - `openai-stream.js`: mengirim `reasoning_effort` ke request body (kecuali `off`).

2. **Branding FreePi Desktop**
   - `productName`, `applicationName`, nama executable (`FreePi Desktop.exe` / `freepi-desktop`),
     artefak `FreePi-Desktop-<version>-<os>-<arch>-unsigned`, protocol `dsh` + `freepi`.
   - Locale UI (`apps/desktop/src/locale.ts`, installer locales, client locale, `index.html` title)
     diganti `FreePi Desktop`.
   - Ikon: `apps/desktop/resources/{icon-windows.png,tray-windows.ico,icon.png}` dari aset FreePi
     0.3.6; `welcome-brand.svg` diganti mark oranye FreePi.
   - `needsWelcome()` mengembalikan `false` sehingga aplikasi langsung masuk workspace; bar FreePi
     dari plugin yang menangani pairing/sign-in.
   - `apps/desktop/scripts/desktop-build-paths.mjs`, `uninstall-registration.ps1` disesuaikan nama
     executable baru.

## Verifikasi Windows x64

- Build: `pnpm run package:desktop:win:x64:unsigned` — sukses (semua run-gates lulus), artefak
  `FreePi-Desktop-0.3.0-rc.4-win-x64-unsigned.exe` (~322 MB).
- Installer diuji silent install `/S /D=D:\tmp\freepi-rc4-test` → exit 0, terpasang 1.2 GB, lalu
  uninstall `/S` → exit 0, folder bersih.
- Aplikasi `win-unpacked/FreePi Desktop.exe` dijalankan dengan `DSH_HOME` dan `--user-data-dir`
  baru, CDP port 9777:
  - Title `FreePi Desktop`; body `FreePi Desktop | 0.3.0-rc.4-22a53e1-dirty | ...`.
  - Profil baru otomatis berisi bundle `@deepseek-ai/dsh-base`, `dsh-web-app`,
    `dsh-desktop-host`, `dsh-free-pi-official`.
  - `fetch('/freepi/pairing')` → `200 {"gateway":"https://api.freepi.ai",...,"version":"0.1.0-beta.3"}`.
  - Iframe `https://api.freepi.ai/dsh/frame?install_id=...` tampil.
  - Menu model menampilkan `Model`, `Effort`, `Agent teamwork`; model `DeepSeek V4.1 Flash 1214`
    dengan effort `Max`/`Medium` (default plugin) berfungsi native.

## Verifikasi Linux x64

- Build di WSL2 Ubuntu 22.04: `pnpm run package:desktop:linux:x64:local` (unsigned, AppImage).
  - Lingkungan butuh `libgtk-3-0`, `libnotify4`, `libnss3`, `libxss1`, `libxtst6`, `xdg-utils`,
    `libatspi2.0-0`, `libgbm1`, `libasound2`, `libsecret-1-0`, `libfuse2`.
  - Host RAM 8 GB: jalankan dengan `DSH_GATE_CONCURRENCY=1` agar dua `tsc` aggregate check tidak
    bertabrakan di swap; aggregate check dapat dilewati untuk build lokal dengan
    `DSH_SKIP_AGGREGATE_CHECKS=1` (gate build/bundle tetap jalan).
  - Artefak `FreePi-Desktop-0.3.0-rc.4-linux-x86_64-unsigned.AppImage` (~392 MB); smoke test
    packaged runtime (CLI offline plugin install, Office skills, DOCX/XLSX/PPTX→PDF) lulus.
- Aplikasi `linux-unpacked/freepi-desktop --no-sandbox --remote-debugging-port=9888` di WSLg:
  - Title `FreePi Desktop`; bundle sama termasuk `dsh-free-pi-official`.
  - `fetch('/freepi/pairing')` → `200 ... "version":"0.1.0-beta.3"`.
  - Body UI `FreePi Desktop | 0.3.0-rc.4-22a53e1-dirty | ...` tampil.

## Sha256

- Windows installer: `f071fe4a813154c5aec63131b05c015dea65c74d9fe99c7b3afdde55eba45af6`
- Linux AppImage: `a4dd7976a0f6f2e16dc5ca594f1fbb6a79ac99b1f3b6a4399f486565e86f1da1`
- Windows portable ZIP: `2d02594f67a0e893c88d66e0dbc3e7825f8d1c4b513e55506fa9c4055b7c9d3d`

## Portable Windows

`FreePi-Desktop-0.3.0-rc.4-win-x64-portable/` (di `D:\Project\FreePi`) dibuat dari isi installer
(NSIS) yang di-install silent ke folder sementara, lalu `Uninstall FreePi Desktop.exe` dan teks
7zip-installer dihapus. ZIP-nya (`402 MB`) diunggah sebagai asset release. Diuji jalankan dengan
`DSH_HOME` + `--user-data-dir` baru + CDP: title `FreePi Desktop`, `/freepi/pairing` 200, UI workspace
`FreePi Auto | Medium` tampil.

## Catatan / keterbatasan

- Kedua binary belum di-code-sign (Windows SmartScreen dan beberapa desktop Linux akan memperingatkan).
- Build 0.3.0-rc.4 memakai plugin FreePi resmi (`dsh-free-pi-official`), belum menyalin modul
  main-process FreePi 0.3.6 (login GitHub device flow, ads/usage/version notice, `@freepi/*` UI);
  bar FreePi dari plugin memakai iframe `api.freepi.ai/dsh/frame`.
- Context meter DSH native baru menampilkan angka setelah sesi punya `contextPressure` (setelah ada
  pesan/konteks); pada sesi kosong belum ada ring.
- Request chat nyata dengan `reasoning_effort` `minimal/xhigh/max` dan `max_tokens` besar belum diuji
  end-to-end ke gateway (butuh login).
- Build Linux dijalankan di WSL2; AppImage belum diuji di distro Linux native/desktop lain.
