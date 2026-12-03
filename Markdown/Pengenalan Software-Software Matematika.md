# Tugas Aplikasi Komputer 1
Nama: Dea Putri Nugraheni (25030630019)


# Daftar Software Aplikasi Pembelajaran Matematika

1. MATLAB (mathworks.com)  [Komersial] - CAS: Sesuai; Analisis
Numerik:     Sangat Sesuai; Statistika: Sesuai; Geometri: Tidak
Sesuai; Optimisasi:     Sesuai; Pend. Matematika: Sesuai; Pengalaman:
Menguasai


2. Wolfram Mathematica (wolfram.com/mathematica)  [Komersial] - CAS:
Sangat Sesuai; Analisis Numerik: Sesuai; Statistika: Sesuai; Geometri:
Sesuai; Optimisasi: Sesuai; Pend. Matematika: Sesuai; Pengalaman:
Sudah tahu, belum menggunakan


3. IBM SPSS Statistics (ibm.com/products/spss-statistics)  [Komersial]
-     CAS: Tidak Sesuai; Analisis Numerik: Tidak Sesuai; Statistika:
Sangat     Sesuai; Geometri: Tidak Sesuai; Optimisasi: Tidak Sesuai;
Pend.     Matematika: Sesuai; Pengalaman: Sudah tahu, belum
menggunakan


4. Maple (maplesoft.com)  [Komersial] - CAS: Sangat Sesuai; Analisis
Numerik: Sesuai; Statistika: Sesuai; Geometri: Sesuai; Optimisasi:
Tidak Sesuai; Pend. Matematika: Sesuai; Pengalaman: Sudah tahu, belum
menggunakan


5. GeoGebra (geogebra.org)  [Gratis] - CAS: Sesuai; Analisis Numerik:
Tidak Sesuai; Statistika: Sesuai; Geometri: Sangat Sesuai; Optimisasi:
Tidak Sesuai; Pend. Matematika: Sangat Sesuai; Pengalaman: Menguasai


6. Desmos (desmos.com)  [Gratis] - CAS: Tidak Sesuai; Analisis
Numerik:     Sesuai; Statistika: Tidak Sesuai; Geometri: Sesuai;
Optimisasi: Tidak     Sesuai; Pend. Matematika: Sangat Sesuai;
Pengalaman: Menguasai


7. Photomath (photomath.com)  [Gratis] - CAS: Tidak Sesuai; Analisis
Numerik: Sesuai; Statistika: Tidak Sesuai; Geometri: Tidak Sesuai;
Optimisasi: Tidak Sesuai; Pend. Matematika: Sesuai; Pengalaman:
Menguasai


8. GNU Octave (octave.org)  [Open Source] - CAS: Tidak Sesuai;
Analisis     Numerik: Sangat Sesuai; Statistika: Sesuai; Geometri:
Tidak Sesuai;     Optimisasi: Sesuai; Pend. Matematika: Sesuai;
Pengalaman: Menguasai


9. Python (NumPy/SciPy) (python.org)  [Open Source] - CAS: Sesuai;
Analisis Numerik: Sangat Sesuai; Statistika: Sesuai; Geometri: Sesuai;
Optimisasi: Sesuai; Pend. Matematika: Sesuai; Pengalaman: Menguasai


10. SageMath (sagemath.org)  [Open Source] - CAS: Sangat Sesuai;
Analisis     Numerik: Sesuai; Statistika: Sesuai; Geometri: Sesuai;
Optimisasi:     Tidak Sesuai; Pend. Matematika: Sesuai; Pengalaman:
Baru tahu


11. Maxima (maxima.sourceforge.io)  [Open Source] - CAS: Sangat
Sesuai;     Analisis Numerik: Sesuai; Statistika: Tidak Sesuai;
Geometri: Tidak     Sesuai; Optimisasi: Tidak Sesuai; Pend.
Matematika: Sesuai;     Pengalaman: Menguasai


12. R (r-project.org)  [Open Source] - CAS: Tidak Sesuai; Analisis
Numerik: Sesuai; Statistika: Sangat Sesuai; Geometri: Tidak Sesuai;
Optimisasi: Sesuai; Pend. Matematika: Sesuai; Pengalaman: Menguasai


