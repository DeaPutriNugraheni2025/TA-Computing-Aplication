# ALJABAR DENGAN EMT
NAMA  : DEA PUTRI NUGRAHENI (25030630019)


## EMT untuk Komputasi Aljabar

Pada bagian ini, fokus utama adalah bagaimana EMT digunakan untuk
menuliskan dan menyederhanakan bentuk aljabar secara langsung. Operasi
seperti perkalian suku, penjumlahan suku sejenis, ekspansi,
faktorisasi, dan penyederhanaan pecahan aljabar dapat dikerjakan
dengan perintah yang cukup ringkas. Perhatikan bahwa penulisan
variabel, pangkat, tanda kurung, serta operator perkalian tetap harus
mengikuti sintaks EMT.


Pada perhitungan simbolik, awalan $&amp; digunakan ketika kita ingin EMT
menampilkan proses atau hasil dalam bentuk simbolik yang lebih mudah
dibaca. Dengan demikian, latihan pada bagian ini tidak hanya bertujuan
memperoleh jawaban akhir, tetapi juga membiasakan Anda menerjemahkan
bentuk matematika ke dalam perintah EMT.


## CHECKLIST TROUBLESHOOTING SEBELUM RUNNING

1. Pastikan baris perintah diawali &gt;.


2. Jalankan baris definisi variabel sebelum memanggil variabel
tersebut.


3. Periksa tanda kurung, operator *, /, ^, dan tanda koma atau titik
koma.


4. Pastikan nama fungsi yang dipanggil sama dengan nama fungsi buatan
sebelumnya.


5. Untuk soal simbolik, letakkan latex: pada baris komentar tersendiri
dan beri jarak satu baris.


6. Untuk hasil simbolik yang ingin ditampilkan, gunakan pola &gt;$&amp;...


7. Saat memakai matriks, perhatikan perbedaan operasi elemen (*) dan
perkalian matriks (.).


8. Saat memakai bilangan kompleks, definisikan variabel kompleks
sebelum operasi lanjutan.


9. Saat memakai fungsi bercabang, periksa kembali kondisi dan batas
setiap cabang.


10. Kerjakan satu blok secara berurutan agar variabel yang diperlukan
sudah tersedia. divide(f(x), g(x), x) mengembalikan kombinasi dua ruas
bertipe [hasil hitung sejati, modulus (sisa) bagi] secara
konsisten[cite: 5]. Jadi, hasil baginya adalah


$$x^2+2ix-4i+2$$

dan sisanya adalah


$$-6-2i$$## Contoh-Contoh Dasar Penggunaan EMT

Berikut adalah contoh penyederhanaan bentuk aljabar:


$$7x^{-2}y^4\times -5x^2y^{-9}$$\> $&7\*x^(-2)\*y^4\*-5\*x^2\*y^(-9)


$$-\frac{35}{y^5}$$Dan ini adalah contoh lain dari penjabaran (ekspansi) aljabar:


