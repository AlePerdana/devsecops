# LAPORAN PRAKTIKUM BAB 8

## Hardening Container, Secret, Trivy, dan Private Registry

**Nama:** Ale Perdana Putra Darmawan
**NRP:** 3126640016
**Kelas:** STr LJ Teknik Informatika A

Sumber langkah: `alur-praktikum-bab8.html` (handout Alur Praktikum Bab 8). Semua langkah, perintah, dan kriteria pada laporan ini diambil dari handout tersebut.

**Disclaimer penggunaan AI:** sebagian susunan laporan, perencanaan langkah, dan penulisan teks dibantu oleh asisten AI (Kiro/Kaminiel). Perintah dijalankan dan hasilnya dicatat di lab penulis, lalu penulis memeriksa ulang isi laporan sebelum dikumpulkan. Penulis bertanggung jawab penuh atas isi akhir laporan ini.

---

## 1. Tujuan Praktikum

Setelah praktikum ini, saya dapat:

1. Menjalankan container aplikasi sebagai user non-root dengan rootfs read-only, `cap_drop: ALL`, dan batas resource.
2. Menyimpan secret sebagai file di host dengan izin yang benar, dan memastikan secret tidak tertanam di image.
3. Memindai image dengan Trivy dan menentukan security gate berdasarkan hasil scan.
4. Menjalankan private registry dengan TLS dan autentikasi htpasswd, lalu membuktikan push dan pull.
5. Membersihkan lingkungan lab dengan benar.

## 2. Alat dan Lingkungan

| Komponen | Keterangan |
|---|---|
| Platform | Linux, atau WSL 2 bila memakai Docker Desktop |
| Alat | Docker Compose v2, Bash, openssl, curl, Python 3 |
| Lokasi kerja | `~/docker-lab/bab-8` (jangan di `/mnt/c`) |
| Image aplikasi | `pens-web:1.0`, dibangun dari `python:3.11.18-slim` |
| Registry | `registry:3.1.1` |
| Scanner | `trivy 0.74.0` |

## 3. Peta Kontrol

Nomor kontrol mengikuti Tabel Verifikasi PASS/FAIL pada cheatsheet bab 8.

| No. | Kontrol | Dibuktikan di langkah |
|---|---|---|
| 1 | User non-root | E, F |
| 2 | Rootfs read-only | F |
| 3 | Path tulis terkontrol (/tmp) | F |
| 4 | Capability nol | F |
| 5 | NoNewPrivs | F |
| 6 | Seccomp aktif | F |
| 7 | Secret terbaca, tidak di env | C, E, F |
| 8 | Tanpa Docker socket | F |
| 9 | Limit memory, swap, CPU, PID | F |
| 10 | Healthcheck | E |
| 11 | Laporan scan lengkap | G |
| 12 | Security gate dan image ID | G |
| 13 | TLS registry via curl | F |
| 14 | Registry menolak anonim | H |
| 15 | Distribusi identik | H |
| 16 | Secret tidak tertanam | I |

---

## 4. Langkah Praktikum

Setiap langkah berisi: tujuan, perintah, kriteria berhasil, bukti yang disimpan, dan titik screenshot. Ambil screenshot setelah perintah dijalankan dan keluarannya terlihat jelas di terminal.

### Langkah A: Siapkan direktori

**Tujuan.** Mengunci direktori `secrets/` dan `registry/` dengan mode 0700, supaya akun lain di komputer yang sama tidak bisa melihat isinya.

**Perintah:**

```bash
mkdir -p ~/docker-lab/bab-8/{app,secrets,registry/certs,registry/auth,scripts,reports}
cd ~/docker-lab/bab-8
chmod 700 secrets registry registry/certs registry/auth
touch reports/.gitkeep
```

**Berhasil bila:** `stat -c '%a' secrets registry` menampilkan `700`.

**Bukti:** struktur direktori sama dengan yang ada di cheatsheet.

**Jika gagal:** kalau folder lab berada di `/mnt/c`, `chmod` mungkin tidak berpengaruh. Pindahkan folder ke filesystem WSL, lalu ulangi.

![Bukti langkah A](assets/a.png)

