# HC/Dark API

Dokumentasi lengkap API HC/Dark yang sudah terintegrasi langsung ke API BotMultiSell.

## Base URL Publik

```text
https://api.rajaserver.web.id
```

Client tidak perlu mengetahui port internal dan tidak perlu menjalankan Bot HC terpisah.

## Arsitektur

```text
Client
  ↓
Cloudflare Tunnel
  ↓
BotMultiSell API
  ↓
Generator HC/Dark terintegrasi
```

Semua endpoint HC/Dark tersedia melalui prefix:

```text
/api/v1/hcdark
```

## Authentication

API key menggunakan API key reseller dari BotMultiSell.

Header wajib untuk semua endpoint selain health:

```http
Authorization: Bearer rsl_API_KEY
```

API key dibuat dan dikelola oleh BotMultiSell. Jangan membuat API key baru di Bot HC.

---

# Endpoint

## 1. Health Check

```http
GET /api/v1/hcdark/health
```

URL lengkap:

```text
https://api.rajaserver.web.id/api/v1/hcdark/health
```

Tidak membutuhkan API key.

### Contoh cURL

```bash
curl -i "https://api.rajaserver.web.id/api/v1/hcdark/health"
```

### Response

```json
{
  "success": true,
  "status": "ok",
  "service": "bot-hc"
}
```

---

## 2. Daftar Template SSH/HC

```http
GET /api/v1/hcdark/templates
```

### cURL

```bash
curl -s "https://api.rajaserver.web.id/api/v1/hcdark/templates" \
  -H "Authorization: Bearer rsl_API_KEY"
```

### Response

```json
{
  "success": true,
  "data": [
    {
      "key": "ilped",
      "title": "TSEL ILPED",
      "payload": "GET / HTTP/1.1...",
      "proxy": "api.quipper.com:443",
      "sni": "[host]"
    }
  ]
}
```

Gunakan nilai `key` sebagai nilai field `type` pada endpoint generate. Jangan menggunakan `title`.

### Menampilkan key dan title saja

```bash
curl -s "https://api.rajaserver.web.id/api/v1/hcdark/templates" \
  -H "Authorization: Bearer rsl_API_KEY" \
  | jq -r '.data[] | "\(.key) - \(.title)"'
```

### Daftar template V2Ray

Template V2Ray digunakan untuk URI `vmess://`, `vless://`, dan `trojan://`.

```http
GET /api/v1/hcdark/templates?kind=v2ray
```

```bash
curl -s "https://api.rajaserver.web.id/api/v1/hcdark/templates?kind=v2ray" \
  -H "Authorization: Bearer rsl_API_KEY"
```

Ambil nilai `key` dari response tersebut, lalu gunakan sebagai `type` pada generate.

---

# 3. Generate Konfigurasi

```http
POST /api/v1/hcdark/generate
```

Header:

```http
Authorization: Bearer rsl_API_KEY
Content-Type: application/json
```

Mode yang tersedia:

| Mode | File output | Input |
|---|---|---|
| `hc` | `.hc` | SSH atau URI |
| `dark` | `.dark` | SSH atau URI |
| `slowdns` | `.hc` | SSH atau URI SlowDNS |

---

## 3.1 Generate HC dari SSH

```bash
curl -i -X POST \
  "https://api.rajaserver.web.id/api/v1/hcdark/generate" \
  -H "Authorization: Bearer rsl_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "username": "trial123",
    "password": "password123",
    "host": "sg.example.com",
    "port": 443,
    "mode": "hc",
    "type": "ilped",
    "filename": "trial123.hc"
  }'
```

## 3.2 Generate Dark dari SSH

```bash
curl -i -X POST \
  "https://api.rajaserver.web.id/api/v1/hcdark/generate" \
  -H "Authorization: Bearer rsl_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "username": "trial123",
    "password": "password123",
    "host": "sg.example.com",
    "port": 443,
    "mode": "dark",
    "type": "ilped",
    "filename": "trial123.dark"
  }'
```

## 3.3 Generate dari URI VLESS

```bash
curl -i -X POST \
  "https://api.rajaserver.web.id/api/v1/hcdark/generate" \
  -H "Authorization: Bearer rsl_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "uri": "vless://UUID@server.com:443?type=ws&path=%2F#Trial",
    "mode": "hc",
    "filename": "trial-vless.hc"
  }'
```

URI yang didukung:

```text
vmess://...
vless://...
trojan://...
```

## 3.4 Generate VMess dengan Template V2Ray

Ambil `key` dari endpoint:

```bash
curl -s "https://api.rajaserver.web.id/api/v1/hcdark/templates?kind=v2ray" \
  -H "Authorization: Bearer rsl_API_KEY"
```

Misalnya key template yang dipilih adalah `vmess_ws`.

