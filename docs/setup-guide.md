# 📱 Setup Guide — AINUN Telegram Bot

## Persiapan Awal

### 1. Buat Bot via BotFather

1. Buka Telegram → cari `@BotFather`
2. Kirim `/newbot`
3. Isi nama bot: `AINUN` (atau nama lain)
4. Isi username bot: `ainun_yourusername_bot`
5. Salin **Bot Token** yang diberikan → simpan aman

### 2. Lindungi Token

Buat file `.env` di folder kerja (JANGAN di-commit ke GitHub):

```bash
TELEGRAM_BOT_TOKEN=1234567890:AAExxxxxxxxxxxxxxxxxxxxx
OPENCLAW_URL=http://localhost:YOUR_PORT
```

Tambahkan `.env` ke `.gitignore`:

```
.env
*.env
config/openclaw-config.json
```

## Troubleshooting Config Corruption

Jika bot tidak merespons setelah laptop mati mendadak (forced power-off):

1. Cari file config OpenClaw (biasanya di `~/.openclaw/` atau folder instalasi)
2. Backup file config yang ada
3. Hapus file config yang corrupt
4. Jalankan ulang OpenClaw → setup dari awal
5. Masukkan ulang Bot Token dari BotFather

## Test Bot

Setelah setup selesai:
1. Buka Telegram → cari bot kamu
2. Kirim `/start`
3. Kirim pesan pertama → bot harus merespons

## Tips Keamanan

- Gunakan `allowed_user_ids` di config untuk batasi siapa yang bisa pakai bot
- Rotate Bot Token jika dicurigai bocor (via BotFather: `/mybots` → `API Token` → `Revoke`)
- Jangan share Bot Token di grup atau public repository
