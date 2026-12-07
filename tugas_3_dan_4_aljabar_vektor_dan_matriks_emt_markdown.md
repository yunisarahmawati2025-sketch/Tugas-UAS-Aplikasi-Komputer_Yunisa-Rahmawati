# LAPORAN PRAKTIKUM KOMPUTASI MATEMATIKA
## KEGIATAN BELAJAR PEKAN 3–4: KOMPUTASI ALJABAR, VEKTOR, DAN MATRIKS DENGAN EMT

| Identitas | Keterangan |
| :--- | :--- |
| **Nama Mahasiswa** | Yunisa Rahmawati |
| **Nomor Induk Mahasiswa (NIM)** | 25030630098 |
| **Kelas / Program Studi** | Matematika F / S1 Matematika |
| **Fakultas / Universitas** | Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Negeri Yogyakarta |
| **Topik Praktikum** | Operasi Vektor, Aljabar Matriks, Determinan, Invers, Nilai Eigen, dan Sistem Persamaan Linier |

---

### 1. Pendahuluan
Struktur data utama dalam Euler Math Toolbox (EMT) adalah matriks real maupun kompleks dua dimensi (dengan vektor sebagai matriks satu baris atau satu kolom). Pada kegiatan belajar pekan ke-3 dan ke-4 ini, dieksplorasi bahasa matriks EMT beserta integrasinya dengan Maxima untuk menyelesaikan persoalan aljabar linier, meliputi konstruksi matriks, perkalian elemen demi elemen versus perkalian matriks standar, penyelesaian sistem persamaan linier (SPL), dekomposisi matriks, serta perhitungan nilai dan vektor eigen.

### 2. Konsep dan Fungsi Utama Matriks di EMT
1. **Konstruksi Vektor dan Matriks:** Elemen dalam satu baris dipisahkan dengan koma (`,`), sedangkan baris baru dipisahkan dengan titik koma (`;`) di dalam kurung siku `[...]`. Matriks khusus dapat dibangkitkan menggunakan `zeros(m, n)`, `ones(m, n)`, `id(n)` (matriks identitas), dan `diag(v)`.
2. **Perbedaan Operator Perkalian:** Operator `*` melakukan perkalian komponen demi komponen (*Hadamard product*), sedangkan operator titik `.` melakukan perkalian matriks standar $C = AB$ serta hasil kali titik (*dot product*). Transpos matriks dinyatakan dengan tanda petik tunggal `'`.
3. **Penyelesaian Sistem Persamaan Linier ($Ax = b$):** EMT menyediakan operator garis miring terbalik `A\b` (menggunakan eliminasi Gauss dengan *pivoting* parsial atau kuadrat terkecil untuk sistem *overdetermined*), fungsi `lu(A)`, serta fungsi simbolik Maxima `linsolve()`.
4. **Determinan, Invers, dan Nilai Eigen:** Determinan dihitung via `det(A)`, invers matriks via `inv(A)`, rank matriks via `rank(A)`, dan pasangan nilai serta vektor eigen melalui `{l, V} = eigen(A)`.

### 3. Eksplorasi Perintah dan Penyelesaian Studi Kasus
```euler
// Konstruksi matriks, perkalian matriks, determinan, dan invers
>A := [2, 1, -1; -3, -1, 2; -2, 1, 2];
>b := [8; -11; -3];
>det(A)
-1

// Penyelesaian Sistem Persamaan Linier Ax = b
>x := A\b
             2
             3
            -1

// Verifikasi residu A.x - b
>A.x - b
             0
             0
             0

// Nilai eigen dan vektor eigen matriks simetris
>S := [4, 1; 1, 3];
>{lambda, V} := eigen(S);
>real(lambda)
[4.61803398875,  2.38196601125]
```

### 4. Kesimpulan
Bahasa matriks pada EMT dirancang secara ringkas dan ekspresif sehingga operasi aljabar linier tingkat lanjut—seperti penyelesaian SPL berukuran besar, faktorisasi matriks, dan analisis spektral (nilai eigen)—dapat dieksekusi dengan akurasi numerik tinggi maupun verifikasi simbolik eksak.