```bash
curl -i -X POST \
  "https://api.rajaserver.web.id/api/v1/hcdark/generate" \
  -H "Authorization: Bearer rsl_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "uri": "vmess://BASE64_CONFIG",
    "type": "edu",
    "mode": "hc",
    "filename": "trial-vmess.hc"
  }'
```

## 3.5 Generate VLESS dengan Template V2Ray

```bash
curl -i -X POST \
  "https://api.rajaserver.web.id/api/v1/hcdark/generate" \
  -H "Authorization: Bearer rsl_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "uri": "vless://UUID@server.com:443?type=ws&path=%2F#Trial",
    "type": "edu",
    "mode": "hc",
    "filename": "trial-vless.hc"
  }'
```

## 3.6 Generate Trojan dengan Template V2Ray

```bash
curl -i -X POST \
  "https://api.rajaserver.web.id/api/v1/hcdark/generate" \
  -H "Authorization: Bearer rsl_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "uri": "trojan://PASSWORD@server.com:443?type=ws&path=%2F#Trial",
    "type": "edu",
    "mode": "hc",
    "filename": "trial-trojan.hc"
  }'
```

> `vmess_ws`, `vless_ws`, dan `trojan_ws` hanya contoh. Gunakan `key` yang benar-benar muncul dari response `kind=v2ray`.

## 3.7 Generate VMess ke HC

Gunakan URI VMess lengkap dalam format:

```text
vmess://BASE64_CONFIG
```

Contoh cURL:

```bash
curl -i -X POST \
  "https://api.rajaserver.web.id/api/v1/hcdark/generate" \
  -H "Authorization: Bearer rsl_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "uri": "vmess://eyJhZGQiOiJzZy5leGFtcGxlLmNvbSIsInBvcnQiOiI0NDMiLCJpZCI6IlVVSUQtQUNDT1VOVCIsImFpZCI6IjAiLCJuZXQiOiJ3cyIsInBhdGgiOiIvIiwidGxzIjoidGxzIiwicHMiOiJ0cmlhbCJ9",
    "mode": "hc",
    "filename": "trial-vmess.hc"
  }'
```

## 3.5 Generate VMess ke Dark

```bash
curl -i -X POST \
  "https://api.rajaserver.web.id/api/v1/hcdark/generate" \
  -H "Authorization: Bearer rsl_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "uri": "vmess://eyJhZGQiOiJzZy5leGFtcGxlLmNvbSIsInBvcnQiOiI0NDMiLCJpZCI6IlVVSUQtQUNDT1VOVCIsImFpZCI6IjAiLCJuZXQiOiJ3cyIsInBhdGgiOiIvIiwidGxzIjoidGxzIiwicHMiOiJ0cmlhbCJ9",
    "mode": "dark",
    "filename": "trial-vmess.dark"
  }'
```

## 3.6 Generate Dark dari URI VLESS

```bash
curl -i -X POST \
  "https://api.rajaserver.web.id/api/v1/hcdark/generate" \
  -H "Authorization: Bearer rsl_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "uri": "vless://UUID@server.com:443?type=ws&path=%2F#Trial",
    "mode": "dark",
    "filename": "trial-vless.dark"
  }'
```

## 3.7 Custom Payload, Proxy, dan SNI

```bash
curl -i -X POST \
  "https://api.rajaserver.web.id/api/v1/hcdark/generate" \
  -H "Authorization: Bearer rsl_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "username": "trial123",
    "password": "password123",
    "host": "sg.example.com",
    "port": 443,
    "mode": "hc",
    "type": "custom",
    "payload": "GET / HTTP/1.1[crlf]Host: bug.example.com[crlf][crlf]",
    "proxy": "bug.example.com:80",
    "sni": "bug.example.com",
    "filename": "trial-custom.hc"
  }'
```

## 3.6 Generate SlowDNS dari SSH

```json
{
  "username": "trial123",
  "password": "password123",
  "host": "sg.example.com",
  "port": 443,
  "mode": "slowdns",
  "nsDomain": "ns.example.com",
  "pubKey": "PUBLIC_KEY",
  "filename": "trial-slowdns.hc"
}
```

Jika host sudah terdaftar pada database server, `nsDomain` dan `pubKey` dapat menggunakan data server tersebut. Jika belum, keduanya wajib dikirim.

---

# 4. Response Generate

Response berhasil:

```json
{
  "success": true,
  "data": {
    "success": true,
    "fileName": "trial123.hc",
    "downloadUrl": "/api/v1/hcdark/files/trial123.hc",
    "expiresIn": 3600000
  }
}
```

URL download lengkap:

```text
https://api.rajaserver.web.id/api/v1/hcdark/files/trial123.hc
```

`expiresIn` menggunakan milidetik. Nilai `3600000` berarti file disimpan selama 1 jam.

