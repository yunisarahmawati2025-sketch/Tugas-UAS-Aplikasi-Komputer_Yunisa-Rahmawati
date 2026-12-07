# LAPORAN PRAKTIKUM KOMPUTASI MATEMATIKA
## KEGIATAN BELAJAR PEKAN 2: KOMPUTASI ALJABAR DAN KALKULUS DASAR DENGAN EMT

| Identitas | Keterangan |
| :--- | :--- |
| **Nama Mahasiswa** | Yunisa Rahmawati |
| **Nomor Induk Mahasiswa (NIM)** | 25030630098 |
| **Kelas / Program Studi** | Matematika F / S1 Matematika |
| **Fakultas / Universitas** | Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Negeri Yogyakarta |
| **Topik Praktikum** | Ekspresi Simbolik Maxima, Penyelesaian Persamaan, Turunan, dan Integral Dasar |

---

### 1. Pendahuluan
Salah satu keunggulan utama Euler Math Toolbox (EMT) adalah kemampuannya menjembatani komputasi numerik dengan manipulasi simbolik melalui perangkat lunak Maxima yang tertanam langsung di dalam antarmuka EMT. Pada pekan kedua ini, dibahas penggunaan awalan simbolik `&` dan `&=`, penyederhanaan serta pemfaktoran ekspresi aljabar, penyelesaian persamaan polinomial maupun sistem persamaan, serta perhitungan limit, turunan, dan integral simbolik maupun numerik.

### 2. Materi Inti dan Perintah Kunci EMT
1. **Mode Simbolik (`&` dan `&=`):** Menambahkan tanda `&` di awal baris perintah memerintahkan EMT untuk meneruskan ekspresi ke mesin simbolik Maxima. Penugasan ekspresi simbolik ke dalam variabel dilakukan melalui operator `&=`.
2. **Manipulasi Aljabar:** Fungsi `expand()` digunakan untuk menjabarkan perkalian polinomial, `factor()` untuk memfaktorkan suku banyak, dan `ratsimp()` untuk menyederhanakan pecahan rasional.
3. **Penyelesaian Persamaan:** Fungsi `solve()` mencari akar-akar eksak secara simbolik, sedangkan `bisect()`, `secant()`, dan `newton()` digunakan untuk pendekatan akar numerik pada persamaan transenden.
4. **Kalkulus Dasar Simbolik:** Fungsi `limit()`, `diff()`, dan `integrate()` masing-masing digunakan untuk menghitung nilai limit, turunan pertama maupun tingkat tinggi, serta integral tak tentu dan integral tentu.

### 3. Implementasi Perintah dan Keluaran
```euler
// Penjabaran dan pemfaktoran aljabar simbolik
>&expand((x + 2)^3 - (x - 1)^2)
                              3      2
                             x  + 5 x  + 14 x + 7

>&factor(x^3 - 6*x^2 + 11*x - 6)
                           (x - 3) (x - 2) (x - 1)

// Penyelesaian persamaan kuadrat dan sistem persamaan linier
>&solve(2*x^2 - 5*x - 3 = 0, x)
                                     1
                               [x = - -, x = 3]
                                     2

>&solve([2*x + 3*y = 12, x - y = 1], [x, y])
                               [[x = 3, y = 2]]

// Turunan dan integral simbolik
>f &= x^4 * exp(-2*x);
>&diff(f, x)
                            3  - 2 x      4  - 2 x
                         4 x  e      - 2 x  e

>&integrate(sin(x)^2, x, 0, pi)
                                      pi
                                      --
                                      2
```

### 4. Kesimpulan
Integrasi Maxima pada EMT memungkinkan penyelesaian permasalahan aljabar dan kalkulus secara eksak (simbolik) tanpa kehilangan ketelitian analitik, sekaligus memberikan fleksibilitas untuk langsung mengevaluasi hasil simbolik tersebut ke dalam bentuk numerik.