Untuk grafik di bawah ini, kesesuaian diberi skor: Sangat Sesuai = 3,
Sesuai = 2, Tidak Sesuai = 1 (kolom: CAS, Analisis Numerik,
Statistika, Geometri, Optimisasi, Pend. Matematika).


\>names=["MATLAB","Mathematica","SPSS","Maple","GeoGebra","Desmos", ...  
\>     "Photomath","Octave","Python","SageMath","Maxima","R"];

\>kategori=["CAS","Numerik","Statistika","Geometri","Optimisasi","Pend.Mat"];

\>A=[2,3,2,1,2,2; ...  
\>      3,2,2,2,2,2; ...  
\>      1,1,3,1,1,2; ...  
\>      3,2,2,2,1,2; ...  
\>      2,1,2,3,1,3; ...  
\>      1,2,1,2,1,3; ...  
\>      1,2,1,1,1,2; ...  
\>      1,3,2,1,2,2; ...  
\>      2,3,2,2,2,2; ...  
\>      3,2,2,2,1,2; ...  
\>      3,2,1,1,1,2; ...  
\>      1,2,3,1,2,2];

\>total=sum(A)'


    [12,  13,  9,  12,  12,  10,  8,  11,  13,  12,  10,  11]

\>kode=["MATL","Math","SPSS","Mapl","GeoG","Desm", ...  
\>     "Phot","Octa","Pyth","Sage","Maxi","R"];

\>aspect(1.75); columnsplot(total,kode); title("Total Skor Kesesuaian Software"):


![images/TugasAplikom1_Dea_command_comment%20(4)-001.png](images/TugasAplikom1_Dea_command_comment%20(4)-001.png)

