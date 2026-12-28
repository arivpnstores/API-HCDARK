# HC/Dark API Gateway

Dokumentasi endpoint HC/Dark yang disediakan oleh BotMultiSell.

## Arsitektur

```text
Client publik -> BotMultiSell :4345 -> Bot HC internal :9889
```

Client tidak perlu mengakses port `9889` secara langsung.

## Konfigurasi

### BotMultiSell `.env`

```env
API_PORT=4345
HC_API_URL=http://127.0.0.1:9889
```

### Bot HC `.env`

```env
API_PORT=9889
PUBLIC_BASE_URL=http://127.0.0.1:9889
```

API key cukup dikirim oleh client ke endpoint BotMultiSell. BotMultiSell yang memvalidasi API key tersebut melalui sistem reseller, lalu meneruskan request ke Bot HC melalui jaringan internal.

## Authentication

Semua endpoint selain health menggunakan Bearer token dari API key BotMultiSell:

```http
Authorization: Bearer API_KEY_BOTMULTISELL
```

## Base URL

```text
http://IP-PUBLIC-VPS:4345
```

Jika menggunakan domain:

```text
https://api.domain.com
```

## Endpoint

### Health check

```http
GET /api/v1/hcdark/health
```

Tidak membutuhkan API key.

Response:

```json
{
  "success": true,
  "status": "ok",
  "service": "bot-hc"
}
```

### Daftar template

```http
GET /api/v1/hcdark/templates
```

Header:

```http
Authorization: Bearer API_KEY
```

Untuk template V2Ray:

```http
GET /api/v1/hcdark/templates?kind=v2ray
```

Response:

```json
{
  "success": true,
  "data": [
    {
      "key": "template_key",
      "title": "Nama Template",
      "payload": "...",
      "proxy": "...",
      "sni": "..."
    }
  ]
}
```

Gunakan nilai `key` sebagai `type` saat generate.

### Generate konfigurasi

```http
POST /api/v1/hcdark/generate
```

Header:

```http
Authorization: Bearer API_KEY
Content-Type: application/json
```

Mode yang tersedia:

```text
slowdns -> file .hc
hc      -> file .hc
dark    -> file .dark
```

#### Generate HC dari SSH

```json
{
  "username": "trial123",
  "password": "password123",
  "host": "sg.example.com",
  "port": 443,
  "mode": "hc",
  "type": "KEY_TEMPLATE",
  "filename": "trial123.hc",
  "duration": "1h"
}
```

#### Generate Dark dari SSH

```json
{
  "username": "trial123",
  "password": "password123",
  "host": "sg.example.com",
  "port": 443,
  "mode": "dark",
  "type": "KEY_TEMPLATE",
  "filename": "trial123.dark"
}
```

#### Generate dari URI VLESS/VMess/Trojan

```json
{
  "uri": "vless://UUID@server.com:443?type=ws&path=%2F#Trial",
  "mode": "hc",
  "filename": "trial-vless.hc"
}
```

URI yang didukung:

```text
vmess://...
vless://...
trojan://...
```

#### Custom payload, proxy, dan SNI

```json
{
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
}
```

Response sukses:

```json
{
  "success": true,
  "data": {
    "success": true,
    "fileName": "trial123.hc",
    "downloadUrl": "http://127.0.0.1:9889/api/v1/files/trial123.hc",
    "expiresIn": 3600000
  }
}
```

> Jika `downloadUrl` masih menunjuk ke `127.0.0.1:9889`, gunakan endpoint download gateway berikut melalui IP/domain BotMultiSell.

### Download file

```http
GET /api/v1/hcdark/files/{filename}
```

Header:

```http
Authorization: Bearer API_KEY
```

Contoh:

```bash
curl -L "http://IP-PUBLIC-VPS:4345/api/v1/hcdark/files/trial123.hc" \
  -H "Authorization: Bearer API_KEY" \
  -o trial123.hc
```

## Contoh lengkap cURL

```bash
curl -X POST "http://IP-PUBLIC-VPS:4345/api/v1/hcdark/generate" \
  -H "Authorization: Bearer API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "username": "trial123",
    "password": "password123",
    "host": "sg.example.com",
    "port": 443,
    "mode": "hc",
    "type": "KEY_TEMPLATE",
    "filename": "trial123.hc"
  }'
```

## Error response

```json
{
  "success": false,
  "code": "HC_UPSTREAM_ERROR",
  "message": "Gagal membuat konfigurasi HC"
}
```

Kode umum:

- `401` - API key tidak valid
- `403` - akun tidak memiliki akses
- `429` - rate limit terlampaui
- `502` - Bot HC internal tidak dapat diakses
