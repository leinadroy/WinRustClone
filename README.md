# WinRustClone

Repository ini adalah clone dari proyek [The-Rustceeans/WinRust](https://github.com/The-Rustceeans/WinRust).

## Tentang WinRust

**WinRust** adalah proyek yang mengganti beberapa bagian Windows dengan versi buatan sendiri yang ditulis di **Rust (native Win32)**. Targetnya: lebih cepat, lebih ringan, tanpa .NET/Electron, dan tetap bisa dikembalikan ke kondisi semula.

Komponen yang diganti/dibuat ulang meliputi:
- Taskbar
- File Explorer / shell
- Pencarian file
- Task Manager
- Settings
- Notepad dan tools kecil lainnya

Mendukung Windows 10/11 (x64).

## Struktur repo (ringkas)

- `src/` — installer utama (`plugin-launcher.exe` / `WinRust.exe`): UI, CLI, logika install/uninstall, dan update.
- `plugins/` — program/plugin terpisah (mis. `topbar`, `rust-explorer`, `rust-search`, `rtaskmgr-win32`, `rust-settings`, `wintools`, dll.).
- `common/` — crate bersama `winrust-common` (terjemahan, style, helper registry/service/process, MFT, journal, dsb.).
- `vendor/rust-glass/` — renderer glass UI (proyek Cargo terpisah).
- `mods/` — mod/script untuk `rust-search`.
- `scripts/` — skrip PowerShell untuk build/check/update.
- `docs/` — dokumentasi internal/agent.

## Cara kerja (ringkas)

1. **Packaging**: `payload.txt` + `build.rs` menyematkan exe plugin ke installer.
2. **Install**: installer mengekstrak exe yang dibutuhkan, menjalankan install plugin, lalu membersihkan temp.
3. **Journal (bisa di-undo)**: perubahan sistem dicatat ke `%ProgramFiles%\WinRust\journal\<plugin>.txt` agar bisa dipulihkan saat uninstall/rollback.
4. **Update**: task terjadwal menjalankan `WinRust.exe autoupdate`, memverifikasi manifest rilis yang ditandatangani, lalu menukar binary.
5. **Konfigurasi global**: bahasa/style disimpan di `%ProgramData%\WinRust` dan `%APPDATA%\WinRust`.

## Build & cek

```powershell
# lint + tests (disarankan)
powershell -ExecutionPolicy Bypass -File scripts\check.ps1

# build penuh
powershell -ExecutionPolicy Bypass -File scripts\build-all.ps1
```

Catatan:
- Jangan jalankan `cargo fmt` (formatting di repo ini manual; `rustfmt.toml` menonaktifkannya).
- `plugins/rust-search`, `plugins/chrome-rs`, dan `vendor/rust-glass` adalah proyek Cargo terpisah dari workspace utama.

## Dokumen

- Ringkasan repo: `WinRust-summary.pdf`
- Dokumentasi asli proyek: lihat `README.md` asli pada repo upstream dan folder `docs/`.

## Lisensi

Mengikuti lisensi proyek upstream: MIT OR Apache-2.0 (lihat `LICENSE-MIT` dan `LICENSE-APACHE`).

## Kredit

Semua kredit untuk pengembang asli WinRust: [The-Rustceeans/WinRust](https://github.com/The-Rustceeans/WinRust).
