# LAPORAN PRAKTIKUM KOMPUTASI MATEMATIKA
## KEGIATAN BELAJAR PEKAN 11–12: KALKULUS DIFERENSIAL DAN INTEGRAL DENGAN EMT

| Identitas | Keterangan |
| :--- | :--- |
| **Nama Mahasiswa** | Yunisa Rahmawati |
| **Nomor Induk Mahasiswa (NIM)** | 25030630098 |
| **Kelas / Program Studi** | Matematika F / S1 Matematika |
| **Fakultas / Universitas** | Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Negeri Yogyakarta |
| **Topik Praktikum** | Limit, Diferensiasi Numerik & Simbolik, Deret Taylor, Integrasi Kuadratur, dan Persamaan Diferensial Biasa |

---

### 1. Pendahuluan
Pada kegiatan belajar pekan ke-11 dan ke-12, praktikum mendalami penerapan Euler Math Toolbox (EMT) untuk analisis kalkulus tingkat lanjut, baik secara analitik melalui Maxima maupun secara numerik menggunakan algoritma pendekatan presisi tinggi. Pembahasan mencakup perhitungan limit, turunan fungsi komposisi, ekspansi deret Taylor/Maclaurin, penghampiran integral tentu (aturan trapesium, Simpson, dan kuadratur Gauss), perhitungan luas daerah serta volume benda putar, hingga penyelesaian persamaan diferensial biasa (PDB).

### 2. Metode Komputasi Kalkulus di EMT
1. **Limit dan Kekontinuan:** Perintah simbolik `&limit(f(x), x, a)` menghitung nilai limit dua sisi maupun limit sepihak (`plus` atau `minus`), termasuk bentuk tak tentu $\frac{0}{0}$ dan $\frac{\infty}{\infty}$.
2. **Diferensiasi dan Deret Taylor:** Turunan numerik dievaluasi melalui `dif(f, x)` atau `dif2(f, x)` (turunan kedua), sedangkan ekspansi polinomial Taylor orde-$n$ di sekitar titik $x_0$ dihitung dengan `&taylor(f(x), x, x0, n)`.
3. **Integrasi Numerik dan Simbolik:**
   * Integrasi analitik: `&integrate(f(x), x, a, b)`.
   * Integrasi numerik adaptif: `integrate("f(x)", a, b)` serta kuadratur Gauss `gauss("f(x)", a, b)` dan metode Simpson `simpson("f(x)", a, b)`.
   * Integral lipat dua pada daerah persegi panjang $[a, b] \times [c, d]$: `integrate2("f(x, y)", a, b, c, d)`.
4. **Persamaan Diferensial Biasa (PDB):** Penyelesaian simbolik PDB dilakukan dengan `&ode2()` disertai syarat awal `&ic1()` atau `&ic2()`, sedangkan solusi numerik masalah nilai awal (MNA) dihitung menggunakan metode Runge-Kutta `ode("f(x, y)", x_vec, y0)`.

### 3. Eksplorasi Perintah Kalkulus dan Keluaran
```euler
// 1. Limit bentuk tak tentu dan ekspansi deret Taylor
>&limit((sin(x) - x)/x^3, x, 0)
                                       1
                                     - -
                                       6

>&taylor(exp(x)*cos(x), x, 0, 5)
                                  3    4    5
                                 x    x    x
                         1 + x - -- - -- - --
                                 3    6    30

// 2. Perbandingan integrasi simbolik dan kuadratur numerik Gauss
>&integrate(exp(-x^2), x, 0, 1)
                                sqrt(pi) erf(1)
                                ---------------
                                       2

>gauss("exp(-x^2)", 0, 1), integrate("exp(-x^2)", 0, 1)
0.746824132812
0.746824132812

// 3. Integral lipat dua fungsi f(x, y) = x*y^2 pada [0, 2] x [1, 3]
>integrate2("x*y^2", 0, 2, 1, 3)
17.3333333333

// 4. Solusi numerik PDB y' = -2*x*y dengan y(0) = 1 pada selang [0, 2]
>t := linspace(0, 2, 200);
>y := ode("-2*x*y", t, 1);
>y[$] // Nilai hampiran y(2) dibandingkan eksak exp(-4)
0.0183156388887
>exp(-4)
0.0183156388887
```

### 4. Kesimpulan
Kombinasi algoritma numerik adaptif (kuadratur Gauss dan metode Runge-Kutta) dengan manipulasi simbolik Maxima menjadikan EMT perangkat yang sangat andal untuk memverifikasi teorema kalkulus diferensial, kalkulus integral, deret tak hingga, dan persamaan diferensial dengan ketelitian hingga 12–15 angka signifikan.