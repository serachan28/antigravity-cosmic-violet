# Cosmic Violet — Google Antigravity Theme Plugin

Plugin tema gelap resmi untuk **Google Antigravity App (`v2.42.0+`)** dan **Antigravity CLI (`v1.6.1+`)** — tanpa patch Electron/CDP, kontras teks terverifikasi **WCAG AA**, serta mendukung `prefers-reduced-motion`.

## Varian yang Dibundel

| Varian | Deskripsi | Wallpaper |
| --- | --- | --- |
| **`Cosmic Violet (Anime)`** | Edisi utama dengan ilustrasi karakter anime kosmik beresolusi tinggi di sisi kiri bawah, bintang berkedip, pita komet lembut, dan ikon astronot neon di kanan atas | `home` + `chat` (SVG animasi CSS + raster anime teroptimasi & mask gradasi) + `chatColumn` |
| **`Cosmic Violet (Vector)`** | Edisi 100% vector SVG ringan tanpa raster, menampilkan ilustrasi anime cel-shaded vector di kiri bawah, langit nebula, pita komet, dan ikon astronot neon | `home` + `chat` + `chatColumn` (pure SVG) |
| **`cli-themes/cosmic-violet.json`** | Skema warna native untuk Antigravity CLI | Palet 23 role UI + 13 token syntax |

## Cara Pasang di Antigravity App Desktop (`v2.42.0+`)

Tanpa login — cukup install langsung lewat `agy` CLI **atau** `git clone` sekali ke folder plugin global:

### Opsi 1: Langsung via `agy` CLI

```bash
agy plugin install https://github.com/serachan28/antigravity-cosmic-violet
```

### Opsi 2: `git clone` manual

**macOS / Linux:**

```bash
git clone https://github.com/serachan28/antigravity-cosmic-violet.git ~/.gemini/config/plugins/antigravity-cosmic-violet
```

**Windows (PowerShell):**

```powershell
git clone https://github.com/serachan28/antigravity-cosmic-violet.git "$HOME\.gemini\config\plugins\antigravity-cosmic-violet"
```

### Aktivasi di Aplikasi

1. Buka **Antigravity App** → **Plugins > Installed > Cosmic Violet** (jika belum muncul, refresh atau restart aplikasi).
2. Klik **Apply** pada kartu **`Cosmic Violet (Anime)`** atau **`Cosmic Violet (Vector)`**.
3. Untuk ganti varian atau kembali ke tema bawaan kapan saja, buka **Settings > Appearance > Preset**.

*(Opsional)* Validasi struktur plugin secara ketat dari terminal:

```bash
agy plugin validate --strict ~/.gemini/config/plugins/antigravity-cosmic-violet
```

## Cara Pasang di Antigravity CLI (`v1.6.1+`)

Langsung import dari GitHub di dalam CLI:

```text
/theme import https://github.com/serachan28/antigravity-cosmic-violet/blob/main/cli-themes/cosmic-violet.json
```

Atau salin file `cli-themes/cosmic-violet.json` secara manual ke `~/.gemini/antigravity-cli/themes/`:

```bash
mkdir -p ~/.gemini/antigravity-cli/themes
cp ~/.gemini/config/plugins/antigravity-cosmic-violet/cli-themes/cosmic-violet.json ~/.gemini/antigravity-cli/themes/cosmic-violet.json
```

Lalu di dalam CLI jalankan:

```text
/theme "Cosmic Violet"
```

## Update Tema

Cukup jalankan `git pull` di dalam folder plugin; Antigravity App akan memuat ulang perubahan secara otomatis:

```bash
git -C ~/.gemini/config/plugins/antigravity-cosmic-violet pull
```

## Kredit & Lisensi

- Dibuat oleh **Pancanaka** (`https://soona.space`)
- Terinspirasi dari gaya tema *Cosmic Violet* (`@saztion.minimal`)
- Lisensi: [MIT](./LICENSE)
