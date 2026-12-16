# BAB 7 - MONITORING RESOURCE DENGAN PROMETHEUS, GRAFANA, NODE EXPORTER, DAN CADVISOR

**Nama:** Syafa Milati Azka  
**NRP:** 3126640033  
**Tanggal praktikum:** 16 Desember 2026

## Latar Belakang
Monitoring diperlukan untuk mengetahui ketersediaan layanan dan penggunaan resource pada lingkungan container. Prometheus mengumpulkan metrik secara berkala, Node Exporter menyediakan metrik host Linux, cAdvisor menyediakan metrik container, dan Grafana digunakan untuk visualisasi. Recording rules menyederhanakan query berulang, sedangkan alerting rules mendeteksi kondisi yang membutuhkan perhatian.

## Tujuan Praktikum
1. Menjalankan stack monitoring menggunakan Docker Compose.
2. Memvalidasi konfigurasi Prometheus, recording rules dan alerting rules.
3. Mengamati penggunaan CPU dan memori host serta container menggunakan PromQL.
4. Menguji alert penggunaan resource dan ketersediaan target.
5. Menganalisis kendala monitoring pada Docker Desktop berbasis WSL 2.

## LINGKUNGAN DAN ARSITEKTUR SISTEM
Praktikum dilakukan melalui Ubuntu WSL dengan Docker Desktop.

| Komponen | Versi | Fungsi |
|---|---|---|
| Prometheus | v3.14.0 | Scraping, penyimpanan metrik dan evaluasi rules |
| Grafana | 13.1.4 | Visualisasi metrik |
| Node Exporter | v1.12.1 | Metrik host Linux |
| cAdvisor | v0.60.5 | Metrik container |
| Alpine (load-generator) | 3.20 | Simulasi beban CPU (direncanakan) |

Prometheus diakses melalui http://localhost:9090 dan Grafana melalui http://localhost:3000. Target internal terdiri atas prometheus:9090, node-exporter:9100 dan cadvisor:8080. Interval scraping dan evaluasi rules adalah 15 detik. Metrik host pada lingkungan WSL merepresentasikan lingkungan Linux, bukan keseluruhan host Windows.

## PELAKSANAAN PRAKTIKUM

### A. Persiapan direktori dan berkas
Direktori kerja yang digunakan adalah `~/docker-lab/bab-7`. Berkas konfigurasi Compose, environment, Prometheus, provisioning Grafana, dashboard, skrip verifikasi dan direktori reports disiapkan sesuai cheatsheet.

```bash
cd ~/docker-lab/bab-7
ls -la
chmod +x scripts/verify-stack.sh scripts/connect-bab6.sh
```

Struktur utama proyek:
```text
bab-7/
├── .env
├── .env.example
├── .gitignore
├── compose.yaml
├── prometheus/
│   ├── prometheus.yml
│   ├── rules/
│   │   ├── recording-rules.yml
│   │   └── alert-rules.yml
│   └── tests/rules.test.yml
├── grafana/
│   ├── provisioning/
│   └── dashboards/bab-7-overview.json
├── scripts/
│   ├── verify-stack.sh
│   └── connect-bab6.sh
└── reports/
```
Kredensial environment tidak dicantumkan.

### B. Validasi konfigurasi dan unit test
```bash
bash -n scripts/verify-stack.sh
bash -n scripts/connect-bab6.sh
docker compose config --quiet
python3 -m json.tool grafana/dashboards/bab-7-overview.json >/dev/null
docker compose run --rm --no-deps --entrypoint /bin/promtool prometheus check config /etc/prometheus/prometheus.yml
docker compose run --rm --no-deps --entrypoint /bin/promtool prometheus test rules /etc/prometheus/tests/rules.test.yml
```
Hasil promtool menunjukkan konfigurasi valid, dua berkas rules ditemukan, masing-masing berisi lima rules, dan unit test menghasilkan SUCCESS.

Recording rules mencakup utilisasi CPU host, utilisasi memori host, rasio filesystem tersedia, penggunaan CPU container dan working set memory container. Alert rules mencakup TargetDown, HostHighCPU, HostLowAvailableMemory, ContainerHighCPU dan PrometheusRuleEvaluationFailure.

### C. Deployment dan verifikasi stack
```bash
docker compose pull
docker compose up -d
docker compose ps
./scripts/verify-stack.sh
```
Empat layanan berhasil dijalankan. Verifikasi awal menghasilkan PASS untuk kesiapan Prometheus dan Grafana, tetapi target up=2 dan down=1. Setelah layanan siap dan verifikasi diulang, ketiga target berstatus up dan skrip menghasilkan:
```text
[PASS] Prometheus siap
[PASS] Grafana siap
[PASS] Sedikitnya tiga target berstatus up.
[PASS] Verifikasi dasar stack selesai.
```
Validasi query dan rules berhasil. Namun PASS pada verifikasi dasar tidak menjamin tersedianya metrik individual container.

