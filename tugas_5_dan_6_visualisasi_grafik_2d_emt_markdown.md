# LAPORAN PRAKTIKUM KOMPUTASI MATEMATIKA
## KEGIATAN BELAJAR PEKAN 5–6: VISUALISASI GRAFIK DUA DIMENSI (2D) DENGAN EMT

| Identitas | Keterangan |
| :--- | :--- |
| **Nama Mahasiswa** | Yunisa Rahmawati |
| **Nomor Induk Mahasiswa (NIM)** | 25030630098 |
| **Kelas / Program Studi** | Matematika F / S1 Matematika |
| **Fakultas / Universitas** | Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Negeri Yogyakarta |
| **Topik Praktikum** | Kurva Fungsi Eksplisit, Kurva Parametrik, Koordinat Polar, Kurva Implisit, dan Bidang Vektor 2D |

---

### 1. Pendahuluan
Visualisasi grafis merupakan komponen vital dalam analisis matematis untuk mengamati perilaku fungsi, titik potong kurva, asimtot, simetri, maupun daerah penyelesaian pertidaksamaan. Pada pekan ke-5 dan ke-6 ini, praktikum difokuskan pada pemanfaatan perintah `plot2d()` dan paket pendukung pada Euler Math Toolbox (EMT) untuk menggambar beragam representasi kurva dua dimensi.

### 2. Ragam Teknik Visualisasi 2D di EMT
1. **Kurva Fungsi Satu Peubah ($y = f(x)$):** Digambar menggunakan `plot2d("ekspresi", xmin, xmax)` atau dengan melewatkan vektor diskrit `x` dan `y`. Penambahan kurva pada kanvas yang sama dilakukan melalui parameter `>add`, sedangkan kustomisasi tampilan menggunakan `color`, `thickness`, `style`, `grid`, `xl`, `yl`, dan `title`.
2. **Kurva Parametrik $(x(t), y(t))$:** Memetakan dua ekspresi fungsi terhadap parameter $t \in [t_{\min}, t_{\max}]$ menggunakan `plot2d("x(t)", "y(t)", xmin=tmin, xmax=tmax)`. Pengaturan `>square` memastikan rasio skala sumbu-$x$ dan sumbu-$y$ sama (isometrik), sehingga lingkaran tidak tampak lonjong.
3. **Kurva Koordinat Polar ($r = f(\theta)$):** Menggunakan parameter `>polar` pada `plot2d("r(x)", 0, 2*pi, >polar)` untuk memvisualisasikan kurva mawar (*rose curves*), kardioida, maupun spiral Archimedes.
4. **Kurva Implisit ($F(x, y) = 0$) dan Daerah Pertidaksamaan:** Menggunakan parameter `>implicit` untuk menggambar irisan kerucut atau kurva aljabar tertutup, serta `>filled` untuk mengarsir daerah di antara kurva.
5. **Tata Letak Multi-Grafik (`figure`):** Membagi kanvas menjadi kisi baris dan kolom melalui `figure(baris, kolom)` dan `figure(indeks)`.

### 3. Implementasi Kode Grafik 2D EMT
```euler
// 1. Plot beberapa kurva fungsi eksplisit dengan legenda
>plot2d(["sin(x)", "cos(x)", "0.5*x"], -pi, pi, color=[blue, red, green], ...
>  thickness=2, title="Perbandingan Fungsi Trigonometri dan Linier"):

// 2. Kurva parametrik Lissajous dengan aspek isometrik
>plot2d("sin(3*t)", "cos(4*t)", xmin=0, xmax=2*pi, >square, ...
>  color=purple, thickness=2, title="Kurva Lissajous (3:4)"):

// 3. Kurva polar daun empat (r = cos(2*theta))
>plot2d("cos(2*x)", 0, 2*pi, >polar, >square, color=teal, ...
>  thickness=2, title="Kurva Mawar Polar r = cos(2*theta)"):

// 4. Kurva implisit folium Descartes: x^3 + y^3 - 3*x*y = 0
>plot2d("x^3 + y^3 - 3*x*y", -2, 2, -2, 2, >implicit, >square, ...
>  color=maroon, thickness=2, title="Folium Descartes"):
```

### 4. Kesimpulan
Fungsi `plot2d()` pada EMT menyediakan antarmuka tunggal yang fleksibel untuk memvisualisasikan fungsi eksplisit, parametrik, polar, hingga persamaan implisit dengan pengaturan estetika yang presisi untuk keperluan publikasi ilmiah.