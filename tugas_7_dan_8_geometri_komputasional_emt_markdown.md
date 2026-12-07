# LAPORAN PRAKTIKUM KOMPUTASI MATEMATIKA
## KEGIATAN BELAJAR PEKAN 7–8: GEOMETRI KOMPUTASIONAL DENGAN EMT

| Identitas | Keterangan |
| :--- | :--- |
| **Nama Mahasiswa** | Yunisa Rahmawati |
| **Nomor Induk Mahasiswa (NIM)** | 25030630098 |
| **Kelas / Program Studi** | Matematika F / S1 Matematika |
| **Fakultas / Universitas** | Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Negeri Yogyakarta |
| **Topik Praktikum** | Konstruksi Geometri Euklides, Segitiga, Lingkaran, Irisan Kerucut, dan Geometri Simbolik |

---

### 1. Pendahuluan
Euler Math Toolbox (EMT) dilengkapi pustaka khusus geometri (`load geometry`) yang memungkinkan pengguna mendefinisikan titik, garis, segmen, sudut, lingkaran, serta irisan kerucut secara analitik maupun simbolik. Pada pekan ke-7 dan ke-8 ini, praktikum mencakup konstruksi geometri klasik pada bidang Euklides, pembuktian sifat-sifat titik istimewa segitiga, transformasi geometri, hingga penerapan teorema geometri dengan bantuan Maxima.

### 2. Fungsi Utama Pustaka `geometry` di EMT
1. **Inisialisasi dan Kanvas Geometri:** Pustaka dimuat menggunakan perintah `load geometry`, sedangkan bidang gambar diatur melalui `setPlotRange(xmin, xmax, ymin, ymax)`.
2. **Objek Dasar Geometri:**
   * Titik didefinisikan sebagai vektor koordinat `A = [x, y]` dan digambar dengan `plotPoint(A, "A")`.
   * Garis melalui dua titik `A` dan `B` dibentuk via `g = lineThrough(A, B)` dan digambar via `plotLine(g)`.
   * Segmen garis digambar menggunakan `plotSegment(A, B)`.
   * Lingkaran dengan pusat `C` dan jari-jari `r` dibentuk melalui `c = circleWithCenter(C, r)` atau melalui tiga titik `circleThrough(A, B, C)`, lalu digambar dengan `plotCircle(c)`.
3. **Konstruksi Geometris dan Pengukuran:**
   * Titik potong dua garis atau lingkaran dihitung menggunakan `lineIntersection(g1, g2)` dan `circleIntersection(c1, c2)`.
   * Garis tegak lurus dan garis sejajar dibuat via `perpendicular(P, g)` dan `parallel(P, g)`.
   * Jarak dua titik dihitung dengan `distance(A, B)`, luas poligon dengan `polygonArea(...)`, dan besar sudut melalui `computeAngle(A, B, C)`.

### 3. Konstruksi Titik Istimewa Segitiga dan Lingkaran Luar
```euler
>load geometry;
>setPlotRange(-1, 6, -1, 5);

// Definisi tiga titik sudut segitiga ABC
>A := [0, 0]; B := [5, 0]; C := [1.5, 4];
>plotSegment(A, B); plotSegment(B, C); plotSegment(C, A);
>plotPoint(A, "A"); plotPoint(B, "B"); plotPoint(C, "C");

// Konstruksi garis tinggi dan titik tinggi (orthocenter H)
>ha := perpendicular(A, lineThrough(B, C));
>hb := perpendicular(B, lineThrough(A, C));
>H := lineIntersection(ha, hb);
>plotLine(ha, color=gray, style="--");
>plotLine(hb, color=gray, style="--");
>plotPoint(H, "H");

// Konstruksi lingkaran luar (circumcircle) dan titik pusatnya (O)
>c_out := circleThrough(A, B, C);
>O := getCircleCenter(c_out);
>plotCircle(c_out, color=blue, thickness=2);
>plotPoint(O, "O"):

// Evaluasi jarak dan luas segitiga
>distance(A, B), polygonArea([A; B; C])
5
10
```

### 4. Kesimpulan
Pustaka `geometry` pada EMT memadukan ketelitian aljabar koordinat dengan visualisasi geometris yang jernih, sehingga mempermudah eksplorasi konstruksi Euklides, titik-titik istimewa segitiga (titik berat, titik tinggi, titik pusat lingkaran luar dan dalam), serta verifikasi teorema geometri secara komputasional.