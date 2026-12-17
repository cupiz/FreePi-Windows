# FreePi Windows

Port Windows x64 dari **FreePi Desktop 0.3.6** (macOS arm64 DMG) dengan tambahan:

- **Effort / thinking level selector** di menu model composer: `Default`, `Off`, `Minimal`, `Low`, `Medium`, `High`, `Xhigh`, `Max`.
- **Context used meter** di composer bar: ring context + popover "This conversation" yang menampilkan
  `Context used <terpakai> / <kapasitas> (<persen>%)` (plus turns, steps, tokens, speed, cache hit).
- **Per-model context window & max output** sesuai katalog `https://freepi.ai/models`
  (mis. Particle-1 `1,048,576 / 131,072`, DeepSeek V4.1 Flash `1,048,576 / 393,216`).

## Download

Semua binary tersedia di halaman **Releases**:

- `FreePi-Desktop-Setup-0.3.6-win-x64.exe` — installer per-user (tidak perlu admin),
  install ke `%LOCALAPPDATA%\Programs\FreePi Desktop`, membuat shortcut Start Menu & Desktop,
  plus uninstaller. Data login/sesi di `%USERPROFILE%\.freepi-desktop` tidak dihapus saat uninstall.
- `FreePi-Desktop-0.3.6-win-x64.zip` — versi portable, ekstrak lalu jalankan `FreePi Desktop.exe`.

## Catatan build

Lihat [BUILD-WINDOWS-NOTES.md](BUILD-WINDOWS-NOTES.md). Script installer NSIS ada di [installer.nsi](installer.nsi).

> Kode dan aset FreePi/DeepSeek adalah milik pemiliknya masing-masing; repo ini hanya berisi
> dokumentasi, script build, dan patch untuk menjalankan build Windows. Binary hanya dipublikasikan
> sebagai asset Release.