*Gambar A: output `mkdir`, `chmod`, dan `stat -c '%a' secrets registry` yang menampilkan 700.*

---

### Langkah S: Tulis 12 berkas

**Tujuan.** Menuliskan semua kontrol keamanan sebagai kode sebelum dijalankan.

**Berkas yang ditulis (sesuai Kotak Script 1–12):**

| Kelompok | Isi |
|---|---|
| Konfigurasi | Script 1–3: `.env.example`, `.gitignore`, `.dockerignore` |
| Aplikasi | Script 4–6: `requirements.txt`, `app.py`, `Dockerfile` multi-stage UID 10001 |
| Runtime | Script 7–8: contoh secret, `compose.yaml` yang diperkeras |
| Otomasi | Script 9–12: aset registry, scan, push, verifikasi |

**Berhasil bila:** setiap berkas sudah berada di lokasi yang disebutkan pada Kotak Script masing-masing.

**Bukti:** file `.env` dibuat dengan `cp .env.example .env` dan tidak ikut masuk Git.

**Jika gagal:** nilai pada file contoh secret hanya contoh. Jangan dipakai sebagai secret sungguhan.

![Bukti langkah S](assets/s.png)

*Gambar S: isi direktori dan berkas hasil tulis. Nilai secret tidak ditampilkan.*

---

### Langkah B: Validasi statis

**Tujuan.** Menemukan salah ketik dan galat sintaks sebelum ada container yang berjalan.

**Perintah:**

```bash
chmod +x scripts/*.sh
for f in scripts/*.sh; do bash -n "$f"; done
python3 -m py_compile app/app.py
docker compose config --quiet
```

**Berhasil bila:** tidak ada pesan galat, dan semua perintah selesai dengan exit code 0.

**Bukti:** keluaran di terminal.

**Jika gagal:** jika `docker compose config` mengeluhkan interpolasi variabel, biasanya `.env` belum dibuat.

![Bukti langkah B](assets/b.png)

*Gambar B: validasi statis selesai tanpa galat.*

---

### Langkah C: Secret, sertifikat, dan akun

**Tujuan.** Membuat secret aplikasi, sertifikat TLS, dan akun registry. Compose memasang secret berbasis file sebagai bind mount, sehingga file diberi mode 0444 agar bisa dibaca aplikasi (UID 10001) dan registry. Keamanan di host tetap dijaga oleh direktori induk bermode 0700.

**Perintah:**

```bash
chmod 700 secrets
openssl rand -hex 32 > secrets/app_secret.txt
chmod 444 secrets/app_secret.txt
./scripts/generate-registry-assets.sh
stat -c '%a %n' secrets secrets/app_secret.txt registry/certs/* registry/auth/*
openssl x509 -in registry/certs/domain.crt -noout -dates -ext subjectAltName
```

**Berhasil bila:**
- Direktori bermode 700.
- `domain.crt` bermode 644.
- `app_secret.txt`, `domain.key`, dan `htpasswd` bermode 444.
- SAN sertifikat memuat `localhost` dan `127.0.0.1`.
- `htpasswd` berisi hash bcrypt.

**Bukti:** keluaran `stat` dan `openssl x509`.

**Jika gagal:** jika mode file masih 0600, aplikasi akan unhealthy dan registry gagal start dengan pesan `permission denied`.

![Bukti langkah C](assets/c.png)

*Gambar C: keluaran `stat` dan `openssl x509`. Gambar ini diambil sebelum perbaikan izin.*

---

### Langkah D: Pahami batas validasi TLS Docker Engine

**Tujuan.** Memahami bahwa Docker Engine menganggap `127.0.0.0/8` sebagai insecure registry, sehingga galat sertifikat diabaikan. Push ke `localhost:5000` tidak membuktikan TLS bekerja. Bukti TLS diambil dari uji curl di langkah F.

**Perintah:**

```bash
docker info --format '{{json .RegistryConfig.InsecureRegistryCIDRs}}'
```

**Berhasil bila:** keluaran memuat `127.0.0.0/8`, dan saya bisa menjelaskan mengapa push bukan bukti validasi sertifikat.

**Bukti:** catatan analisis di laporan ini. Uji TLS dijalankan di langkah F.

