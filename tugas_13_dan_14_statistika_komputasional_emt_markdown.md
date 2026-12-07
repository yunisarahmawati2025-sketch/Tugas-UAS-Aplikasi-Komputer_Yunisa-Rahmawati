# LAPORAN PRAKTIKUM KOMPUTASI MATEMATIKA
## KEGIATAN BELAJAR PEKAN 13–14: EULER MATH TOOLBOX (EMT) UNTUK STATISTIKA

| Identitas | Keterangan |
| :--- | :--- |
| **Nama Mahasiswa** | Yunisa Rahmawati |
| **Nomor Induk Mahasiswa (NIM)** | 25030630098 |
| **Kelas / Program Studi** | Matematika F / S1 Matematika |
| **Fakultas / Universitas** | Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Negeri Yogyakarta |
| **Topik Praktikum** | Analisis Data, Distribusi Probabilitas, Regresi, Simulasi Monte Carlo, dan Uji Hipotesis dengan EMT |

---

### BAB I. PENDAHULUAN DAN RUANG LINGKUP STATISTIKA DI EMT
Euler Math Toolbox (EMT) merupakan perangkat lunak komputasi numerik, simbolik (melalui integrasi Maxima), dan visualisasi grafik yang dilengkapi pustaka statistika terpadu. Pada kegiatan belajar pekan ke-13 dan ke-14 ini, pembahasan difokuskan pada pemanfaatan EMT untuk mengolah data kuantitatif dan kategorik, melakukan simulasi stokastik, membangun berbagai jenis diagram statistika, hingga melaksanakan pengujian hipotesis parametrik maupun non-parametrik.

Secara sistematis, sembilan kompetensi utama statistika yang dieksplorasi dan dipraktikkan dalam laporan ini meliputi:
1. Menyimpan data dalam bentuk matriks dan tabel untuk analisis lanjutan;
2. Menghasilkan data acak (simulasi) menggunakan fungsi distribusi peluang tertentu;
3. Membaca serta menulis berkas data dari berbagai format seperti teks biasa (`.dat`), tabulasi (`.tab`), maupun *Comma-Separated Values* (`.csv`);
4. Mengambil dan memparsing data langsung dari halaman web melalui protokol HTTP;
5. Menghitung ukuran pemusatan, penyebaran, dan distribusi frekuensi data berkelompok;
6. Menggambar grafik statistika (*boxplot*, diagram batang, lingkaran, bintang, impuls, histogram, PDF/CDF, *scatter plot*, garis, dan kurva regresi);
7. Mengelola struktur tabel *frame* data dengan token kategorik maupun nilai hilang (`NAN`);
8. Melakukan berbagai perhitungan uji statistika (uji *chi-square*, uji-$t$, ANOVA, uji median, uji peringkat, uji tanda, dan uji Wilcoxon); serta
9. Mengekspor variabel dan hasil analisis statistika ke dalam berkas eksternal.

---

### BAB II. TERJEMAHAN NOTEBOOK DAN EKSEKUSI PERINTAH `EMT4Statistika`

#### 2.1 Statistika Deskriptif dan Distribusi Data Berkelompok
Seluruh fungsi distribusi kumulatif (*Cumulative Distribution Function* / CDF) dalam Euler berakhiran `...dis`, seperti `normaldis(x, m, d)` yang didefinisikan secara analitik melalui integral:

$$\text{normaldis}(x, m, d) = \int_{-\infty}^{x} \frac{1}{d\sqrt{2\pi}} \exp\left(-\frac{1}{2}\left(\frac{t - m}{d}\right)^2\right) dt$$

```euler
>M=[1000,1004,998,997,1002,1001,998,1004,998,997]; ...
>median(M), mean(M), dev(M),
>aspect(1.75); boxplot(M):
>print((1-normaldis(1005,mean(M),dev(M)))*100,2,unit=" %")
999
999.9
2.72641400622
      3.07 %
```

**Penjelasan Hasil:** Dari 10 data pengukuran pada vektor $M$, diperoleh $\text{median} = 999$, rata-rata sampel $\bar{x} = 999{,}9$, dan simpangan baku sampel $s = 2{,}7264$ (menggunakan pembagi $n - 1$). Dengan memodelkan data sebagai distribusi normal $\mathcal{N}(999{,}9;\, 2{,}7264^2)$, peluang $P(X > 1005) = 1 - \text{normaldis}(1005, 999{,}9, 2{,}7264)$ menghasilkan nilai $0{,}0307$ atau $3{,}07\%$.

