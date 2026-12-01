# Panduan Strategi Trading Crypto di Pluang Pro (SuperTrend + EMA 200)

Panduan ini disusun khusus untuk trading aset kripto spot di **Pluang (Pro Mode / Pluang Web Trading)** menggunakan **koin berlabel Pro**, sehingga Anda dapat memanfaatkan fitur chart **TradingView**, **Limit Order**, dan **Stop Order** secara penuh.

---

## 1. Ringkasan Parameter Strategi

| Komponen | Pengaturan | Fungsi |
| :--- | :--- | :--- |
| **Platform** | Pluang (Pro Mode / Web Trading) | Akses order lanjutan (*Limit* & *Stop Order*) dan chart TradingView |
| **Jenis Aset** | Koin Crypto **Pro** | Wajib koin Pro agar mendukung *Limit Order* & *Stop Order* |
| **Timeframe** | **1 Jam (`1H`)** | Menyeimbangkan kualitas sinyal dan frekuensi peluang (*intraday/swing*) |
| **Indikator 1** | **EMA 200** (`Length: 200`) | Filter tren utama (*Bullish* jika harga di atas garis, *Bearish* jika di bawah) |
| **Indikator 2** | **SuperTrend** (`ATR: 10`, `Factor: 3`) | Pemicu sinyal masuk (*entry*) dan referensi kenaikan struktur harga |
| **Order Masuk** | **Buy Limit Order** | Mendapatkan harga beli spesifik tanpa mengejar harga (*FOMO*) |
| **Stop Loss Awal** | **Stop Order -5%** | Membatasi kerugian maksimal di 5% dari harga beli |
| **Manajemen Profit** | **Manual Trailing Stop** | Menaikkan *Stop Order* secara bertahap setiap harga naik untuk mengunci cuan |

---

## 2. Persiapan Chart & Indikator di Pluang Pro

1. Buka aplikasi **Pluang** (aktifkan **Pro Mode**) atau akses **Pluang Web Trading** di browser.
2. Pilih koin kripto yang sudah mendukung fitur **Pro** (pastikan panel order menampilkan opsi *Limit*, *Stop*, atau *Stop-Limit*).
3. Pada tampilan chart **TradingView**, ubah timeframe menjadi **`1H` (1 Jam)**.
4. Klik menu **Indicators (Indikator)** lalu tambahkan dua indikator berikut:
   - **Moving Average Exponential (EMA):**
     - Buka pengaturan (ikon roda gigi) -> ubah **Length** menjadi **`200`**.
     - Beri warna yang kontras (misalnya **kuning** atau **biru**).
   - **SuperTrend:**
     - Gunakan pengaturan bawaan TradingView (**ATR Length = `10`**, **Factor = `3`**).
     - Biasanya tampil berwarna **Hijau** saat tren naik dan **Merah** saat tren turun.

---

## 3. Aturan Entry (Beli dengan Limit Order)

### Syarat Wajib Entry (Tunggu Candle 1H Tutup / *Close*)
Jangan masuk posisi di tengah-tengah candle yang masih berjalan karena sinyalnya masih bisa berubah (*repaint* sebelum close). Pastikan **semua** syarat berikut terpenuhi saat candle 1H selesai terbentuk:

1. **Harga Berada di Atas EMA 200 (Filter Tren):**
   - Posisi harga *close* candle harus berada **di atas garis EMA 200**.
   - Jika harga masih di bawah EMA 200, **abaikan semua sinyal beli** meskipun SuperTrend berwarna hijau.
2. **SuperTrend Berwarna Hijau (Sinyal Momentum):**
   - Kondisi terbaik: SuperTrend baru berubah warna dari **Merah menjadi Hijau**, atau
   - Harga sedang dalam tren naik (SuperTrend hijau), mengalami koreksi (*pullback*) ringan mendekati garis SuperTrend / EMA 200, lalu memantul (*bounce*) dengan candle hijau yang kuat.
3. **Hindari Kondisi Sideways Parah:**
   - Jika garis EMA 200 terlihat datar (*flat*) dan harga terus memotong garis EMA 200 naik-turun dalam rentang sempit, sebaiknya tunggu (*wait and see*) karena berisiko memicu sinyal palsu berulang (*whipsaw*).