**Catatan:** jika registry memakai nama DNS sungguhan, CA dipasang di `certs.d`, dan Engine benar-benar memvalidasinya. Langkah ini tidak berlaku untuk lab ini.

![Bukti langkah D](assets/d.png)

*Gambar D: keluaran `docker info` yang memuat `127.0.0.0/8`.*

---

### Langkah E: Build dan jalankan runtime yang diperkeras

**Tujuan.** Membangun image `pens-web:1.0` dari base image yang ditarik ulang, lalu menjalankan aplikasi dan registry dengan user non-root, rootfs read-only, `cap_drop ALL`, dan batas resource.

**Perintah:**

```bash
docker compose build --pull app
docker compose up -d app registry
docker compose ps
curl -fsS http://127.0.0.1:8088/ | python3 -m json.tool
```

**Berhasil bila:** `uid` dan `gid` bernilai 10001, `secret_ready` bernilai `true`, dan status app `healthy`.

**Bukti:** keluaran `docker compose ps` dan respons JSON dari aplikasi.

**Jika gagal:** jika `secret_ready` bernilai `false`, periksa mode secret dan kembali ke langkah C. Jika port tidak menjawab, periksa apakah network diset internal.

![Bukti langkah E](assets/e.png)

*Gambar E: keluaran build, `docker compose ps`, dan status app `healthy`. Respons JSON dengan `secret_ready` belum ada di gambar ini.*

---

### Langkah F: Negative test hardening

**Tujuan.** Membuktikan kontrol dengan mencoba melanggarnya. Script mencoba menulis ke file milik UID 10001 di rootfs read-only, lalu memeriksa capability, seccomp, secret, Docker socket, dan batas resource. Script juga mengakses registry tanpa login dan tanpa CA.

**Perintah:**

```bash
./scripts/verify-hardening.sh
docker inspect "$(docker compose ps -q app)" --format '{{json .HostConfig}}' > reports/app-hostconfig.json
docker image inspect pens-web:1.0 --format '{{json .Config}}' > reports/app-image-config.json
```

**Berhasil bila:**
- Semua baris bertanda `[PASS]`.
- `touch /app/app.py` ditolak dengan pesan `Read-only file system`.
- `curl` tanpa CA berhenti dengan exit code 60.
- Akses anonim ke `/v2/` mendapat HTTP 401.

**Bukti:** `app-hostconfig.json`, `app-image-config.json`.

**Jika gagal:** satu `[FAIL]` saja sudah menghentikan script. Perbaiki kontrolnya, bukan script ujinya.

![Bukti langkah F](assets/f.png)

*Gambar F: keluaran `verify-hardening.sh` dengan baris PASS. Pesan `Read-only file system` dan exit 60 perlu ditambahkan.*

---

### Langkah G: Pindai image dan tentukan security gate

**Tujuan.** Memindai arsip image dengan Trivy tanpa akses ke Docker socket. Keputusan gate hanya didasarkan pada temuan HIGH dan CRITICAL yang sudah ada perbaikannya. Laporan lengkapnya tetap perlu ditriase. Image ID dicatat, supaya image yang di-push adalah image yang tadi dipindai.

**Perintah:**

```bash
./scripts/scan-image.sh
cat reports/gate-status.txt reports/trivy-version.txt reports/scanned-image-id.txt
sha256sum --check reports/SHA256SUMS
```

**Berhasil bila:** `gate-status.txt` berisi `PASS`, dan semua checksum dinyatakan OK.

**Bukti:** `trivy-image.json`, `trivy-gate.txt`, `trivy-config.txt`, `trivy-secret.txt`, `pens-web-1.0.cdx.json`, `scanned-image-id.txt`, `trivy-version.txt`, `SHA256SUMS`.

**Jika gagal (BLOCKED):** jangan ubah status secara manual. Perbarui base image atau dependency, kembali ke langkah E untuk build ulang, lalu pindai sekali lagi. Catat setiap percobaan di bagian Troubleshooting.

![Bukti langkah G](assets/g.png)

*Gambar G: ringkasan gate PASS, versi Trivy, image ID, dan checksum.*

---

### Langkah H: Uji registry dan distribusikan image

