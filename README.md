# Menulis HSK — 3600 Kosakata

Aplikasi web satu file (`index.html`) untuk berlatih menulis karakter Mandarin (**Hanzi**) pada papan **Tianzige (`340×340`)**, lengkap dengan animasi urutan goresan, penilaian tulisan otomatis, audio pelafalan Mandarin, dukungan tiga bahasa antarmuka (**ID / EN / DE**), tema **Light / Dark**, serta ekspor riwayat latihan ke **CSV**.

- **Judul halaman:** `Menulis HSK — 3600 Kosakata`
- **Tautan hub level:** [`https://inisl.github.io/Menulis-HSK/`](https://inisl.github.io/Menulis-HSK/)
- **Struktur berkas:** 1 file HTML mandiri (`index.html`, 484.750 byte / ~485 KB, 461.446 karakter) dengan HTML, CSS kustom, Tailwind CSS terkompilasi inline, data kosakata inline, dan seluruh logika JavaScript.

---

## Daftar Isi

1. [Fitur Utama](#fitur-utama)
2. [Navigasi & Antarmuka](#navigasi--antarmuka)
3. [Cakupan Dataset Kosakata (`HSK1_RAW` & `HSK_DE`)](#cakupan-dataset-kosakata-hsk1_raw--hsk_de)
4. [Arsitektur Teknis & Dependensi](#arsitektur-teknis--dependensi)
5. [Struktur Modul JavaScript](#struktur-modul-javascript)
6. [Penyimpanan Lokal (`SafeStorage`)](#penyimpanan-lokal-safestorage)
7. [Penggunaan](#penggunaan)
8. [Catatan Teknis & Keterbatasan Saat Ini](#catatan-teknis--keterbatasan-saat-ini)

---

## Fitur Utama

- **Latihan menulis Hanzi di papan Tianzige (`340×340`)** dengan dua lapis kanvas terpisah (`#guideCanvas` dan `#drawCanvas`).
- **Tiga mode latihan menulis:**
  - `🎯 Guide` — mode panduan goresan.
  - `🧠 Memory` — mode latihan mengingat karakter (`recall`).
  - `✍️ Freehand` — mode menulis bebas.
- **Mesin kuas kaligrafi lebar-variabel** berbasis kurva *Catmull-Rom spline* (`subdivisions = 6`, lebar dasar `15.5 * scale`), dukungan tekanan pena (*pressure*), serta perlindungan sentuh Safari iPadOS & Apple Pencil (`touch-action: none`, *zero dead-zone*, tanpa seleksi teks atau menu *callout*).
- **Animasi & validasi urutan goresan** menggunakan data vektor `hanzi-writer-data@2.0` dari jsDelivr CDN, dilengkapi fungsi *fallback* internal (`buildFallbackVector`).
- **Penilaian otomatis & perbandingan visual berdampingan** antara **Hasil Coretan Asli** dan **Huruf Standar** melalui modal hasil nilai (`#gradeModal`), lengkap dengan badge huruf nilai, skor `/ 100`, dan umpan balik.
- **Audio pelafalan Mandarin (`zh-CN`)** dengan dua kecepatan: normal (`1.0x`) dan lambat (`0.65x`).
- **Pencarian & navigasi cepat:** pencarian lintas level (`#homeSearchInput`), pencarian autocomplete dengan dukungan keyboard (`#wordSearchInput` / `#wordSearchList`), filter level, filter rentang *batch*, lompat nomor (`#`), serta tombol `← Prev` / `Next →`.
- **Sheet Rekap & Ekspor `.CSV`:** menyimpan perbandingan gambar tulisan, menampilkan rata-rata skor, mengunduh riwayat via `exportRecapCSV()`, serta menghapus riwayat melalui modal konfirmasi (`#confirmClearModal`).
- **Multi-tema & multi-bahasa:** toggle tema **Light / Dark** dan bahasa antarmuka **ID / EN / DE** dengan preferensi tersimpan di perangkat.

---

## Navigasi & Antarmuka

### Header Utama (Sticky)

- Identitas aplikasi: ikon Hanzi `汉`, judul **Menulis HSK**, subjudul **3600 Kosakata**.
- Tombol kembali **`← Semua Level`** menuju `https://inisl.github.io/Menulis-HSK/`.
- Toggle tema **`☀️ Light` / `🌙 Dark`**.
- Toggle bahasa **`🇮🇩 ID` / `🇬🇧 EN` / `🇩🇪 DE`**.
- Bilah navigasi **3 tab aktif**:
  1. `🏠 Beranda` (`#tab-home`)
  2. `✍️ Menulis` (`#tab-write`)
  3. `📊 Sheet Rekap` (`#tab-recap`)

### 1. Tab Beranda (`#tab-home`)

- **Kartu Progres Keseluruhan:** menampilkan persentase dan rasio `0 / 3600 latihan selesai`.
- **Kartu Kosakata HSK 1–5:** menampilkan jumlah kata selesai, *progress bar*, dan tombol pintas **`Latih Kata →`**.
- **Perpustakaan Kosakata HSK 1–5 (`#1 爱 – #3600 作出`):** tab filter level (`#levelTabs`), kolom pencarian (`#homeSearchInput`), filter rentang batch (`#homeBatchFilter`), catatan pencarian lintas level (`#searchAllNote`), dan grid kartu kosakata responsif (`#vocabGrid`) yang dapat diketuk untuk membuka latihan di tab Menulis.

### 2. Tab Menulis (`#tab-write`)

- **Bilah Navigator:** tab level (`#writeLevelTabs`), `← Prev` / `Next →`, input lompat nomor (`#jumpNumberInput`), kolom pencarian autocomplete (`#wordSearchInput`), dropdown rentang kata (`#writeBatchSelect`), dan dropdown pilih kata (`#quickWordSelect`).
- **Panel Info Kata (kiri):** badge nomor & level (mis. `#1 HSK 1`), kelas kata, Hanzi besar (`Noto Serif SC`), Pinyin, arti utama dan arti sekunder, tombol audio `1.0x` & `0.65x`, serta tab urutan karakter beruntun (`#charSequenceTabs`).
- **Panel Studio Kanvas (kanan):** indikator status sentuh dan koordinat real-time (`X, Y`), label progres goresan (`Goresan X / Y`), badge sumber vektor (`Kaligrafi Vektor Aktif`), tab mode (`Guide` / `Memory` / `Freehand`), kanvas Tianzige `340×340`, tombol kontrol (`▶ Lihat Urutan`, `↩️ Ulangi`, `🗑️ Hapus`), dan tombol utama **`✓ Selesai & Nilai Karakter Ini`**.

### 3. Tab Sheet Rekap (`#tab-recap`)

- Menampilkan nilai rata-rata (`#recapAvgScore`), tombol **`📥 Download .CSV`**, tombol **`Hapus Riwayat`**, serta daftar catatan penilaian dan gambar perbandingan coretan asli vs huruf standar (`#recapListContainer`).

### Komponen Pendukung

- **Modal Penilaian (`#gradeModal`):** menampilkan badge huruf nilai, skor akurasi, perbandingan gambar `Hasil Coretan Asli` vs `Huruf Standar`, umpan balik, tombol `Tutup / Ulangi`, dan `💾 Simpan & Next →`.
- **Modal Konfirmasi Hapus (`#confirmClearModal`):** konfirmasi sebelum menghapus seluruh catatan dan gambar di Sheet Rekap.
- **Toast Notifikasi (`#toastBox`):** pesan singkat di bagian bawah layar.

---

## Cakupan Dataset Kosakata (`HSK1_RAW` & `HSK_DE`)

Data kosakata disematkan langsung di blok `<script>` pertama (`324.896` karakter) dengan format array:

```js
[hanzi, pinyin, kelas_kata, english, indonesia]
```

Secara keseluruhan terdapat **3.600 entri kosakata** (`#1 爱` – `#3600 作出`) dengan **1.527 karakter Hanzi unik** (seluruh karakter berada pada rentang CJK Unified Ideographs, tanpa karakter non-Hanzi pada field kata).

### Statistik per Level

| Level | Rentang Nomor | Jumlah Kata | Kata Pertama | Kata Terakhir | Hanzi Unik | Entri `ID == EN` | Kelas Kata Terbanyak (5 besar) |
| :--- | :--- | ---: | :--- | :--- | ---: | ---: | :--- |
| **HSK 1** | `#1–#300` | 300 | `爱` (*ài*) | `做饭` (*zuòfàn*) | 248 | 0 | `n.` (115), `v.` (60), `pron.` (37), `adj.` (19), `num.` (18) |
| **HSK 2** | `#301–#500` | 200 | `啊` (*a*) | `左边` (*zuǒbian*) | 200 | 2 | `n.` (78), `v.` (56), `adj.` (12), `adv.` (10), `part.` (5) |
| **HSK 3** | `#501–#1000` | 500 | `阿姨` (*āyí*) | `作业` (*zuòyè*) | 480 | 7 | `n.` (221), `v.` (124), `adj.` (43), `adv.` (26), `mw.` (15) |
| **HSK 4** | `#1001–#2000` | 1.000 | `啊` (*ā*) | `作者` (*zuòzhě*) | 803 | 8 | `n.` (386), `v.` (276), `adj.` (92), `adv.` (47), `v. / n.` (24) |
| **HSK 5** | `#2001–#3600` | 1.600 | `哎` (*āi*) | `作出` (*zuòchū*) | 1.130 | 1.600 | `n.` (585), `v.` (529), `adj.` (156), `v. / n.` (66), `adv.` (46) |

*Catatan:* tidak ada field arti bahasa Inggris maupun bahasa Indonesia yang kosong di seluruh 3.600 entri.

### Distribusi Panjang Kata (Jumlah Karakter Hanzi)

| Panjang Kata | Jumlah Entri |
| :--- | ---: |
| 1 karakter | 831 |
| 2 karakter | 2.625 |
| 3 karakter | 135 |
| 4 karakter | 9 |

Contoh entri 4 karakter: `不好意思`, `十字路口`, `丰富多彩`, `各行各业`, `亲朋好友`, `酸甜苦辣`, `五颜六色`, `一路顺风`, `中华民族`.

### Cakupan Terjemahan Bahasa Jerman (`HSK_DE`)

- Objek `HSK_DE` berisi **3.600 entri** dengan kunci `"1"` hingga `"3600"`, yaitu **seluruh kosakata HSK 1–5** (awalnya hanya 300 entri HSK 1).
- Cakupan per level:

| Level | Rentang Nomor | Entri Jerman | Cakupan |
| :--- | :--- | ---: | :--- |
| **HSK 1** | `#1–#300` | 300 / 300 | Penuh |
| **HSK 2** | `#301–#500` | 200 / 200 | Penuh |
| **HSK 3** | `#501–#1000` | 500 / 500 | Penuh |
| **HSK 4** | `#1001–#2000` | 1.000 / 1.000 | Penuh |
| **HSK 5** | `#2001–#3600` | 1.600 / 1.600 | Penuh |

- Seluruh 3.600 entri memiliki terjemahan Jerman, sehingga mode DE tidak lagi jatuh kembali ke arti bahasa Inggris (logika *fallback* `meaningOf`: `w.de || w.en` tetap ada sebagai pengaman).

---

## Arsitektur Teknis & Dependensi

- **Markup & Styling:**
  - CSS variabel adaptif untuk mode terang (`:root`) dan gelap (`html.dark`).
  - **Tailwind CSS** yang sudah dikompilasi inline (tanpa CDN runtime Tailwind).
- **Font Eksternal (Google Fonts):**
  - `Inter` (bobot `400;500;600;700;800`) untuk antarmuka.
  - `Noto Serif SC` (bobot `500;600;700`) untuk karakter Hanzi.
- **Data Urutan Goresan (jsDelivr CDN):**
  - `https://cdn.jsdelivr.net/npm/hanzi-writer-data@2.0/{char}.json` (diambil secara dinamis untuk setiap karakter Hanzi).
- **JavaScript Inline:**
  - Blok `<script>` ke-1 (`324.896` karakter): deklarasi `HSK1_RAW` dan `HSK_DE`.
  - Blok `<script>` ke-2 (`88.540` karakter): seluruh logika aplikasi tanpa bundler maupun framework eksternal.

---

## Struktur Modul JavaScript

Di dalam blok `<script>` kedua, logika aplikasi dikelompokkan ke dalam bagian-bagian berikut (penomoran mengikuti komentar asli di dalam kode; bagian `3` tidak ada):

| Bagian | Tanggung Jawab | Fungsi / Simbol Utama |
| :--- | :--- | :--- |
| **1. Safe Storage** | Pembungkus `localStorage` dengan *fallback* memori untuk Safari iPadOS / WebView | `SafeStorage.get`, `SafeStorage.set` |
| **2. Database & Migrasi** | Pemetaan `HSK1_RAW` + `HSK_DE` ke `HSK1_VOCAB` dan migrasi daftar lama 485 kata | `HSK1_VOCAB`, `migrateTo300` |
| **4. State & Lokalisasi** | Pengelolaan state aplikasi, terjemahan ID/EN/DE, kelas kata, dan toast | `tr`, `meaningOf`, `meaningAlt`, `formatPos`, `showToast` |
| **5. Mesin Kuas Kaligrafi** | Penghalusan jalur dan penggambaran goresan lebar-variabel | `catmullRomSpline`, `drawCalligraphyBrushStroke` |
| **6. Kanvas Tianzige & Vektor** | Setup resolusi kanvas, grid Tianzige, transformasi Hanzi, pemuatan vektor & fallback | `setupCanvasResolution`, `drawTianzigeGrid`, `applyHanziTransform`, `mapHanziPoint`, `smoothMedianPoints`, `buildFallbackVector`, `loadCharacterVector`, `updateVectorBadge`, `renderGuideLayer`, `drawSmoothArrowAndBadge`, `renderDrawLayer`, `redrawAllCanvases`, `updateStrokeProgressLabel` |
| **7. Penanganan Sentuh** | Input pointer (`120Hz coalesced`) dan validasi goresan | `toNormalized340`, `beginPointerStroke`, `movePointerStroke`, `endPointerStroke`, `validateStrokeMatch` |
| **8. Animasi & Kontrol** | Pemutaran urutan goresan, undo, dan hapus kanvas | `playStrokeAnimation`, `nextFrame`, `undoLastStroke`, `clearCurrentChar` |
| **9. Perbandingan & Penilaian** | Snapshot coretan vs huruf standar serta penilaian bentuk goresan terhadap median standar | `buildSideBySideComparisonSnapshots`, `resampleStroke`, `errorToScore`, `scoreOneStroke`, `scoreCharacter`, `finishAndGrade`, `closeGradeModal`, `saveAndNextItem` |
| **10. Sheet Rekap & CSV** | Tampilan riwayat, ekspor CSV, dan hapus riwayat | `renderRecapList`, `exportRecapCSV`, `openClearRecapConfirm`, `closeClearRecapConfirm`, `confirmClearRecap` |
| **11. Audio & Pemilih Kata** | Pelafalan Mandarin (`zh-CN`), ekstraksi Hanzi, preload vektor, dan navigasi kata/karakter | `speakMandarin`, `speakCurrentFocus`, `speakActiveItem`, `extractHanziChars`, `preloadSequenceVectors`, `selectWordByIndex`, `navigateWord`, `jumpToWordNumber`, `selectCharacterTab`, `getActiveWord`, `updateWriteStudioDetails`, `setWritingMode` |
| **12. Render Beranda** | Statistik dashboard, tab level, batch filter, dan grid kosakata | `updateDashboardProgress`, `levelOf`, `updateLevelTabs`, `buildBatchOptions`, `setHomeLevel`, `renderHomeGrid`, `openWordFromHome` |
| **13. Navigasi, Tema & Bahasa** | Perpindahan tab, tema Light/Dark, i18n, pencarian autocomplete, dan batch tab Menulis | `switchTab`, `setTheme`, `setLang`, `applyTranslations`, `findWords`, `renderWordSearch`, `wordSearchKey`, `pickWordSearch`, `closeWordSearch`, `populateQuickWordDropdown`, `setWriteBatch`, `updateWriteLevelTabs`, `setWriteLevel` |
| **14. Inisialisasi** | Listener `resize` dan `DOMContentLoaded` (default: mode `guide`, kata indeks `0`, tab `home`) | Event listener inisialisasi |

---

## Penyimpanan Lokal (`SafeStorage`)

Aplikasi menyimpan seluruh state pengguna secara lokal di browser melalui `localStorage` dengan *fallback* objek memori sementara (`mem`) bila `localStorage` dibatasi.

| Key | Fungsi |
| :--- | :--- |
| `hsk1_data_v300` | Penanda bahwa migrasi sekali jalan dari format daftar lama (485 kata) telah dijalankan |
| `hsk1_backup_485` | Cadangan data lama saat proses `migrateTo300()` berjalan |
| `hsk1_best_scores` | Penyimpanan skor terbaik latihan |
| `hsk1_recap_v3` | Daftar riwayat penilaian dan gambar perbandingan pada Sheet Rekap |
| `hsk1_theme` | Preferensi tema (`light` / `dark`) |
| `hsk1_lang` | Preferensi bahasa antarmuka (`id` / `en` / `de`) |

---

## Penggunaan

1. Buka file `index.html` langsung di browser modern (atau sajikan melalui *static hosting* seperti GitHub Pages).
2. Pastikan perangkat memiliki akses internet saat pertama kali memuat karakter agar **Google Fonts** (`Inter`, `Noto Serif SC`) dan data vektor urutan goresan (`hanzi-writer-data@2.0`) dapat diunduh dari CDN.
3. Di tab **Beranda**, pilih level (`HSK 1`–`HSK 5`) atau cari kata melalui kolom pencarian, lalu ketuk kartu kata.
4. Di tab **Menulis**, pilih mode latihan (`Guide`, `Memory`, atau `Freehand`), dengarkan pengucapan (`1.0x` / `0.65x`), tulis setiap karakter di papan Tianzige, lalu tekan **`Selesai & Nilai Karakter Ini`**.
5. Tekan **`Simpan & Next →`** untuk menyimpan hasil ke **Sheet Rekap** dan melanjutkan ke item berikutnya.
6. Buka tab **Sheet Rekap** kapan saja untuk meninjau perbandingan tulisan atau mengunduh riwayat dalam format `.csv`.

---

## Catatan Teknis & Keterbatasan Saat Ini

- **Arti bahasa Indonesia HSK 5 belum diterjemahkan:** seluruh **1.600 entri HSK 5 (`#2001–#3600`)** sementara masih menggunakan teks bahasa Inggris pada kolom arti Indonesia (sejalan dengan catatan komentar di awal `HSK1_RAW`). Selain itu, beberapa entri HSK 2 (2 kata), HSK 3 (7 kata), dan HSK 4 (8 kata) memiliki teks Indonesia yang identik dengan bahasa Inggris.
- **Terjemahan Jerman lengkap (HSK 1–5):** `HSK_DE` mencakup seluruh `#1–#3600`. Terjemahan `#3001–#3600` (600 kata HSK 5 terakhir) ditulis berupa padanan ringkas yang mengikuti arti bahasa Inggris, sehingga sebaiknya dikoreksi bila ada nuansa yang kurang pas.
- **Ketergantungan jaringan untuk aset eksternal:** meskipun data kata dan Tailwind CSS sudah inline, aplikasi tetap meminta Google Fonts dan JSON urutan goresan dari `cdn.jsdelivr.net`.
- **Tidak ada sinkronisasi cloud/backend:** seluruh progres dan gambar tersimpan lokal di browser masing-masing perangkat (`SafeStorage` / `localStorage`), dan dapat diekspor sebagai `.csv` dari tab Sheet Rekap.
- **Sisa tata letak fitur Kalimat (Sentences):** tab ketiga (**Kalimat / 275**) dan kartu ringkasan ketiganya telah dihapus dari markup aktif, namun kontainer `<nav>` masih memakai kelas `grid-cols-4` (3 tombol aktif) dan kartu ringkasan Beranda memakai `md:grid-cols-3` (2 kartu aktif).
- **Penamaan warisan versi lama:** beberapa nama variabel, key penyimpanan, komentar, dan pesan galat masih memakai prefiks/label lama (mis. `HSK1_RAW`, `hsk1_*`, komentar `DATABASE 300 KOSAKATA`, pesan fallback `hsk-data.js` meski data sudah inline, serta atribut HTML awal `max="300"` pada `#jumpNumberInput` yang diperbarui secara dinamis oleh `updateWriteLevelTabs()`).