Untuk data berkelompok dengan batas kelas $r = 155{,}5 : 4 : 187{,}5$ dan frekuensi $v = [22, 71, 136, 169, 139, 71, 32, 8]$, titik tengah dihitung dengan `fold(r, [0.5, 0.5])` serta rata-rata dan simpangan baku dengan `meandev(M, v)`.

```euler
>r=155.5:4:187.5; v=[22,71,136,169,139,71,32,8];
>plot2d(r,v,a=150,b=200,c=0,d=190,bar=1,style="\/"):
>T:=r[1:8]' | r[2:9]' | v'; writetable(T,labc=["BB","BA","Frek"])
>M=fold(r,[0.5,0.5])
>{m,d}=meandev(M,v); m, d,
>plot2d("qnormal(x,m,d)*sum(v)*4", xmin=min(r),xmax=max(r),thickness=3,add=1):
          BB        BA      Frek
     155.5     159.5        22
     159.5     163.5        71
     163.5     167.5       136
     167.5     171.5       169
     171.5     175.5       139
     175.5     179.5        71
     179.5     183.5        32
     183.5     187.5         8
[157.5,  161.5,  165.5,  169.5,  173.5,  177.5,  181.5,  185.5]
169.901234568
5.98912964449
```

#### 2.2 Pengolahan Tabel (*Data Frame*) dan Token Kategorik
Berkas `table.dat` memuat 25 baris dan 7 kolom data survei dengan tanda titik `.` yang otomatis dikonversi menjadi `NAN` oleh `readtable()`. Fungsi `tablecol()` mengekstrak kolom tertentu sambil mengabaikan baris `NAN`, sedangkan `getstatistics()` menyusun tabel kontingensi frekuensi.

```euler
>mf:=["m","f"]; yn:=["y","n"]; ev:=strtokens("g vg m b vb");
>{MT,hd}=readtable("table.dat",tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);
>ctok=[2,4,5,7]; {MT,hd,tok}=readtable("table.dat",ctok=ctok);
>mean(tablecol(MT,6))
>MT24=tablecol(MT,[2,4]); {xu1,xu2,count}=getstatistics(MT24[1],MT24[2]);
>writetable(count,labr=tok[xu1],labc=tok[xu2])
2.175
                   n         y
         m         7         5
         f         1        12
```

#### 2.3 Distribusi Peluang Kontinu dan Diskrit
```euler
>normaldis(5,1,1.5)-normaldis(2,1,1.5)
>gauss("qnormal(x,1,1.5)",2,5)
>invbindis(0.95,1000,0.5), invnormaldis(0.95,500,0.5*sqrt(1000))
>chidis(1.5,2), integrate("qchidis(x,2)",0,1.5)
>bindis(410,1000,0.4), clopperpearson(410,1000)
>2*hypergeomsum(1,5,13,26)
0.248662156979
0.248662156979
525.516721219
526.007419394
0.527633447259
0.527633447259
0.751401349654
[0.37932,  0.441212]
0.321739130435
```

#### 2.4 Visualisasi Data Statistika (*Plotting Data*)
```euler
>BW := [1990,662,319,239,79,8,17; 1994,672,294,252,47,49,30; ...
>       1998,669,245,298,43,47,36; 2002,603,248,251,47,55,2; ...
>       2005,614,226,222,61,51,54; 2009,622,239,146,93,68,76; ...
>       2013,631,311,193,0,63,64];
>P:=["CDU/CSU","SPD","FDP","Gr","Li"];
>BT:=BW[,3:7]; BT:=BT/sum(BT); YT:=BW[,1]';
>BT1:=(BT.[1;1;0;0;0])''*100
[84.29,  81.25,  81.1659,  82.7529,  72.9642,  61.8971,  79.8732]
```