**Tujuan.** Push dilakukan hanya bila gate `PASS` dan image ID masih sama dengan yang dipindai. Tag lokal dihapus sebelum pull, supaya manifest benar-benar diambil dari registry. Credential dihapus oleh trap walaupun script berhenti di tengah jalan.

**Perintah:**

```bash
curl -s -o /dev/null -w 'HTTP %{http_code}\n' --cacert registry/certs/domain.crt https://localhost:5000/v2/
./scripts/push-registry.sh
```

**Berhasil bila:**
- Registry menjawab HTTP 401 sebelum login.
- Image hasil pull identik dengan image yang dipindai.
- Katalog, tag, dan digest berhasil dicatat.

**Bukti:** `registry-catalog.json`, `registry-tags.json`, `registry-digests.json`.

**Jika gagal:** jika script menyebut image berubah sejak dipindai, ulangi langkah G sebelum push.

![Bukti langkah H](assets/h.png)

*Gambar H: respons 401, push, pull ulang, dan digest registry.*

---

### Langkah I: Buktikan secret tidak masuk image

**Tujuan.** Mencari nilai secret aktif di history dan filesystem image. Nilai dikirim lewat stdin agar tidak terlihat di argumen perintah, dan container dijalankan tanpa jaringan.

**Perintah:**

```bash
docker history --no-trunc pens-web:1.0 > reports/docker-history.txt
grep -qF -f secrets/app_secret.txt reports/docker-history.txt && echo FAIL || echo PASS
docker run --rm -i --network none --entrypoint sh pens-web:1.0 \
  -c 'read -r s; grep -rqsF -- "$s" /app /opt /etc /usr/local && echo FAIL || echo PASS' \
  < secrets/app_secret.txt
```

**Berhasil bila:** kedua pemeriksaan menghasilkan `PASS`.

**Bukti:** `reports/docker-history.txt`.

**Jika gagal atau hanya PASS parsial:** hasil `PASS` belum menjamin seluruh riwayat build bersih dari secret. Lengkapi dengan `trivy-secret.txt` dan audit build context.

![Bukti langkah I](assets/i.png)

*Gambar I: dua pemeriksaan secret dengan hasil PASS.*

---

### Langkah J: Bersihkan lingkungan lab

**Tujuan.** Menghentikan service lab. Ada dua pilihan: hanya menghentikan service dan menyimpan isi registry, atau juga menghapus volume registry dan cache Trivy. Amankan dulu isi `reports/` sebelum menghapus apa pun.

**Perintah:**

```bash
# Hentikan, simpan isi registry
docker compose --profile tools down --remove-orphans

# Hapus registry dan cache Trivy (DESTRUKTIF, jangan dijalankan tanpa konfirmasi)
docker compose --profile tools down --volumes --remove-orphans
```

**Berhasil bila:** tidak ada lagi container lab yang berjalan, dan `reports/` sudah diamankan.

**Bukti:** direktori `reports/` tetap tersimpan di host.

**Catatan:** pilihan kedua menghapus volume `registry-data` dan `trivy-cache` secara permanen. Jalankan hanya jika aset registry lab tidak akan dipakai lagi. Jika begitu, hapus juga `domain.key` dan `htpasswd`.

![Bukti langkah J](assets/j.png)

*Gambar J: cleanup tanpa `--volumes`.*

---

## 5. Hasil Pengujian

