# 🤖 AINUN — Personal AI Assistant via Telegram

> Bot Telegram pribadi yang terhubung ke OpenClaw self-hosted. Akses AI assistant kapan saja dari HP.

![Status](https://img.shields.io/badge/status-active-brightgreen)
![Platform](https://img.shields.io/badge/platform-Telegram-2CA5E0)
![Gateway](https://img.shields.io/badge/gateway-OpenClaw-purple)

---

## 🎯 Tentang Proyek

**AINUN** (nama bot) adalah personal AI assistant yang bisa diakses 24/7 dari smartphone via Telegram. Dibangun sebagai alternatif mobile untuk mengakses model AI self-hosted tanpa perlu buka laptop.

**Model:** `kimi-k2.5:cloud` via OpenClaw gateway  
**Interface:** Telegram Bot  
**Server:** OpenClaw di Linux Mint (lokal) → GCP (cloud version)

---

## ✨ Fitur

- 📱 **Mobile-first** — akses AI dari HP via Telegram
- ⚡ **Respon cepat** — terhubung langsung ke model cloud via gateway
- 🔧 **Self-hosted** — kontrol penuh atas data dan penggunaan
- 💬 **Conversational** — mendukung percakapan multi-turn

---

## 🏗️ Arsitektur

```
┌─────────────────────┐
│   HP (Telegram App) │
└──────────┬──────────┘
           │ Telegram API
┌──────────▼──────────┐
│   Telegram Bot API  │
│   (@ainun_bot)      │
└──────────┬──────────┘
           │ Webhook / Polling
┌──────────▼──────────┐
│   OpenClaw Gateway  │  ← berjalan di Linux Mint / GCP VM
│   (Self-hosted)     │
└──────────┬──────────┘
           │ API call
┌──────────▼──────────┐
│   kimi-k2.5:cloud   │
│   (AI Model)        │
└─────────────────────┘
```

---

## ⚙️ Setup

### Prerequisites

- Akun Telegram + buat bot via [@BotFather](https://t.me/BotFather)
- OpenClaw terinstall (lihat: [../10-openclaw-gcp-deployment](../10-openclaw-gcp-deployment))
- Python 3.8+

### Step 1 — Buat Telegram Bot

1. Chat ke `@BotFather` di Telegram
2. Ketik `/newbot`
3. Ikuti instruksi → dapatkan **Bot Token**
4. Simpan token dengan aman

### Step 2 — Konfigurasi OpenClaw

Edit file konfigurasi OpenClaw sesuai template di [config/openclaw-config-template.json](config/openclaw-config-template.json):

```json
{
  "telegram": {
    "bot_token": "YOUR_BOT_TOKEN_HERE",
    "bot_name": "AINUN"
  },
  "model": {
    "provider": "kimi",
    "model_id": "kimi-k2.5:cloud"
  }
}
```

### Step 3 — Jalankan

```bash
# Pastikan OpenClaw sudah running
# Lalu aktifkan Telegram integration via OpenClaw dashboard
```

---

## 🔧 Troubleshooting yang Pernah Dialami

| Masalah | Penyebab | Solusi |
|---------|----------|--------|
| Bot tidak merespons setelah restart | Config corruption akibat forced power-off | Hapus file config, setup ulang dari awal |
| Pairing gagal | Token tidak tersimpan dengan benar | Generate token baru via BotFather |
| Response lambat | Latency dari model cloud | Normal; model cloud perlu beberapa detik |
| Bot tiba-tiba offline | OpenClaw server berhenti | Cek status OpenClaw, restart jika perlu |

---

## 📁 Struktur Repo

```
09-ainun-telegram-bot/
├── README.md
├── docs/
│   └── setup-guide.md                  # Panduan setup detail
└── config/
    └── openclaw-config-template.json   # Template konfigurasi (tanpa secrets)
```

> ⚠️ Jangan pernah commit Bot Token atau API Key ke repository!  
> Gunakan `.env` file atau environment variable.

---

## 🔗 Referensi

- [OpenClaw Documentation](https://github.com/openclaw)
- [Telegram Bot API](https://core.telegram.org/bots/api)
- [BotFather Guide](https://core.telegram.org/bots#botfather)

---

*Part of [Budhi's AI Engineer Portfolio](https://github.com/budhi/ai-portfolio)*
