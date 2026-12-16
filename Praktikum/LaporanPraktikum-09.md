# BAB 9 - IAM, OIDC, PKCE, DAN RBAC DENGAN KEYCLOAK

**Nama:** Syafa Milati Azka  
**NRP:** 3126640033  
**Tanggal praktikum:** 16 Desember 2026

## Latar Belakang
Manajemen identitas dan akses diperlukan untuk memastikan pengguna dapat mengakses sumber daya sesuai haknya. Praktikum ini mengintegrasikan aplikasi Flask dengan Keycloak sebagai penyedia identitas dan PostgreSQL sebagai penyimpanan data identitas. OpenID Connect (OIDC) digunakan untuk autentikasi, Proof Key for Code Exchange (PKCE) untuk melindungi pertukaran authorization code, dan Role-Based Access Control (RBAC) untuk membatasi akses berdasarkan role.

## Tujuan Praktikum
1. Menjalankan layanan identitas berbasis Docker Compose.
2. Menerapkan autentikasi OIDC dengan Authorization Code Flow dan PKCE S256.
3. Menguji otorisasi berdasarkan role viewer dan admin.
4. Melakukan negative testing, container hardening, dan pengujian persistensi.
5. Mengumpulkan evidence dan melakukan cleanup tanpa menghapus data persisten.

## LINGKUNGAN DAN ARSITEKTUR SISTEM
Praktikum dilakukan melalui Ubuntu WSL menggunakan Docker Compose.

| Komponen | Versi / konfigurasi | Fungsi |
|---|---|---|
| Keycloak | 26.7.2 | Identity provider |
| PostgreSQL | 17.11-alpine3.24 | Penyimpanan data Keycloak |
| Flask | 3.1.3 | Aplikasi web |
| Authlib | 1.7.2 | Integrasi OIDC |
| Gunicorn | 26.1.0 | Server aplikasi |
| Python | 3.11.16-slim | Runtime |

Realm: devsecops-lab; client confidential: flask-app. Flask diakses melalui localhost:5000, Keycloak melalui keycloak.localhost:8080, dan readiness melalui localhost:9000/health/ready. Database tidak dipublikasikan ke host.

Alur autentikasi: browser mengakses Flask, Flask mengarahkan pengguna ke Keycloak dengan PKCE, Keycloak mengautentikasi pengguna dan mengembalikan authorization code, Flask menukarkan code dengan token serta memeriksa role untuk mengizinkan atau menolak akses. PostgreSQL menyimpan data realm dan pengguna.

## PELAKSANAAN PRAKTIKUM

### A. Persiapan direktori dan berkas
Direktori kerja `~/docker-lab/bab-09` disiapkan pada Ubuntu WSL. Berkas compose.yaml, .env.example, .gitignore, .dockerignore, app/, realm/, scripts/ dan reports/ disiapkan sesuai modul. Direktori app berisi Dockerfile, app.py dan requirements.txt; realm berisi devsecops-lab-realm.json.

**Gambar 1. Direktori kerja**

> Screenshot 1 belum diunggah. Nama file: `assets/prak9-1.jpg`.

<!-- ![Direktori kerja](../assets/prak9-1.jpg) -->

**Gambar 2. Berkas tersembunyi**

> Screenshot 2 belum diunggah. Nama file: `assets/prak9-2.jpg`.

<!-- ![Berkas tersembunyi](../assets/prak9-2.jpg) -->

**Gambar 3. Struktur proyek**

> Screenshot 3 belum diunggah. Nama file: `assets/prak9-3.jpg`.

<!-- ![Struktur proyek](../assets/prak9-3.jpg) -->

### B. Generate environment
`./scripts/generate-env.sh` menghasilkan konfigurasi lokal. Permission .env diperiksa dan bernilai 600. Kredensial tidak dicantumkan dalam laporan.

**Gambar 4. Environment tersamarkan**

> Screenshot 4 belum diunggah. Nama file: `assets/prak9-4.jpg`.