### Cara Eksekusi Beli dengan Buy Limit Order
1. Pilih tab **Buy (Beli)** dan ganti tipe order menjadi **Limit**.
2. Tentukan **Limit Price** (harga beli yang Anda inginkan):
   - **Opsi Konservatif (Retest):** Pasang *Buy Limit* sedikit di bawah harga pasar saat ini (misalnya di area pertengahan body candle konfirmasi, atau sedikit di atas garis SuperTrend / support terdekat) untuk menunggu koreksi kecil sebelum melesat.
   - **Opsi Agresif:** Pasang *Buy Limit* tepat di harga *close* candle 1H (atau 1–2 tick di bawah harga bid/ask berjalan) jika momentum sangat kuat.
3. Masukkan nominal/jumlah koin yang ingin dibeli, lalu konfirmasi order.
4. Catat **Harga Beli Aktual (*Entry Price*)** setelah order berhasil tereksekusi (*filled*).

> **Catatan:** Jika order *Buy Limit* tidak kunjung terisi dan harga sudah naik terlalu jauh atau SuperTrend berubah merah, **batalkan (Cancel)** *Buy Limit* tersebut. Jangan mengejar harga (*FOMO*).

---

## 4. Pasang Stop Loss Awal (-5%)

**Segera** setelah *Buy Limit Order* Anda terisi (*filled*), langsung pasang order proteksi jual sebesar **5% di bawah harga entry**.

### Rumus Stop Loss Awal
$$\text{Harga Stop Loss} = \text{Harga Entry} \times 0{,}95$$

**Contoh Perhitungan:**
- Harga Entry (*Buy Limit*): `Rp100.000` (atau `$100.00`)
- Harga Stop Loss (-5%): `Rp100.000 × 0,95 = Rp95.000` (atau `$95.00`)

### Cara Memasang di Pluang Pro
1. Buka tab **Sell (Jual)** pada koin yang sama.
2. Pilih tipe order **Stop** (*Stop-Market*) atau **Stop-Limit**:
   - **Stop (Stop-Market) — Lebih disarankan untuk kepastian keluar:**
     - Masukkan **Trigger / Stop Price** = `Rp95.000`.
     - Begitu harga menyentuh `Rp95.000`, sistem langsung menjual di harga pasar terbaik saat itu. (*Risiko: ada potensi slippage tipis saat pasar jatuh sangat cepat*).
   - **Stop-Limit — Jika ingin mengontrol harga jual minimum:**
     - Masukkan **Trigger Price** = `Rp95.000`.
     - Masukkan **Limit Price** sedikit di bawah trigger (misalnya `Rp94.500`) agar order tetap punya ruang untuk terjual. (*Risiko: jika harga anjlok melewati `Rp94.500` dalam sekejap, order bisa tidak terjual*).
3. Pilih **100%** dari jumlah koin yang baru Anda beli untuk posisi tersebut, lalu pasang order.

---

## 5. Cara Menaikkan Stop Order (Manual Trailing Stop)

Karena strategi ini menaikkan *Stop Order* secara manual setiap kali harga naik (berfungsi seperti *Trailing Stop*), gunakan aturan yang disiplin agar profit Anda terkunci tetapi koin tetap punya ruang bernapas untuk terus naik.

### Aturan Emas Trailing Stop
1. **Hanya boleh digeser NAIK**, jangan pernah menurunkan kembali *Stop Order* yang sudah dinaikkan.
2. Evaluasi pergerakan harga **setiap pergantian candle 1 Jam (1H)** agar tidak terpancing pergerakan acak menit demi menit.

### Metode Kenaikan Bertahap (Rekomendasi Praktis)

#### Tahap 1: Mengamankan Modal (*Break-Even Point* / BEP)
- **Kapan:** Saat harga sudah naik sekitar **+5% sampai +6%** dari *Harga Entry*.
- **Tindakan:** Geser *Stop Order* dari `-5%` ke **sedikit di atas Harga Entry** (sekitar **+0,3% s/d +0,5%**) untuk menutup biaya transaksi (*fee*/pajak).
- **Tujuan:** Pada titik ini, skenario terburuk Anda adalah impas (*risk-free trade*).

#### Tahap 2: Mengunci Profit dengan Jarak 5% dari Puncak atau Garis SuperTrend
Setelah melewati *Break-Even*, pilih salah satu acuan berikut (atau ambil nilai yang **lebih aman / lebih tinggi**):

