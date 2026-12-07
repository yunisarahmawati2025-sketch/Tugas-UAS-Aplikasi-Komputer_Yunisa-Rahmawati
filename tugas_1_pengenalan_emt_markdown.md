# LAPORAN PRAKTIKUM KOMPUTASI MATEMATIKA
## KEGIATAN BELAJAR PEKAN 1: PENGENALAN DASAR EULER MATH TOOLBOX (EMT)

| Identitas | Keterangan |
| :--- | :--- |
| **Nama Mahasiswa** | Yunisa Rahmawati |
| **Nomor Induk Mahasiswa (NIM)** | 25030630098 |
| **Kelas / Program Studi** | Matematika F / S1 Matematika |
| **Fakultas / Universitas** | Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Negeri Yogyakarta |
| **Topik Praktikum** | Antarmuka, Sintaksis Dasar, Operasi Aritmetika, dan Variabel dalam EMT |

---

### 1. Pendahuluan
Euler Math Toolbox (EMT) merupakan perangkat lunak komputasi matematika terpadu yang menggabungkan kemampuan perhitungan numerik berkecepatan tinggi dengan manipulasi aljabar simbolik melalui integrasi mesin *Computer Algebra System* (CAS) Maxima. Pada kegiatan belajar pekan pertama ini, praktikum difokuskan pada pengenalan lingkungan kerja notebook EMT, aturan penulisan sintaksis perintah, eksekusi operasi aritmetika dasar, pendefinisian variabel dan fungsi sederhana, serta manajemen format tampilan bilangan.

### 2. Ringkasan Perintah Dasar dan Sintaksis EMT
1. **Baris Perintah dan Komentar:** Setiap baris perintah yang dapat dieksekusi diawali dengan tanda `>` (prompt perintah). Teks biasa di luar prompt berfungsi sebagai narasi dokumentasi, sedangkan komentar di dalam blok kode diawali dengan `//`.
2. **Eksekusi dan Penekanan Keluaran:** Menekan tombol `Enter` menjalankan baris perintah aktif dan menampilkan hasilnya. Mengakhiri suatu perintah dengan tanda titik koma (`;`) akan menyembunyikan keluaran numerik pada layar, sementara tanda titik dua (`:`) menyisipkan hasil grafik langsung ke dalam notebook.
3. **Operator Aritmetika dan Konstanta Baku:** EMT mendukung operasi dasar `+`, `-`, `*`, `/`, serta perpangkatan `^` atau `**`. Konstanta matematis bawaan mencakup `pi` ($\pi \approx 3,14159265$), `E` ($e \approx 2,71828183$), dan satuan imajiner `I` ($i = \sqrt{-1}$).
4. **Penugasan Variabel dan Fungsi:** Variabel didefinisikan menggunakan operator `=` atau `:=`. Fungsi satu atau beberapa peubah dapat didefinisikan secara ringkas menggunakan sintaksis `function f(x) := ekspresi`.

### 3. Contoh Eksekusi Perintah Dasar
```euler
// Operasi aritmetika dan konstanta matematis
>2^10 + sqrt(144) - sin(pi/6)
1035.5

// Pendefinisian variabel dan evaluasi ekspresi
>a := 3.5; b := 4.2;
>c := sqrt(a^2 + b^2)
5.46717477313

// Pendefinisian dan pemanggilan fungsi sederhana
>function f(x) := x^3 - 4*x + 1
>f(2), f(-1.5)
1
3.625

// Pengaturan format tampilan bilangan (pecahan dan presisi panjang)
>frac(0.375 + 1/6)
13/24
>longformat; pi
3.141592653589793
```

### 4. Kesimpulan
Melalui praktikum pekan pertama, mahasiswa telah memahami struktur kerja dokumen notebook pada Euler Math Toolbox (EMT), mampu membedakan evaluasi numerik dan simbolik dasar, serta terampil menerapkan sintaksis operasi matematika dasar dan pengelolaan variabel sebagai fondasi untuk komputasi matematika tingkat lanjut.