#### 2.5 Regresi Linier, Regresi Terbobot, dan Korelasi
```euler
>x=1:10; y=[2,3,1,5,6,3,7,8,9,8];
>p=polyfit(x,y,1)
>w &= "exp(-(x-10)^2/10)"; pw=polyfit(x,y,1,w=w(x))
>{MS,hd}:=readtable("table1.dat",tok2:=["m","f"]);
>cs:=MS[,4:5]'; ps:=polyfit(cs[1],cs[2],1)
>da:=mean(cs[2]-cs[1])
>correl(cs[1],cs[2]), rankcorrel(cs[1],cs[2])
[0.733333,  0.812121]
[4.71566,  0.38319]
[17.3789,  0.740964]
3.65
0.7588307236
0.758925292358
```

#### 2.6 Pembuatan Fungsi Baru (Kemencengan) dan Simulasi Monte Carlo
Koefisien kemencengan momen (*skewness*) didefinisikan melalui rumus:

$$\text{sk}(x) = \frac{\sqrt{n} \sum_{i=1}^{n} (x_i - m)^3}{\left(\sum_{i=1}^{n} (x_i - m)^2\right)^{3/2}}$$

```euler
>function skew (x:vector) ...
$m=mean(x);
$return sqrt(cols(x))*sum((x-m)^3)/(sum((x-m)^2))^(3/2);
$endfunction
>function skew1 (x) := 3*(mean(x)-median(x))/dev(x)
>cw=countways(3:18,3,6)
>longformat; 1/sqrt(10)
>M=normal(10000,10); dev(mean(M)'), dev(median(M)')
[1,  3,  6,  10,  15,  21,  25,  27,  27,  25,  21,  15,  10,  6,  3,  1]
0.316227766017
0.312808356044
0.365189017877
```

#### 2.7 Pengujian Hipotesis Statistika dan Pembangkit Bilangan Acak

| Jenis Uji Statistika | Perintah EMT | *p-value* | Keputusan Statistik ($\alpha = 0{,}05$) |
| :--- | :--- | :---: | :--- |
| Uji Kesesuaian Chi-Square (600 lemparan dadu) | `chitest([90,103,114,101,103,89], dup(100,6)')` | $0{,}4988$ | $p \ge 0{,}05$: $H_0$ diterima (dadu konsisten seragam) |
| Uji-$t$ Satu Sampel ($\mu_0 = 200$) | `ttest(mean(s), dev(s), 100, 200)` | $0{,}2266$ | $p \ge 0{,}05$: $H_0$ diterima (rata-rata tidak berbeda dari 200) |
| Uji-$t$ Dua Sampel (tanpa bias vs bias $+2$) | `tcomparedata(normal(1,10), normal(1,10)+2)` | $6{,}06 \times 10^{-6}$ | $p < 0{,}05$: $H_0$ ditolak (perbedaan rata-rata signifikan) |
| Uji Kesesuaian Binomial | `chitest(t1, b1)` | $0{,}2162$ | $p \ge 0{,}05$: $H_0$ diterima (mengikuti $\text{Binomial}(20; 1/6)$) |
| Uji Independensi Tabel Kontingensi | `tabletest(A); contingency(A)` | $0{,}9907$ ($C=0{,}043$) | $p \ge 0{,}05$: $H_0$ diterima (variabel saling bebas) |
| Analisis Varians Satu Arah (ANOVA) | `varanalysis(x1, x2, x3)` | $0{,}0138$ | $p < 0{,}05$: $H_0$ ditolak (minimal satu rata-rata berbeda) |
| Uji Median & Uji Peringkat | `mediantest(a,b) / ranktest(a,b)` | $0{,}0242 / 0{,}0020$ | $p < 0{,}05$: $H_0$ ditolak (distribusi berbeda signifikan) |
| Uji Tanda vs Uji Wilcoxon | `signtest(a,b) / wilcoxon(a,b)` | $0{,}0547 / 0{,}0297$ | Uji Wilcoxon lebih tajam ($p < 0{,}05$) |

#### 2.8 Pengantar EMT bagi Pengguna R serta Input/Output Berkas dan Web
```euler
>M=readmatrix("excel-data.csv",>comma);
>M[1:4]
>writevar(pi,"mypi");
          0      1000      1000
          1    1051.3    1072.5
          2    1105.2    1150.3
          3    1161.8    1233.7
mypi = 3.141592653589793;
```

---

### BAB III. URAIAN MATERI TEORI STATISTIKA

#### 3.1 Ukuran Pemusatan, Penyebaran, dan Kuartil Sampel
Diberikan sampel acak $x_1, x_2, \dots, x_n$ berukuran $n$. Rata-rata sampel ($\bar{x}$) dan simpangan baku sampel ($s$) didefinisikan sebagai:

$$\bar{x} = \frac{1}{n} \sum_{i=1}^{n} x_i \qquad \text{dan} \qquad s = \sqrt{\frac{1}{n - 1} \sum_{i=1}^{n} (x_i - \bar{x})^2}$$

#### 3.2 Distribusi Peluang Normal dan Teorema Limit Pusat
Peubah acak kontinu $X \sim \mathcal{N}(\mu, \sigma^2)$ memiliki fungsi kepadatan peluang:

$$f(x) = \frac{1}{\sigma\sqrt{2\pi}} \exp\left(-\frac{(x - \mu)^2}{2\sigma^2}\right), \quad -\infty < x < \infty$$

Menurut Teorema Limit Pusat, untuk $n$ cukup besar, sebaran $Z = \frac{\bar{x} - \mu}{\sigma/\sqrt{n}}$ menghampiri distribusi normal baku $\mathcal{N}(0, 1)$ dengan galat baku $\text{SE}(\bar{x}) = \sigma/\sqrt{n}$.

#### 3.3 Analisis Korelasi Pearson dan Regresi Linier Sederhana
Koefisien korelasi momen-produk Pearson ($r \in [-1, 1]$) dan model regresi linier sederhana $\hat{y} = b_0 + b_1 x$ dirumuskan sebagai:

$$r = \frac{\sum (x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\sum (x_i - \bar{x})^2 \sum (y_i - \bar{y})^2}}, \qquad b_1 = r \frac{s_y}{s_x}, \qquad b_0 = \bar{y} - b_1 \bar{x}$$

#### 3.4 Uji Hipotesis Dua Sampel Independen (Uji-$t$) dan Uji Independensi Chi-Square
Statistik uji-$t$ dua sampel homogen dan statistik uji independensi Chi-Square Pearson pada tabel kontingensi $r \times c$:

$$t = \frac{\bar{x}_1 - \bar{x}_2}{s_p \sqrt{\frac{1}{n_1} + \frac{1}{n_2}}}, \quad s_p^2 = \frac{(n_1 - 1)s_1^2 + (n_2 - 1)s_2^2}{n_1 + n_2 - 2}$$

$$\chi^2 = \sum_{i=1}^{r} \sum_{j=1}^{c} \frac{(O_{ij} - E_{ij})^2}{E_{ij}}, \quad E_{ij} = \frac{\text{Total Baris } i \times \text{Total Kolom } j}{N}, \quad \text{df} = (r - 1)(c - 1)$$

---

### BAB IV. PENYELESAIAN STUDI KASUS STATISTIKA MENGGUNAKAN EMT

#### 4.1 Studi Kasus 1: Analisis Skor Akademik Siswa (Dataset `sample.csv`)
```euler
// Membaca dataset sample.csv
>{D,hd}=readtable("sample.csv",>clabs);
>fem=D[,1]'; rd=D[,2]'; wr=D[,3]'; mt=D[,4]'; hon=D[,5]';

// (a) Statistika deskriptif skor matematika, membaca, dan menulis
>mean(mt), dev(mt), median(mt), min(mt), max(mt)
>mean(rd), dev(rd), mean(wr), dev(wr)

// (b) Korelasi dan regresi linier skor menulis (X) terhadap matematika (Y)
>r_wm=correl(wr,mt), p_reg=polyfit(wr,mt,1)

// (c) Uji-t dua sampel independen skor matematika berdasarkan jenis kelamin
>mt_m=mt[nonzeros(fem==0)]; mt_f=mt[nonzeros(fem==1)];
>mean(mt_m), dev(mt_m), mean(mt_f), dev(mt_f)
>tcomparedata(mt_m,mt_f)

// (d) Tabel kontingensi dan uji Chi-Square (female vs hon)
>{u1,u2,ct}=getstatistics(fem,hon);
>writetable(ct,labr=["Laki-laki","Perempuan"],labc=["Reguler","Kehormatan"])
>tabletest(ct)
52.645
9.36844814273
52
33
75
52.23
10.2529368262
52.775
9.47858602139
0.617449264485
[20.439434,  0.609862]
52.945055
9.654423
52.394495
9.159044
0.679858
               Reguler  Kehormatan
   Laki-laki        73          18
   Perempuan        74          35
0.048853
```