---

# 5. Download File

```http
GET /api/v1/hcdark/files/{filename}
```

Contoh URL:

```text
https://api.rajaserver.web.id/api/v1/hcdark/files/trial123.hc
```

Endpoint download membutuhkan API key.

### Linux/macOS

```bash
curl -L \
  "https://api.rajaserver.web.id/api/v1/hcdark/files/trial123.hc" \
  -H "Authorization: Bearer rsl_API_KEY" \
  -o trial123.hc
```

### PowerShell

```powershell
Invoke-WebRequest `
  -Uri "https://api.rajaserver.web.id/api/v1/hcdark/files/trial123.hc" `
  -Headers @{ Authorization = "Bearer rsl_API_KEY" } `
  -OutFile ".\trial123.hc"
```

### JavaScript/Node.js

```js
const fileUrl = 'https://api.rajaserver.web.id/api/v1/hcdark/files/trial123.hc';

const response = await fetch(fileUrl, {
  headers: {
    Authorization: `Bearer ${apiKey}`
  }
});

if (!response.ok) {
  throw new Error(`Download gagal: HTTP ${response.status}`);
}

const buffer = Buffer.from(await response.arrayBuffer());
```

Browser biasa tidak dapat mengakses URL download jika tidak mengirim header `Authorization`. Untuk website, gunakan backend proxy atau signed download URL.

---

# 6. Field Request

| Field | Wajib | Keterangan |
|---|---:|---|
| `username` | Kondisional | Username SSH |
| `password` | Kondisional | Password SSH |
| `host` | Kondisional | Host SSH |
| `port` | Tidak | Port SSH, default `443` |
| `uri` | Kondisional | URI VMess, VLESS, atau Trojan |
| `mode` | Ya | `hc`, `dark`, atau `slowdns` |
| `type` | HC/Dark | Key dari endpoint templates |
| `filename` | Tidak | Nama file hasil |
| `nsDomain` | SlowDNS | Domain nameserver |
| `pubKey` | SlowDNS | Public key SlowDNS |
| `payload` | Tidak | Custom payload |
| `proxy` | Tidak | Custom proxy |
| `sni` | Tidak | Custom SNI |
| `v2raySni` | Tidak | Alternatif SNI V2Ray |
| `bug` | Tidak | Parameter bug tambahan |
| `wildcard` | Tidak | Parameter wildcard |
| `customNote` | Tidak | Note konfigurasi untuk SlowDNS; jika tidak dikirim, note kosong |
| `note` | Tidak | Alias dari `customNote` |

Untuk SlowDNS, note dapat dikirim langsung dari request tanpa bergantung pada `database/notehc.json`:

```json
{
  "mode": "slowdns",
  "username": "trial123",
  "password": "password123",
  "host": "sg.example.com",
  "nsDomain": "ns.example.com",
  "pubKey": "PUBLIC_KEY",
  "customNote": "Akun trial - berlaku 1 hari"
}
```

Jika `customNote` dan `note` tidak dikirim, note otomatis kosong. File `database/notehc.json` tidak digunakan lagi sebagai fallback.

---

# 7. Error Response

```json
{
  "success": false,
  "code": "HC_GENERATE_ERROR",
  "message": "Pesan error"
}
```

Kode error umum:

| HTTP | Code | Keterangan |
|---:|---|---|
| `400` | `INVALID_REQUEST` | Field request tidak lengkap |
| `400` | `INVALID_MODE` | Mode bukan `hc`, `dark`, atau `slowdns` |
| `400` | `SLOWDNS_PARAMS_REQUIRED` | `nsDomain` atau `pubKey` belum ada |
| `401` | `INVALID_API_KEY` | API key tidak valid |
| `403` | - | Akun reseller tidak aktif |
| `404` | `FILE_NOT_FOUND` | File sudah expired atau tidak ada |
| `429` | `RATE_LIMIT_EXCEEDED` | Terlalu banyak request |
| `500` | `HC_GENERATE_ERROR` | Gagal membuat konfigurasi |

---

# 8. Contoh Alur Integrasi

1. Client mengambil template dari `/api/v1/hcdark/templates`.
2. Client memilih `key`, misalnya `ilped`.
3. Client mengirim request ke `/api/v1/hcdark/generate`.
4. API mengembalikan `fileName` dan `downloadUrl`.
5. Client mengunduh file memakai header Bearer API key.
6. File dikirimkan ke user melalui WhatsApp, Telegram, website, atau aplikasi lain.

Data server SlowDNS (`servers.json`) juga diambil otomatis dari repository GitHub API-HCDARK saat request diproses. Tidak perlu menyimpan daftar server secara manual di client.

API key yang digunakan adalah API key reseller BotMultiSell dan harus dikirim pada setiap request yang membutuhkan autentikasi.