$$(6x^{-3}+y^5)(-7x^2-y^{-9})$$\>$&showev('expand((6\*x^(-3)+y^5)\*(-7\*x^2-y^(-9))))


$${\it expand}\left(\left(-\frac{1}{y^9}-7\,x^2\right)\,\left(y^5+  \frac{6}{x^3}\right)\right)=-7\,x^2\,y^5-\frac{1}{y^4}-\frac{6}{x^3  \,y^9}-\frac{42}{x}$$## Baris Perintah (The Command Line)

Dalam EMT, satu baris perintah (command line) bisa diisi satu atau
beberapa instruksi sekaligus. Setiap perintah dipisahkan menggunakan
tanda koma (,) atau titik koma (;). Menambahkan titik koma di akhir
perintah akan menyembunyikan hasil perhitungan dari layar, sedangkan
koma di akhir baris tidak wajib ditulis.


Contoh di bawah ini menunjukkan cara melakukan perhitungan matematika,
menampilkan outputnya, serta mendefinisikan variabel:


\>r:=5; h:=4; pi\*r^2\*h/3


    104.71975512

Setiap perintah pada baris yang sama wajib dipisahkan dengan spasi.
Pada contoh di bawah, EMT akan menampilkan kedua hasilnya secara
berurutan.


\>pi\*3\*r\*h, %+3\*pi\*r\*h // Ingat tanda % menyatakan hasil perhitungan terakhir sebelumnya


    188.495559215
    376.991118431

Proses eksekusi perintah mengikuti urutan Anda menekan ENTER. Nilai
variabel akan otomatis berubah setiap kali Anda mengeksekusi baris
yang memuat definisi terbarunya.[cite: 5].


\>x := 5;

\>x := sin(x) // nilai sinus (x dalam radian)


    -0.958924274663

\>x := sin(x)


    -0.818574144462

Gunakan tanda tiga titik (“...”) untuk melanjutkan perintah ke baris
berikutnya. Semua baris yang terhubung ini akan selalu dijalankan
secara bersamaan.


\>x := 1.7; ...  
\>   x := (x+2/x)/2, x := (x+2/x)/2, x := (x+2/x)/2, 


    1.43823529412
    1.41441417058
    1.4142135766

Tanda “...” berfungsi merapikan baris perintah yang panjang. Kombinasi
tombol Ctrl+Return digunakan untuk memotong baris pada posisi kursor,
sedangkan Ctrl+Backspace untuk menyatukannya kembali.


Penyembunyian (folding) perintah multi-baris dapat dilakukan via
Ctrl+L, sehingga baris berikutnya hanya tampil saat blok tersebut
diakses. Penguncian tampilan blok multi-baris juga bisa diterapkan
dengan mengawali baris pertama menggunakan kode “%+ ”.


\>%+ x=4+9; ...  
\>    // Baris ini tidak akan terlihat setelah kursor keluar dari baris ini


Baris yang diawali dengan tanda “%%” akan disembunyikan secara penuh
dari layar.


    10604499373

EMT mendukung eksekusi struktur perulangan (loops) secara langsung
pada baris perintah, baik yang disusun dalam satu kesatuan baris
maupun beberapa baris.


\>x=4; for i=1 to 5; x := (x+2/x)/2, end; // menghitung akar 2


    2.25
    1.56944444444
    1.42189036382
    1.41423428594
    1.41421356252

Penulisan struktur perulangan dalam bentuk multi-baris lebih
disarankan demi keterbacaan kode, selama diakhiri dengan simbol “
...”.


\>x := 1.9; // komentar ditulis di sini sebelum ...  
\>   repeat xnew:=(x+2/x)/2; until xnew~=x; ...  
\>      x := xnew; ...  
\>   end; ...  
\>   x,


    1.41421356237

Pengkondisian logika (if-then) juga dapat diterapkan.


\>if E^pi\>pi^E; then "Yakin!", endif;


    Yakin!

Eksekusi perhitungan dapat dilakukan dari posisi kursor mana pun pada
baris perintah terkait. Navigasi cepat antarbaris dapat memanfaatkan
tombol panah atas atau bawah.


EMT menyediakan penyorotan (highlighting) otomatis pada pasangan tanda
kurung guna mempermudah analisis fungsi bersarang. Informasi bantuan
terkait argumen dari fungsi yang sedang diketik juga tersedia pada
baris status (status line) di bagian bawah jendela.


\>sqrt(sin(30°)/cos(10°))


    0.712540038133

Gunakan tombol F1 untuk membuka menu Bantuan (Help) dan mencari
informasi fungsi yang Anda butuhkan. Anda juga bisa mengeklik ganda
(double click) pada nama perintah di baris perintah untuk melihat
panduannya. Silakan coba klik ganda fungsi exp di bawah ini.


\>exp(log(2.9))


    2.9

Anda juga bisa melakukan Copy (Ctrl+C) dan Paste (Ctrl+V). Cukup blok
bagian fungsi atau tanda kurung menggunakan mouse atau kombinasi
tombol Shift + Panah.


## Sintaks Dasar (Basic Syntax)

EMT sudah mendukung fungsi-fungsi matematika standar. Perlu diingat
bahwa fungsi trigonometri secara default bekerja dalam satuan radian.
Untuk menggunakan derajat, tambahkan simbol derajat via tombol F7 atau
gunakan fungsi rad(x). Sedangkan untuk menghitung akar kuadrat, Anda
bisa menggunakan sqrt() atau format pangkat x^(1/2).


Gunakan operator “:=” atau “=” untuk menetapkan nilai variabel.
Sebaiknya pilih “:=” agar perintah tampak lebih tegas dan jelas.
Penambahan spasi tidak akan memengaruhi hasil perhitungan, tetapi
sangat berguna untuk menjaga kerapian kode Anda.


\>g:=9.70; t:=1.5; 1/2\*g\*t^2


    10.9125

Karena EMT menggunakan sintaks pemrograman terstruktur, ekspresi
kompleks seperti berikut:


$$e^2 \cdot \left( \frac{1}{3+4 \log(0.6)}+\frac{1}{7} \right)$$Pastikan Anda menempatkan tanda kurung dengan benar dan memakai tanda
“/” saat melakukan pembagian. Catatan penting: gunakan huruf kapital
“E” untuk menyatakan konstanta bilangan natural (Euler).


\>E^5\*(1/(3+2\*log(0.6))+1/4)


    112.12199359

Evaluasi pecahan bersusun seperti:


$$E^5 \left( \frac{1}{3 + 2 \log(0{,}6)} + \frac{1}{4} \right)$$Pastikan Anda memasang tanda kurung secara tepat untuk mengelompokkan
perhitungan. Untuk menggunakan konstanta pi, ketik secara eksplisit
sebagai “pi”.


\>((1/2 + 1/5 + 1) / (1/3 + 1/2))^2 \* pi


    13.0740519872

Secara default, EMT menyajikan hasil hitungan numerik dalam format
floating point hingga 12 digit akurasi. Gunakan karakter “%” untuk
memanggil kembali hasil perhitungan terakhir, dan manfaatkan fungsi
khusus apabila Anda ingin mengubah bentuk tampilannya (misalnya
menjadi pecahan).


\>1/4+1/9, fraction %


    0.361111111111
    13/36

Apabila ragu dengan tingkat prioritas operasi matematika pada ekspresi
yang panjang, gunakan saja tanda kurung tambahan. EMT siap membantu
Anda memastikan tiap pasangan kurung sudah sesuai melalui fitur
sorotan otomatis saat diketik.


\>(cos(pi/3)+1)^2\*(sin(pi/3)+1)^2


    7.83461431703

Beberapa operator matematika yang didukung oleh EMT antara lain:


 +, - (Penjumlahan dan pengurangan)  
 *, / (Perkalian dan pembagian)  
 . (Perkalian matriks / dot product)  
 ^ atau ** (Perpangkatan)  
 ! (Faktorial)  

Daftar fungsi matematika standar:  sin, cos, tan, atan, asin, acos,
rad, deg


 log (berlaku sebagai ln), exp, log10, sqrt, logbase


 bin, logbin, logfac, mod, floor, ceil, round, abs, sign


 conj, re, im, arg, real, complex


 beta, betai, gamma, complexgamma, dll[cite: 5].


\>ln(E^2), arctan(tan(0.9))


    2
    0.9

\>sin(10°)


    0.173648177667

Pemahaman akan hierarki eksekusi menjadi kunci utama, mengingat EMT
mengolah eksponensial bertingkat seperti 2^3^4 secara spesifik.
Penggunaan tanda kurung wajib diterapkan untuk menjamin akurasi
kalkulasi (misalnya, (2^3)^4 berlainan nilai dengan 2^(3^4)).


\>2^3, (2^3)^4, 2^(3^4)


    8
    4096
    2.41785163923e+24

## Bilangan Real (Real Numbers)

Secara umum, EMT menyimpan dan memproses data dalam bentuk bilangan
real berformat standar IEEE yang memiliki keakuratan sampai 16 digit
desimal.


Bilangan real adalah himpunan semua bilangan yang dapat
merepresentasikan titik-titik kontinu pada garis bilangan, mencakup
gabungan dari bilangan rasional (seperti $5$, $-1/2$, $0.75$) dan
bilangan irasional (seperti $\pi$, $\sqrt{2}$). Dalam konteks
komputasi menggunakan Euler Math Toolbox (EMT), bilangan real
digunakan sebagai basis untuk evaluasi numerik, perhitungan fungsi,
dan pencarian akar persamaan yang tidak melibatkan domain kompleks.


\>longest 1/4


                       0.25 

Bilangan disimpan menggunakan 8 byte memori.


\>printdual(1/4)


    1.0000000000000000000000000000000000000000000000000000*2^-2

\>printhex(1/4)


    4.0000000000000*16^-1

## LATIHAN SOAL

Soal 1:  Operasi dasar pada bilangan real mematuhi hierarki
perhitungan aritmatika.


Hitung nilai dari $3.5^2 - \frac{4}{7} + \sqrt{16}$.


\>3.5^2-4/7+sqrt(16)


    15.6785714286

Soal 2: Fungsi trigonometri pada bilangan real dievaluasi menggunakan
ukuran sudut dalam radian.


Tentukan nilai dari $\sin(\frac{\pi}{3}) + \cos(\frac{\pi}{4})$.


\>sin(pi/3)+cos(pi/4)


    1.57313218497

Penjelasan: Sintaks ini mengevaluasi fungsi sinus dan kosinus pada
konstanta pi bawaan EMT, menghasilkan output berupa bilangan real
desimal sekitar $1.5731$.


Soal 3: Persamaan linear satu variabel dengan koefisien real selalu
memiliki maksimal satu solusi real.


Tentukan nilai $x$ yang memenuhi $5x - 12 = 18$.


\>&solve("5\*x - 12 = 18", x)


    
                                      []
    

Penjelasan: Fungsi solve memanipulasi aljabar secara simbolik dan
mengembalikan nilai $x = 6$, yang merupakan himpunan penyelesaian real
dari persamaan tersebut.


Soal 4: Fungsi eksponensial natural $e^x$ dan logaritma natural
$\ln(x)$ terdefinisi untuk domain real tertentu ($x &gt; 0$ untuk
logaritma).


Hitung nilai dari $e^2 + \ln(10)$.


\>exp(2) + log(10)


    9.69164119192

Penjelasan: EMT menggunakan exp() untuk $e^x$ dan log() untuk
logaritma natural, menjumlahkan kedua konstanta irasional ini menjadi
angka desimal real.


Soal 5:  Persamaan kuadrat $ax^2 + bx + c = 0$ memiliki akar real jika
nilai diskriminannya ($b^2 - 4ac$) bernilai positif atau nol.


Tentukan akar-akar dari $x^2 - 5x + 6 = 0$.


\>&solve("x^2-5\*x+6=0", x)


    
                                      []
    

Persamaan kuadrat $ax^2 + bx + c = 0$ memiliki akar real jika nilai
diskriminannya ($b^2 - 4ac$) bernilai positif atau nol.


Tentukan akar-akar dari $x^2 - 5x + 6 = 0$. ** String (Teks)


String adalah tipe data yang terdiri dari urutan karakter, mencakup
huruf, angka, spasi, maupun simbol, yang diperlakukan murni sebagai
teks dan bukan nilai matematis. Dalam Euler Math Toolbox (EMT), string
selalu diapit oleh tanda kutip ganda (seperti "Teks") dan sering
digunakan untuk memberikan label pada grafik, merangkai pesan
informasi, atau mendefinisikan persamaan matematika sebagai objek
statis agar tidak langsung dieksekusi oleh mesin numerik sebelum
waktunya. Untuk mendefinisikan teks (string), selalu tempatkan tanda
kutip dua (“...”) di awal dan di akhir tulisan.


\>"Sebuah string bisa berisi apa saja."


    Sebuah string bisa berisi apa saja.

Gunakan operator "+" atau "|" untuk menggabungkan string. Angka akan
otomatis dikonversi menjadi teks saat disambungkan dengan string[cite:
5].


\>"Luas lingkaran dengan jari-jari " + 2 + " cm adalah " + pi\*6 + " cm^2."


    Luas lingkaran dengan jari-jari 2 cm adalah 18.8495559215 cm^2.

Fungsi print() menawarkan kontrol tampilan ekstra, termasuk pembatasan
digit desimal dan jarak antar angka (padding).


\>"Rasio Emas (Golden Ratio) : " + print((1+sqrt(5))/1,3,0)


    Rasio Emas (Golden Ratio) : 3.236

Output fungsi dapat disembunyikan dari layar melalui indikator khusus
"none" (berguna dalam rutinitas pemrograman)[cite: 5].


\>none


Evaluasi dapat dilakukan secara langsung dengan merujuk ekspresi teks,
yang akan mengonversi teks numerik menjadi bilangan real yang dapat
dikalkulasi.


\>"134.6"()


    134.6

Gunakan tanda kurung siku [...] untuk membuat array (vektor) kumpulan
teks.


\>v:=["ariiq","bara","zidane"]


    ariiq
    bara
    zidane

Vektor string juga dapat disatukan layaknya teks biasa menggunakan
operator |.


\>w:=[none]; w|v|v


    ariiq
    bara
    zidane
    ariiq
    bara
    zidane

EMT mendukung format teks UTF-8 Unicode, yang dipanggil menggunakan
awalan u"..." dikombinasikan dengan kode entitas HTML standar[cite:
5].


\>u"&alpha; = " +35 + u"&deg;" // pdfLaTeX mungkin gagal menampilkan secara benar


    α = 35°

I


Entitas HTML juga dapat dituliskan secara langsung dalam baris
komentar sebagai alternatif cepat untuk pencetakan simbol matematika.


Konversi string unicode menjadi angka kode array didukung melalui
perintah strtochar(), sementara perintah chartoutf() mengubah nilai
kode array kembali menjadi string Unicode[cite: 5].


\>v=strtochar(u"&Auml; adalah huruf Jerman")


    [196,  32,  97,  100,  97,  108,  97,  104,  32,  104,  117,  114,
    117,  102,  32,  74,  101,  114,  109,  97,  110]

\>v[1]=strtochar(u"&Uuml;")[1]; chartoutf(v)


    Ü adalah huruf Jerman

Penerjemahan parameter variabel berisi entitas kode menjadi simbol
didukung menggunakan fungsi utf() atau secara langsung.


\>s="Kita memiliki &alpha;=&beta;."; utf(s) // pdfLaTeX mungkin gagal menampilkan secara benar


    Kita memiliki α=β.

\>u"&#196;hnliches"


    Ähnliches

## LATIHAN SOAL

Soal 1: Penggabungan Teks (Concatenation)


\>"Kalkulus" | "Lanjut"


    KalkulusLanjut

Penjelasan: EMT menggunakan simbol pipa (|) untuk menyambung string.
Output yang dihasilkan adalah teks tunggal "Kalkulus Lanjut".


Soal 2: Menghitung Panjang String


\>strlen("Aljabar Linear")


    14

Penjelasan: Fungsi strlen membaca urutan string tersebut dan
mengembalikan bilangan real numerik 14, yang merepresentasikan total
huruf beserta satu karakter spasi di tengahnya.


Soal 3: String sebagai Penyimpan Persamaan


\>fungsi1 = "3\*x^2-7"


    3*x^2-7

Penjelasan: Variabel fungsi1 kini menampung teks "3*x^2 - 7". String
ini siap disisipkan ke dalam perintah seperti solve atau plot2d tanpa
memicu peringatan variabel tidak ditemukan.


Soal 4: Mengubah Teks Menjadi Huruf Kapital


\>toupper("Matematika")


    MATEMATIKA

Penjelasan: Fungsi toupper membaca setiap karakter dalam string dan
mengonversi huruf kecil menjadi huruf besar, sehingga menghasilkan
output berupa string baru "MATEMATIKA".


Soal 5: Konversi Numerik ke String


\>"Nilainya adalah: " | (15\*3)


    Nilainya adalah: 45

Penjelasan: Tanda kurung memastikan perkalian dieksekusi terlebih
dahulu menjadi angka 45, lalu operator pipa mengubahnya menjadi string
dan merangkainya dengan teks depan menjadi "Nilainya adalah: 45".


## Nilai Boolean

Nilai boolean adalah tipe data logika yang hanya memiliki dua
kemungkinan keadaan, yaitu Benar (True) atau Salah (False). Dalam
Euler Math Toolbox (EMT), nilai boolean direpresentasikan secara
numerik di mana angka 1 berarti True dan angka 0 berarti False. Tipe
data ini digunakan untuk mengevaluasi kebenaran sebuah persamaan,
perbandingan matematis, dan operasi logika.


\>2<1, "mangga"<"nanas"


    0
    1

Mirip dengan sintaks pemrograman keluarga bahasa C, operator logika
gabungan mencakup &amp;&amp; (AND) dan || (OR).


\>2<E && E<3


    1

Operator ini juga berskala matriks dan memproses array elemen per
elemen.


\>(1:10)\>5, nonzeros(%)


    [0,  0,  0,  0,  0,  1,  1,  1,  1,  1]
    [6,  7,  8,  9,  10]

Perintah nonzeros() secara cerdas merujuk elemen matriks berdasarkan
nilai logika (bukan berdasarkan indeks posisi). Pada contoh di bawah,
ia memilih rentang anggota array N yang memiliki nilai
isprime(N)=1[cite: 5].


\>N=2|3:2:150 // N berisi elemen 2 dan bilangan2 ganjil dari 3 s.d. 99


    [2,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29,
    31,  33,  35,  37,  39,  41,  43,  45,  47,  49,  51,  53,  55,  57,
    59,  61,  63,  65,  67,  69,  71,  73,  75,  77,  79,  81,  83,  85,
    87,  89,  91,  93,  95,  97,  99,  101,  103,  105,  107,  109,  111,
    113,  115,  117,  119,  121,  123,  125,  127,  129,  131,  133,  135,
    137,  139,  141,  143,  145,  147,  149]

\>N[nonzeros(isprime(N))] //pilih anggota2 N yang kelipatan bilangan prima


    [2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47,
    53,  59,  61,  67,  71,  73,  79,  83,  89,  97,  101,  103,  107,
    109,  113,  127,  131,  137,  139,  149]

## LATIHAN SOAL

Soal 1: Uji Kesamaan (Equality)


Periksa apakah hasil dari $\sqrt{144}$ persis sama dengan $12$.


\>sqrt(144)==12


    1

Penjelasan Output: EMT akan mengevaluasi akar kuadrat dari 144
terlebih dahulu, lalu membandingkannya dengan 12. Karena nilainya
sama, output yang dihasilkan adalah 1 (True).


Soal 2: Operator Ketidaksamaan (Inequality)


Buktikan kebenaran pernyataan matematis bahwa pecahan $1/3$ tidak sama
dengan desimal $0.33$.


\>1/3 != 0.33


    1

Penjelasan: Karena pecahan $1/3$ memiliki desimal berulang tak
terhingga yang secara presisi lebih besar dari 0.33, kondisi
ketidaksamaan ini bernilai benar. EMT mengeluarkan output 1 (True).


Soal 3: Logika Konjungsi (AND)


Uji apakah $15 &gt; 10$ dan $5 &lt; 8$ terjadi secara bersamaan.


\>(15 \> 10) && (5 < 8)


    1

Penjelasan: EMT mengevaluasi kedua kurung. Karena ruas kiri (True) dan
ruas kanan (True) keduanya benar, operasi konjungsi ini menghasilkan
nilai akhir 1 (True).


Soal 4: Logika Disjungsi (OR)


Uji apakah $2 + 2 = 5$ atau $10 \geq 10$.


\>(2+2==5) || (10\>=10)


    1

Penjelasan: Meskipun pernyataan pertama bernilai False (0), pernyataan
kedua bernilai True (1). Karena menggunakan OR, hasil akhirnya tetap 1
(True).


Soal 5: Logika Negasi (NOT)


Tentukan nilai kebalikan dari pernyataan $7 &lt; 2$.


\>!(7 < 2)


    1

Penjelasan: Kondisi asal $7 &lt; 2$ bernilai False (0). Tanda seru di
depannya meniadakan hasil tersebut sehingga memutarnya menjadi 1
(True).


## Format Output

Format output (pengaturan tampilan hasil) merujuk pada cara sebuah
perangkat lunak matematika menyajikan angka hasil komputasi kepada
pengguna. Dalam Euler Math Toolbox (EMT), meskipun perhitungan secara
internal selalu dilakukan menggunakan tingkat presisi floating-point
yang tinggi, Anda dapat mengubah tampilan luar angka tersebut—misalnya
menjadi bentuk pecahan biasa, membatasi jumlah digit desimal, atau
menampilkan angka dengan presisi maksimal—sesuai dengan kebutuhan
analisis tanpa mengubah nilai matematis aslinya. EMT menerapkan format
tampilan standar 12 digit secara default. Anda dapat menggunakan
perintah defformat untuk mengatur format bawaan ini.


\>defformat; pi


    3.14159265359

Format IEEE menyimpan data menggunakan sekitar 16 digit presisi
desimal ganda (double precision). Panggil semua digit kalkulasi ini
secara eksplisit menggunakan longestformat atau operator singkat
longest[cite: 5].


\>longest pi


          3.141592653589793 

\>printhex(pi)


    3.243F6A8885A30*16^0

Modifikasi pengaturan jumlah digit menggunakan perintah format().


\>format(14,4); 1/4, pi, sin(1)


           0.2500 
           3.1416 
           0.8415 

\>format(14); 1/4


    0.25

Untuk penampilan array angka acak, pengaturan singkat seperti
shortestformat, shortformat, dan longformat tersedia[cite: 5].


\>shortestformat; random(3,9)


      0.66    0.2   0.89   0.28   0.53   0.31   0.44    0.3   0.28 
      0.88   0.27    0.7   0.22   0.45   0.31   0.91   0.19   0.46 
     0.095    0.6   0.43   0.73   0.47   0.32   0.53    0.5   0.17 

Skalar secara global diformat pada presisi (12), atau dapat
dikustomisasi dengan setscalarformat(x).


\>setscalarformat(4); pi


    3.142

\>longestformat; pi


    3.141592653589793

Referensi opsi format output EMT meliputi: shortestformat,
shortformat, longformat, longestformat, format(panjang,digit),
goodformat(panjang), fracformat(panjang), dan defformat. Akurasi
selalu 16 angka di balik layar, perubahan ini murni visualisasi di
layar Anda[cite: 5].


\>longestformat; pi,


    3.141592653589793

\>format(10,5); pi


      3.14159 

\>defformat; // default


Terapkan perlakuan format khusus per ekspresi (bukan mengubah opsi
umum) dengan menambahkan nama format sebelum fungsi.


\>longest pi^2/2


          4.934802200544679 

\>fraction 1+2/2+1/3+2/4


    17/6

Karena semua proses floating point EMT dilakukan dalam format biner,
pergeseran angka presisi rendah bisa muncul pada skala hitungan
sub-desimal 1e-16 (akibat akumulasi rounding-off error standar
IEEE)[cite: 5].


\>longest 0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


     -1.110223024625157e-16 

EMT akan mereduksi sisa kecil ini sebagai 0 murni pada format umum
demi efisiensi baca.


\>0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


    0

## LATIHAN SOAL

Soal 1: Format Pecahan (Fraction Format)


Ubah pengaturan format menjadi pecahan, lalu hitung hasil dari $0.75 +
0.125$.


\>fracformat(); 0.75+0.125


    7/8

Penjelasan: Perintah fracformat() menginstruksikan EMT untuk mencari
aproksimasi pecahan terdekat. Hasil penjumlahannya (0.875) akan
ditampilkan dengan output berupa teks pecahan 7/8.


Soal 2: Format Desimal Panjang (Long Format)


Tampilkan nilai konstanta $\pi$ dalam format panjang.


\>longformat(); pi


    3.14159265359

Penjelasan: Perintah longformat() memperluas tampilan desimal.
Konstanta pi bawaan EMT yang biasanya tampil lebih ringkas kini akan
dievaluasi dan ditampilkan sebagai 3.14159265359.


Soal 3: Format Presisi Maksimal (Longest Format)


Tampilkan nilai dari eksponensial $e^1$ dengan presisi maksimal.


\>longestformat(); exp(1)


    2.718281828459045

Penjelasan: Dengan longestformat(), EMT memaksa mesin untuk
menampilkan setiap angka di belakang koma yang tersimpan di RAM.
Output-nya menjadi sangat detail, yaitu 2.718281828459045.


Soal 4: Format Pendek (Short Format)


Hitung akar kuadrat dari 2 dengan format pendek.


\>shortformat(); sqrt(2)


    1.4142

Penjelasan: EMT akan memotong/membulatkan tampilan secara visual(bukan
membulatkan nilainya di memori) menjadi sekitar 1.4142.


Soal 5: Mengembalikan ke Format Bawaan (Default Format)


Kembalikan format, lalu hitung rasio $10/3$


\>defformat(); 10/3


    3.33333333333

Penjelasan: Fungsi defformat() (singkatan dari default format)
me-reset semua aturan tampilan ke pengaturan awal EMT. Hasil pembagian
kemudian akan ditampilkan secara standar menjadi 3.33333333333.


## Ekspresi

Ekspresi matematika adalah kombinasi dari angka, variabel, konstanta,
dan operator operasi matematis yang disusun berdasarkan aturan aljabar
untuk dievaluasi menjadi sebuah nilai tunggal. Dalam Euler Math
Toolbox (EMT), ekspresi dapat dievaluasi secara langsung dalam bentuk
komputasi numerik, maupun dimanipulasi bentuk aljabarnya (seperti
dijabarkan atau disederhanakan) menggunakan bantuan mesin simbolik
Maxima.


Nilai string bisa dialihfungsikan sebagai memori yang menampung rumus
perhitungan matematika (ekspresi). Ekspresi bisa dipanggil dengan
operator penutup (), mengikuti fungsi preseden. Sangat disarankan
menamai ekspresi dengan awalan "f", seperti fx atau fxy.


\>r:=3; fx:="pi\*r^2"; longest fx()


          28.27433388230814 

Substitusi sementara nilai pada ekspresi juga bisa dilakukan dengan
parameter penugasan, seperti a=-1.


\>fx:="a\*sin(x)^2"; fx(4,a=-1)


    -0.572750016904

Penting: Sebuah ekspresi selalu mereferensi pada nilai
parameter/variabel tingkat global. Ini perlu dipertimbangkan matang
saat memanggil ekspresi berulang-ulang di dalam fungsi tertutup
(lokal) guna menghindari inkonsistensi keluaran komputasi[cite: 5].


\>at:=3; function f(expr,x,at) := expr(x); ...  
\>   f("at\*x^2",3,5) // menghitung 4\*3^2 bukan 5\*3^2


    27

Agar parameter internal digunakan dan menimpa variabel global,
pastikan fungsi dipanggil menggunakan struktur at=nama_parameter[cite:
5].


\>at:=3; function f(expr,x,a) := expr(x,at=a); ...  
\>   f("at\*x^2",3,5)


    45

\>at:=3; function f(expr,x) := expr(x); ...  
\>   f({{"at\*x^2",at=5}},3)


    45

Untuk ekspresi bernilai x, pengaplikasian layaknya sebuah fungsi
standar adalah cara paling lazim.


Jangan menggunakan definisi nama yang identik secara berurutan untuk
fungsi simbolik global dan fungsi, untuk menjaga integritas
komputasi[cite: 5].


\>f &= 4\*x;

\>function f(x) :=9\*x;

\>f(3)


    27

Ekspresi yang akan dievaluasi simbolik dinamai dengan konvensi fx atau
fxy.


\>fx &= diff(x^x,x); $&fx


$$x^{x}\,\left(\log x+1\right)$$Bentuk bebas penginputan argumen di luar x atau y dicapai dengan
memberikan header definisi parameter menggunakan pola "@(variabel)".


\>"@(a,b) a^2+b^2", %(3,4)


    @(a,b) a^2+b^2
    25

Pemanggilan formula ini pada sebuah fungsi secara konsisten menghemat
alokasi pengkodean berulang[cite: 5].


\>fx &= x^3-a\*x;  ...  
\>   a=1.2; fx(0.5)


    -0.475

\>fx(0.5,a=1.6)


    -0.675

## LATIHAN SOAL

Soal 1: Evaluasi Ekspresi Polinomial


Hitung nilai dari ekspresi $2x^3 - 4x^2 + 5x - 1$ jika diketahui nilai
$x = 3$.


\>x=3; 2\*x^3-4\*x^2+5\*x-1


    32

Penjelasan: Sintaks dengan tanda titik koma (;) mengeksekusi dua
perintah berurutan: pertama menetapkan nilai x menjadi 3 ke dalam
memori, lalu memasukkannya ke dalam ekspresi aljabar di sebelahnya.
Output akhirnya adalah nilai numerik 32.


Soal 2: Evaluasi Ekspresi Rasional (Pecahan)


Evaluasi bentuk $\frac{x^2 - 9}{x + 3}$ pada $x = 5$.


\>x=5; (x^2-9) / (x+3)


    2

Penjelasan: EMT mensubstitusi variabel x dengan angka 5 pada ekspresi
di dalam kurung sebelum melakukan pembagian. Output yang dihasilkan
adalah 2.


Soal 3: Menjabarkan Ekspresi (Expansion)


Jabarkan bentuk aljabar dari $(a + b)^3$.


\>&expand((a+b)^3)


    
                           3        2      2      3
                          b  + 3 a b  + 3 a  b + a
    

Penjelasan: Awalan &amp; dan fungsi expand menginstruksikan Maxima untuk
mengalikan faktor-faktor simbolik tersebut secara utuh. Output yang
dicetak di layar adalah bentuk terurainya: b^3 + 3*a*b^2 + 3*a^2*b +
a^3.


Soal 4: Menyederhanakan Ekspresi (Simplification)


Sederhanakan ekspresi $\frac{x^2 - 1}{x - 1}$.


\>&ratsimp((x^2-1)/(x-1))


    
                                    x + 1
    

Penjelasan: Fungsi ratsimp (rational simplification) dari Maxima
memfaktorkan pembilang menjadi $(x-1)(x+1)$ dan membaginya dengan
penyebut. Output yang dikembalikan adalah sisa penyederhanaannya,
yaitu x + 1.


Soal 5: Substitusi Simbolik Lokal


Hitung nilai $y^2 + 3y$ pada saat $y = 4$.


\>&at(y^2+3\*y, y=4)


    
                                      28
    

Penjelasan: Perintah at pada Maxima menyisipkan kondisi $y=4$ ke dalam
persamaan yang diberikan secara instan. Output yang dihasilkan adalah
hasil perhitungannya, yaitu 28.


## Matematika Simbolik dengan Maxima

Integrasi canggih EMT melibatkan peranti aljabar komputer (CAS)
bernama Maxima. Anda mengaktifkan perintah khusus Maxima dengan
menambahkan lambang ampersand "&amp;" di depan persamaan.


Salah satu kekuatan utama Maxima adalah aritmatika bilangan bulat tak
terhingga untuk memproses angka berukuran ekstrem secara presisi tanpa
hambatan digit IEEE.


\>$&44!


$$2658271574788448768043625811014615890319638528000000000$$Dengan presisi tersebut, operasi binomial eksak dimungkinkan. latex:
C(44,10) = \frac{44!}{34! \cdot 10!}


\>$& 44!/(34!\*10!) // nilai C(44,10)


$$2481256778$$Tentu, EMT juga memfasilitasi panggilan langsung fungsi built-in
numeriknya yang efisien.


\>$binomial(44,10) //menghitung C(44,10) menggunakan fungsi binomial()


$$2481256778$$Anda bisa memanipulasi bentuk umum fungsi tanpa menentukan angka tetap
terlebih dahulu: latex:
C(x,3)=\frac{x!}{(x-3)!3!}=\frac{(x-2)(x-1)x}{6}


\>$binomial(x,3) // C(x,3)


$$\frac{\left(x-2\right)\,\left(x-1\right)\,x}{6}$$Ketika tiba saatnya untuk mensubstitusi x menjadi nilai konkret,
panggil kata hubung "with".


\>$&binomial(x,3) with x=10 // substitusi x=10 ke C(x,3)


$$120$$Awalan ganda "$&amp;" atau sekadar awalan "$" akan mengirimkan perintah
untuk mencetak output simbolik melalui interpretasi tipografi LaTeX
(dengan prasyarat Anda telah menginstal distribusi LaTeX)[cite: 5].


\>$(3+x)/(x^2+1)


$$\frac{x+3}{x^2+1}$$Rantai ekspresi kompleks EMT memungkinkan pendefinisian memori Maxima
secara simultan melalui bungkus string kutip "&amp;"..."" (meskipun untuk
prosedur panjang hal ini kurang disarankan).


\>&"v := 5; v^2"


    
                                      25
    

Hasil manipulasi polinomial Maxima bisa dipanggil menggunakan token
operator %.


\>$&expand((1+x)^4), $&factor(diff(%,x)) // diff: turunan, factor: faktor


$$4\,\left(x+1\right)^3$$![images/Aplikom2_fixed-017.png](images/Aplikom2_fixed-017.png)

Operator pendefinisian "&amp;=" digunakan khusus untuk merekam fungsi ke
dalam memori matriks simbolik Maxima.


\>fx &= (x+1)/(x^4+1); $&fx


$$\frac{x+1}{x^4+1}$$\>$&factor(diff(fx,x))


$$\frac{-3\,x^4-4\,x^3+1}{\left(x^4+1\right)^2}$$Untuk programmer berpengalaman, akses kode native (asli) sintaks
Maxima dapat dilakukan dengan menulis dua (::) atau tiga usap titik
dua (:::). Format mode native langsung dieksekusi Maxima tanpa
transisi EMT[cite: 5].


\>&factor(20!)


    
                             2432902008176640000
    

\>::: factor(10!)


    
                                   8  4  2
                                  2  3  5  7
    

\>:: factor(20!)


    
                            18  8  4  2
                           2   3  5  7  11 13 17 19
    

\>::: av:g$ av^2;


    
                                       2
                                      g
    

\>fx &= x^3\*exp(x), $fx


    
                                     3  x
                                    x  E
    

$$x^3\,e^{x}$$Evaluasi di sisi Maxima yang dipengaruhi parameter simbolik EMT
ditangani secara halus.


\>&(fx with x=5), $%, &float(%)


    
                                         5
                                    125 E
    

$$125\,e^5$$    
                              18551.64488782208
    

\>fx(5)


    18551.6448878

Fungsi eksklusif perata kalkulasi (float) pada argumen Maxima
mereduksi hasil besar berjenis rasional atau transendental ke ukuran
yang bisa ditampilkan EMT secara kasat mata[cite: 5].


\>&(fx with x=10)-(fx with x=5), &float(%)


    
                                    10        5
                              1000 E   - 125 E
    
    
                             2.20079141499189e+7
    

\>$factor(diff(fx,x,2))


$$x\,\left(x^2+6\,x+6\right)\,e^{x}$$Jika Anda menginginkan ekstraksi string LaTeX untuk dokumentasi,
panggil perintah tex(fx).


\>tex(fx)


    x^3\,e^{x}

Variasi simbolik dan numerik saling bersinggungan secara transparan di
EMT.


\>fx(0.5)


    0.206090158838

\>$&fx with x=1/2


$$\frac{\sqrt{e}}{8}$$\>$&fx with x=1+t


$$\left(t+1\right)^3\,e^{t+1}$$Perintah krusial, solve(), ditujukan untuk memecahkan persamaan
berdasarkan target nol, serta mengeluarkan kumpulan vektor dari
keseluruhan akarnya.


\>$&solve(x^2+x=4,x)


$$\left[ x=\frac{-\sqrt{17}-1}{2} , x=\frac{\sqrt{17}-1}{2} \right] $$Eksekusi solver secara numerik wajib memberikan titik estimasi awal
(initial guess values), serta dapat dideklarasikan dengan parameter
target konstan y=...[cite: 5].


\>solve("x^2+x",1,y=4)


    1.56155281281

Pemanggilan array jawaban solve bisa diekstrak per posisinya agar
menunjang proses algoritma beruntun.


\>sol &= solve(x^2+2\*x=4,x); $&sol, sol(), $&float(sol)


$$\left[ x=-\sqrt{5}-1 , x=\sqrt{5}-1 \right] $$    [-3.23607,  1.23607]

$$\left[ x=-3.23606797749979 , x=1.23606797749979 \right] $$\>$&solve(x^2+x=1,x), x2 &= x with %[2]; $&x2


$$\frac{\sqrt{5}-1}{2}$$![images/Aplikom2_fixed-029.png](images/Aplikom2_fixed-029.png)

Sistem Persamaan Linear (SPL) bisa diselesaikan dengan melemparkan
kombinasi vektor persamaan.


\>sol &= solve([x+y=3,x^2+y^2=5],[x,y]); $&sol, $&x\*y with sol[1]


$$2$$![images/Aplikom2_fixed-031.png](images/Aplikom2_fixed-031.png)

Penanda tambahan (flag modifier) disisipkan dengan token ganjil "|"
sebagai pengganti perintah pembungkus "ev()". Ini memungkinkan
penerapan perintah sekunder Maxima seperti "ratsimp" di tahap evaluasi
terakhir[cite: 5].


\>$& diff((x^3-1)/(x+1),x) //turunan bentuk pecahan


$$\frac{3\,x^2}{x+1}-\frac{x^3-1}{\left(x+1\right)^2}$$\>$& diff((x^3-1)/(x+1),x) | ratsimp //menyederhanakan pecahan


$$\frac{2\,x^3+3\,x^2+1}{x^2+2\,x+1}$$\>$&factor(%)


$$\frac{2\,x^3+3\,x^2+1}{\left(x+1\right)^2}$$## LATIHAN SOAL

Soal 1: Mencari Turunan Fungsi (Diferensiasi)


Turunan secara analitik menghasilkan fungsi baru yang
merepresentasikan laju perubahan fungsi asalnya.


Tentukan turunan pertama dari persamaan $f(x) = x^3 - 2x + \sin(x)$
terhadap $x$.


\>&diff(x^3-2\*x+sin(x), x)


    
                                          2
                              cos(x) + 3 x  - 2
    

Penjelasan: Fungsi diff dari Maxima menurunkan setiap suku secara
simbolik. Output yang dihasilkan adalah fungsi aljabar murni cos(x) +
3*x^2 - 2.


Soal 2: Menghitung Integral Tak Tentu


Integral tak tentu mencari antiturunan dari sebuah fungsi tanpa batas
evaluasi, sering kali memerlukan teknik integrasi parsial.


Tentukan antiturunan dari $x^2 \cos(x)$.


\>&integrate(x^2\*cos(x), x)


    
                           2
                         (x  - 2) sin(x) + 2 x cos(x)
    

Penjelasan: Maxima menerapkan aturan integrasi secara otomatis tanpa
aproksimasi numerik, menghasilkan output simbolik berupa x^2*sin(x) +
2*x*cos(x) - 2*sin(x).


Soal 3: Evaluasi Limit Fungsi


Limit mengevaluasi perilaku atau nilai hampiran suatu fungsi saat
variabelnya mendekati titik tertentu, yang sangat berguna untuk bentuk
tak tentu (seperti $0/0$).


Hitung nilai limit $\lim_{x \to 0} \frac{\sin(x)}{x}$.


\>&limit(sin(x)/x, x, 0)


    
                                      1
    

Penjelasan: Meskipun substitusi langsung menghasilkan $0/0$, Maxima
menggunakan aturan L'Hôpital secara internal untuk menyelesaikannya.
Output yang dikembalikan adalah nilai eksak 1.


Soal 4: Penyelesaian Persamaan Simbolik


Tidak seperti pencarian akar numerik yang hanya memberikan satu
tebakan angka terdekat, penyelesaian simbolik memberikan seluruh
himpunan solusi eksak.


Selesaikan akar persamaan kuadrat $x^2 - 7x + 10 = 0$.


\>&solve(x^2-7\*x+20=0, x)


    
                        7 - sqrt(31) I      sqrt(31) I + 7
                   [x = --------------, x = --------------]
                              2                   2
    

Penjelasan: Maxima memfaktorkan persamaan tersebut dan mengembalikan
output berupa daftar (list) seluruh solusi analitiknya, yaitu [x = 2,
x = 5].


Soal 5: Ekspansi Deret Taylor


Deret Taylor digunakan untuk menghampiri fungsi non-linear yang
kompleks menjadi bentuk polinomial sederhana di sekitar titik
tertentu.


Buat ekspansi deret Taylor untuk fungsi eksponensial $e^x$ hingga orde
ke-3 di sekitar $x = 0$.


\>&taylor(exp(x), x, 0, 3)


    
                                3    2
                               x    x
                               -- + -- + x + 1
                               6    2
    

Penjelasan: Fungsi taylor membongkar fungsi eksponensial ke dalam
deret pangkat. Output yang ditampilkan adalah pendekatan
polinomialnya, yaitu 1 + x + x^2/2 + x^3/6.


## Mendefinisikan Fungsi

Pembuatan program kustom di EMT diwujudkan melalui pendeklarasian
perintah awalan "function". Anda bisa menetapkan identitas kalkulasi
f(x) secara konstan dengan deklarasi titik dua dan sama dengan ":="
untuk komputasi numerik biasa[cite: 5].


\>function f(x) := x\*sqrt(x^2+1)

\>f(2)


    4.472135955

Berkat sifat matriks EMT, input skala larik berurutan langsung
tervektorisasi dengan fungsi tersebut[cite: 5].


\>f(0:0.1:1)


    [0,  0.100499,  0.203961,  0.313209,  0.430813,  0.559017,  0.699714,
    0.854459,  1.0245,  1.21083,  1.41421]

\>solve("f",1,y=1)


    0.786151377757

Hati-hatilah dalam memberi nama fungsi agar tidak berbenturan dengan
perintah sistem internal. Jika terpaksa menimpa (overwrite), gunakan
tag awalan "overwrite" dan perhatikan dampaknya secara teliti[cite:
5].


\>function overwrite sin (x) := \_sin(x°) // mendefinisikan ulang sinus dalam derajat

\>sin(45)


    0.707106781187

## LATIHAN SOAL

Fungsi numerik dasar memetakan input ke output menggunakan operator
penugasan fungsi.


Definisikan fungsi $f(x) = 2x^2 - 3x + 1$, lalu hitung nilainya secara
langsung untuk $x = 4$.


\>function f(x):= 2\*x^2-3\*x+1;

\>f(4)


    21

Penjelasan: Perintah pertama mendeklarasikan aturan fungsi f(x) di
dalam memori EMT. Perintah kedua setelah tanda titik koma mengevaluasi
fungsi tersebut pada $x = 4$, menghasilkan output numerik 21.


Soal 2: Mendefinisikan Fungsi Multivariabel


Fungsi tidak terbatas pada satu variabel; Anda dapat menambahkan
banyak argumen yang dipisahkan oleh tanda koma.


Definisikan fungsi luas permukaan silinder $A(r, t) = 2\pi r^2 + 2\pi
rt$, lalu hitung untuk jari-jari $r = 3$ dan tinggi $t = 5$.


\>function A(r, t) := 2\*pi\*r^2+2\*pi\*r\*t;

\>A(3, 5)


    150.796447372

Penjelasan: Fungsi A(r, t) menerima dua argumen input. Saat dipanggil,
EMT menggunakan konstanta bawaan pi dan mengevaluasi persamaannya
menjadi output desimal sekitar 150.796.


Soal 3: Mendefinisikan Fungsi Simbolik (Maxima)


Untuk keperluan manipulasi aljabar atau kalkulus analitik, fungsi
harus didefinisikan sebagai objek simbolik menggunakan operator &amp;=.
Definisikan fungsi $g(x) = \sin(x) \cos(x)$ khusus untuk mesin Maxima.


\>function g(x) &= sin(x)\*cos(x)


    
                                cos(x) sin(x)
    

Penjelasan: Operator &amp;= mengirim definisi fungsi langsung ke mesin
Maxima. EMT tidak akan mengeluarkan hasil angka, melainkan mencetak
ulang nama dan fungsi tersebut sebagai konfirmasi bahwa ia siap
dimanipulasi secara aljabar.


Soal 4: Menurunkan Fungsi Simbol


Fungsi simbolik yang telah dideklarasikan dapat dipanggil namanya di
dalam operasi kalkulus tanpa perlu menuliskan ulang persamaannya.
Tentukan turunan pertama dari fungsi $g(x)$ yang dibuat pada Soal 3.


\>&diff(g(x), x)


    
                                 2         2
                              cos (x) - sin (x)
    

Penjelasan: Maxima memanggil kembali persamaan di dalam g(x),
menerapkan aturan perkalian turunan, dan menghasilkan output ekspresi
baru berupa cos(x)^2 - sin(x)^2.


Soal 5: Membuat Plot dari Fungsi Kustom


Fungsi numerik yang tersimpan di memori sangat praktis digunakan untuk
membuat grafik dengan batas interval tertentu.


Buatlah grafik 2D dari fungsi numerik $f(x)$ dari Soal 1 pada rentang
$x \in [-5, 5]$.


\>plot2d("f(x)", -5, 5)


Penjelasan: Fungsi plot2d akan membaca definisi fungsi f(x) dari
memori EMT dan secara otomatis membuka jendela grafik yang menampilkan
kurva parabola terbuka ke atas dari batas sumbu horisontal -5 hingga
5.


## Parameter Default

Fungsi numerik yang didesain dapat membawa parameter inisial yang
terisi otomatis.


\>function f(x,a=1) := a\*x^2

\>f(4)


    16

\>f(4,5)


    80

\>f(4,a=1)


    16

\>function f(x) := a\*x^2

\>a=6; f(2)


    24

\>f(2,a:=5)


    20

Berbeda dengan ":=", tanda deklarasi "&amp;=" meneruskan fungsi yang Anda
tulis murni ke sisi analitik Maxima. Hasilnya adalah formula yang
dapat beroperasi melintasi dua koridor program[cite: 5].


\>function g(x) &= x^3-x\*exp(-x); $&g(x)


$$x^3-x\,e^ {- x }$$\>$&diff(g(x),x), $&% with x=4/3


$$\frac{e^ {- \frac{4}{3} }}{3}+\frac{16}{3}$$![images/Aplikom2_fixed-037.png](images/Aplikom2_fixed-037.png)

\>g(5+g(1))


    178.635099908

\>function G(x) &= factor(integrate(g(x),x)); $&G(c) // integrate: mengintegralkan


$$\frac{e^ {- c }\,\left(c^4\,e^{c}+4\,c+4\right)}{4}$$\>solve(&g(x),0.5)


    0.703467422498

\>solve(&g,0.5)


    0.703467422498

\>function P(x,n) &= (2\*x-1)^n; $&P(x,n)


$$\left(2\,x-1\right)^{n}$$\>function Q(x,n) &= (x+2)^n; $&Q(x,n)


$$\left(x+2\right)^{n}$$\>$&P(x,4), $&expand(%)


$$16\,x^4-32\,x^3+24\,x^2-8\,x+1$$![images/Aplikom2_fixed-042.png](images/Aplikom2_fixed-042.png)

\>P(3,4)


    625

\>$&P(x,4)+ Q(x,3), $&expand(%)


$$16\,x^4-31\,x^3+30\,x^2+4\,x+9$$![images/Aplikom2_fixed-044.png](images/Aplikom2_fixed-044.png)

\>$&P(x,4)-Q(x,3), $&expand(%), $&factor(%)


$$16\,x^4-33\,x^3+18\,x^2-20\,x-7$$![images/Aplikom2_fixed-046.png](images/Aplikom2_fixed-046.png)

![images/Aplikom2_fixed-047.png](images/Aplikom2_fixed-047.png)

\>$&P(x,4)\*Q(x,3), $&expand(%), $&factor(%)


$$\left(x+2\right)^3\,\left(2\,x-1\right)^4$$![images/Aplikom2_fixed-049.png](images/Aplikom2_fixed-049.png)

![images/Aplikom2_fixed-050.png](images/Aplikom2_fixed-050.png)

\>$&P(x,4)/Q(x,1), $&expand(%), $&factor(%)


$$\frac{\left(2\,x-1\right)^4}{x+2}$$![images/Aplikom2_fixed-052.png](images/Aplikom2_fixed-052.png)

![images/Aplikom2_fixed-053.png](images/Aplikom2_fixed-053.png)

\>function f(x) &= x^3-x; $&f(x)


$$x^3-x$$\>$&integrate(f(x),x)


$$\frac{x^4}{4}-\frac{x^2}{2}$$Evaluasi parameter kalkulus seperti pengintegral tentu secara natural
mensyaratkan pemanfaatan "=:" berhubung limit dan interval skalar
bersifat numerik.


Peningkatan skalar fungsi diizinkan melalui tambahan awalan "map" saat
menginisialisasi perulangan pada keseluruhan matriks elemen. Fungsi
akan dipaksa mengeksekusi satu elemen demi satu.


\>function map f(x) := integrate("x^x",1,x)

\>f(0:0.5:2)


    [-0.783431,  -0.410816,  0,  0.676863,  2.05045]

\>function mylog (x,base=10) := ln(x)/ln(base);

\>mylog(100), mylog(2^6.7,2)


    2
    6.7

\>mylog(E^2,base=E)


    2

\>function f([a,b]) &= a^2+b^2-a\*b+b; $&f(a,b), $&f(x,y)


$$y^2-x\,y+y+x^2$$![images/Aplikom2_fixed-057.png](images/Aplikom2_fixed-057.png)

\>v=[3,4]; f(v)


    17

Adapun bentuk deklarasi ketat "&amp;&amp;=" akan mengunci fungsi sebatas
koridor komputasi analitik murni[cite: 5].


\>function lapl(expr,x,y) &&= diff(expr,x,2)+diff(expr,y,2)//turunan parsial kedua


    
                     diff(expr, y, 2) + diff(expr, x, 2)
    

\>$&realpart((x+I\*y)^4), $&lapl(%,x,y)


$$0$$![images/Aplikom2_fixed-059.png](images/Aplikom2_fixed-059.png)

\>function f(x,y) &= factor(lapl((x+y^2)^5,x,y)); $&f(x,y)


$$10\,\left(y^2+x\right)^3\,\left(9\,y^2+x+2\right)$$Ringkasan definisi fungsi:


* 
&amp;= untuk fungsi numerik hibrida (simbolik/numerik).

* 
:= untuk fungsi kalkulasi numerik murni.

* 
&amp;&amp;= untuk perlindungan kalkulasi simbolik ketat di Maxima.


## LATIHAN SOAL

Soal 1: Fungsi Numerik dengan Satu Parameter Default


Parameter default ditentukan dengan memberikan tanda sama dengan (=)
pada argumen saat pendeklarasian fungsi.


Buat fungsi $f(x, a) = a \cdot x^2$ dengan nilai default $a = 1$, lalu
hitung nilai $f(4)$ tanpa memasukkan nilai $a$.


\>function f(x, a=1) := a\*x^2

\>f(4)


    16

Penjelasan: Karena nilai argumen $a$ tidak diisi saat pemanggilan
f(4), EMT secara otomatis memakai nilai default $a=1$, sehingga
perhitungannya menjadi $1 \cdot 4^2 = 16$.


Soal 2: Menimpa (Overriding) Parameter Default


Nilai default pada fungsi dapat ditimpa (override) secara fleksibel
dengan memasukkan nilai baru secara spesifik saat fungsi dipanggil.
Hitung nilai fungsi $f(x, a)$ dari Soal 1 untuk $x = 4$ dengan
mengubah nilai $a = 5$.


\>f(4, 5)


    80

Penjelasan: EMT mengganti nilai default $a=1$ dengan nilai baru $a=5$
yang diinputkan, sehingga perhitungannya menjadi $5 \cdot 4^2 = 80$.


Soal 3: Fungsi dengan Banyak Parameter Default


Fungsi dapat memiliki lebih dari satu parameter default. Buat fungsi
pertumbuhan $P(t, r, P_0)$ di mana $P(t) = P_0 \cdot (1 + r)^t$ dengan
parameter default laju pertumbuhan $r = 0.05$ (5%) dan modal awal $P_0
= 1000$.


Hitung nilai akhir setelah $t = 3$ periode.


\>function P(t, r=0.05, P0=1000) := P0\*(1+r)^t

\>P(3)


    1157.625

Penjelasan: EMT menghitung pertumbuhan untuk $t=3$ menggunakan nilai
bawaan $r=0.05$ dan $P_0=1000$, menghasilkan output numerik $1000
\cdot (1.05)^3 \approx 1157.625$.


Soal 4: Menimpa Parameter Spesifik Menggunakan Keyword Penugasan


Jika suatu fungsi memiliki banyak parameter default, Anda dapat
mengganti salah satu parameter spesifik saja tanpa harus mengetik
ulang semua argumen sebelumnya.


Hitung nilai $P(t)$ pada Soal 3 untuk $t = 3$ dengan mengganti modal
awal $P_0 = 2000$ saja (laju $r$ tetap default).


\>P(3, P0=2000)


    2315.25

Penjelasan: EMT mengenali penugasan khusus P0=2000, sementara
parameter $r$ tetap mengambil nilai bawaan $0.05$. Hasil
perhitungannya adalah $2000 \cdot (1.05)^3 = 2315.25$.


Soal 5: Parameter Default pada Fungsi Simbolik Maxima


Parameter default juga dapat diterapkan pada fungsi simbolik (&amp;=)
untuk menghasilkan bentuk aljabar umum sebelum disubstitusikan.


Definisikan fungsi $g(x, n) = (2x - 1)^n$ dengan default $n = 2$, lalu
tampilkan ekspansi simboliknya.


\>function g(x, n=2) &= (2\*x-1)^n


    
                                           n
                                  (2 x - 1)
    

\>&expand(g(x, 2))


    
                                   2
                                4 x  - 4 x + 1
    

Penjelasan: Fungsi g(x) mengeksekusi ekspresi simbolik menggunakan
nilai default $n=2$. Saat dijabarkan menggunakan &amp;expand(), Maxima
mengembalikan bentuk ekspansi polinomialnya, yaitu $4x^2 - 4x + 1$.


## Menyelesaikan Persamaan dan Ekspresi

Untuk pencarian akar numerik (aproksimasi titik balik potong nol x=0),
metode Secant dijalankan otomatis saat Anda memanggil fungsi standar
solve(persamaan, dugaan_awal.


\>solve("x^2-2",1)


    1.41421356237

\>$&solve(x^2=2,x)


$$\left[ x=-\sqrt{2} , x=\sqrt{2} \right] $$\>$&solve(x^2-2,x)


$$\left[ x=-\sqrt{2} , x=\sqrt{2} \right] $$\>$&solve(a\*x^2+b\*x+c=0,x)


$$\left[ x=\frac{-\sqrt{b^2-4\,a\,c}-b}{2\,a} , x=\frac{\sqrt{b^2-4\,  a\,c}-b}{2\,a} \right] $$\>$&solve([a\*x+b\*y=c,d\*x+e\*y=f],[x,y])


$$\left[ \left[ x=-\frac{c\,e}{b\,\left(d-4\right)-a\,e} , y=\frac{c  \,\left(d-4\right)}{b\,\left(d-4\right)-a\,e} \right]  \right] $$\>px &= 4\*x^8+x^7-x^4-x; $&px


$$4\,x^8+x^7-x^4-x$$\>solve(px,1,y=2), px(%)


    0.966715594851
    2

\>sol &= solve(x^2-x-1,x); $&sol


$$\left[ x=\frac{1-\sqrt{5}}{2} , x=\frac{\sqrt{5}+1}{2} \right] $$\>longest sol()


        -0.6180339887498949       1.618033988749895 

\>$&x^2 with sol[1], $&expand(x^2-x-1 with sol[2])


$$0$$![images/Aplikom2_fixed-068.png](images/Aplikom2_fixed-068.png)

\>$&solve([x+y=2,x^3+2\*y+x=4],[x,y])


$$\left[ \left[ x=-1 , y=3 \right]  , \left[ x=1 , y=1 \right]  ,   \left[ x=0 , y=2 \right]  \right] $$\>function f(x,a) := x^a-a^x;


Alternatif mempassing parameter skalar (di luar variabel utama) dalam
baris ekspresi persamaan bisa melalui pembungkus tag ganda list {{ }}
atau dengan tanda hubung penugasan titik koma.


\>solve({{"f",3}},2,y=0.1)


    2.54116291558

\>solve({{"x^a-a^x",a=3}},2,y=0.1)


    2.54116291558

## LATIHAN SOAL

Soal 1: Menyelesaikan Persamaan Linear Satu Variabel (Numerik)


Persamaan linear $ax + b = 0$ dapat diselesaikan secara numerik dengan
mengubah bentuknya menjadi $ax + b = 0$ dan memberikan nilai tebakan
awal.


Tentukan penyelesaian dari $4x - 16 = 0$.


\>solve("4\*x-16", 0)


    4

Penjelasan: Fungsi solve numerik EMT menerima bentuk persamaan yang
dipindah ruas ke nol dan nilai tebakan awal 0. Output yang dihasilkan
adalah nilai desimal eksak 4.


Soal 2: Menyelesaikan Persamaan Kuadrat (Simbolik Maxima)


Persamaan kuadrat $ax^2 + bx + c = 0$ memiliki akar-akar penyelesaian
yang dapat dicari secara analitik murni menggunakan Maxima tanpa
memerlukan tebakan awal.


Cari akar-akar dari $x^2 - 6x + 8 = 0$.


\>&solve(x^2-6\*x+8=0, x)


    
                                [x = 4, x = 2]
    

Penjelasan: Awalan &amp; menginstruksikan Maxima untuk memfaktorkan
persamaan kuadrat tersebut secara simbolik, menghasilkan list berisi
seluruh himpunan penyelesaian real: [x = 2, x = 4].


Soal 3: Menyelesaikan Sistem Persamaan Linear Dua Variabel (SPLDV)


Sistem persamaan linear yang melibatkan dua variabel $x$ dan $y$ dapat
diselesaikan sekaligus secara simbolik dengan memasukkan daftar
persamaan dan daftar variabel di dalam tanda kurung siku.


Selesaikan sistem persamaan $x + y = 10$ dan $2x - y = 2$.


\>&solve([x+y=10, 2\*x-y=2], [x, y])


    
                               [[x = 4, y = 6]]
    

Penjelasan: Maxima menyelesaikan sistem persamaan ini menggunakan
metode eliminasi/substitusi aljabar, mengembalikan nilai variabel yang
memenuhi keduanya secara bersamaan, yaitu [[x = 4, y = 6]].


Soal 4: Menyederhanakan Ekspresi Rasional Kompleks


Menyederhanakan ekspresi aljabar pecahan melibatkan pemfaktoran
pembilang dan penyebut serta penyederhanaan suku-suku sejenis.
Sederhanakan bentuk aljabar $\frac{x^2 - 4}{x^2 + 4x + 4}$.


\>&ratsimp((x^2-4)/(x^2+4\*x+4))


    
                                    x - 2
                                    -----
                                    x + 2
    

Penjelasan Output: Perintah ratsimp (rational simplification)
memfaktorkan pembilang menjadi $(x-2)(x+2)$ dan penyebut menjadi
$(x+2)^2$, lalu membagi suku yang sama untuk menghasilkan bentuk
sederhana (x - 2)/(x + 2).


Soal 5: Menguraikan Ekspresi Menjadi Pecahan Parsial


Dekomposisi pecahan parsial memecah satu ekspresi pecahan kompleks
menjadi penjumlahan dari pecahan-pecahan yang lebih sederhana, sangat
berguna untuk teknik pengintegralan.


Uraikan bentuk $\frac{3x + 5}{x^2 + 3x + 2}$ menjadi pecahan parsial.


\>&partfrac((x\*x+5)/(x^2+3\*x+2), x)


    
                                 9       6
                             - ----- + ----- + 1
                               x + 2   x + 1
    

Penjelasan: Perintah partfrac dari Maxima memfaktorkan penyebut
menjadi $(x+1)(x+2)$ dan menguraikannya menjadi bentuk pecahan
terpisah, menghasilkan output 2/(x + 1) + 1/(x + 2).


## Menyelesaikan Pertidaksamaan

EMT mengandalkan pustaka Maxima, "fourier_elim", untuk memetakan
domain pertidaksamaan dengan kepastian logis tingkat tinggi. Modul ini
wajib diinisialisasi melalui sintaks load() agar terbuka untuk
memproses serangkaian matriks logika[cite: 5].


\>&load(fourier\_elim)


    
            C:/Program Files/Euler x64/maxima/share/maxima/5.35.1/share/f\
    ourier_elim/fourier_elim.lisp
    

\>$&fourier\_elim([x^2 - 1\>0],[x]) // x^2-1 \> 0


$$\left[ 1<x \right] \lor \left[ x<-1 \right] $$\>$&fourier\_elim([x^2 - 1<0],[x]) // x^2-1 < 0


$$\left[ -1<x , x<1 \right] $$\>$&fourier\_elim([x^2 - 1 # 0],[x]) // x^-1 <\> 0


$$\left[ -1<x , x<1 \right] \lor \left[ 1<x \right] \lor \left[ x<-1   \right] $$\>$&fourier\_elim([x # 6],[x])


$$\left[ x<6 \right] \lor \left[ 6<x \right] $$\>$&fourier\_elim([x < 1, x \> 1],[x]) // tidak memiliki penyelesaian


$${\it emptyset}$$\>$&fourier\_elim([minf < x, x < inf],[x]) // solusinya R


$${\it universalset}$$\>$&fourier\_elim([x^3 - 1 \> 0],[x])


$$\left[ 1<x , x^2+x+1>0 \right] \lor \left[ x<1 , -x^2-x-1>0   \right] $$\>$&fourier\_elim([cos(x) < 1/2],[x]) // ??? gagal


$$\left[ 1-2\,\cos x>0 \right] $$\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[x,y]) // sistem pertidaksamaan


$$\left[ y-5<x , x<y+7 , 10<y \right] $$\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[y,x])


$$\left[ {\it max}\left(10 , x-7\right)<y , y<x+5 , 5<x \right] $$\>$&fourier\_elim((x + y < 5) and (x - y \>8),[x,y])


$$\left[ y+8<x , x<5-y , y<-\frac{3}{2} \right] $$\>$&fourier\_elim(((x + y < 5) and x < 1) or  (x - y \>8),[x,y])


$$\left[ y+8<x \right] \lor \left[ x<{\it min}\left(1 , 5-y\right)   \right] $$\>&fourier\_elim([max(x,y) \> 6, x # 8, abs(y-1) \> 12],[x,y])


    
            [6 &lt; x, x &lt; 8, y &lt; - 11] or [8 &lt; x, y &lt; - 11]
     or [x &lt; 8, 13 &lt; y] or [x = y, 13 &lt; y] or [8 &lt; x, x &lt; y, 13 &lt; y]
     or [y &lt; x, 13 &lt; y]
    

\>$&fourier\_elim([(x+6)/(x-9) <= 6],[x])


$$\left[ x=12 \right] \lor \left[ 12<x \right] \lor \left[ x<9   \right] $$## Menyelesaikan Pertidaksamaan

EMT mengandalkan pustaka Maxima, "fourier_elim", untuk memetakan
domain pertidaksamaan dengan kepastian logis tingkat tinggi. Modul ini
wajib diinisialisasi melalui sintaks load() agar terbuka untuk
memproses serangkaian matriks logika[cite: 5].


\>&load(fourier\_elim)


    
            C:/Program Files/Euler x64/maxima/share/maxima/5.35.1/share/f\
    ourier_elim/fourier_elim.lisp
    

\>$&fourier\_elim([x^2 - 1\>0],[x]) // x^2-1 \> 0


$$\left[ 1<x \right] \lor \left[ x<-1 \right] $$\>$&fourier\_elim([x^2 - 1<0],[x]) // x^2-1 < 0


$$\left[ -1<x , x<1 \right] $$\>$&fourier\_elim([x^2 - 1 # 0],[x]) // x^-1 <\> 0


$$\left[ -1<x , x<1 \right] \lor \left[ 1<x \right] \lor \left[ x<-1   \right] $$\>$&fourier\_elim([x # 6],[x])


$$\left[ x<6 \right] \lor \left[ 6<x \right] $$\>$&fourier\_elim([x < 1, x \> 1],[x]) // tidak memiliki penyelesaian


$${\it emptyset}$$\>$&fourier\_elim([minf < x, x < inf],[x]) // solusinya R


$${\it universalset}$$\>$&fourier\_elim([x^3 - 1 \> 0],[x])


$$\left[ 1<x , x^2+x+1>0 \right] \lor \left[ x<1 , -x^2-x-1>0   \right] $$\>$&fourier\_elim([cos(x) < 1/2],[x]) // ??? gagal


$$\left[ 1-2\,\cos x>0 \right] $$\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[x,y]) // sistem pertidaksamaan


$$\left[ y-5<x , x<y+7 , 10<y \right] $$\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[y,x])


$$\left[ {\it max}\left(10 , x-7\right)<y , y<x+5 , 5<x \right] $$\>$&fourier\_elim((x + y < 5) and (x - y \>8),[x,y])


$$\left[ y+8<x , x<5-y , y<-\frac{3}{2} \right] $$\>$&fourier\_elim(((x + y < 5) and x < 1) or  (x - y \>8),[x,y])


$$\left[ y+8<x \right] \lor \left[ x<{\it min}\left(1 , 5-y\right)   \right] $$\>&fourier\_elim([max(x,y) \> 6, x # 8, abs(y-1) \> 12],[x,y])


    
            [6 &lt; x, x &lt; 8, y &lt; - 11] or [8 &lt; x, y &lt; - 11]
     or [x &lt; 8, 13 &lt; y] or [x = y, 13 &lt; y] or [8 &lt; x, x &lt; y, 13 &lt; y]
     or [y &lt; x, 13 &lt; y]
    

\>$&fourier\_elim([(x+6)/(x-9) <= 6],[x])


$$\left[ x=12 \right] \lor \left[ 12<x \right] \lor \left[ x<9   \right] $$## Bahasa Matriks di EMT

Pemisahan indeks matriks sangat penting: tanda koma memisahkan
penambahan kolom matriks, sementara titik koma mencetak iterasi
bergeser ke baris bawah matriks[cite: 5].


\>A=[1,2;3,4]


                1             2 
                3             4 

\>b=[3;4]


                3 
                4 

\>b' // transpose b


    [3,  4]

\>inv(A) //invers A


               -2             1 
              1.5          -0.5 

Operator perkalian mutlak dari kaidah determinan dot-cross matriks
secara eksplisit diwakili karakter titik "."


\>A.b //perkalian matriks


               11 
               25 

\>A.inv(A)


                1             0 
                0             1 

Penting: Perkalian skalar elemen-per-elemen secara linier selalu
digandeng token bintang "*"[cite: 5].


\>A.A


                7            10 
               15            22 

\>A^2 //perpangkatan elemen2 A


                1             4 
                9            16 

\>A.A.A


               37            54 
               81           118 

\>power(A,3) //perpangkatan matriks


               37            54 
               81           118 

\>A/A //pembagian elemen-elemen matriks yang seletak


                1             1 
                1             1 

\>A/b //pembagian elemen2 A oleh elemen2 b kolom demi kolom (karena b vektor kolom)


         0.333333      0.666667 
             0.75             1 

\>A\\b // hasilkali invers A dan b, A^(-1)b 


               -2 
              2.5 

\>inv(A).b


               -2 
              2.5 

\>A\\A   //A^(-1)A


                1             0 
                0             1 

\>inv(A).A


                1             0 
                0             1 

\>A\*A //perkalian elemen-elemen matriks seletak


                1             4 
                9            16 

Perkalian ini (*) bukanlah dot cross, array merata hanya dikalikan ke
pasangannya sendiri[cite: 5].


\>b^2 // perpangkatan elemen-elemen matriks/vektor


                9 
               16 

Array berukuran lebih pendek secara otomatis menyesuaikan skalabilitas
sebaran matriks induknya agar tercapai hitungan yang simetris dan
proporsional.


\>2\*A


                2             4 
                6             8 

\>[1,2]\*A


                1             4 
                3             8 

\>A\*[2,3]


                2             6 
                6            12 

\>dup([1,2],2) // dup: menduplikasi/menggandakan vektor [1,2] sebanyak 2 kali (baris)


                1             2 
                1             2 

\>A\*dup([1,2],2) 


                1             4 
                3             8 

Pembentukan pola grid hitungan array kombinasi ini sering dijumpai
dalam membangun kontur dasar kalkulus multi varian 3 dimensi.


\>(1:5)\*(1:5)' // hasilkali elemen-elemen vektor baris dan vektor kolom


                1             2             3             4             5 
                2             4             6             8            10 
                3             6             9            12            15 
                4             8            12            16            20 
                5            10            15            20            25 

\>(1:5).(1:5)' // hasilkali vektor baris dan vektor kolom


    55

\>sum((1:5)\*(1:5)) // sama hasilnya


    55

Pengecekan logika logika boolean untuk serangkaian vektor diizinkan
berkat skalabilitas komparator array sum() atau mnonzeros()[cite: 5].


\>(1:10)<6 // menguji elemen-elemen yang kurang dari 6


    [1,  1,  1,  1,  1,  0,  0,  0,  0,  0]

\>sum((1:10)<6) // banyak elemen yang kurang dari 6


    5

\>t=(1:10)^2; t==25 //menguji elemen2 t yang sama dengan 25 (hanya ada 1)


    [0,  0,  0,  0,  1,  0,  0,  0,  0,  0]

\>nonzeros(t\>50) //indeks elemen2 t yang lebih besar daripada 50


    [8,  9,  10]

\>t[nonzeros(t\>50)] //elemen2 t yang lebih besar daripada 50


    [64,  81,  100]

Contoh matematis: Mencari bilangan berpangkat di range tertentu dengan
operasi sisa bagi.


\>t=1:1000; nonzeros(mod(t^2,11)==5 && mod(t^2,13)==3)


    [4,  48,  95,  139,  147,  191,  238,  282,  290,  334,  381,  425,
    433,  477,  524,  568,  576,  620,  667,  711,  719,  763,  810,  854,
    862,  906,  953,  997]

Operasi filter juga dapat diterapkan di matriks yang kompleks.


\>t=1:1000; length(nonzeros(isprime(t^2+1)))


    112

\>seed(2); A=random(3,4)


         0.765761      0.401188      0.406347      0.267829 
          0.13673      0.390567      0.495975      0.952814 
         0.548138      0.006085      0.444255      0.539246 

\>k=mnonzeros(A<0.4) //indeks elemen2 A yang kurang dari 0,4


                1             4 
                2             1 
                2             2 
                3             2 

\>mset(A,k,0) //mengganti elemen2 suatu matriks pada indeks tertentu


         0.765761      0.401188      0.406347             0 
                0             0      0.495975      0.952814 
         0.548138             0      0.444255      0.539246 

\>mset(A,k,-random(size(A)))


         0.765761      0.401188      0.406347     -0.126917 
        -0.122404     -0.691673      0.495975      0.952814 
         0.548138     -0.483902      0.444255      0.539246 

\>mget(A,k)


    [0.267829,  0.13673,  0.390567,  0.006085]

\>ex=extrema(A)


         0.267829             4      0.765761             1 
          0.13673             1      0.952814             4 
         0.006085             2      0.548138             1 

\>ex[,3]'


    [0.765761,  0.952814,  0.548138]

\>max(A)'


    [0.765761,  0.952814,  0.548138]

\>j=(1:rows(A))'|ex[,4], mget(-A,j)


                1             1 
                2             4 
                3             1 
    [-0.765761,  -0.952814,  -0.548138]

## Fungsi Membangun Matriks Tingkat Lanjut

Matriks parsial dapat ditumpuk berdampingan, dan sistem akan
menginjeksi pengisi nilai nol otomatis bila panjang susunannya
asimetris[cite: 5].


\>v=1:3; v\_v


                1             2             3 
                1             2             3 

\>A=random(3,4); A|v'


         0.032444     0.0534171      0.595713      0.564454             1 
          0.83916      0.175552      0.396988       0.83514             2 
        0.0257573      0.658585      0.629832      0.770895             3 

\>A|1


         0.032444     0.0534171      0.595713      0.564454             1 
          0.83916      0.175552      0.396988       0.83514             1 
        0.0257573      0.658585      0.629832      0.770895             1 

\>[v;v]


                1             2             3 
                1             2             3 

\>[v',v']


                1             1 
                2             2 
                3             3 

\>"[x,x^2]"(v')


                1             1 
                2             4 
                3             9 

\>C=zeros(2,4); rows(C), cols(C), size(C), length(C)


    2
    4
    [2,  4]
    4

\>length(2:10)


    9

\>ones(2,2)


                1             1 
                1             1 

\>ones(5)\*6


    [6,  6,  6,  6,  6]

\>random(2,2)


          0.66566      0.831835 
            0.977      0.544258 

\>redim(1:9,3,3) // menyusun elemen2 1, 2, 3, ..., 9 ke bentuk matriks 3x3


                1             2             3 
                4             5             6 
                7             8             9 

\>function rep(v,n) := redim(dup(v,n),1,n\*cols(v))

\>rep(1:3,5)


    [1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3]

\>multdup(1:3,5), multdup(1:3,[2,3,2])


    [1,  1,  1,  1,  1,  2,  2,  2,  2,  2,  3,  3,  3,  3,  3]
    [1,  1,  2,  2,  2,  3,  3]

\>flipx(1:5) //membalik elemen2 vektor baris


    [5,  4,  3,  2,  1]

\>rotleft(1:5) // memutar elemen2 vektor baris


    [2,  3,  4,  5,  1]

\>drop(10:20,3)


    [10,  11,  13,  14,  15,  16,  17,  18,  19,  20]

\>v=primes(50), i=indexof(v,10:20), drop(v,i)


    [2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47]
    [0,  5,  0,  6,  0,  0,  0,  7,  0,  8,  0]
    [2,  3,  5,  7,  23,  29,  31,  37,  41,  43,  47]

\>drop(1:10,shuffle([0,0,5,5,7,12,12]))


    [1,  2,  3,  4,  6,  8,  9,  10]

\>A=id(5) // matriks identitas 5x5


                1             0             0             0             0 
                0             1             0             0             0 
                0             0             1             0             0 
                0             0             0             1             0 
                0             0             0             0             1 

\>setdiag(A,-1,1:4) //mengganti diagonal di bawah diagonal utama


                1             0             0             0             0 
                1             1             0             0             0 
                0             2             1             0             0 
                0             0             3             1             0 
                0             0             0             4             1 

\>function tridiag (n,a,b,c) := setdiag(setdiag(b\*id(n),1,c),-1,a); ...  
\>   tridiag(5,1,2,3)


                2             3             0             0             0 
                1             2             3             0             0 
                0             1             2             3             0 
                0             0             1             2             3 
                0             0             0             1             2 

\>A=redim(1:9,3,3)


                1             2             3 
                4             5             6 
                7             8             9 

\>d=getdiag(A,0)


    [1,  5,  9]

\>fraction A/d'


            1         2         3 
          4/5         1       6/5 
          7/9       8/9         1 

## Skalabilitas dan Vektorisasi

Pengaplikasian fungsi tunggal pada array mendatangkan hasil iteratif
tanpa kode berbelit berkat skalabilitas otomatis fungsi vektor
EMT[cite: 5].


\>sqrt(1:3)


    [1,  1.41421,  1.73205]

\>x=1:0.01:5; y=log(x)/x^2; // terlalu panjang untuk ditampikan

\>t=-1:0.1:1; s=t^3-t


    [0,  0.171,  0.288,  0.357,  0.384,  0.375,  0.336,  0.273,  0.192,
    0.099,  0,  -0.099,  -0.192,  -0.273,  -0.336,  -0.375,  -0.384,
    -0.357,  -0.288,  -0.171,  0]

\>shortest (1:5)\*(1:5)'


         1      2      3      4      5 
         2      4      6      8     10 
         3      6      9     12     15 
         4      8     12     16     20 
         5     10     15     20     25 

\>(1:5).(1:5)'


    55

\>[1,2,3,4]


    [1,  2,  3,  4]

\>v:=[1,2]; v.v', %^2


    5
    25

\>v=1:4; v'


                1 
                2 
                3 
                4 

\>A=[1,2,3,4;5,6,7,8]; A.v'


               30 
               70 

\>v'.v


                1             2             3             4 
                2             4             6             8 
                3             6             9            12 
                4             8            12            16 

\>v.v'


    30

\>norm(v)^2


    30

Aturan vektorisasi merangkum beberapa hukum baku di EMT:


* 
Fungsi skalar jika dieksekusi di vektor akan meniru iterasi parsial
* loop. - Operator yang berada di tengah persilangan dua matriks senama
* merujuk fungsi per pasangan. - Bila benturan antar elemen berskala
* dimensi asing muncul, sistem mencoba menggandakannya sebisa mungkin,
* sampai proporsi setara terhimpun secara natural.[cite: 5].


\>[1,2,3]^2


    [1,  4,  9]

\>v:=[1,2,3]; v\*v'


                1             2             3 
                2             4             6 
                3             6             9 

\>v.v'


    14

\>v\*v, sum(v\*v), cumsum(v\*v)


    [1,  4,  9]
    14
    [1,  5,  14]

\>1:4, 1:2:10


    [1,  2,  3,  4]
    [1,  3,  5,  7,  9]

\>[1,2,3]|[4,5], [1,2,3]\_1


    [1,  2,  3,  4,  5]
                1             2             3 
                1             1             1 

\>A:=[1,2,3;4,5,6;7,8,9]; A[2,3]


    6

\>v:=[2,4,6,8]; v[3], A[3]


    6
    [7,  8,  9]

\>v[1:2], A[:,2]


    [2,  4]
                2 
                5 
                8 

\>A[,2:3]


                2             3 
                5             6 
                8             9 

\>A{4}


    4

\>redim(A,1,prod(size(A))), flatten(A)


    [1,  2,  3,  4,  5,  6,  7,  8,  9]
    [1,  2,  3,  4,  5,  6,  7,  8,  9]

\>defformat; w=rad(0:45:360); w=w'; deg(w)


                0 
               45 
               90 
              135 
              180 
              225 
              270 
              315 
              360 

\>M = deg(w)|w|cos(w)|sin(w)


                0             0             1             0 
               45      0.785398      0.707107     0.0137074 
               90        1.5708             0     0.0274121 
              135       2.35619     -0.707107     0.0411118 
              180       3.14159            -1     0.0548037 
              225       3.92699     -0.707107     0.0684853 
              270       4.71239             0      0.082154 
              315       5.49779      0.707107     0.0958073 
              360       6.28319             1      0.109443 

\>function map f(x) := integrate("x^x",1,x)

\>f([1:5])


    [0,  2.05045,  13.7251,  113.336,  1241.03]

## Mengekstraksi Elemen pada Matriks

\>A=[1,2,3;4,5,6;7,8,9], A[2,2]


                1             2             3 
                4             5             6 
                7             8             9 
    5

\>A[2]


    [4,  5,  6]

\>v=1:3; v[2]


    2

\>A[2,]


    [4,  5,  6]

\>A[[1,2]]


                1             2             3 
                4             5             6 

\>A[[3,2,1]]


                7             8             9 
                4             5             6 
                1             2             3 

\>A[1:3,2:3]


                2             3 
                5             6 
                8             9 

\>A[:,3]


                3 
                6 
                9 

\>A[,2:3]


                2             3 
                5             6 
                8             9 

\>A[-1]


    [7,  8,  9]

\>A[1,1]=4


                4             2             3 
                4             5             6 
                7             8             9 

\>A[1]=[-1,-1,-1]


               -1            -1            -1 
                4             5             6 
                7             8             9 

\>A[1:2,1:2]=[5,6;7,8]


                5             6            -1 
                7             8             6 
                7             8             9 

\>A[1:2,1:2]=0


                0             0            -1 
                0             0             6 
                7             8             9 

A hanya memiliki 3 baris, sehingga A[4] di luar batas. Gunakan indeks
1..3.


\>A[3]


    [7,  8,  9]

## Mengurutkan dan Mengacak Array (Sorting and Shuffling)

sort() difungsikan untuk mereorganisasi baris vektor terkecil hingga
ke terbesar secara menaik (ascending)[cite: 5].


\>sort([5,6,4,8,1,9])


    [1,  4,  5,  6,  8,  9]

Sebaliknya, peranti acak shuffle() akan mengaduk isi array murni
secara acak.


\>v=shuffle(1:10)


    [4,  5,  10,  6,  8,  9,  1,  7,  2,  3]

\>{vs,ind}=sort(v); v[ind]


    [1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

\>s=["a","d","e","a","aa","e"]


    a
    d
    e
    a
    aa
    e

\>{ss,ind}=sort(s); ss


    a
    a
    aa
    d
    e
    e

\>ind


    [4,  1,  5,  2,  6,  3]

\>intrandom(1,10,10), unique(%)


    [4,  4,  9,  2,  6,  5,  10,  6,  5,  1]
    [1,  2,  4,  5,  6,  9,  10]

\>unique(s)


    a
    aa
    d
    e

## Pemanfaatan EMT dalam Aljabar Linear Terapan

Pemecahan algoritma matriks terinversi Ax=b merupakan bagian dari
sistem komputasi nativ EMT.


\>A=[1,2;3,4]; b=[5;6]; A\\b


               -4 
              4.5 

\>A=normal(200,200); b=sum(A); longest totalmax(abs(inv(A).b-1))


      8.790745908981989e-13 

\>A=[1,2,3;4,5,6;7,8,9]


                1             2             3 
                4             5             6 
                7             8             9 

\>det(A)


    0

## Matriks Simbolik

\>A &= [a,1,1;1,a,1;1,1,a]; $A


$$\begin{pmatrix}a & 1 & 1 \\ 1 & a & 1 \\ 1 & 1 & a \\ \end{pmatrix}$$\>$&det(A), $&factor(%)


$$\left(a-1\right)^2\,\left(a+2\right)$$![images/Aplikom2_fixed-098.png](images/Aplikom2_fixed-098.png)

\>$&invert(A) with a=0


$$\begin{pmatrix}-\frac{1}{2} & \frac{1}{2} & \frac{1}{2} \\ \frac{1  }{2} & -\frac{1}{2} & \frac{1}{2} \\ \frac{1}{2} & \frac{1}{2} & -  \frac{1}{2} \\ \end{pmatrix}$$\>A &= [1,a;b,2]; $A


$$\begin{pmatrix}1 & a \\ b & 2 \\ \end{pmatrix}$$\>$&det(A-x\*ident(2)), $&solve(%,x)


$$\left[ x=\frac{3-\sqrt{4\,a\,b+1}}{2} , x=\frac{\sqrt{4\,a\,b+1}+3  }{2} \right] $$![images/Aplikom2_fixed-102.png](images/Aplikom2_fixed-102.png)

\>$&eigenvalues([a,1;1,a])


$$\left[ \left[ a-1 , a+1 \right]  , \left[ 1 , 1 \right]  \right] $$\>$&eigenvectors([a,1;1,a]), &%[2][1][1]


$$\left[ \left[ \left[ a-1 , a+1 \right]  , \left[ 1 , 1 \right]    \right]  , \left[ \left[ \left[ 1 , -1 \right]  \right]  , \left[   \left[ 1 , 1 \right]  \right]  \right]  \right] $$    
                                   [1, - 1]
    

\>A(a=4,b=5)


                1             4 
                5             2 

\>$&A[1]


$$\left[ 1 , a \right] $$\>&A[1,1]:=t+1; $&A


$$\begin{pmatrix}t+1 & a \\ b & 2 \\ \end{pmatrix}$$\>v &= makelist(1/(i+j),i,1,3); $v


$$\left[ \frac{1}{j+1} , \frac{1}{j+2} , \frac{1}{j+3} \right] $$\>B &:= [1,2;3,4]; $B, $&invert(B)


$$\begin{pmatrix}-2 & 1 \\ \frac{3}{2} & -\frac{1}{2} \\   \end{pmatrix}$$![images/Aplikom2_fixed-109.png](images/Aplikom2_fixed-109.png)

\>$&invert(B)()


               -2             1 
              1.5          -0.5 

\>longest B.xinv(B)


                          1                       0 
                          0                       1 

\>A=[1,2,3;4,5,6;7,8,9]; real(eigenvalues(A))


    [16.1168,  -1.11684,  0]

\>$&eigenvalues(@A)


$$\left[ \left[ \frac{15-3\,\sqrt{33}}{2} , \frac{3\,\sqrt{33}+15}{2}   , 0 \right]  , \left[ 1 , 1 , 1 \right]  \right] $$## Nilai Numerik Dalam Ekspresi Simbolik

\>A &:= [1,pi;4,5]


                1       3.14159 
                4             5 

\>$&A


$$\begin{pmatrix}1 & \frac{1146408}{364913} \\ 4 & 5 \\ \end{pmatrix}$$\>mxmset(A); $&A


$$\begin{pmatrix}1 & 3.141592653589793 \\ 4 & 5 \\ \end{pmatrix}$$\>$&bfloat(sqrt(2)), $&float(sqrt(2))


$$1.414213562373095$$![images/Aplikom2_fixed-114.png](images/Aplikom2_fixed-114.png)

\>&fpprec:=100; &bfloat(pi)


    
            3.14159265358979323846264338327950288419716939937510582097494\
    4592307816406286208998628034825342117068b0
    

\>B:=[1,pi;3,4]; $&det(@B)


$$-5.424777960769379$$## Studi Kasus: Perhitungan Suku Bunga

Untuk memvisualisasikan bagaimana EMT sangat efektif menyelesaikan
dilema analisis riil, mari berlatih pada perhitungan investasi dan
suku bunga. Anggaplah Anda menyimpan dana utama sebesar $5.000[cite:
5].


\>K=5000


    5000

Dengan rasio tambahan bunga konstan sebesar 3% setiap setahunnya.


\>K\*1.03


    5150

\>K+K\*3%


    5150

Demi mempermudah sistem perhitungan matematis majemuk, kita cukup
meringkas pengalinya sebagai variabel tunggal q = 1,03.


\>q=1+3%, K\*q


    1.03
    5150

Untuk jangka waktu proyeksi pelunasan/pertumbuhan 10 tahun ke depan,
kalkulasi logaritmik geometri sederhana bisa langsung dipanggil[cite:
5].


\>K\*q^10


    6719.58189672

\>format(12,2); K\*q^10


        6719.58 

\>"Berawal dari " + K + "$ Anda mendapatkan " + round(K\*q^10,2) + "$."


    Berawal dari 5000$ Anda mendapatkan 6719.58$.

Pemanfaatan vektor secara horizontal seketika akan menampilkan
lintasan proyeksi berurutan dari rentang tahun pertama hingga
kesepuluh.


\>K\*q^(0:10)


    Real 1 x 11 matrix
    
        5000.00     5150.00     5304.50     5463.64     ...

\>short 0:10


    [0,  1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

\>short q^(0:10)


    [1,  1.03,  1.0609,  1.0927,  1.1255,  1.1593,  1.1941,  1.2299,
    1.2668,  1.3048,  1.3439]

\>VK=K\*q^(0:10);

\>function oneyear (K) := round(K\*q,2)

\>longest oneyear(1234.57), longest 1234.57\*q


                    1271.61 
                  1271.6071 

Perintah iterate() terbukti sangat ampuh. Proses loop tahun demi tahun
direduksi menjadi hanya sepenggal sintaks memutar algoritma secara
progresif.


\>VKr=iterate("oneyear",5000,10)


    Real 1 x 11 matrix
    
        5000.00     5150.00     5304.50     5463.64     ...

\>VKr'


        5000.00 
        5150.00 
        5304.50 
        5463.64 
        5627.55 
        5796.38 
        5970.27 
        6149.38 
        6333.86 
        6523.88 
        6719.60 

\>VKr[2], VKr[1:3]


        5150.00 
        5000.00     5150.00     5304.50 

\>VKr[-1], VK[-1]


        6719.60 
        6719.58 

## Analisis Kritis Pembayaran Suku Bunga

Saat kita memodifikasi kasus suku bunga dengan injeksi (penambahan R)
berkala di atas suku bunga geometri.


\>function onepay (K) := K\*q+R

\>R=200; iterate("onepay",5000,10)


    Real 1 x 11 matrix
    
        5000.00     5350.00     5710.50     6081.82     ...

Tapi bagaimana jika Anda menarik sebagian uang Anda (R minus),
berakibat arus negatif secara perlahan?


\>R=-200; iterate("onepay",5000,10)


    Real 1 x 11 matrix
    
        5000.00     4950.00     4898.50     4845.45     ...

\>VKR=iterate("onepay",5000,50)


    Real 1 x 51 matrix
    
        5000.00     4950.00     4898.50     4845.45     ...

\>min(nonzeros(VKR<0))


          48.00 

Menggunakan metode iterasi dan matriks array, kita bisa mengecek di
titik batas iterasi keberapa dompet digital akan berakhir menembus
nol.


\>{x,n}=iterate("onepay",5000,till="x<0"); x, n,


         -19.83 
          47.00 

\>function f(K,R,P,n) := iterate("x\*(1+P/100)+R",K,n;P,R)[-1]

\>f(5000,-200,3,47)


         -19.83 

\>solve("f(5000,-200,x,50)",3)


           3.15 

\>solve("f(5000,x,3,20)",-200)


        -336.08 

## Transformasi Solusi Secara Simbolik

Kasus perbankan di atas dapat diekstrak rumus murninya oleh sistem
simbolik[cite: 5].


\>function op(K) &= K\*q+R; $&op(K)


$$R+q\,K$$\>$&op(op(op(op(K)))), $&expand(%)


$$q^3\,R+q^2\,R+q\,R+R+q^4\,K$$![images/Aplikom2_fixed-118.png](images/Aplikom2_fixed-118.png)

Maxima mampu mengenali formulasi turunan deret ukur: latex: K_n = q^n
K + R (1+q+\ldots+q^{n-1}) = q^n K + \frac{q^n-1}{q-1} R


\>&sum(q^k,k,0,n-1); $& % = ev(%,simpsum)


$$\sum_{k=0}^{n-1}{q^{k}}=\frac{q^{n}-1}{q-1}$$\>function fs(K,R,P,n) &= (1+P/100)^n\*K + ((1+P/100)^n-1)/(P/100)\*R; $&fs(K,R,P,n)


$$\frac{100\,\left(\left(\frac{P}{100}+1\right)^{n}-1\right)\,R}{P}+K  \,\left(\frac{P}{100}+1\right)^{n}$$\>longest f(5000,-200,3,47), longest fs(5000,-200,3,47)


         -19.82504734650985 
         -19.82504734652684 

\>solve("fs(5000,-330,3,x)",30)


          20.51 

\>equ &= fs(K,R,P,n)=Kn; $&equ


$$\frac{100\,\left(\left(\frac{P}{100}+1\right)^{n}-1\right)\,R}{P}+K  \,\left(\frac{P}{100}+1\right)^{n}={\it Kn}$$\>equ &= (equ with P=100\*i); $&equ


$$\frac{\left(\left(i+1\right)^{n}-1\right)\,R}{i}+\left(i+1\right)^{  n}\,K={\it Kn}$$\>$&solve(equ,R)


$$\left[ R=\frac{i\,{\it Kn}-i\,\left(i+1\right)^{n}\,K}{\left(i+1  \right)^{n}-1} \right] $$\>$&limit(R(5000,0,x,10),x,0)


$$\lim_{x\rightarrow 0}{R\left(5000 , 0 , x , 10\right)}$$\>fn &= solve(equ,n) | ratsimp; $&fn


$$\left[ n=\frac{\log \left(\frac{R+i\,{\it Kn}}{R+i\,K}\right)}{  \log \left(i+1\right)} \right] $$## Merangkum Operasi Aljabar Standar

$expand(ekspresi) : Mengekspansi persamaan.


$factor(ekspresi) : Memfaktorkan persamaan persekutuan/kuadratik.


$ratsimp(ekspresi) : Mensimplifikasi pecahan silang berbelit[cite: 5].


\>$expand((x+y)^3)


$$y^3+3\,x\,y^2+3\,x^2\,y+x^3$$Ekspansi bentuk (x+y)^3 dijabarkan menjadi deret binomial utuh.


\>$factor(x^3 - 6\*x^2 + 11\*x - 6)


$$\left(x-3\right)\,\left(x-2\right)\,\left(x-1\right)$$Polinomial tingkat tinggi yang nampak acak langsung diekstrak akar
akarnya.


\>$ratsimp((x^2 - 1) / (x - 1))


$$x+1$$Fraksional rasional direduksi memotong pembilang vs penyebut
sejenis[cite: 5].


## Kalkulus Fundamental (Limit, Turunan, Integral)

\>$limit((2\*x^2 - 5) / (3\*x^2 + x), x, inf)


$$\frac{2}{3}$$Perhitungan fungsi pergerakan asimtotik asimtot dipecahkan pada ambang
tidak terbatas limit inf.


\>$diff(sin(x)\*cos(x), x)


$$\cos ^2x-\sin ^2x$$Turunan persamaan kalkulus kompleks diselesaikan mengikuti aturan
produk bersarang (product rule).


\>$integrate(x^2 \* exp(x), x, 0, 1)


$$e-2$$Integral Tentu dengan penentuan batas wilayah luasan (area boundary
constraint).


\>$(2\*x3\*y+z-7)+(4\*x-2\*y-z+8)+(-3\*x+7-2\*z-4)


$$-2\,z+2\,{\it x_3}\,y-2\,y+x+4$$\>$integrate((2\*x3\*y+z-7)+(4\*x-2\*y-z+8)+(-3\*x+7-2\*z-4), x)


$$-2\,x\,z+2\,x\,{\it x_3}\,y-2\,x\,y+\frac{x^2}{2}+4\,x$$\>$powerdisp: true;


Mode powerdisp membalik penyusunan matriks deret dari basis kuadrat
terkecil menanjak (ascending).


\>$%


$$\mathbf{true}$$\>$powerdisp: false;

\>$hasil : integrate((2\*x3\*y+z-7)+(4\*x-2\*y-z+8)+(-3\*x+7-2\*z-4), x)


$$-2\,x\,z+2\,x\,{\it x_3}\,y-2\,x\,y+\frac{x^2}{2}+4\,x$$## Menyelesaikan Polinomial Kustom Sendiri

\>$ev(%+1, inf);

\>function f(x) &= x^3 - 3\*x^2 + 5


    
                                 3      2
                                x  - 3 x  + 5
    

\>$p(x) = x^3 - 3\*x^2 + 5


$$p\left(x\right)=x^3-3\,x^2+5$$\>function f(x) &= x^3 - 3\*x^2 + 5


    
                                 3      2
                                x  - 3 x  + 5
    

\>::cfdisrep([1,0,1,2,1,3,1,4])


    
                                        1
                        1 + -------------------------
                                          1
                            0 + ---------------------
                                            1
                                1 + -----------------
                                              1
                                    2 + -------------
                                                1
                                        1 + ---------
                                                  1
                                            3 + -----
                                                    1
                                                1 + -
                                                    4
    

\>::cfdisrep([3000/1,2,2,2])


    
                                          1
                               3000 + ---------
                                            1
                                      2 + -----
                                              1
                                          2 + -
                                              2
    

\>$fib(1), $fib(3), $fib(6), $fib(24), $fib(79)


$$14472334024676221$$![images/Aplikom2_fixed-138.png](images/Aplikom2_fixed-138.png)

![images/Aplikom2_fixed-139.png](images/Aplikom2_fixed-139.png)

![images/Aplikom2_fixed-140.png](images/Aplikom2_fixed-140.png)

![images/Aplikom2_fixed-141.png](images/Aplikom2_fixed-141.png)

\>$fibtophi(fib(n))


$$\frac{{\it \%phi}^{n}-\left(1-{\it \%phi}\right)^{n}}{2\,  {\it \%phi}-1}$$## Relasi Interlocking (Fungsi Komposisi/Invers)

\>function f(x) &= sqrt(2\*x+5); $'f(x)=f(x)


$$f\left(x\right)=\sqrt{2\,x+5}$$\>function g(x) &= sqrt(2^x+1); $'g(x)=g(x)


$$g\left(x\right)=\sqrt{2^{x}+1}$$\>g(f(3))


           3.31 

\>$f(a)


$$\sqrt{2\,a+5}$$\>$f(9999999991)


$$\sqrt{19999999987}$$## Operasi Bentuk Pangkat Tingkat Lanjut

\>$(a^x)^y|radexpandall


$$\left(a^{x}\right)^{y}$$## Menyederhanakan Basis dan Logaritma

\>logbase(16,2)


           4.00 

\>&logexpand:all; $log(a^x\*b^y)


$$\log b\,y+\log a\,x$$\>$logcontract(log(x)+log(y))


$$\log y+\log x$$\>:: logcontract(log(x)+log(y))


    
                                   log(x y)
    

\>logbase(3^5,2)


           7.92 

\>&solve(logbase(2\*x^2-x,3)=1,x)


    
                                      2
                          [logbase(2 x  - x, 3) = 1]
    

\>$solve(log(2\*x^2-x)/log(3)=1,x)


$$\left[ x=\frac{3}{2} , x=-1 \right] $$\>$solve(log(2\*x^2-6\*x-7)/log(2)=log(2\*x^2-6\*x-7)/log(3),x)


$$\left[ x=4 , x=-1 \right] $$\>$log(2\*x^2-6\*x-7)/log(2) with x=4


$$0$$Pastikan berhati-hati, perintah logbase() dikhususkan memroses
kalkulasi di ranah komputasi numerik murni.


\>$solve(logbase(2\*x^2+5\*x-10,5)=logbase(x^2-2\*x+18,5),x)


$$\left[ {\it logbase}\left(x^2-2\,x+18 , 5\right)={\it logbase}  \left(2\,x^2+5\,x-10 , 5\right) \right] $$\>$solve(x^2-2\*x+18=2\*x^2+5\*x-10,x)


$$\left[ x=\frac{-\sqrt{161}-7}{2} , x=\frac{\sqrt{161}-7}{2}   \right] $$\>$solve(log(2\*x^2+5\*x-10)/log(5)=log(x^2-2\*x+18)/log(5),x)


$$\left[ \log \left(x^2-2\,x+18\right)=\log \left(2\,x^2+5\,x-10  \right) \right] $$\>$solve(log(2\*x^2+5\*x-10)/(x^2-2\*x+18)=0,x)


$$\left[ x=\frac{-\sqrt{113}-5}{4} , x=\frac{\sqrt{113}-5}{4}   \right] $$\>$solve(log(2\*x^2-2\*x+20)/(x^2+6\*x+5),x)


$$\left[ x=\frac{1-\sqrt{37}\,i}{2} , x=\frac{\sqrt{37}\,i+1}{2}   \right] $$\>$y=pi/4


$$y=\frac{\pi}{4}$$## Konversi Geometri Hiperbolik

\>$'sinh(x)=exponentialize(sinh(x))


$$\sinh x=\frac{e^{x}-e^ {- x }}{2}$$\>$'cosh(x)=exponentialize(cosh(x))


$$\cosh x=\frac{e^{x}+e^ {- x }}{2}$$\>$'tanh(x)=exponentialize(tanh(x))


$$\tanh x=\frac{e^{x}-e^ {- x }}{e^{x}+e^ {- x }}$$\>$'cosh(x)^2-sinh(x)=trigsimp(cosh(x)^2-sinh(x))


$$\cosh ^2x-\sinh x=\cosh ^2x-\sinh x$$\>$'sin(x+y)=trigexpand(sin(x+y))


$$\sin \left(y+x\right)=\cos x\,\sin y+\sin x\,\cos y$$\>&assume(x\>0, x<2\*pi); &halfangles:true; $sin(x/2), $sinh(x/2)


$$\frac{\sqrt{\cosh x-1}}{\sqrt{2}}$$![images/Aplikom2_fixed-165.png](images/Aplikom2_fixed-165.png)

\>$-sin(x)^2+3\*cos(x)^2+x=trigreduce(-sin(x)^2+3\*cos(x)^2+x)


$$-\sin ^2x+3\,\cos ^2x+x=\frac{\cos \left(2\,x\right)}{2}+3\,\left(  \frac{\cos \left(2\,x\right)}{2}+\frac{1}{2}\right)+x-\frac{1}{2}$$trigreduce() ditugaskan menjembatani ekspansi
perpotongan/pengkuadratan formula cos sin menjadi formula linier lipat
ganda tunggal.


\>$'sin(x)^2+sin(x)\*cos(x)+cos(x)^2=...  
\>   trigreduce(sin(x)^2+sin(x)\*cos(x)+cos(x)^2)|radcan


$$\sin ^2x+\cos x\,\sin x+\cos ^2x=\frac{\sin \left(2\,x\right)+2}{2}$$trigrat() berperan mensimplifikasinya kembali ke quasi-linier.


\>&%=trigrat(rhs(%))


    
    incorrect syntax: Found LOGICAL expression where ALGEBRAIC expression expected
    2 = (sin(2*x)+2)/2 =
                      ^
    

## Visualisasi Bilangan Imajiner Complex

\>sqrt(complex(-1))


                 0.00+1.00i 

\>-3i


                -0.00-3.00i 

\>$i // simbolik, i sebagai variabel


$$i$$\>$2+%i, $2+I // menggunakan i sebagai bilangan imajiner pada operasi simbolik


$$i+2$$![images/Aplikom2_fixed-170.png](images/Aplikom2_fixed-170.png)

\>z=1+2\*I


                 1.00+2.00i 

\>re(z)


           1.00 

\>im(z)


           2.00 

\>conj(z)


                 1.00-2.00i 

\>$z:a+b\*i, $conjugate(z)


$$b\,i+a$$![images/Aplikom2_fixed-172.png](images/Aplikom2_fixed-172.png)

\>&kill(z); // hapus z=a+b\*i di Maxima agar tidak bentrok dengan solve

\>abs(z), arg(z) // abs() absolute/modulus arg() sudut


           2.24 
           1.11 

\>$z, $abs(z), $r=cabs(z), $carg(z)


$${\rm atan2}\left(0 , z\right)$$![images/Aplikom2_fixed-174.png](images/Aplikom2_fixed-174.png)

![images/Aplikom2_fixed-175.png](images/Aplikom2_fixed-175.png)

![images/Aplikom2_fixed-176.png](images/Aplikom2_fixed-176.png)

\>$'1+sqrt(2)\*I=polarform(1+sqrt(2)\*I)


$$\sqrt{2}\,i+1=\sqrt{3}\,e^{i\,\arctan \sqrt{2}}$$\>$'cos(z)=radcan(demoivre(polarform(cos(z))))


$$\cos z=\cos z$$## Sistem Perpotongan Kurva (Akar Transendental)

\>function f(x)&=x\*sin(x)-3\*cos(x); $'f(x)=f(x)


$$f\left(x\right)=x\,\sin x-3\,\cos x$$\>plot2d("f(x)-1", -2\*pi, 2\*pi):


![images/Aplikom2_fixed-180.png](images/Aplikom2_fixed-180.png)

\>plot3d("f(x)-1", -2\*pi, 2\*pi, \>contour, \>hue, angle=pi):


![images/Aplikom2_fixed-181.png](images/Aplikom2_fixed-181.png)

\>x2=solve("x\*sin(x)-3\*cos(x)-1",3,5)


           4.49 

\>$solve(f(x)-1,x)


$$\left[ x=\frac{3\,\cos x+1}{\sin x} \right] $$\>&load(to\_poly\_solve)


    
            C:/Program Files/Euler x64/maxima/share/maxima/5.35.1/share/t\
    o_poly_solve/to_poly_solve.mac
    

\>&load(trigtools)


    
            C:/Program Files/Euler x64/maxima/share/maxima/5.35.1/share/c\
    ontrib/trigtools/trigtools.mac
    

\>::example(solve)


    
    (I636) solve(asin(cos(3*x))*(f(x)-1),x)
    
    solve: using arc-trig functions to get a solution.
    Some solutions will be lost.
                               pi      3 cos(x) + 1
                          [x = --, x = ------------]
                               6          sin(x)
    (I637) ev(solve(5^f(x) = 125,f(x)),solveradcan)
                                              log(125)
    (%o637)            [x sin(x) - 3 cos(x) = --------]
                                               log(5)
    (I638) [4*x^2-y^2 = 12,x*y-x = 2]
                            2    2
    (%o638)             [4 x  - y  = 12, x y - x = 2]
    (I639) solve(%,[x,y])
    (%o639) [[x = 2, y = 2], [x = 0.5202594388652008 I
     - 0.1331240357358706, y = 0.07678378523787788
     - 3.608003221870287 I], [x = - 0.5202594388652008 I
     - 0.1331240357358706, y = 3.608003221870287 I
     + 0.07678378523787788], [x = - 1.733751846381093, 
    y = - 0.1535675710019696]]
    (I640) solve(1+a*x+x^3,x)
                                            3
                    sqrt(3) I   1   sqrt(4 a  + 27)   1 1/3
    (%o640) [x = (- --------- - -) (--------------- - -)
                        2       2          3/2        2
                                        2 3
            sqrt(3) I   1
           (--------- - -) a
                2       2
     - --------------------------, x = 
                  3
          sqrt(4 a  + 27)   1 1/3
       3 (--------------- - -)
                 3/2        2
              2 3
                             3
     sqrt(3) I   1   sqrt(4 a  + 27)   1 1/3
    (--------- - -) (--------------- - -)
         2       2          3/2        2
                         2 3
             sqrt(3) I   1
          (- --------- - -) a
                 2       2
     - --------------------------, x = 
                  3
          sqrt(4 a  + 27)   1 1/3
       3 (--------------- - -)
                 3/2        2
              2 3
             3
     sqrt(4 a  + 27)   1 1/3               a
    (--------------- - -)    - --------------------------]
            3/2        2                  3
         2 3                      sqrt(4 a  + 27)   1 1/3
                               3 (--------------- - -)
                                         3/2        2
                                      2 3
    (I641) solve(x^3-1)
                    sqrt(3) I - 1        sqrt(3) I + 1
    (%o641)    [x = -------------, x = - -------------, x = 1]
                          2                    2
    (I642) solve(x^6-1)
                 sqrt(3) I + 1      sqrt(3) I - 1
    (%o642) [x = -------------, x = -------------, x = - 1, 
                       2                  2
                                sqrt(3) I + 1        sqrt(3) I - 1
                          x = - -------------, x = - -------------, x = 1]
                                      2                    2
    (I643) ev(x^6-1,%[1])
                                            6
                             (sqrt(3) I + 1)
    (%o643)                  ---------------- - 1
                                    64
    (I644) expand(%)
    (%o644)                           0
    (I645) x^2-1
                                     2
    (%o645)                         x  - 1
    (I646) solve(%,x)
    (%o646)                    [x = - 1, x = 1]
    (I647) ev(%th(2),%[1])
    (%o647)                           0
    (%o647)                          done
    

\>$solve([x+2\*y=10,5\*x-3\*y+6=9\*x+8\*y+4]) // SIKU Y


$$\left[ \left[ y=-\frac{38}{3} , x=\frac{106}{3} \right]  \right] $$\>p1 &= (x^2+y^2+x=6); p2 &= (x+y=3); $p1, $'p2 


$$y+x=3$$![images/Aplikom2_fixed-185.png](images/Aplikom2_fixed-185.png)

\>$solve(p2,x), $p1 with %, p3 &= expand(%); $p3


$$2\,y^2-7\,y+12=6$$![images/Aplikom2_fixed-187.png](images/Aplikom2_fixed-187.png)

![images/Aplikom2_fixed-188.png](images/Aplikom2_fixed-188.png)

\>$expand(p3/2), $%-6+(7/4)^2, $factor(%), $%\*16


$$\left(4\,y-7\right)^2=1$$![images/Aplikom2_fixed-190.png](images/Aplikom2_fixed-190.png)

![images/Aplikom2_fixed-191.png](images/Aplikom2_fixed-191.png)

![images/Aplikom2_fixed-192.png](images/Aplikom2_fixed-192.png)

\>&load(fourier\_elim)


    
            C:/Program Files/Euler x64/maxima/share/maxima/5.35.1/share/f\
    ourier_elim/fourier_elim.lisp
    

\>$fourier\_elim([x^2-1\>0],[x])


$$\left[ 1<x \right] \lor \left[ x<-1 \right] $$\>$fourier\_elim([x^2-1#0],[x])


$$\left[ -1<x , x<1 \right] \lor \left[ 1<x \right] \lor \left[ x<-1   \right] $$\>$fourier\_elim([x^2+1#0],[x])


$${\it universalset}$$\>$fourier\_elim([minf<x,x\>inf],[x])


$${\it emptyset}$$\>$fourier\_elim([x^3-1\>0],[x])


$$\left[ 1<x , x^2+x+1>0 \right] \lor \left[ x<1 , -x^2-x-1>0   \right] $$\>$fourier\_elim([x^2+x+1\>0],[x])


$$\left[ x^2+x+1>0 \right] $$## Teori

Aljabar: Cabang matematika yang menggantikan angka dengan huruf
(variabel) untuk memecahkan persamaan dan menganalisis hubungan
matematis. Dalam komputasi, aljabar simbolik memungkinkan manipulasi
seperti faktorisasi, ekspansi, dan penyederhanaan pecahan.


Kalkulus: Mempelajari perubahan berkesinambungan. Turunan
(diferensial) mengukur laju perubahan fungsi pada titik tertentu.
Integral mengukur akumulasi kuantitas, seperti luas daerah di bawah
kurva.


Trigonometri: Mempelajari hubungan sudut dan panjang sisi melalui
fungsi periodik (sinus, kosinus, tangen). Komputasi trigonometri
secara matematis umumnya menggunakan radian.


## Menggambar Kurva 2D & 3D

Menggambar fungsi kuadrat 2D dan memunculkan kurva.


\>plot2d("x^2-4\*x-5", -3, 7):


![images/Aplikom2_fixed-199.png](images/Aplikom2_fixed-199.png)

Penjelasan Hasil 2D: Grafik adalah parabola terbuka ke atas (koefisien
x^2 positif). Memotong sumbu-y di (0, -5) dan sumbu-x di x = -1 serta
x = 5. Titik balik minimum di x = 2.


Menggambar fungsi 3D hiperbolik.


\>plot3d("x^2-y^2", -2, 2, -2, 2):


![images/Aplikom2_fixed-200.png](images/Aplikom2_fixed-200.png)

Penjelasan Hasil 3D: Output menghasilkan kurva pelana kuda (saddle
point). Pada sumbu-x kurva membuka ke atas, pada sumbu-y membuka ke
bawah. Titik (0,0) adalah titik pelana.


## 5 Latihan Soal dan Pembahasan

Soal 1: Menyederhanakan Pecahan Aljabar


\>$&ratsimp((x^2-16)/(x-4))


$$x+4$$Penjelasan: Perintah ratsimp() menyederhanakan rasional. Pembilang
(x^2-16) difaktorkan menjadi (x-4)(x+4). Faktor (x-4) dicoret dengan
penyebut, menyisakan x+4.


Soal 2: Memfaktorkan Persamaan Kuadrat


\>$&factor(3\*x^2-11\*x+6)


$$\left(x-3\right)\,\left(3\,x-2\right)$$Penjelasan: Perintah factor() mendekomposisi polinomial menjadi
perkalian faktor linier. Output (x-3)(3x-2) menunjukkan akar persamaan
adalah x=3 dan x=2/3.


Soal 3: Menghitung Turunan


\>$&diff(x^2+4\*x+7,x)


$$2\,x+4$$Penjelasan: Perintah diff() menerapkan aturan diferensiasi. Output
2x+4 merepresentasikan gradien atau kemiringan garis singgung kurva
fungsi tersebut.


Soal 4: Menghitung Integral Tentu


\>$&integrate(2\*x, x, 1, 3)


$$8$$Penjelasan: Perintah integrate() dengan batas mendefinisikan luas
daerah. Antiturunan 2x adalah x^2. Dihitung pada interval [1,3]
menjadi 3^2 - 1^2 = 8.


Soal 5: Menyelesaikan Sistem Persamaan Linear


\>$&solve([x+2\*y=7, 3\*x-y=8], [x,y])


$$\left[ \left[ x=\frac{23}{7} , y=\frac{13}{7} \right]  \right] $$Penjelasan: Perintah solve() mencari titik potong eksak dari dua
garis. Output [x=23/7, y=13/7] adalah koordinat potong tunggal karena
kedua garis tidak sejajar.


## BANK SOAL

Bagian ini menambah latihan tanpa mengubah contoh dan perintah pada
bagian sebelumnya. Struktur tetap menggunakan komentar %, perintah &gt;,
dan perintah simbolik $&amp; agar hasil aljabar dapat ditampilkan melalui
LaTeX pada EMT.


## Pendalaman Operasi Bentuk-Bentuk Aljabar

Pendalaman ini memperbanyak variasi operasi dasar yang sering muncul
pada bentuk aljabar. Selain memperoleh hasil akhir, perhatikan pola
yang digunakan EMT untuk mengembangkan bentuk, menggabungkan suku
sejenis, dan memfaktorkan polinom.


Mengalikan suku satu dengan suku dua Hitung hasil perkalian berikut.


$$4x(3x^2-2x+5)$$\>$&expand(4\*x\*(3\*x^2-2\*x+5))


$$12\,x^3-8\,x^2+20\,x$$Menjumlahkan beberapa bentuk aljabar Sederhanakan bentuk aljabar
berikut.


$$(4x^2-3x+2)+(5x^2+x-7)-(2x^2-4x+1)$$\>$&expand((4\*x^2-3\*x+2)+(5\*x^2+x-7)-(2\*x^2-4\*x+1))


$$7\,x^2+2\,x-6$$Menggunakan sifat distributif Sederhanakan bentuk aljabar berikut.


$$3(2x-5)-2(x+4)$$\>$&expand(3\*(2\*x-5)-2\*(x+4))


$$4\,x-23$$Faktorisasi dengan faktor persekutuan Faktorkan bentuk aljabar
berikut.


$$6x^3-9x^2$$\>$&factor(6\*x^3-9\*x^2)


$$3\,x^2\,\left(2\,x-3\right)$$Faktorisasi bentuk kuadrat Faktorkan bentuk aljabar berikut.


$$x^2-9x+20$$\>$&factor(x^2-9\*x+20)


$$\left(x-5\right)\,\left(x-4\right)$$Faktorisasi selisih dua kuadrat Faktorkan bentuk aljabar berikut.


$$25a^2-16b^2$$\>$&factor(25\*a^2-16\*b^2)


$$\left(5\,a-4\,b\right)\,\left(4\,b+5\,a\right)$$Penyederhanaan pecahan aljabar Sederhanakan pecahan aljabar berikut.


$$\dfrac{x^2+5x+6}{x+2}$$\>$&ratsimp((x^2+5\*x+6)/(x+2))


$$x+3$$Penyederhanaan pecahan dengan beberapa suku Sederhanakan pecahan
aljabar berikut.


$$\dfrac{2x^2-8}{x^2-4}$$\>$&ratsimp((2\*x^2-8)/(x^2-4))


$$2$$Menentukan nilai bentuk aljabar Untuk nilai berikut, hitung hasilnya.


$$x=3,\quad 2x^3-5x+4$$\>2\*3^3-5\*3+4


          43.00 

Menguji substitusi pada bentuk aljabar Untuk nilai yang diberikan,
hitung hasil berikut.


$$a=2,\quad b=-1,\quad a^2+3ab-b^2$$\>2^2+3\*2\*(-1)-(-1)^2


          -3.00 

## Soal Pangkat dan Bentuk Aljabar

Aturan pangkat dapat langsung diterapkan melalui operator ^. Bentuk
negatif pada pangkat dapat menghasilkan pecahan, sehingga tanda kurung
dan posisi pangkat perlu diperhatikan dengan teliti.


Aturan pangkat untuk basis yang sama Sederhanakan bentuk berpangkat
berikut.


$$x^5x^{-2}$$\>$&ratsimp(x^5\*x^-2)


$$x^3$$Pangkat dari suatu pangkat Sederhanakan bentuk berpangkat berikut.


$$(a^3)^4$$\>$&ratsimp((a^3)^4)


$$a^{12}$$Perkalian pangkat dengan beberapa variabel Sederhanakan bentuk aljabar
berikut.


$$(2x^2y^{-1})(3x^{-4}y^3)$$\>$&ratsimp((2\*x^2\*y^-1)\*(3\*x^-4\*y^3))


$$\frac{6\,y^2}{x^2}$$Bentuk akar sebagai pangkat


$$\sqrt{x}\sqrt{x^3}$$\>$&ratsimp(sqrt(x)\*sqrt(x^3))


$$x^2$$Rasionalisasi dan penyederhanaan bentuk pecahan Sederhanakan pecahan
aljabar berikut.


$$\dfrac{6x^3}{3x}$$\>$&ratsimp((6\*x^3)/(3\*x))


$$2\,x^2$$## Soal Operasi dan Fungsi Matematika

Pada bagian ini, operasi numerik dan operasi simbolik ditempatkan
berdampingan. Bandingkan keluaran perhitungan biasa dengan hasil
turunan atau integral yang dihasilkan secara simbolik oleh EMT.


Operasi campuran


$$\dfrac{18-2(4+1)}{2}$$\>$&(18-2\*(4+1))/2


$$4$$Pangkat dan akar dalam satu perhitungan


$$2^5+\sqrt{81}-3^2$$\>2^5+sqrt(81)-3^2


          32.00 

Logaritma dengan basis lain


$${}^2\log 32$$\>log(32)/log(2)


           5.00 

Logaritma natural


$$\ln(e^3)$$\>log(exp(3))


           3.00 

Fungsi trigonometri


$$\sin\left(\frac{\pi}{6}\right)+\cos\left(\frac{\pi}{3}\right)$$\>sin(pi/6)+cos(pi/3)


           0.51 

Identitas trigonometri lain


$$1-\sin^2\left(\frac{\pi}{4}\right)$$\>1-sin(pi/4)^2


           1.00 

Turunan polinom


$$\dfrac{d}{dx}(5x^4-3x^2+7x-2)$$\>$&diff(5\*x^4-3\*x^2+7\*x-2,x)


$$20\,x^3-6\,x+7$$Turunan fungsi rasional


$$\dfrac{d}{dx}\left(\dfrac{x^2+1}{x+1}\right)$$\>$&diff((x^2+1)/(x+1),x)


$$\frac{2\,x}{x+1}-\frac{x^2+1}{\left(x+1\right)^2}$$Turunan kedua


$$\dfrac{d^2}{dx^2}(x^4-2x^3+x)$$\>$&diff(x^4-2\*x^3+x,x,2)


$$12\,x^2-12\,x$$Integral polinom


$$\int(3x^2-4x+1)\,dx$$\>$&integrate(3\*x^2-4\*x+1,x)


$$x^3-2\,x^2+x$$Integral dengan batas


$$\int_0^2 (x^2+1)\,dx$$\>$&integrate(x^2+1,x,0,2)


$$\frac{14}{3}$$## Soal Evaluasi Fungsi

Fungsi yang telah dibuat dapat dipanggil berkali-kali dengan masukan
berbeda. Ini merupakan langkah awal untuk melihat fungsi matematika
sebagai aturan yang menerima input dan menghasilkan output.


\>function g(x) := x^3 - 4\*x + 6

\>g(2), g(-1), g(0)


           6.00 
           9.00 
           6.00 

\>function h(x) := sqrt(x+4)

\>h(5), h(12)


           3.00 
           4.00 

\>function q(x) := sin(x)+cos(x)

\>q(0), q(pi/2), q(pi)


           1.00 
           0.03 
          -0.95 

Komposisi fungsi secara langsung


\>function p(x) := 2\*x+1

\>function r(x) := x^2-3

\>r(p(2)), p(r(2))


          22.00 
           3.00 

Nilai maksimum sederhana dari beberapa hasil perhitungan


\>max([g(-2),g(-1),g(0),g(1),g(2)])


           9.00 

## Soal Bilangan Kompleks

Latihan berikut menambahkan variasi operasi pada bilangan kompleks
sehingga hubungan antara bentuk a+bI, modulus, konjugat, dan akar
persamaan dapat diamati secara bertahap.


\>w1:=2+5\*I; w2:=4-3\*I;

\>w1+w2, w1-w2


                 6.00+2.00i 
                -2.00+8.00i 

\>w1\*w2


               23.00+14.00i 

\>w1/w2


                -0.28+1.04i 

Modulus bilangan kompleks


\>abs(w1), abs(w2)


           5.39 
           5.00 

Bagian real dan imajiner


\>re(w2), im(w2)


           4.00 
          -3.00 

Konjugat


\>conj(w2)


                 4.00+3.00i 

Pangkat bilangan kompleks


\>w1^2, w1^3


              -21.00+20.00i 
             -142.00-65.00i 

Persamaan kuadrat dengan diskriminan negatif


$$z^2+4z+13=0$$\>$&solve(z^2+4\*z+13=0,z)


$$\left[ z=-3\,i-2 , z=3\,i-2 \right] $$Persamaan kuadrat lain dengan akar kompleks


$$z^2-2z+10=0$$\>$&solve(z^2-2\*z+10=0,z)


$$\left[ z=1-3\,i , z=3\,i+1 \right] $$## Soal Operasi Kompleks Bertahap

Pada bagian ini, beberapa operasi ditempatkan berurutan. Cara tersebut
membantu melihat bagaimana satu hasil dapat dipakai sebagai masukan
untuk perhitungan berikutnya.


\>c1:=1+2\*I; c2:=3+4\*I;

\>c1\*c2


               -5.00+10.00i 

\>c1+c2


                 4.00+6.00i 

\>abs(c1+c2)


           7.21 

\>conj(c1\*c2)


               -5.00-10.00i 

Menuliskan bentuk kuadrat modulus


\>abs(c1)^2


           5.00 

Memeriksa identitas |z|^2 = z conjugate(z)


\>abs(c1)^2, c1\*conj(c1)


           5.00 
                 5.00+0.00i 

## Soal Pendalaman Fungsi Buatan Sendiri

Contoh berikut memperlihatkan bahwa fungsi dapat digunakan untuk
berbagai konteks, dari bentuk aljabar sederhana sampai rumus geometri
yang memiliki beberapa parameter.


\>function linear(x) := 4\*x-7

\>linear(0), linear(3), linear(-2)


          -7.00 
           5.00 
         -15.00 

\>function kuadrat(x) := x^2+2\*x-8

\>kuadrat(2), kuadrat(-4)


           0.00 
           0.00 

\>function nilaiMutlak(x) := abs(x)

\>nilaiMutlak(-7), nilaiMutlak(5)


           7.00 
           5.00 

Fungsi tiga variabel untuk volume balok


\>function VolumeBalok(p,l,t) := p\*l\*t

\>VolumeBalok(8,5,3)


         120.00 

Fungsi dua variabel untuk jarak pada koordinat


\>function Jarak2D(x1,y1,x2,y2) := sqrt((x2-x1)^2+(y2-y1)^2)

\>Jarak2D(1,2,4,6)


           5.00 

Fungsi untuk luas lingkaran


\>function LuasLingkaran(r) := pi\*r^2

\>LuasLingkaran(7)


         153.94 

Fungsi untuk keliling lingkaran


\>function KelilingLingkaran(r) := 2\*pi\*r

\>KelilingLingkaran(7)


          43.98 

## Soal Fungsi Bercabang

Percabangan membuat sebuah fungsi dapat memberikan hasil berbeda
sesuai kondisi input. Perhatikan tanda perbandingan karena perubahan
kecil pada kondisi dapat mengubah cabang mana yang dijalankan.


\>function diskon(harga,persen) := harga-harga\*persen/100

\>diskon(100000,10), diskon(250000,15)


       90000.00 
      212500.00 

\>function kategori(x) ...


     if x<0 then return -1;
     elseif x==0 then return 0;
     else return 1
     endif;
    endfunction
</pre>
\>kategori(-5), kategori(0), kategori(8)


          -1.00 
           0.00 
           1.00 

Fungsi tarif yang bergantung pada jarak


\>function ongkir(km) ...


     if km<=5 then return 10000;
     else return 10000+(km-5)*2000
     endif;
    endfunction
</pre>
\>ongkir(3), ongkir(8), ongkir(12)


       10000.00 
       16000.00 
       24000.00 

## Soal Persamaan

Variasi soal di bawah mencakup persamaan linear, kuadrat, pecahan, dan
sistem. Gunakan latihan ini untuk mengenali bentuk masalah sebelum
memilih perintah penyelesaian.


Persamaan linear satu variabel


$$5x-17=8$$\>$&solve(5\*x-17=8,x)


$$\left[ x=5 \right] $$Persamaan kuadrat


$$x^2-7x+10=0$$\>$&solve(x^2-7\*x+10=0,x)


$$\left[ x=5 , x=2 \right] $$Persamaan kuadrat dengan koefisien utama


$$3x^2+2x-8=0$$\>$&solve(3\*x^2+2\*x-8=0,x)


$$\left[ x=-2 , x=\frac{4}{3} \right] $$Persamaan pecahan


$$\dfrac{2x-1}{x+3}=4$$\>$&solve((2\*x-1)/(x+3)=4,x)


$$\left[ x=-\frac{13}{2} \right] $$Dua persamaan dua variabel


$$2x+3y=13,\quad x-y=1$$\>$&solve([2\*x+3\*y=13,x-y=1],[x,y])


$$\left[ \left[ x=\frac{16}{5} , y=\frac{11}{5} \right]  \right] $$Sistem persamaan lain


$$x+2y=8,\quad 3x-y=5$$\>$&solve([x+2\*y=8,3\*x-y=5],[x,y])


$$\left[ \left[ x=\frac{18}{7} , y=\frac{19}{7} \right]  \right] $$Tiga variabel


$$x+y+z=9,\quad 2x-y+z=6,\quad x+3y-z=4$$\>&kill(z); // hapus z=a+b\*i di Maxima agar tidak bentrok dengan solve

\>$&solve([x+y+z=9,2\*x-y+z=6,x+3\*y-z=4],[x,y,z])


$$\left[ \left[ x=\frac{7}{4} , y=\frac{19}{8} , z=\frac{39}{8}   \right]  \right] $$## Soal Persamaan dengan Parameter

Parameter dipakai untuk mewakili konstanta yang belum ditentukan
nilainya. Contoh ini memperlihatkan bahwa EMT juga dapat bekerja pada
bentuk aljabar yang umum, bukan hanya pada persamaan dengan angka
tertentu.


Menentukan akar untuk bentuk umum sederhana


$$ax+b=0$$\>$&solve(a\*x+b=0,x)


$$\left[ x=-\frac{b}{a} \right] $$Persamaan dengan konstanta


$$4x+3=2x+15$$\>$&solve(4\*x+3=2\*x+15,x)


$$\left[ x=6 \right] $$Memeriksa hasil dengan substitusi. Dari hasil solve diperoleh x=6.


\>nilai=6;

\>4\*nilai+3, 2\*nilai+15


          27.00 
          27.00 

\>(4\*nilai+3)-(2\*nilai+15)


           0.00 

## Soal Pertidaksamaan

Bentuk pertidaksamaan diperluas dari linear ke kuadrat, nilai mutlak,
dan sistem. Perhatikan bahwa jawaban pertidaksamaan perlu dibaca
sebagai himpunan nilai yang memenuhi semua syarat yang diberikan.


Pertidaksamaan linear satu variabel


$$3x-5>7$$\>&load(fourier\_elim)


    
            C:/Program Files/Euler x64/maxima/share/maxima/5.35.1/share/f\
    ourier_elim/fourier_elim.lisp
    

\>$&fourier\_elim([3\*x-5\>7],[x])


$$\left[ 4<x \right] $$Pertidaksamaan linear lain


$$2x+1\le 11$$\>$&fourier\_elim([2\*x+1<=11],[x])


$$\left[ x=5 \right] \lor \left[ x<5 \right] $$Pertidaksamaan kuadrat


$$x^2-9<0$$\>$&fourier\_elim([x^2-9<0],[x])


$$\left[ -3<x , x<3 \right] $$Pertidaksamaan kuadrat dengan akar berbeda


$$x^2-3x-4\ge 0$$\>$&fourier\_elim([x^2-3\*x-4\>=0],[x])


$$\left[ x=-1 \right] \lor \left[ x=4 \right] \lor \left[ 4<x   \right] \lor \left[ x<-1 \right] $$Nilai mutlak


$$|x+2|<4$$\>$&fourier\_elim([abs(x+2)<4],[x])


$$\left[ x<2 \right] $$Nilai mutlak dengan koefisien


$$|3x-1|\le 5$$\>$&fourier\_elim([abs(3\*x-1)<=5],[x])


$$\left[ x=2 \right] \lor \left[ x=-\frac{4}{3} \right] \lor \left[ -  \frac{4}{3}<x , x<2 \right] $$Sistem pertidaksamaan


$$x+y\le 10,\quad x-y\ge 2$$\>$&fourier\_elim([x+y<=10,x-y\>=2],[x,y])


$$\left[ x=6 , y=4 \right] \lor \left[ x=y+2 , y<4 \right] \lor   \left[ x=10-y , y<4 \right] \lor \left[ y+2<x , x<10-y , y<4   \right] $$Sistem pertidaksamaan tiga batas


$$x\ge 1,\quad y\ge 2,\quad x+y\le 9$$\>$&fourier\_elim([x\>=1,y\>=2,x+y<=9],[x,y])


$$\left[ x=7 , y=2 \right] \lor \left[ x=1 , y=8 \right] \lor \left[   x=9-y , 2<y , y<8 \right] \lor \left[ x=1 , y=2 \right] \lor \left[   y=2 , 1<x \right] \lor \left[ x=1 , 2<y , y<8 \right] \lor \left[ 1<  x , x<9-y , 2<y , y<8 \right] $$## Soal Interpretasi Pertidaksamaan

Contoh berikut sengaja dibuat sederhana agar perhatian tertuju pada
interpretasi batas. Setelah mendapatkan hasil dari EMT, tuliskan
kembali intervalnya dengan notasi matematika yang sesuai.


Batas bawah dan batas atas suatu variabel


$$4<x\le 9$$\>$&fourier\_elim([x\>4,x<=9],[x])


$$\left[ 4<x \right] $$Gabungan dua syarat


$$x\ge -3,\quad x<5$$\>$&fourier\_elim([x\>=-3,x<5],[x])


$$\left[ x=-3 \right] \lor \left[ -3<x , x<5 \right] $$## Soal Matriks

Operasi matriks pada bagian ini memperluas latihan dasar dengan
determinan, invers, pangkat matriks, identitas, penyelesaian sistem
linear, dan nilai eigen.


\>C:=[3,2;1,5]; D:=[2,-1;4,0];

\>C+D, C-D


           5.00        1.00 
           5.00        5.00 
           1.00        3.00 
          -3.00        5.00 

\>C\*D


           6.00       -2.00 
           4.00        0.00 

\>C.D


          14.00       -3.00 
          22.00       -1.00 

Determinan matriks


\>det(C), det(D)


          13.00 
           4.00 

Transpose


\>C'


           3.00        1.00 
           2.00        5.00 

Invers


\>&invert(@C), &invert(@D)


    
                                [  5      2  ]
                                [  --   - -- ]
                                [  13     13 ]
                                [            ]
                                [   1    3   ]
                                [ - --   --  ]
                                [   13   13  ]
    
    
                                  [      1 ]
                                  [  0   - ]
                                  [      4 ]
                                  [        ]
                                  [      1 ]
                                  [ - 1  - ]
                                  [      2 ]
    

Pangkat matriks


\>C^2


           9.00        4.00 
           1.00       25.00 

Matriks identitas


\>I2:=[1,0;0,1];

\>C.I2


           3.00        2.00 
           1.00        5.00 

Penyelesaian sistem dengan matriks


\>N:=[3,2;1,-1]; d:=[13;1];

\>fraction N\\d


            3 
            2 

Nilai eigen


\>eigenvalues(C)


                 2.27+0.00i              5.73+0.00i 

## Soal Vektor

Vektor dapat dipahami sebagai daftar komponen yang juga memiliki
struktur matematis. Latihan ini menekankan operasi komponen, hasil
kali titik, dan panjang vektor.


\>a:=[2,3,1]; b:=[1,-2,4];

\>a+b, a-b


           3.00        1.00        5.00 
           1.00        5.00       -3.00 

Perkalian skalar


\>3\*a, -2\*b


           6.00        9.00        3.00 
          -2.00        4.00       -8.00 

Hasil kali titik


\>sum(a\*b)


           0.00 

Panjang vektor


\>norm(a), norm(b)


           3.74 
           4.58 

Vektor lain untuk latihan


\>m:=[4,0,-3]; n:=[-1,2,5];

\>sum(m\*n)


         -19.00 

\>norm(m+n)


           4.12 

Sistem linear dengan vektor kolom


\>P:=[1,2;3,5]; q:=[9;22];

\>fraction P\\q


           -1 
            5 

## Soal Pedalaman Aplikasi Aljabar

Model aljabar pada bagian ini diambil dari situasi yang dekat dengan
kehidupan sehari-hari. Fokusnya adalah mengubah informasi verbal
menjadi operasi atau persamaan.


Harga barang setelah diskon Harga awal dan besar diskon diberikan
sebagai berikut.


$$P_0=200000,\quad d=0.15$$\>$&solve(d=200000-0.15\*200000,d)


$$\left[ d=170000 \right] $$Pajak sederhana Harga dan besar pajak diberikan sebagai berikut.


$$P=250000,\quad t=0.11$$\>250000+0.11\*250000


      277500.00 

Perbandingan umur Jumlah umur dua orang dan selisih umurnya diketahui.


$$x+y=34,\quad x-y=6$$\>$&solve([u+v=34,u-v=6],[u,v])


$$\left[  \right] $$Jarak, kecepatan, dan waktu Jarak tempuh dan kecepatan kendaraan
diketahui.


$$d=180,\quad v=60$$\>$&solve(60\*t=180,t)


$$\left[ t=3 \right] $$Pertumbuhan jumlah barang Nilai awal mengalami pertambahan persentase.


$$P_0=120,\quad r=0.25$$\>120+0.25\*120


         150.00 

Luas taman berbentuk persegi panjang Ukuran persegi panjang diberikan
berikut.


$$p=12,\quad l=8$$\>12\*8


          96.00 

Biaya berdasarkan banyak barang


\>function biaya(n) := 5000\*n+10000

\>biaya(3), biaya(8), biaya(15)


       25000.00 
       50000.00 
       85000.00 

Persamaan biaya dua pilihan Dua pilihan biaya dinyatakan sebagai
fungsi banyak penggunaan x.


$$A=10000+5000x,\quad B=25000+2500x$$\>$&solve(10000+5000\*x=25000+2500\*x,x)


$$\left[ x=6 \right] $$## Soal Aplikasi Optimasi Sederhana

Optimasi sederhana biasanya dimulai dari hubungan antara biaya,
pendapatan, ukuran, atau jumlah produksi. Contoh-contoh berikut
menunjukkan bagaimana hubungan tersebut dapat dihitung dengan fungsi
atau persamaan aljabar.


Luas persegi dengan keliling tertentu Keliling persegi diketahui.


$$K=40$$\>s:=40/4; s^2


         100.00 

Harga rata-rata tiga barang


\>harga1:=45000; harga2:=52000; harga3:=38000;

\>(harga1+harga2+harga3)/3


       45000.00 

Keuntungan Pendapatan dan biaya diketahui.


$$R=500000,\quad C=350000$$\>500000-350000


      150000.00 

Keuntungan sebagai fungsi jumlah produk


\>function untung(n) := 7000\*n-50000

\>untung(5), untung(10), untung(20)


      -15000.00 
       20000.00 
       90000.00 

Titik impas


$$7000x-50000=0$$\>$&solve(7000\*x-50000=0,x)


$$\left[ x=\frac{50}{7} \right] $$## RINGKASAN MATERI DAN LATIHAN TERPADU

Bagian ini menggabungkan beberapa keterampilan yang telah dipelajari
sebelumnya. Tujuannya bukan memperkenalkan sintaks baru, melainkan
membiasakan Anda berpindah dari satu konsep ke konsep lain dalam satu
alur penyelesaian.


Ketika mengerjakan latihan terpadu, perhatikan jenis masalahnya
terlebih dahulu. Jika bentuknya ekspresi aljabar, pertimbangkan
expand(), factor(), atau ratsimp(). Jika berbentuk persamaan, gunakan
solve(). Untuk pertidaksamaan, gunakan perintah yang sesuai dengan
bentuk batasnya. Untuk matriks dan vektor, simpan objeknya sebagai
variabel agar operasi lanjutan lebih mudah dilakukan.


Latihan terpadu 1: sederhanakan ekspresi Sederhanakan bentuk aljabar
berikut.


$$2(3x-4)+5(x+2)-3x$$\>$&expand(2\*(3\*x-4)+5\*(x+2)-3\*x)


$$8\,x+2$$Latihan terpadu 2: faktorkan Faktorkan bentuk aljabar berikut.


$$2x^2+9x+10$$\>$&factor(2\*x^2+9\*x+10)


$$\left(x+2\right)\,\left(2\,x+5\right)$$Latihan terpadu 3: turunan


$$\dfrac{d}{dx}(2x^5-3x^3+x)$$\>$&diff(2\*x^5-3\*x^3+x,x)


$$10\,x^4-9\,x^2+1$$Latihan terpadu 4: integral


$$\int(6x^2-4x+3)\,dx$$\>$&integrate(6\*x^2-4\*x+3,x)


$$2\,x^3-2\,x^2+3\,x$$Latihan terpadu 5: persamaan


$$4x^2-12x+9=0$$\>$&solve(4\*x^2-12\*x+9=0,x)


$$\left[ x=\frac{3}{2} \right] $$Latihan terpadu 6: sistem persamaan


$$2x+y=11,\quad x+2y=10$$\>$&solve([2\*x+y=11,x+2\*y=10],[x,y])


$$\left[ \left[ x=4 , y=3 \right]  \right] $$Latihan terpadu 7: pertidaksamaan


$$x^2-5x+6\le 0$$\>&load(fourier\_elim)


    
            C:/Program Files/Euler x64/maxima/share/maxima/5.35.1/share/f\
    ourier_elim/fourier_elim.lisp
    

\>$&fourier\_elim([x^2-5\*x+6<=0],[x])


$$\left[ x=2 \right] \lor \left[ x=3 \right] \lor \left[ 2<x , x<3   \right] $$Latihan terpadu 8: matriks


\>R:=[2,3;1,4];

\>S:=R^2


           4.00        9.00 
           1.00       16.00 

\>det(R), S


           5.00 
           4.00        9.00 
           1.00       16.00 

Latihan terpadu 9: vektor


\>r:=[2,-1,3]; svec:=[1,4,-2];

\>r+svec


           3.00        3.00        1.00 

\>sum(r\*svec)


          -8.00 

Latihan terpadu 10: masalah cerita Dua bilangan memenuhi jumlah dan
hasil kali berikut.


$$x+y=25,\quad xy=150$$\>$&solve([m+n=25,m\*n=150],[m,n])


$$\left[ \left[ m=10 , n=15 \right]  , \left[ m=15 , n=10 \right]    \right] $$## LATIHAN MANDIRI TAMBAHAN

Latihan mandiri berikut dirancang sebagai penguatan. Sebaiknya
kerjakan terlebih dahulu secara manual, lalu masukkan model atau
jawabannya ke EMT untuk memeriksa perhitungan. Dengan cara ini, EMT
berfungsi sebagai alat bantu verifikasi sekaligus sebagai sarana
membiasakan diri dengan sintaks komputasi matematika.


Cobalah juga mengganti angka pada setiap soal dengan nilai lain dan
amati apakah bentuk perintah yang sama masih dapat digunakan.
Kebiasaan tersebut akan membantu Anda memahami pola, bukan hanya
menghafalkan satu contoh.


Kerjakan perintah-perintah berikut pada EMT dan amati hasilnya.


Sederhanakan bentuk berikut.


$$\dfrac{x^2-16}{x-4}$$\>$&ratsimp((x^2-16)/(x-4))


$$x+4$$Jabarkan bentuk berikut.


$$(x+3)^4$$\>$&expand((x+3)^4)


$$x^4+12\,x^3+54\,x^2+108\,x+81$$Faktorkan bentuk berikut.


$$3x^2-11x+6$$\>$&factor(3\*x^2-11\*x+6)


$$\left(x-3\right)\,\left(3\,x-2\right)$$Hitung bentuk berikut.


$$\sin^2\left(\frac{\pi}{6}\right)+\cos^2\left(\frac{\pi}{6}\right)$$\>sin(pi/6)^2+cos(pi/6)^2


           0.75 

$$\dfrac{d}{dx}(x^2+4x+7)$$\>$&diff(x^2+4\*x+7,x)


$$2\,x+4$$$$\int_1^3 2x\,dx$$\>$&integrate(2\*x,x,1,3)


$$8$$$$z^2-6z+13=0$$\>$&solve(z^2-6\*z+13=0,z)


$$\left[ z=3-2\,i , z=2\,i+3 \right] $$$$5x-2\ge 13$$\>&load(fourier\_elim)


    
            C:/Program Files/Euler x64/maxima/share/maxima/5.35.1/share/f\
    ourier_elim/fourier_elim.lisp
    

\>$&fourier\_elim([5\*x-2\>=13],[x])


$$\left[ x=3 \right] \lor \left[ 3<x \right] $$$$x+2y=7,\quad 3x-y=8$$\>$&solve([x+2\*y=7,3\*x-y=8],[x,y])


$$\left[ \left[ x=\frac{23}{7} , y=\frac{13}{7} \right]  \right] $$Matriks dan determinan


\>T:=[4,1;2,3];

\>det(T), T', &invert(@T)


          10.00 
           4.00        2.00 
           1.00        3.00 
    
                                [ 3      1  ]
                                [ --   - -- ]
                                [ 10     10 ]
                                [           ]
                                [   1   2   ]
                                [ - -   -   ]
                                [   5   5   ]
    

Vektor dan norm


\>t:=[6,2,-3];

\>norm(t), sum(t\*t)


           7.00 
          49.00 

Soal cerita luas Diketahui luas persegi panjang dan panjangnya.


$$L=72,\quad p=10$$\>$&solve(10\*l=72,l)


$$\left[ l=\frac{36}{5} \right] $$Soal cerita aritmetika Jumlah tiga bilangan berurutan diketahui.


$$x+(x+1)+(x+2)=72$$\>$&solve(n+(n+1)+(n+2)=72,n)


$$\left[ n=23 \right] $$Soal cerita campuran Harga dua buku dan tiga pena diketahui.


$$2B+3P=31000$$Harga empat buku dan satu pena diketahui.


$$4B+P=29000$$\>$&solve([2\*b+3\*p=31000,4\*b+p=29000],[b,p])


$$\left[ \left[ b=5600 , p=6600 \right]  \right] $$## PENGUATAN SINTAKS DASAR

Sebelum masuk ke latihan tambahan, bagian ini merangkum kebiasaan
penulisan yang membantu menjaga perintah tetap mudah dibaca dan mudah
dijalankan. Gunakan := untuk membuat variabel, tanda kurung untuk
memperjelas urutan operasi, dan tanda koma atau titik koma untuk
memisahkan beberapa instruksi dalam satu baris.


Perintah yang akan dijalankan selalu ditempatkan pada baris yang
diawali dengan &gt;. Sementara bentuk matematika yang ingin ditampilkan
sebagai LaTeX ditempatkan pada baris komentar tersendiri dengan format
"latex:". Pemisahan ini sengaja dipakai agar soal dan perintah tidak
tercampur serta lebih mudah dibaca pada notebook.


Menentukan dua variabel sekaligus.


\>x:=4; y:=7; x+y


          11.00 

Memeriksa hasil dari perhitungan sebelumnya.


\>2\*x+3\*y


          29.00 

Menyimpan hasil perhitungan ke variabel baru.


\>z:=2\*x+3\*y; z^2


         841.00 

Menggunakan tanda kurung untuk menjaga urutan operasi.


\>2\*(3+5)^2


         128.00 

Mengubah tampilan pecahan menjadi bentuk yang lebih mudah dibaca.


\>fraction(1/3+1/6)


    1/2

Menggunakan hasil sebelumnya melalui simbol %.


\>7/3


           2.33 

\>2\*%


           4.67 

Menuliskan beberapa hasil dalam satu baris.


\>a:=5; b:=2; a+b, a-b, a\*b, a/b


           7.00 
           3.00 
          10.00 
           2.50 

## Soal Variasi Latihan Aljabar

Latihan pada bagian ini memperluas keterampilan manipulasi ekspresi.
Perhatikan perbedaan fungsi expand(), factor(), dan ratsimp().
expand() digunakan untuk membuka perkalian, factor() mencari bentuk
faktor, sedangkan ratsimp() membantu menyederhanakan ekspresi
rasional.


Perkalian dua binomial.


$$(x+5)(x-3)$$\>$&expand((x+5)\*(x-3))


$$x^2+2\,x-15$$Perkalian tiga faktor sederhana.


$$2x(x-4)(x+1)$$\>$&expand(2\*x\*(x-4)\*(x+1))


$$2\,x^3-6\,x^2-8\,x$$Pengurangan dua polinom.


$$(7x^3-2x^2+x-6)-(3x^3+x^2-4x+1)$$\>$&expand((7\*x^3-2\*x^2+x-6)-(3\*x^3+x^2-4\*x+1))


$$4\,x^3-3\,x^2+5\,x-7$$Faktorisasi polinom kubik.


$$x^3-6x^2+11x-6$$\>$&factor(x^3-6\*x^2+11\*x-6)


$$\left(x-3\right)\,\left(x-2\right)\,\left(x-1\right)$$Faktorisasi dengan koefisien lebih besar.


$$6x^2-13x-5$$\>$&factor(6\*x^2-13\*x-5)


$$\left(2\,x-5\right)\,\left(3\,x+1\right)$$Penyederhanaan rasional.


$$\frac{x^2-9}{x^2+6x+9}$$\>$&ratsimp((x^2-9)/(x^2+6\*x+9))


$$\frac{x-3}{x+3}$$Penyederhanaan pecahan dengan faktor berbeda.


$$\frac{2x^2+8x}{4x}$$\>$&ratsimp((2\*x^2+8\*x)/(4\*x))


$$\frac{x+4}{2}$$Substitusi dua variabel secara langsung.


$$x=2,\ y=-3,\ 3x^2-2xy+y^2$$\>3\*2^2-2\*2\*(-3)+(-3)^2


          33.00 

Substitusi ke dalam bentuk yang memiliki pangkat negatif.


$$a=2,\ b=4,\ a^{-1}+b^{-1}$$\>2^-1+4^-1


           0.75 

## Soal Pangkat, Akar, dan Bentuk Pecahan

Bagian ini menekankan hubungan antara pangkat, akar, dan pecahan.
Penulisan pangkat menggunakan ^, sedangkan akar dapat dinyatakan
dengan sqrt() atau sebagai pangkat pecahan. Saat menggunakan pecahan,
tanda kurung membantu menjaga struktur ekspresi.


Pangkat dengan basis sama.


$$x^3x^5$$\>$&ratsimp(x^3\*x^5)


$$x^8$$Pembagian pangkat dengan basis sama.


$$\frac{x^8}{x^3}$$\>$&ratsimp(x^8/x^3)


$$x^5$$Pangkat negatif.


$$x^{-4}$$\>$&ratsimp(x^-4)


$$\frac{1}{x^4}$$Pangkat dari pangkat.


$$(x^2y^3)^2$$\>$&ratsimp((x^2\*y^3)^2)


$$x^4\,y^6$$Akar kuadrat.


$$\sqrt{144}$$\>sqrt(144)


          12.00 

Akar tiga sebagai pangkat.


$$\sqrt[3]{343}$$\>343^(1/3)


           7.00 

Gabungan akar dan pangkat.


$$\sqrt{81}+2^5$$\>sqrt(81)+2^5


          41.00 

Penyederhanaan pecahan berpangkat.


$$\frac{x^5}{x^2}$$\>$&ratsimp(x^5/x^2)


$$x^3$$## Soal Fungsi Matematika Tambahan

EMT menyediakan banyak fungsi matematika standar. Contoh berikut tetap
berada dalam lingkup perhitungan aljabar karena setiap fungsi
digunakan untuk menghasilkan atau memeriksa nilai matematika. Ingat
bahwa trigonometri secara default menggunakan radian; simbol derajat
dapat digunakan ketika soal diberikan dalam satuan derajat.


Nilai fungsi sinus dan kosinus.


$$\sin\left(\frac{\pi}{2}\right)+\cos(0)$$\>sin(pi/2)+cos(0)


           1.03 

Tangen pada sudut sederhana.


$$\tan\left(\frac{\pi}{4}\right)$$\>tan(pi/4)


           1.00 

Sudut dalam derajat.


$$\sin(30^\circ)$$\>sin(30°)


           0.01 

Logaritma natural.


$$\ln(25)$$\>log(25)


           3.22 

Logaritma basis 10.


$$\log_{10}(1000)$$\>log10(1000)


           3.00 

Eksponensial.


$$e^3$$\>E^3


          20.09 

Nilai absolut.


$$|-17|$$\>abs(-17)


          17.00 

Pembulatan ke bawah.


\>floor(7.9)


           7.00 

Pembulatan ke atas.


\>ceil(7.1)


           8.00 

Sisa pembagian.


\>mod(29,6)


           5.00 

## Soal Turunan dan Integral Tambahan

Turunan digunakan untuk menentukan laju perubahan suatu fungsi,
sedangkan integral dapat digunakan untuk menghitung antiturunan atau
luas pada interval tertentu. Gunakan diff() untuk turunan dan
integrate() untuk integral simbolik.


Turunan fungsi pangkat.


$$\frac{d}{dx}(7x^5-4x^2+9)$$\>$&diff(7\*x^5-4\*x^2+9,x)


$$35\,x^4-8\,x$$Turunan fungsi hasil kali.


$$\frac{d}{dx}(x^2(x+3))$$\>$&diff(x^2\*(x+3),x)


$$x^2+2\,x\,\left(x+3\right)$$Turunan ketiga.


$$\frac{d^3}{dx^3}(x^6)$$\>$&diff(x^6,x,3)


$$120\,x^3$$Integral polinom.


$$\int(5x^4-2x+1)\,dx$$\>$&integrate(5\*x^4-2\*x+1,x)


$$x^5-x^2+x$$Integral tentu sederhana.


$$\int_0^3 x^2\,dx$$\>$&integrate(x^2,x,0,3)


$$9$$Integral fungsi konstan.


$$\int_2^7 4\,dx$$\>$&integrate(4,x,2,7)


$$20$$## Soal Bilangan Kompleks

Pada latihan bilangan kompleks, buat variabelnya terlebih dahulu
sebelum memanggil operasi berikutnya. EMT menggunakan I sebagai satuan
imajiner. Fungsi standar re(), im(), dan conj() dapat digunakan untuk
membaca bagian real, bagian imajiner, dan konjugat bilangan kompleks.


Mendefinisikan dua bilangan kompleks.


\>zA:=3+4\*I; zB:=1-2\*I;


Penjumlahan dan pengurangan.


\>zA+zB, zA-zB


                 4.00+2.00i 
                 2.00+6.00i 

Perkalian.


\>zA\*zB


                11.00-2.00i 

Pembagian.


\>zA/zB


                -1.00+2.00i 

Modulus.


\>abs(zA)


           5.00 

Bagian real dan imajiner.


\>re(zA), im(zA)


           3.00 
           4.00 

Konjugat.


\>conj(zA)


                 3.00-4.00i 

Argumen bilangan kompleks.


\>arg(zA)


           0.93 

Akar persamaan dengan diskriminan negatif.


$$x^2-4x+13=0$$\>$&solve(x^2-4\*x+13=0,x)


$$\left[ x=2-3\,i , x=3\,i+2 \right] $$Akar kompleks dengan koefisien utama bukan 1.


$$2x^2+4x+10=0$$\>$&solve(2\*x^2+4\*x+10=0,x)


$$\left[ x=-2\,i-1 , x=2\,i-1 \right] $$## Soal Hubungan Modulus dan Konjugat

Latihan ini digunakan untuk melihat hubungan aljabar antara z,
konjugat z, dan modulus. Kerjakan perintah secara berurutan sehingga
variabel yang digunakan telah tersedia sebelum operasi berikutnya
dipanggil.


\>z:=2+3\*I;

\>abs(z)^2


          13.00 

\>z\*conj(z)


                13.00+0.00i 

\>re(z), im(z)


           2.00 
           3.00 

\>arg(z)


           0.98 

## Soal Fungsi Buatan Sendiri

Fungsi buatan sendiri dapat digunakan untuk mengubah rumus matematika
menjadi alat hitung yang dapat dipanggil berulang kali. Penamaan
parameter sebaiknya dibuat jelas agar fungsi mudah dipahami ketika
dibaca kembali.


Fungsi luas segitiga.


\>function luasSegitiga(a,t) := a\*t/2

\>luasSegitiga(10,7), luasSegitiga(15,8)


          35.00 
          60.00 

Fungsi volume tabung.


\>function volumeTabung(r,t) := pi\*r^2\*t

\>volumeTabung(3,10)


         282.74 

Fungsi jarak dua titik.


\>function jarak(x1,y1,x2,y2) := sqrt((x2-x1)^2+(y2-y1)^2)

\>jarak(0,0,3,4)


           5.00 

Fungsi nilai fungsi kuadrat.


\>function kuadratBaru(x) := 2\*x^2-7\*x+3

\>kuadratBaru(1), kuadratBaru(4)


          -2.00 
           7.00 

Komposisi fungsi.


\>function fbaru(x) := 2\*x+3

\>function gbaru(x) := x^2-1

\>gbaru(fbaru(2)), fbaru(gbaru(2))


          48.00 
           9.00 

Fungsi yang mengembalikan tarif berbeda berdasarkan masukan.


\>function tarifKirim(km) ...


     if km<=10 then return 15000;
     else return 15000+(km-10)*2500
     endif;
    endfunction
</pre>
\>tarifKirim(8), tarifKirim(14)


       15000.00 
       25000.00 

## Soal Latihan Fungsi Bercabang

Fungsi bercabang cocok digunakan pada model yang memiliki beberapa
aturan. Saat menulis kondisi, periksa kembali batas menggunakan &lt;, &gt;,
&lt;=, &gt;=, dan == agar daerah yang diinginkan tidak bertumpang tindih
atau terlewat.


Menentukan tanda suatu bilangan.


\>function tandaBilangan(x) ...


     if x<0 then return -1;
     elseif x==0 then return 0;
     else return 1
     endif;
    endfunction
</pre>
\>tandaBilangan(-9), tandaBilangan(0), tandaBilangan(12)


          -1.00 
           0.00 
           1.00 

Menentukan biaya berdasarkan jumlah item.


\>function biayaItem(n) ...


     if n<=5 then return 3000*n;
     else return 15000+(n-5)*2500
     endif;
    endfunction
</pre>
\>biayaItem(3), biayaItem(7), biayaItem(12)


        9000.00 
       20000.00 
       32500.00 

Menentukan bonus berdasarkan nilai.


\>function bonus(nilai) ...


     if nilai>=85 then return 100;
     elseif nilai>=70 then return 75;
     else return 50
     endif;
    endfunction
</pre>
\>bonus(90), bonus(78), bonus(65)


         100.00 
          75.00 
          50.00 

## Soal Persamaan yang Beragam

Untuk setiap persamaan, identifikasi dahulu bentuknya. Persamaan
linear biasanya menghasilkan satu nilai, sedangkan persamaan kuadrat
dapat mempunyai dua, satu, atau tidak mempunyai akar real. Sistem
persamaan membutuhkan daftar persamaan dan daftar variabel yang
dicari.


Persamaan linear dengan koefisien pecahan.


$$\frac{x}{3}+5=9$$\>$&solve(x/3+5=9,x)


$$\left[ x=12 \right] $$Persamaan linear dengan ruas kanan berbentuk ekspresi.


$$7x-4=2x+16$$\>$&solve(7\*x-4=2\*x+16,x)


$$\left[ x=4 \right] $$Persamaan kuadrat yang mempunyai satu akar ganda.


$$x^2-10x+25=0$$\>$&solve(x^2-10\*x+25=0,x)


$$\left[ x=5 \right] $$Persamaan kuadrat dengan dua akar real.


$$x^2-2x-15=0$$\>$&solve(x^2-2\*x-15=0,x)


$$\left[ x=-3 , x=5 \right] $$Sistem dua variabel.


$$4x+y=17,\quad 2x-y=7$$\>$&solve([4\*x+y=17,2\*x-y=7],[x,y])


$$\left[ \left[ x=4 , y=1 \right]  \right] $$Sistem tiga variabel.


$$x+y+z=6,\quad 2x-y+z=3,\quad x+2y-z=4$$\>&kill(z); // hapus z=a+b\*i di Maxima agar tidak bentrok dengan solve

\>$&solve([x+y+z=6,2\*x-y+z=3,x+2\*y-z=4],[x,y,z])


$$\left[ \left[ x=\frac{11}{7} , y=\frac{16}{7} , z=\frac{15}{7}   \right]  \right] $$Verifikasi dengan substitusi hasil yang diperoleh. Untuk sistem
4x+y=17 dan 2x-y=7, diperoleh x=4 dan y=1.


\>hasilx=4; hasily=1;

\>4\*hasilx+hasily, 2\*hasilx-hasily


          17.00 
           7.00 

\>(4\*hasilx+hasily-17), (2\*hasilx-hasily-7)


           0.00 
           0.00 

## Soal Cerita Persamaan

Model aljabar akan lebih mudah dipahami jika informasi verbal
diterjemahkan ke dalam variabel terlebih dahulu. Tulis nama variabel,
susun persamaan, kemudian jalankan solve().


Jumlah dua bilangan adalah 42 dan selisihnya 8.


$$x+y=42,\quad x-y=8$$\>$&solve([x+y=42,x-y=8],[x,y])


$$\left[ \left[ x=25 , y=17 \right]  \right] $$Harga dua barang diketahui dari dua transaksi berbeda.


$$2A+B=47000,\quad A+3B=56000$$\>$&solve([2\*A+B=47000,A+3\*B=56000],[A,B])


$$\left[  \right] $$Panjang dan lebar diketahui dari keliling.


$$2(p+l)=50,\quad p-l=5$$\>$&solve([2\*(p+l)=50,p-l=5],[p,l])


$$\left[ \left[ p=15 , l=10 \right]  \right] $$## Soal Pertidaksamaan

Pertidaksamaan harus dibaca sebagai syarat yang dipenuhi oleh
variabel. Setelah perintah dijalankan, perhatikan apakah batasnya
termasuk atau tidak. Untuk sistem, semua syarat harus dipenuhi secara
bersamaan.


Pertidaksamaan linear.


$$4x-9<15$$\>&load(fourier\_elim)


    
            C:/Program Files/Euler x64/maxima/share/maxima/5.35.1/share/f\
    ourier_elim/fourier_elim.lisp
    

\>$&fourier\_elim([4\*x-9<15],[x])


$$\left[ x<6 \right] $$Pertidaksamaan linear dengan batas tertutup.


$$5x+3\ge 18$$\>$&fourier\_elim([5\*x+3\>=18],[x])


$$\left[ x=3 \right] \lor \left[ 3<x \right] $$Pertidaksamaan kuadrat.


$$x^2-5x+6>0$$\>$&fourier\_elim([x^2-5\*x+6\>0],[x])


$$\left[ 3<x \right] \lor \left[ x<2 \right] $$Pertidaksamaan kuadrat lainnya.


$$x^2+x-6\le 0$$\>$&fourier\_elim([x^2+x-6<=0],[x])


$$\left[ x=-3 \right] \lor \left[ x=2 \right] \lor \left[ -3<x , x<2   \right] $$Pertidaksamaan nilai mutlak.


$$|x-4|<3$$\>$&fourier\_elim([abs(x-4)<3],[x])


$$\left[ 1<x \right] $$Sistem pertidaksamaan linear.


$$x+y\le 12,\quad x\ge 2,\quad y\ge 1$$\>$&fourier\_elim([x+y<=12,x\>=2,y\>=1],[x,y])


$$\left[ x=2 , y=1 \right] \lor \left[ x=11 , y=1 \right] \lor   \left[ y=1 , 2<x \right] \lor \left[ x=2 , y=10 \right] \lor \left[   x=2 , 1<y , y<10 \right] \lor \left[ x=12-y , 1<y , y<10 \right]   \lor \left[ 2<x , x<12-y , 1<y , y<10 \right] $$Sistem dengan tiga variabel.


$$x+y+z\le 10,\quad x\ge 1,\quad y\ge 2,\quad z\ge 0$$\>&kill(z); // hapus z=a+b\*i di Maxima agar tidak bentrok dengan solve

\>$&fourier\_elim([x+y+z<=10,x\>=1,y\>=2,z\>=0],[x,y,z])


$$\left[ x=1 , y=2 , z=0 \right] \lor \left[ x=8 , y=2 , z=0 \right]   \lor \left[ y=2 , z=0 , 1<x \right] \lor \left[ x=1 , y=9 , z=0   \right] \lor \left[ x=1 , z=0 , 2<y , y<9 \right] \lor \left[ y=10-  x , z=0 , 1<x \right] \lor \left[ z=0 , 1<x , x<10-y , 2<y , y<9   \right] \lor \left[ x=1 , y=2 , z=7 \right] \lor \left[ x=1 , y=2   , 0<z , z<7 \right] \lor \left[ x=8-z , y=2 , 0<z , z<7 \right]   \lor \left[ y=2 , 1<x , x<8-z , 0<z , z<7 \right] \lor \left[ x=1 ,   y=9-z , 0<z , z<7 \right] \lor \left[ x=1 , 2<y , y<9-z , 0<z , z<7   \right] \lor \left[ x=-z-y+10 , 2<y , y<9-z , 0<z , z<7 \right]   \lor \left[ 1<x , x<-z-y+10 , 2<y , y<9-z , 0<z , z<7 \right] $$## Soal Interpretasi Pertidaksamaan

Setelah memperoleh hasil dari EMT, tuliskan kembali solusi menggunakan
notasi interval atau kalimat matematika. Perhatikan perbedaan tanda
kurung siku dan kurung biasa ketika batas termasuk atau tidak
termasuk.


Dua batas terbuka.


$$-2<x<6$$\>$&fourier\_elim([x\>-2,x<6],[x])


$$\left[ -2<x , x<6 \right] $$Batas bawah tertutup dan atas terbuka.


$$1\le x<9$$\>$&fourier\_elim([x\>=1,x<9],[x])


$$\left[ x=1 \right] \lor \left[ 1<x \right] $$Batas atas tertutup.


$$-5<x\le 3$$\>$&fourier\_elim([x\>-5,x<=3],[x])


$$\left[ x=3 \right] \lor \left[ -5<x , x<3 \right] $$## Soal Matriks dan Vektor

Matriks dapat dipakai untuk menyajikan sistem persamaan, sedangkan
vektor digunakan untuk mewakili kumpulan komponen. Selain operasi
dasar, perhatikan determinan, transpose, invers, dan penyelesaian
sistem menggunakan operator matriks.


Matriks baru.


\>A1:=[4,2;1,3]; B1:=[1,5;2,0];


Penjumlahan dan pengurangan.


\>A1+B1, A1-B1


           5.00        7.00 
           3.00        3.00 
           3.00       -3.00 
          -1.00        3.00 

Perkalian matriks.


\>A1.B1


           8.00       20.00 
           7.00        5.00 

Perkalian elemen per elemen.


\>A1\*B1


           4.00       10.00 
           2.00        0.00 

Determinan.


\>det(A1)


          10.00 

Transpose.


\>A1'


           4.00        1.00 
           2.00        3.00 

Invers.


\>&invert(@A1)


    
                                [  3      1 ]
                                [  --   - - ]
                                [  10     5 ]
                                [           ]
                                [   1    2  ]
                                [ - --   -  ]
                                [   10   5  ]
    

Pangkat matriks.


\>A1^2


          16.00        4.00 
           1.00        9.00 

Nilai eigen.


\>eigenvalues(A1)


                 5.00+0.00i              2.00+0.00i 

Vektor.


\>pvec:=[2,4,-1]; qvec:=[-1,3,5];

\>pvec+qvec


           1.00        7.00        4.00 

Perkalian skalar.


\>3\*pvec, -2\*qvec


           6.00       12.00       -3.00 
           2.00       -6.00      -10.00 

Hasil kali titik.


\>sum(pvec\*qvec)


           5.00 

Norma vektor.


\>norm(pvec)


           4.58 

## Soal Sistem Linear Matriks

Sistem linear Ax=b dapat diselesaikan secara ringkas menggunakan
operasi matriks. Bentuk matriks membantu menunjukkan hubungan antara
koefisien sistem dan konstanta.


Sistem dua variabel.


$$2x+y=9,\quad 3x+4y=18$$\>M2:=[2,1;3,4]; b2:=[9;18];

\>fraction M2\\b2


         18/5 
          9/5 

Sistem tiga variabel.


$$x+y+z=6,\quad 2x-y+z=3,\quad x+2y+2z=8$$\>M3:=[1,1,1;2,-1,1;1,2,2]; b3:=[6;3;8];

\>fraction M3\\b3


            4 
          7/2 
         -3/2 

## Soal Aplikasi ALjabar dalam Kehidupan Sehari-hari

Bagian ini menambah contoh soal cerita agar konsep aljabar tidak
berhenti pada manipulasi simbol. Setiap masalah dimulai dari
identifikasi variabel, kemudian dituliskan hubungan matematikanya dan
diselesaikan menggunakan EMT.


Harga setelah diskon.


$$P_0=320000,\quad d=0.20$$\>320000\*(1-0.20)


      256000.00 

Harga setelah diskon dan pajak.


$$P_0=400000,\quad d=0.10,\quad t=0.11$$\>400000\*(1-0.10)\*(1+0.11)


      399600.00 

Waktu perjalanan.


$$d=240,\quad v=80$$\>240/80


           3.00 

Jarak perjalanan dari dua tahap kecepatan.


$$d_1=120,\quad v_1=60,\quad d_2=90,\quad v_2=45$$\>120/60+90/45


           4.00 

Rata-rata nilai.


\>nilai1:=78; nilai2:=85; nilai3:=91;

\>(nilai1+nilai2+nilai3)/3


          84.67 

Total biaya tetap dan biaya variabel.


\>function totalBiaya(n) := 25000+6000\*n

\>totalBiaya(5), totalBiaya(10), totalBiaya(20)


       55000.00 
       85000.00 
      145000.00 

Titik impas sederhana.


$$9000x-45000=0$$\>$&solve(9000\*x-45000=0,x)


$$\left[ x=5 \right] $$Luas persegi panjang dari ukuran yang diketahui.


$$p=18,\quad l=7$$\>18\*7


         126.00 

Luas dari keliling dan selisih sisi.


$$2(p+l)=50,\quad p-l=5$$\>$&solve([2\*(p+l)=50,p-l=5],[p,l])


$$\left[ \left[ p=15 , l=10 \right]  \right] $$## Soal Model Aljabar

Model sederhana berikut menghubungkan jumlah produksi, pendapatan,
biaya, dan keuntungan. Angka digunakan sebagai contoh latihan,
sedangkan modelnya dapat diganti dengan konteks lain sesuai kebutuhan.


Fungsi pendapatan.


\>function pendapatan(n) := 12000\*n


Fungsi biaya.


\>function biayaProduksi(n) := 50000+7000\*n


Fungsi keuntungan.


\>function keuntungan(n) := pendapatan(n)-biayaProduksi(n)

\>keuntungan(5), keuntungan(10), keuntungan(20)


      -25000.00 
           0.00 
       50000.00 

Titik impas dari model fungsi keuntungan.


$$12000x-(50000+7000x)=0$$\>$&solve(12000\*x-(50000+7000\*x)=0,x)


$$\left[ x=10 \right] $$## Modifikasi Soal

Salah satu cara belajar menggunakan EMT adalah memodifikasi angka pada
soal lalu mengamati perubahan hasil. Pola perintah tidak harus diubah
selama struktur masalah tetap sama. Dengan demikian, satu contoh dapat
menjadi banyak latihan baru.


Contoh pertama: ubah koefisien persamaan kuadrat.


$$ x^2-8x+15=0$$\>$&solve(x^2-8\*x+15=0,x)


$$\left[ x=3 , x=5 \right] $$Coba ubah menjadi persamaan berikut.


$$x^2-10x+21=0$$\>$&solve(x^2-10\*x+21=0,x)


$$\left[ x=3 , x=7 \right] $$Contoh kedua: ubah bentuk pecahan.


$$\frac{x^2-25}{x-5}$$\>$&ratsimp((x^2-25)/(x-5))


$$x+5$$Contoh ketiga: ubah matriks.


\>A2:=[5,1;2,4];

\>det(A2), A2'


          18.00 
           5.00        2.00 
           1.00        4.00 

Contoh keempat: ubah vektor.


\>v2:=[5,-2,4];

\>norm(v2), sum(v2\*v2)


           6.71 
          45.00 

Contoh kelima: ubah fungsi.


\>function fmod(x) := 3\*x^2-4\*x+2

\>fmod(-2), fmod(0), fmod(3)


          22.00 
           2.00 
          17.00 

## Latihan Tambahan

Paket ini dapat digunakan sebagai bagian latihan akhir. Kerjakan
manual terlebih dahulu, kemudian jalankan EMT untuk memeriksa hasil.
Untuk setiap soal, pastikan bentuk LaTeX ditulis pada baris tersendiri
sebelum perintah EMT.


Soal 1: ekspansi.


$$(2x-1)(x+6)$$\>$&expand((2\*x-1)\*(x+6))


$$2\,x^2+11\,x-6$$Soal 2: faktorisasi.


$$x^2+7x+12$$\>$&factor(x^2+7\*x+12)


$$\left(x+3\right)\,\left(x+4\right)$$Soal 3: penyederhanaan pecahan.


$$\frac{x^2-36}{x+6}$$\>$&ratsimp((x^2-36)/(x+6))


$$x-6$$Soal 4: fungsi eksponensial sederhana.


$$2^7$$\>2^7


         128.00 

Soal 5: logaritma.


$$\log_2(64)$$\>log(64)/log(2)


           6.00 

Soal 6: trigonometri.


$$\sin\left(\frac{\pi}{6}\right)+\cos\left(\frac{\pi}{3}\right)$$\>sin(pi/6)+cos(pi/3)


           0.51 

Soal 7: turunan.


$$\frac{d}{dx}(x^4-5x^2+4)$$\>$&diff(x^4-5\*x^2+4,x)


$$4\,x^3-10\,x$$Soal 8: integral.


$$\int_0^1(3x^2+2x)\,dx$$\>$&integrate(3\*x^2+2\*x,x,0,1)


$$2$$Soal 9: bilangan kompleks.


\>u1:=4+3\*I;

\>abs(u1), re(u1), im(u1), conj(u1)


           5.00 
           4.00 
           3.00 
                 4.00-3.00i 

Soal 10: persamaan kuadrat.


$$x^2-9x+20=0$$\>$&solve(x^2-9\*x+20=0,x)


$$\left[ x=4 , x=5 \right] $$Soal 11: sistem persamaan.


$$3x+2y=16,\quad x-y=2$$\>$&solve([3\*x+2\*y=16,x-y=2],[x,y])


$$\left[ \left[ x=4 , y=2 \right]  \right] $$Soal 12: pertidaksamaan.


$$2x+5<17$$\>&load(fourier\_elim)


    
            C:/Program Files/Euler x64/maxima/share/maxima/5.35.1/share/f\
    ourier_elim/fourier_elim.lisp
    

\>$&fourier\_elim([2\*x+5<17],[x])


$$\left[ x<6 \right] $$Soal 13: matriks.


\>U:=[3,1;2,5];

\>det(U), &invert(@U)


          13.00 
    
                                [  5      1  ]
                                [  --   - -- ]
                                [  13     13 ]
                                [            ]
                                [   2    3   ]
                                [ - --   --  ]
                                [   13   13  ]
    

Soal 14: vektor.


\>rv:=[3,4,-2]; sv:=[1,-1,5];

\>rv+sv, sum(rv\*sv), norm(rv)


           4.00        3.00        3.00 
         -11.00 
           5.39 

Soal 15: aplikasi harga. Harga satu buku dinyatakan b dan satu pensil
dinyatakan p.


$$2b+3p=19000,\quad 3b+p=20000$$\>$&solve([2\*b+3\*p=19000,3\*b+p=20000],[b,p])


$$\left[ \left[ b=\frac{41000}{7} , p=\frac{17000}{7} \right]    \right] $$