\>rata=(sum(A')/rows(A))'


    [1.91667,  2.08333,  1.91667,  1.58333,  1.41667,  2.16667]

\>aspect(1.75); columnsplot(rata,kategori); title("Rata-rata Skor per Kategori"):


![images/TugasAplikom1_Dea_command_comment%20(4)-002.png](images/TugasAplikom1_Dea_command_comment%20(4)-002.png)

Kode: MATL = MATLAB, Math = Mathematica, SPSS = IBM SPSS Statistics,
Mapl = Maple, GeoG = GeoGebra, Desm = Desmos, Phot = Photomath, Octa =
GNU Octave, Pyth = Python, Sage = SageMath, Maxi = Maxima, R = R.
Tabel skor ditampilkan dengan perintah writetable.


\>writetable(A,labr=kode,labc=kategori);


                     CAS   Numerik Statistika  Geometri Optimisasi  Pend.Mat
          MATL         2         3          2         1          2         2
          Math         3         2          2         2          2         2
          SPSS         1         1          3         1          1         2
          Mapl         3         2          2         2          1         2
          GeoG         2         1          2         3          1         3
          Desm         1         2          1         2          1         3
          Phot         1         2          1         1          1         2
          Octa         1         3          2         1          2         2
          Pyth         2         3          2         2          2         2
          Sage         3         2          2         2          1         2
          Maxi         3         2          1         1          1         2
             R         1         2          3         1          2         2

Pengalaman penggunaan: 1 = Menguasai, 0 = belum menguasai.


\>menguasai=[1,0,0,0,1,1,1,1,1,0,1,1];

\>sum(menguasai)


    8

\>names[nonzeros(menguasai)]


    MATLAB
    GeoGebra
    Desmos
    Photomath
    Octave
    Python
    Maxima
    R

# Profil Singkat dan Sejarah Software

MATLAB: Dikembangkan oleh Cleve Moler dan dikomersialkan melalui MathWorks
    pada tahun 1984 di Amerika Serikat. Dibuat untuk memudahkan mahasiswa
    dan peneliti melakukan komputasi numerik tanpa bahasa pemrograman
    tingkat rendah.


Wolfram Mathematica: Dikembangkan oleh Stephen Wolfram dan dirilis tahun
    1988 di Amerika Serikat untuk menggabungkan komputasi simbolik,
    numerik, visualisasi, dan pemrograman.


IBM SPSS Statistics: Dikembangkan tahun 1968 di Stanford University,
    Amerika Serikat, oleh Norman H. Nie, C. Hadlai Hull, dan Dale H. Bent
    untuk analisis data statistik.


Maple: Mulai dikembangkan pada awal 1980-an di University of Waterloo,
    Kanada, untuk menyediakan sistem aljabar komputer bagi pendidikan dan
    penelitian.


GeoGebra: Dikembangkan oleh Markus Hohenwarter pada tahun 2002 di
    University of Salzburg, Austria, untuk menggabungkan geometri dinamis
    dan aljabar komputer.


Desmos: Didirikan oleh Eli Luberoff pada tahun 2011 di Amerika Serikat
    sebagai kalkulator grafik web gratis yang mudah diakses.


Photomath: Dibuat oleh Damir Sabol dan diluncurkan tahun 2014 di Zagreb,
    Kroasia, untuk membantu siswa memahami langkah penyelesaian soal
    matematika melalui pemindaian.


GNU Octave: Dikembangkan oleh John W. Eaton sekitar tahun 1988 sebagai
    alternatif open-source yang kompatibel dengan sintaks MATLAB.


Python: Diciptakan oleh Guido van Rossum pada tahun 1991 di Belanda dan
    berkembang menjadi platform komputasi matematika ilmiah yang dominan.


SageMath: Dikembangkan oleh William Stein pada tahun 2005 di Amerika
    Serikat sebagai alternatif open-source yang mengintegrasikan berbagai
    paket matematika ke dalam satu antarmuka berbasis Python.


Maxima: Berasal dari proyek Macsyma yang dimulai di MIT, Amerika Serikat,
    pada akhir 1960-an untuk komputasi aljabar simbolik murni.


R: Dikembangkan oleh Ross Ihaka dan Robert Gentleman di University of
    Auckland, Selandia Baru, pada tahun 1993 sebagai perangkat lunak open-
    source khusus statistika dan analisis data.


# Struktur Analisis Software Matematika

## GeoGebra

Sejarah (Who, Where, When): Dikembangkan oleh Markus Hohenwarter pada
    tahun 2002 di University of Salzburg, Austria.
Kegunaan (What, Why): Digunakan untuk memvisualisasikan pembelajaran
    geometri, aljabar, statistika, kalkulus, dan program linear ke dalam
    satu platform yang terintegrasi agar konsep abstrak mudah dipahami.
Cara Kerja (How): Menghubungkan tampilan aljabar dan tampilan grafik
    secara dinamis; perubahan pada fungsi di satu panel akan memperbarui
    panel lainnya secara otomatis.
Evaluasi: Sangat efektif untuk eksplorasi matematika interaktif, khususnya
    dalam memplot kurva dua dimensi, merender permukaan multivariabel,
    serta memvisualisasikan daerah penyelesaian yang memenuhi kendala
    dalam masalah program linear.


## MATLAB

Sejarah (Who, Where, When): Dikembangkan oleh Cleve Moler (MathWorks) pada
    tahun 1984 di Amerika Serikat.
Kegunaan (What, Why): Komputasi numerik berkinerja tinggi, simulasi
    sistem, dan pemodelan matematika kompleks untuk menghindari
    pemrograman tingkat rendah.
Cara Kerja (How): Mengeksekusi perintah berbasis array atau matriks
    sebagai struktur data dasar melalui interpreter khusus dan berbagai
    toolbox tambahan.
Evaluasi: Pilihan utama untuk standar industri dan simulasi komputasi
    berat, walau memiliki batasan aksesibilitas akibat biaya lisensi
    komersial.


## Wolfram Mathematica

Sejarah (Who, Where, When): Dirilis oleh Stephen Wolfram pada tahun 1988
    di Amerika Serikat.
Kegunaan (What, Why): Mengerjakan komputasi matematis simbolik tingkat
    lanjut, pemodelan data, dan visualisasi algoritma yang rumit.
Cara Kerja (How): Menggunakan bahasa pemrograman fungsional proprietari
    (Wolfram Language) yang memproses ekspresi matematika dalam format
    notebook interaktif.
Evaluasi: Ekosistem yang luar biasa kuat untuk kalkulus murni dan aljabar
    abstrak, namun memiliki kurva pembelajaran bahasa pemrograman yang
    cukup curam.


## IBM SPSS Statistics

Sejarah (Who, Where, When): Diciptakan oleh Norman H. Nie, C. Hadlai Hull,
    dan Dale H. Bent pada tahun 1968 di Stanford University, Amerika
    Serikat.
Kegunaan (What, Why): Melakukan pengolahan data statistik, riset ilmu
    sosial, dan pengujian hipotesis (uji-t, ANOVA, regresi) tanpa perlu
    menulis kode rumit.
Cara Kerja (How): Beroperasi melalui antarmuka grafis (GUI) interaktif
    berupa spreadsheet data yang didukung oleh menu dropdown analisis.
Evaluasi: Memudahkan peneliti non-programmer dalam analisis statistik,
    meskipun kurang fleksibel untuk pemodelan matematis murni.


## Maple

Sejarah (Who, Where, When): Dikembangkan oleh tim riset di University of
    Waterloo, Kanada, pada awal 1980-an.
Kegunaan (What, Why): Menyediakan sistem aljabar komputer (CAS) untuk
    menyederhanakan ekspresi aljabar dan memecahkan persamaan diferensial.
Cara Kerja (How): Menerima input matematika dalam notasi standar melalui
    worksheet dan mengembalikannya dalam bentuk analitik.
Evaluasi: Sangat andal untuk keperluan akademis terkait kalkulus, tetapi
    kalah populer di bidang komputasi numerik dibandingkan MATLAB atau
    Python.


## Desmos

Sejarah (Who, Where, When): Didirikan oleh Eli Luberoff pada tahun 2011 di
    Amerika Serikat.
Kegunaan (What, Why): Sebagai kalkulator grafik interaktif gratis yang
    mudah diakses untuk menggambar fungsi dan mengeksplorasi hubungan
    antar variabel matematika.
Cara Kerja (How): Merender persamaan matematis menjadi grafik secara
    langsung di dalam peramban web (browser) tanpa instalasi.
Evaluasi: Sangat cocok untuk eksplorasi matematika dasar hingga menengah
    dengan antarmuka yang sangat responsif dan intuitif bagi siswa sekolah
    dan mahasiswa.


## Photomath

Sejarah (Who, Where, When): Diluncurkan oleh Damir Sabol pada tahun 2014
    di Zagreb, Kroasia.
Kegunaan (What, Why): Membantu siswa memeriksa jawaban dan memahami
    penjabaran solusi langkah demi langkah secara mandiri.
Cara Kerja (How): Memanfaatkan kamera ponsel dan teknologi Optical
    Character Recognition (OCR) untuk membaca persamaan, lalu mesin
    aljabarnya menyelesaikan soal tersebut.
Evaluasi: Sangat praktis sebagai alat bantu evaluasi cepat, namun rentan
    disalahgunakan untuk menyalin jawaban tanpa memahami konsep dasarnya.


## GNU Octave

Sejarah (Who, Where, When): Dikembangkan oleh John W. Eaton mulai tahun
    1988 sebagai proyek open-source.
Kegunaan (What, Why): Menyediakan alternatif gratis untuk komputasi
    numerik dan pemrograman ilmiah yang serupa dengan MATLAB.
Cara Kerja (How): Membaca dan mengeksekusi skrip berformat matriks
    menggunakan interpreter baris perintah atau GUI sederhana.
Evaluasi: Solusi terbaik bagi mahasiswa yang memerlukan fungsionalitas
    numerik setara MATLAB tanpa membebani biaya lisensi perangkat lunak
    komersial.


## Python (NumPy, SciPy, SymPy)

Sejarah (Who, Where, When): Diciptakan oleh Guido van Rossum pada tahun
    1991 di Belanda.
Kegunaan (What, Why): Memfasilitasi berbagai komputasi matematis mulai
    dari operasi matriks, fungsi statistik, hingga kalkulus simbolik dalam
    satu bahasa serbaguna.
Cara Kerja (How): Memuat pustaka pihak ketiga (seperti NumPy untuk numerik
    atau SymPy untuk simbolik) ke dalam skrip Python untuk dieksekusi oleh
    mesin.
Evaluasi: Perangkat lunak paling fleksibel yang menjembatani matematika
    komputasi murni dengan ilmu data, kecerdasan buatan, dan pengembangan
    aplikasi.


## SageMath

Sejarah (Who, Where, When): Dikembangkan oleh William Stein pada tahun
    2005 di Amerika Serikat.
Kegunaan (What, Why): Menciptakan alternatif open-source tunggal yang
    kompetitif terhadap Mathematica dan Maple dengan menyatukan berbagai
    pustaka perangkat lunak bebas.
Cara Kerja (How): Menggunakan Python sebagai bahasa antarmuka utama untuk
    mengendalikan perangkat lunak komputasi di baliknya (seperti Maxima,
    R, dan GAP).
Evaluasi: Sangat komprehensif untuk penelitian lanjutan karena merangkum
    ratusan alat khusus ke dalam satu lingkungan kerja yang dapat diakses
    melalui browser.


## Maxima

Sejarah (Who, Where, When): Turunan sistem Macsyma dari MIT yang
    dikembangkan pada akhir 1960-an di Amerika Serikat.
Kegunaan (What, Why): Memecahkan persoalan komputasi aljabar simbolik,
    diferensiasi, integrasi, manipulasi polinom, dan mencari solusi eksak
    sebuah persamaan.
Cara Kerja (How): Mengolah aturan matematis dan algoritma manipulasi
    simbol menggunakan bahasa berbasis Lisp untuk menghasilkan jawaban
    tanpa pembulatan numerik.
Evaluasi: Mesin CAS open-source yang sangat andal; performanya menjadi
    optimal saat diintegrasikan dengan perangkat lunak front-end seperti
    Euler Math Toolbox (EMT) untuk memperkaya analisis fungsional.


## R

Sejarah (Who, Where, When): Dikembangkan oleh Ross Ihaka dan Robert
    Gentleman di University of Auckland, Selandia Baru, pada tahun 1993.
Kegunaan (What, Why): Menganalisis data, memanipulasi dataset besar, dan
    membuat representasi grafik statistik yang berkualitas untuk publikasi
    riset.
Cara Kerja (How): Memproses baris perintah scripting yang mengoperasikan
    tipe data bervektor dan data frame di dalam RStudio atau antarmuka R
    konvensional.
Evaluasi: Standar emas di kalangan ahli statistik akademik. R menawarkan
    pustaka analisis probabilitas, visualisasi, dan matematika komputasi
    yang sangat melimpah secara gratis.


# Kesimpulan

Berdasarkan hasil identifikasi dan kajian ini, terbukti bahwa setiap
    perangkat lunak memiliki karakteristik dan sasaran operasional yang
    berbeda. Software seperti GeoGebra, Desmos, dan Photomath lebih
    berorientasi pada pendidikan dan visualisasi interaktif yang intuitif.
    GeoGebra terbukti sangat krusial dalam perkuliahan untuk merender
    kurva multivariabel dan menganalisis daerah kelayakan dalam persoalan
    optimisasi atau program linear.


Selain alat pembelajaran, terdapat ekosistem komputasi saintifik seperti
    MATLAB, GNU Octave, dan Python yang unggul dalam pemrosesan numerik
    berkinerja tinggi, serta Mathematica, Maple, dan Maxima yang memimpin
    domain komputasi simbolik dan aljabar abstrak (CAS). Pemanfaatan
    Maxima melalui integrasi Euler Math Toolbox dan penggunaan bahasa R
    telah membuktikan efisiensi analisis matematis dan pengolahan
    statistika tanpa bergantung pada lisensi komersial. Pada akhirnya,
    tidak ada satu pun software tunggal yang dapat menjawab seluruh
    kompleksitas ranah matematika; kemampuan menguasai kombinasi berbagai
    perangkat lunak dan menempatkannya sesuai konteks penyelesaian masalah
    adalah kunci utama dalam kompetensi matematika komputasi modern.