<!-- ![Environment tersamarkan](../assets/prak9-4.jpg) -->

### C. Validasi statis
`./scripts/validate-lab.sh` menghasilkan PASS untuk JSON realm, kebijakan OIDC/RBAC dan validasi statis.

**Gambar 5. Validasi statis**

> Screenshot 5 belum diunggah. Nama file: `assets/prak9-5.jpg`.

<!-- ![Validasi statis](../assets/prak9-5.jpg) -->

### D. Build dan deployment
Image PostgreSQL dan Keycloak diunduh, kemudian image Flask dibangun. Setelah penyesuaian jaringan dan dependency, ketiga layanan berjalan.

```bash
docker compose build app
docker compose up -d
docker compose ps
curl -fsS http://localhost:5000/healthz
curl -fsS http://localhost:9000/health/ready
curl -fsS http://keycloak.localhost:8080/realms/devsecops-lab/.well-known/openid-configuration
```
Flask dan database berstatus healthy; readiness Keycloak UP dan discovery berhasil.

**Gambar 6. Status container**

> Screenshot 6 belum diunggah. Nama file: `assets/prak9-6.jpg`.

<!-- ![Status container](../assets/prak9-6.jpg) -->

**Gambar 7. Health dan discovery**

> Screenshot 7 belum diunggah. Nama file: `assets/prak9-7.jpg`.

<!-- ![Health dan discovery](../assets/prak9-7.jpg) -->

### E. Autentikasi dan RBAC
Aplikasi dibuka melalui http://localhost:5000. Login mahasiswa1 dilakukan melalui Keycloak, dilanjutkan pengujian Viewer dan Admin. Setelah logout SSO, pengujian diulang menggunakan adminlab.

| Pengguna | /viewer | /admin |
|---|---|---|
| Tanpa sesi | 302 | 302 |
| mahasiswa1 | 200 | 403 |
| adminlab | 200 | 200 |

Hasil menunjukkan autentikasi dan otorisasi merupakan dua proses berbeda: pengguna yang berhasil login belum tentu memiliki hak akses Admin.

**Gambar 8. Halaman utama**

> Screenshot 8 belum diunggah. Nama file: `assets/prak9-8.jpg`.

<!-- ![Halaman utama](../assets/prak9-8.jpg) -->

**Gambar 9. Identitas mahasiswa1**

> Screenshot 9 belum diunggah. Nama file: `assets/prak9-9.jpg`.

<!-- ![Identitas mahasiswa1](../assets/prak9-9.jpg) -->

**Gambar 10. Viewer mahasiswa1**

> Screenshot 10 belum diunggah. Nama file: `assets/prak9-10.jpg`.

<!-- ![Viewer mahasiswa1](../assets/prak9-10.jpg) -->

**Gambar 11. Admin ditolak untuk mahasiswa1**

> Screenshot 11 belum diunggah. Nama file: `assets/prak9-11.jpg`.

<!-- ![Admin ditolak untuk mahasiswa1](../assets/prak9-11.jpg) -->

**Gambar 12. Identitas adminlab**

> Screenshot 12 belum diunggah. Nama file: `assets/prak9-12.jpg`.

<!-- ![Identitas adminlab](../assets/prak9-12.jpg) -->

**Gambar 13. Viewer adminlab**

> Screenshot 13 belum diunggah. Nama file: `assets/prak9-13.jpg`.

<!-- ![Viewer adminlab](../assets/prak9-13.jpg) -->

**Gambar 14. Admin adminlab**

> Screenshot 14 belum diunggah. Nama file: `assets/prak9-14.jpg`.

<!-- ![Admin adminlab](../assets/prak9-14.jpg) -->

