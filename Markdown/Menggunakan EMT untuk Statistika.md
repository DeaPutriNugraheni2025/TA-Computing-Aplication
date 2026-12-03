# EMT untuk Statistika
Pada notebook ini, kita memperlihatkan plot, uji, dan distribusi
statistika utama di Euler.


Nama   : Dea Putri Nugraheni


NIM    : 25030630019


Kelas  : Matematika E


# Daftar Isi

1. Statistika Deskriptif


     1.1 Contoh Soal dan Pembahasan


2. Tabel


     2.1 Contoh Soal dan Pembahasan


3. Distribusi


     3.1 Contoh Soal dan Pembahasan


4. Distribusi Diskret


     4.1 Contoh Soal dan Pembahasan


5. Visualisasi Data


     5.1 Contoh Soal dan Pembahasan


6. Regresi dan Korelasi


     6.1 Contoh Soal dan Pembahasan


7. Membuat Fungsi Baru


     7.1 Contoh Soal dan Pembahasan


8. Simulasi Monte Carlo


     8.1 Contoh Soal dan Pembahasan


9. Uji Statistika


     9.1 Contoh Soal dan Pembahasan


10. Uji Statistika Lainnya


     10.1 Contoh Soal dan Pembahasan


11. Bilangan Acak


     11.1 Contoh Soal dan Pembahasan


12. Pengantar untuk Pengguna R


     12.1 Contoh Soal dan Pembahasan


13. Sintaks Dasar


     13.1 Contoh Soal dan Pembahasan


14. Pengindeksan


     14.1 Contoh Soal dan Pembahasan


15. Tipe Data


     15.1 Contoh Soal dan Pembahasan


16. Faktor dan Tabel


     16.1 Contoh Soal dan Pembahasan


17. Larik (Array)


     17.1 Contoh Soal dan Pembahasan


18. List


     18.1 Contoh Soal dan Pembahasan


19. Input dan Output File (Membaca dan Menulis Data)


     19.1 Contoh Soal dan Pembahasan


20. File CSV


     20.1 Contoh Soal dan Pembahasan


21. Menggunakan Tabel


     21.1 Contoh Soal dan Pembahasan


22. Menganalisis Satu Baris Data


     22.1 Contoh Soal dan Pembahasan


23. Membaca dari Web


     23.1 Contoh Soal dan Pembahasan


24. Input dan Output Variabel


     24.1 Contoh Soal dan Pembahasan


25. Analisis Data Statistika Tambahan


     25.1 Statistika Deskriptif Nilai Matematika


     25.2 Selang Kepercayaan untuk Rata-rata


     25.3 Uji-t Dua Sampel Bebas


     25.4 Regresi Linear dan Korelasi


     25.5 Uji Khi-Kuadrat untuk Independensi


     25.6 Distribusi Normal sebagai Model Data


     25.7 Kesimpulan


     25.8 Contoh Soal dan Pembahasan Tambahan


# 1. Statistika Deskriptif

Kita mulai dengan beberapa statistika deskriptif. Ini bukan pengantar
statistika, sehingga Anda mungkin memerlukan sedikit latar belakang
untuk memahami rinciannya.


Misalkan terdapat hasil pengukuran berikut. Kita ingin menghitung
nilai rata-rata dan simpangan baku hasil pengukuran tersebut.


\>M=[1000,1004,998,997,1002,1001,998,1004,998,997]; ...  
\>   median(M), mean(M), dev(M),


    999
    999.9
    2.72641400622

Kita dapat menggambar diagram kotak-garis (box-and-whiskers plot)
untuk data tersebut. Pada kasus ini tidak terdapat pencilan (outlier).


\>aspect(1.75); boxplot(M):


![images/Aplikom7_sesuai_file-001.png](images/Aplikom7_sesuai_file-001.png)

Kita hitung peluang bahwa suatu nilai lebih besar dari 1005, dengan
mengasumsikan nilai- nilai hasil pengukuran berdistribusi normal.


Semua fungsi distribusi di Euler berakhiran ...dis dan menghitung
fungsi distribusi kumulatif (CDF).


$$\text{normaldis(x,m,d)}=\int_{-\infty}^x \frac{1}{d\sqrt{2\pi}}e^{-\frac{1}{2}(\frac{t-m}{d})^2}\ dt.$$Kita cetak hasilnya dalam persen dengan ketelitian 2 angka desimal
menggunakan fungsi print.


\>print((1-normaldis(1005,mean(M),dev(M)))\*100,2,unit=" %")


          3.07 %

Untuk contoh berikutnya, kita misalkan banyaknya pria pada setiap
rentang tinggi badan adalah sebagai berikut.


\>r=155.5:4:187.5; v=[22,71,136,169,139,71,32,8];


Berikut ini grafik distribusinya.


\>plot2d(r,v,a=150,b=200,c=0,d=190,bar=1,style="\\/"):


![images/Aplikom7_sesuai_file-003.png](images/Aplikom7_sesuai_file-003.png)

Data mentah seperti itu dapat kita masukkan ke dalam sebuah tabel.


Tabel adalah salah satu cara menyimpan data statistika. Tabel kita
berisi tiga kolom: batas bawah rentang, batas atas rentang, dan
banyaknya pria pada rentang tersebut.


Tabel dapat dicetak beserta judul kolomnya. Kita gunakan vektor string
untuk menentukan judul kolom.


\>T:=r[1:8]' | r[2:9]' | v'; writetable(T,labc=["BB","BA","Frek"])


            BB        BA      Frek
         155.5     159.5        22
         159.5     163.5        71
         163.5     167.5       136
         167.5     171.5       169
         171.5     175.5       139
         175.5     179.5        71
         179.5     183.5        32
         183.5     187.5         8

Jika kita memerlukan rata-rata dan statistika lain dari tinggi badan,
kita perlu menghitung titik tengah setiap rentang. Untuk itu kita
dapat memakai dua kolom pertama dari tabel.


Simbol "|" digunakan untuk memisahkan kolom, fungsi "writetable"
digunakan untuk menulis tabel, dan opsi "labc" digunakan untuk
menentukan judul kolom.


\>(T[,1]+T[,2])/2 // titik tengah setiap interval


            157.5 
            161.5 
            165.5 
            169.5 
            173.5 
            177.5 
            181.5 
            185.5 

Namun lebih mudah jika kita melipat (fold) rentang tersebut dengan
vektor [1/2,1/2].


\>M=fold(r,[0.5,0.5])


    [157.5,  161.5,  165.5,  169.5,  173.5,  177.5,  181.5,  185.5]

Sekarang kita dapat menghitung rata-rata dan simpangan baku sampel
dengan frekuensi yang diberikan.


\>{m,d}=meandev(M,v); m, d,


    169.901234568
    5.98912964449

Mari kita tambahkan distribusi normal dari data tersebut ke diagram
batang di atas. Rumus distribusi normal dengan rata-rata m dan
simpangan baku d adalah:


$$y=\frac{1}{d\sqrt{2\pi}}e^{\frac{-(x-m)^2}{2d^2}}.$$Karena nilainya berada di antara 0 dan 1, agar dapat digambar bersama
diagram batang, nilainya harus dikalikan dengan 4 kali banyaknya
seluruh data.


\>plot2d("qnormal(x,m,d)\*sum(v)\*4", ...  
\>     xmin=min(r),xmax=max(r),thickness=3,add=1):


![images/Aplikom7_sesuai_file-005.png](images/Aplikom7_sesuai_file-005.png)

## 1.1 Contoh Soal dan Pembahasan

Catatan: keluaran pada contoh soal di bawah ini dihitung terpisah.
Tekan ENTER pada setiap perintah untuk menjalankannya ulang di EMT;
contoh yang memakai bilangan acak akan memberi angka yang sedikit
berbeda setiap kali dijalankan.


Contoh 1. Waktu penyelesaian sepuluh tugas (menit) adalah 12, 15, 11,
18, 14, 20, 13, 15, 16, 12. Tentukan rata-rata, median, simpangan
baku, dan koefisien variasi.


\>D=[12,15,11,18,14,20,13,15,16,12];

\>mean(D), median(D), dev(D),


    14.6
    14.5
    2.83627298482

\>kvD=dev(D)/mean(D)\*100


    19.4265272933

Pembahasan. Rata-rata 14.6 menit dan median 14.5 menit hampir sama,
sehingga data kira-kira simetris. Simpangan baku sampel (pembagi n-1)
sekitar 2.84 menit dan koefisien variasinya sekitar 19.4%, yaitu
penyebaran data tergolong sedang terhadap rata-ratanya.


Contoh 2. Tambahkan satu data ekstrem, yaitu 45, ke dalam D. Bagaimana
pengaruhnya terhadap rata-rata dan median?


\>D2=D|45; mean(D2), median(D2),


    17.3636363636
    15

\>aspect(1.75); boxplot(D2):


![images/Aplikom7_sesuai_file-006.png](images/Aplikom7_sesuai_file-006.png)

Pembahasan. Rata-rata naik dari 14.6 menjadi sekitar 17.36 (naik
hampir 2.8), sedangkan median hanya naik dari 14.5 menjadi 15. Jadi
median lebih tahan terhadap pencilan daripada rata-rata. Pada diagram
kotak-garis, nilai 45 tampak sebagai titik terpisah di luar pagar
atas, yaitu pencilan.


# 2. Tabel

Pada folder notebook ini terdapat sebuah file berisi tabel. Data
tersebut merupakan hasil sebuah survei. Berikut ini empat baris
pertama dari file tersebut. Data diambil dari buku daring berbahasa
Jerman "Einführung in die Statistik mit R" karya A. Handl.


\>printfile("table.dat",4);


    Person Sex Age Titanic Evaluation Tip Problem
    1 m 30 n . 1.8 n
    2 f 23 y g 1.8 n
    3 f 26 y g 1.8 y

Tabel tersebut memuat 7 kolom berupa bilangan atau token (string).
Kita ingin membaca tabel dari file. Pertama, kita gunakan terjemahan
token buatan kita sendiri.


Untuk itu, kita definisikan himpunan token. Fungsi strtokens()
menghasilkan vektor string token dari sebuah string.


\>mf:=["m","f"]; yn:=["y","n"]; ev:=strtokens("g vg m b vb");


Sekarang kita baca tabel dengan terjemahan token tersebut.


Argumen tok2, tok4, dan seterusnya adalah terjemahan token untuk
kolom-kolom tabel. Argumen ini tidak ada dalam daftar parameter
readtable(), sehingga harus diberikan dengan ":=".


\>{MT,hd}=readtable("table.dat",tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);

\>load over statistics;


Untuk mencetak tabel, kita harus menentukan himpunan token yang sama.
Kita cetak sepuluh baris pertama saja.


\>writetable(MT[1:10],labc=hd,wc=5,tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);


     Person  Sex  Age Titanic Evaluation  Tip Problem
          1    m   30       n          .  1.8       n
          2    f   23       y          g  1.8       n
          3    f   26       y          g  1.8       y
          4    m   33       n          .  2.8       n
          5    m   37       n          .  1.8       n
          6    m   28       y          g  2.8       y
          7    f   31       y         vg  2.8       n
          8    m   23       n          .  0.8       n
          9    f   24       y         vg  1.8       y
         10    m   26       n          .  1.8       n

Tanda titik "." menyatakan nilai yang tidak tersedia.


Jika kita tidak ingin menentukan token terjemahan terlebih dahulu,
kita cukup menentukan kolom mana saja yang berisi token (bukan
bilangan).


\>ctok=[2,4,5,7]; {MT,hd,tok}=readtable("table.dat",ctok=ctok);


Fungsi readtable() sekarang mengembalikan himpunan token.


\>tok


    m
    n
    f
    y
    g
    vg

Tabel tersebut berisi entri dari file dengan token yang sudah
diterjemahkan menjadi bilangan.


String khusus NA="." dibaca sebagai "Not Available" (tidak tersedia)
dan menjadi NAN (bukan bilangan) di dalam tabel. Terjemahan ini dapat
diubah dengan parameter NA dan NAval.


\>MT[1]


    [1,  1,  30,  2,  NAN,  1.8,  2]

Berikut ini isi tabel dengan bilangan yang belum diterjemahkan menjadi
token.


\>writetable(MT,wc=5)


        1    1   30    2    .  1.8    2
        2    3   23    4    5  1.8    2
        3    3   26    4    5  1.8    4
        4    1   33    2    .  2.8    2
        5    1   37    2    .  1.8    2
        6    1   28    4    5  2.8    4
        7    3   31    4    6  2.8    2
        8    1   23    2    .  0.8    2
        9    3   24    4    6  1.8    4
       10    1   26    2    .  1.8    2
       11    3   23    4    6  1.8    4
       12    1   32    4    5  1.8    2
       13    1   29    4    6  1.8    4
       14    3   25    4    5  1.8    4
       15    3   31    4    5  0.8    2
       16    1   26    4    5  2.8    2
       17    1   37    2    .  3.8    2
       18    1   38    4    5    .    2
       19    3   29    2    .  3.8    2
       20    3   28    4    6  1.8    2
       21    3   28    4    1  2.8    4
       22    3   28    4    6  1.8    4
       23    3   38    4    5  2.8    2
       24    3   27    4    1  1.8    4
       25    1   27    2    .  2.8    4

Agar lebih praktis, keluaran readtable() dapat dimasukkan ke dalam
sebuah list.


\>Table={{readtable("table.dat",ctok=ctok)}};


Dengan kolom token dan token hasil pembacaan file yang sama, kita
dapat mencetak tabel. Kita dapat menentukan ctok, tok, dan sebagainya,
atau menggunakan list Table.


\>writetable(Table,ctok=ctok,wc=5);


     Person  Sex  Age Titanic Evaluation  Tip Problem
          1    m   30       n          .  1.8       n
          2    f   23       y          g  1.8       n
          3    f   26       y          g  1.8       y
          4    m   33       n          .  2.8       n
          5    m   37       n          .  1.8       n
          6    m   28       y          g  2.8       y
          7    f   31       y         vg  2.8       n
          8    m   23       n          .  0.8       n
          9    f   24       y         vg  1.8       y
         10    m   26       n          .  1.8       n
         11    f   23       y         vg  1.8       y
         12    m   32       y          g  1.8       n
         13    m   29       y         vg  1.8       y
         14    f   25       y          g  1.8       y
         15    f   31       y          g  0.8       n
         16    m   26       y          g  2.8       n
         17    m   37       n          .  3.8       n
         18    m   38       y          g    .       n
         19    f   29       n          .  3.8       n
         20    f   28       y         vg  1.8       n
         21    f   28       y          m  2.8       y
         22    f   28       y         vg  1.8       y
         23    f   38       y          g  2.8       n
         24    f   27       y          m  1.8       y
         25    m   27       n          .  2.8       y

Fungsi tablecol() mengembalikan nilai-nilai kolom tabel dengan
melewati semua baris yang memuat NAN ("." pada file), serta indeks
baris yang memuat nilai-nilai tersebut.


\>{c,i}=tablecol(MT,[5,6]);


Hasil ini dapat kita gunakan untuk mengambil kolom-kolom tertentu bagi
sebuah tabel baru.


\>j=[1,5,6]; writetable(MT[i,j],labc=hd[j],ctok=[2],tok=tok)


        Person Evaluation       Tip
             2          g       1.8
             3          g       1.8
             6          g       2.8
             7         vg       2.8
             9         vg       1.8
            11         vg       1.8
            12          g       1.8
            13         vg       1.8
            14          g       1.8
            15          g       0.8
            16          g       2.8
            20         vg       1.8
            21          m       2.8
            22         vg       1.8
            23          g       2.8
            24          m       1.8

Dalam hal ini, tentu saja kita perlu mengambil tabel itu sendiri dari
list Table.


\>MT=Table[1];


Tentu saja kita juga dapat menggunakannya untuk menentukan rata-rata
suatu kolom atau nilai statistika lainnya.


\>mean(tablecol(MT,6))


    2.175

Fungsi getstatistics() mengembalikan elemen-elemen dalam sebuah vektor
beserta banyaknya masing-masing. Kita terapkan pada nilai "m" dan "f"
di kolom kedua tabel.


\>{xu,count}=getstatistics(tablecol(MT,2)); xu, count,


    [1,  3]
    [12,  13]

Hasilnya dapat dicetak dalam tabel baru.