**Penjelasan Hasil Studi Kasus 1:**
1. **Statistika Deskriptif:** Dari $n = 200$ siswa, rata-rata skor matematika adalah $52{,}645$ ($s = 9{,}3684$, $\text{median} = 52$, $\min = 33$, $\max = 75$). Rata-rata skor membaca sebesar $52{,}23$ ($s = 10{,}2529$) dan skor menulis sebesar $52{,}775$ ($s = 9{,}4786$).
2. **Korelasi dan Regresi Linier:** Koefisien korelasi Pearson antara skor menulis dan matematika adalah $r = 0{,}6174$ dengan persamaan regresi $\hat{y} = 20{,}4394 + 0{,}6099x$.
3. **Uji-$t$ Dua Sampel Independen:** Rata-rata skor matematika siswa laki-laki ($n_1 = 91$) adalah $52{,}9451$ ($s_1 = 9{,}6544$) dan siswa perempuan ($n_2 = 109$) adalah $52{,}3945$ ($s_2 = 9{,}1590$). Nilai *p-value* $= 0{,}6799 > 0{,}05$ menunjukkan tidak ada perbedaan rata-rata skor matematika yang signifikan antara siswa laki-laki dan perempuan.
4. **Uji Independensi Chi-Square:** Diperoleh *p-value* $= 0{,}0489 < 0{,}05$, sehingga $H_0$ ditolak; terdapat asosiasi yang signifikan antara jenis kelamin dan proporsi keikutsertaan kelas kehormatan pada sampel ini.

#### 4.2 Studi Kasus 2: Analisis Deret Waktu dan Regresi Harga Saham (Dataset `GOOG.csv`)
```euler
// Membaca data saham GOOG.csv (53 baris data valid)
>{G,hdg}=readtable("GOOG.csv",>clabs);
>open_p=G[1:53,2]'; close_p=G[1:53,5]';
>mean(close_p), dev(close_p), min(close_p), max(close_p)
>correl(open_p,close_p), polyfit(open_p,close_p,1)
>plot2d(1:53,close_p,xl="Pekan ke-t",yl="Harga Close (USD)",color=blue):
1414.678302
132.739398
1072.32
1644.41
0.950022
[106.391254,  0.932421]
```

**Penjelasan Hasil Studi Kasus 2:** Selama 53 pekan pengamatan, harga penutupan saham GOOG memiliki rata-rata $\$1.414{,}68$ ($s = \$132{,}74$, terendah $\$1.072{,}32$, tertinggi $\$1.644{,}41$). Korelasi antara harga pembukaan dan penutupan mingguan adalah $r = 0{,}9500$ dengan persamaan regresi $\text{Close} = 106{,}3913 + 0{,}9324 \cdot \text{Open}$.

---

### BAB V. KESIMPULAN
Berdasarkan rangkaian praktikum dan analisis data yang telah dilaksanakan menggunakan Euler Math Toolbox (EMT), dapat disimpulkan bahwa EMT mampu menangani seluruh alur kerja statistika komputasional secara terpadu, mulai dari manajemen matriks dan tabel *frame* data bertoken, perhitungan parameter deskriptif data tunggal maupun berkelompok, evaluasi fungsi kepadatan dan distribusi kumulatif berbagai sebaran peluang, simulasi Monte Carlo, pembuatan beragam grafik statistika 2D/3D, hingga pelaksanaan uji hipotesis parametrik dan non-parametrik. Validasi numerik pada dataset empiris (`sample.csv` dan `GOOG.csv`) menunjukkan konsistensi penuh antara formulasi teori statistika dengan keluaran komputasi EMT.

### DAFTAR PUSTAKA
1. Grothmann, R. (2023). *Euler Math Toolbox (EMT) Tutorials: Statistics and Introduction for Users of the R Project*. Katholische Universität Eichstätt-Ingolstadt. https://www.euler-math-toolbox.de/
2. Hogg, R. V., McKean, J. W., & Craig, A. T. (2019). *Introduction to Mathematical Statistics* (8th ed.). Pearson Education.
3. Walpole, R. E., Myers, R. H., Myers, S. L., & Ye, K. (2012). *Probability & Statistics for Engineers & Scientists* (9th ed.). Prentice Hall.