### F. Negative testing
```bash
./scripts/negative-tests.sh 2>&1 | tee reports/negative-tests.txt
```
```text
PASS: viewer tanpa sesi menghasilkan HTTP 302
PASS: admin tanpa sesi menghasilkan HTTP 302
PASS: redirect URI tidak terdaftar ditolak dengan HTTP 400.
PASS: permintaan tanpa PKCE ditolak melalui HTTP 302 (invalid_request: missing code_challenge).
PASS: Direct Access Grant dinonaktifkan dan permintaan ditolak.
Jumlah kegagalan: 0
```
Pada pengujian awal, skrip mengharapkan HTTP 400 untuk PKCE yang hilang. Keycloak mengembalikan HTTP 302 dengan error=invalid_request dan error_description=Missing+parameter%3A+code_challenge_method. Skrip disesuaikan untuk memeriksa pesan error tersebut; Require PKCE dan S256 tetap aktif. Respons 302 tanpa body menyebabkan missing-pkce.html kosong, sedangkan header tersimpan sebagai bukti.

**Gambar 15. Negative testing**

> Screenshot 15 belum diunggah. Nama file: `assets/prak9-15.jpg`.

<!-- ![Negative testing](../assets/prak9-15.jpg) -->

### G. Hardening dan persistensi
```bash
docker compose exec app id
docker inspect devsecops-bab09-app-1 --format 'ReadOnly={{.HostConfig.ReadonlyRootfs}} CapDrop={{json .HostConfig.CapDrop}} Pids={{.HostConfig.PidsLimit}} Memory={{.HostConfig.Memory}}'
docker compose exec app sh -c 'touch /should-fail'
docker compose exec app sh -c 'touch /tmp/allowed && test -f /tmp/allowed'
docker compose exec db psql -U keycloak -d keycloak -c 'SELECT COUNT(*) AS realm_count FROM realm;'
docker compose restart keycloak
curl -fsS http://localhost:9000/health/ready
docker compose exec db psql -U keycloak -d keycloak -c 'SELECT COUNT(*) AS realm_count FROM realm;'
curl -fsS http://keycloak.localhost:8080/realms/devsecops-lab/.well-known/openid-configuration >/dev/null
```
| Pemeriksaan | Hasil |
|---|---|
| UID/GID | 10001/10001 |
| ReadOnly | true |
| CapDrop | ALL |
| PID limit | 100 |
| Memory | 268435456 byte (256 MiB) |
| Penulisan root | Ditolak: Read-only file system |
| Penulisan /tmp | Berhasil |
| Realm sebelum/sesudah restart | 2/2 |
| Readiness setelah restart | UP |

Volume database mempertahankan realm setelah restart.

**Gambar 16. Non-root dan batas container**

> Screenshot 16 belum diunggah. Nama file: `assets/prak9-16.jpg`.

<!-- ![Non-root dan batas container](../assets/prak9-16.jpg) -->

**Gambar 17. Read-only dan /tmp**

> Screenshot 17 belum diunggah. Nama file: `assets/prak9-17.jpg`.

<!-- ![Read-only dan /tmp](../assets/prak9-17.jpg) -->

**Gambar 18. Persistensi realm**

> Screenshot 18 belum diunggah. Nama file: `assets/prak9-18.jpg`.

<!-- ![Persistensi realm](../assets/prak9-18.jpg) -->

### H. Pengumpulan evidence
```bash
./scripts/collect-evidence.sh
ls -lh reports/
sha256sum reports/* > reports-manifest-sha256.txt
sha256sum -c reports-manifest-sha256.txt
./scripts/validate-lab.sh
cat reports/negative-tests.txt
docker compose ps
```
Sebanyak 13 file evidence (di luar .gitkeep) dihasilkan dengan penggunaan disk sekitar 68 KB. Seluruh 13 checksum berstatus OK. Pemeriksaan nilai PASSWORD dan SECRET dari .env tidak menemukan kecocokan pada reports/. Pemeriksaan ini tidak menjamin ketiadaan seluruh token atau cookie.

File evidence: app-health.json, compose-images.txt, compose-no-interpolate.yaml, compose-ps.txt, direct-grant.json, invalid-redirect.html, keycloak-readiness.json, missing-pkce-headers.txt, missing-pkce.html, negative-tests.txt, openid-configuration.json, service-logs.txt, source-sha256.txt. Manifest disimpan di luar reports/.

