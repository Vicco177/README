# Performance Sales Dashboard — v11.2

## Halaman Weekly Meeting

- **Ringkasan MTD & Grafik Harian**: menampilkan KPI utama MTD, grafik *Daily Sales* dengan sorotan minggu terpilih vs minggu sebelumnya, pencapaian per Area & SPV, sebaran store berdasarkan estimasi, serta performa **Channel MTD** vs bulan lalu.
- **Perbandingan Weekly (W vs W-1)**: menyajikan KPI mingguan dan perbandingan *week-on-week* untuk **SPV**, **Store** (urut **Turun**, **Naik**, atau **Sales W**), **Provinsi & Channel**, serta **Brand Device**.
- **Produk & Segment Harga**: membandingkan performa produk device **W vs W-1** serta distribusi segmen harga (**Entry**, **Mass**, **Mid**, **High**, **Premium**).
- **Performance VAS & Attachment Rate**: menampilkan pencapaian **VAS** per SPV (sales vs target, estimasi, dan kekurangan) serta *Attachment Rate* mingguan dan MTD.
- **Payment Method**: merinci komposisi metode pembayaran (**Blibli Instore**, **CDR**, **Cicilan 0%**, **Microfinance**, **Trade In**) per SPV, Channel, atau Store, lengkap dengan fitur **Upload payment** (`.xlsx`/`.xls`).
- **Stock & Sales (WOS)**: menampilkan matriks WOS device per **SPV × Brand** serta ringkasan skor *capability* FL per SPV.
- **Market, Promo & Executive Summary 5P**: form isian perbandingan harga kompetitor, promo mingguan, ringkasan **5P**, dan *issue monitoring* yang tersimpan otomatis di browser dengan tombol **Salin dari minggu lalu**, **Export Excel**, dan **Import Excel**.
- **Filter & Bagikan Cepat**: mendukung filter kategori (**Semua**, **Device**, **Acc**, **VAS**), mode tampilan (**Total** / **Per hari**), tombol **Salin ringkasan WA**, dan **Cetak / PDF**.

## Halaman Capability FL (Capability × Sales Frontliner)

- **Matriks Skill × Sales & Kuadran**: memetakan skor program **30-60-90** terhadap produktivitas *sell out* per Frontliner ke dalam kuadran **Bintang**, **Skill Oke**, **Sales Oke**, dan **Prioritas Coaching** yang dapat diklik untuk memfilter data.
- **Analitik Capability & Retensi**: menampilkan rekap per SPV, rata-rata per aspek (*Product Knowledge*, *Need ID*, *Objection*, *Closing*, *Attach*), progres **30 → 60 → 90**, serta metrik retensi Frontliner.
- **Prioritas Coaching & Tabel FL**: menyusun daftar prioritas *coaching* dan tabel seluruh Frontliner dengan filter status (**PASS**, **IMPROVE**, **GAP**, **Jatuh tempo**) serta kotak pencarian nama FL atau store.
- **Koneksi Live ke Monitoring**: mendukung pengaturan URL Web App dan kode akses untuk **Sinkron live** skor terbaru serta **Kirim sell out ke Monitoring** langsung dari dashboard.

# Performance Sales Dashboard — v11.0

Dashboard performa penjualan untuk memantau target, sales harian, produk terlaris, stok, dan insentif per SPV, toko, dan frontliner. Versi 11.0 menghadirkan kustomisasi tema **Material You**, halaman **Product** (*Device Only* & *Store MONO/MULTI*), penyempurnaan **Top Ranking**, serta perbaikan desain dan tata letak desktop.

## Yang baru di v11.0

### Pilihan Tema & Material You
- Panel **Pilihan Tema (MATERIAL YOU)** tersedia langsung dari ikon palet di rail navigasi desktop maupun menu HP/Tools, lengkap dengan tombol **Hide** untuk menyembunyikan panel saat tidak digunakan.
- Mendukung pergantian mode **Terang** dan **Gelap** secara instan.
- Tersedia **6 palet warna Material You**: **Default**, **Sunset**, **Emerald**, **Yellow**, **Aurora**, dan **Pink** yang mengubah aksen tombol, grafik, dan kartu secara menyeluruh.
- Preferensi mode dan palet warna tersimpan otomatis di browser.

### Tab Product (Type Product & Sell Out)
- **Top 10 Product Device**: menampilkan 10 produk terlaris (1 SKU per model, khusus kategori *Device*) dengan pengurutan berdasarkan **Value** atau **Qty** serta kotak pencarian cepat.
- **Filter Tipe Store & Brand**: mendukung filter **Semua Store**, **MONO**, dan **MULTI**, serta filter **7 Brand Utama** (Apple, Samsung, Huawei, Xiaomi, Oppo, Vivo, Infinix).
- **Tarikan hasil otomatis**: data produk otomatis memprioritaskan data tertanam terbaru dan sinkron langsung dengan filter aktif (Provinsi, Channel, SPV, Toko, dan Brand).
- **Kontribusi By Brand & Tabel Detail**: grafik kontribusi brand yang dapat diklik untuk memfilter produk, serta tabel detail lengkap dengan persentase **Sell Out**.
- **Kategori Store MONO & MULTI**: ringkasan jumlah store, qty, value, serta persentase **Sell Out MONO** dan **Sell Out MULTI** beserta daftar tokonya.
- **Export & Bagikan**: tersedia tombol **Export CSV** dan **Gambar WA** untuk membagikan rekap produk langsung ke WhatsApp.

