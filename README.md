# ratetopup-public

Repo ini **hanya berisi workflow** untuk menjalankan scraper dan build situs
statis RateTopup. Source aplikasi tetap privat di
[`devanjing/RateTopup`](https://github.com/devanjing/RateTopup); workflow di
sini meng-clone repo tersebut saat run memakai secret `SOURCE_SSH_KEY` (deploy key read-only).

Tujuannya satu: GitHub Actions di repo publik tidak memotong kuota menit, jadi
scrape harian dan build statis bisa berjalan gratis tanpa membuka kode.

## Isi repo

| Path | Fungsi |
| --- | --- |
| `.github/workflows/scrape.yml` | Scrape → preflight → build statis → deploy Netlify → simpan snapshot DB |
| `README.md` | Dokumen ini |

Branch `data` hanya berisi satu berkas `ratetopup.db` (snapshot SQLite terbaru,
selalu satu commit + force push) supaya riwayat repo tidak membengkak.

## Secret yang wajib diisi

| Secret | Isi |
| --- | --- |
| `SOURCE_SSH_KEY` | Private key deploy key **read-only** ke `devanjing/RateTopup` |
| `NETLIFY_AUTH_TOKEN` | Token Netlify (opsional; tanpa ini build tetap jalan, deploy dilewati) |
| `NETLIFY_SITE_ID` | ID situs Netlify (opsional, pasangan token di atas) |

Deploy key dibuat sekali di repo privat (Settings → Deploy keys → Add deploy key, **jangan** centang
"Allow write access"), lalu private key-nya disimpan sebagai secret `SOURCE_SSH_KEY` di repo ini.

Variable opsional: `SITE_ORIGIN` (default `https://ratetopup.netlify.app`).

## Menjalankan manual

Actions → **Scrape & Deploy** → **Run workflow**:

- `mode`: `due` (hanya Vendor yang jatuh tempo), `all`, atau `none`
  (lewati scrape, berguna untuk menguji checkout + build).
- `deploy`: matikan untuk build tanpa deploy.

## Catatan

- Jangan commit source aplikasi ke repo ini. Sinkronisasi dari repo privat
  hanya mengirim direktori `runner/` lewat `git subtree split`.
- DB tidak pernah masuk branch `main`; hanya branch `data`.