**Gambar 19. Pengumpulan evidence**

> Screenshot 19 belum diunggah. Nama file: `assets/prak9-19.jpg`.

<!-- ![Pengumpulan evidence](../assets/prak9-19.jpg) -->

**Gambar 20. Daftar evidence dan manifest**

> Screenshot 20 belum diunggah. Nama file: `assets/prak9-20.jpg`.

<!-- ![Daftar evidence dan manifest](../assets/prak9-20.jpg) -->

**Gambar 21. Validasi akhir**

> Screenshot 21 belum diunggah. Nama file: `assets/prak9-21.jpg`.

<!-- ![Validasi akhir](../assets/prak9-21.jpg) -->

### I. Cleanup
```bash
docker compose down
docker compose ps -a
docker volume ls | grep devsecops-bab09
ls -lh reports/
```
Tiga container dan dua network berhasil dihapus. Tidak ada container tersisa; volume devsecops-bab09_keycloak-db-data dan seluruh evidence tetap tersedia. Opsi -v tidak digunakan.

**Gambar 22. Cleanup**

> Screenshot 22 belum diunggah. Nama file: `assets/prak9-22.jpg`.

<!-- ![Cleanup](../assets/prak9-22.jpg) -->

## KENDALA DAN TROUBLESHOOTING

| Kendala | Solusi |
|---|---|
| Port tidak terpublikasi pada jaringan internal | Menambahkan frontend-net untuk aplikasi dan Keycloak, mempertahankan database pada iam-net |
| Flask gagal memulai karena ModuleNotFoundError: requests | Menambahkan requests ke requirements.txt dan membangun ulang image |
| Role pengguna kosong | Meninjau role mapper dan token, menyesuaikan mapper melalui Admin Console dan login ulang |
| Skrip PKCE menganggap HTTP 302 gagal | Memeriksa header Location dan pesan invalid_request terkait code_challenge |

Keterbatasan: penyebab pasti role kosong belum diisolasi; perubahan mapper runtime belum disinkronkan ke realm JSON. Versi requests belum dikunci. Gunicorn mencatat error nonfatal pada control server karena filesystem read-only. Skrip PKCE yang direvisi memeriksa pesan penolakan 302, tetapi masih dapat diperketat untuk memastikan callback yang tepat dan tidak adanya authorization code. Konfigurasi start-dev dan HTTP hanya ditujukan untuk lingkungan lab, bukan deployment produksi.

## HASIL PENGUJIAN

| Pemeriksaan | Hasil |
|---|---|
| Validasi statis | PASS |
| Deployment dan OIDC | PASS |
| RBAC | PASS |
| Negative testing | 5/5 PASS, 0 kegagalan |
| Hardening | PASS |
| Persistensi | 2 realm sebelum dan sesudah restart |
| Integritas evidence | 13/13 OK |
| Secret dari .env | Tidak ditemukan berdasarkan pola yang diperiksa |
| Cleanup | 0 container tersisa, volume dipertahankan |

## KESIMPULAN
Praktikum berhasil menerapkan autentikasi OIDC dan otorisasi berbasis role menggunakan Keycloak. Mahasiswa1 dapat mengakses Viewer tetapi tidak Admin, sedangkan adminlab dapat mengakses keduanya. Permintaan tanpa PKCE ditolak dan lima skenario negative testing berhasil. Pengamanan container serta persistensi database berhasil diverifikasi. Seluruh 13 evidence lolos verifikasi SHA-256 dan cleanup tidak menghapus volume database. Hasil ini menunjukkan tujuan utama praktikum tercapai dalam lingkungan lab.

## REFERENSI
- [Cheatsheet Bab 9 – DevSecOps](https://github.com/ferryas-pens/devsecops/blob/main/cheatsheets/bab-09-cs.md)
- Hasil pengujian terminal dan browser praktikum tanggal 16 Desember 2026.

> Dokumentasi screenshot masih perlu dilengkapi. File .env, password, token dan cookie tidak disertakan.