### Top Ranking (RANKING Nasional)
- Penyempurnaan tampilan peringkat nasional per channel (kartu Top 3, proporsi terhadap peringkat #1, dan bar kontribusi channel) agar lebih bersih dan mudah dipindai.
- Tetap mendukung cetak cepat lewat **Unduh Excel Nasional** (`.xlsx`) dan **Gambar WA** siap kirim ke WhatsApp.

### Perbaikan Desain & Tata Letak Desktop
- **Badge versi di paling atas rail desktop**: tombol versi pada mode desktop dipindahkan ke bagian paling atas rail kiri (di atas ikon Summary) agar langsung terlihat dan mudah diklik.
- **Penyesuaian tinggi rail & responsivitas**: jarak antar-ikon pada rail desktop disesuaikan untuk layar beresolusi lebih pendek agar seluruh menu navigasi dan tombol tema muat rapi tanpa terpotong.
- **Konsistensi visual kartu & tabel**: penyempurnaan kontras, spasi, dan tipografi pada kartu kaca (*glass*) di mode terang maupun gelap.

---

## Yang baru di v10.0

### Tampilan baru bergaya kaca
- Latar gradasi lembut dan kartu kaca (*glass*).
- Font baru, dan judul tiap halaman memakai aksen huruf miring.
- Tersedia mode gelap lewat menu **Tools**.

### Rail navigasi dan bar atas
- Di desktop, menu pindah ke **rail ikon navy** di sisi kiri.
- Bar atas berisi posisi halaman, waktu update terakhir, pencarian, lonceng **toko perlu perhatian**, dan menu **Tools**.

### Monitor Penjualan
Kartu navy di halaman **Summary** yang menampilkan:
- garis sales harian bulan ini dibandingkan bulan lalu,
- batas **butuh per hari** untuk mengejar target,
- empat angka kunci,
- tab provinsi.

### KPI dengan grafik mini
- **Target**: laju kumulatif dibandingkan target.
- **Sales MTD**: tren harian.
- **Kekurangan**: batang harian dibandingkan angka butuh per hari.

### Tampilan HP
- Judul halaman di pita navy.
- Kartu ringkasan gelap.
- Menu bawah yang melayang.

### Cetak Update Sales dan Top Ranking (Excel & WhatsApp)
Laporan harian dan peringkat kini bisa dicetak dan dibagikan langsung dari dashboard:
- **Daily — Update Sales**
  - **Unduh Excel Kategori**: laporan harian per kategori dalam file `.xlsx` (judul otomatis berisi tanggal dan jam update).
  - **Gambar WA**: tabel kategori dibuat jadi gambar, lalu bisa dibagikan atau disalin langsung ke WhatsApp.
- **RANKING — Top Ranking**
  - **Unduh Excel Nasional**: peringkat nasional per channel dalam file `.xlsx`.
  - **Gambar WA**: gambar peringkat siap kirim ke WhatsApp.
- Di Daily, filter yang sedang aktif ikut tercantum di judul laporan, sehingga hasil cetak sesuai dengan yang tampil di layar.

## Perbaikan tambahan

- **Layout menyesuaikan ukuran layar.** Di monitor lebar, konten kini memenuhi layar (batas 2200 px) dan jarak kiri-kanan mengikuti lebar layar, sehingga tidak ada lagi ruang kosong di samping.
- **Daily: kartu "By SPV" menampilkan semua SPV.** Akun SPV tetap hanya melihat data tokonya sendiri di bagian lain, tetapi kartu ini menunjukkan total harian seluruh SPV beserta kontribusinya, dengan baris SPV sendiri tersorot. Data yang dikirim hanya total sales dan unit per SPV per tanggal.
- **Pembaruan lebih ringan.** Riwayat bulanan dipisah dari data harian dan template dikompresi, sehingga ukuran unggahan tiap pembaruan turun dari sekitar 9,8 MB menjadi sekitar 0,8 MB.

## Halaman

| Halaman | Isi |
|---|---|
| Summary | Ringkasan target, sales MTD, achievement, estimasi akhir bulan, dan Monitor Penjualan |
| Daily | Penjualan harian, perbandingan dengan bulan lalu, dan ringkasan per SPV, channel, serta kategori |
| Trend Sales | Tren mingguan |
| SPV | Performa per SPV |
| RANKING | Peringkat nasional |
| By Category Brand – AR & ASP | Attach rate dan ASP per kategori dan brand |
| Product | Top 10 Product Device, kontribusi by brand, sell out, dan kategori store MONO & MULTI |
| Channel | Performa per channel |
| Toko | Performa per toko |
| Frontliner | Performa per frontliner |
| Stock & Sales | Stok dan penjualan |
| Laporan SPV | Laporan per SPV |
| Insentif KPI | Perhitungan insentif |
| Upload Data | Unggah ekspor penjualan dan stok |

## Menu Tools

- Yang baru di versi ini
- Upload data
- Cek kualitas data (toko tanpa target, hari kosong, usia stok)
- Insight AI (ringkasan dan analisa otomatis)
- Pilihan Tema & Mode Gelap / Terang (Material You)
- Keluar / Logout

## Akses dan keamanan

- Login diperlukan untuk membuka dashboard.
- Akun SPV hanya melihat data wilayahnya sendiri. Penyaringan dilakukan di server sebelum data dikirim ke browser.
- Repositori ini tidak menyertakan data penjualan, data akun, maupun kredensial.
