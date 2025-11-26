# 🌉 VPN Bridge Worker

> Cloudflare Worker untuk menjembatani komunikasi aman antara layanan internal dengan VPN VPS API

[![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-f38020?logo=cloudflare)](https://workers.cloudflare.com/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## 📋 Daftar Isi

- [Tentang Project](#-tentang-project)
- [Fitur Utama](#-fitur-utama)
- [Arsitektur](#-arsitektur)
- [Konfigurasi](#%EF%B8%8F-konfigurasi)
  - [KV Namespace](#1-kv-namespace)
  - [Environment Variables](#2-environment-variables)
- [API Endpoint](#-api-endpoint)
- [Format Request](#-format-request)
- [Signature](#-signature)
- [Contoh Penggunaan](#-contoh-penggunaan)
- [Integration Helper](#-integration-helper)
- [Response Format](#-response-format)
- [Keamanan](#-keamanan)

---

## 🎯 Tentang Project

**VPN Bridge Worker** adalah Cloudflare Worker yang berfungsi sebagai **jembatan aman** antara berbagai layanan internal (bot, panel, service lain) dengan **VPN VPS API** yang mendukung protokol VMESS, VLESS, TROJAN, dan SSH.

Worker ini tidak dapat dipanggil langsung oleh user biasa. Hanya service yang memiliki `INTERNAL_SECRET` dan menggunakan `memberId` yang terdaftar yang dapat berinteraksi.

---

## ✨ Fitur Utama

- 🔐 **Keamanan Berlapis**
  - Bearer Token Authentication
  - Member ID Whitelist
  - Signature-based Verification
  
- 🌐 **Multi-Server Support**
  - Konfigurasi per server via KV
  - Fleksibel untuk berbagai lokasi server
  
- 🛠️ **Operasi Lengkap**
  - `create` - Buat akun VPN baru
  - `renew` - Perpanjang akun existing
  - `delete` - Hapus akun
  - `checkuser` - Cek status user
  - `backup` - Backup konfigurasi server
  - `restore` - Restore konfigurasi server
  - `health` - Health check VPS
  
- 📡 **Multi-Protocol**
  - VMESS
  - VLESS
  - TROJAN
  - SSH

---

## 🏗️ Arsitektur

```
┌─────────────────────────────────────┐
│  Service Luar                       │
│  (Bot / Panel / Backend)            │
└──────────────┬──────────────────────┘
               │
               │ HTTPS + Bearer + Signature
               │
┌──────────────▼──────────────────────┐
│  Cloudflare Worker                  │
│  (VPN Bridge)                       │
│                                     │
│  ✓ Bearer Auth                      │
│  ✓ Member ID Validation             │
│  ✓ Signature Verification           │
│  ✓ Server Config from KV            │
└──────────────┬──────────────────────┘
               │
               │ HTTP Request
               │
┌──────────────▼──────────────────────┐
│  VPS VPN API (Port 5888)            │
│                                     │
│  • Create/Renew/Delete Accounts     │
│  • Check User Status                │
│  • Backup/Restore Config            │
└─────────────────────────────────────┘
```

---

## ⚙️ Konfigurasi

### 1. KV Namespace

#### Setup di Cloudflare Dashboard

1. Buat KV namespace dengan nama `vpn-servers`
2. Di Worker Settings → **KV Namespace Bindings**:
   - Variable name: `VPN_SERVERS`
   - KV namespace: `vpn-servers`

#### Struktur Data per Server

Setiap server dikonfigurasi sebagai entry terpisah di KV:

**Key**: `sg1`

```json
{
  "serverId": "sg1.akun.com:5888",
  "protocolOpen": ["ssh", "vmess", "vless", "trojan"],
  "serviceOpen": ["create", "renew", "delete", "checkuser", "backup", "restore", "health"],
  "shortIndex": 1,
  "authKey": "YOUR_VPS_AUTH_KEY"
}
```

**Key**: `id1`

```json
{
  "serverId": "id1.akun.com:5888",
  "protocolOpen": ["vmess", "vless", "trojan"],
  "serviceOpen": ["create", "renew", "delete", "checkuser", "health"],
  "shortIndex": 3,
  "authKey": "YOUR_VPS_AUTH_KEY"
}
```

#### Penjelasan Field

| Field | Type | Deskripsi |
|-------|------|-----------|
| `serverId` | string | Host dan port VPS API (tanpa `http://`) |
| `protocolOpen` | array | Protokol yang diizinkan: `ssh`, `vmess`, `vless`, `trojan` |
| `serviceOpen` | array | Service yang diizinkan untuk server ini |
| `shortIndex` | number | Index unik server untuk signature |
| `authKey` | string | Auth key yang sesuai dengan `AUTHKEY` di VPS |

---

### 2. Environment Variables

Tambahkan di Worker Settings → **Environment Variables**:

| Variable | Type | Contoh | Fungsi |
|----------|------|--------|--------|
| `INTERNAL_SECRET` | Secret | `9Kj2...` (128 char) | Bearer token & signature seed |
| `ALLOWED_MEMBER_IDS` | Secret | `FDZ1234,FDZ5678` | Whitelist member ID |

#### INTERNAL_SECRET

Digunakan untuk:
1. **Bearer Authentication**: Request header harus berisi `Authorization: Bearer INTERNAL_SECRET`
2. **Signature Calculation**: Bagian dari rumus signature

#### ALLOWED_MEMBER_IDS

Format: string dengan separator koma

```
ALLOWED_MEMBER_IDS = FDZ1234,FDZ5678,PARTNER001
```

- Jika diisi: Hanya request dengan `memberId` dalam list yang diterima
- Jika kosong: Tidak ada validasi whitelist (tidak disarankan)

---

## 🔌 API Endpoint

Base URL: `https://vpn-bridge.example.workers.dev`

### Health Check

```http
GET /health
```

**Response:**
```json
{
  "ok": true,
  "service": "Auvyn-vpn",
  "time": "2025-11-26T05:55:12.123Z"
}
```

### Main API

```http
POST /api
Authorization: Bearer {INTERNAL_SECRET}
Content-Type: application/json
```

---

## 📝 Format Request

### Parameter Wajib

Setiap request ke `/api` harus memiliki field berikut:

| Field | Type | Required | Deskripsi |
|-------|------|----------|-----------|
| `serverKey` | string | ✅ | Key server di KV (contoh: `sg1`) |
| `service` | string | ✅ | Jenis operasi yang diminta |
| `protocol` | string | Conditional | Protokol VPN yang digunakan |
| `memberId` | string | ✅ | ID member terdaftar |
| `sign` | string | ✅ | Signature untuk validasi |

### Service: CREATE

Membuat akun VPN baru.

**Parameter Tambahan:**

| Field | Type | Required | Deskripsi |
|-------|------|----------|-----------|
| `username` | string | ✅ | Username akun VPN |
| `duration` | number | ✅ | Durasi aktif (hari) |
| `quota` | string | ❌ | Kuota data (contoh: `10GB`) |
| `ipLimit` | number | ❌ | Batas IP concurrent |
| `password` | string | SSH only | Password untuk SSH |

**Endpoint Mapping:**
- VMESS → `/createvmess`
- VLESS → `/createvless`
- TROJAN → `/createtrojan`
- SSH → `/createssh`

### Service: RENEW

Perpanjang akun existing.

**Parameter Tambahan:**

| Field | Type | Required | Deskripsi |
|-------|------|----------|-----------|
| `username` | string | ✅ | Username akun |
| `duration` | number | ✅ | Durasi perpanjangan (hari) |
| `quota` | string | ❌ | Kuota data baru |
| `ipLimit` | number | ❌ | Batas IP baru |

**Endpoint Mapping:**
- VMESS → `/renewvmess?user=&masaaktif=&quota=&iplimit=`
- VLESS → `/renewvless?user=&masaaktif=&quota=&iplimit=`
- TROJAN → `/renewtrojan?user=&masaaktif=&quota=&iplimit=`
- SSH → `/renewssh?user=&days=`

### Service: DELETE

Hapus akun VPN.

**Parameter Tambahan:**

| Field | Type | Required | Deskripsi |
|-------|------|----------|-----------|
| `username` | string | ✅ | Username yang akan dihapus |

**Endpoint Mapping:**
- VMESS → `/deletevmess`
- VLESS → `/deletevless`
- TROJAN → `/deletetrojan`
- SSH → `/deletessh`

### Service: CHECKUSER

Cek status dan info user.

Tidak ada parameter tambahan khusus.

**Endpoint Mapping:**
- VMESS → `/cekuservmess`
- VLESS → `/cekuservless`
- TROJAN → `/cekusertrojan`
- SSH → `/cekuserssh`

### Service: BACKUP / RESTORE / HEALTH

**Endpoint Mapping:**
- `backup` → `/backupserver`
- `restore` → `/restoreserver`
- `health` → `/health`

> **Note:** `protocol` tetap diperlukan untuk signature, tapi tidak digunakan dalam URL VPS.

---

## 🔐 Signature

### Formula

```
sign = serverId + service + protocol + shortIndex + memberId + INTERNAL_SECRET
```

### Komponen

| Komponen | Sumber | Contoh |
|----------|--------|--------|
| `serverId` | KV Config | `sg1.akun.com:5888` |
| `service` | Request Body | `create` |
| `protocol` | Request Body | `vmess` |
| `shortIndex` | KV Config | `1` (as string) |
| `memberId` | Request Body | `FDZ1234` |
| `INTERNAL_SECRET` | Environment | `SUPER_SECRET_123` |

### Contoh Perhitungan

```javascript
// Data
serverId   = "sg1.akun.com:5888"
service    = "create"
protocol   = "vmess"
shortIndex = "1"
memberId   = "FDZ1234"
INTERNAL_SECRET = "SUPER_SECRET_123"

// Signature
sign = "sg1.akun.com:5888createvmess1FDZ1234SUPER_SECRET_123"
```

> ⚠️ **Penting**: Signature adalah konkatenasi string sederhana, bukan hash.

---

## 💡 Contoh Penggunaan

### 1. Create VMESS Account

```bash
curl -X POST "https://vpn-bridge.example.workers.dev/api" \
  -H "Authorization: Bearer SUPER_SECRET_123" \
  -H "Content-Type: application/json" \
  -d '{
    "serverKey": "sg1",
    "service": "create",
    "protocol": "vmess",
    "memberId": "FDZ1234",
    "username": "john",
    "duration": 30,
    "quota": "10GB",
    "ipLimit": 3,
    "sign": "sg1.akun.com:5888createvmess1FDZ1234SUPER_SECRET_123"
  }'
```

### 2. Create SSH Account

```bash
curl -X POST "https://vpn-bridge.example.workers.dev/api" \
  -H "Authorization: Bearer SUPER_SECRET_123" \
  -H "Content-Type: application/json" \
  -d '{
    "serverKey": "sg1",
    "service": "create",
    "protocol": "ssh",
    "memberId": "FDZ1234",
    "username": "john",
    "password": "secret123",
    "duration": 30,
    "quota": "10GB",
    "ipLimit": 2,
    "sign": "sg1.akun.com:5888createssh1FDZ1234SUPER_SECRET_123"
  }'
```

### 3. Renew VMESS Account

```bash
curl -X POST "https://vpn-bridge.example.workers.dev/api" \
  -H "Authorization: Bearer SUPER_SECRET_123" \
  -H "Content-Type: application/json" \
  -d '{
    "serverKey": "sg1",
    "service": "renew",
    "protocol": "vmess",
    "memberId": "FDZ1234",
    "username": "john",
    "duration": 7,
    "quota": "5GB",
    "ipLimit": 3,
    "sign": "sg1.akun.com:5888renewvmess1FDZ1234SUPER_SECRET_123"
  }'
```

### 4. Delete VLESS Account

```bash
curl -X POST "https://vpn-bridge.example.workers.dev/api" \
  -H "Authorization: Bearer SUPER_SECRET_123" \
  -H "Content-Type: application/json" \
  -d '{
    "serverKey": "sg1",
    "service": "delete",
    "protocol": "vless",
    "memberId": "FDZ1234",
    "username": "john",
    "sign": "sg1.akun.com:5888deletevless1FDZ1234SUPER_SECRET_123"
  }'
```

### 5. Check TROJAN User

```bash
curl -X POST "https://vpn-bridge.example.workers.dev/api" \
  -H "Authorization: Bearer SUPER_SECRET_123" \
  -H "Content-Type: application/json" \
  -d '{
    "serverKey": "sg1",
    "service": "checkuser",
    "protocol": "trojan",
    "memberId": "FDZ1234",
    "sign": "sg1.akun.com:5888checkusertrojan1FDZ1234SUPER_SECRET_123"
  }'
```

### 6. Backup Server

```bash
curl -X POST "https://vpn-bridge.example.workers.dev/api" \
  -H "Authorization: Bearer SUPER_SECRET_123" \
  -H "Content-Type: application/json" \
  -d '{
    "serverKey": "sg1",
    "service": "backup",
    "protocol": "info",
    "memberId": "FDZ1234",
    "sign": "sg1.akun.com:5888backupinfo1FDZ1234SUPER_SECRET_123"
  }'
```

---

## 🔧 Integration Helper

### Node.js Example

```javascript
const fetch = require("node-fetch");

const WORKER_BASE_URL = "https://vpn-bridge.example.workers.dev";
const INTERNAL_SECRET = process.env.INTERNAL_SECRET;
const MEMBER_ID = "FDZ1234";

// Konfigurasi server (harus sama dengan KV)
const SERVER_CONFIG = {
  sg1: {
    serverId: "sg1.akun.com:5888",
    shortIndex: 1
  },
  id1: {
    serverId: "id1.akun.com:5888",
    shortIndex: 3
  }
};

/**
 * Build signature untuk request
 */
function buildSign({ serverKey, service, protocol, memberId }) {
  const cfg = SERVER_CONFIG[serverKey];
  if (!cfg) {
    throw new Error(`Unknown serverKey: ${serverKey}`);
  }
  
  const { serverId, shortIndex } = cfg;
  return `${serverId}${service}${protocol}${shortIndex}${memberId}${INTERNAL_SECRET}`;
}

/**
 * Create VMESS account
 */
async function createVmess({ serverKey, username, duration, quota, ipLimit }) {
  const service = "create";
  const protocol = "vmess";
  
  const sign = buildSign({
    serverKey,
    service,
    protocol,
    memberId: MEMBER_ID
  });
  
  const response = await fetch(`${WORKER_BASE_URL}/api`, {
    method: "POST",
    headers: {
      "Authorization": `Bearer ${INTERNAL_SECRET}`,
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      serverKey,
      service,
      protocol,
      memberId: MEMBER_ID,
      username,
      duration,
      quota,
      ipLimit,
      sign
    })
  });
  
  return await response.json();
}

/**
 * Renew account
 */
async function renewAccount({ serverKey, protocol, username, duration, quota, ipLimit }) {
  const service = "renew";
  
  const sign = buildSign({
    serverKey,
    service,
    protocol,
    memberId: MEMBER_ID
  });
  
  const response = await fetch(`${WORKER_BASE_URL}/api`, {
    method: "POST",
    headers: {
      "Authorization": `Bearer ${INTERNAL_SECRET}`,
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      serverKey,
      service,
      protocol,
      memberId: MEMBER_ID,
      username,
      duration,
      quota,
      ipLimit,
      sign
    })
  });
  
  return await response.json();
}

/**
 * Delete account
 */
async function deleteAccount({ serverKey, protocol, username }) {
  const service = "delete";
  
  const sign = buildSign({
    serverKey,
    service,
    protocol,
    memberId: MEMBER_ID
  });
  
  const response = await fetch(`${WORKER_BASE_URL}/api`, {
    method: "POST",
    headers: {
      "Authorization": `Bearer ${INTERNAL_SECRET}`,
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      serverKey,
      service,
      protocol,
      memberId: MEMBER_ID,
      username,
      sign
    })
  });
  
  return await response.json();
}

/**
 * Check user status
 */
async function checkUser({ serverKey, protocol }) {
  const service = "checkuser";
  
  const sign = buildSign({
    serverKey,
    service,
    protocol,
    memberId: MEMBER_ID
  });
  
  const response = await fetch(`${WORKER_BASE_URL}/api`, {
    method: "POST",
    headers: {
      "Authorization": `Bearer ${INTERNAL_SECRET}`,
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      serverKey,
      service,
      protocol,
      memberId: MEMBER_ID,
      sign
    })
  });
  
  return await response.json();
}

// Export functions
module.exports = {
  createVmess,
  renewAccount,
  deleteAccount,
  checkUser
};
```

### Usage Example

```javascript
const vpnBridge = require('./vpn-bridge-helper');

// Create VMESS account
async function main() {
  try {
    const result = await vpnBridge.createVmess({
      serverKey: "sg1",
      username: "john_doe",
      duration: 30,
      quota: "10GB",
      ipLimit: 3
    });
    
    console.log("Account created:", result);
  } catch (error) {
    console.error("Error:", error);
  }
}

main();
```

---

## 📤 Response Format

### Success Response

```json
{
  "ok": true,
  "serverKey": "sg1",
  "service": "create",
  "protocol": "vmess",
  "memberId": "FDZ1234",
  "upstream": {
    "status": 200,
    "bodyType": "text",
    "body": "Account created successfully"
  }
}
```

Jika upstream mengembalikan JSON:

```json
{
  "ok": true,
  "serverKey": "sg1",
  "service": "checkuser",
  "protocol": "vmess",
  "memberId": "FDZ1234",
  "upstream": {
    "status": 200,
    "bodyType": "json",
    "body": {
      "username": "john",
      "expired": "2025-12-26",
      "quota": "5GB",
      "remaining": "3.2GB"
    }
  }
}
```

### Error Response

#### Unauthorized

```json
{
  "ok": false,
  "error": "UNAUTHORIZED",
  "message": "Invalid bearer token"
}
```

#### Member Not Allowed

```json
{
  "ok": false,
  "error": "MEMBER_NOT_ALLOWED",
  "message": "Member ID tidak terdaftar / tidak diizinkan"
}
```

#### Invalid Signature

```json
{
  "ok": false,
  "error": "INVALID_SIGN",
  "message": "Signature tidak valid"
}
```

### Error Codes

| Code | Deskripsi |
|------|-----------|
| `UNAUTHORIZED` | Bearer token tidak valid |
| `MEMBER_NOT_ALLOWED` | Member ID tidak dalam whitelist |
| `BAD_REQUEST` | Request tidak lengkap/invalid |
| `SERVER_NOT_FOUND` | Server key tidak ditemukan di KV |
| `SERVER_CONFIG_INVALID` | Konfigurasi server di KV tidak valid |
| `SERVICE_NOT_ALLOWED` | Service tidak diizinkan untuk server |
| `PROTOCOL_NOT_ALLOWED` | Protocol tidak diizinkan untuk server |
| `MISSING_SIGN` | Signature tidak disertakan |
| `MISSING_MEMBER_ID` | Member ID tidak disertakan |
| `INVALID_SIGN` | Signature tidak sesuai |
| `BUILD_UPSTREAM_URL_FAILED` | Gagal membangun URL upstream |
| `UPSTREAM_FETCH_ERROR` | Error saat fetch ke VPS |

---

## 🔒 Keamanan

### Best Practices

#### 1. Secret Management

- ❌ **Jangan pernah** menaruh `INTERNAL_SECRET` di frontend
- ❌ **Jangan log** `INTERNAL_SECRET` atau `sign` ke log publik
- ✅ Simpan di environment variables yang aman
- ✅ Rotate secret secara berkala

#### 2. Member ID

- ✅ Gunakan ID yang panjang dan random
- ✅ Format: `PREFIX` + `RANDOM_STRING` (contoh: `FDZ_a8f3k2m9`)
- ✅ Minimum 8 karakter

#### 3. Rate Limiting

Disarankan menambahkan rate limiting di Cloudflare:

- **WAF Rules**: Batasi request per IP
- **Rate Limiting Rules**: 
  - Path: `/api`
  - Limit: 100 requests per 10 minutes per IP

#### 4. IP Whitelist (Optional)

Untuk keamanan ekstra, whitelist IP service backend:

```
Settings → Security → WAF → Custom Rules
IF (path equals "/api" AND ip.src not in {1.2.3.4 5.6.7.8})
THEN Block
```

#### 5. Monitoring

Monitor logs untuk:
- Failed authentication attempts
- Invalid signature attempts
- Unusual traffic patterns
- Error rate spikes

### Security Checklist

- [ ] `INTERNAL_SECRET` minimal 128 karakter random
- [ ] `ALLOWED_MEMBER_IDS` terisi dengan ID yang valid
- [ ] Rate limiting aktif di Cloudflare
- [ ] VPS API hanya menerima request dari Worker
- [ ] Logs tidak mencatat sensitive data
- [ ] Regular audit access logs
- [ ] Rotate secrets setiap 3-6 bulan

---

## 📞 Support

Jika ada pertanyaan atau issue:

1. Check dokumentasi terlebih dahulu
2. Review error response untuk detail error
3. Pastikan konfigurasi KV sudah benar
4. Verify signature calculation

---

## 📄 License

MIT License - Feel free to use and modify

---

**Made with ❤️ by FADZDIGITAL**