\>writetable(count',labr=tok[xu])


             m        12
             f        13

Fungsi selecttable() mengembalikan tabel baru dengan nilai pada satu
kolom yang dipilih dari sebuah vektor indeks. Pertama, kita cari
indeks dua nilai kita pada tabel token.


\>v:=indexof(tok,["g","vg"])


    [5,  6]

Sekarang kita dapat memilih baris-baris tabel yang nilai kolom ke-5
nya termasuk salah satu nilai pada v.


\>MT1:=MT[selectrows(MT,5,v)]; i:=sortedrows(MT1,5);


Sekarang kita cetak tabel tersebut, dengan nilai yang sudah dipilih
dan diurutkan berdasarkan kolom ke-5.


\>writetable(MT1[i],labc=hd,ctok=ctok,tok=tok,wc=7);


     Person    Sex    Age Titanic Evaluation    Tip Problem
          2      f     23       y          g    1.8       n
          3      f     26       y          g    1.8       y
          6      m     28       y          g    2.8       y
         18      m     38       y          g      .       n
         16      m     26       y          g    2.8       n
         15      f     31       y          g    0.8       n
         12      m     32       y          g    1.8       n
         23      f     38       y          g    2.8       n
         14      f     25       y          g    1.8       y
          9      f     24       y         vg    1.8       y
          7      f     31       y         vg    2.8       n
         20      f     28       y         vg    1.8       n
         22      f     28       y         vg    1.8       y
         13      m     29       y         vg    1.8       y
         11      f     23       y         vg    1.8       y

Untuk statistika berikutnya, kita ingin menghubungkan dua kolom tabel.
Oleh karena itu kita ambil kolom 2 dan 4 lalu mengurutkan tabel.


\>i=sortedrows(MT,[2,4]);  ...  
\>     writetable(tablecol(MT[i],[2,4])',ctok=[1,2],tok=tok)


             m         n
             m         n
             m         n
             m         n
             m         n
             m         n
             m         n
             m         y
             m         y
             m         y
             m         y
             m         y
             f         n
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y

Dengan getstatistics(), kita juga dapat menghubungkan banyaknya data
pada dua kolom tabel satu sama lain.


\>MT24=tablecol(MT,[2,4]); ...  
\>   {xu1,xu2,count}=getstatistics(MT24[1],MT24[2]); ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2])


                       n         y
             m         7         5
             f         1        12

Sebuah tabel dapat ditulis ke dalam file.


\>filename="test.dat"; ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2],file=filename);


Kemudian kita dapat membaca kembali tabel tersebut dari file.


\>{MT2,hd,tok2,hdr}=readtable(filename,\>clabs,\>rlabs); ...  
\>   writetable(MT2,labr=hdr,labc=hd)


                       n         y
             m         7         5
             f         1        12

Lalu file tersebut kita hapus.


\>fileremove(filename);


## 2.1 Contoh Soal dan Pembahasan

Contoh 1. Tabel MT berikut memuat kelompok (kolom 1) dan nilai (kolom
2) dari enam peserta. Hitung rata-rata nilai kelompok 1.


\>MT=[1,60;2,75;1,82;2,68;1,90;2,55];

\>MT1=MT[selectrows(MT,1,[1])]; mean(tablecol(MT1,2))


    77.3333333333

Pembahasan. selectrows(MT,1,[1]) mencari baris yang kolom 1-nya
bernilai 1, yaitu baris 1, 3, dan 5. Nilai pada baris-baris itu adalah
60, 82, dan 90, sehingga rata-ratanya (60+82+90)/3 = 77.33.


Contoh 2. Tentukan nilai-nilai unik dan frekuensinya pada data x
berikut, lalu urutkan baris MT menurut nilai (kolom 2).


\>{xu,count}=getstatistics([3,1,2,3,3,1,2,3]); xu, count,


    [1,  2,  3]
    [2,  2,  4]

\>i=sortedrows(MT,2); MT[i]


                2            55 
                1            60 
                2            68 
                2            75 
                1            82 
                1            90 

Pembahasan. Angka 1 dan 2 masing-masing muncul 2 kali, sedangkan angka
3 muncul 4 kali. sortedrows(MT,2) mengembalikan urutan indeks baris
sehingga nilai (kolom 2) naik dari 55 sampai 90, dan MT[i] menampilkan
tabel yang sudah terurut.


# 3. Distribusi

Dengan plot2d, terdapat cara yang sangat mudah untuk menggambar
distribusi data hasil percobaan.


\>p=normal(1,1000); //1000 sampel p acak berdistribusi normal

\>plot2d(p,distribution=20,style="\\/"); // gambar sampel acak p

\>plot2d("qnormal(x,0,1)",add=1): // tambahkan grafik distribusi normal baku


![images/Aplikom7_sesuai_file-007.png](images/Aplikom7_sesuai_file-007.png)

Perhatikan perbedaan antara diagram batang (sampel) dan kurva normal
(distribusi sebenarnya). Masukkan kembali ketiga perintah tersebut
untuk melihat hasil pengambilan sampel yang lain.


Berikut ini perbandingan 10 simulasi, masing-masing dari 1000 nilai
berdistribusi normal, menggunakan diagram kotak (box plot). Diagram
ini menunjukkan median, kuartil 25% dan 75%, nilai minimum dan
maksimum, serta pencilan.


\>p=normal(10,1000); boxplot(p):


![images/Aplikom7_sesuai_file-008.png](images/Aplikom7_sesuai_file-008.png)

Untuk membangkitkan bilangan bulat acak, Euler memiliki fungsi
intrandom. Mari kita simulasikan pelemparan dadu dan menggambar
distribusinya.


Kita gunakan fungsi getmultiplicities(v,x), yang menghitung seberapa
sering elemen-elemen v muncul di x. Kemudian hasilnya kita gambar
dengan columnsplot().


\>k=intrandom(1,6000,6);  ...  
\>   columnsplot(getmultiplicities(1:6,k));  ...  
\>   ygrid(1000,color=red):


![images/Aplikom7_sesuai_file-009.png](images/Aplikom7_sesuai_file-009.png)

Fungsi intrandom(n,m,k) menghasilkan bilangan bulat berdistribusi
seragam dari 1 sampai k, sedangkan distribusi bilangan bulat lainnya
dapat dipakai dengan randpint().


Pada contoh berikut, peluang munculnya 1, 2, dan 3 berturut-turut
adalah 0,4; 0,1; dan 0,5.


\>randpint(1,1000,[0.4,0.1,0.5]); getmultiplicities(1:3,%)


    [378,  102,  520]

Euler dapat membangkitkan bilangan acak dari lebih banyak distribusi.
Silakan lihat pada dokumen referensi.


Sebagai contoh, kita coba distribusi eksponensial. Peubah acak kontinu
X dikatakan berdistribusi eksponensial jika fungsi kepadatan
peluangnya (PDF) berbentuk


$$f_X(x)=\lambda e^{-\lambda x},\quad x>0,\quad \lambda>0,$$

dengan parameter


$$\lambda=\frac{1}{\mu},\quad \mu \text{ is the mean, and denoted by } X \sim \text{Exponential}(\lambda).$$\>plot2d(randexponential(1,1000,2),\>distribution):


![images/Aplikom7_sesuai_file-012.png](images/Aplikom7_sesuai_file-012.png)

Untuk banyak distribusi, Euler dapat menghitung fungsi distribusi
beserta inversnya.


\>plot2d("normaldis",-4,4): 


![images/Aplikom7_sesuai_file-013.png](images/Aplikom7_sesuai_file-013.png)

Berikut ini salah satu cara menggambar kuantil.


\>plot2d("qnormal(x,1,1.5)",-4,6);  ...  
\>   plot2d("qnormal(x,1,1.5)",a=2,b=5,\>add,\>filled):


![images/Aplikom7_sesuai_file-014.png](images/Aplikom7_sesuai_file-014.png)

$$\text{normaldis(x,m,d)}=\int_{-\infty}^x \frac{1}{d\sqrt{2\pi}}e^{-\frac{1}{2}(\frac{t-m}{d})^2}\ dt.$$

Peluang untuk berada pada daerah berwarna hijau adalah sebagai
berikut.


\>normaldis(5,1,1.5)-normaldis(2,1,1.5)


    0.248662156979

Peluang tersebut dapat dihitung secara numerik dengan integral
berikut.


$$\int_2^5 \frac{1}{1.5\sqrt{2\pi}}e^{-\frac{1}{2}(\frac{x-1}{1.5})^2}\ dx.$$\>gauss("qnormal(x,1,1.5)",2,5)


    0.248662156979

Mari kita bandingkan distribusi binomial dengan distribusi normal yang
rata-rata dan simpangan bakunya sama. Fungsi invbindis() menyelesaikan
interpolasi linear di antara bilangan bulat.


\>invbindis(0.95,1000,0.5), invnormaldis(0.95,500,0.5\*sqrt(1000))


    525.516721219
    526.007419394

Fungsi qchidis() adalah fungsi kepadatan distribusi khi-kuadrat.
Seperti biasa, Euler memetakan vektor ke fungsi ini. Dengan demikian
kita dapat dengan mudah menggambar semua distribusi khi-kuadrat dengan
derajat kebebasan 5 sampai 50 dengan cara berikut.


\>plot2d("qchidis(x,(5:5:50)')",0,50):


![images/Aplikom7_sesuai_file-017.png](images/Aplikom7_sesuai_file-017.png)

Euler memiliki fungsi yang akurat untuk menghitung distribusi. Mari
kita periksa chidis() dengan sebuah integral.


Penamaan fungsinya dibuat konsisten. Misalnya,


* 
distribusi khi-kuadrat adalah chidis(),

* 
fungsi inversnya adalah invchidis(),

* 
fungsi kepadatannya adalah qchidis().


Komplemen dari fungsi distribusi (ekor atas) adalah chicdis().


\>chidis(1.5,2), integrate("qchidis(x,2)",0,1.5)


    0.527633447259
    0.527633447259

## 3.1 Contoh Soal dan Pembahasan

Contoh 1. Skor ujian X berdistribusi normal dengan rata-rata 70 dan
simpangan baku 8. Hitung P(X&gt;80), P(60&lt;X&lt;75), dan nilai x sehingga
P(X&lt;x)=0.9.


\>1-normaldis(80,70,8)


    0.105649773667

\>normaldis(75,70,8)-normaldis(60,70,8)


    0.628364697284

\>gauss("qnormal(x,70,8)",60,75)


    0.628364697284

\>invnormaldis(0.9,70,8)


    80.2524125244

Pembahasan. normaldis(x,m,d) adalah fungsi distribusi kumulatif,
sehingga P(X&gt;80) = 1 - F(80) = 0.1056 (sekitar 10.6%). Peluang antara
dua nilai adalah selisih dua nilai F, yaitu 0.6284; perintah gauss
menghitung integral kepadatan normal pada interval yang sama dan
memberi hasil yang sama. Fungsi invers invnormaldis memberi kuantil
ke-90, yaitu sekitar 80.25: sebesar 90% siswa memperoleh skor di bawah
nilai tersebut.


Contoh 2. Tentukan kuantil distribusi-t 97.5% dengan 9 derajat
kebebasan, dan peluang variabel khi-kuadrat dengan 3 derajat kebebasan
bernilai paling besar 2.5.


\>invtdis(0.975,9)


    2.2621571628

\>chidis(2.5,3)


    0.524708916657

Pembahasan. Kuantil t sebesar 2.262 inilah yang dipakai pada selang
kepercayaan 95% untuk sampel berukuran 10. Nilai chidis(2.5,3) =
0.5247 berarti sekitar 52.5% nilai khi-kuadrat dengan 3 derajat
kebebasan tidak melebihi 2.5.


# 4. Distribusi Diskret

Untuk mendefinisikan distribusi diskret buatan sendiri, kita dapat
menggunakan cara berikut.


Pertama, kita tetapkan fungsi distribusinya.


\>wd = 0|((1:6)+[-0.01,0.01,0,0,0,0])/6


    [0,  0.165,  0.335,  0.5,  0.666667,  0.833333,  1]

Artinya, dengan peluang wd[i+1]-wd[i] kita menghasilkan nilai acak i.


Distribusi ini hampir seragam. Mari kita buat pembangkit bilangan acak
untuk distribusi tersebut. Fungsi find(v,x) mencari nilai x di dalam
vektor v, dan juga bekerja untuk x berupa vektor.


\>function wrongdice (n,m) := find(wd,random(n,m))


Kesalahan ini begitu kecil sehingga baru terlihat pada iterasi yang
sangat banyak.


\>columnsplot(getmultiplicities(1:6,wrongdice(1,1000000))):


![images/Aplikom7_sesuai_file-018.png](images/Aplikom7_sesuai_file-018.png)

Berikut ini fungsi sederhana untuk memeriksa keseragaman distribusi
nilai 1...K pada v. Hasilnya kita terima jika untuk semua frekuensi


$$\left|f_i-\frac{1}{K}\right| < \frac{\delta}{\sqrt{n}}.$$\>function checkrandom (v, delta=1) ...


      K=max(v); n=cols(v);
      fr=getfrequencies(v,1:K);
      return max(fr/n-1/K)<delta/sqrt(n);
      endfunction
</pre>
Ternyata fungsi tersebut menolak distribusi seragam.


\>checkrandom(wrongdice(1,1000000))


    0

Dan fungsi tersebut menerima pembangkit bilangan acak bawaan Euler.


\>checkrandom(intrandom(1,1000000,6))


    1

Kita dapat menghitung distribusi binomial. Pertama ada binomialsum(),
yang mengembalikan peluang paling banyak i keberhasilan dari n
percobaan.


\>bindis(410,1000,0.4)


    0.751401349654

Fungsi invers Beta digunakan untuk menghitung selang kepercayaan
Clopper-Pearson bagi parameter p. Tingkat kepercayaan bawaannya adalah
alpha.


Artinya, jika p berada di luar selang tersebut, hasil pengamatan 410
dari 1000 merupakan kejadian yang jarang terjadi.


\>clopperpearson(410,1000)


    [0.37932,  0.441212]

Perintah-perintah berikut adalah cara langsung untuk mendapatkan hasil
di atas. Namun untuk n yang besar, penjumlahan langsung tidak akurat
dan lambat.


\>p=0.4; i=0:410; n=1000; sum(bin(n,i)\*p^i\*(1-p)^(n-i))


    0.751401349655

Ngomong-ngomong, invbinsum() menghitung invers dari binomialsum().


\>invbindis(0.75,1000,0.4)


    409.932733047

Pada permainan Bridge, misalkan terdapat 5 kartu tersisa (dari 52)
pada dua tangan (26 kartu). Mari kita hitung peluang pembagian yang
lebih buruk daripada 3:2 (misalnya 0:5, 1:4, 4:1, atau 5:0).


\>2\*hypergeomsum(1,5,13,26)


    0.321739130435

Terdapat pula simulasi distribusi multinomial.


\>randmultinomial(10,1000,[0.4,0.1,0.5])


              381           100           519 
              376            91           533 
              417            80           503 
              440            94           466 
              406           112           482 
              408            94           498 
              395           107           498 
              399            96           505 
              428            87           485 
              400            99           501 

## 4.1 Contoh Soal dan Pembahasan

Contoh 1. Sebuah mesin menghasilkan barang cacat dengan peluang 0.3.
Dari 12 barang yang diambil, hitung peluang paling banyak 4 cacat,
tepat 4 cacat, dan paling sedikit 3 cacat.


\>bindis(4,12,0.3)


    0.72365546953

\>bin(12,4)\*0.3^4\*0.7^8


    0.231139696095

\>1-bindis(2,12,0.3)


    0.747184652145

Pembahasan. bindis(k,n,p) adalah peluang paling banyak k keberhasilan,
sehingga P(X&lt;=4) = 0.7237. Peluang tepat 4 dihitung langsung dengan
rumus bin(n,k)*p^k*(1-p)^(n-k) dan bernilai 0.2311. Peluang paling
sedikit 3 adalah komplemen dari paling banyak 2, yaitu 1 -
bindis(2,12,0.3) = 0.7472.


Contoh 2. Dari 20 barang terdapat 6 yang cacat. Jika diambil 5 barang
tanpa pengembalian, berapa peluang paling banyak 1 barang cacat?
Selain itu, dari 30 sukses pada 100 percobaan, tentukan selang
kepercayaan 95% bagi p.


\>hypergeomsum(1,5,6,20)


    0.516511867905

\>clopperpearson(30,100)


    [0.212406,  0.399815]

Pembahasan. Karena pengambilan tanpa pengembalian, dipakai distribusi
hipergeometrik: hypergeomsum(k,ambilan,cacat,total) = 0.5165. Selang
Clopper-Pearson untuk 30 dari 100 adalah sekitar 0.212 sampai 0.400;
artinya nilai p di luar selang ini membuat hasil 30 dari 100 menjadi
kejadian yang jarang.