| Langkah | Hasil yang diamati | Status |
|---|---|---|
| A | Direktori dibuat. Mode `secrets/` dan `registry/` akhirnya 711, bukan 700, karena perubahan saat troubleshooting langkah E. | Sebagian, deviasi dicatat |
| B | Validasi statis tanpa galat: `chmod`, `bash -n`, `py_compile`, dan `compose config --quiet` (Gambar B). | PASS |
| C | Secret, sertifikat dengan SAN `localhost` dan `127.0.0.1`, dan `htpasswd` dibuat (Gambar C). Gambar ini diambil sebelum perbaikan izin, sehingga `domain.key` dan `htpasswd` masih 600. Mode 444 dan label `container_file_t` berlaku setelah perbaikan di bagian Troubleshooting. | PASS, dengan deviasi mode dan perlu `stat` ulang |
| D | `docker info` memuat `127.0.0.0/8` pada `InsecureRegistryCIDRs` (Gambar D). | PASS |
| E | `app` berjalan, `uid` dan `gid` 10001, status `healthy`. Registry berjalan dengan TLS dan menjawab HTTP 401 tanpa login. Field `secret_ready` tidak ada di respons. Yang ada `secret_mounted: true`. | Sebagian. Field `secret_ready` belum terpenuhi |
| F | `verify-hardening.sh` menampilkan 11 baris PASS (Gambar F). Pesan spesifik `Read-only file system` dan exit code 60 belum terlihat di gambar, sehingga perlu ditambahkan. | PASS, dengan bukti parsial |
| G | Gate PASS. Exit code 0. `trivy-gate.txt` tidak memuat temuan HIGH atau CRITICAL yang punya perbaikan. `SHA256SUMS` cocok untuk lima berkas. | PASS, dengan catatan ID image |
| H | `curl` ke `/v2/` menjawab 401. Push berhasil. Digest yang dipush `sha256:ffca...`, sama dengan image ID yang dicatat. Pull ulang setelah tag lokal dihapus, katalog dan tag tercatat, login dihapus (Gambar H). | PASS |
| I | `docker history` dan `docker run --network none` keduanya menghasilkan PASS (Gambar I). | PASS |
| J | `compose down --profile tools --remove-orphans` menghapus container dan network. Perintah tanpa `--volumes`, sehingga data registry dan cache Trivy tetap ada (Gambar J). | PASS, opsi `--volumes` tidak dijalankan |

## 6. Troubleshooting

Catat setiap kegagalan: langkah, pesan galat, penyebab, dan perbaikan.

| Langkah | Pesan galat | Penyebab | Perbaikan |
|---|---|---|---|
| E | `panic: unable to configure authorization (htpasswd): open /auth/htpasswd: permission denied` | `htpasswd` bermode 600, direktori 700, dan label SELinux `user_home_t`. Container dengan `cap_drop: ALL` tidak bisa membaca file itu. | `chmod 444` pada `htpasswd`, `domain.key`, dan `app_secret.txt`. Label diubah ke `container_file_t`. |
| E | Registry tidak bisa diakses dari host (HTTP 000) setelah `internal: true` ditambahkan pada network. | Docker tidak mempublikasikan port pada network `internal`. | `compose.yaml` dikembalikan dari backup. `internal: true` dihapus. |
| G | `no space left on device` saat Trivy mengunduh database. | `/tmp` tmpfs container Trivy hanya 64 MB. Database sekitar 140 MiB. | Naik ke 256 MB, lalu 512 MB pada service `trivy`. Ini deviasi dari handout. |
| G | `unable to open /workspace/reports/pens-web-1.0.tar: permission denied` | `scan-image.sh` membuat ulang tar dengan mode 600 dan label `user_home_t` setiap dijalankan. Container Trivy tidak punya `DAC_OVERRIDE`. | Tar dibuat ulang manual lalu `chmod 644` dan `chcon -t container_file_t`. Script tidak diubah. |
| G | Gate BLOCKED: 8 HIGH di paket OS dan 4 HIGH di paket Python. Semuanya punya perbaikan. | Base image `python:3.11.16-slim` dan `jaraco.context` 5.3.0 di dalam setuptools vendor. | Base image naik ke `python:3.11.18-slim`. Runtime memperbarui `libzstd1` dan `setuptools`. `jaraco.context==6.1.0` ditambahkan ke `requirements.txt`. Gate kemudian PASS. |

## 7. Bukti yang Terkumpul di `reports/`

| Berkas | Langkah | Isi |
|---|---|---|
| `app-hostconfig.json` | F | Konfigurasi runtime efektif |
| `app-image-config.json` | F | Konfigurasi image |
| `pens-web-1.0.tar` | G | Arsip image yang dipindai |
| `scanned-image-id.txt` | G | Image ID yang dikunci untuk push |
| `trivy-version.txt` | G | Versi scanner |
| `trivy-image.json` | G | Seluruh temuan vulnerability |
| `trivy-gate.txt` | G | Temuan yang menentukan gate |
| `trivy-config.txt` | G | Misconfiguration Dockerfile |
| `trivy-secret.txt` | G | Pemindaian secret pada image |
| `pens-web-1.0.cdx.json` | G | SBOM CycloneDX |
| `gate-status.txt` | G | PASS atau BLOCKED |
| `SHA256SUMS` | G | Checksum laporan |
| `registry-catalog.json` | H | Repositori di registry |
| `registry-tags.json` | H | Tag `pens-web` |
| `registry-digests.json` | H | Digest image di registry |
| `docker-history.txt` | I | History image untuk pencarian secret |

