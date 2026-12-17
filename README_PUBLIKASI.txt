WEBGIS PRIORITAS PENGEMBANGAN BLUE-GREEN INFRASTRUCTURE KOTA CIREBON
=======================================================================

ISI PAKET
- index.html: halaman utama WebGIS (Leaflet + data hasil ekspor QGIS2Web)
- data/: data spasial GeoJSON dalam format JavaScript
- css/, js/, legend/: pustaka, style, dan simbol peta

CARA MEMASANG DI GITHUB PAGES
1. Ekstrak seluruh isi ZIP ini ke sebuah folder.
2. Buka repository GitHub yang digunakan untuk GitHub Pages.
3. Unggah SELURUH ISI folder hasil ekstraksi ke direktori utama (root) repository.
   Pastikan index.html berada langsung di root, bukan di dalam folder tambahan.
4. Commit perubahan ke branch/folder yang dipakai GitHub Pages.
5. Buka kembali alamat GitHub Pages setelah proses deployment selesai.

PENTING
- Jangan membuka index.html langsung dari dalam ZIP. Ekstrak dahulu agar folder data,
  css, js, dan legend dapat dibaca oleh browser.
- Peta dasar menggunakan OpenStreetMap; koneksi internet diperlukan untuk basemap.
- Semua layer tematik utama dan data hasil analisis berada di folder data/.
- Layer bahaya banjir hanya layer pendukung dan bukan parameter Weighted Overlay BGI.

METODE DAN SKOR YANG DITAMPILKAN PADA TAB METODOLOGI
Bobot:
- Penggunaan lahan: 40%
- Kemiringan lereng: 25%
- Elevasi: 25%
- Jarak dari sungai: 10%
Total: 100%

Skor penggunaan lahan:
- Lahan kosong: 5
- Empang: 5
- Sawah irigasi: 5
- Sawah tadah hujan: 5
- Perkebunan/kebun: 4
- Semak belukar: 4
- Tegalan: 3
- Permukiman: 1
- Sungai: dikecualikan dari area pengembangan langsung

Skor kemiringan lereng:
- 0–8% (datar): 5
- 8–15% (landai): 3
- >15% (curam): 1

Skor elevasi:
- 0–25 m (rendah): 5
- 25–100 m (sedang): 3
- >100 m (tinggi): 1

Skor jarak sungai yang sesuai dengan kelas pada data peta yang disertakan:
- 0–50 m: 5
- 50–100 m: 3
- >100 m: 1

Rumus:
Skor akhir = (0,40 x skor penggunaan lahan) + (0,25 x skor kemiringan lereng)
           + (0,25 x skor elevasi) + (0,10 x skor jarak sungai)

CATATAN KONSISTENSI DATA
File peta jarak sungai pada ZIP ini memiliki kelas 0–50 m, 50–100 m, dan >100 m.
Ini berbeda dari rentang 0–100 m, >100–300 m, dan >300 m yang pernah disebut dalam
pembahasan sebelumnya. Tab metodologi mengikuti kelas yang benar-benar tersimpan pada
data peta yang diunggah saat ini. Jika raster/hasil buffer sumber yang final ternyata
menggunakan rentang berbeda, reklasifikasi dan hasil Weighted Overlay perlu disamakan
ulang di QGIS sebelum dipublikasikan.

Kelas hasil akhir pada data:
- Rendah
- Sedang
- Tinggi
- Sangat Tinggi

Interval angka batas empat kelas hasil akhir tidak ditampilkan karena atribut output
yang tersedia pada data spasial hanya memuat nama kelas prioritas dan luas, bukan nilai
skor akhir maupun batas interval klasifikasinya.