# 5. Visualisasi Data

Untuk menggambar data, kita gunakan hasil pemilu Jerman sejak 1990,
yang diukur dalam jumlah kursi.


\>BW := [ ...  
\>   1990,662,319,239,79,8,17; ...  
\>   1994,672,294,252,47,49,30; ...  
\>   1998,669,245,298,43,47,36; ...  
\>   2002,603,248,251,47,55,2; ...  
\>   2005,614,226,222,61,51,54; ...  
\>   2009,622,239,146,93,68,76; ...  
\>   2013,631,311,193,0,63,64];


Untuk nama partai, kita gunakan vektor string.


\>P:=["CDU/CSU","SPD","FDP","Gr","Li"];


Mari kita cetak persentasenya dengan rapi.


Pertama, kita ambil kolom-kolom yang diperlukan. Kolom 3 sampai 7
adalah jumlah kursi setiap partai, dan kolom 2 adalah jumlah seluruh
kursi. Kolom 1 adalah tahun pemilu.


\>BT:=BW[,3:7]; BT:=BT/sum(BT); YT:=BW[,1]';


Kemudian kita cetak statistikanya dalam bentuk tabel. Nama partai kita
pakai sebagai judul kolom, dan tahun sebagai judul baris. Lebar kolom
bawaan adalah wc=10, tetapi kita memilih tampilan yang lebih rapat.
Kolom akan diperlebar secara otomatis jika diperlukan untuk judul
kolom.


\>writetable(BT\*100,wc=6,dc=0,\>fixed,labc=P,labr=YT)


           CDU/CSU   SPD   FDP    Gr    Li
      1990      48    36    12     1     3
      1994      44    38     7     7     4
      1998      37    45     6     7     5
      2002      41    42     8     9     0
      2005      37    36    10     8     9
      2009      38    23    15    11    12
      2013      49    31     0    10    10

Perkalian matriks berikut mengambil jumlah persentase dua partai
besar, yang menunjukkan bahwa partai-partai kecil memperoleh kursi
yang makin banyak di parlemen sampai tahun 2009.


\>BT1:=(BT.[1;1;0;0;0])'\*100


    [84.29,  81.25,  81.1659,  82.7529,  72.9642,  61.8971,  79.8732]

Ada pula plot statistika yang sederhana. Kita gunakan untuk
menampilkan garis dan titik sekaligus. Alternatifnya adalah memanggil
plot2d dua kali dengan &gt;add.


\>statplot(YT,BT1,"b"):


![images/Aplikom7_sesuai_file-020.png](images/Aplikom7_sesuai_file-020.png)

Tentukan warna untuk setiap partai.


\>CP:=[rgb(0.5,0.5,0.5),red,yellow,green,rgb(0.8,0,0)];


Sekarang kita dapat menggambar hasil pemilu 2009 dan perubahannya
dalam satu gambar menggunakan figure. Kita dapat menambahkan vektor
kolom pada setiap plot.


\>figure(2,1);  ...  
\>   figure(1); columnsplot(BW[6,3:7],P,color=CP); ...  
\>   figure(2); columnsplot(BW[6,3:7]-BW[5,3:7],P,color=CP);  ...  
\>   figure(0):


![images/Aplikom7_sesuai_file-021.png](images/Aplikom7_sesuai_file-021.png)

Data plot menggabungkan baris-baris data statistika dalam satu gambar.


