# FreePi Desktop — Windows & Linux builds

Build komunitas FreePi Desktop berbasis **DeepSeek Harness (DSH) 0.3.0-rc.4** untuk Windows x64 dan
Linux x64, plus arsip port awal dari DMG macOS FreePi Desktop 0.3.6.

## Release terbaru — 0.3.0-rc.4 (Windows x64 + Linux x64)

Semua binary ada di halaman **Releases** (tag `v0.3.0-rc.4-win-linux`):

- `FreePi-Desktop-0.3.0-rc.4-win-x64-unsigned.exe` — installer Windows per-user (tidak perlu admin).
- `FreePi-Desktop-0.3.0-rc.4-win-x64-portable.zip` — versi portable Windows (ekstrak lalu jalankan `FreePi Desktop.exe`).
- `FreePi-Desktop-0.3.0-rc.4-linux-x86_64-unsigned.AppImage` — AppImage Linux x64.

Folder portable juga tersedia lokal di `D:\Project\FreePi\FreePi-Desktop-0.3.0-rc.4-win-x64-portable\`.

Fitur:

- Rebase ke source resmi `deepseek-ai/deepseek-harness` tag `dsh-v0.3.0-rc.4`.
- Branding FreePi Desktop (nama aplikasi, ikon, installer, locale, splash/welcome).
- Plugin `dsh-free-pi-official@0.1.0-beta.3` sudah ter-bundle: provider FreePi + halaman iklan/bar
  FreePi dipasang otomatis pada profil desktop.
- **Effort / thinking level** native di menu model composer: `Off`, `Minimal`, `Low`, `Medium`,
  `High`, `Xhigh`, `Max` (plus default per model).
- **Context used meter** native DSH di input bar: menampilkan terpakai / context window + persen
  setelah percakapan punya pemakaian konteks.
- **Per-model context window & max output** sesuai katalog `https://freepi.ai/models`
  (Particle-1 `1,048,576 / 131,072`, DeepSeek V4.1 Flash `1,048,576 / 393,216`, dst; fallback
  `200,000 / 8,192` atau `1,048,576 / 32,768` untuk keluarga `deepseek-v4(.1)-flash`).

Catatan build 0.3.0-rc.4: lihat [BUILD-0.3.0-rc.4.md](BUILD-0.3.0-rc.4.md).

## Arsip — port FreePi Desktop 0.3.6 dari macOS

Release `v0.3.6-win-x64` berisi hasil unpack DMG `FreePi-Desktop-mac-arm64.dmg` dan rekonstruksi
platform Windows x64 (Electron 44.7.0, native module Windows, runtime Node/Python/pnpm), dengan patch:

- Effort pill selector di `@freepi/model-picker` (`Default`, `Off`, `Minimal`, `Low`, `Medium`,
  `High`, `Xhigh`, `Max`).
- Context used ring/popover yang selalu tampil (`0 / 1M (0%)` pada sesi kosong).
- `PROFILE_MODEL_LIMITS` per model + `modelInfo()` membawa `contextWindow`/`maxTokens`.

Asset: `FreePi-Desktop-Setup-0.3.6-win-x64.exe` (NSIS per-user) dan
`FreePi-Desktop-0.3.6-win-x64.zip` (portable). Catatan lengkap di
[BUILD-WINDOWS-NOTES.md](BUILD-WINDOWS-NOTES.md) dan script installer di [installer.nsi](installer.nsi).

> Build tidak di-code-sign (SmartScreen akan memberi peringatan; pilih "More info" → "Run anyway").
> Untuk AppImage Linux: `chmod +x` lalu jalankan; bila FUSE tidak tersedia, pakai
> `--appimage-extract-and-run`.
>
> Kode dan aset FreePi/DeepSeek adalah milik pemiliknya masing-masing; repo ini hanya berisi
> dokumentasi, script build, dan patch. Binary hanya dipublikasikan sebagai asset Release.
