# Sistem Pencalonan & Pengundian AJK PGSM

Sistem dalam talian untuk pencalonan dan pengundian Ahli Jawatankuasa **Persatuan Guru STEM Malaysia (PGSM)**.

- **Pencalonan:** 10 Disember 2026, 00:00 hingga 14 Disember 2026, 23:59
- **Pengundian:** 15 Disember 2026, 00:00 hingga 20 Disember 2026, 23:59

Pencalonan dan pengundian dibuka dan ditutup secara automatik mengikut waktu Malaysia.

## Cara sistem berfungsi

| Bahagian | Di mana |
|---|---|
| Halaman awam (pautan untuk ahli) | GitHub Pages: `index.html` dalam repositori ini |
| Logik sistem dan borang | Google Apps Script: folder `apps-script/` |
| Data (ahli, pencalonan, undi) | Google Sheet milik PGSM (tidak disimpan di GitHub) |

GitHub Pages hanya memaparkan halaman. Semua data disimpan dalam Google Sheet PGSM, dan tiada data ahli, pencalonan atau undi disimpan dalam repositori ini.

## Fungsi

Laman utama ada tiga pilihan, serta carian No. Ahli menggunakan nama atau sebahagian nama:

1. **Pencalonan:** ahli masuk dengan No. Ahli, isi maklumat pencalon dan calon.
2. **Pengundian:** ahli mengundi sekali sahaja. Undian rahsia: sistem hanya merekod siapa yang sudah mengundi, bukan pilihannya.
3. **Maklumat Keahlian:** semak profil, status pengundian dan pencalonan yang dibuat, serta kemas kini maklumat hubungan.

Jawatan yang dipertandingkan:

- 10 jawatan AJK Tertinggi (Pengerusi hingga Pemeriksa Kira-kira)
- Ketua dan Naib bagi 6 Exco
- Ketua, Setiausaha dan Bendahari PGSM bagi setiap negeri

Panel admin: tambah `?page=admin` pada pautan laman.

Dashboard keputusan live: tambah `?page=dashboard` pada pautan laman, atau klik butang dalam panel admin. Perlu kata laluan admin, kecuali `PAPAR_LIVE_AWAM` = `YA`. Data dikemas kini setiap 30 saat.

## Pemasangan

### 1. Google Sheet dan Apps Script

1. Buka Google Sheet PGSM, kemudian **Extensions → Apps Script**.
2. Tampal `apps-script/Code.gs` ke dalam `Code.gs`.
3. Tambah fail HTML bernama `index` dan tampal `apps-script/index.html`.
4. Tambah fail skrip `DataAhli` untuk senarai ahli (fail ini tidak dimuat naik ke GitHub).
5. Muat semula Sheet. Jalankan menu **PGSM Undi → Sediakan / kemas kini helaian**, kemudian **Isi senarai ahli**.
6. Dalam tab **Tetapan**, tukar `KATA_LALUAN_ADMIN`.
7. **Deploy → New deployment → Web app**. Tetapkan *Execute as: Me* dan *Who has access: Anyone*. Salin pautan yang berakhir dengan `/exec`.

### 2. GitHub Pages

1. Dalam `index.html` repositori ini, tukar `TAMPAL_PAUTAN_WEB_APP_DI_SINI` kepada pautan `/exec` tadi.
2. **Settings → Pages → Build and deployment**: pilih *Deploy from a branch*, cabang `main`, folder `/ (root)`.
3. Laman akan tersedia di `https://<nama-pengguna>.github.io/<nama-repositori>/`.

### Mengemas kini sistem

Selepas mengubah kod Apps Script, pilih **Deploy → Manage deployments → Edit → Version: New version**. Dengan cara ini pautan `/exec` kekal sama dan laman GitHub tidak perlu diubah.

## Tetapan (tab Tetapan dalam Sheet)

| Kunci | Fungsi |
|---|---|
| `MULA_PENCALONAN`, `TAMAT_PENCALONAN`, `MULA_UNDI`, `TAMAT_UNDI` | Tarikh dan masa, format `yyyy-MM-dd HH:mm` |
| `KATA_LALUAN_ADMIN` | Kata laluan panel admin |
| `SEMAK_KOD` | `YA` = ahli perlu masukkan Kod Pengesahan (lajur D tab Ahli) selain No. Ahli |
| `MIN_PENCALONAN` | Bilangan pencalonan minimum supaya nama layak ke kertas undi |
| `PAPAR_KEPUTUSAN_AWAM` | `YA` = keputusan dipaparkan kepada umum selepas pengundian tamat |
| `PAPAR_LIVE_AWAM` | `YA` = dashboard keputusan live boleh dibuka oleh sesiapa tanpa kata laluan |

## Keselamatan

- Hadkan perkongsian Google Sheet kepada admin sahaja (*Restricted*). Ahli tidak memerlukan akses ke Sheet.
- Kata laluan admin disimpan dalam Sheet, bukan dalam kod.
- No. Ahli PGSM tersenarai secara terbuka. Untuk pengesahan yang lebih kukuh, isi Kod Pengesahan dalam tab Ahli dan tetapkan `SEMAK_KOD` kepada `YA`.