### D. Pengujian PromQL

#### D.1. Status target
```promql
up
```
Ketiga target (Prometheus, Node Exporter dan cAdvisor) menghasilkan nilai 1. Hal ini menunjukkan endpoint dapat di-scrape.

#### D.2. Penggunaan CPU host
```promql
instance:node_cpu_utilisation:ratio_rate5m * 100
```
Grafik awal memperlihatkan penurunan dari sekitar 92% menjadi 44%. Pengamatan berikutnya menunjukkan variasi sekitar 9–91% dengan jeda data. Nilai merupakan estimasi visual grafik, bukan pengukuran presisi. Recording rule CPU host berhasil menghasilkan data.

#### D.3. Penggunaan memori host
```promql
instance:node_memory_utilisation:ratio * 100
```
Grafik awal menunjukkan kenaikan sekitar 34,6% menjadi 40,3%. Pada pengamatan berikutnya, nilai terlihat berkisar sekitar 27–44%. Jeda grafik tidak diinterpretasikan sebagai penggunaan nol.

#### D.4. Lima container dengan penggunaan CPU tertinggi
```promql
topk(5, container:cpu_usage_cores:rate1m)
```
Hasil: Empty query result. Pengujian ulang tetap tidak menghasilkan data.

#### D.5. Lima container dengan penggunaan memori tertinggi
```promql
topk(5, container:memory_working_set_bytes:sum)
```
Hasil: Empty query result. Pemeriksaan lanjutan menggunakan `container_memory_working_set_bytes{name!=""}` juga menghasilkan nol seri. Data kosong tidak berarti penggunaan memori nol.

### E. Load test dan alert ContainerHighCPU
Modul menyediakan load-generator dengan batas 0,50 CPU dan memori 64 MiB. Rencana pengujian adalah menjalankan profil load, mengamati CPU container dan memeriksa alert ContainerHighCPU.
```bash
# Perintah rencana pengujian, bukan bukti eksekusi
docker compose --profile load up -d load-generator
```
Tahapan ini dilewati pada sesi praktikum karena metrik individual container belum tersedia. Tidak ada bukti alert ContainerHighCPU firing.

### F. Simulasi target down dan recovery
```bash
docker compose stop node-exporter
docker compose start node-exporter
```
Kedua perintah berhasil dieksekusi. Query yang digunakan:
```promql
up{job="node-exporter"}
ALERTS{alertname="TargetDown",alertstate="firing"}
```
Grafik status target yang tersedia memperlihatkan nilai 1 dan jeda data; nilai 0 saat penghentian belum terdokumentasi. Query alert menghasilkan Empty query result. Setelah Node Exporter dihidupkan kembali, query up menghasilkan 1. Recovery berhasil diverifikasi, tetapi deteksi down dan alert firing belum terbukti. Durasi penghentian mungkin belum mencukupi untuk evaluasi alert, namun penyebab ini belum dikonfirmasi.

### G. Integrasi log Bab 6 (opsional)
Skrip connect-bab6.sh disiapkan dan diperiksa sintaksnya. Integrasi datasource PostgreSQL dan hasil query log melalui Grafana Explore tidak terverifikasi pada sesi ini.

### H. Cleanup
Perintah yang disarankan untuk menghentikan stack tanpa menghapus named volume:
```bash
docker compose down --remove-orphans
```
Tidak tersedia bukti eksekusi cleanup pada percakapan, sehingga tidak dinyatakan selesai.

## TROUBLESHOOTING DAN ANALISIS KENDALA

### 1. Metrik cAdvisor tidak memiliki label container
Query `up{job="cadvisor"}` menghasilkan 1 dan halaman rules menunjukkan status OK. Pemeriksaan metrik mentah menemukan seri cgroup sistem Linux, tetapi tidak ada label name container. Log awal menunjukkan kegagalan registrasi Docker factory terkait socket containerd yang tidak ditemukan.

### 2. Penyesuaian cgroup dan storage driver
Konfigurasi cAdvisor ditambahkan `cgroup: host`, kemudian container dibuat ulang. Pemeriksaan namespace menunjukkan host, tetapi query individual container masih kosong. Pengaturan image store containerd Docker Desktop kemudian dinonaktifkan untuk mencoba storage driver klasik. Docker melaporkan driver overlay2 dengan root /var/lib/docker. Container dan image dari image store sebelumnya tidak terlihat pada store yang baru; image stack diunduh kembali.

