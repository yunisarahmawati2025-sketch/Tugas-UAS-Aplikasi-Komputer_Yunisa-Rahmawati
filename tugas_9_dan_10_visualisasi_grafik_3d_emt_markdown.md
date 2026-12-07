# LAPORAN PRAKTIKUM KOMPUTASI MATEMATIKA
## KEGIATAN BELAJAR PEKAN 9–10: VISUALISASI GRAFIK TIGA DIMENSI (3D) DENGAN EMT

| Identitas | Keterangan |
| :--- | :--- |
| **Nama Mahasiswa** | Yunisa Rahmawati |
| **Nomor Induk Mahasiswa (NIM)** | 25030630098 |
| **Kelas / Program Studi** | Matematika F / S1 Matematika |
| **Fakultas / Universitas** | Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Negeri Yogyakarta |
| **Topik Praktikum** | Permukaan Fungsi Dua Peubah, Kurva Ruang 3D, Permukaan Parametrik, dan Peta Kontur |

---

### 1. Pendahuluan
Pemahaman terhadap fungsi multivariat $z = f(x, y)$, permukaan kuadrik, dan lintasan partikel di ruang $\mathbb{R}^3$ memerlukan representasi visual tiga dimensi yang informatif. Pada kegiatan belajar pekan ke-9 dan ke-10 ini, dieksplorasi perintah `plot3d()` pada Euler Math Toolbox (EMT) beserta teknik pencahayaan, pewarnaan berdasarkan ketinggian (`>spectral`), garis kontur (`>level`), kurva ruang (`>wire`), dan permukaan parametrik.

### 2. Teknik Visualisasi Ruang 3D di EMT
1. **Permukaan Fungsi Dua Peubah $z = f(x, y)$:** Digambar menggunakan `plot3d("ekspresi", xmin, xmax, ymin, ymax)` dengan pengaturan resolusi kisi `n` dan sudut pandang kamera `angle`, `height`, serta `zoom`.
2. **Garis Kontur dan Peta Ketinggian (`>level`):** Menambahkan kurva ketinggian konstan $f(x, y) = c$ di atas permukaan 3D atau memproyeksikannya ke bidang datar (`>contour`) untuk menganalisis titik ekstremum dan titik pelana (*saddle point*).
3. **Kurva Ruang 3D $(x(t), y(t), z(t))$:** Memvisualisasikan lintasan satu parameter seperti heliks melingkar dengan `plot3d("x(t)", "y(t)", "z(t)", xmin=t0, xmax=t1, >wire)`.
4. **Permukaan Parametrik $(x(u, v), y(u, v), z(u, v))$:** Digunakan untuk merekonstruksi objek tertutup maupun permukaan kompleks seperti torus (donat), bola, dan pita Möbius.
5. **Integrasi PovRay:** EMT juga mendukung ekspor adegan 3D ke mesin *ray-tracing* PovRay (`povstart()`, `povsurface()`, `povend()`) untuk menghasilkan ilustrasi fotorealistik beresolusi tinggi.

### 3. Implementasi Kode Grafik 3D EMT
```euler
// 1. Permukaan pelana (saddle surface) dengan pewarnaan spektral dan kontur
>plot3d("x^2 - y^2", -2, 2, -2, 2, n=40, >spectral, >level, ...
>  angle=35°, height=25°, title="Permukaan Pelana z = x^2 - y^2"):

// 2. Fungsi gelombang teredam 3D: sin(r)/r
>plot3d("sin(sqrt(x^2+y^2))/sqrt(x^2+y^2+0.001)", -8, 8, -8, 8, ...
>  n=50, >spectral, angle=40°, height=30°, title="Gelombang Sinc 3D"):

// 3. Kurva ruang heliks melingkar
>plot3d("cos(t)", "sin(t)", "0.2*t", xmin=0, xmax=6*pi, >wire, ...
>  thickness=3, color=blue, title="Kurva Ruang Heliks 3D"):

// 4. Permukaan parametrik Torus
>u := linspace(0, 2*pi, 40); v := linspace(0, 2*pi, 30)';
>R := 3; r := 1;
>X := (R + r*cos(v))*cos(u);
>Y := (R + r*cos(v))*sin(u);
>Z := r*sin(v)*ones(size(u));
>plot3d(X, Y, Z, >spectral, >own, title="Permukaan Parametrik Torus"):
```

### 4. Kesimpulan
Melalui perintah `plot3d()` dan parameter visualisasinya pada EMT, berbagai struktur geometris dan analitik dalam ruang tiga dimensi dapat ditampilkan secara interaktif dan jelas, sehingga mempermudah analisis titik kritis fungsi multivariat maupun bentuk topologi permukaan parametrik.