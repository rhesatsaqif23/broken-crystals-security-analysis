# Dokumentasi Pengujian Keamanan Aplikasi Web Broken Crystals

Repository ini berisi dokumentasi lengkap hasil analisis keamanan aplikasi web **Broken Crystals** sebagai studi kasus untuk memahami kerentanan dalam aplikasi web modern.

## 📋 Daftar Isi

- **BAB 01:** Fondasi Keamanan Web
- **BAB 02:** Scripting dan Eksekusi Kode
- **BAB 03:** Fase Reconnaissance
- **BAB 04:** Analisis Ekosistem Pihak Ketiga
- **BAB 05:** Proteksi Perimetal
- **BAB 06:** Pengembangan Berbasis Keamanan
- **BAB 07:** Standar Industri OWASP

## Temuan Utama

### Distribusi Kerentanan Berdasarkan OWASP Top 10 2025
- **A05: Injection** - 5 kerentanan (SQL Injection, XSS, Command Injection, SSTI, Path Traversal)
- **A03: Software Supply Chain** - 2 kerentanan (Vulnerable jQuery, Bootstrap)
- **A02: Security Misconfiguration** - 1 kerentanan (Directory Browsing)

**Total Risk Level:** 5 High, 3 Medium

## Tools yang Digunakan

| Tool | Fungsi |
|------|--------|
| OWASP ZAP | Automated scanning & vulnerability detection |
| Retire.js | Identifikasi library rentan |
| NPM Audit | Audit dependensi sisi server |
| cURL | Manual payload testing |
| Browser DevTools | Inspeksi header & source code |

## Kerentanan Kritis Ditemukan

1. **Remote Code Execution (RCE)** via `/api/spawn` - Command Injection
2. **SQL Injection** via `/api/testimonials/count` - Backend Authentication Bypass
3. **Path Traversal** via `/api/file` - Akses file sistem (/etc/passwd)
4. **Server-Side Template Injection** via `/api/partners/*` - Template Engine Execution

## Pemetaan OWASP Top 10 2025

Lihat file [7.2-pemetaan-zap-owasp.md](07-standar-industri-owasp/7.2-pemetaan-zap-owasp.md) untuk pemetaan lengkap kerentanan terhadap kategori OWASP.