\>J:=BW[,1]'; DP:=BW[,3:7]'; ...  
\>   dataplot(YT,BT',color=CP);  ...  
\>   labelbox(P,colors=CP,styles="[]",\>points,w=0.2,x=0.3,y=0.4):


![images/Aplikom7_sesuai_file-022.png](images/Aplikom7_sesuai_file-022.png)

Diagram kolom 3D menampilkan baris-baris data statistika dalam bentuk
kolom. Kita beri label untuk baris dan kolomnya. Parameter angle
adalah sudut pandang.


\>columnsplot3d(BT,scols=P,srows=YT, ...  
\>     angle=30°,ccols=CP):


![images/Aplikom7_sesuai_file-023.png](images/Aplikom7_sesuai_file-023.png)

Representasi lain adalah mosaic plot. Perhatikan bahwa kolom pada plot
menyatakan kolom matriks di sini. Karena label CDU/CSU panjang, kita
gunakan jendela yang lebih kecil daripada biasanya.


\>shrinkwindow(\>smaller);  ...  
\>   mosaicplot(BT',srows=YT,scols=P,color=CP,style="#"); ...  
\>   shrinkwindow():


![images/Aplikom7_sesuai_file-024.png](images/Aplikom7_sesuai_file-024.png)

Kita juga dapat membuat diagram lingkaran. Karena partai hitam dan
kuning membentuk koalisi, kita susun ulang urutan elemennya.


\>i=[1,3,5,4,2]; piechart(BW[6,3:7][i],color=CP[i],lab=P[i]):


![images/Aplikom7_sesuai_file-025.png](images/Aplikom7_sesuai_file-025.png)

Berikut ini jenis plot yang lain.


\>starplot(normal(1,10)+4,lab=1:10,\>rays):


![images/Aplikom7_sesuai_file-026.png](images/Aplikom7_sesuai_file-026.png)

Beberapa plot pada plot2d cocok untuk statistika. Berikut ini diagram
impuls dari data acak yang berdistribusi seragam pada [0,1].


\>plot2d(makeimpulse(1:10,random(1,10)),\>bar):


![images/Aplikom7_sesuai_file-027.png](images/Aplikom7_sesuai_file-027.png)

Namun untuk data berdistribusi eksponensial, kita mungkin memerlukan
plot logaritmik.


\>logimpulseplot(1:10,-log(random(1,10))\*10):


![images/Aplikom7_sesuai_file-028.png](images/Aplikom7_sesuai_file-028.png)

Fungsi columnsplot() lebih mudah digunakan, karena hanya memerlukan
sebuah vektor nilai. Selain itu, label dapat diatur sesuai keinginan,
seperti yang telah kita tunjukkan pada tutorial ini.


Berikut ini penerapan lain, yaitu menghitung banyaknya setiap huruf
dalam sebuah kalimat dan menggambar statistikanya.


\>v=strtochar("the quick brown fox jumps over the lazy dog"); ...  
\>   w=ascii("a"):ascii("z"); x=getmultiplicities(w,v); ...  
\>   cw=[]; for k=w; cw=cw|char(k); end; ...  
\>   columnsplot(x,lab=cw,width=0.05):


![images/Aplikom7_sesuai_file-029.png](images/Aplikom7_sesuai_file-029.png)

Kita juga dapat mengatur sumbu secara manual.


\>n=10; p=0.4; i=0:n; x=bin(n,i)\*p^i\*(1-p)^(n-i); ...  
\>   columnsplot(x,lab=i,width=0.05,<frame,<grid); ...  
\>   yaxis(0,0:0.1:1,style="-\>",\>left); xaxis(0,style="."); ...  
\>   label("p",0,0.25), label("i",11,0); ...  
\>   textbox(["Binomial distribution","with p=0.4"]):


![images/Aplikom7_sesuai_file-030.png](images/Aplikom7_sesuai_file-030.png)

Berikut ini cara untuk menggambar frekuensi bilangan-bilangan dalam
sebuah vektor.


Kita buat vektor bilangan bulat acak dari 1 sampai 10.


\>v:=intrandom(1,10,10)


    [8,  5,  8,  8,  6,  8,  8,  3,  5,  5]

Kemudian kita ambil bilangan-bilangan yang berbeda (unik) pada v.


\>vu:=unique(v)


    [3,  5,  6,  8]

Lalu kita gambar frekuensinya dalam diagram kolom.


\>columnsplot(getmultiplicities(vu,v),lab=vu,style="/"):


![images/Aplikom7_sesuai_file-031.png](images/Aplikom7_sesuai_file-031.png)

Kita ingin memperlihatkan fungsi-fungsi untuk distribusi empiris dari
nilai-nilai data.


\>x=normal(1,20);


Fungsi empdist(x,vs) memerlukan larik nilai yang sudah terurut. Jadi
kita harus mengurutkan x terlebih dahulu sebelum menggunakannya.


\>xs=sort(x);


Kemudian kita gambar distribusi empiris dan beberapa batang kepadatan
dalam satu gambar. Kali ini, untuk distribusinya kita gunakan plot
gigi gergaji, bukan diagram batang.


\>figure(2,1); ...  
\>   figure(1); plot2d("empdist",-4,4;xs); ...  
\>   figure(2); plot2d(histo(x,v=-4:0.2:4,<bar));  ...  
\>   figure(0):


![images/Aplikom7_sesuai_file-032.png](images/Aplikom7_sesuai_file-032.png)

Diagram pencar (scatter plot) mudah dibuat di Euler dengan plot titik
biasa. Grafik berikut menunjukkan bahwa X dan X+Y jelas berkorelasi
positif.


\>x=normal(1,100); plot2d(x,x+rotright(x),\>points,style=".."):


![images/Aplikom7_sesuai_file-033.png](images/Aplikom7_sesuai_file-033.png)

Sering kali kita ingin membandingkan dua sampel dari distribusi yang
berbeda. Hal ini dapat dilakukan dengan plot kuantil-kuantil (Q-Q
plot).


Sebagai percobaan, kita coba distribusi student-t dan distribusi
normal.


\>x=randt(1,1000,5); y=randnormal(1,1000,mean(x),dev(x)); ...  
\>   plot2d("x",r=6,style="--",yl="normal",xl="student-t",\>vertical); ...  
\>   plot2d(sort(x),sort(y),\>points,color=red,style="x",\>add):


![images/Aplikom7_sesuai_file-034.png](images/Aplikom7_sesuai_file-034.png)

Plot tersebut dengan jelas menunjukkan bahwa nilai-nilai berdistribusi
normal cenderung lebih kecil pada kedua ujung ekstrem.


Jika kita memiliki dua distribusi dengan ukuran yang berbeda, kita
dapat memperbesar yang lebih kecil atau memperkecil yang lebih besar.
Fungsi berikut cocok untuk keduanya. Fungsi ini mengambil nilai median
dengan persentase antara 0 dan 1.


\>function medianexpand (x,n) := median(x,p=linspace(0,1,n-1));


Mari kita bandingkan dua distribusi yang sama.


\>x=random(1000); y=random(400); ...  
\>   plot2d("x",0,1,style="--"); ...  
\>   plot2d(sort(medianexpand(x,400)),sort(y),\>points,color=red,style="x",\>add):


![images/Aplikom7_sesuai_file-035.png](images/Aplikom7_sesuai_file-035.png)

## 5.1 Contoh Soal dan Pembahasan

Contoh 1. Gambarlah diagram batang distribusi binomial dengan n=10 dan
p=0.4.


\>n=10; p=0.4; i=0:n; x=bin(n,i)\*p^i\*(1-p)^(n-i); ...  
\>   columnsplot(x,lab=i,width=0.05):


![images/Aplikom7_sesuai_file-036.png](images/Aplikom7_sesuai_file-036.png)

Pembahasan. Vektor x memuat peluang P(X=i) untuk i=0,...,10. Batang
tertinggi berada di i=4 (peluang sekitar 0.251), sesuai dengan rata-
rata n*p = 4. Bentuknya sedikit condong ke kanan karena p &lt; 0.5.


Contoh 2. Buatlah diagram lingkaran untuk data berikut, kemudian
histogram 1000 data normal baku beserta kurva normal bakunya.


\>v=[4,9,3,7,5]; piechart(v,lab=["A","B","C","D","E"]):


![images/Aplikom7_sesuai_file-037.png](images/Aplikom7_sesuai_file-037.png)

\>p=normal(1,1000); plot2d(p,distribution=20,style="\\/"); ...  
\>   plot2d("qnormal(x,0,1)",add=1):


![images/Aplikom7_sesuai_file-038.png](images/Aplikom7_sesuai_file-038.png)

Pembahasan. Diagram lingkaran menunjukkan proporsi tiap kategori
terhadap jumlah 28, misalnya B memiliki bagian 9/28 atau sekitar 32%.
Pada histogram, batang-batang yang dibangkitkan secara acak seharusnya
mengikuti bentuk lonceng kurva normal baku; semakin banyak data,
semakin dekat kesesuaiannya.


# 6. Regresi dan Korelasi

Regresi linear dapat dilakukan dengan fungsi polyfit() atau berbagai
fungsi fit lainnya.


Sebagai permulaan, kita cari garis regresi untuk data univariat dengan
polyfit(x,y,1).


\>x=1:10; y=[2,3,1,5,6,3,7,8,9,8]; writetable(x'|y',labc=["x","y"])


             x         y
             1         2
             2         3
             3         1
             4         5
             5         6
             6         3
             7         7
             8         8
             9         9
            10         8

Kita ingin membandingkan regresi tanpa bobot dan regresi berbobot.
Pertama, koefisien regresi linear biasa.


\>p=polyfit(x,y,1)


    [0.733333,  0.812121]

Sekarang koefisien dengan bobot yang menekankan nilai-nilai terakhir.


\>w &= "exp(-(x-10)^2/10)"; pw=polyfit(x,y,1,w=w(x))


    [4.71566,  0.38319]

Kita gabungkan semuanya dalam satu gambar, yaitu titik-titik data dan
garis regresi, serta bobot yang dipakai.


\>figure(2,1);  ...  
\>   figure(1); statplot(x,y,"b",xl="Regression"); ...  
\>     plot2d("evalpoly(x,p)",\>add,color=blue,style="--"); ...  
\>     plot2d("evalpoly(x,pw)",5,10,\>add,color=red,style="--"); ...  
\>   figure(2); plot2d(w,1,10,\>filled,style="/",fillcolor=red,xl=w); ...  
\>   figure(0):


![images/Aplikom7_sesuai_file-039.png](images/Aplikom7_sesuai_file-039.png)

Untuk contoh lain, kita baca hasil survei mahasiswa dari sebuah file,
yang memuat usia mereka, usia orang tua mereka, dan banyaknya saudara
kandung.


Tabel ini memuat "m" dan "f" pada kolom kedua. Kita gunakan variabel
tok2 untuk menentukan terjemahan yang tepat, bukan membiarkan
readtable() mengumpulkan terjemahannya sendiri.


\>{MS,hd}:=readtable("table1 (2).dat",tok2:=["m","f"]);  ...  
\>   writetable(MS,labc=hd,tok2:=["m","f"]);


        Person       Sex       Age    Mother    Father  Siblings
             1         m        29        58        61         1
             2         f        26        53        54         2
             3         m        24        49        55         1
             4         f        25        56        63         3
             5         f        25        49        53         0
             6         f        23        55        55         2
             7         m        23        48        54         2
             8         m        27        56        58         1
             9         m        25        57        59         1
            10         m        24        50        54         1
            11         f        26        61        65         1
            12         m        24        50        52         1
            13         m        29        54        56         1
            14         m        28        48        51         2
            15         f        23        52        52         1
            16         m        24        45        57         1
            17         f        24        59        63         0
            18         f        23        52        55         1
            19         m        24        54        61         2
            20         f        23        54        55         1

Bagaimana usia-usia tersebut saling bergantung? Kesan pertama dapat
diperoleh dari diagram pencar berpasangan.


\>scatterplots(tablecol(MS,3:5),hd[3:5]):


![images/Aplikom7_sesuai_file-040.png](images/Aplikom7_sesuai_file-040.png)

Jelas bahwa usia ayah dan usia ibu saling bergantung. Mari kita
tentukan dan gambar garis regresinya.


\>cs:=MS[,4:5]'; ps:=polyfit(cs[1],cs[2],1)


    [17.3789,  0.740964]

Ini jelas model yang kurang tepat. Garis regresinya adalah s=17+0,74t,
dengan t usia ibu dan s usia ayah. Selisih usia mungkin sedikit
bergantung pada usia, tetapi tidak terlalu besar.


Sebaliknya, kita duga fungsi berbentuk s=a+t. Maka a adalah rata-rata
dari s-t, yaitu rata-rata selisih usia ayah dan ibu.


\>da:=mean(cs[2]-cs[1])


    3.65

Mari kita gambar ini dalam satu diagram pencar.


\>plot2d(cs[1],cs[2],\>points);  ...  
\>   plot2d("evalpoly(x,ps)",color=red,style=".",\>add);  ...  
\>   plot2d("x+da",color=blue,\>add):


![images/Aplikom7_sesuai_file-041.png](images/Aplikom7_sesuai_file-041.png)

Berikut ini diagram kotak untuk kedua usia tersebut. Diagram ini hanya
menunjukkan bahwa usia keduanya berbeda.


\>boxplot(cs,["mothers","fathers"]):


![images/Aplikom7_sesuai_file-042.png](images/Aplikom7_sesuai_file-042.png)

Menarik bahwa selisih median tidak sebesar selisih rata-rata.


\>median(cs[2])-median(cs[1])


    1.5

Koefisien korelasi menunjukkan adanya korelasi positif.


\>correl(cs[1],cs[2])


    0.7588307236

Korelasi peringkat merupakan ukuran kesamaan urutan pada kedua vektor.
Korelasi ini juga cukup positif.


\>rankcorrel(cs[1],cs[2])


    0.758925292358

## 6.1 Contoh Soal dan Pembahasan

Contoh 1. Diberikan data x=1,...,8 dan y=3,5,4,7,8,8,10,12. Tentukan
garis regresi y terhadap x, koefisien korelasi, koefisien determinasi,
dan prediksi y untuk x=9.


\>x=1:8; y=[3,5,4,7,8,8,10,12];

\>pr=polyfit(x,y,1)


    [1.71429,  1.20238]

\>r=correl(x,y), r^2


    0.967448927482
    0.935957427287

\>evalpoly(9,pr)


    12.5357142857

\>plot2d(x,y,\>points); plot2d("evalpoly(x,pr)",color=red,\>add):


![images/Aplikom7_sesuai_file-043.png](images/Aplikom7_sesuai_file-043.png)

Pembahasan. polyfit(x,y,1) mengembalikan [a,b] sehingga persamaan
regresinya y = 1.714 + 1.202 x; setiap kenaikan x sebesar 1 diikuti
kenaikan rata-rata y sekitar 1.2. Korelasi r = 0.967 menunjukkan
hubungan linear positif yang sangat kuat, dan r^2 = 0.936 berarti
93.6% variasi y dijelaskan oleh x. Prediksi untuk x=9 adalah y =
12.54. Prediksi untuk x di luar rentang data (ekstrapolasi) perlu
dipakai dengan hati-hati.


# 7. Membuat Fungsi Baru

Tentu saja bahasa EMT dapat digunakan untuk memprogram fungsi baru.
Misalnya, kita definisikan fungsi kemiringan (skewness).


$$\text{sk}(x) = \dfrac{\sqrt{n} \sum_i (x_i-m)^3}{\left(\sum_i (x_i-m)^2\right)^{3/2}}$$dengan m adalah rata-rata dari x.


\>function skew (x:vector) ...


    m=mean(x);
    return sqrt(cols(x))*sum((x-m)^3)/(sum((x-m)^2))^(3/2);
    endfunction
</pre>
Seperti terlihat, kita dapat dengan mudah memakai bahasa matriks untuk
mendapatkan implementasi yang sangat singkat dan efisien. Mari kita
coba fungsi ini.


\>data=normal(20); skew(normal(10))


    0.841312564248

Berikut ini fungsi lain, yang disebut koefisien kemiringan Pearson.


\>function skew1 (x) := 3\*(mean(x)-median(x))/dev(x)

\>skew1(data)


    0.0749897679552

## 7.1 Contoh Soal dan Pembahasan

Contoh 1. Buatlah fungsi kvar(x) yang menghitung koefisien variasi
dalam persen, lalu fungsi skew1(x) untuk ukuran kecondongan sederhana
3*(mean-median)/dev. Terapkan pada data D.


\>D=[12,15,11,18,14,20,13,15,16,12];

\>function kvar(x) := dev(x)/mean(x)\*100

\>function skew1(x) := 3\*(mean(x)-median(x))/dev(x)

\>kvar(D), skew1(D),


    19.4265272933
    0.105772611313

Pembahasan. Dengan operator := kita mendefinisikan fungsi satu baris
yang dapat dipakai seperti fungsi bawaan. kvar(D) = 19.43 sama dengan
hasil perhitungan manual pada bagian 1. Nilai skew1(D) = 0.106 positif
tetapi sangat kecil, sehingga data hampir simetris dengan sedikit
kecondongan ke kanan.


Contoh 2. Buatlah fungsi rentang(x) untuk selisih nilai terbesar dan
terkecil, lalu terapkan pada D.


\>function rentang(x) := max(x)-min(x)

\>rentang(D)


    9

Pembahasan. Rentang adalah ukuran penyebaran paling sederhana: 20 - 11
= 9. Fungsi seperti ini dapat dipakai berulang pada data lain tanpa
menulis ulang rumusnya.


# 8. Simulasi Monte Carlo

Euler dapat digunakan untuk mensimulasikan kejadian acak. Kita telah
melihat contoh sederhana di atas. Berikut ini contoh lain, yaitu
mensimulasikan 1000 kali pelemparan 3 dadu, lalu menentukan distribusi
jumlah mata dadunya.


\>ds:=sum(intrandom(1000,3,6))';  fs=getmultiplicities(3:18,ds)


    [4,  14,  32,  36,  66,  102,  136,  128,  137,  113,  100,  65,  35,
    21,  9,  2]

Sekarang kita dapat menggambarnya.


\>columnsplot(fs,lab=3:18):


![images/Aplikom7_sesuai_file-045.png](images/Aplikom7_sesuai_file-045.png)

Menentukan distribusi harapan tidak semudah itu. Kita gunakan rekursi
tingkat lanjut untuk itu.


Fungsi berikut menghitung banyaknya cara bilangan k dapat dinyatakan
sebagai jumlah n bilangan pada rentang 1 sampai m. Fungsi ini bekerja
secara rekursif dengan cara yang jelas.


\>function map countways (k; n, m) ...


      if n==1 then return k>=1 && k<=m
      else
        sum=0; 
        loop 1 to m; sum=sum+countways(k-#,n-1,m); end;
        return sum;
      end;
    endfunction
</pre>
Berikut ini hasil untuk tiga kali pelemparan dadu.


\>countways(5:25,5,5)


    [1,  5,  15,  35,  70,  121,  185,  255,  320,  365,  381,  365,  320,
    255,  185,  121,  70,  35,  15,  5,  1]

\>cw=countways(3:18,3,6)


    [1,  3,  6,  10,  15,  21,  25,  27,  27,  25,  21,  15,  10,  6,  3,
    1]

Kita tambahkan nilai harapan pada gambar.


\>plot2d(cw/6^3\*1000,\>add); plot2d(cw/6^3\*1000,\>points,\>add):


![images/Aplikom7_sesuai_file-046.png](images/Aplikom7_sesuai_file-046.png)

Untuk simulasi lain, simpangan baku dari rata-rata n peubah acak
berdistribusi normal baku (0-1) adalah 1/sqrt(n).


\>longformat; 1/sqrt(10)


    0.316227766017

Mari kita periksa hal ini dengan simulasi. Kita bangkitkan 10000 kali
vektor acak berukuran 10.


\>M=normal(10000,10); dev(mean(M)')


    0.317133733424

\>plot2d(mean(M)',\>distribution):


![images/Aplikom7_sesuai_file-047.png](images/Aplikom7_sesuai_file-047.png)

Median dari 10 bilangan acak berdistribusi normal baku memiliki
simpangan baku yang lebih besar.


\>dev(median(M)')


    0.373257342461

Karena kita dapat dengan mudah membangkitkan jalan acak (random walk),
kita dapat mensimulasikan proses Wiener. Kita ambil 1000 langkah dari
1000 proses. Kemudian kita gambar simpangan baku dan rata-rata pada
langkah ke-n dari proses-proses tersebut bersama nilai harapannya
dengan warna merah.


\>n=1000; m=1000; M=cumsum(normal(n,m)/sqrt(m)); ...  
\>   t=(1:n)/n; figure(2,1); ...  
\>   figure(1); plot2d(t,mean(M')'); plot2d(t,0,color=red,\>add); ...  
\>   figure(2); plot2d(t,dev(M')'); plot2d(t,sqrt(t),color=red,\>add); ...  
\>   figure(0):


![images/Aplikom7_sesuai_file-048.png](images/Aplikom7_sesuai_file-048.png)

## 8.1 Contoh Soal dan Pembahasan

Contoh 1. Estimasi dengan simulasi peluang jumlah dua dadu sama dengan
7 dan nilai pi (proporsi titik acak di persegi satuan yang memenuhi
x^2+y^2&lt;1, dikali 4). Keluaran di bawah hanya contoh; angka Anda akan
sedikit berbeda.


\>n=100000; d=intrandom(1,n,6)+intrandom(1,n,6); mean(d==7)


    0.16638

\>x=random(1,n); y=random(1,n); 4\*mean(x^2+y^2<1)


    3.15084

Pembahasan. Nilai eksak peluang jumlah 7 adalah 6/36 = 0.1667, dan
hasil simulasi akan berada di sekitar nilai itu. Estimasi pi akan
berada di sekitar 3.14. Galat simulasi Monte Carlo berkurang sebanding
dengan 1/sqrt(n): untuk membuat galat 10 kali lebih kecil, diperlukan
pengulangan 100 kali lebih banyak.


Contoh 2. Estimasi peluang jumlah tiga dadu paling sedikit 15 (nilai
eksaknya 20/216).


\>s=intrandom(1,n,6)+intrandom(1,n,6)+intrandom(1,n,6); mean(s\>=15)


    0.09237

Pembahasan. Dari 216 kemungkinan hasil, terdapat 20 hasil yang
berjumlah paling sedikit 15, sehingga nilai eksaknya 0.0926. Simulasi
memberi nilai yang sangat dekat, dan perbandingan dengan nilai eksak
membantu memeriksa kebenaran program simulasi.


# 9. Uji Statistika

Uji statistika merupakan alat yang penting dalam statistika. Di Euler,
banyak uji yang sudah diimplementasikan. Semua uji tersebut
mengembalikan besarnya kesalahan yang kita terima apabila kita menolak
hipotesis nol.


Sebagai contoh, kita uji keseragaman hasil pelemparan dadu. Dari 600
kali pelemparan, kita memperoleh nilai-nilai berikut, yang kita
masukkan ke dalam uji khi-kuadrat.


\>chitest([90,103,114,101,103,89],dup(100,6)')


    0.498830517952

Uji khi-kuadrat juga memiliki mode yang menggunakan simulasi Monte
Carlo untuk menguji statistiknya. Hasilnya seharusnya hampir sama.
Parameter &gt;p menafsirkan vektor y sebagai vektor peluang.


\>chitest([90,103,114,101,103,89],dup(1/6,6)',\>p,\>montecarlo)


    0.483

Kesalahan ini terlalu besar. Jadi kita tidak dapat menolak distribusi
seragam. Hal ini tidak membuktikan bahwa dadu kita adil, tetapi kita
tidak dapat menolak hipotesis kita.


Selanjutnya kita bangkitkan 1000 kali pelemparan dadu menggunakan
pembangkit bilangan acak, lalu melakukan uji yang sama.


\>n=1000; t=random([1,n\*6]); chitest(count(t\*6,6),dup(n,6)')


    0.195749960824

Mari kita uji nilai rata-rata 100 dengan uji-t.


\>s=200+normal([1,100])\*10; ...  
\>   ttest(mean(s),dev(s),100,200)


    0.134396088028

Fungsi ttest() memerlukan nilai rata-rata, simpangan baku, banyaknya
data, dan nilai rata- rata yang diuji.


Sekarang kita periksa apakah dua hasil pengukuran memiliki rata-rata
yang sama. Kita tolak hipotesis bahwa keduanya memiliki rata-rata sama
jika hasilnya &lt;0,05.


\>tcomparedata(normal(1,10),normal(1,10))


    0.289390179923

Jika kita menambahkan bias pada salah satu distribusi, penolakan akan
lebih sering terjadi. Ulangi simulasi ini beberapa kali untuk melihat
efeknya.


\>tcomparedata(normal(1,10),normal(1,10)+2)


    1.08586514092e-06

Pada contoh berikut, kita bangkitkan 20 pelemparan dadu acak sebanyak
100 kali, lalu menghitung banyaknya angka satu. Rata-rata yang
diharapkan adalah 20/6=3,3 angka satu.


\>R=random(100,20); R=sum(R\*6<=1)'; mean(R)


    3.47

Sekarang kita bandingkan banyaknya angka satu dengan distribusi
binomial. Pertama, kita gambar distribusi banyaknya angka satu.


\>plot2d(R,distribution=max(R)+1,even=1,style="\\/"):


![images/Aplikom7_sesuai_file-049.png](images/Aplikom7_sesuai_file-049.png)

\>t=count(R,21);


Kemudian kita hitung nilai-nilai harapannya.


\>n=0:20; b=bin(20,n)\*(1/6)^n\*(5/6)^(20-n)\*100;


Kita perlu menggabungkan beberapa bilangan agar diperoleh kategori
yang cukup besar.


\>t1=sum(t[1:2])|t[3:7]|sum(t[8:21]); ...  
\>   b1=sum(b[1:2])|b[3:7]|sum(b[8:21]);


Uji khi-kuadrat menolak hipotesis bahwa distribusi kita adalah
distribusi binomial jika hasilnya &lt;0,05.


\>chitest(t1,b1)


    0.465346851791

Contoh berikut memuat hasil dua kelompok orang (misalnya laki-laki dan
perempuan) yang memilih satu dari enam partai.


\>A=[23,37,43,52,64,74;27,39,41,49,63,76];  ...  
\>     writetable(A,wc=6,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m    23    37    43    52    64    74
         f    27    39    41    49    63    76

Kita ingin menguji kebebasan (independensi) pilihan terhadap jenis
kelamin. Uji tabel khi- kuadrat dapat digunakan untuk ini. Hasilnya
terlalu besar untuk menolak independensi, sehingga dari data ini kita
tidak dapat mengatakan bahwa pilihan bergantung pada jenis kelamin.


\>tabletest(A)


    0.990701632326

Berikut ini tabel harapan, jika kita mengasumsikan frekuensi pilihan
yang diamati.


\>writetable(expectedtable(A),wc=6,dc=1,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m  24.9  37.9  41.9  50.3  63.3  74.7
         f  25.1  38.1  42.1  50.7  63.7  75.3

Kita dapat menghitung koefisien kontingensi terkoreksi. Karena
nilainya sangat dekat dengan 0, kita simpulkan bahwa pilihan tidak
bergantung pada jenis kelamin.


\>contingency(A)


    0.0427225484717

## 9.1 Contoh Soal dan Pembahasan

Contoh 1. Sebuah dadu dilempar 120 kali dengan frekuensi sisi 1 sampai
6 berturut-turut 18, 22, 16, 25, 19, 20. Ujilah keseragamannya pada
taraf 5%.


\>o=[18,22,16,25,19,20]; chi=sum((o-20)^2/20)


    2.5

\>chitest(o,dup(20,6)')


    0.776495071123

Pembahasan. Frekuensi harapan tiap sisi adalah 120/6 = 20. Statistik
khi-kuadrat = 2.5 dengan 5 derajat kebebasan, dan nilai-p yang
dikembalikan chitest adalah 0.776. Karena jauh di atas 0.05, hipotesis
bahwa dadu seragam tidak ditolak. Ini belum membuktikan dadunya adil,
hanya bahwa data tidak cukup untuk menolaknya.


Contoh 2. Sampel n=25 memiliki rata-rata 48.6 dan simpangan baku 5.
Ujilah H0: mu=50 melawan H1: mu tidak sama dengan 50 pada taraf 5%.


\>ms=48.6; ss=5; ns=25; m0=50;

\>th=(ms-m0)/(ss/sqrt(ns))


    -1.4

\>pval=2\*(1-tdis(abs(th),ns-1))


    0.174308192212

Pembahasan. Statistik uji t = -1.4 dengan 24 derajat kebebasan dan
nilai-p dua sisi 0.174. Karena 0.174 &gt; 0.05, H0 tidak ditolak: tidak
ada bukti yang cukup bahwa rata-rata populasi berbeda dari 50.


Contoh 3. Tabel kontingensi A berikut menunjukkan hubungan dua
variabel kategorik. Ujilah independensinya pada taraf 5%.


\>A=[30,20;20,30]; E=expectedtable(A)


                     25                  25 
                     25                  25 

\>chi2=sum(sum((A-E)^2/E)')


    4

\>pk=chicdis(chi2,1)


    0.0455002638964

Pembahasan. Semua frekuensi harapan bernilai 25. Statistik khi-kuadrat
= 4 dengan derajat kebebasan (2-1)*(2-1) = 1 sehingga nilai-p = 0.0455
&lt; 0.05. H0 ditolak: kedua variabel tidak saling bebas, yaitu ada
hubungan antara baris dan kolom.


# 10. Uji Statistika Lainnya

Selanjutnya kita gunakan analisis variansi (uji-F) untuk menguji
apakah tiga sampel data berdistribusi normal memiliki rata-rata yang
sama. Metode ini disebut ANOVA (analysis of variance). Di Euler
digunakan fungsi varanalysis().


\>x1=[109,111,98,119,91,118,109,99,115,109,94]; mean(x1),


    106.545454545

\>x2=[120,124,115,139,114,110,113,120,117]; mean(x2),


    119.111111111

\>x3=[120,112,115,110,105,134,105,130,121,111]; mean(x3)


    116.3

\>varanalysis(x1,x2,x3)


    0.0138048221371

Artinya, kita menolak hipotesis bahwa rata-ratanya sama. Hal ini kita
lakukan dengan peluang kesalahan 1,3%.


Ada pula uji median, yang menolak kesamaan sampel data dengan menguji
median dari gabungan kedua sampel.


\>a=[56,66,68,49,61,53,45,58,54];

\>b=[72,81,51,73,69,78,59,67,65,71,68,71];

\>mediantest(a,b)


    0.0241724220052

Uji lain untuk kesamaan adalah uji peringkat (rank test). Uji ini jauh
lebih tajam daripada uji median.


\>ranktest(a,b)


    0.00199969612469

Pada contoh berikut, kedua distribusi memiliki rata-rata yang sama.


\>ranktest(random(1,100),random(1,50)\*3-1)


    0.0633906112849

Sekarang mari kita simulasikan dua perlakuan a dan b yang diberikan
kepada orang yang berbeda.


\>a=[8.0,7.4,5.9,9.4,8.6,8.2,7.6,8.1,6.2,8.9];

\>b=[6.8,7.1,6.8,8.3,7.9,7.2,7.4,6.8,6.8,8.1];


Uji tanda (signum test) menentukan apakah a lebih baik daripada b.


\>signtest(a,b)


    0.0546875

Kesalahan ini terlalu besar. Kita tidak dapat menolak bahwa a sama
baiknya dengan b.


Uji Wilcoxon lebih tajam daripada uji tanda, tetapi bergantung pada
nilai kuantitatif dari selisihnya.


\>wilcoxon(a,b)


    0.0296680599405

Mari kita coba dua uji lagi menggunakan deret data yang dibangkitkan.


\>wilcoxon(normal(1,20),normal(1,20)-1)


    0.0584438189048

\>wilcoxon(normal(1,20),normal(1,20))


    0.327079472209

## 10.1 Contoh Soal dan Pembahasan

Contoh 1. Tiga metode belajar menghasilkan nilai berikut. Ujilah
dengan ANOVA apakah rata-rata ketiga metode sama (taraf 5%).


\>g1=[5,6,7,6]; g2=[8,9,7,8]; g3=[6,7,6,5];

\>mean(g1), mean(g2), mean(g3),


    6
    8
    6

\>varanalysis(g1,g2,g3)


    0.010077696

Pembahasan. Rata-rata ketiga kelompok adalah 6, 8, dan 6. Statistik F
= 8 dengan derajat kebebasan (2, 9) menghasilkan nilai-p 0.0101 &lt;
0.05, sehingga H0 (rata-rata sama) ditolak: setidaknya satu metode
memiliki rata-rata yang berbeda, dan dari data tampak metode kedua
paling tinggi.


Contoh 2. Dua perlakuan diberikan kepada sepuluh orang yang sama (data
berpasangan). Ujilah dengan uji tanda apakah perlakuan a lebih baik
daripada b.


\>pa=[8,9,7,10,6,9,8,7,9,8]; pb=[7,8,6,9,5,8,9,6,8,7];

\>sum(pa\>pb), sum(pa<pb),


    9
    1

\>signtest(pa,pb)


    0.0107421875

Pembahasan. Dari 10 pasangan, 9 selisih positif dan 1 negatif. Fungsi
signtest mengembalikan peluang satu sisi sebesar (1+10)/1024 = 0.0107
(nilai dua sisinya dua kali lipat, 0.0215). Karena kurang dari 0.05,
kita menolak anggapan bahwa a tidak lebih baik daripada b. Uji tanda
hanya memakai arah selisih; uji Wilcoxon juga memakai besar selisih
sehingga biasanya lebih tajam.


# 11. Bilangan Acak

Berikut ini adalah uji untuk pembangkit bilangan acak. Euler
menggunakan pembangkit yang sangat baik, sehingga kita tidak perlu
mengkhawatirkan masalah apa pun.


Pertama, kita bangkitkan sepuluh juta bilangan acak pada [0,1].


\>n:=10000000; r:=random(1,n);


Berikutnya kita hitung jarak antara dua bilangan yang kurang dari
0,05.


\>a:=0.05; d:=differences(nonzeros(r<a));


Terakhir, kita gambar banyaknya setiap jarak yang muncul dan
membandingkannya dengan nilai harapan.


\>m=getmultiplicities(1:100,d); plot2d(m); ...  
\>     plot2d("n\*(1-a)^(x-1)\*a^2",color=red,\>add):


![images/Aplikom7_sesuai_file-050.png](images/Aplikom7_sesuai_file-050.png)

Hapus data tersebut.


\>remvalue n;


## 11.1 Contoh Soal dan Pembahasan

Contoh 1. Bangkitkan 500 data normal dengan rata-rata 50 dan simpangan
baku 10, lalu periksa rata-rata dan simpangan bakunya. Keluaran
contoh; angka Anda akan berbeda.


\>x=randnormal(1,500,50,10); cols(x),


    500

\>mean(x), dev(x),


    50.1126605261
    10.1565767622

Pembahasan. Rata-rata dan simpangan baku sampel mendekati parameter 50
dan 10, tetapi tidak persis sama; selisihnya adalah galat sampling
yang berukuran kira-kira 10/sqrt(500) = 0.45 untuk rata-rata.


Contoh 2. Simulasikan 1000 lemparan dadu, hitung frekuensi tiap sisi,
dan ujilah keseragamannya. Keluaran contoh.


\>k=intrandom(1,1000,6); f=getmultiplicities(1:6,k)


    [141,  159,  158,  172,  185,  185]

\>sum(f),


    1000

\>chitest(f,dup(1000/6,6)')


    0.11067029927

Pembahasan. Jumlah frekuensi selalu 1000 dan tiap sisi muncul sekitar
167 kali. Nilai-p uji khi-kuadrat yang besar (di atas 0.05)
menunjukkan bahwa keseragaman tidak ditolak, sesuai harapan untuk
pembangkit bilangan acak yang baik.


# 12. Pengantar untuk Pengguna R

Jelas bahwa EMT tidak bersaing dengan R sebagai paket statistika.
Namun, terdapat cukup banyak prosedur dan fungsi statistika di EMT,
sehingga EMT dapat memenuhi kebutuhan dasar. Bagaimanapun, EMT
dilengkapi dengan paket numerik dan sistem aljabar komputer.


Notebook ini ditujukan bagi Anda yang sudah mengenal R, tetapi perlu
mengetahui perbedaan sintaks EMT dan R. Kami mencoba memberikan
gambaran tentang hal-hal yang jelas maupun kurang jelas yang perlu
Anda ketahui.


Selain itu, kita juga melihat cara bertukar data antara kedua sistem
tersebut.


Catatan: bagian ini masih dalam pengembangan.


## 12.1 Contoh Soal dan Pembahasan

Contoh 1. Di R kita menulis seq(0,1,by=0.25) dan c(x,0,x). Tuliskan
perintah EMT yang setara.


\>0:0.25:1


    [0,  0.25,  0.5,  0.75,  1]

\>x=[2,7,4]; [x,0,x]


    [2,  7,  4,  0,  2,  7,  4]

Pembahasan. Operator titik dua di EMT dapat memakai ukuran langkah
(awal:langkah:akhir), sehingga seq() tidak diperlukan. Fungsi c() juga
tidak ada; vektor digabung dengan menaruhnya di dalam kurung siku.


Contoh 2. Apa hasil a=3; a&lt;-5 di EMT dan mengapa berbeda dengan R?


\>a=3; a<-5


    0

Pembahasan. Di EMT, a&lt;-5 dibaca sebagai perbandingan a &lt; -5, yang
bernilai salah (0) karena 3 tidak lebih kecil dari -5. Di R, a&lt;-5
adalah pemberian nilai. Pemberian nilai di EMT memakai = atau :=.


# 13. Sintaks Dasar

Hal pertama yang Anda pelajari di R adalah membuat vektor. Di EMT,
perbedaan utamanya adalah operator : dapat memakai ukuran langkah.
Selain itu, operator ini memiliki prioritas yang rendah.


\>n=10; 0:n/20:n-1


    [0,  0.5,  1,  1.5,  2,  2.5,  3,  3.5,  4,  4.5,  5,  5.5,  6,  6.5,
    7,  7.5,  8,  8.5,  9]

Fungsi c() tidak ada. Vektor dapat digunakan untuk menggabungkan
berbagai hal.


Contoh berikut, seperti banyak contoh lainnya, berasal dari
"Introduction to R" yang disertakan dalam proyek R. Jika Anda membaca
PDF tersebut, Anda akan melihat bahwa tutorial ini mengikuti alurnya.


\>x=[10.4, 5.6, 3.1, 6.4, 21.7]; [x,0,x]


    [10.4,  5.6,  3.1,  6.4,  21.7,  0,  10.4,  5.6,  3.1,  6.4,  21.7]

Operator titik dua dengan ukuran langkah di EMT digantikan oleh fungsi
seq() di R. Kita dapat menulis fungsi ini di EMT.


\>function seq(a,b,c) := a:b:c; ...  
\>   seq(0,-0.1,-1)


    [0,  -0.1,  -0.2,  -0.3,  -0.4,  -0.5,  -0.6,  -0.7,  -0.8,  -0.9,  -1]

Fungsi rep() milik R tidak tersedia di EMT. Untuk masukan berupa
vektor, fungsi ini dapat ditulis sebagai berikut.


\>function rep(x:vector,n:index) := flatten(dup(x,n)); ...  
\>   rep(x,2)


    [10.4,  5.6,  3.1,  6.4,  21.7,  10.4,  5.6,  3.1,  6.4,  21.7]

Perhatikan bahwa "=" atau ":=" digunakan untuk pemberian nilai
(assignment). Operator "-&gt;" digunakan untuk satuan di EMT.


\>125km -\> " miles"


    77.6713990297 miles

Operator "&lt;-" untuk assignment memang menyesatkan dan bukan gagasan
yang baik dari R. Perintah berikut akan membandingkan a dan -4 di EMT.


\>a=2; a<-4


    0

Di R, "a&lt;-4&lt;3" dapat dijalankan, tetapi "a&lt;-4&lt;-3" tidak. Di EMT dulu
juga terdapat ambiguitas serupa, tetapi sudah dihilangkan sedikit demi
sedikit.


EMT dan R sama-sama memiliki vektor bertipe boolean. Namun di EMT,
bilangan 0 dan 1 digunakan untuk menyatakan salah dan benar. Di R,
nilai true dan false tetap dapat dipakai dalam aritmetika biasa, sama
seperti di EMT.


\>x<5, %\*x


    [0,  0,  1,  0,  0]
    [0,  0,  3.1,  0,  0]

EMT menghasilkan galat (error) atau NAN, bergantung pada flag
"errors".


\>errors off; 0/0, isNAN(sqrt(-1)), errors on;


    NAN
    1

String di R dan EMT sama. Keduanya menggunakan locale saat ini, bukan
Unicode.


Di R terdapat paket untuk Unicode. Di EMT, sebuah string dapat berupa
string Unicode. String Unicode dapat diubah ke pengodean lokal dan
sebaliknya. Selain itu, u"..." dapat memuat entitas HTML.


\>u"&#169; Ren&eacut; Grothmann"


    © René Grothmann

Karakter berikut mungkin tampil atau tidak tampil dengan benar pada
sistem Anda, yaitu huruf A dengan titik dan garis di atasnya. Hal ini
bergantung pada jenis huruf (font) yang digunakan.


\>chartoutf([480])


    Ǡ

Penggabungan string dilakukan dengan "+" atau "|". Penggabungan dapat
menyertakan bilangan, yang akan dicetak dengan format saat ini.


\>"pi = "+pi


    pi = 3.14159265359

## 13.1 Contoh Soal dan Pembahasan

Contoh 1. Apa hasil n=4; 1:n+2? Apa pula hasil x&lt;5 dan sum(x&lt;5) untuk
x=[2,7,4]?


\>n=4; 1:n+2


    [1,  2,  3,  4,  5,  6]

\>x=[2,7,4]; x<5, sum(x<5),


    [1,  0,  1]
    2

Pembahasan. Operator titik dua berprioritas rendah, sehingga 1:n+2
dibaca 1:(n+2) = 1:6. Perbandingan menghasilkan vektor 0 dan 1 (salah
dan benar); menjumlahkannya memberi banyaknya elemen yang memenuhi
syarat, yaitu 2.


Contoh 2. Tiru fungsi rep() milik R untuk mengulang vektor [1,2]
sebanyak tiga kali, dan gabungkan string dengan bilangan.


\>flatten(dup([1,2],3))


    [1,  2,  1,  2,  1,  2]

\>"n = "+n


    n = 4

Pembahasan. dup(x,3) menumpuk tiga salinan x sebagai baris matriks,
dan flatten() meratakannya menjadi satu vektor. Operator + pada string
menyambungkan teks dengan bilangan yang dicetak menurut format saat
ini.


# 14. Pengindeksan

Pada umumnya, pengindeksan bekerja seperti di R.


Namun EMT menafsirkan indeks negatif sebagai posisi dari belakang
vektor, sedangkan R menafsirkan x[n] sebagai x tanpa elemen ke-n.


\>x, x[1:3], x[-2]


    [2,  7,  4]
    [2,  7,  4]
    7

Perilaku R tersebut dapat dicapai di EMT dengan drop().


\>drop(x,2)


    [2,  4]

Vektor logika tidak diperlakukan secara khusus sebagai indeks di EMT,
berbeda dengan R. Di EMT kita perlu mengambil elemen-elemen bukan nol
terlebih dahulu.


\>x, x\>5, x[nonzeros(x\>5)]


    [2,  7,  4]
    [0,  1,  0]
    7

Sama seperti di R, vektor indeks dapat memuat pengulangan.


\>x[[1,2,2,1]]


    [2,  7,  7,  2]

Namun nama untuk indeks tidak dimungkinkan di EMT. Untuk paket
statistika, hal ini sering kali diperlukan agar akses ke elemen vektor
menjadi lebih mudah.


Untuk meniru perilaku tersebut, kita dapat mendefinisikan fungsi
sebagai berikut.


\>function pilih (v,i,s) := v[indexof(s,i)]; ...  
\>   s=["first","second","third","fourth"]; pilih(x,["first","third"],s)


    [2,  4]

## 14.1 Contoh Soal dan Pembahasan

Contoh 1. Diberikan v=[4,8,15,16,23,42]. Tentukan v[-1], v[-2], v
tanpa elemen ke-2, elemen yang lebih besar dari 10, dan v[[1,1,6]].


\>v=[4,8,15,16,23,42];

\>v[-1], v[-2],


    42
    23

\>drop(v,2)


    [4,  15,  16,  23,  42]

\>v[nonzeros(v\>10)]


    [15,  16,  23,  42]

\>v[[1,1,6]]


    [4,  4,  42]

Pembahasan. Indeks negatif di EMT dihitung dari belakang (v[-1] adalah
elemen terakhir), berbeda dengan R yang membuang elemen. Untuk
membuang elemen ke-2 dipakai drop(v,2). Vektor logika tidak dapat
dipakai langsung sebagai indeks, sehingga diambil dulu posisi yang
bukan nol dengan nonzeros(). Indeks boleh berulang.


# 15. Tipe Data

EMT memiliki lebih banyak tipe data tetap dibandingkan R. Di R
terdapat vektor yang dapat bertambah panjang: Anda dapat membuat
vektor numerik kosong v lalu memberi nilai pada elemen v[17]. Hal ini
tidak mungkin dilakukan di EMT.


Cara berikut agak kurang efisien.


\>v=[]; for i=1 to 10000; v=v|i; end;


EMT akan membentuk vektor dengan v dan i yang ditambahkan pada stack,
lalu menyalin vektor tersebut kembali ke variabel global v.


Cara yang lebih efisien adalah mendefinisikan vektornya terlebih
dahulu.


\>v=zeros(10000); for i=1 to 10000; v[i]=i; end;


Untuk mengubah tipe data di EMT, Anda dapat menggunakan fungsi seperti
complex().


\>complex(1:4)


    [ 1+0i ,  2+0i ,  3+0i ,  4+0i  ]

Konversi ke string hanya dimungkinkan untuk tipe data dasar. Format
saat ini digunakan untuk penggabungan string sederhana. Namun terdapat
pula fungsi seperti print() atau frac().


Untuk vektor, Anda dapat dengan mudah menulis fungsi sendiri.


\>function tostr (v) ...


    s="[";
    loop 1 to length(v);
       s=s+print(v[#],2,0);
       if #<length(v) then s=s+","; endif;
    end;
    return s+"]";
    endfunction
</pre>
\>tostr(linspace(0,1,10))


    [0.00,0.10,0.20,0.30,0.40,0.50,0.60,0.70,0.80,0.90,1.00]

Untuk berkomunikasi dengan Maxima, tersedia fungsi convertmxm(), yang
juga dapat digunakan untuk memformat vektor sebagai keluaran.


\>convertmxm(1:10)


    [1,2,3,4,5,6,7,8,9,10]

Untuk Latex, perintah tex dapat digunakan untuk mendapatkan perintah
Latex.


\>tex(&[1,2,3])


    \left[ 1 , 2 , 3 \right] 

## 15.1 Contoh Soal dan Pembahasan

Contoh 1. Buatlah vektor kuadrat 1^2,...,1000^2 dengan cara yang
efisien, lalu hitung jumlahnya. Gunakan juga fungsi tostr() dari
bagian ini untuk mencetak vektor.


\>v=zeros(1000); for i=1 to 1000; v[i]=i^2; end;

\>cols(v), sum(v),


    1000
    333833500

\>tostr([1,2.5,3])


    [1.00,2.50,3.00]

Pembahasan. Vektor dibuat dengan zeros(1000) lebih dahulu lalu diisi,
sebab membangun vektor dengan v=v|i berulang-ulang menyalin seluruh
vektor pada setiap iterasi dan jauh lebih lambat. Jumlah kuadrat 1
sampai 1000 adalah 1000*1001*2001/6 = 333833500. Fungsi tostr mencetak
setiap elemen dengan 2 angka desimal.


# 16. Faktor dan Tabel

Pada pengantar R terdapat contoh yang menggunakan apa yang disebut
faktor (factor).


Berikut ini daftar wilayah (negara bagian dan teritori) dari 30 data.


\>austates = ["tas", "sa", "qld", "nsw", "nsw", "nt", "wa", "wa", ...  
\>   "qld", "vic", "nsw", "vic", "qld", "qld", "sa", "tas", ...  
\>   "sa", "nt", "wa", "vic", "qld", "nsw", "nsw", "wa", ...  
\>   "sa", "act", "nsw", "vic", "vic", "act"];


Misalkan kita memiliki pendapatan yang bersesuaian untuk setiap
wilayah.


\>incomes = [60, 49, 40, 61, 64, 60, 59, 54, 62, 69, 70, 42, 56, ...  
\>   61, 61, 61, 58, 51, 48, 65, 49, 49, 41, 48, 52, 46, ...  
\>   59, 46, 58, 43];


Sekarang kita ingin menghitung rata-rata pendapatan pada setiap
wilayah. Sebagai program statistika, R memiliki factor() dan tapply()
untuk keperluan ini.


EMT dapat melakukannya dengan mencari indeks wilayah pada daftar
wilayah yang unik.


\>auterr=sort(unique(austates)); f=indexofsorted(auterr,austates)


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

Pada tahap ini, kita dapat menulis fungsi perulangan sendiri untuk
menangani satu faktor saja.


Atau kita dapat meniru fungsi tapply() dengan cara berikut.


\>function map tappl (i; f$:call, cat, x) ...


    u=sort(unique(cat));
    f=indexof(u,cat);
    return f$(x[nonzeros(f==indexof(u,i))]);
    endfunction
</pre>
Cara ini agak kurang efisien, karena wilayah yang unik dihitung ulang
untuk setiap i, tetapi tetap berfungsi.


\>tappl(auterr,"mean",austates,incomes)


    [44.5,  57.3333333333,  55.5,  53.6,  55,  60.5,  56,  52.25]

Perhatikan bahwa fungsi ini bekerja untuk setiap vektor wilayah.


\>tappl(["act","nsw"],"mean",austates,incomes)


    [44.5,  57.3333333333]

Sekarang, paket statistika EMT mendefinisikan tabel seperti di R.
Fungsi readtable() dan writetable() dapat digunakan untuk masukan dan
keluaran.


Dengan demikian kita dapat mencetak rata-rata pendapatan pada setiap
wilayah dengan tampilan yang ramah.


\>writetable(tappl(auterr,"mean",austates,incomes),labc=auterr,wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

Kita juga dapat mencoba meniru perilaku R sepenuhnya.


Faktor sebaiknya disimpan dalam sebuah koleksi (collection) yang
memuat data, kategori (negara bagian dan teritori pada contoh kita).
Untuk EMT, kita tambahkan indeks yang sudah dihitung sebelumnya.


\>function makef (t) ...


    ## Data faktor
    ## Mengembalikan koleksi berisi data t, data unik, dan indeks.
    ## Lihat: tapply
    u=sort(unique(t));
    return {{t,u,indexofsorted(u,t)}};
    endfunction
</pre>
\>statef=makef(austates);


Sekarang elemen ketiga dari koleksi tersebut memuat indeksnya.


\>statef[3]


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

Sekarang kita dapat meniru tapply() dengan cara berikut. Fungsi ini
mengembalikan tabel berupa koleksi yang berisi data tabel dan judul
kolom.


\>function tapply (t:vector,tf,f$:call) ...


    ## Membuat tabel dari data dan faktor
    ## tf : keluaran makef()
    ## Lihat: makef
    uf=tf[2]; f=tf[3]; x=zeros(length(uf));
    for i=1 to length(uf);
       ind=nonzeros(f==i);
       if length(ind)==0 then x[i]=NAN;
       else x[i]=f$(t[ind]);
       endif;
    end;
    return {{x,uf}};
    endfunction
</pre>
Kita tidak menambahkan banyak pemeriksaan tipe di sini. Satu-satunya
pencegahan adalah untuk kategori (faktor) yang tidak memiliki data.
Namun seharusnya diperiksa pula kesesuaian panjang t dan kebenaran
koleksi tf.


Tabel ini dapat dicetak sebagai tabel dengan writetable().


\>writetable(tapply(incomes,statef,"mean"),wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

## 16.1 Contoh Soal dan Pembahasan

Contoh 1. Data nilai dikelompokkan berdasarkan kategori. Tentukan
indeks faktor dan rata-rata nilai tiap kategori dengan fungsi tappl
dari bagian ini.


\>wil=["a","b","a","c","b","a"]; nil=[10,20,30,40,50,60];

\>u=sort(unique(wil)); f=indexofsorted(u,wil)


    [1,  2,  1,  3,  2,  1]

\>tappl(u,"mean",wil,nil)


    [33.3333333333,  35,  40]

Pembahasan. Kategori unik terurut adalah a, b, c sehingga indeks tiap
data adalah 1, 2, 1, 3, 2, 1. Rata-rata kategori a adalah (10+30+60)/3
= 33.33, kategori b (20+50)/2 = 35, dan kategori c hanya satu data,
yaitu 40.


# 17. Larik (Array)

EMT hanya memiliki dua dimensi untuk larik (array). Tipe datanya
disebut matriks. Namun menulis fungsi untuk dimensi yang lebih tinggi,
atau pustaka C untuk itu, sebenarnya mudah dilakukan.


R memiliki lebih dari dua dimensi. Di R, larik adalah sebuah vektor
dengan bidang dimensi.


Di EMT, vektor adalah matriks dengan satu baris. Vektor dapat diubah
menjadi matriks dengan redim().


\>shortformat; X=redim(1:20,4,5)


            1         2         3         4         5 
            6         7         8         9        10 
           11        12        13        14        15 
           16        17        18        19        20 

Pengambilan baris dan kolom, atau submatriks, mirip dengan di R.


\>X[,2:3]


            2         3 
            7         8 
           12        13 
           17        18 

Di R, nilai dapat diberikan pada daftar indeks tertentu dari sebuah
vektor. Di EMT hal yang sama hanya dapat dilakukan dengan perulangan.


\>function setmatrixvalue (M, i, j, v) ...


    loop 1 to max(length(i),length(j),length(v))
       M[i{#},j{#}] = v{#};
    end;
    endfunction
</pre>
Kita perlihatkan hal ini untuk menunjukkan bahwa matriks diteruskan
secara referensi (by reference) di EMT. Jika Anda tidak ingin mengubah
matriks M yang asli, Anda perlu menyalinnya di dalam fungsi.


\>setmatrixvalue(X,1:3,3:-1:1,0); X,


            1         2         0         4         5 
            6         0         8         9        10 
            0        12        13        14        15 
           16        17        18        19        20 

Perkalian luar (outer product) di EMT hanya dapat dilakukan antara
vektor-vektor. Perkalian ini berlangsung otomatis karena bahasa
matriks. Satu vektor harus berupa vektor kolom dan yang lain berupa
vektor baris.


\>(1:5)\*(1:5)'


            1         2         3         4         5 
            2         4         6         8        10 
            3         6         9        12        15 
            4         8        12        16        20 
            5        10        15        20        25 

Pada PDF pengantar R terdapat contoh yang menghitung distribusi ab-cd
untuk a,b,c,d yang dipilih secara acak dari 0 sampai n. Penyelesaian
di R adalah membentuk matriks 4 dimensi lalu menjalankan table() di
atasnya.


Tentu saja hal ini dapat dicapai dengan perulangan. Tetapi perulangan
tidak efektif di EMT maupun R. Di EMT, kita dapat menulis perulangan
tersebut dalam bahasa C dan itulah penyelesaian tercepat.


Namun kita ingin meniru perilaku R. Untuk itu, kita perlu meratakan
(flatten) hasil kali ab dan membuat matriks ab-cd.


\>a=0:6; b=a'; p=flatten(a\*b); q=flatten(p-p'); ...  
\>   u=sort(unique(q)); f=getmultiplicities(u,q); ...  
\>   statplot(u,f,"h"):


![images/Aplikom7_sesuai_file-051.png](images/Aplikom7_sesuai_file-051.png)

Selain multiplisitas yang tepat, EMT dapat menghitung frekuensi pada
vektor.


\>getfrequencies(q,-50:10:50)


    [0,  23,  132,  316,  602,  801,  333,  141,  53,  0]

Cara yang paling mudah untuk menggambarnya sebagai distribusi adalah
sebagai berikut.


\>plot2d(q,distribution=11):


![images/Aplikom7_sesuai_file-052.png](images/Aplikom7_sesuai_file-052.png)

Namun kita juga dapat menghitung terlebih dahulu banyaknya data pada
interval yang dipilih. Tentu saja cara berikut juga menggunakan
getfrequencies() di dalamnya.


Karena fungsi histo() mengembalikan frekuensi, kita perlu
menskalakannya agar integral di bawah diagram batang sama dengan 1.


\>{x,y}=histo(q,v=-55:10:55); y=y/sum(y)/differences(x); ...  
\>   plot2d(x,y,\>bar,style="/"):


![images/Aplikom7_sesuai_file-053.png](images/Aplikom7_sesuai_file-053.png)

## 17.1 Contoh Soal dan Pembahasan

Contoh 1. Buat matriks X=redim(1:12,3,4). Tentukan X[2,3], kolom 2
sampai 3, dan rata-rata tiap baris. Hitung pula perkalian luar
(1:3)*(1:3)'.


\>X=redim(1:12,3,4); X[2,3],


    7

\>X[,2:3]


            2         3 
            6         7 
           10        11 

\>mean(X)


          2.5 
          6.5 
         10.5 

\>(1:3)\*(1:3)'


            1         2         3 
            2         4         6 
            3         6         9 

Pembahasan. redim(1:12,3,4) mengisi matriks 3x4 baris demi baris
sehingga X[2,3] = 7. X[,2:3] mengambil semua baris pada kolom 2 dan 3.
Perlu diingat bahwa mean() pada matriks menghitung rata-rata setiap
baris, bukan setiap kolom: 2.5, 6.5, dan 10.5. Perkalian vektor baris
dengan vektor kolom menghasilkan perkalian luar (tabel perkalian 3x3).


# 18. List

EMT memiliki dua jenis list. Yang pertama adalah list global yang
dapat diubah (mutable), dan yang kedua adalah tipe list yang tidak
dapat diubah (immutable). Di sini kita tidak membahas list global.


Tipe list yang tidak dapat diubah disebut koleksi (collection) di EMT.
Koleksi berperilaku seperti struktur (structure) di C, tetapi
elemen-elemennya hanya diberi nomor dan tidak diberi nama.


\>L={{"Fred","Flintstone",40,[1990,1992]}}


    Fred
    Flintstone
    40
    [1990,  1992]

Saat ini elemen-elemennya tidak memiliki nama, meskipun nama dapat
ditetapkan untuk keperluan khusus. Elemen diakses dengan nomor.


\>(L[4])[2]


    1992

## 18.1 Contoh Soal dan Pembahasan

Contoh 1. Simpan data seorang siswa (nama, umur, tiga nilai) dalam
koleksi, lalu ambil nilai kedua dan hitung rata-rata nilainya.


\>L={{"Ani",20,[80,90,85]}}


    Ani
    20
    [80,  90,  85]

\>(L[3])[2], mean(L[3]),


    90
    85

Pembahasan. Koleksi menyimpan elemen berbeda jenis dan diakses dengan
nomor: L[1] adalah nama, L[2] umur, dan L[3] vektor nilai. (L[3])[2]
mengambil elemen kedua dari vektor tersebut, yaitu 90, dan rata-rata
ketiga nilai adalah 85.


# 19. Input dan Output File (Membaca dan Menulis Data)

Anda sering kali ingin mengimpor matriks data dari sumber lain ke EMT.
Tutorial ini menjelaskan berbagai cara untuk melakukannya. Fungsi
sederhananya adalah writematrix() dan readmatrix().


Mari kita peragakan cara membaca dan menulis vektor bilangan real ke
sebuah file.


\>a=random(1,100); mean(a), dev(a),


    0.49362
    0.29258

Untuk menulis data ke file, kita gunakan fungsi writematrix().


Karena pengantar ini kemungkinan besar berada pada folder yang tidak
dapat Anda tulisi, kita tulis data tersebut ke folder home pengguna.
Untuk notebook sendiri hal ini tidak perlu, karena file data akan
ditulis pada folder yang sama.


\>filename="test.dat";


Sekarang kita tulis vektor kolom a' ke file. Hasilnya adalah satu
bilangan pada setiap baris file.


\>writematrix(a',filename);


Untuk membaca data, kita gunakan readmatrix().


\>a=readmatrix(filename)';


Lalu file tersebut kita hapus.


\>fileremove(filename);

\>mean(a), dev(a),


    0.49362
    0.29258

Fungsi writematrix() atau writetable() dapat dikonfigurasi untuk
bahasa lain.


Misalnya, jika Anda memakai sistem berbahasa Indonesia (pemisah
desimal berupa koma), Excel Anda memerlukan nilai dengan koma desimal
yang dipisahkan titik koma pada file csv (bawaannya adalah nilai yang
dipisahkan koma). File "test.csv" berikut seharusnya muncul pada
folder Anda saat ini.


\>filename="test.csv"; ...  
\>   writematrix(random(5,3),file=filename,separator=",");


Sekarang Anda dapat membuka file ini langsung dengan Excel berbahasa
Indonesia.


\>fileremove(filename);


Kadang kita memiliki string berisi token seperti berikut.


\>s1:="f m m f m m m f f f m m f";  ...  
\>   s2:="f f f m m f f";


Untuk memecah string tersebut menjadi token, kita definisikan vektor
token.


\>tok:=["f","m"]


    f
    m

Kemudian kita dapat menghitung berapa kali setiap token muncul dalam
string, dan memasukkan hasilnya ke dalam tabel.


\>M:=getmultiplicities(tok,strtokens(s1))\_ ...  
\>     getmultiplicities(tok,strtokens(s2));


Tulis tabel dengan judul kolom berupa token.


\>writetable(M,labc=tok,labr=1:2,wc=8)


                   f       m
           1       6       7
           2       5       2

Untuk keperluan statistika, EMT dapat membaca dan menulis tabel.


\>file="test.dat"; open(file,"w"); ...  
\>   writeln("A,B,C"); writematrix(random(3,3)); ...  
\>   close();


File tersebut berbentuk seperti berikut.


\>printfile(file)


    A,B,C
    0.7141620981058936,0.1093048692172923,0.9765795739410742
    0.5776887978909294,0.2776897510530562,0.6520226106149712
    0.8870268819841021,0.4431921502907447,0.942683341972569
    

Fungsi readtable() dalam bentuk paling sederhana dapat membaca file
ini dan mengembalikan koleksi yang berisi nilai dan baris judul.


\>L=readtable(file,\>list);


Koleksi ini dapat dicetak dengan writetable() ke notebook atau ke
sebuah file.


\>writetable(L,wc=10,dc=5)


             A         B         C
       0.71416    0.1093   0.97658
       0.57769   0.27769   0.65202
       0.88703   0.44319   0.94268

Matriks nilai merupakan elemen pertama dari L. Perhatikan bahwa mean()
di EMT menghitung rata-rata baris-baris sebuah matriks.


\>mean(L[1])


      0.60002 
      0.50247 
      0.75763 

## 19.1 Contoh Soal dan Pembahasan

Contoh 1. Tulis vektor a=[1.5,2.5,3.5] ke file satu angka per baris,
baca kembali, lalu hapus filenya.


\>a=[1.5,2.5,3.5]; filename="d.dat"; writematrix(a',filename);

\>b=readmatrix(filename)'


    [1.5,  2.5,  3.5]

\>fileremove(filename);


Pembahasan. writematrix(a',filename) menulis vektor kolom, yaitu satu
bilangan pada setiap baris file. readmatrix() membacanya sebagai
matriks kolom sehingga diberi tanda transpos agar kembali menjadi
vektor baris. fileremove() menghapus file sementara supaya tidak
tertinggal di folder kerja.


# 20. File CSV

Pertama, mari kita tulis sebuah matriks ke dalam file. Untuk
keluarannya, kita buat file pada folder kerja saat ini.


\>file="test.csv";  ...  
\>   M=random(3,3); writematrix(M,file);


Berikut ini isi file tersebut.


\>printfile(file)


    0.6828025118625786,0.49479983516875,0.1234475814239329
    0.05813120349363996,0.2664669759802953,0.2263083878141888
    0.3898776109049082,0.4826651150484266,0.698139657425634
    

File CSV ini dapat dibuka di Excel pada sistem berbahasa Inggris
dengan klik ganda. Jika Anda menerima file seperti ini pada sistem
berbahasa Jerman, Anda perlu mengimpor data ke Excel dengan
memperhatikan titik desimal.


Namun titik desimal juga merupakan format bawaan EMT. Anda dapat
membaca matriks dari file dengan readmatrix().


\>readmatrix(file)


       0.6828    0.4948   0.12345 
     0.058131   0.26647   0.22631 
      0.38988   0.48267   0.69814 

Beberapa matriks dapat ditulis ke dalam satu file. Perintah open()
dapat membuka file untuk ditulisi dengan parameter "w". Bawaannya
adalah "r" untuk membaca.


\>open(file,"w"); writematrix(M); writematrix(M'); close();


Matriks-matriks tersebut dipisahkan oleh baris kosong. Untuk
membacanya, buka file lalu panggil readmatrix() beberapa kali.


\>open(file); A=readmatrix(); B=readmatrix(); A==B, close();


            1         0         0 
            0         1         0 
            0         0         1 

Pada Excel atau spreadsheet sejenis, Anda dapat mengekspor matriks
sebagai CSV (comma separated values). Pada Excel 2007, gunakan "save
as" dan "other formats", lalu pilih "CSV". Pastikan tabel saat ini
hanya memuat data yang ingin Anda ekspor.


Berikut ini contohnya.


\>printfile("excel-data.csv.csv")


    0;1000;1000
    1;1051,271096;1072,508181
    2;1105,170918;1150,273799
    3;1161,834243;1233,67806
    4;1221,402758;1323,129812
    5;1284,025417;1419,067549
    6;1349,858808;1521,961556
    7;1419,067549;1632,31622
    8;1491,824698;1750,6725
    9;1568,312185;1877,610579
    10;1648,721271;2013,752707

Seperti terlihat, sistem berbahasa Jerman milik penulis menggunakan
titik koma sebagai pemisah dan koma sebagai tanda desimal. Hal ini
dapat diubah pada pengaturan sistem atau di Excel, tetapi tidak perlu
dilakukan untuk membaca matriks ke EMT.


Cara termudah untuk membaca file ini ke Euler adalah readmatrix().
Semua koma diganti dengan titik menggunakan parameter &gt;comma. Untuk
CSV berbahasa Inggris, parameter ini cukup dihilangkan.


\>M=readmatrix("excel-data.csv.csv",\>comma)


            0      1000      1000 
            1    1051.3    1072.5 
            2    1105.2    1150.3 
            3    1161.8    1233.7 
            4    1221.4    1323.1 
            5      1284    1419.1 
            6    1349.9      1522 
            7    1419.1    1632.3 
            8    1491.8    1750.7 
            9    1568.3    1877.6 
           10    1648.7    2013.8 

Mari kita gambar data ini.


\>plot2d(M'[1],M'[2:3],\>points,color=[red,green]'):


![images/Aplikom7_sesuai_file-054.png](images/Aplikom7_sesuai_file-054.png)

Terdapat cara yang lebih mendasar untuk membaca data dari file. Anda
dapat membuka file dan membaca bilangan baris demi baris. Fungsi
getvectorline() membaca bilangan dari satu baris data. Secara bawaan
fungsi ini mengharapkan titik desimal, tetapi dapat pula memakai koma
desimal jika Anda memanggil setdecimaldot(",") sebelum menggunakan
fungsi ini.


Fungsi berikut adalah contohnya. Fungsi ini berhenti pada akhir file
atau pada baris kosong.


\>function myload (file) ...


    open(file);
    M=[];
    repeat
       until eof();
       v=getvectorline(3);
       if length(v)>0 then M=M_v; else break; endif;
    end;
    return M;
    close(file);
    endfunction
</pre>
\>myload(file)


       0.6828    0.4948   0.12345 
     0.058131   0.26647   0.22631 
      0.38988   0.48267   0.69814 

Semua bilangan pada file tersebut juga dapat dibaca dengan
getvector().


\>open(file); v=getvector(10000); close(); redim(v[1:9],3,3)


       0.6828    0.4948   0.12345 
     0.058131   0.26647   0.22631 
      0.38988   0.48267   0.69814 

Dengan demikian sangat mudah untuk menyimpan sebuah vektor nilai, satu
nilai pada setiap baris, lalu membaca kembali vektor tersebut.


\>v=random(1000); mean(v)


    0.51109

\>writematrix(v',file); mean(readmatrix(file)')


    0.51109

## 20.1 Contoh Soal dan Pembahasan

Contoh 1. Simpan matriks M dan transposnya dalam satu file, baca
kembali keduanya, lalu periksa apakah A sama dengan M dan B sama
dengan M'.


\>file="test.csv"; M=[1,2,3;4,5,6];

\>open(file,"w"); writematrix(M); writematrix(M'); close();

\>open(file); A=readmatrix(); B=readmatrix(); close(); A==M, B==M',


            1         1         1 
            1         1         1 
            1         1 
            1         1 
            1         1 

Pembahasan. Dua matriks yang ditulis berurutan dipisahkan oleh sebuah
baris kosong, dan dua kali pemanggilan readmatrix() membacanya satu
per satu. Hasil perbandingan berupa matriks yang semuanya bernilai 1,
yang berarti isi file persis sama dengan matriks asal.


Contoh 2. Sebuah file CSV berbahasa Indonesia memakai titik koma
sebagai pemisah dan koma sebagai tanda desimal. Bagaimana membacanya?


\>open(file,"w"); writeln("1;2,5"); writeln("3;4,5"); close();

\>readmatrix(file,\>comma)


            1       2.5 
            3       4.5 

\>fileremove(file);


Pembahasan. Parameter &gt;comma membuat readmatrix() menganggap koma
sebagai tanda desimal, sehingga 2,5 terbaca sebagai 2.5.


# 21. Menggunakan Tabel

Tabel dapat digunakan untuk membaca atau menulis data numerik. Sebagai
contoh, kita tulis tabel beserta judul baris dan kolom ke dalam sebuah
file.


\>file="test.tab"; M=random(3,3);  ...  
\>   open(file,"w");  ...  
\>   writetable(M,separator=",",labc=["one","two","three"]);  ...  
\>   close(); ...  
\>   printfile(file)


    one,two,three
          0.22,      0.97,      0.51
          0.92,      0.01,      0.09
          0.81,      0.69,      0.52

File ini dapat diimpor ke Excel.


Untuk membaca file tersebut di EMT, kita gunakan readtable().


\>{M,headings}=readtable(file,\>clabs); ...  
\>   writetable(M,labc=headings)


           one       two     three
          0.22      0.97      0.51
          0.92      0.01      0.09
          0.81      0.69      0.52

## 21.1 Contoh Soal dan Pembahasan

Contoh 1. Tulis tabel bilangan dengan judul kolom ke file, lalu baca
kembali beserta judulnya.


\>file="test.tab"; M=[1,2;3,4];

\>open(file,"w"); writetable(M,separator=",",labc=["a","b"]); close();

\>{M2,h}=readtable(file,\>clabs); writetable(M2,labc=h)


             a         b
             1         2
             3         4

\>fileremove(file);


Pembahasan. writetable() menulis matriks beserta judul kolomnya, dan
readtable(file,&gt;clabs) mengembalikan dua hal: matriks nilai (M2) dan
vektor judul kolom (h). Keduanya dapat dicetak kembali dengan
writetable(M2,labc=h).


# 22. Menganalisis Satu Baris Data

Anda bahkan dapat mengevaluasi setiap baris secara manual. Misalkan
kita memiliki sebuah baris dengan format berikut.


\>line="2020-11-03,Tue,1'114.05"


    2020-11-03,Tue,1'114.05

Pertama, kita dapat memecah baris tersebut menjadi token.


\>vt=strtokens(line)


    2020-11-03
    Tue
    1'114.05

Kemudian kita dapat mengevaluasi setiap elemen baris dengan evaluasi
yang sesuai.


\>day(vt[1]),  ...  
\>   indexof(["mon","tue","wed","thu","fri","sat","sun"],tolower(vt[2])),  ...  
\>   strrepl(vt[3],"'","")()


    7.3816e+05
    2
    1114

Dengan ekspresi reguler (regular expression), hampir semua informasi
dapat diambil dari sebuah baris data.


Misalkan kita memiliki baris berikut dari sebuah dokumen HTML.


\>line="<tr\><td\>1145.45</td\><td\>5.6</td\><td\>-4.5</td\><tr\>"


    &lt;tr&gt;&lt;td&gt;1145.45&lt;/td&gt;&lt;td&gt;5.6&lt;/td&gt;&lt;td&gt;-4.5&lt;/td&gt;&lt;tr&gt;

Untuk mengambil data ini, kita gunakan ekspresi reguler yang mencari


 - tanda kurung penutup &gt;,  
 - sembarang string yang tidak memuat tanda kurung, dengan  

sub-kecocokan "(...)",


 - tanda kurung pembuka dan penutup, dengan solusi terpendek,


 - sekali lagi sembarang string yang tidak memuat tanda kurung,


 - dan sebuah tanda kurung pembuka &lt;.


Ekspresi reguler agak sulit dipelajari, tetapi sangat ampuh.


\>{pos,s,vt}=strxfind(line,"\>([^<\>]+)<.+?\>([^<\>]+)<");


Hasilnya adalah posisi kecocokan, string yang cocok, dan vektor string
untuk sub- kecocokan.


\>for k=1:length(vt); vt[k](), end;


    1145.5
    5.6

Berikut ini fungsi yang membaca semua item numerik di antara &lt;td&gt; dan
&lt;/td&gt;.


\>function readtd (line) ...


    v=[]; cp=0;
    repeat
       {pos,s,vt}=strxfind(line,"<td.*?>(.+?)</td>",cp);
       until pos==0;
       if length(vt)>0 then v=v|vt[1]; endif;
       cp=pos+strlen(s);
    end;
    return v;
    endfunction
</pre>
\>readtd(line+"<td\>non-numerical</td\>")


    1145.45
    5.6
    -4.5
    non-numerical

## 22.1 Contoh Soal dan Pembahasan

Contoh 1. Dari baris data "2021-05-10,Mon,2'500.75", pecah menjadi
token, ubah token ketiga menjadi bilangan, dan cari nomor hari pada
daftar nama hari.


\>line="2021-05-10,Mon,2'500.75";

\>vt=strtokens(line)


    2021-05-10
    Mon
    2'500.75

\>strrepl(vt[3],"'","")(),


    2500.8

\>indexof(["mon","tue","wed","thu","fri","sat","sun"],tolower(vt[2]))


    1

Pembahasan. strtokens() memecah baris pada tanda koma menjadi tiga
token. Token ketiga memuat tanda petik sebagai pemisah ribuan,
sehingga dihapus dengan strrepl() dan hasilnya dievaluasi menjadi
bilangan 2500.75 (tanda kurung () di akhir mengevaluasi string sebagai
ekspresi). Nama hari diubah ke huruf kecil lalu dicari posisinya: Mon
berada pada indeks 1.


# 23. Membaca dari Web

Sebuah situs web atau file dengan URL dapat dibuka di EMT dan dibaca
baris demi baris.


Pada contoh ini, kita membaca versi terbaru dari situs EMT. Kita
gunakan ekspresi reguler untuk mencari "Version ..." pada sebuah
judul.


\>function readversion () ...


    urlopen("http://www.euler-math-toolbox.de/Programs/Changes.html");
    repeat
      until urleof();
      s=urlgetline();
      k=strfind(s,"Version ",1);
      if k>0 then substring(s,k,strfind(s,"<",k)-1), break; endif;
    end;
    urlclose();
    endfunction
</pre>
\>readversion


    Version 2024-01-12

## 23.1 Contoh Soal dan Pembahasan

Contoh 1. Tulislah fungsi yang membuka sebuah halaman web, membaca
halamannya baris demi baris, dan menghitung banyaknya baris. Contoh di
bawah hanya berupa kerangka (tidak dijalankan karena memerlukan
koneksi internet dan alamat yang nyata); ganti ALAMAT dengan URL
halaman yang sesungguhnya. function countlines () ...
urlopen("ALAMAT"); c=0;   repeat     until urleof(); s=urlgetline();
c=c+1;   end;   urlclose(); return c; endfunction Pembahasan. Urutan
yang benar adalah: urlopen() membuka alamat, lalu dalam perulangan
urleof() dipakai sebagai syarat berhenti dan urlgetline() membaca satu
baris tiap iterasi, dan terakhir urlclose() menutup sambungan. Untuk
mengambil bagian tertentu dari baris, kerangka ini dapat digabung
dengan strfind() atau ekspresi reguler seperti pada fungsi readversion
di atas.


# 24. Input dan Output Variabel

Anda dapat menuliskan sebuah variabel dalam bentuk definisi Euler ke
sebuah file atau ke baris perintah.


\>writevar(pi,"mypi");


    mypi = 3.141592653589793;

Sebagai percobaan, kita buat sebuah file Euler pada folder kerja EMT.


\>file="test.e"; ...  
\>   writevar(random(2,2),"M",file); ...  
\>   printfile(file,3)


    M = [ ..
    0.315203430034356, 0.6637245390641436;
    0.131397853684061, 0.8061094635721782];

Sekarang kita dapat memuat file tersebut. File ini akan mendefinisikan
matriks M.


\>load(file); show M,


    M = 
       0.3152   0.66372 
       0.1314   0.80611 

Ngomong-ngomong, jika writevar() digunakan pada sebuah variabel,
fungsi ini akan mencetak definisi variabel tersebut beserta namanya.


\>writevar(M); writevar(inch$)


    M = [ ..
    0.315203430034356, 0.6637245390641436;
    0.131397853684061, 0.8061094635721782];
    inch$ = 0.0254;

Kita juga dapat membuka file baru atau menambahkan isi pada file yang
sudah ada. Pada contoh ini kita tambahkan pada file yang dibuat
sebelumnya.


\>open(file,"a"); ...  
\>   writevar(random(2,2),"M1"); ...  
\>   writevar(random(3,1),"M2"); ...  
\>   close();

\>load(file); show M1; show M2;


    M1 = 
      0.21663    0.9727 
      0.12114   0.44356 
    M2 = 
      0.48184 
      0.17485 
      0.19723 

Untuk menghapus file, gunakan fileremove().


\>fileremove(file);


Vektor baris pada sebuah file tidak memerlukan koma jika setiap
bilangan berada pada baris baru. Mari kita buat file seperti itu
dengan menulis setiap baris satu per satu menggunakan writeln().


\>open(file,"w"); writeln("M = ["); ...  
\>   for i=1 to 5; writeln(""+random()); end; ...  
\>   writeln("];"); close(); ...  
\>   printfile(file)


    M = [
    0.163905046849
    0.596682059913
    0.0521346882132
    0.360136078955
    0.754208663529
    ];

\>load(file); M


    [0.16391,  0.59668,  0.052135,  0.36014,  0.75421]

## 24.1 Contoh Soal dan Pembahasan

Contoh 1. Simpan sebuah matriks sebagai definisi variabel Euler ke
file, lalu muat kembali.


\>writevar(pi,"mypi");


    mypi = 3.141592653589793;

\>file="test.e"; writevar([1,2;3,4],"M2",file); load(file); M2


            1         2 
            3         4 

\>fileremove(file);


Pembahasan. writevar() menulis variabel dalam bentuk definisi Euler
(nama = nilai;). Jika diberi nama file, definisi itu disimpan di file,
dan load(file) mengeksekusinya sehingga variabel M2 terdefinisi
kembali di notebook. Cara ini praktis untuk menyimpan hasil
perhitungan antar sesi.


# 25. Analisis Data Statistika Tambahan

Bagian ini melengkapi notebook dengan analisis data statistika yang
disusun sendiri. Setiap analisis terdiri atas (1) uraian materi
(teori), (2) penyelesaian soal dengan EMT, dan (3) penjelasan hasil.
Data yang digunakan adalah file sample.csv, yang berisi hasil tes 200
siswa dengan enam kolom: female (1 = perempuan, 0 = laki-laki), read
(nilai membaca), write (nilai menulis), math (nilai matematika), hon
(1 = siswa berpredikat honors, 0 = bukan), dan femalexmath (hasil kali
female dan math). File sample.csv harus berada pada folder yang sama
dengan notebook ini.


Pertama, kita baca data dari file, lalu kita simpan kolom-kolom yang
diperlukan dalam bentuk vektor baris: gj (jenis kelamin), rd (nilai
membaca), mt (nilai matematika), dan hn (predikat honors).


\>{S,hs}=readtable("sample.csv.csv",\>clabs); hs,


    female
    read
    write
    math
    hon
    femalexmath

\>n=rows(S)


    200

\>mt=S[,4]'; rd=S[,2]'; gj=S[,1]'; hn=S[,5]';


## 25.1 Statistika Deskriptif Nilai Matematika

Uraian materi. Rata-rata sampel m adalah jumlah seluruh data dibagi
banyaknya data n. Simpangan baku sampel s adalah akar dari jumlah
kuadrat selisih data terhadap rata-rata, dibagi (n-1). Median adalah
nilai tengah data yang telah diurutkan. Koefisien variasi KV = s/m
dikali 100% mengukur besarnya penyebaran relatif terhadap rata-rata,
sehingga dapat dipakai untuk membandingkan data yang satuannya
berbeda.


Soal. Tentukan rata-rata, median, simpangan baku, nilai minimum, nilai
maksimum, dan koefisien variasi nilai matematika 200 siswa, kemudian
gambarlah histogramnya beserta kurva normal yang sesuai.


Penyelesaian dengan EMT.


\>mx=mean(mt), dx=dev(mt), median(mt), min(mt), max(mt)


    52.645
    9.3684
    52
    33
    75

\>kv=dx/mx\*100


    17.796

\>plot2d(mt,distribution=10,style="/"); plot2d("qnormal(x,mx,dx)",add=1,color=red):


![images/Aplikom7_sesuai_file-055.png](images/Aplikom7_sesuai_file-055.png)

\>boxplot(mt):


![images/Aplikom7_sesuai_file-056.png](images/Aplikom7_sesuai_file-056.png)

Penjelasan hasil. Rata-rata nilai matematika adalah 52,645 dan
mediannya 52, keduanya hampir sama sehingga sebaran data kira-kira
simetris. Simpangan baku sekitar 9,37 dengan koefisien variasi sekitar
17,8%, yang berarti penyebaran data tergolong sedang. Nilai berkisar
dari 33 sampai 75. Histogram mengikuti bentuk lonceng kurva normal,
dan diagram kotak tidak menunjukkan penyimpangan yang mencolok.


Berikutnya kita pisahkan nilai matematika berdasarkan jenis kelamin,
lalu menghitung ukuran statistikanya untuk masing-masing kelompok.


\>xp=mt[nonzeros(gj==1)]; xl=mt[nonzeros(gj==0)];

\>np=cols(xp), nl=cols(xl)


    109
    91

\>mp=mean(xp), dp=dev(xp), ml=mean(xl), dl=dev(xl)


    52.394
    9.151
    52.945
    9.6648

\>writetable((mp|dp)\_(ml|dl),labr=["Perempuan","Laki-laki"],labc=["Rata-rata","Simpangan"],wc=12,dc=2)


                   Rata-rata   Simpangan
       Perempuan       52.39        9.15
       Laki-laki       52.95        9.66

Penjelasan hasil. Terdapat 109 siswa perempuan dan 91 siswa laki-laki.
Rata-rata nilai matematika perempuan (52,39) dan laki-laki (52,95)
hanya berbeda sedikit, sedangkan penyebarannya juga hampir sama.
Apakah selisih kecil ini bermakna secara statistik akan diuji pada
bagian 25.3.


## 25.2 Selang Kepercayaan untuk Rata-rata

Uraian materi. Selang kepercayaan (1-alpha) untuk rata-rata populasi
mu, jika simpangan baku populasi tidak diketahui, dihitung dengan m -
t*s/sqrt(n) &lt; mu &lt; m + t*s/sqrt(n). Nilai t adalah kuantil
distribusi-t dengan derajat kebebasan (n-1) pada peluang 1-alpha/2.
Untuk tingkat kepercayaan 95% berlaku alpha=0,05, sehingga dipakai
kuantil 0,975.


Soal. Tentukan selang kepercayaan 95% untuk rata-rata nilai matematika
seluruh siswa.


Penyelesaian dengan EMT. Fungsi invtdis(p,n) memberikan kuantil
distribusi-t.


\>tq=invtdis(0.975,n-1)


    1.972

\>galat=tq\*dx/sqrt(n)


    1.3063

\>[mx-galat,mx+galat]


    [51.339,  53.951]

Penjelasan hasil. Dengan tingkat kepercayaan 95%, rata-rata nilai
matematika seluruh siswa berada di antara 51,34 dan 53,95. Artinya,
jika pengambilan sampel diulang berkali-kali, sekitar 95% selang yang
dibentuk dengan cara ini akan memuat rata-rata populasi yang
sebenarnya.


## 25.3 Uji-t Dua Sampel Bebas

Uraian materi. Uji-t dua sampel bebas dipakai untuk menguji apakah dua
kelompok memiliki rata-rata yang sama. Hipotesis nol H0: mu1 = mu2
melawan H1: mu1 tidak sama dengan mu2. Dengan asumsi variansi kedua
populasi sama, simpangan baku gabungan adalah sp = sqrt(((n1-1)*s1^2 +
(n2-1)*s2^2)/(n1+n2-2)), statistik ujinya t =
(m1-m2)/(sp*sqrt(1/n1+1/n2)) dengan derajat kebebasan n1+n2-2, dan
nilai-p = 2*(1-F(|t|)). H0 ditolak jika nilai-p kurang dari taraf
signifikansi 0,05.


Soal. Ujilah, pada taraf signifikansi 5%, apakah rata-rata nilai
matematika siswa perempuan berbeda dengan siswa laki-laki.


Penyelesaian dengan EMT. Fungsi tdis(x,n) adalah fungsi distribusi
kumulatif distribusi-t.


\>sp=sqrt(((np-1)\*dp^2+(nl-1)\*dl^2)/(np+nl-2))


    9.388

\>th=(mp-ml)/(sp\*sqrt(1/np+1/nl))


    -0.413

\>pval=2\*(1-tdis(abs(th),np+nl-2))


    0.68005

Penjelasan hasil. Statistik uji bernilai t = -0,413 dengan 198 derajat
kebebasan, dan nilai-p = 0,680. Karena nilai-p jauh lebih besar
daripada 0,05, H0 tidak ditolak. Jadi tidak ada bukti yang cukup bahwa
rata-rata nilai matematika siswa perempuan dan laki-laki berbeda;
selisih rata-rata sampel sebesar 0,55 poin kemungkinan hanya
disebabkan oleh variasi acak.


## 25.4 Regresi Linear dan Korelasi

Uraian materi. Regresi linear sederhana mencari garis y = a + b*x yang
meminimumkan jumlah kuadrat galat. Koefisien b = sxy/sxx dan a =
rata-rata y dikurangi b dikali rata-rata x. Koefisien korelasi Pearson
r bernilai antara -1 dan 1, yang mengukur kekuatan hubungan linear.
Kuadrat korelasi, r^2 (koefisien determinasi), adalah proporsi variasi
y yang dapat dijelaskan oleh x.


Soal. Tentukan persamaan garis regresi nilai matematika (y) terhadap
nilai membaca (x), koefisien korelasi dan koefisien determinasinya,
serta prediksi nilai matematika bagi siswa yang nilai membacanya 60.


Penyelesaian dengan EMT. Fungsi polyfit(x,y,1) mengembalikan [a,b],
yaitu konstanta dan kemiringan garis.


\>pr=polyfit(rd,mt,1)


    [21.038,  0.60515]

\>r=correl(rd,mt), r^2


    0.66228
    0.43861

\>evalpoly(60,pr)


    57.347

\>plot2d(rd,mt,\>points); plot2d("evalpoly(x,pr)",color=red,\>add):


![images/Aplikom7_sesuai_file-057.png](images/Aplikom7_sesuai_file-057.png)

Penjelasan hasil. Persamaan garis regresinya adalah y = 21,04 + 0,605
x. Setiap kenaikan satu poin nilai membaca diikuti kenaikan rata-rata
nilai matematika sekitar 0,61 poin. Koefisien korelasi r = 0,662
menunjukkan hubungan linear positif yang cukup kuat, dan r^2 = 0,439
berarti sekitar 43,9% variasi nilai matematika dapat dijelaskan oleh
nilai membaca. Siswa dengan nilai membaca 60 diprediksi memperoleh
nilai matematika sekitar 57,35. Perlu diingat bahwa korelasi tidak
menunjukkan hubungan sebab-akibat.


## 25.5 Uji Khi-Kuadrat untuk Independensi

Uraian materi. Uji khi-kuadrat untuk independensi menguji apakah dua
variabel kategorik saling bebas. H0: kedua variabel saling bebas.
Frekuensi harapan setiap sel adalah E = (jumlah baris x jumlah
kolom)/N. Statistik ujinya adalah jumlah dari (O-E)^2/E atas semua
sel, yang mendekati distribusi khi-kuadrat dengan derajat kebebasan
(banyak baris - 1) x (banyak kolom - 1). H0 ditolak jika nilai-p,
yaitu peluang ekor atas chicdis(statistik,dk), kurang dari taraf
signifikansi.


Soal. Ujilah pada taraf signifikansi 5% apakah predikat honors
bergantung pada jenis kelamin siswa.


Penyelesaian dengan EMT. Pertama kita susun tabel kontingensi dari
data, kemudian menghitung tabel harapan dan statistik ujinya.


\>A=[sum((gj==0)\*(hn==0)),sum((gj==0)\*(hn==1));sum((gj==1)\*(hn==0)),sum((gj==1)\*(hn==1))];

\>writetable(A,wc=10,labr=["Laki-laki","Perempuan"],labc=["Biasa","Honors"])


                   Biasa    Honors
     Laki-laki        74        17
     Perempuan        77        32

\>E=expectedtable(A); writetable(E,wc=10,dc=2,labr=["Laki-laki","Perempuan"],labc=["Biasa","Honors"])


                   Biasa    Honors
     Laki-laki     68.71      22.3
     Perempuan      82.3     26.71

\>chi2=sum(sum((A-E)^2/E)')


    3.0562

\>pk=chicdis(chi2,1)


    0.08043

Penjelasan hasil. Statistik uji khi-kuadrat bernilai 3,056 dengan
derajat kebebasan 1, dan nilai-p = 0,080. Karena nilai-p lebih besar
daripada 0,05, H0 tidak ditolak pada taraf signifikansi 5%; jadi belum
ada bukti yang cukup bahwa predikat honors bergantung pada jenis
kelamin. Meskipun demikian, nilai-p tersebut cukup dekat dengan 0,05:
proporsi siswa honors pada perempuan (32 dari 109, sekitar 29,4%)
lebih tinggi daripada laki-laki (17 dari 91, sekitar 18,7%), sehingga
pengamatan dengan data yang lebih banyak masih layak dilakukan.


## 25.6 Distribusi Normal sebagai Model Data

Uraian materi. Jika peubah acak X berdistribusi normal dengan
rata-rata mu dan simpangan baku sigma, maka peluang P(X &gt; a) = 1 -
normaldis(a,mu,sigma). Dengan mengganti mu dan sigma dengan rata-rata
dan simpangan baku sampel, kita dapat memperkirakan peluang tersebut,
lalu membandingkannya dengan proporsi data yang sebenarnya (proporsi
empiris) untuk menilai apakah model normal cocok.


Soal. Berapa peluang seorang siswa memperoleh nilai matematika lebih
dari 60? Bandingkan hasil model normal dengan proporsi pada data.


Penyelesaian dengan EMT.


\>pn=1-normaldis(60,mx,dx)


    0.2162

\>pe=sum(mt\>60)/n


    0.22

Penjelasan hasil. Menurut model normal, peluang nilai matematika lebih
dari 60 adalah sekitar 21,6%, sedangkan pada data terdapat 44 dari 200
siswa (22,0%). Kedua nilai sangat berdekatan, sehingga distribusi
normal merupakan model yang baik untuk nilai matematika pada data ini.
Hasil ini sejalan dengan bentuk histogram pada bagian 25.1.


## 25.7 Kesimpulan

Dari data nilai 200 siswa dapat disimpulkan: (1) rata-rata nilai
matematika sekitar 52,6 dengan selang kepercayaan 95% antara 51,3 dan
54,0; (2) tidak ada perbedaan rata-rata nilai matematika yang bermakna
antara siswa perempuan dan laki-laki; (3) nilai membaca berkorelasi
positif cukup kuat dengan nilai matematika (r = 0,66); (4) predikat
honors belum terbukti bergantung pada jenis kelamin pada taraf 5%,
tetapi nilai-p-nya mendekati batas tersebut; dan (5) distribusi normal
cocok sebagai model nilai matematika.


Catatan. Semua perintah pada notebook ini dapat dijalankan ulang
dengan menekan ENTER pada setiap perintah. Bagian simulasi akan
memberikan hasil yang sedikit berbeda setiap kali dijalankan,
sedangkan analisis data pada bagian 25 selalu memberikan hasil yang
sama karena memakai data tetap dari sample.csv.


## 25.8 Contoh Soal dan Pembahasan Tambahan

Contoh 1. Dengan data nilai matematika di atas (variabel mx, dx, dan n
sudah terdefinisi pada bagian ini), tentukan selang kepercayaan 99%
untuk rata-rata nilai matematika dan bandingkan dengan selang 95% pada
25.2.


\>tq=invtdis(0.995,n-1)


    2.6008

\>galat=tq\*dx/sqrt(n)


    1.7229

\>[mx-galat,mx+galat]


    [50.922,  54.368]

Pembahasan. Untuk tingkat kepercayaan 99% dipakai kuantil 0.995, yang
lebih besar daripada kuantil 0.975, sehingga selangnya lebih lebar:
kira-kira 50.92 sampai 54.37, dibandingkan 51.34 sampai 53.95 pada
tingkat 95%. Tingkat kepercayaan yang lebih tinggi harus dibayar
dengan ketelitian yang lebih rendah.


Contoh 2. Dengan model normal untuk nilai matematika, hitung peluang
nilai berada di antara 45 dan 60. Kemudian, karena 49 dari 200 siswa
berpredikat honors (lihat 25.5), tentukan selang kepercayaan Clopper-
Pearson 95% bagi proporsi honors.


\>normaldis(60,mx,dx)-normaldis(45,mx,dx)


    0.57656

\>clopperpearson(49,200)


    [0.18708,  0.31064]

Pembahasan. Menurut model normal, sekitar 57.7% siswa memperoleh nilai
matematika antara 45 dan 60. Proporsi honors pada sampel adalah 49/200
= 24.5%, dan dengan kepercayaan 95% proporsi honors di seluruh
populasi diperkirakan berada antara sekitar 18.7% dan 31.1%.