### 3. Kendala mount propagation Node Exporter
Deployment sempat gagal dengan pesan:
```text
path / is mounted on / but it is not a shared mount
```
Mount Node Exporter diubah dari `/:/host:ro,rslave` menjadi `/:/host:ro`. Kesalahan penyuntingan berupa teks nano compose.yaml pada baris 97 juga diperbaiki menggunakan `sed -i '97d' compose.yaml`. Validasi Compose dan verifikasi dasar stack kembali berhasil.

### 4. Penyesuaian mount /sys pada cAdvisor
Bind mount `/sys:/sys:ro` dihapus dari layanan cAdvisor agar menggunakan sysfs yang disediakan Docker. Setelah container dibuat ulang, pemeriksaan:
```bash
docker compose exec cadvisor sh -c 'ls -d /sys/fs/cgroup/*/'
docker stats --no-stream
```
menunjukkan direktori /sys/fs/cgroup/docker/ dan Docker dapat membaca resource keempat container.

| Container | CPU | Memori |
|---|---:|---:|
| cAdvisor | 2,87% | 24,01 MiB |
| Grafana | 1,21% | 181,4 MiB |
| Node Exporter | 0,00% | 10,63 MiB |
| Prometheus | 0,78% | 102 MiB |

Angka tersebut berasal dari docker stats, bukan dari Prometheus.

### 5. Kegagalan akses storage layer
```bash
docker compose logs --tail=100 cadvisor 2>&1 | grep 'read-write layer ID' | tail -n 2
docker compose exec cadvisor sh -c 'ls -la /var/lib/docker/image/overlay2/layerdb/mounts/'
docker info --format 'Driver: {{.Driver}} | Root: {{.DockerRootDir}}'
```
Log menunjukkan kegagalan identifikasi read-write layer ID karena file mount-id pada /rootfs/var/lib/docker/image/overlay2/layerdb/mounts/ tidak ditemukan. Pemeriksaan direktori mounts juga menghasilkan No such file or directory, sementara Docker melaporkan overlay2 dan root /var/lib/docker.

Dugaan penyebab adalah perbedaan filesystem Ubuntu WSL dan lingkungan internal Docker Desktop yang menyebabkan bind mount tidak menyediakan metadata storage yang dibutuhkan cAdvisor. Dugaan ini belum dikonfirmasi melalui pemeriksaan internal Docker Desktop. Perintah wsl yang sempat dijalankan di Ubuntu menghasilkan Command not found. Pemeriksaan lanjutan melalui PowerShell tidak dilakukan karena keterbatasan waktu.

cAdvisor menggunakan privileged mode sesuai kebutuhan lab; konfigurasi tersebut tidak direkomendasikan langsung untuk produksi tanpa evaluasi keamanan.

## HASIL PENGUJIAN

| Pemeriksaan | Hasil |
|---|---|
| Persiapan berkas | Selesai |
| Validasi Compose dan promtool | PASS |
| Unit test rules | SUCCESS |
| Deployment empat layanan | Berhasil |
| Verifikasi dasar stack | PASS setelah pengulangan |
| Status tiga target | 1 (UP) |
| Monitoring CPU host | Berhasil |
| Monitoring memori host | Berhasil |
| Monitoring CPU dan memori container | Belum berhasil |
| Load test dan ContainerHighCPU | Dilewati |
| TargetDown firing | Belum terbukti |
| Recovery Node Exporter | Berhasil, up=1 |
| Integrasi log Bab 6 | Belum terverifikasi |
| Cleanup | Belum terverifikasi |

## DOKUMENTASI
Screenshot praktikum tersedia pada [folder Google Drive Bab 7](https://drive.google.com/drive/folders/1yTyCzWYmclWhfdMCV0vEgh1gUvozQDQH?usp=sharing). Penyisipan gambar ke assets repository ditunda; tidak ada referensi gambar lokal yang belum tersedia.

## KESIMPULAN
Praktikum berhasil membangun stack monitoring, memvalidasi konfigurasi dan rules, serta mengamati ketersediaan target dan resource host Linux. Monitoring individual container belum berhasil karena cAdvisor mengalami kegagalan akses metadata storage layer pada lingkungan Docker Desktop WSL. Pemulihan Node Exporter berhasil, tetapi alert TargetDown belum terbukti firing. Dengan demikian, tujuan praktikum tercapai sebagian. Pengujian load, integrasi log dan cleanup belum dapat dinyatakan berhasil. Hasil ini menunjukkan pentingnya membedakan kesiapan endpoint, validitas query, dan ketersediaan data metrik yang sesungguhnya.

## REFERENSI
- [Modul Bab 7 DevSecOps](https://github.com/ferryas-pens/devsecops/blob/main/bab-07.md)
- [Cheatsheet Bab 7](https://github.com/ferryas-pens/devsecops/blob/main/cheatsheets/bab-07-cs.md)