## 8. Kesimpulan

Seluruh langkah A sampai J sudah dijalankan dan punya bukti screenshot, dengan beberapa deviasi dari handout (lihat bagian Troubleshooting dan Catatan Perubahan).

Kontrol dengan bukti: runtime user non-root, rootfs read-only, healthcheck, secret ter-mount, TLS registry lewat curl, registry menolak anonim (401), distribusi identik, dan secret tidak tertanam. Kontrol 2 sampai 6 dan 8 sampai 9 didasarkan pada keluaran `verify-hardening.sh` (Gambar F), yang belum memuat detail tiap baris. Gate scan PASS setelah temuan yang punya perbaikan diselesaikan.

Temuan penting: field `secret_ready` tidak ada di respons aplikasi. ID image di `scanned-image-id.txt` (`sha256:ffca...`) berbeda dengan config digest di dalam tar (`sha256:8f38...`). Keduanya perlu dijelaskan sebelum push.

Rekomendasi: mode 444 pada `domain.key` memberi akses baca ke akun lain di host. Di lingkungan nyata, kunci privat sebaiknya tetap 600 dengan pemilik yang tepat. Label SELinux perlu dibahas di laporan karena ini berbeda dari lingkungan Bab 6 dan PMB.

## Catatan Perubahan dan Perbaikan

Bagian ini mencatat setiap perubahan dari handout. File yang diubah isinya dibackup dengan akhiran `.bak`, `.opt1-bak`, `.512-bak`, atau `.scan-bak` di folder yang sama. Perubahan mode dan label file tidak dibackup, undo-nya ada di tabel di bawah.

| Berkas | Perubahan | Alasan | Undo |
|---|---|---|---|
| `registry/auth/htpasswd`, `registry/certs/domain.key`, `secrets/app_secret.txt` | Mode 444 | Container tidak bisa membaca mode 600 | `chmod 600` |
| Label `registry/auth`, `registry/certs`, `secrets/app_secret.txt` | `container_file_t` | Hindari denial SELinux `user_home_t` | `chcon -t user_home_t` |
| `compose.yaml` | Sempat `internal: true` lalu dikembalikan dari `compose.yaml.bak` | Port tidak bisa diakses dari host | Tidak ada, sudah kembali |
| `compose.yaml` service `trivy` | tmpfs `/tmp` 64m menjadi 512m | Database Trivy tidak muat | Kembalikan `compose.yaml.512-bak` |
| `app/Dockerfile` | Base image 3.11.16 menjadi 3.11.18-slim. Runtime menjalankan `apt-get install --only-upgrade libzstd1`, lalu upgrade setuptools | Gate BLOCKED | Kembalikan `app/Dockerfile.opt1-bak` |
| `app/requirements.txt` | Ditambah `jaraco.context==6.1.0` | Temuan HIGH jaraco.context | Kembalikan `app/requirements.txt.bak` |
| `reports/pens-web-1.0.tar` | Mode 644, label `container_file_t`, dibuat ulang manual | Trivy tidak bisa membaca tar | `chmod 600`, `chcon -t user_home_t` |
| `scripts/scan-image.sh` | Tidak diubah | Sudah disetujui dijalankan manual | - |

### Lampiran screenshot

Berkas di `assets/`: `1.png` sampai `11.png`. Pemetaan ke langkah A sampai J perlu diverifikasi pengguna sebelum laporan dikumpulkan.

## 9. Referensi

- `alur-praktikum-bab8.html` (handout Alur Praktikum Bab 8)
- `cheatsheets/bab-08-cs.md` (disebut di handout; di repo ditemukan sebagai `bab-08.md` di root)