- **Acuan A — Jarak Tetap 5% dari Harga Tertinggi (*High*) Baru:**
  $$\text{Stop Price Baru} = \text{Harga Tertinggi Terbaru} \times 0{,}95$$
  Cocok saat harga naik kencang (*rally*) meninggalkan garis SuperTrend cukup jauh.
- **Acuan B — Mengikuti Garis SuperTrend 1H:**
  Setiap kali candle 1H tutup dan garis **SuperTrend Hijau** naik membentuk anak tangga baru di atas harga entry, naikkan *Stop Order* tepat **sedikit di bawah garis SuperTrend** (sekitar `0,5%–1%` di bawah garis SuperTrend agar tidak mudah tersentuh *wick*/ekor candle).

---

### Simulasi Lengkap Skenario Trading

Misalkan Anda membeli 1 unit koin Pro di harga **`Rp100.000`**:

| Kondisi Harga Pasar | Aksi pada Stop Order | Status Posisi |
| :--- | :--- | :--- |
| **Entry terisi di `Rp100.000`** | Pasang Stop Order awal di **`Rp95.000`** | Risiko maksimal **-5%** |
| **Harga naik ke `Rp106.000` (+6%)** | Naikkan Stop Order ke **`Rp100.500`** (BEP + fee) | Sudah **bebas risiko rugi** |
| **Harga naik ke `Rp115.000` (+15%)** | Naikkan Stop Order ke **`Rp109.250`** (`115.000 × 0,95`) atau mengikuti garis SuperTrend jika di atas `Rp109.250` | Profit terkunci minimal **~9,25%** |
| **Harga naik ke `Rp125.000` (+25%)** | Naikkan Stop Order ke **`Rp118.750`** (`125.000 × 0,95`) | Profit terkunci minimal **~18,75%** |
| **Harga berbalik turun menyentuh `Rp118.750`** | Stop Order tereksekusi otomatis | Keluar dengan **profit ~18,75%** |

---

### Cara Teknis Menggeser Stop Order di Aplikasi Pluang Pro
Karena aset kripto spot yang sudah terpasang di *Stop Order* lama statusnya sedang terkunci (*locked*), Anda perlu memperbaruinya dengan urutan berikut:
1. Masuk ke menu **Open Orders** pada halaman trading koin tersebut.
2. **Cancel** (batalkan) *Stop Order* jual yang lama.
3. Kembali ke panel **Sell** -> pilih **Stop** (atau **Stop-Limit**).
4. Masukkan **Trigger Price** baru yang lebih tinggi, pilih **100%** jumlah koin, lalu konfirmasi order.

> **Tips Kecepatan:** Lakukan proses *Cancel -> Pasang Order Baru* saat candle baru saja *close* dan volatilitas sedang normal agar aset tidak terlalu lama berada dalam kondisi tanpa proteksi.

---

## 6. Sinyal Keluar Tambahan (Selain Tersentuh Stop Order)

Selain keluar otomatis karena harga menyentuh *Trailing Stop Order*, Anda juga dapat menutup posisi secara manual (dengan *Limit Sell* atau *Market Sell*) apabila:
- Candle 1H **close di bawah garis SuperTrend** (SuperTrend berubah **Merah**) **DAN** harga turun menembus **EMA 200**. Ini menandakan tren naik 1H kemungkinan besar sudah berakhir.

---

## 7. Checklist Sebelum Eksekusi & Manajemen Risiko

Gunakan checklist ini sebelum menekan tombol beli:
- [ ] Koin yang dipilih adalah koin **Pro** di Pluang.
- [ ] Timeframe chart sudah di **`1H`**.
- [ ] Harga *close* candle berada **di atas EMA 200**.
- [ ] Indikator **SuperTrend** berwarna **Hijau**.
- [ ] Sudah menggunakan **Buy Limit Order** (bukan asal *Market Buy* saat harga sudah terbang jauh).
- [ ] Sudah menyiapkan angka **Stop Loss -5%** (`Harga Entry × 0,95`) untuk langsung dipasang setelah order beli terisi.
- [ ] Ukuran posisi (*position sizing*) wajar: disarankan tidak menaruh 100% modal pada satu koin saja.

---

*Disclaimer: Panduan ini bersifat edukasi untuk membantu kedisiplinan eksekusi dan manajemen risiko trading teknikal. Tidak ada strategi yang menjamin keuntungan 100% di pasar kripto yang sangat fluktuatif. Selalu perhitungkan biaya transaksi (fee/pajak) dan sesuaikan dengan profil risiko pribadi Anda.*
