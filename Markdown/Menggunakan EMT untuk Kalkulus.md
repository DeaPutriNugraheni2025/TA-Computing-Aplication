# Kalkulus dengan EMT
Nama: Dea Putri Nugraheni


NIM: 25030630019


Materi Kalkulus mencakup di antaranya:


* 
Fungsi (fungsi aljabar, trigonometri, eksponensial, logaritma,
* komposisi fungsi)

* 
Limit Fungsi,

* 
Turunan Fungsi,

* 
Integral Tak Tentu,

* 
Integral Tentu dan Aplikasinya,

* 
Barisan dan Deret (kekonvergenan barisan dan deret).

* 
Fungsi Multivariabel (grafik, turunan parsial, integral lipat, dan
* aplikasinya).


EMT (bersama Maxima) dapat digunakan untuk melakukan semua perhitungan
di dalam kalkulus, baik secara numerik maupun analitik (eksak).


Pada notebook ini setiap bab disusun dengan urutan: (1) uraian materi
(teori), (2) penyelesaian soal dengan EMT, dan (3) penjelasan hasil.
Contoh-contoh bawaan notebook tetap dipertahankan, dan setiap bagian
"Latihan" dilengkapi penyelesaiannya. Perintah yang ditambahkan dapat
dijalankan dengan menekan ENTER pada barisnya.


Daftar Isi: 1. Fungsi


    1.1 Uraian Materi


    1.2 Mendefinisikan Fungsi


    1.3 Latihan Fungsi


2. Limit Fungsi


    2.1 Uraian Materi


    2.2 Menghitung Limit


    2.3 Latihan Limit


3. Turunan Fungsi


    3.1 Uraian Materi


    3.2 Menentukan Turunan Fungsi


    3.3 Latihan Turunan Fungsi


4. Integral Tak Tentu


    4.1 Uraian Materi


    4.2 Menghitung Integral Tak Tentu


    4.3 Contoh Soal dari Buku Kalkulus


    4.4 Latihan Integral Tak Tentu


5. Integral Tentu dan Aplikasinya


    5.1 Uraian Materi


    5.2 Menghitung Integral Tentu


    5.3 Aplikasi Integral Tentu


    5.4 Panjang Kurva


    5.5 Koordinat Kartesius


    5.6 Sikloid


    5.7 Kurvatur (Kelengkungan) Kurva


    5.8 Definisi Kurvatur dengan Fungsi Parametrik Panjang Kurva


    5.9 Latihan Integral Tentu dan Aplikasinya


6. Barisan dan Deret


    6.1 Uraian Materi


    6.2 Barisan dan Deret di EMT


    6.3 Iterasi dan Barisan


    6.4 Spiral Theodorus


    6.5 Kekonvergenan


    6.6 Iterasi menggunakan Loop yang ditulis Langsung


    6.7 Iterasi di dalam Fungsi


    6.8 Iterasi Simbolik


    6.9 Tabel Fungsi


    6.10 Deret Taylor


    6.11 Latihan Barisan dan Deret


7. Fungsi Multivariabel


    7.1 Uraian Materi


    7.2 Grafik Fungsi Dua Variabel


    7.3 Turunan Parsial


    7.4 Integral Lipat Dua


    7.5 Aplikasi


    7.6 Latihan Fungsi Multivariabel


## 1. Fungsi

*** 1.1 Uraian Materi


Fungsi adalah aturan yang memadankan setiap anggota himpunan A (daerah
asal atau domain) dengan tepat satu anggota himpunan B (daerah kawan
atau kodomain). Jika f memadankan x dengan y, ditulis y=f(x). Himpunan
semua nilai y yang dihasilkan disebut daerah hasil (range). Kurva
(grafik) fungsi adalah himpunan semua titik (x,f(x)) pada bidang
koordinat.


$$f:A\to B,\quad y=f(x),\quad \text{Grafik}(f)=\{(x,f(x)) : x\in D_f\}$$Jenis-jenis fungsi yang dibahas pada kalkulus antara lain: - Fungsi
aljabar: polinomial (misalnya x^3-3x+1), rasional (hasil bagi dua
polinomial, misalnya (x^2-1)/(x-2)), dan fungsi akar (misalnya
sqrt(x+4)).


- Fungsi trigonometri: sin x, cos x, tan x, dan seterusnya. Fungsi ini
periodik.


- Fungsi eksponensial: a^x atau e^x, selalu bernilai positif dan
monoton.


- Fungsi logaritma: log_a x atau ln x, merupakan invers fungsi
eksponensial, terdefinisi untuk x&gt;0.


- Komposisi fungsi: (f o g)(x) = f(g(x)). Domainnya adalah semua x di
domain g sehingga g(x) berada di domain f.


Sifat-sifat fungsi yang penting: fungsi genap (f(-x)=f(x), grafiknya
simetris terhadap sumbu y), fungsi ganjil (f(-x)=-f(x), grafiknya
simetris terhadap titik asal), fungsi naik/turun (monoton), fungsi
periodik (f(x+T)=f(x)), dan fungsi invers (ada jika fungsinya
satu-satu).


$$(f\circ g)(x)=f(g(x)),\qquad f(f^{-1}(x))=x,\qquad f(-x)=\begin{cases} f(x) & \text{genap}\\ -f(x) & \text{ganjil}\end{cases}$$*** 1.2 Mendefinisikan Fungsi


Terdapat beberapa cara mendefinisikan fungsi pada EMT, yakni:


* 
Menggunakan format nama_fungsi := rumus fungsi (untuk fungsi
* numerik),

* 
Menggunakan format nama_fungsi &amp;= rumus fungsi (untuk fungsi
* simbolik, namun dapat dihitung secara numerik),

* 
Menggunakan format nama_fungsi &amp;&amp;= rumus fungsi (untuk fungsi
* simbolik murni, tidak dapat dihitung langsung),

* 
Fungsi sebagai program EMT.


Setiap format harus diawali dengan perintah function (bukan sebagai
ekspresi).


Berikut adalah adalah beberapa contoh cara mendefinisikan fungsi:


$$f(x)=2x^2+e^{\sin(x)}.$$\>function f(x) := 2\*x^2+exp(sin(x)) // fungsi numerik

\>f(0), f(1), f(pi)


    1
    4.31977682472
    20.7392088022

Catatan: jika f(a) dihitung dengan fungsi numerik (format :=) padahal
variabel a belum diberi nilai, EMT menampilkan pesan kesalahan
"Variable or function a not found". Agar f(a) dapat dihitung, fungsi
didefinisikan secara simbolik (format &amp;=). Nama fs dipakai supaya
fungsi numerik f di atas tidak tertimpa.


\>function fs(x) &= 2\*x^2+exp(sin(x)); $fs(a)


$$e^{\sin a}+2\,a^2$$Hasil: nilai fungsi di titik a ditampilkan secara simbolik, yaitu
2a^2+e^{sin a}. Silakan Anda plot kurva fungsi di atas!


\>aspect(1.5); plot2d("f(x)",-3,3):


![images/Aplikom5_fixed-005.png](images/Aplikom5_fixed-005.png)

Kurva f(x)=2x^2+e^{sin x} berbentuk seperti parabola yang sedikit
bergelombang karena faktor e^{sin x} berosilasi antara 1/e dan e.
Nilai minimumnya terjadi di sekitar x=0.


Berikutnya kita definisikan fungsi:


$$g(x)=\frac{\sqrt{x^2-3x}}{x+1}.$$\>function g(x) := sqrt(x^2-3\*x)/(x+1)

\>g(3)


    0

\>g(0)


    0

\>g(1+0i) // x=1 menghasilkan akar bilangan negatif, gunakan bilangan kompleks


    0+0.707107i

Hasil: untuk x=1 nilai x^2-3x = -2 negatif sehingga akar kuadratnya
bilangan kompleks. Jika ditulis g(1) (bilangan riil), EMT menampilkan
"Floating point error!" karena fungsi numerik EMT bekerja pada
bilangan riil. Dengan menulis 1+0i, EMT menghitung dalam bilangan
kompleks dan hasilnya 0+0.707107i, artinya g(1) tidak riil. Daerah
asal g adalah x&lt;=0 atau x&gt;=3 (dan x tidak sama dengan -1). Silakan
Anda plot kurva fungsi di atas!


\>plot2d("g(x)",-10,10):


![images/Aplikom5_fixed-007.png](images/Aplikom5_fixed-007.png)

Kurva g hanya ada untuk x&lt;=0 atau x&gt;=3 (di antara 0 dan 3 nilai di
dalam akar negatif), dan terputus di x=-1 yang merupakan asimtot
tegak. Untuk x menuju tak hingga, g(x) mendekati 1.


\>f(g(5)) // komposisi fungsi


    2.20920171961

\>g(f(5))


    0.950898070639

\>function h(x) := f(g(x)) // definisi komposisi fungsi 

\>h(5) // sama dengan f(g(5))


    2.20920171961

Silakan Anda plot kurva fungsi komposisi fungsi f dan g:


$$h(x)=f(g(x))$$dan


$$u(x)=g(f(x))$$bersama-sama kurva fungsi f dan g dalam satu bidang koordinat.


\>function u(x) := g(f(x))

\>plot2d("h(x)",3,12); plot2d("u(x)",3,12,\>add,color=red):


![images/Aplikom5_fixed-010.png](images/Aplikom5_fixed-010.png)

\>plot2d(["f(x)","g(x)"],-5,10,color=[blue,red]):


![images/Aplikom5_fixed-011.png](images/Aplikom5_fixed-011.png)

Kurva biru adalah h(x)=f(g(x)) dan kurva merah adalah u(x)=g(f(x)).
Keduanya berbeda, sehingga komposisi fungsi tidak bersifat komutatif.
Grafik terakhir menunjukkan f (biru) dan g (merah) pada satu bidang
koordinat.


\>f(0:10) // nilai-nilai f(0), f(1), f(2), ..., f(10)


    [1,  4.31978,  10.4826,  19.1516,  32.4692,  50.3833,  72.7562,
    99.929,  130.69,  163.51,  200.58]

\>fmap(0:10) // sama dengan f(0:10), berlaku untuk semua fungsi


    [1,  4.31978,  10.4826,  19.1516,  32.4692,  50.3833,  72.7562,
    99.929,  130.69,  163.51,  200.58]

\>gmap(200:210)


    [0.987534,  0.987596,  0.987657,  0.987718,  0.987778,  0.987837,
    0.987896,  0.987954,  0.988012,  0.988069,  0.988126]

Misalkan kita akan mendefinisikan fungsi


$$f(x) = \begin{cases} x^3 & x>0 \\ x^2 & x\le 0. \end{cases}$$Fungsi tersebut tidak dapat didefinisikan sebagai fungsi numerik
secara "inline" menggunakan format :=, melainkan didefinisikan sebagai
program. Perhatikan, kata "map" digunakan agar fungsi dapat menerima
vektor sebagai input, dan hasilnya berupa vektor. Jika tanpa kata
"map" fungsinya hanya dapat menerima input satu nilai.


\>function map f(x) ...


      if x>0 then return x^3
      else return x^2
      endif;
    endfunction
</pre>
\>f(1)


    1

\>f(-2)


    4

\>f(-5:5)


    [25,  16,  9,  4,  1,  0,  1,  8,  27,  64,  125]

\>aspect(1.5); plot2d("f(x)",-5,5):


![images/Aplikom5_fixed-013.png](images/Aplikom5_fixed-013.png)

\>function f(x) &= 2\*E^x // fungsi simbolik


    
                                        x
                                     2 E
    

\>$f(a) // nilai fungsi secara simbolik


$$2\,e^{a}$$\>f(E) // nilai fungsi berupa bilangan desimal


    30.308524483

\>$f(E), $float(%)


$$2\,e^{e}$$$$30.30852448295852$$\>function g(x) &= 3\*x+1


    
                                   3 x + 1
    

\>function h(x) &= f(g(x)) // komposisi fungsi


    
                                     3 x + 1
                                  2 E
    

\>plot2d("h(x)",-1,1):


![images/Aplikom5_fixed-017.png](images/Aplikom5_fixed-017.png)

*** 1.3 Latihan Fungsi


Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5
fungsi berbeda tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian
definisikan fungsi-fungsi tersebut dan komposisinya di EMT pada
baris-baris perintah berikut (jika perlu tambahkan lagi). Untuk setiap
fungsi, hitung beberapa nilainya, baik untuk satu nilai maupun vektor.
Gambar grafik fungsi-fungsi tersebut dan komposisi-komposisi 2 fungsi.


Juga, carilah fungsi beberapa (dua) variabel. Lakukan hal sama seperti
di atas.


Penyelesaian. Dipilih 6 fungsi dengan jenis berbeda seperti yang lazim
ditemui pada buku Kalkulus:


$$p(x)=x^3-3x+1\ \text{(polinomial)},\quad q(x)=\frac{x^2-1}{x-2}\ \text{(rasional)},\quad r(x)=\sin 2x+\cos x\ \text{(trigonometri)}$$$$s(x)=e^{-x^2}\ \text{(eksponensial)},\quad t(x)=\ln(x^2+1)\ \text{(logaritma)},\quad u(x)=\sqrt{x+4}\ \text{(akar)}$$\>function p(x) := x^3-3\*x+1

\>function q(x) := (x^2-1)/(x-2)

\>function r(x) := sin(2\*x)+cos(x)

\>function s(x) := exp(-x^2)

\>function t(x) := log(x^2+1)

\>function u(x) := sqrt(x+4)

\>p(2), q(3), r(pi/2), s(1), t(2), u(5)


    3
    8
    0
    0.367879441171
    1.60943791243
    3

Nilai r(pi/2) secara eksak sama dengan 0. Karena pi hanyalah hampiran,
hasil numerik EMT dapat berupa bilangan sangat kecil (sekitar 1.8e-16)
akibat galat pembulatan. Nilai sekecil ini dapat dianggap 0.


Nilai untuk vektor (beberapa nilai sekaligus):


\>p(-2:2)


    [-1,  3,  1,  -1,  3]

\>q(3:7)


    [8,  7.5,  8,  8.75,  9.6]

\>t(0:5)


    [0,  0.693147,  1.60944,  2.30259,  2.83321,  3.2581]

Komposisi dua fungsi, misalnya u(t(x)) = sqrt(ln(x^2+1)+4) dan
p(s(x)):


\>function ut(x) := u(t(x))

\>function ps(x) := p(s(x))

\>ut(0:3)


    [2,  2.16637,  2.36843,  2.51049]

\>ut(2), ps(1)


    2.36842519671
    -0.0538512551465

Grafik masing-masing fungsi dan komposisi dua fungsi:


\>aspect(1.5); plot2d("p(x)",-2.5,2.5):


![images/Aplikom5_fixed-020.png](images/Aplikom5_fixed-020.png)

\>plot2d("r(x)",-2\*pi,2\*pi):


![images/Aplikom5_fixed-021.png](images/Aplikom5_fixed-021.png)

\>plot2d(["s(x)","t(x)"],-3,3,color=[blue,red]):


![images/Aplikom5_fixed-022.png](images/Aplikom5_fixed-022.png)

\>plot2d(["t(x)","u(x)","ut(x)"],-3,3,color=[blue,red,green]):


![images/Aplikom5_fixed-023.png](images/Aplikom5_fixed-023.png)

\>plot2d("q(x)",-4,8,-20,20):


![images/Aplikom5_fixed-024.png](images/Aplikom5_fixed-024.png)

Grafik q(x)=(x^2-1)/(x-2) mempunyai asimtot tegak x=2 dan asimtot
miring y=x+2.


\>plot2d("ps(x)",-3,3):


![images/Aplikom5_fixed-025.png](images/Aplikom5_fixed-025.png)

Grafik komposisi p(s(x)) dengan s(x)=e^(-x^2) yang bernilai di antara
0 dan 1. Grafik p memiliki satu maksimum lokal dan satu minimum lokal
(kurva pangkat tiga), r berperiode 2 pi, s berbentuk lonceng, dan t
simetris terhadap sumbu y (fungsi genap) dan mencapai minimum 0 di
x=0. Kurva hijau (ut) berada di atas kurva merah u, karena nilai
t(x)&gt;=0.


Fungsi dua variabel. Dipilih f(x,y)=x^2+y^2-xy dan
g(x,y)=sin(x)cos(y). Komposisinya, misalnya f(g(x,y), y), juga dapat
dihitung.


$$f(x,y)=x^2+y^2-xy,\qquad g(x,y)=\sin x\cos y$$\>function f2(x,y) := x^2+y^2-x\*y

\>function g2(x,y) := sin(x)\*cos(y)

\>f2(1,2), f2(0,0), f2(2,-1)


    3
    0
    7

\>g2(pi/2,0), g2(0,1), f2(g2(pi/2,0),g2(0,1))


    1
    0
    1

\>plot3d("x^2+y^2-x\*y",r=2):


![images/Aplikom5_fixed-027.png](images/Aplikom5_fixed-027.png)

\>plot3d("sin(x)\*cos(y)",r=pi):


![images/Aplikom5_fixed-028.png](images/Aplikom5_fixed-028.png)

Grafik komposisi f2(g2(x,y),y):


\>plot3d("f2(g2(x,y),y)",r=pi):


![images/Aplikom5_fixed-029.png](images/Aplikom5_fixed-029.png)

Grafik f2 berupa permukaan seperti mangkuk (paraboloid eliptik) dengan
titik terendah di (0,0), sedangkan g2 berupa permukaan bergelombang
dengan nilai antara -1 dan 1.


## 2. Limit Fungsi

*** 2.1 Uraian Materi


Limit fungsi f di titik a adalah nilai yang didekati f(x) ketika x
mendekati a (tetapi x tidak sama dengan a). Secara formal (definisi
epsilon-delta), limit f(x) untuk x menuju a sama dengan L jika untuk
setiap epsilon&gt;0 ada delta&gt;0 sehingga |f(x)-L|&lt;epsilon bilamana
0&lt;|x-a|&lt;delta.


$$\lim_{x\to a}f(x)=L \iff \forall\varepsilon>0\ \exists\delta>0:\ 0<|x-a|<\delta \Rightarrow |f(x)-L|<\varepsilon$$Limit kiri (x menuju a dari kiri, ditulis x menuju a-) dan limit kanan
(x menuju a+) dapat dihitung terpisah. Limit ada jika dan hanya jika
limit kiri dan limit kanan ada dan sama. Pada EMT/Maxima, limit kiri
dihitung dengan opsi minus dan limit kanan dengan opsi plus.


$$\lim_{x\to a}f(x)=L \iff \lim_{x\to a^-}f(x)=\lim_{x\to a^+}f(x)=L$$Sifat-sifat limit (jika limit f dan g ada): limit jumlah sama dengan
jumlah limit, limit hasil kali sama dengan hasil kali limit, limit
hasil bagi sama dengan hasil bagi limit (penyebut limitnya tidak nol),
dan limit pangkat/akar dapat dimasukkan ke dalam fungsi. Untuk bentuk
tak tentu 0/0 dilakukan penyederhanaan (faktorisasi, merasionalkan
akar) atau digunakan limit-limit khusus:


$$\lim_{x\to 0}\frac{\sin x}{x}=1,\qquad \lim_{x\to 0}\frac{1-\cos x}{x}=0,\qquad \lim_{x\to\infty}\left(1+\frac1x\right)^x=e$$Limit di tak hingga menyatakan perilaku fungsi untuk x sangat besar
(asimtot datar), sedangkan limit tak hingga menyatakan nilai fungsi
yang membesar tanpa batas (asimtot tegak). Fungsi f kontinu di a jika
limit f(x) untuk x menuju a sama dengan f(a).


*** 2.2 Menghitung Limit


Perhitungan limit pada EMT dapat dilakukan dengan menggunakan fungsi
Maxima, yakni "limit". Fungsi "limit" dapat digunakan untuk menghitung
limit fungsi dalam bentuk ekspresi maupun fungsi yang sudah
didefinisikan sebelumnya. Nilai limit dapat dihitung pada sebarang
nilai atau pada tak hingga (-inf, minf, dan inf). Limit kiri dan limit
kanan juga dapat dihitung, dengan cara memberi opsi "plus" atau
"minus". Hasil limit dapat berupa nilai, "und" (tak definisi), "ind"
(tak tentu namun terbatas), "infinity" (kompleks tak hingga).


Perhatikan beberapa contoh berikut. Perhatikan cara menampilkan
perhitungan secara lengkap, tidak hanya menampilkan hasilnya saja.


\>$showev('limit(sqrt(x^2-3\*x)/(x+1),x,inf))


$$\lim_{x\rightarrow \infty }{\frac{\sqrt{x^2-3\,x}}{x+1}}=1$$\>$limit((x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18),x,3)


$$-\frac{4}{5}$$$$\lim_{x\rightarrow 3}{\frac{x^3-13\,x^2+51\,x-63}{x^3-4\,x^2-3\,x+
 18}}=-\frac{4}{5}$$Fungsi tersebut diskontinu di titik x=3. Berikut adalah grafik
fungsinya.


\>aspect(1.5); plot2d("(x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18)",0,4); plot2d(3,-4/5,\>points,style="ow",\>add):


![images/Aplikom5_fixed-036.png](images/Aplikom5_fixed-036.png)

\>$limit(2\*x\*sin(x)/(1-cos(x)),x,0)


$$4$$$$2\,\left(\lim_{x\rightarrow 0}{\frac{x\,\sin x}{1-\cos x}}\right)=4$$Fungsi tersebut diskontinu di titik x=0. Berikut adalah grafik
fungsinya.


\>plot2d("2\*x\*sin(x)/(1-cos(x))",-pi,pi); plot2d(0,4,\>points,style="ow",\>add):


![images/Aplikom5_fixed-039.png](images/Aplikom5_fixed-039.png)

\>$limit(cot(7\*h)/cot(5\*h),h,0)


$$\frac{5}{7}$$$$\lim_{h\rightarrow 0}{\frac{\cot \left(7\,h\right)}{\cot \left(5\,h
 \right)}}=\frac{5}{7}$$Fungsi tersebut juga diskontinu (karena tidak terdefinisi) di x=0.
Berikut adalah grafiknya.


\>plot2d("cot(7\*x)/cot(5\*x)",-0.001,0.001); plot2d(0,5/7,\>points,style="ow",\>add):


![images/Aplikom5_fixed-042.png](images/Aplikom5_fixed-042.png)

\>$showev('limit(((x/8)^(1/3)-1)/(x-8),x,8))


$$\lim_{x\rightarrow 8}{\frac{\frac{x^{\frac{1}{3}}}{2}-1}{x-8}}=
 \frac{1}{24}$$Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>plot2d("((x/8)^(1/3)-1)/(x-8)",4,12); plot2d(8,1/24,\>points,style="ow",\>add):


![images/Aplikom5_fixed-044.png](images/Aplikom5_fixed-044.png)

Titik putih menunjukkan nilai limit di x=8, yaitu 1/24. Fungsi tidak
terdefinisi di titik itu, tetapi grafik mendekati nilai tersebut dari
kedua sisi.


\>$showev('limit(1/(2\*x-1),x,0))


$$\lim_{x\rightarrow 0}{\frac{1}{2\,x-1}}=-1$$Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>plot2d("1/(2\*x-1)",-2,0.4); plot2d(0,-1,\>points,style="ow",\>add):


![images/Aplikom5_fixed-046.png](images/Aplikom5_fixed-046.png)

Titik putih menunjukkan nilai limit di x=0, yaitu -1. Fungsi tidak
terdefinisi di titik itu, tetapi grafik mendekati nilai tersebut dari
kedua sisi.


\>$showev('limit((x^2-3\*x-10)/(x-5),x,5))


$$\lim_{x\rightarrow 5}{\frac{x^2-3\,x-10}{x-5}}=7$$Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>plot2d("(x^2-3\*x-10)/(x-5)",0,10); plot2d(5,7,\>points,style="ow",\>add):


![images/Aplikom5_fixed-048.png](images/Aplikom5_fixed-048.png)

Titik putih menunjukkan nilai limit di x=5, yaitu 7. Fungsi tidak
terdefinisi di titik itu, tetapi grafik mendekati nilai tersebut dari
kedua sisi.


\>$showev('limit(sqrt(x^2+x)-x,x,inf))


$$\lim_{x\rightarrow \infty }{\sqrt{x^2+x}-x}=\frac{1}{2}$$Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>plot2d("sqrt(x^2+x)-x",1,50); plot2d("0\*x+0.5",1,50,\>add,color=red):


![images/Aplikom5_fixed-050.png](images/Aplikom5_fixed-050.png)

Grafik mendekati garis merah y=1/2 untuk x membesar, sesuai nilai
limitnya.


\>$showev('limit(abs(x-1)/(x-1),x,1,minus))


$$\lim_{x\uparrow 1}{\frac{\left| x-1\right| }{x-1}}=-1$$Hitung limit di atas untuk x menuju 1 dari kanan.


Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>$showev('limit(abs(x-1)/(x-1),x,1,plus))


$$\lim_{x\downarrow 1}{\frac{\left| x-1\right| }{x-1}}=1$$$$\lim_{x\downarrow 1}\frac{|x-1|}{x-1}=1$$\>plot2d("abs(x-1)/(x-1)",0,2,-2,2); plot2d(1,-1,\>points,style="ow",\>add); plot2d(1,1,\>points,style="ow",\>add):


![images/Aplikom5_fixed-054.png](images/Aplikom5_fixed-054.png)

Untuk x&gt;1 nilai |x-1|/(x-1)=1, sedangkan untuk x&lt;1 nilainya -1. Limit
kiri (-1) tidak sama dengan limit kanan (1), sehingga limit dua sisi
di x=1 tidak ada.


\>$showev('limit(sin(x)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{\sin x}{x}}=1$$\>plot2d("sin(x)/x",-pi,pi); plot2d(0,1,\>points,style="ow",\>add):


![images/Aplikom5_fixed-056.png](images/Aplikom5_fixed-056.png)

\>$showev('limit(sin(x^3)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{\sin x^3}{x}}=0$$Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>plot2d("sin(x^3)/x",-2,2); plot2d(0,0,\>points,style="ow",\>add):


![images/Aplikom5_fixed-058.png](images/Aplikom5_fixed-058.png)

Titik putih menunjukkan nilai limit di x=0, yaitu 0. Fungsi tidak
terdefinisi di titik itu, tetapi grafik mendekati nilai tersebut dari
kedua sisi.


\>$showev('limit(log(x), x, minf))


$$\lim_{x\rightarrow  -\infty }{\log x}={\it infinity}$$\>$showev('limit((-2)^x,x, inf))


$$\lim_{x\rightarrow \infty }{\left(-2\right)^{x}}={\it infinity}$$\>$showev('limit(t-sqrt(2-t),t,2,minus))


$$\lim_{t\uparrow 2}{t-\sqrt{2-t}}=2$$\>$showev('limit(t-sqrt(2-t),t,2,plus))


$$\lim_{t\downarrow 2}{t-\sqrt{2-t}}=2$$\>$showev('limit(t-sqrt(2-t),t,5,plus)) // Perhatikan hasilnya


$$\lim_{t\downarrow 5}{t-\sqrt{2-t}}=5-\sqrt{3}\,i$$\>plot2d("x-sqrt(2-x)",0,2):


![images/Aplikom5_fixed-064.png](images/Aplikom5_fixed-064.png)

\>$showev('limit((x^2-9)/(2\*x^2-5\*x-3),x,3))


$$\lim_{x\rightarrow 3}{\frac{x^2-9}{2\,x^2-5\,x-3}}=\frac{6}{7}$$Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>plot2d("(x^2-9)/(2\*x^2-5\*x-3)",0,6); plot2d(3,6/7,\>points,style="ow",\>add):


![images/Aplikom5_fixed-066.png](images/Aplikom5_fixed-066.png)

Titik putih menunjukkan nilai limit di x=3, yaitu 6/7. Fungsi tidak
terdefinisi di titik itu, tetapi grafik mendekati nilai tersebut dari
kedua sisi.


\>$showev('limit((1-cos(x))/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{1-\cos x}{x}}=0$$Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>plot2d("(1-cos(x))/x",-pi,pi); plot2d(0,0,\>points,style="ow",\>add):


![images/Aplikom5_fixed-068.png](images/Aplikom5_fixed-068.png)

Titik putih menunjukkan nilai limit di x=0, yaitu 0. Fungsi tidak
terdefinisi di titik itu, tetapi grafik mendekati nilai tersebut dari
kedua sisi.


\>$showev('limit((x^2+abs(x))/(x^2-abs(x)),x,0))


$$\lim_{x\rightarrow 0}{\frac{\left| x\right| +x^2}{x^2-\left| x
 \right| }}=-1$$Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>plot2d("(x^2+abs(x))/(x^2-abs(x))",-0.9,0.9); plot2d(0,-1,\>points,style="ow",\>add):


![images/Aplikom5_fixed-070.png](images/Aplikom5_fixed-070.png)

Titik putih menunjukkan nilai limit di x=0, yaitu -1. Fungsi tidak
terdefinisi di titik itu, tetapi grafik mendekati nilai tersebut dari
kedua sisi.


\>$showev('limit((1+1/x)^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{1}{x}+1\right)^{x}}=e$$\>plot2d("(1+1/x)^x",0,1000):


![images/Aplikom5_fixed-072.png](images/Aplikom5_fixed-072.png)

\>$showev('limit((1+k/x)^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{k}{x}+1\right)^{x}}=e^{k}$$\>$showev('limit((1+x)^(1/x),x,0))


$$\lim_{x\rightarrow 0}{\left(x+1\right)^{\frac{1}{x}}}=e$$Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>plot2d("(1+x)^(1/x)",-0.9,3); plot2d(0,E,\>points,style="ow",\>add):


![images/Aplikom5_fixed-075.png](images/Aplikom5_fixed-075.png)

Titik putih menunjukkan nilai limit di x=0, yaitu E. Fungsi tidak
terdefinisi di titik itu, tetapi grafik mendekati nilai tersebut dari
kedua sisi.


\>$showev('limit((x/(x+k))^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{x}{x+k}\right)^{x}}=e^ {- k
  }$$\>$showev('limit((E^x-E^2)/(x-2),x,2))


$$\lim_{x\rightarrow 2}{\frac{e^{x}-e^2}{x-2}}=e^2$$Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>plot2d("(E^x-E^2)/(x-2)",0,4); plot2d(2,E^2,\>points,style="ow",\>add):


![images/Aplikom5_fixed-078.png](images/Aplikom5_fixed-078.png)

Titik putih menunjukkan nilai limit di x=2, yaitu E^2. Fungsi tidak
terdefinisi di titik itu, tetapi grafik mendekati nilai tersebut dari
kedua sisi.


\>$showev('limit(sin(1/x),x,0))


$$\lim_{x\rightarrow 0}{\sin \left(\frac{1}{x}\right)}={\it ind}$$\>$showev('limit(sin(1/x),x,inf))


$$\lim_{x\rightarrow \infty }{\sin \left(\frac{1}{x}\right)}=0$$\>plot2d("sin(1/x)",-0.001,0.001):


![images/Aplikom5_fixed-081.png](images/Aplikom5_fixed-081.png)

*** 2.3 Latihan Limit


Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5
fungsi berbeda tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian
definisikan di EMT pada baris-baris perintah berikut (jika perlu
tambahkan lagi). Untuk setiap fungsi, hitung nilai limit fungsi
tersebut di beberapa nilai dan di tak hingga. Gambar grafik fungsi
tersebut untuk mengkonfirmasi nilai-nilai limit tersebut.


Penyelesaian. Dipilih beberapa limit dengan bentuk berbeda dari buku
Kalkulus.


Soal 1:


$$\lim_{x\to 2}\frac{x^2-4}{x-2}$$\>$showev('limit((x^2-4)/(x-2),x,2))


$$\lim_{x\rightarrow 2}{\frac{x^2-4}{x-2}}=4$$$$\lim_{x\to 2}\frac{x^2-4}{x-2}=4$$\>function f(x) := (x^2-4)/(x-2)

\>f(2+[0.1,0.01,0.001])


    [4.1,  4.01,  4.001]

\>plot2d("(x^2-4)/(x-2)",0,4); plot2d(2,4,\>points,style="ow",\>add):


![images/Aplikom5_fixed-085.png](images/Aplikom5_fixed-085.png)

Penjelasan: bentuk langsung adalah 0/0. Setelah difaktorkan,
(x^2-4)/(x-2)=x+2 untuk x tidak sama dengan 2, sehingga limitnya 4.
Tabel nilai di dekat x=2 juga mendekati 4, dan grafiknya berupa garis
y=x+2 dengan satu titik bolong di (2,4).


Soal 2 (limit di tak hingga):


$$\lim_{x\to\infty}\frac{3x^2+2x}{x^2+1}$$\>$showev('limit((3\*x^2+2\*x)/(x^2+1),x,inf))


$$\lim_{x\rightarrow \infty }{\frac{3\,x^2+2\,x}{x^2+1}}=3$$$$\lim_{x\to\infty}\frac{3x^2+2x}{x^2+1}=3$$\>plot2d("(3\*x^2+2\*x)/(x^2+1)",0,50); plot2d("0\*x+3",0,50,\>add,color=red):


![images/Aplikom5_fixed-089.png](images/Aplikom5_fixed-089.png)

Penjelasan: pembilang dan penyebut dibagi x^2 sehingga limitnya 3/1=3.
Grafik mendekati garis y=3 (asimtot datar) untuk x membesar.


Soal 3 (limit trigonometri):


$$\lim_{x\to 0}\frac{1-\cos 2x}{x^2}$$\>$showev('limit((1-cos(2\*x))/x^2,x,0))


$$\lim_{x\rightarrow 0}{\frac{1-\cos \left(2\,x\right)}{x^2}}=2$$$$\lim_{x\to 0}\frac{1-\cos 2x}{x^2}=2$$\>plot2d("(1-cos(2\*x))/x^2",-3,3); plot2d(0,2,\>points,style="ow",\>add):


![images/Aplikom5_fixed-093.png](images/Aplikom5_fixed-093.png)

Penjelasan: karena 1-cos 2x = 2 sin^2 x, limitnya sama dengan 2 kali
(sin x/x)^2 yang menuju 2.


Soal 4 (merasionalkan akar):


$$\lim_{x\to 0}\frac{\sqrt{x+9}-3}{x}$$\>$showev('limit((sqrt(x+9)-3)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{\sqrt{x+9}-3}{x}}=\frac{1}{6}$$$$\lim_{x\to 0}\frac{\sqrt{x+9}-3}{x}=\frac{1}{6}$$\>function k(x) := (sqrt(x+9)-3)/x

\>k([0.1,0.01,0.001,-0.001])


    [0.166206,  0.16662,  0.166662,  0.166671]

\>plot2d("(sqrt(x+9)-3)/x",-5,10); plot2d(0,1/6,\>points,style="ow",\>add):


![images/Aplikom5_fixed-097.png](images/Aplikom5_fixed-097.png)

Penjelasan: dengan mengalikan sekawan (sqrt(x+9)+3) diperoleh
x/(x(sqrt(x+9)+3)) = 1/(sqrt(x+9)+3), yang menuju 1/6=0.16667. Tabel
nilai mendekati 0.16667 dari kiri dan kanan.


Soal 5 (limit tak hingga dan limit sepihak):


$$\lim_{x\to\infty}\frac{\ln x}{x},\qquad \lim_{x\to 0^+}\frac1x,\qquad \lim_{x\to 0^-}\frac1x,\qquad \lim_{x\to 0}\frac1x$$\>$showev('limit(log(x)/x,x,inf))


$$\lim_{x\rightarrow \infty }{\frac{\log x}{x}}=0$$\>$showev('limit(1/x,x,0,plus))


$$\lim_{x\downarrow 0}{\frac{1}{x}}=\infty $$\>$showev('limit(1/x,x,0,minus))


$$\lim_{x\uparrow 0}{\frac{1}{x}}= -\infty $$\>$showev('limit(1/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{1}{x}}={\it infinity}$$$$\lim_{x\to\infty}\frac{\ln x}{x}=0,\qquad \lim_{x\to 0^+}\frac1x=\infty,\qquad \lim_{x\to 0^-}\frac1x=-\infty,\qquad \lim_{x\to 0}\frac1x=\text{und (tidak ada)} Grafik untuk mengkonfirmasi limit-limit tersebut:$$\>plot2d("log(x)/x",1,100); plot2d("0\*x",1,100,\>add,color=red):


![images/Aplikom5_fixed-104.png](images/Aplikom5_fixed-104.png)

\>plot2d("1/x",-2,pi,-10,10):


![images/Aplikom5_fixed-105.png](images/Aplikom5_fixed-105.png)

Penjelasan: fungsi logaritma tumbuh jauh lebih lambat daripada x,
sehingga ln x/x menuju 0. Untuk 1/x, limit kanan adalah tak hingga
positif dan limit kiri tak hingga negatif; karena berbeda, limit dua
sisi di 0 tidak ada (Maxima menampilkan "und").


Soal 6 (teorema apit):


$$\lim_{x\to 0}x\sin\frac1x$$\>$showev('limit(x\*sin(1/x),x,0))


$$\lim_{x\rightarrow 0}{\sin \left(\frac{1}{x}\right)\,x}=0$$$$\lim_{x\to 0}x\sin\frac1x=0$$\>plot2d("x\*sin(1/x)",-0.3,0.3,n=2000); plot2d(["x","-x"],-0.3,0.3,color=red,\>add):


![images/Aplikom5_fixed-109.png](images/Aplikom5_fixed-109.png)

Penjelasan: karena -|x| &lt;= x sin(1/x) &lt;= |x| dan keduanya menuju 0,
maka menurut teorema apit limitnya 0. Pada grafik, kurva berosilasi di
antara dua garis merah y=x dan y=-x.


## 3. Turunan Fungsi

*** 3.1 Uraian Materi


Turunan fungsi f di titik x didefinisikan sebagai limit hasil bagi
selisih. Secara geometris f'(x) adalah kemiringan garis singgung kurva
y=f(x) di titik (x,f(x)), dan secara fisis menyatakan laju perubahan
sesaat.


$$f'(x)=\lim_{h\to 0}\frac{f(x+h)-f(x)}{h}$$Aturan-aturan dasar turunan:


$$(x^n)'=nx^{n-1},\quad (cf)'=cf',\quad (f\pm g)'=f'\pm g',\quad (fg)'=f'g+fg',\quad \left(\frac fg\right)'=\frac{f'g-fg'}{g^2}$$$$\text{Aturan rantai: } (f(g(x)))'=f'(g(x))\,g'(x)$$$$(\sin x)'=\cos x,\quad (\cos x)'=-\sin x,\quad (\tan x)'=\sec^2 x,\quad (e^x)'=e^x,\quad (\ln x)'=\frac1x,\quad (\arcsin x)'=\frac{1}{\sqrt{1-x^2}}$$Aplikasi turunan: persamaan garis singgung y-f(a)=f'(a)(x-a),
menentukan fungsi naik/turun (f'&gt;0 naik, f'&lt;0 turun), titik kritis
(f'(x)=0), nilai ekstrem lokal (uji turunan pertama atau kedua),
kecekungan (f''&gt;0 cekung ke atas), dan masalah optimasi.


*** 3.2 Menentukan Turunan Fungsi


Definisi turunan:


$$f'(x) = \lim_{h\to 0} \frac{f(x+h)-f(x)}{h}$$Berikut adalah contoh-contoh menentukan turunan fungsi dengan
menggunakan definisi turunan (limit).


\>$showev('limit(((x+h)^2-x^2)/h,h,0)) // turunan x^2


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^2-x^2}{h}}=2\,x$$\>p &= expand((x+h)^2-x^2)|simplify; $p //pembilang dijabarkan dan disederhanakan


$$2\,h\,x+h^2$$\>q &=ratsimp(p/h); $q // ekspresi yang akan dihitung limitnya disederhanakan


$$2\,x+h$$\>$limit(q,h,0) // nilai limit sebagai turunan


$$2\,x$$\>$showev('limit(((x+h)^n-x^n)/h,h,0)) // turunan x^n


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^{n}-x^{n}}{h}}=n\,x^{n
 -1}$$Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil
limit tersebut benar, sehingga benar turunan fungsinya benar.  Tulis
penjelasan Anda di komentar ini.


Sebagai petunjuk, ekspansikan (x+h)^n dengan menggunakan teorema
binomial.


Penjelasan: menurut teorema binomial, (x+h)^n = x^n + n x^(n-1) h +
C(n,2) x^(n-2) h^2 + ... + h^n. Dikurangi x^n dan dibagi h, diperoleh
n x^(n-1) + C(n,2) x^(n-2) h + ... + h^(n-1). Untuk h menuju 0, semua
suku yang memuat h hilang sehingga tersisa n x^(n-1). Ini adalah
turunan x^n.


$$\frac{(x+h)^n-x^n}{h}=nx^{n-1}+\binom n2x^{n-2}h+\cdots+h^{n-1}\ \xrightarrow{h\to0}\ nx^{n-1}$$\>$showev('limit((sin(x+h)-sin(x))/h,h,0)) // turunan sin(x)


$$\lim_{h\rightarrow 0}{\frac{\sin \left(x+h\right)-\sin x}{h}}=\cos 
 x$$Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil
limit tersebut


benar, sehingga benar turunan fungsinya benar.  Tulis penjelasan Anda
di komentar ini.


Sebagai petunjuk, ekspansikan sin(x+h) dengan menggunakan rumus jumlah
dua sudut.


Penjelasan: dengan rumus jumlah dua sudut, sin(x+h)=sin x cos h + cos
x sin h. Maka hasil baginya adalah sin x (cos h - 1)/h + cos x (sin
h)/h. Karena limit (cos h - 1)/h = 0 dan limit (sin h)/h = 1 untuk h
menuju 0, hasilnya cos x.


$$\frac{\sin(x+h)-\sin x}{h}=\sin x\,\frac{\cos h-1}{h}+\cos x\,\frac{\sin h}{h}\ \xrightarrow{h\to0}\ \cos x$$\>$showev('limit((log(x+h)-log(x))/h,h,0)) // turunan log(x)


$$\lim_{h\rightarrow 0}{\frac{\log \left(x+h\right)-\log x}{h}}=
 \frac{1}{x}$$Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil
limit tersebut


benar, sehingga benar turunan fungsinya benar.  Tulis penjelasan Anda
di komentar ini.


Sebagai petunjuk, gunakan sifat-sifat logaritma dan hasil limit pada
bagian sebelumnya di atas.


Penjelasan: dengan sifat logaritma, (ln(x+h)-ln x)/h = (1/h) ln(1+h/x)
= (1/x) ln[(1+h/x)^(x/h)]. Karena limit (1+u)^(1/u) = e untuk u menuju
0, dengan u=h/x diperoleh (1/x) ln e = 1/x.


$$\frac{\ln(x+h)-\ln x}{h}=\frac1x\ln\left(1+\frac hx\right)^{x/h}\ \xrightarrow{h\to0}\ \frac1x\ln e=\frac1x$$\>$showev('limit((1/(x+h)-1/x)/h,h,0)) // turunan 1/x


$$\lim_{h\rightarrow 0}{\frac{\frac{1}{x+h}-\frac{1}{x}}{h}}=-\frac{1
 }{x^2}$$Perintah limit((E^(x+h)-E^x)/h,h,0) jika dijalankan langsung dengan
showev membuat Maxima menanyakan apakah x bilangan bulat ("Is x an
integer?"), sehingga perhitungan limit gagal. Maxima bermasalah dengan
limit:


$$\lim_{h\to 0}\frac{e^{x+h}-e^x}{h}.$$Oleh karena itu diperlukan trik khusus agar hasilnya benar.


\>$showev('limit((E^h-1)/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{e^{h}-1}{h}}=1$$\>$showev('factor(E^(x+h)-E^x))


$${\it factor}\left(e^{x+h}-e^{x}\right)=\left(e^{h}-1\right)\,e^{x}$$\>$showev('limit(factor((E^(x+h)-E^x)/h),h,0)) // turunan f(x)=e^x


$$\left(\lim_{h\rightarrow 0}{\frac{e^{h}-1}{h}}\right)\,e^{x}=e^{x}$$\>function f(x) &= x^x


    
                                       x
                                      x
    

\>$showev('limit(f(x),x,0))


$$\lim_{x\rightarrow 0}{x^{x}}=1$$Silakan Anda gambar kurva


$$y=x^x.$$\>plot2d("x^x",0,3):


![images/Aplikom5_fixed-132.png](images/Aplikom5_fixed-132.png)

Kurva y=x^x (x&gt;0) turun dari 1 (limit di x=0) sampai minimum di x=1/e
(nilainya sekitar 0.692), kemudian naik dengan cepat.


\>$showev('limit((f(x+h)-f(x))/h,h,0)) // turunan f(x)=x^x


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^{x+h}-x^{x}}{h}}=
 {\it infinity}$$Di sini Maxima juga bermasalah terkait limit:


$$\lim_{h\to 0} \frac{(x+h)^{x+h}-x^x}{h}.$$Dalam hal ini diperlukan asumsi nilai x.


\>&assume(x\>0); $showev('limit((f(x+h)-f(x))/h,h,0)) // turunan f(x)=x^x


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^{x+h}-x^{x}}{h}}=x^{x}
 \,\left(\log x+1\right)$$Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil
limit tersebut benar, sehingga benar turunan fungsinya benar. Tulis
penjelasan Anda di komentar ini.


Penjelasan: untuk x&gt;0, x^x = e^(x ln x). Dengan aturan rantai dan
aturan hasil kali, turunannya adalah e^(x ln x) kali (ln x + x/x) =
x^x (ln x + 1). Asumsi x&gt;0 diperlukan karena ln x hanya terdefinisi
untuk x&gt;0; tanpa asumsi, Maxima tidak dapat menentukan hasil limitnya.


$$(x^x)'=\left(e^{x\ln x}\right)'=e^{x\ln x}\left(\ln x+x\cdot\frac1x\right)=x^x(\ln x+1)$$\>&forget(x\>0) // jangan lupa, lupakan asumsi untuk kembali ke semula


    
                                   [x &gt; 0]
    

\>&forget(x<0)


    
                                   [x &lt; 0]
    

\>&facts()


    
                                      []
    

\>$showev('limit((asin(x+h)-asin(x))/h,h,0)) // turunan arcsin(x)


$$\lim_{h\rightarrow 0}{\frac{\arcsin \left(x+h\right)-\arcsin x}{h}}=
 \frac{1}{\sqrt{1-x^2}}$$Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil
limit tersebut benar, sehingga benar turunan fungsinya benar. Tulis
penjelasan Anda di komentar ini.


Penjelasan: misalkan y=arcsin x, sehingga sin y = x dengan y di
[-pi/2, pi/2]. Diturunkan secara implisit terhadap x: cos y y' = 1,
jadi y' = 1/cos y. Pada selang tersebut cos y &gt;= 0, sehingga cos y =
sqrt(1-sin^2 y) = sqrt(1-x^2). Jadi turunannya 1/sqrt(1-x^2).


$$y=\arcsin x\Rightarrow \sin y=x\Rightarrow y'\cos y=1\Rightarrow y'=\frac{1}{\sqrt{1-x^2}}$$\>$showev('limit((tan(x+h)-tan(x))/h,h,0)) // turunan tan(x)


$$\lim_{h\rightarrow 0}{\frac{\tan \left(x+h\right)-\tan x}{h}}=
 \frac{1}{\cos ^2x}$$Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil
limit tersebut benar, sehingga benar turunan fungsinya benar. Tulis
penjelasan Anda di komentar ini.


Penjelasan: tan x = sin x/cos x. Dengan aturan hasil bagi, turunannya
(cos x cos x + sin x sin x)/cos^2 x = 1/cos^2 x = sec^2 x, karena
sin^2 x + cos^2 x = 1.


$$(\tan x)'=\frac{\cos x\cdot\cos x-\sin x\cdot(-\sin x)}{\cos^2x}=\frac{1}{\cos^2x}=\sec^2x$$\>function f(x) &= sinh(x) // definisikan f(x)=sinh(x)


    
                                   sinh(x)
    

\>function df(x) &= limit((f(x+h)-f(x))/h,h,0); $df(x) // df(x) = f'(x)


$$\frac{e^ {- x }\,\left(e^{2\,x}+1\right)}{2}$$Hasilnya adalah cosh(x), karena


$$\frac{e^x+e^{-x}}{2}=\cosh(x).$$\>plot2d(["f(x)","df(x)"],-pi,pi,color=[blue,red]):


![images/Aplikom5_fixed-143.png](images/Aplikom5_fixed-143.png)

\>function f(x) &= sin(3\*x^5+7)^2


    
                                   2    5
                                sin (3 x  + 7)
    

\>diff(f,3), diffc(f,3)


    1198.32948904
    1198.72863721

Apakah perbedaan diff dan diffc? Jawaban: diff menghitung turunan
secara numerik dengan rumus beda hingga (selisih nilai fungsi pada
titik-titik yang sangat berdekatan), sehingga hasilnya hanya hampiran
dan dapat kurang akurat untuk fungsi yang berosilasi cepat seperti di
atas (1198.329). diffc menghitung turunan dengan metode langkah
kompleks yang lebih teliti, sehingga hasilnya (1198.72863721) sama
dengan nilai eksak yang dihitung secara simbolik di bawah ini
(1198.728637211748).


\>$showev('diff(f(x),x))


$$\frac{d}{d\,x}\,\sin ^2\left(3\,x^5+7\right)=30\,x^4\,\cos \left(3
 \,x^5+7\right)\,\sin \left(3\,x^5+7\right)$$\>$% with x=3


$${\it \%at}\left(\frac{d}{d\,x}\,\sin ^2\left(3\,x^5+7\right) , x=3
 \right)=2430\,\cos 736\,\sin 736$$\>$float(%)


$${\it \%at}\left(\frac{d^{1.0}}{d\,x^{1.0}}\,\sin ^2\left(3.0\,x^5+
 7.0\right) , x=3.0\right)=1198.728637211748$$\>plot2d(f,0,3.1):


![images/Aplikom5_fixed-147.png](images/Aplikom5_fixed-147.png)

\>function f(x) &=5\*cos(2\*x)-2\*x\*sin(2\*x) // mendifinisikan fungsi f


    
                          5 cos(2 x) - 2 x sin(2 x)
    

\>function df(x) &=diff(f(x),x) // fd(x) = f'(x)


    
                         - 12 sin(2 x) - 4 x cos(2 x)
    

\>$'f(1)=f(1), $float(f(1)), $'f(2)=f(2), $float(f(2)) // nilai f(1) dan f(2)


$$f\left(1\right)=5\,\cos 2-2\,\sin 2$$$$-3.899329036387075$$$$f\left(2\right)=5\,\cos 4-4\,\sin 4$$$$-0.2410081230863468$$\>xp=solve("df(x)",1,2,0) // solusi f'(x)=0 pada interval [1, 2]


    1.35822987384

\>df(xp), f(xp) // cek bahwa f'(xp)=0 dan nilai ekstrim di titik tersebut


    0
    -5.67530133759

\>plot2d(["f(x)","df(x)"],0,2\*pi,color=[blue,red]): //grafik fungsi dan turunannya


![images/Aplikom5_fixed-152.png](images/Aplikom5_fixed-152.png)

Perhatikan titik-titik "puncak" grafik y=f(x) dan nilai turunan pada
saat grafik fungsinya mencapai titik "puncak" tersebut.


*** 3.3 Latihan Turunan Fungsi


Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5
fungsi berbeda tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian
definisikan di EMT pada baris-baris perintah berikut (jika perlu
tambahkan lagi). Untuk setiap fungsi, tentukan turunannya dengan
menggunakan definisi turunan (limit), menggunakan perintah diff, dan
secara manual (langkah demi langkah yang dihitung dengan Maxima)
seperti contoh-contoh di atas. Gambar grafik fungsi asli dan fungsi
turunannya pada sumbu koordinat yang sama.


Penyelesaian. Dipilih 6 fungsi dengan bentuk berbeda. Untuk setiap
fungsi ditentukan turunannya dengan definisi (limit), dengan perintah
diff, dan secara manual langkah demi langkah.


Soal 1 (polinomial):


$$f(x)=x^4-3x^2+2x,\quad f'(x)=?$$\>function f(x) &= x^4-3\*x^2+2\*x


    
                                4      2
                               x  - 3 x  + 2 x
    

\>$showev('limit((f(x+h)-f(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^4-3\,\left(x+h\right)^
 2-x^4+3\,x^2+2\,\left(x+h\right)-2\,x}{h}}=4\,x^3-6\,x+2$$\>function df(x) &= diff(f(x),x); $df(x)


$$4\,x^3-6\,x+2$$$$f'(x)=4x^3-6x+2$$\>plot2d(["f(x)","df(x)"],-2,2,color=[blue,red]):


![images/Aplikom5_fixed-157.png](images/Aplikom5_fixed-157.png)

Penjelasan: dari definisi limit diperoleh hasil yang sama dengan
perintah diff, yaitu 4x^3-6x+2 (aturan pangkat: turunan setiap suku).
Pada grafik, titik-titik puncak kurva biru (f) berada tepat di mana
kurva merah (f') memotong sumbu x, yaitu di titik kritis f'(x)=0.


Soal 2 (hasil bagi):


$$f(x)=\frac{x^2+1}{x-1},\quad f'(x)=?$$\>function f(x) &= (x^2+1)/(x-1); $f(x)


$$\frac{x^2+1}{x-1}$$\>function df(x) &= diff(f(x),x); $factor(df(x))


$$\frac{x^2-2\,x-1}{\left(x-1\right)^2}$$$$f'(x)=\frac{x^2-2x-1}{(x-1)^2}$$\>plot2d(["f(x)","df(x)"],-3,5,-15,15,color=[blue,red]):


![images/Aplikom5_fixed-162.png](images/Aplikom5_fixed-162.png)

Penjelasan: dengan aturan hasil bagi, f'=(2x(x-1)-(x^2+1))/(x-1)^2 =
(x^2-2x-1)/(x-1)^2. Fungsi ini memiliki asimtot tegak di x=1, dan
titik kritis di x=1+sqrt(2) dan x=1-sqrt(2).


Soal 3 (hasil kali, langkah manual):


$$f(x)=e^x\sin x,\quad f'(x)=?$$\>function f(x) &= exp(x)\*sin(x)


    
                                   x
                                  E  sin(x)
    

\>ua &= diff(exp(x),x)\*sin(x); ub &= exp(x)\*diff(sin(x),x); $ua+ub, $factor(ua+ub)


$$e^{x}\,\sin x+e^{x}\,\cos x$$$$e^{x}\,\left(\sin x+\cos x\right)$$\>function df(x) &= diff(f(x),x); $df(x)


$$e^{x}\,\sin x+e^{x}\,\cos x$$$$f'(x)=e^x\sin x+e^x\cos x=e^x(\sin x+\cos x)$$\>plot2d(["f(x)","df(x)"],-3,3,color=[blue,red]):


![images/Aplikom5_fixed-168.png](images/Aplikom5_fixed-168.png)

Penjelasan: aturan hasil kali (fg)'=f'g+fg' dengan f=e^x dan g=sin x
memberikan e^x sin x + e^x cos x. Langkah manual (variabel ua dan ub
di atas) dan hasil perintah diff sama.


Soal 4 (aturan rantai):


$$f(x)=\ln(x^2+1),\quad f'(x)=?$$\>function f(x) &= log(x^2+1)


    
                                      2
                                 log(x  + 1)
    

\>&diff(f(x),x)


    
                                     2 x
                                    ------
                                     2
                                    x  + 1
    

\>$showev('limit((f(x+h)-f(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\log \left(\left(x+h\right)^2+1\right)-
 \log \left(x^2+1\right)}{h}}=\frac{2\,x}{x^2+1}$$$$f'(x)=\frac{2x}{x^2+1}$$\>function df(x) &= diff(f(x),x); plot2d(["f(x)","df(x)"],-4,4,color=[blue,red]):


![images/Aplikom5_fixed-172.png](images/Aplikom5_fixed-172.png)

Penjelasan: dengan aturan rantai, turunan ln(u) adalah u'/u dengan
u=x^2+1, sehingga hasilnya 2x/(x^2+1).


Soal 5 (akar):


$$f(x)=\sqrt{1+x^2},\quad f'(x)=?$$\>function f(x) &= sqrt(1+x^2)


    
                                       2
                                 sqrt(x  + 1)
    

\>function df(x) &= diff(f(x),x); $df(x)


$$\frac{x}{\sqrt{x^2+1}}$$$$f'(x)=\frac{x}{\sqrt{1+x^2}}$$\>plot2d(["f(x)","df(x)"],-4,4,color=[blue,red]):


![images/Aplikom5_fixed-176.png](images/Aplikom5_fixed-176.png)

Penjelasan: aturan rantai pada akar memberikan (1/(2 sqrt(1+x^2)))
kali 2x. Nilai turunan selalu bernilai antara -1 dan 1, sehingga kurva
f mulus dan cenderung berbentuk garis miring untuk |x| besar.


Soal 6 (hasil kali, eksponensial) dan nilai ekstremnya:


$$f(x)=xe^{-x},\quad f'(x)=?,\quad \text{tentukan nilai maksimum } f$$\>function f(x) &= x\*exp(-x)


    
                                       - x
                                    x E
    

\>function df(x) &= diff(f(x),x); $factor(df(x))


$$\left(1-x\right)\,e^ {- x }$$\>$solve(df(x)=0,x)


$$\left[ x=1 \right] $$\>function d2f(x) &= diff(f(x),x,2); $d2f(1), $f(1)


$$-e^ {- 1 }$$$$e^ {- 1 }$$$$f'(x)=e^{-x}(1-x),\quad f'(x)=0\Rightarrow x=1,\quad f''(1)=-e^{-1}<0,\quad f(1)=e^{-1}$$\>xp=solve("df(x)",0.5), f(xp)


    1
    0.367879441171

\>plot2d(["f(x)","df(x)"],0,5,color=[blue,red]):


![images/Aplikom5_fixed-183.png](images/Aplikom5_fixed-183.png)

Penjelasan: f'(x)=0 hanya di x=1. Karena f''(1)&lt;0, titik tersebut
adalah maksimum lokal dengan nilai f(1)=1/e=0.3679. Pada grafik, kurva
biru mencapai puncak di x=1 saat kurva merah memotong sumbu x dari
positif ke negatif.


## 4. Integral Tak Tentu

*** 4.1 Uraian Materi


Fungsi F disebut antiturunan (antiderivatif) dari f jika F'(x)=f(x).
Himpunan semua antiturunan f disebut integral tak tentu f, ditulis
dengan tanda integral. Karena turunan konstanta adalah nol,
antiturunan suatu fungsi tidak tunggal: jika F antiturunan f maka
F(x)+C juga, untuk sebarang konstanta C. Kurva-kurva y=F(x)+C adalah
kurva-kurva yang sejajar (hasil pergeseran vertikal).


$$\int f(x)\,dx=F(x)+C \iff F'(x)=f(x)$$Sifat-sifat dan rumus-rumus dasar integral tak tentu:


$$\int cf(x)\,dx=c\int f(x)\,dx,\qquad \int [f(x)\pm g(x)]\,dx=\int f(x)\,dx\pm\int g(x)\,dx$$$$\int x^n\,dx=\frac{x^{n+1}}{n+1}+C\ (n\ne-1),\quad \int\frac1x\,dx=\ln|x|+C,\quad \int e^x\,dx=e^x+C$$$$\int\sin x\,dx=-\cos x+C,\quad \int\cos x\,dx=\sin x+C,\quad \int\frac{dx}{1+x^2}=\arctan x+C,\quad \int\frac{dx}{\sqrt{1-x^2}}=\arcsin x+C$$Teknik integrasi: (1) substitusi, yaitu mengubah variabel u=g(x)
sehingga integral f(g(x))g'(x)dx menjadi integral f(u)du; (2) integral
parsial, yaitu integral u dv = uv - integral v du; (3) pecahan parsial
untuk fungsi rasional; (4) substitusi trigonometri untuk bentuk akar.
Pada EMT semuanya dilakukan oleh Maxima dengan perintah integrate.
Perhatikan bahwa Maxima tidak menuliskan konstanta C, dan menuliskan
log(x) untuk ln|x|.


$$\int u\,dv=uv-\int v\,du$$*** 4.2 Menghitung Integral Tak Tentu


EMT dapat digunakan untuk menghitung integral, baik integral tak tentu
maupun integral tentu. Untuk integral tak tentu (simbolik) sudah tentu
EMT menggunakan Maxima, sedangkan untuk perhitungan integral tentu EMT
sudah menyediakan beberapa fungsi yang mengimplementasikan algoritma
kuadratur (perhitungan integral tentu menggunakan metode numerik).


Pada notebook ini akan ditunjukkan perhitungan integral tentu dengan
menggunakan Teorema Dasar Kalkulus:


$$\int_a^b f(x)\ dx = F(b)-F(a), \quad \text{ dengan  } F'(x) = f(x).$$Fungsi untuk menentukan integral adalah integrate. Fungsi ini dapat
digunakan untuk menentukan, baik integral tentu maupun tak tentu (jika
fungsinya memiliki antiderivatif). Untuk perhitungan integral tentu
fungsi integrate menggunakan metode numerik (kecuali fungsinya tidak
integrabel, kita tidak akan menggunakan metode ini).


\>$showev('integrate(x^n,x))


    Answering "Is n equal to -1?" with "no"

$$\int {x^{n}}{\;dx}=\frac{x^{n+1}}{n+1}$$Catatan: Maxima menanyakan apakah n = -1, dan dijawab "tidak" secara
otomatis oleh EMT (rumus berlaku untuk n tidak sama dengan -1).


\>$showev('integrate(1/(1+x),x))


$$\int {\frac{1}{x+1}}{\;dx}=\log \left(x+1\right)$$\>$showev('integrate(1/(1+x^2),x))


$$\int {\frac{1}{x^2+1}}{\;dx}=\arctan x$$\>$showev('integrate(1/sqrt(1-x^2),x))


$$\int {\frac{1}{\sqrt{1-x^2}}}{\;dx}=\arcsin x$$*** 4.3 Contoh Soal dari Buku Kalkulus


Berikut contoh-contoh soal integral tak tentu yang bertipe sama dengan
soal-soal pada buku Kalkulus (misalnya buku Purcell dan buku Stewart).
Setiap soal ditulis dalam format LaTeX, diselesaikan dengan EMT,
kemudian hasilnya dijelaskan. Untuk memeriksa hasil, antiturunan F
diturunkan kembali dan harus kembali ke fungsi semula.


Soal 1 (polinomial):


$$\int (3x^2-2x+5)\,dx$$\>$showev('integrate(3\*x^2-2\*x+5,x))


$$\int {3\,x^2-2\,x+5}{\;dx}=x^3-x^2+5\,x$$$$\int (3x^2-2x+5)\,dx=x^3-x^2+5x$$Penjelasan: setiap suku diintegralkan dengan rumus pangkat. Hasil EMT
tidak memuat konstanta C, jadi hasil lengkapnya adalah x^3-x^2+5x+C.


\>plot2d(["x^3-x^2+5\*x-4","x^3-x^2+5\*x","x^3-x^2+5\*x+4"],-2,2,color=[red,blue,green]):


![images/Aplikom5_fixed-197.png](images/Aplikom5_fixed-197.png)

Ketiga kurva di atas adalah antiturunan dengan C=-4, 0, 4.
Kurva-kurvanya identik bentuknya dan hanya bergeser vertikal, dan di
setiap x kemiringannya sama, yaitu 3x^2-2x+5.


\>function f(x) &= 3\*x^2-2\*x+5; function F(x) &= integrate(f(x),x); F(1)-F(0), integrate("3\*x^2-2\*x+5",0,1)


    5
    5

\>plot2d(["f(x)","F(x)"],-2,2,color=[red,blue]):


![images/Aplikom5_fixed-198.png](images/Aplikom5_fixed-198.png)

Nilai F(1)-F(0) sama dengan integral tentu dari 0 sampai 1, yaitu 5,
sesuai Teorema Dasar Kalkulus. Pada grafik, kurva merah f adalah
kemiringan kurva biru F.


Soal 2 (substitusi):


$$\int 2x(x^2+1)^5\,dx$$\>$showev('integrate(2\*x\*(x^2+1)^5,x))


$$2\,\int {x\,\left(x^2+1\right)^5}{\;dx}=\frac{\left(x^2+1\right)^6
 }{6}$$$$\int 2x(x^2+1)^5\,dx=\frac{(x^2+1)^6}{6}$$Penjelasan: dengan substitusi u=x^2+1, du=2x dx, integralnya menjadi
integral u^5 du = u^6/6. Maxima menampilkan hasil dalam bentuk yang
sudah dijabarkan, yang sama dengan ini sampai pada suatu konstanta.


Soal 3 (integral parsial):


$$\int x\,e^x\,dx$$\>Fs &= integrate(x\*exp(x),x); $Fs, $ratsimp(diff(Fs,x))


$$\left(x-1\right)\,e^{x}$$$$x\,e^{x}$$$$\int x\,e^x\,dx=(x-1)e^x,\qquad \frac{d}{dx}\big[(x-1)e^x\big]=xe^x$$Penjelasan: dengan u=x dan dv=e^x dx diperoleh x e^x - integral e^x dx
= (x-1)e^x. Hasil turunannya x e^x kembali ke fungsi semula, sehingga
hasil integralnya benar.


Soal 4 (integral parsial dua kali):


$$\int e^x\sin x\,dx$$\>$showev('integrate(exp(x)\*sin(x),x))


$$\int {e^{x}\,\sin x}{\;dx}=\frac{e^{x}\,\left(\sin x-\cos x\right)
 }{2}$$$$\int e^x\sin x\,dx=\frac{e^x(\sin x-\cos x)}{2}$$Penjelasan: integral parsial dilakukan dua kali sehingga integral
semula muncul kembali di ruas kanan; persamaannya diselesaikan untuk
integral tersebut dan menghasilkan e^x (sin x - cos x)/2.


Soal 5 (pecahan parsial):


$$\int\frac{dx}{x^2-1}$$\>$showev('integrate(1/(x^2-1),x))


$$\int {\frac{1}{x^2-1}}{\;dx}=\frac{\log \left(x-1\right)}{2}-\frac{
 \log \left(x+1\right)}{2}$$$$\int\frac{dx}{x^2-1}=\frac{\ln(x-1)-\ln(x+1)}{2}=\frac12\ln\left|\frac{x-1}{x+1}\right|+C$$Penjelasan: 1/(x^2-1) = (1/2)(1/(x-1) - 1/(x+1)), kemudian setiap suku
diintegralkan. Maxima menuliskan log(x-1) tanpa tanda mutlak.


Soal 6 (substitusi trigonometri):


$$\int\sqrt{1-x^2}\,dx$$\>$showev('integrate(sqrt(1-x^2),x))


$$\int {\sqrt{1-x^2}}{\;dx}=\frac{\arcsin x}{2}+\frac{x\,\sqrt{1-x^2}
 }{2}$$$$\int\sqrt{1-x^2}\,dx=\frac{\arcsin x+x\sqrt{1-x^2}}{2}$$Penjelasan: dengan substitusi x = sin t diperoleh integral cos^2 t dt
= (t+sin t cos t)/2, yang jika dikembalikan ke x menghasilkan rumus di
atas. Hasil ini adalah luas daerah setengah lingkaran satuan (untuk
integral tentu dari -1 sampai 1 nilainya pi/2).


Soal 7 (logaritma):


$$\int \ln x\,dx$$\>$showev('integrate(log(x),x))


$$\int {\log x}{\;dx}=x\,\log x-x$$$$\int\ln x\,dx=x\ln x-x$$Penjelasan: integral parsial dengan u=ln x dan dv=dx menghasilkan x ln
x - integral dx = x ln x - x.


*** 4.4 Latihan Integral Tak Tentu


Latihan: pilih sedikitnya 5 fungsi berbeda jenis dari buku Kalkulus,
tentukan antiturunannya, periksa dengan menurunkan hasilnya, dan
gambar kurva fungsi beserta antiturunannya. Berikut penyelesaiannya
untuk 5 fungsi.


$$\text{(a) } \sin x\cos x,\quad \text{(b) } \frac{x}{x^2+1},\quad \text{(c) } \frac{1}{\sqrt{x}}+x^{3/2},\quad \text{(d) } \tan x,\quad \text{(e) } x^2e^{-x}$$\>function fa(x) &= sin(x)\*cos(x); $integrate(fa(x),x)


$$-\frac{\cos ^2x}{2}$$\>function fb(x) &= x/(x^2+1); $integrate(fb(x),x)


$$\frac{\log \left(x^2+1\right)}{2}$$\>function fc(x) &= 1/sqrt(x)+x^(3/2); $integrate(fc(x),x)


$$\frac{2\,x^{\frac{5}{2}}}{5}+2\,\sqrt{x}$$\>function fd(x) &= tan(x); $integrate(fd(x),x)


$$\log \sec x$$\>function fe(x) &= x^2\*exp(-x); $integrate(fe(x),x)


$$\left(-x^2-2\,x-2\right)\,e^ {- x }$$$$\int\sin x\cos x\,dx=\frac{\sin^2x}{2},\quad \int\frac{x}{x^2+1}dx=\frac{\ln(x^2+1)}{2},\quad \int\left(\frac{1}{\sqrt x}+x^{3/2}\right)dx=2\sqrt x+\frac{2x^{5/2}}{5}$$$$\int\tan x\,dx=-\ln|\cos x|,\quad \int x^2e^{-x}dx=-(x^2+2x+2)e^{-x}$$\>&ratsimp(diff(integrate(fe(x),x),x))


    
                                    2  - x
                                   x  E
    

$$\frac{d}{dx}\left[-(x^2+2x+2)e^{-x}\right]=x^2e^{-x}$$\>plot2d(["fa(x)","sin(x)^2/2"],0,2\*pi,color=[red,blue]):


![images/Aplikom5_fixed-227.png](images/Aplikom5_fixed-227.png)

Grafik fungsi (merah) dan antiturunannya (biru) untuk (b), (c), (d),
dan (e):


\>plot2d(["fb(x)","log(x^2+1)/2"],-5,5,color=[red,blue]):


![images/Aplikom5_fixed-228.png](images/Aplikom5_fixed-228.png)

\>plot2d(["fc(x)","2\*sqrt(x)+2\*x^(5/2)/5"],0.01,4,color=[red,blue]):


![images/Aplikom5_fixed-229.png](images/Aplikom5_fixed-229.png)

\>plot2d(["fd(x)","-log(cos(x))"],-1.5,1.5,color=[red,blue]):


![images/Aplikom5_fixed-230.png](images/Aplikom5_fixed-230.png)

\>plot2d(["fe(x)","-(x^2+2\*x+2)\*exp(-x)"],0,6,color=[red,blue]):


![images/Aplikom5_fixed-231.png](images/Aplikom5_fixed-231.png)

Penjelasan: setiap hasil diperiksa dengan menurunkan kembali
antiturunannya (contoh terakhir menghasilkan x^2 e^{-x}). Pada grafik,
kurva merah fa(x)=sin x cos x bernilai nol tepat di titik puncak dan
lembah kurva biru sin^2(x)/2, karena fa adalah kemiringan kurva biru.


## 5. Integral Tentu dan Aplikasinya

*** 5.1 Uraian Materi


Integral tentu f pada selang [a,b] didefinisikan sebagai limit jumlah
Riemann: selang [a,b] dibagi menjadi n bagian dengan lebar dx=(b-a)/n,
kemudian dijumlahkan luas persegi panjang dengan tinggi f pada
titik-titik sampel. Integral tentu menyatakan luas daerah bertanda di
antara kurva dan sumbu x.


$$\int_a^b f(x)\,dx=\lim_{n\to\infty}\sum_{i=1}^{n}f(x_i^*)\,\Delta x,\qquad \Delta x=\frac{b-a}{n}$$Sifat-sifat integral tentu: bersifat linear, aditif terhadap selang,
nilainya berganti tanda jika batas ditukar, dan nilainya nol jika
batas atas sama dengan batas bawah. Teorema Dasar Kalkulus
menghubungkan integral dengan turunan:


$$\int_a^b[cf(x)+g(x)]dx=c\int_a^bf\,dx+\int_a^bg\,dx,\quad \int_a^bf\,dx=\int_a^cf\,dx+\int_c^bf\,dx,\quad \int_b^af\,dx=-\int_a^bf\,dx$$$$\frac{d}{dx}\int_a^x f(t)\,dt=f(x),\qquad \int_a^b f(x)\,dx=F(b)-F(a)$$Aplikasi integral tentu: luas daerah di antara dua kurva, volume benda
putar (metode cakram), panjang kurva, kerja, massa, dan pusat massa:


$$L=\int_a^b[f(x)-g(x)]\,dx,\qquad V=\pi\int_a^b f(x)^2\,dx,\qquad S=\int_a^b\sqrt{1+f'(x)^2}\,dx$$*** 5.2 Menghitung Integral Tentu


\>$showev('integrate(sin(x),x,0,pi))


$$\int_{0}^{\pi}{\sin x\;dx}=2$$\>plot2d("sin(x)",0,2\*pi):


![images/Aplikom5_fixed-237.png](images/Aplikom5_fixed-237.png)

\>$showev('integrate(sin(x),x,a,b))


$$\int_{a}^{b}{\sin x\;dx}=\cos a-\cos b$$Batas a dan b adalah simbol bebas, sehingga hasilnya cos(a)-cos(b).


\>$showev('integrate(x^n,x,a,b))


    Answering "Is n positive, negative or zero?" with "positive"

$$\int_{a}^{b}{x^{n}\;dx}=\frac{b^{n+1}}{n+1}-\frac{a^{n+1}}{n+1}$$Catatan: Maxima menanyakan tanda n, dan dijawab "positif" secara
otomatis oleh EMT.


\>$showev('integrate(x^2\*sqrt(2\*x+1),x))


$$\int {x^2\,\sqrt{2\,x+1}}{\;dx}=\frac{\left(2\,x+1\right)^{\frac{7
 }{2}}}{28}-\frac{\left(2\,x+1\right)^{\frac{5}{2}}}{10}+\frac{\left(
 2\,x+1\right)^{\frac{3}{2}}}{12}$$\>$showev('integrate(x^2\*sqrt(2\*x+1),x,0,2))


$$\int_{0}^{2}{x^2\,\sqrt{2\,x+1}\;dx}=\frac{2\,5^{\frac{5}{2}}}{21}-
 \frac{2}{105}$$\>$ratsimp(%)


$$\int_{0}^{2}{x^2\,\sqrt{2\,x+1}\;dx}=\frac{2\,5^{\frac{7}{2}}-2}{
 105}$$\>$showev('integrate((sin(sqrt(x)+a)\*E^sqrt(x))/sqrt(x),x,0,pi^2))


$$\int_{0}^{\pi^2}{\frac{\sin \left(\sqrt{x}+a\right)\,e^{\sqrt{x}}}{
 \sqrt{x}}\;dx}=\left(-e^{\pi}-1\right)\,\sin a+\left(e^{\pi}+1
 \right)\,\cos a$$\>$factor(%)


$$\int_{0}^{\pi^2}{\frac{\sin \left(\sqrt{x}+a\right)\,e^{\sqrt{x}}}{
 \sqrt{x}}\;dx}=\left(-e^{\pi}-1\right)\,\left(\sin a-\cos a\right)$$\>function map f(x) &= E^(-x^2)


    
                                        2
                                     - x
                                    E
    

\>$showev('integrate(f(x),x))


$$\int {e^ {- x^2 }}{\;dx}=\frac{\sqrt{\pi}\,\mathrm{erf}\left(x
 \right)}{2}$$Fungsi f tidak memiliki antiturunan, integralnya masih memuat integral
lain.


$$erf(x) = \int \frac{e^{-x^2}}{\sqrt{\pi}} \ dx.$$Kita tidak dapat menggunakan teorema Dasar kalkulus untuk menghitung
integral tentu fungsi tersebut jika semua batasnya berhingga. Dalam
hal ini dapat digunakan metode numerik (rumus kuadratur).


Misalkan kita akan menghitung:


$$\int_{0}^{\pi}{e^ {- x^2 }\;dx}$$\>x=0:0.1:pi-0.1; plot2d(x,f(x+0.1),\>bar); plot2d("f(x)",0,pi,\>add):


![images/Aplikom5_fixed-248.png](images/Aplikom5_fixed-248.png)

Integral tentu


$$\int_{0}^{\pi}{e^ {- x^2 }\;dx}$$dapat dihampiri dengan jumlah luas persegi-persegi panjang di bawah
kurva y=f(x) tersebut. Langkah-langkahnya adalah sebagai berikut.


\>tl &= makelist(a,a,0,pi-0.1,0.1); // tl sebagai list untuk menyimpan nilai-nilai x

\>fl &= makelist(f(tl[i]+0.1),i,1,length(tl)); // simpan nilai-nilai f(x)

\>// jangan menggunakan x sebagai list, kecuali Anda pakar Maxima!


Hasilnya adalah:


$$\int_{0}^{\pi}{e^ {- x^2 }\;dx}=0.8362196102528469$$Jumlah tersebut diperoleh dari hasil kali lebar sub-subinterval (=0.1)
dan jumlah nilai-nilai f(x) untuk x = 0.1, 0.2, 0.3, ..., 3.2.


\>0.1\*sum(f(x+0.1)) // cek langsung dengan perhitungan numerik EMT


    0.836219610253

Untuk mendapatkan nilai integral tentu yang mendekati nilai
sebenarnya, lebar sub-intervalnya dapat diperkecil lagi, sehingga
daerah di bawah kurva tertutup semuanya, misalnya dapat digunakan
lebar subinterval 0.001. (Silakan dicoba!)


\>x=0:0.001:pi-0.001; 0.001\*sum(f(x+0.001))


    0.885719054393

Dengan lebar subinterval 0.001 diperoleh 0.88572, lebih mendekati
nilai sebenarnya (sqrt(pi)/2 dikalikan erf(pi) = 0.88622) dibandingkan
hasil 0.83622 untuk lebar 0.1. Semakin kecil lebar subinterval, jumlah
luas persegi panjang semakin mendekati nilai integralnya.


Meskipun Maxima tidak dapat menghitung integral tentu fungsi tersebut
untuk batas-batas yang berhingga, namun integral tersebut dapat
dihitung secara eksak jika batas-batasnya tak hingga. Ini adalah salah
satu keajaiban di dalam matematika, yang terbatas tidak dapat dihitung
secara eksak, namun yang tak hingga malah dapat dihitung secara eksak.


\>$showev('integrate(f(x),x,0,inf))


$$\int_{0}^{\infty }{e^ {- x^2 }\;dx}=\frac{\sqrt{\pi}}{2}$$Tunjukkan kebenaran hasil di atas! Jawaban: misalkan I adalah nilai
integralnya. Maka I^2 = integral dari 0 sampai tak hingga e^{-x^2} dx
dikalikan integral e^{-y^2} dy, yaitu integral ganda e^{-(x^2+y^2)}
pada kuadran pertama. Dengan koordinat kutub (x^2+y^2=r^2, dx dy = r
dr dt) diperoleh integral dari 0 sampai pi/2 dt dikalikan integral
dari 0 sampai tak hingga r e^{-r^2} dr = (pi/2)(1/2) = pi/4. Jadi I =
sqrt(pi)/2.


$$I^2=\int_0^\infty\!\!\int_0^\infty e^{-(x^2+y^2)}dx\,dy=\int_0^{\pi/2}\!\!\int_0^\infty e^{-r^2}r\,dr\,d\theta=\frac{\pi}{2}\cdot\frac12=\frac\pi4\ \Rightarrow\ I=\frac{\sqrt\pi}{2}$$\>sqrt(pi)/2


    0.886226925453

Berikut adalah contoh lain fungsi yang tidak memiliki antiderivatif,
sehingga integral tentunya hanya dapat dihitung dengan metode numerik.


\>function f(x) &= x^x


    
                                       x
                                      x
    

\>$showev('integrate(f(x),x,0,1))


$$\int_{0}^{1}{x^{x}\;dx}=\int_{0}^{1}{x^{x}\;dx}$$\>x=0:0.1:1-0.01; plot2d(x,f(x+0.01),\>bar); plot2d("f(x)",0,1,\>add):


![images/Aplikom5_fixed-254.png](images/Aplikom5_fixed-254.png)

Maxima gagal menghitung integral tentu tersebut secara langsung
menggunakan perintah integrate. Berikut kita lakukan seperti contoh
sebelumnya untuk mendapat hasil atau pendekatan nilai integral tentu
tersebut.


\>tl &= makelist(a,a,0,1-0.01,0.01);

\>fl &= makelist(f(tl[i]+0.01),i,1,length(tl));


$$\int_{0}^{1}{x^{x}\;dx}=0.7834935879025506$$Apakah hasil tersebut cukup baik? perhatikan gambarnya.


\>integrate("x^x",0,1)


    0.783430510712

Jawaban: nilai sebenarnya adalah 0.78343051, sedangkan hampiran jumlah
persegi panjang dengan lebar 0.01 adalah 0.78349359. Selisihnya
sekitar 6.3e-5 (galat relatif sekitar 0.008 persen), sehingga hampiran
tersebut cukup baik. Pada gambar, persegi-persegi panjang hampir
menutup seluruh daerah di bawah kurva.


\>function f(x) &= sin(3\*x^5+7)^2


    
                                   2    5
                                sin (3 x  + 7)
    

\>integrate(f,0,1)


    0.542581176074

\>&showev('integrate(f(x),x,0,1))


    
             1                           1              pi
            /                      gamma(-) sin(14) sin(--)
            [     2    5                 5              10
            I  sin (3 x  + 7) dx = ------------------------
            ]                                  1/5
            /                              10 6
             0
           4/5                  1          4/5                  1
     - (((6    gamma_incomplete(-, 6 I) + 6    gamma_incomplete(-, - 6 I))
                                5                               5
                 4/5                    1
     sin(14) + (6    I gamma_incomplete(-, 6 I)
                                        5
        4/5                    1                       pi
     - 6    I gamma_incomplete(-, - 6 I)) cos(14)) sin(--) - 60)/120
                               5                       10
    

\>&float(%)


    
             1.0
            /
            [       2      5
            I    sin (3.0 x  + 7.0) dx = 
            ]
            /
             0.0
    0.09820784258795788 - 0.008333333333333333
     (0.3090169943749474 (0.1367372182078336
     (4.192962712629476 I gamma__incomplete(0.2, 6.0 I)
     - 4.192962712629476 I gamma__incomplete(0.2, - 6.0 I))
     + 0.9906073556948704 (4.192962712629476 gamma__incomplete(0.2, 6.0 I)
     + 4.192962712629476 gamma__incomplete(0.2, - 6.0 I))) - 60.0)
    

\>$showev('integrate(x\*exp(-x),x,0,1)) // Integral tentu (eksak)


$$\int_{0}^{1}{x\,e^ {- x }\;dx}=1-2\,e^ {- 1 }$$*** 5.3 Aplikasi Integral Tentu


\>plot2d("x^3-x",-0.1,1.1); plot2d("-x^2",\>add);  ...  
\>   xb=solve("x^3-x+x^2",0.5); x=linspace(0,xb,200); xi=flipx(x); ...  
\>   plot2d(x|xi,x^3-x|-xi^2,\>filled,style="|",fillcolor=1,\>add): // Plot daerah antara 2 kurva


![images/Aplikom5_fixed-257.png](images/Aplikom5_fixed-257.png)

\>xa=solve("x^3-x+x^2",0), xb=solve("x^3-x+x^2",1) // absis titik-titik potong kedua kurva


    0
    0.61803398875

\>integrate("(-x^2)-(x^3-x)",xa,xb) // luas daerah yang diarsir


    0.0758191713542

Hasil tersebut akan kita bandingkan dengan perhitungan secara
analitik.


\>titik &= solve((-x^2)-(x^3-x),x); $titik // menentukan absis titik potong kedua kurva secara eksak


$$\left[ x=\frac{-\sqrt{5}-1}{2} , x=\frac{\sqrt{5}-1}{2} , x=0
  \right] $$\>$showev('integrate(-x^2-x^3+x,x,0,(sqrt(5)-1)/2)) // Nilai integral secara eksak


$$\int_{0}^{\frac{\sqrt{5}-1}{2}}{-x^3-x^2+x\;dx}=\frac{13-5^{\frac{3
 }{2}}}{24}$$\>$float(%)


$$\int_{0.0}^{0.6180339887498949}{-1.0\,x^3-1.0\,x^2+x\;dx}=
 0.07581917135421037$$Penjelasan: kedua kurva berpotongan di x=0 dan x=(sqrt(5)-1)/2=0.618.
Di antara kedua titik potong, kurva y=-x^2 berada di atas y=x^3-x,
sehingga luas daerah yang diarsir adalah integral selisihnya. Hasil
numerik (0.0758191713542) sama dengan hasil eksak (13-5^(3/2))/24 =
0.07581917135421.


*** 5.4 Panjang Kurva


Hitunglah panjang kurva berikut ini dan luas daerah di dalam kurva
tersebut.


$$\gamma(t) = (r(t) \cos(t), r(t) \sin(t))$$dengan


$$r(t) = 1 + \dfrac{\sin(3t)}{2},\quad 0\le t\le 2\pi. Sebelum memakai simbol t, r, x, y, fx, fy, dan ds secara simbolik, nilai-nilai lama yang tersimpan di Maxima dihapus terlebih dahulu. (Jika t masih berisi daftar nilai dari perhitungan sebelumnya, Maxima menampilkan pesan "diff: second argument must be a variable".)$$\>&kill(t,r,x,y,fx,fy,ds)


    
                                     done
    

\>tt=linspace(0,2pi,1000); rr=1+sin(3\*tt)/2; xx=rr\*cos(tt); yy=rr\*sin(tt); ...  
\>   plot2d(xx,yy,\>filled,fillcolor=red,style="/",r=1.5): // Kita gambar kurvanya terlebih dahulu


![images/Aplikom5_fixed-263.png](images/Aplikom5_fixed-263.png)

\>function r(t) &= 1+sin(3\*t)/2; $'r(t)=r(t)


$$r\left(t\right)=\frac{\sin \left(3\,t\right)}{2}+1$$\>function fx(t) &= r(t)\*cos(t); $'fx(t)=fx(t)


$${\it fx}\left(t\right)=\cos t\,\left(\frac{\sin \left(3\,t\right)}{
 2}+1\right)$$\>function fy(t) &= r(t)\*sin(t); $'fy(t)=fy(t)


$${\it fy}\left(t\right)=\sin t\,\left(\frac{\sin \left(3\,t\right)}{
 2}+1\right)$$\>function ds(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'ds(t)=ds(t)


$${\it ds}\left(t\right)=\frac{\sqrt{4\,\cos \left(6\,t\right)+4\,
 \sin \left(3\,t\right)+9}}{2}$$\>$integrate(ds(x),x,0,2\*pi) //panjang (keliling) kurva


$$\frac{\int_{0}^{2\,\pi}{\sqrt{4\,\cos \left(6\,x\right)+4\,\sin 
 \left(3\,x\right)+9}\;dx}}{2}$$Maxima gagal melakukan perhitungan eksak integral tersebut.


Berikut kita hitung integralnya secara numerik dengan perintah EMT.


\>integrate("ds(x)",0,2\*pi)


    9.0749467823

Panjang kurva sekitar 9.0749 satuan.


Luas daerah di dalam kurva dihitung dengan rumus luas pada koordinat
kutub, yaitu A = (1/2) integral r(t)^2 dt dari 0 sampai 2 pi. Hasil
numeriknya dibandingkan dengan nilai eksak 9 pi/8.


\>integrate("(1+sin(3\*x)/2)^2/2",0,2\*pi), 9\*pi/8


    3.53429173529
    3.53429173529

Luas daerah di dalam kurva sekitar 3.5343 = 9 pi/8. Spiral Logaritmik


$$x=e^{ax}\cos x,\ y=e^{ax}\sin x.$$\>a=0.1; plot2d("exp(a\*x)\*cos(x)","exp(a\*x)\*sin(x)",r=2,xmin=0,xmax=2\*pi):


![images/Aplikom5_fixed-270.png](images/Aplikom5_fixed-270.png)

\>&kill(a) // hapus expresi a


    
                                     done
    

\>function fx(t) &= exp(a\*t)\*cos(t); $'fx(t)=fx(t)


$${\it fx}\left(t\right)=e^{a\,t}\,\cos t$$\>function fy(t) &= exp(a\*t)\*sin(t); $'fy(t)=fy(t)


$${\it fy}\left(t\right)=e^{a\,t}\,\sin t$$\>&assume(a\>0); function dsp(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'dsp(t)=dsp(t)


$${\it dsp}\left(t\right)=\sqrt{a^2+1}\,e^{a\,t}$$\>S &=integrate(dsp(t),t,0,2\*%pi); $S // panjang kurva (spiral)


$$\sqrt{a^2+1}\,\left(\frac{e^{2\,\pi\,a}}{a}-\frac{1}{a}\right)$$\>&forget(a\>0)


    
                                   [a &gt; 0]
    

\>S(a=0.1) // Panjang kurva untuk a=0.1


    8.78817491636

Panjang spiral untuk a=0.1 sekitar 8.7882. Soal:


Tunjukkan bahwa keliling lingkaran dengan jari-jari r adalah K=2.pi.r.


Jawaban: lingkaran berjari-jari R dinyatakan dengan x=R cos t, y=R sin
t, 0&lt;=t&lt;=2 pi. Elemen panjang kurva adalah ds = sqrt(x'^2+y'^2) dt = R
dt, sehingga kelilingnya adalah integral dari 0 sampai 2 pi R dt = 2
pi R.


\>&assume(R\>0); dsl &= radcan(trigsimp(sqrt(diff(R\*cos(t),t)^2+diff(R\*sin(t),t)^2))); $dsl


$$R$$\>$integrate(dsl,t,0,2\*pi)


$$2\,\pi\,R$$\>&forget(R\>0)


    
                                   [R &gt; 0]
    

$$ds=R\,dt,\qquad K=\int_0^{2\pi}R\,dt=2\pi R$$Berikut adalah contoh menghitung panjang parabola.


\>plot2d("x^2",xmin=-1,xmax=1):


![images/Aplikom5_fixed-278.png](images/Aplikom5_fixed-278.png)

\>$showev('integrate(sqrt(1+diff(x^2,x)^2),x,-1,1))


$$\int_{-1}^{1}{\sqrt{4\,x^2+1}\;dx}=\frac{{\rm asinh}\; 2+2\,\sqrt{5
 }}{2}$$\>$float(%)


$$\int_{-1.0}^{1.0}{\sqrt{4.0\,x^2+1.0}\;dx}=2.957885715089195$$\>x=-1:0.2:1; y=x^2; plot2d(x,y);  ...  
\>     plot2d(x,y,points=1,style="o#",add=1):


![images/Aplikom5_fixed-281.png](images/Aplikom5_fixed-281.png)

Panjang tersebut dapat dihampiri dengan menggunakan jumlah panjang
ruas-ruas garis yang menghubungkan titik-titik pada parabola tersebut.


\>i=1:cols(x)-1; sum(sqrt((x[i+1]-x[i])^2+(y[i+1]-y[i])^2))


    2.95191957027

Hasilnya mendekati panjang yang dihitung secara eksak. Untuk
mendapatkan hampiran yang cukup akurat, jarak antar titik dapat
diperkecil, misalnya 0.1, 0.05, 0.01, dan seterusnya. Cobalah Anda
ulangi perhitungannya dengan nilai-nilai tersebut.


\>x=-1:0.1:1; y=x^2; i=1:cols(x)-1; sum(sqrt((x[i+1]-x[i])^2+(y[i+1]-y[i])^2))


    2.95639479497

\>x=-1:0.05:1; y=x^2; i=1:cols(x)-1; sum(sqrt((x[i+1]-x[i])^2+(y[i+1]-y[i])^2))


    2.95751302406

\>x=-1:0.01:1; y=x^2; i=1:cols(x)-1; sum(sqrt((x[i+1]-x[i])^2+(y[i+1]-y[i])^2))


    2.95787080795

Hasilnya (2.9564, 2.9575, 2.9579) semakin mendekati nilai eksak
2.95788571509 saat jarak antar titik diperkecil, karena poligon yang
terbentuk semakin menyerupai kurva parabola.


*** 5.5 Koordinat Kartesius


Berikut diberikan contoh perhitungan panjang kurva menggunakan
koordinat Kartesius. Kita akan hitung panjang kurva dengan persamaan
implisit:


$$x^3+y^3-3xy=0.$$\>z &= x^3+y^3-3\*x\*y; $z


$$y^3-3\,x\,y+x^3$$\>plot2d(z,r=2,level=0,n=100):


![images/Aplikom5_fixed-284.png](images/Aplikom5_fixed-284.png)

Kita tertarik pada kurva di kuadran pertama.


\>plot2d(z,a=0,b=2,c=0,d=2,level=[-10;0],n=100,contourwidth=3,style="/"):


![images/Aplikom5_fixed-285.png](images/Aplikom5_fixed-285.png)

Kita selesaikan persamaannya untuk x.


\>$z with y=l\*x, sol &= solve(%,x); $sol


$$l^3\,x^3+x^3-3\,l\,x^2$$$$\left[ x=\frac{3\,l}{l^3+1} , x=0 \right] $$Kita gunakan solusi tersebut untuk mendefinisikan fungsi dengan
Maxima.


\>function f(l) &= rhs(sol[1]); $'f(l)=f(l)


$$f\left(l\right)=\frac{3\,l}{l^3+1}$$Fungsi tersebut juga dapat digunaka untuk menggambar kurvanya. Ingat,
bahwa fungsi tersebut adalah nilai x dan nilai y=l*x, yakni x=f(l) dan
y=l*f(l).


\>plot2d(&f(x),&x\*f(x),xmin=-0.5,xmax=2,a=0,b=2,c=0,d=2,r=1.5):


![images/Aplikom5_fixed-289.png](images/Aplikom5_fixed-289.png)

Elemen panjang kurva adalah:


$$ds=\sqrt{f'(l)^2+(lf'(l)+f(l))^2}.$$\>function ds(l) &= ratsimp(sqrt(diff(f(l),l)^2+diff(l\*f(l),l)^2)); $'ds(l)=ds(l)


$${\it ds}\left(l\right)=\frac{\sqrt{9\,l^8+36\,l^6-36\,l^5-36\,l^3+
 36\,l^2+9}}{\sqrt{l^{12}+4\,l^9+6\,l^6+4\,l^3+1}}$$\>$integrate(ds(l),l,0,1)


$$\int_{0}^{1}{\frac{\sqrt{9\,l^8+36\,l^6-36\,l^5-36\,l^3+36\,l^2+9}
 }{\sqrt{l^{12}+4\,l^9+6\,l^6+4\,l^3+1}}\;dl}$$Integral tersebut tidak dapat dihitung secara eksak menggunakan
Maxima. Kita hitung integral etrsebut secara numerik dengan Euler.
Karena kurva simetris, kita hitung untuk nilai variabel integrasi dari
0 sampai 1, kemudian hasilnya dikalikan 2.


\>2\*integrate("ds(x)",0,1)


    4.91748872168

\>2\*romberg(&ds(x),0,1)// perintah Euler lain untuk menghitung nilai hampiran integral yang sama


    4.91748872168

Perhitungan di datas dapat dilakukan untuk sebarang fungsi x dan y
dengan mendefinisikan fungsi EMT, misalnya kita beri nama
panjangkurva. Fungsi ini selalu memanggil Maxima untuk menurunkan
fungsi yang diberikan.


\>function panjangkurva(fx,fy,a,b) ...


    ds=mxm("sqrt(diff(@fx,x)^2+diff(@fy,x)^2)");
    return romberg(ds,a,b);
    endfunction
</pre>
\>panjangkurva("x","x^2",-1,1) // cek untuk menghitung panjang kurva parabola sebelumnya


    2.95788571509

Bandingkan dengan nilai eksak di atas.


\>2\*panjangkurva(mxm("f(x)"),mxm("x\*f(x)"),0,1) // cek contoh terakhir, bandingkan hasilnya!


    4.91748872168

Kita hitung panjang spiral Archimides berikut ini dengan fungsi
tersebut.


\>plot2d("x\*cos(x)","x\*sin(x)",xmin=0,xmax=2\*pi,square=1):


![images/Aplikom5_fixed-293.png](images/Aplikom5_fixed-293.png)

\>panjangkurva("x\*cos(x)","x\*sin(x)",0,2\*pi)


    21.2562941482

Berikut kita definisikan fungsi yang sama namun dengan Maxima, untuk
perhitungan eksak.


\>&kill(ds,x,fx,fy)


    
                                     done
    

\>function ds(fx,fy) &&= sqrt(diff(fx,x)^2+diff(fy,x)^2)


    
                               2              2
                      sqrt(diff (fy, x) + diff (fx, x))
    

\>sol &= ds(x\*cos(x),x\*sin(x)); $sol // Kita gunakan untuk menghitung panjang kurva terakhir di atas


$$\sqrt{\left(\cos x-x\,\sin x\right)^2+\left(\sin x+x\,\cos x\right)
 ^2}$$\>$sol | trigreduce | expand, $integrate(%,x,0,2\*pi), %()


$$\sqrt{x^2+1}$$$$\frac{{\rm asinh}\; \left(2\,\pi\right)+2\,\pi\,\sqrt{4\,\pi^2+1}}{
 2}$$    21.2562941482

Hasilnya sama dengan perhitungan menggunakan fungsi EMT.


Berikut adalah contoh lain penggunaan fungsi Maxima tersebut.


\>plot2d("3\*x^2-1","3\*x^3-1",xmin=-1/sqrt(3),xmax=1/sqrt(3),square=1):


![images/Aplikom5_fixed-297.png](images/Aplikom5_fixed-297.png)

\>sol &= radcan(ds(3\*x^2-1,3\*x^3-1)); $sol


$$3\,x\,\sqrt{9\,x^2+4}$$\>$showev('integrate(sol,x,0,1/sqrt(3))), $2\*float(%) // panjang kurva di atas


$$3\,\int_{0}^{\frac{1}{\sqrt{3}}}{x\,\sqrt{9\,x^2+4}\;dx}=3\,\left(
 \frac{7^{\frac{3}{2}}}{27}-\frac{8}{27}\right)$$$$6.0\,\int_{0.0}^{0.5773502691896258}{x\,\sqrt{9.0\,x^2+4.0}\;dx}=
 2.337835372767141$$*** 5.6 Sikloid


Berikut kita akan menghitung panjang kurva lintasan (sikloid) suatu
titik pada lingkaran yang berputar ke kanan pada permukaan datar.
Misalkan jari-jari lingkaran tersebut adalah r. Posisi titik pusat
lingkaran pada saat t adalah:


$$(rt,r).$$Misalkan posisi titik pada lingkaran tersebut mula-mula (0,0) dan
posisinya pada saat t adalah:


$$(r(t-\sin(t)),r(1-\cos(t))).$$Berikut kita plot lintasan tersebut dan beberapa posisi lingkaran
ketika t=2 dan t=2pi (untuk r=1). Simbol t, r, x, y dibersihkan dulu
dari nilai-nilai lama di Maxima.


\>&kill(t,r,x,y,ex,ey,dsc)


    
                                     done
    

\>xs &= r\*(t-sin(t)); ys &= r\*(1-cos(t)); $xs, $ys


$$r\,\left(t-\sin t\right)$$$$r\,\left(1-\cos t\right)$$Berikut kita gambar sikloid untuk r=1.


\>ex &= x-sin(x); ey &= 1-cos(x); aspect(1);

\>function cx(t) := t-sin(t)

\>function cy(t) := 1-cos(t)

\>plot2d("x-sin(x)","1-cos(x)",xmin=0,xmax=4pi,square=1); ...  
\>     plot2d("2+cos(x)","1+sin(x)",xmin=0,xmax=2pi,\>add,color=blue); ...  
\>     plot2d([2,cx(2)],[1,cy(2)],color=red,\>add); ...  
\>     plot2d(cx(2),cy(2),\>points,\>add,color=red); ...  
\>     plot2d("2pi+cos(x)","1+sin(x)",xmin=0,xmax=2pi,\>add,color=blue); ...  
\>     plot2d([2pi,cx(2pi)],[1,cy(2pi)],color=red,\>add);  ...  
\>     plot2d(cx(2pi),cy(2pi),\>points,\>add,color=red):


![images/Aplikom5_fixed-305.png](images/Aplikom5_fixed-305.png)

Berikut dihitung panjang lintasan untuk 1 putaran penuh. (Jangan salah
menduga bahwa panjang lintasan 1 putaran penuh sama dengan keliling
lingkaran!)


\>dsc &= radcan(sqrt(diff(ex,x)^2+diff(ey,x)^2)); $dsc // elemen panjang kurva sikloid


$$\sqrt{\sin ^2x+\cos ^2x-2\,\cos x+1}$$\>dsc &= trigsimp(dsc); $dsc


$$\sqrt{2-2\,\cos x}$$\>$showev('integrate(dsc,x,0,2\*pi)) // hitung panjang sikloid satu putaran penuh


$$\int_{0}^{2\,\pi}{\sqrt{2-2\,\cos x}\;dx}=8$$\>integrate(mxm("dsc"),0,2\*pi) // hitung secara numerik


    8

\>romberg(mxm("dsc"),0,2\*pi) // cara lain hitung secara numerik


    8

Perhatikan, seperti terlihat pada gambar, panjang sikloid lebih besar
daripada keliling lingkarannya, yakni:


$$2\pi.$$*** 5.7 Kurvatur (Kelengkungan) Kurva


Aslinya, kelengkungan kurva diferensiabel (yakni, kurva mulus yang
tidak lancip) di titik P didefinisikan melalui lingkaran oskulasi
(yaitu, lingkaran yang melalui titik P dan terbaik memperkirakan,
paling banyak menyinggung kurva di sekitar P). Pusat dan radius
kelengkungan kurva di P adalah pusat dan radius lingkaran oskulasi.
Kelengkungan adalah kebalikan dari radius kelengkungan:


$$\kappa =\frac {1}{R}$$dengan R adalah radius kelengkungan. (Setiap lingkaran memiliki
kelengkungan ini pada setiap titiknya, dapat diartikan, setiap
lingkaran berputar 2pi sejauh 2piR.)


Definisi ini sulit dimanipulasi dan dinyatakan ke dalam rumus untuk
kurva umum. Oleh karena itu digunakan definisi lain yang ekivalen.


*** 5.8 Definisi Kurvatur dengan Fungsi Parametrik Panjang Kurva


Setiap kurva diferensiabel dapat dinyatakan dengan persamaan
parametrik terhadap panjang kurva s:


$$\gamma(s) = (x(s),\ y(s)),$$dengan x dan y adalah fungsi riil yang diferensiabel, yang memenuhi:


$$\|\gamma'(s)\|=\sqrt{x'(s)^2+y'(s)^2}=1.$$Ini berarti bahwa vektor singgung


$$\mathbf{T}(s)=(x'(s),\ y'(s))$$memiliki norm 1 dan merupakan vektor singgung satuan.


Apabila kurvanya memiliki turunan kedua, artinya turunan kedua x dan y
ada, maka T'(s) ada. Vektor ini merupakan normal kurva yang arahnya
menuju pusat kurvatur, norm-nya merupakan nilai kurvatur
(kelengkungan):


$$ \begin{aligned}\mathbf{T}(s) &= \mathbf{\gamma}'(s),\\ \mathbf{T}^{2}(s) &=1\ \text{(konstanta)}\Rightarrow \mathbf{T}'(s)\cdot \mathbf{T}(s)=0\\ \kappa(s) &=\|\mathbf {T}'(s)\|= \|\mathbf{\gamma}''(s)\|=\sqrt{x''(s)^{2}+y''(s)^{2}}.\end{aligned}$$Nilai


$$R(s)=\frac{1}{\kappa(s)}$$disebut jari-jari (radius) kelengkungan kurva.


Bilangan riil


$$ k(s) = \pm\kappa(s)$$disebut nilai kelengkungan bertanda.


Contoh:


Akan ditentukan kurvatur lingkaran


$$x=r\cos t,\ y= r\sin t.$$\>&kill(s,k,xc,yc); xc &= r\*cos(t); yc &=r\*sin(t);

\>&assume(t\>0,r\>0); s &=integrate(sqrt(diff(xc,t)^2+diff(yc,t)^2),t,0,t); s // elemen panjang kurva, panjang busur lingkaran (s)


    
                                     r t
    

\>&kill(s); xc &= r\*cos(s/r); yc &=r\*sin(s/r); // definisi ulang persamaan parametrik terhadap s dengan substitusi t=s/r

\>k &= trigsimp(sqrt(diff(xc,s,2)^2+diff(yc,s,2)^2)); $k // nilai kurvatur lingkaran dengan menggunakan definisi di atas


$$\frac{1}{r}$$Untuk representasi parametrik umum, misalkan


$$x = x(t),\ y= y(t)$$merupakan persamaan parametrik untuk kurva bidang yang
terdiferensialkan dua kali. Kurvatur untuk kurva tersebut
didefinisikan sebagai


$$\begin{aligned}\kappa &= \frac{d\phi}{ds}=\frac{\frac{d\phi}{dt}}{\frac{ds}{dt}}\quad (\phi \text{ adalah sudut kemiringan garis singgung dan }s \text{ adalah panjang kurva})\\ &=\frac{\frac{d\phi}{dt}}{\sqrt{(\frac{dx}{dt})^2+(\frac{dy}{dt})^2}}= \frac{\frac{d\phi}{dt}}{\sqrt{x'(t)^2+y'(t)^2}}.\end{aligned}.$$Selanjutnya, pembilang pada persamaan di atas dapat dicari sebagai
berikut.


$$\begin{aligned}\sec^2\phi\frac{d\phi}{dt} &= \frac{d}{dt}\left(\tan\phi\right)= \frac{d}{dt}\left(\frac{dy}{dx}\right)= \frac{d}{dt}\left(\frac{dy/dt}{dx/dt}\right)= \frac{d}{dt}\left(\frac{y'(t)}{x'(t)}\right)=\frac{x'(t)y''(t)-x''(t)y'(t)}{x'(t)^2}.\\ & \\ \frac{d\phi}{dt} &= \frac{1}{\sec^2\phi}\frac{x'(t)y''(t)-x''(t)y'(t)}{x'(t)^2}\\ &= \frac{1}{1+\tan^2\phi}\frac{x'(t)y''(t)-x''(t)y'(t)}{x'(t)^2}\\ &= \frac{1}{1+\left(\frac{y'(t)}{x'(t)}\right)^2}\frac{x'(t)y''(t)-x''(t)y'(t)}{x'(t)^2}\\ &= \frac{x'(t)y''(t)-x''(t)y'(t)}{x'(t)^2+y'(t)^2}.\end{aligned}$$Jadi, rumus kurvatur untuk kurva parametrik


$$x=x(t),\ y=y(t)$$adalah


$$\kappa(t) = \frac{x'(t)y''(t)-x''(t)y'(t)}{\left(x'(t)^2+y'(t)^2\right)^{3/2}}. Jika kurvanya dinyatakan dengan persamaan parametrik pada koordinat kutub$$$$x=r(\theta)\cos\theta,\ y=r(\theta)\sin\theta,$$maka rumus kurvaturnya adalah


$$\kappa(\theta) = \frac{r(\theta)^2+2r'(\theta)^2-r(\theta)r''(\theta)}{\left(r(\theta)^2+r'(\theta)^2\right)^{3/2}}.$$(Silakan Anda turunkan rumus tersebut!) Catatan: penyebut pada rumus
di atas adalah (r(t)^2 + r'(t)^2)^(3/2). Penurunan: dari x=r cos t,
y=r sin t diperoleh x'=r' cos t - r sin t, y'=r' sin t + r cos t,
sehingga x'^2+y'^2 = r^2+r'^2. Selanjutnya x'y''-x''y' = r^2 + 2r'^2 -
r r''. Dengan rumus kurvatur untuk persamaan parametrik, diperoleh
rumus kurvatur pada koordinat kutub.


$$\kappa(\theta)=\frac{r^2+2r'^2-rr''}{\left(r^2+r'^2\right)^{3/2}}$$Contoh:


Lingkaran dengan pusat (0,0) dan jari-jari r dapat dinyatakan dengan
persamaan parametrik


$$x=r\cos t,\ y=r\sin t.$$Nilai kelengkungan lingkaran tersebut adalah


$$\kappa(t)=\frac{x'(t)y''(t)-x''(t)y'(t)}{\left(x'(t)^2+y'(t)^2\right)^{3/2}}=\frac{r^2}{r^3}=\frac 1 r.$$Hasil cocok dengan definisi kurvatur suatu kelengkungan. Kurva


$$y=f(x)$$dapat dinyatakan ke dalam persamaan parametrik


$$x=t,\ y=f(t),\ \text{ dengan } x'(t)=1,\ x''(t)=0,$$sehingga kurvaturnya adalah


$$\kappa(t) = \frac{y''(t)}{\left(1+y'(t)^2\right)^{3/2}}.$$Contoh:


Akan ditentukan kurvatur parabola


$$y=ax^2+bx+c.$$\>&kill(a,b,c) // pastikan a, b, c adalah simbol bebas


    
                                     done
    

\>function f(x) &= a\*x^2+b\*x+c; $y=f(x)


$$y=a\,x^2+b\,x+c$$\>function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x) // kelengkungan parabola 


$$k\left(x\right)=\frac{2\,a}{\left(\left(2\,a\,x+b\right)^2+1\right)
 ^{\frac{3}{2}}}$$\>function f(x) &= x^2+x+1; $y=f(x) // akan kita plot kelengkungan parabola untuk a=b=c=1


$$y=x^2+x+1$$\>function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x) // kelengkungan parabola 


$$k\left(x\right)=\frac{2}{\left(\left(2\,x+1\right)^2+1\right)^{
 \frac{3}{2}}}$$Berikut kita gambar parabola tersebut beserta kurva kelengkungan,
kurva jari-jari kelengkungan dan salah satu lingkaran oskulasi di
titik puncak parabola. Perhatikan, puncak parabola dan jari-jari
lingkaran oskulasi di puncak parabola adalah


$$(-1/2,3/4),\ 1/k(2)=1/2,$$sehingga pusat lingkaran oskulasi adalah (-1/2, 5/4).


\>plot2d(["f(x)", "k(x)"],-2,1, color=[blue,red]); plot2d("1/k(x)",-1.5,1,color=green,\>add); ...  
\>   plot2d("-1/2+1/k(-1/2)\*cos(x)","5/4+1/k(-1/2)\*sin(x)",xmin=0,xmax=2pi,\>add,color=blue):


![images/Aplikom5_fixed-338.png](images/Aplikom5_fixed-338.png)

Untuk kurva yang dinyatakan dengan fungsi implisit


$$F(x,y)=0$$dengan turunan-turunan parsial


$$F_x=\frac{\partial F}{\partial x},\ F_y=\frac{\partial F}{\partial y},\ F_{xy}=\frac{\partial}{\partial y}\left(\frac{\partial F}{\partial x}\right),\ F_{xx}=\frac{\partial}{\partial x}\left(\frac{\partial F}{\partial x}\right),\ F_{yy}=\frac{\partial}{\partial y}\left(\frac{\partial F}{\partial y}\right),$$berlaku


$$F_x dx+ F_y dy = 0\text{ atau } \frac{dy}{dx}=-\frac{F_x}{F_y},$$sehingga kurvaturnya adalah


$$\kappa =\frac {F_y^2F_{xx}-2F_xF_yF_{xy}+F_x^2F_{yy}}{\left(F_x^2+F_y^2\right)^{3/2}}.$$(Silakan Anda turunkan sendiri!) Penurunan: dari F(x,y)=0 diperoleh
y'=-F_x/F_y. Turunan kedua y'' diperoleh dengan menurunkan y' sekali
lagi (dengan aturan rantai pada x dan y): y'' = -(F_y^2 F_xx - 2 F_x
F_y F_xy + F_x^2 F_yy)/F_y^3. Dengan rumus kurvatur y''/(1+y'^2)^(3/2)
dan 1+y'^2 = (F_x^2+F_y^2)/F_y^2, diperoleh rumus di atas, sampai pada
tanda (tanda bergantung pada orientasi kurva).


Contoh 1:


Parabola


$$y=ax^2+bx+c$$dapat dinyatakan ke dalam persamaan implisit


$$ax^2+bx+c-y=0.$$\>function F(x,y) &=a\*x^2+b\*x+c-y; $F(x,y)


$$-y+a\,x^2+b\,x+c$$\>Fx &= diff(F(x,y),x), Fxx &=diff(F(x,y),x,2), Fy &=diff(F(x,y),y), Fxy &=diff(diff(F(x,y),x),y), Fyy &=diff(F(x,y),y,2)  


    
                                  2 a x + b
    
    
                                     2 a
    
    
                                     - 1
    
    
                                      0
    
    
                                      0
    

\>function k(x) &= (Fy^2\*Fxx-2\*Fx\*Fy\*Fxy+Fx^2\*Fyy)/(Fx^2+Fy^2)^(3/2); $'k(x)=k(x) // kurvatur parabola tersebut


$$k\left(x\right)=\frac{2\,a}{\left(\left(2\,a\,x+b\right)^2+1\right)
 ^{\frac{3}{2}}}$$Hasilnya sama dengan sebelumnya yang menggunakan persamaan parabola
biasa. *** 5.9 Latihan Integral Tentu dan Aplikasinya


* 
Bukalah buku Kalkulus.

* 
Cari dan pilih beberapa (paling sedikit 5 fungsi berbeda
* tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian definisikan di
* EMT pada baris-baris perintah berikut (jika perlu tambahkan lagi).

* 
Untuk setiap fungsi, tentukan anti turunannya (jika ada), hitunglah
* integral tentu dengan batas-batas yang menarik (Anda tentukan
* sendiri), seperti contoh-contoh tersebut.

* 
Lakukan hal yang sama untuk fungsi-fungsi yang tidak dapat
* diintegralkan (cari sedikitnya 3 fungsi).

* 
Gambar grafik fungsi dan daerah integrasinya pada sumbu koordinat
* yang sama.

* 
Gunakan integral tentu untuk mencari luas daerah yang dibatasi oleh
* dua kurva yang berpotongan di dua titik. (Cari dan gambar kedua kurva
* dan arsir (warnai) daerah yang dibatasi oleh keduanya.)

* 
Gunakan integral tentu untuk menghitung volume benda putar kurva y=
* f(x) yang diputar mengelilingi sumbu x dari x=a sampai x=b, yakni


$$V = \int_a^b \pi (f(x)^2\ dx.$$Penyelesaian.


(a) Lima fungsi dengan integral tentu pada batas-batas pilihan.
Antiturunan dicari dengan Maxima, kemudian diperiksa dengan hasil
numerik EMT.


$$\int_0^2(x^3-2x+1)\,dx,\quad \int_0^{\pi/2}\sin x\cos x\,dx,\quad \int_1^e\ln x\,dx,\quad \int_0^1 xe^{x^2}dx,\quad \int_0^1\frac{dx}{1+x^2}$$\>$showev('integrate(x^3-2\*x+1,x,0,2))


$$\int_{0}^{2}{x^3-2\,x+1\;dx}=2$$\>$showev('integrate(sin(x)\*cos(x),x,0,pi/2))


$$\int_{0}^{\frac{\pi}{2}}{\cos x\,\sin x\;dx}=\frac{1}{2}$$\>$showev('integrate(log(x),x,1,%e))


$$\int_{1}^{e}{\log x\;dx}=1$$\>$showev('integrate(x\*exp(x^2),x,0,1))


$$\int_{0}^{1}{x\,e^{x^2}\;dx}=\frac{e}{2}-\frac{1}{2}$$\>$showev('integrate(1/(1+x^2),x,0,1))


$$\int_{0}^{1}{\frac{1}{x^2+1}\;dx}=\frac{\pi}{4}$$$$2,\qquad \frac12,\qquad 1,\qquad \frac{e-1}{2},\qquad \frac\pi4$$\>integrate("x^3-2\*x+1",0,2)


    2

\>integrate("sin(x)\*cos(x)",0,pi/2)


    0.5

\>integrate("log(x)",1,exp(1))


    1

\>integrate("x\*exp(x^2)",0,1)


    0.85914091423

\>integrate("1/(1+x^2)",0,1)


    0.785398163397

Grafik masing-masing fungsi beserta daerah integrasinya (daerah yang
diarsir):


\>x=linspace(0,2,200); xi=flipx(x); plot2d("x^3-2\*x+1",-0.2,2.2); plot2d(x|xi,(x^3-2\*x+1)|0\*xi,\>filled,style="/",fillcolor=3,\>add):


![images/Aplikom5_fixed-355.png](images/Aplikom5_fixed-355.png)

\>x=linspace(0,pi/2,200); xi=flipx(x); plot2d("sin(x)\*cos(x)",-0.2,pi/2+0.2); plot2d(x|xi,(sin(x)\*cos(x))|0\*xi,\>filled,style="/",fillcolor=3,\>add):


![images/Aplikom5_fixed-356.png](images/Aplikom5_fixed-356.png)

\>x=linspace(1,E,200); xi=flipx(x); plot2d("log(x)",0.5,3); plot2d(x|xi,log(x)|0\*xi,\>filled,style="/",fillcolor=3,\>add):


![images/Aplikom5_fixed-357.png](images/Aplikom5_fixed-357.png)

\>x=linspace(0,1,200); xi=flipx(x); plot2d("x\*exp(x^2)",-0.2,1.2); plot2d(x|xi,(x\*exp(x^2))|0\*xi,\>filled,style="/",fillcolor=3,\>add):


![images/Aplikom5_fixed-358.png](images/Aplikom5_fixed-358.png)

\>x=linspace(0,1,200); xi=flipx(x); plot2d("1/(1+x^2)",-0.2,1.2); plot2d(x|xi,(1/(1+x^2))|0\*xi,\>filled,style="/",fillcolor=3,\>add):


![images/Aplikom5_fixed-359.png](images/Aplikom5_fixed-359.png)

Penjelasan: hasil numerik sama dengan hasil eksak. Misalnya integral x
e^(x^2) dari 0 sampai 1 memberikan (e-1)/2 = 0.85914, dan integral
1/(1+x^2) dari 0 sampai 1 memberikan arctan 1 - arctan 0 = pi/4 =
0.7854.


(b) Fungsi yang tidak memiliki antiturunan berbentuk fungsi elementer,
sehingga integral tentunya dihitung secara numerik:


$$\int_0^1 e^{x^2}dx,\qquad \int_0^2\sin(x^2)\,dx,\qquad \int_0^1\sqrt{1+x^4}\,dx$$\>integrate("exp(x^2)",0,1)


    1.46265174591

\>integrate("sin(x^2)",0,2)


    0.804776489344

\>integrate("sqrt(1+x^4)",0,1)


    1.08942941322

\>romberg("exp(x^2)",0,1)


    1.46265174591

\>plot2d("exp(x^2)",-0.2,1.2); x=linspace(0,1,100); xi=flipx(x); plot2d(x|xi,exp(x^2)|0\*xi,\>filled,style="/",fillcolor=3,\>add):


![images/Aplikom5_fixed-361.png](images/Aplikom5_fixed-361.png)

\>x=linspace(0,2,300); xi=flipx(x); plot2d("sin(x^2)",-0.2,2.2); plot2d(x|xi,sin(x^2)|0\*xi,\>filled,style="/",fillcolor=3,\>add):


![images/Aplikom5_fixed-362.png](images/Aplikom5_fixed-362.png)

\>x=linspace(0,1,200); xi=flipx(x); plot2d("sqrt(1+x^4)",-0.2,1.2); plot2d(x|xi,sqrt(1+x^4)|0\*xi,\>filled,style="/",fillcolor=3,\>add):


![images/Aplikom5_fixed-363.png](images/Aplikom5_fixed-363.png)

Penjelasan: integral-integral tersebut tidak dapat diselesaikan dengan
Teorema Dasar Kalkulus secara elementer, namun nilainya dapat dihitung
dengan metode kuadratur (perintah integrate dan romberg memberikan
hasil yang sama). Daerah yang diarsir pada gambar adalah daerah yang
luasnya sama dengan nilai integral e^(x^2) dari 0 sampai 1.


(c) Luas daerah yang dibatasi dua kurva yang berpotongan di dua titik:
parabola y=x^2 dan garis y=2x+3.


$$L=\int_{-1}^{3}\big[(2x+3)-x^2\big]\,dx$$\>&solve(x^2=2\*x+3,x)


    
                               [x = 3, x = - 1]
    

\>integrate("(2\*x+3)-x^2",-1,3)


    10.6666666667

\>plot2d("x^2",-1.5,3.5); plot2d("2\*x+3",\>add); x=linspace(-1,3,200); xi=flipx(x); plot2d(x|xi,x^2|(2\*xi+3),\>filled,style="/",fillcolor=3,\>add):


![images/Aplikom5_fixed-365.png](images/Aplikom5_fixed-365.png)

$$x^2=2x+3\Rightarrow x=-1\ \text{atau}\ x=3,\qquad L=\left[3x+x^2-\frac{x^3}{3}\right]_{-1}^{3}=\frac{32}{3}\approx 10.667$$Penjelasan: titik potong kedua kurva adalah x=-1 dan x=3. Pada selang
tersebut garis berada di atas parabola, sehingga luas daerah arsiran
adalah integral selisih (garis dikurangi parabola), yaitu 32/3.


(d) Volume benda putar. Kurva y=sqrt(x), 0&lt;=x&lt;=4, diputar mengelilingi
sumbu x:


$$V=\pi\int_0^4(\sqrt x)^2\,dx=\pi\int_0^4x\,dx=8\pi$$\>$showev('integrate(%pi\*x,x,0,4))


$$\pi\,\int_{0}^{4}{x\;dx}=8\,\pi$$\>pi\*integrate("x",0,4)


    25.1327412287

\>x=linspace(0,4,40)'; t=linspace(0,2\*pi,60); X=x+0\*t; Y=sqrt(x)\*cos(t); Z=sqrt(x)\*sin(t); plot3d(X,Y,Z):


![images/Aplikom5_fixed-369.png](images/Aplikom5_fixed-369.png)

Penjelasan: setiap irisan tegak lurus sumbu x berupa cakram
berjari-jari sqrt(x), sehingga luasnya pi x. Jumlah volume semua
cakram adalah 8 pi = 25.13. Gambar berupa permukaan benda putar yang
terbentuk (paraboloid).


$$\text{Contoh lain: } y=x^2+1,\ 0\le x\le1:\quad V=\pi\int_0^1(x^2+1)^2dx=\frac{28\pi}{15}$$\>pi\*integrate("(x^2+1)^2",0,1)


    5.8643062867

(e) Panjang kurva y=f(x) dari x=a sampai x=b. Dipilih f(x)=x^(3/2)
pada [0,4] dan f(x)=cosh x pada [0,1]:


$$S=\int_0^4\sqrt{1+\left(\frac32\sqrt x\right)^2}\,dx=\int_0^4\sqrt{1+\frac94x}\,dx=\frac{8}{27}\left(10\sqrt{10}-1\right)$$\>$showev('integrate(sqrt(1+diff(x^(3/2),x)^2),x,0,4))


$$\int_{0}^{4}{\sqrt{\frac{9\,x}{4}+1}\;dx}=\frac{8\,10^{\frac{3}{2}}
 }{27}-\frac{8}{27}$$\>integrate("sqrt(1+9\*x/4)",0,4)


    9.07341528939

\>integrate("sqrt(1+sinh(x)^2)",0,1), sinh(1)


    1.17520119364
    1.17520119364

\>plot2d("x^(3/2)",0,4):


![images/Aplikom5_fixed-373.png](images/Aplikom5_fixed-373.png)

Penjelasan: untuk f(x)=x^(3/2), f'(x)=(3/2) sqrt(x). Integralnya dapat
dihitung eksak dan nilainya 9.0734. Untuk f(x)=cosh x, 1+sinh^2 x =
cosh^2 x sehingga panjang kurvanya adalah sinh 1 = 1.1752 (hasil
numerik sama).


(f) Panjang kurva dalam koordinat kutub: kardioid r=1+cos t. Dengan
x=r cos t, y=r sin t:


$$S=\int_{0}^{2\pi}\sqrt{x'(t)^2+y'(t)^2}\,dt=\int_0^{2\pi}\sqrt{r^2+r'^2}\,dt=\int_0^{2\pi}\sqrt{2+2\cos t}\,dt=8$$\>plot2d("(1+cos(x))\*cos(x)","(1+cos(x))\*sin(x)",xmin=0,xmax=2\*pi,square=1):


![images/Aplikom5_fixed-375.png](images/Aplikom5_fixed-375.png)

\>integrate("sqrt((1+cos(x))^2+sin(x)^2)",0,2\*pi)


    8

Penjelasan: karena 2+2cos t = 4cos^2(t/2), panjang kardioid adalah 4
kali integral |cos(t/2)| dari 0 sampai 2 pi, yaitu 8.


(g) Kurvatur. Dipilih elips (bukan lingkaran atau parabola) dan
dinyatakan dengan empat representasi:


$$\text{Kartesius: } y=\sqrt{1-\tfrac{x^2}{4}},\quad \text{kutub: } r(\theta)=\frac{1}{\sqrt{\cos^2\theta/4+\sin^2\theta}},\quad \text{parametrik: } x=2\cos t,\ y=\sin t,\quad \text{implisit: } \frac{x^2}{4}+y^2-1=0$$\>&forget(t\>0); &forget(r\>0);

\>xe &= 2\*cos(t); ye &= sin(t);

\>kt &= trigsimp((diff(xe,t)\*diff(ye,t,2)-diff(xe,t,2)\*diff(ye,t))/(diff(xe,t)^2+diff(ye,t)^2)^(3/2)); $kt


$$-\frac{2}{\sqrt{4-3\,\cos ^2t}\,\left(3\,\cos ^2t-4\right)}$$\>kt(t=0), kt(t=pi/2)


    2
    0.25

$$\kappa(t)=\frac{2}{(4\sin^2t+\cos^2t)^{3/2}},\qquad \kappa(0)=2,\quad \kappa(\pi/2)=\frac14$$\>function F(x,y) &= x^2/4+y^2-1


    
                                       2
                                  2   x
                                 y  + -- - 1
                                      4
    

\>Fx &= diff(F(x,y),x); Fy &= diff(F(x,y),y); Fxx &= diff(F(x,y),x,2); Fyy &= diff(F(x,y),y,2); Fxy &= diff(diff(F(x,y),x),y);

\>ki &= (Fy^2\*Fxx-2\*Fx\*Fy\*Fxy+Fx^2\*Fyy)/(Fx^2+Fy^2)^(3/2);

\>ki(x=2,y=0), ki(x=0,y=1)


    2
    0.25

\>function yk(x) &= sqrt(1-x^2/4); kk &= diff(yk(x),x,2)/(1+diff(yk(x),x)^2)^(3/2); kk(x=0)


    -0.25

\>function rk(t) &= 1/sqrt(cos(t)^2/4+sin(t)^2)


    
                                      1
                           -----------------------
                                             2
                                   2      cos (t)
                           sqrt(sin (t) + -------)
                                             4
    

\>kp &= (rk(t)^2+2\*diff(rk(t),t)^2-rk(t)\*diff(rk(t),t,2))/(rk(t)^2+diff(rk(t),t)^2)^(3/2);

\>kp(t=0), kp(t=pi/2)


    2
    0.25

Penjelasan: keempat representasi memberikan nilai kurvatur yang sama:
2 di titik (2,0) (ujung sumbu panjang, kurva paling melengkung) dan
1/4 di titik (0,1) (ujung sumbu pendek). Pada representasi Kartesius
nilainya -0.25 karena di (0,1) kurva cekung ke bawah (y''&lt;0); besar
kelengkungannya tetap 1/4. Jari-jari lingkaran oskulasi di (0,1)
adalah R=1/(1/4)=4 dengan pusat (0,-3).


\>plot2d("2\*cos(x)","sin(x)",xmin=0,xmax=2\*pi,square=1,r=5); plot2d("4\*cos(x)","-3+4\*sin(x)",xmin=0,xmax=2\*pi,\>add,color=red):


![images/Aplikom5_fixed-379.png](images/Aplikom5_fixed-379.png)

\>plot2d(["2/(4\*sin(x)^2+cos(x)^2)^(3/2)","(4\*sin(x)^2+cos(x)^2)^(3/2)/2"],0,2\*pi,color=[green,red]):


![images/Aplikom5_fixed-380.png](images/Aplikom5_fixed-380.png)

Gambar pertama menunjukkan elips (hitam) dan lingkaran oskulasinya di
titik (0,1) (merah) yang menyinggung elips dengan baik di sekitar
titik tersebut. Gambar kedua menunjukkan kurva kurvatur (hijau) dan
kurva jari-jari kelengkungan (merah) terhadap t: kurvatur maksimum 2
di t=0 dan t=pi, serta minimum 1/4 di t=pi/2 dan t=3pi/2.


(Pilih fungsinya dan gambar kurva dan benda putar yang dihasilkan.
Anda dapat mencari contoh-contoh bagaimana cara menggambar benda hasil
perputaran suatu kurva.)


- Gunakan integral tentu untuk menghitung panjang kurva y=f(x) dari
x=a sampai x=b dengan menggunakan rumus:


$$S = \int_a^b \sqrt{1+(f'(x))^2} \ dx.$$(Pilih fungsi dan gambar kurvanya.)


- Apabila fungsi dinyatakan dalam koordinat kutub x=f(r,t), y=g(r,t),
r=h(t), x=a bersesuaian dengan t=t0 dan x=b bersesuian dengan t=t1,
maka rumus di atas akan menjadi:


$$S=\int_{t_0}^{t_1} \sqrt{x'(t)^2+y'(t)^2}\ dt.$$* 
Pilih beberapa kurva menarik (selain lingkaran dan parabola) dari
* buku  kalkulus. Nyatakan setiap kurva tersebut dalam bentuk:
*   a. koordinat Kartesius (persamaan y=f(x))
*   b. koordinat kutub ( r=r(theta))
*   c. persamaan parametrik x=x(t), y=y(t)
*   d. persamaan implit F(x,y)=0

* 
Tentukan kurvatur masing-masing kurva dengan menggunakan keempat
* representasi tersebut (hasilnya harus sama).

* 
Gambarlah kurva asli, kurva kurvatur, kurva jari-jari lingkaran
* oskulasi, dan salah satu lingkaran oskulasinya. ** 6. Barisan dan
* Deret


*** 6.1 Uraian Materi


Barisan adalah fungsi yang daerah asalnya bilangan asli, ditulis a_1,
a_2, a_3, ... atau (a_n). Barisan konvergen ke L jika a_n mendekati L
untuk n menuju tak hingga; jika tidak, barisan divergen. Barisan
monoton dan terbatas selalu konvergen.


$$\lim_{n\to\infty}a_n=L \iff \forall\varepsilon>0\ \exists N:\ n>N\Rightarrow|a_n-L|<\varepsilon$$Deret adalah jumlah suku-suku barisan. Jumlah parsial ke-n adalah S_n
= a_1+...+a_n. Deret konvergen jika barisan jumlah parsial (S_n)
konvergen, dan jumlah deret adalah limitnya. Syarat perlu
kekonvergenan: a_n menuju 0 (jika tidak, deret pasti divergen).


$$S_n=\sum_{k=1}^{n}a_k,\qquad \sum_{k=1}^{\infty}a_k=\lim_{n\to\infty}S_n$$Deret dan uji kekonvergenan yang penting: - Deret geometri: jumlah a
r^k (k mulai 0) konvergen ke a/(1-r) jika |r|&lt;1, dan divergen jika
|r|&gt;=1.


- Deret harmonik jumlah 1/k divergen; deret-p jumlah 1/k^p konvergen
jika p&gt;1 dan divergen jika p&lt;=1.


- Uji rasio: jika limit |a_(k+1)/a_k| = rho, deret konvergen untuk
rho&lt;1 dan divergen untuk rho&gt;1.


- Uji deret selang-seling (Leibniz): jika a_k turun menuju 0, maka
jumlah (-1)^k a_k konvergen.


- Deret teleskopik: suku-suku yang berurutan saling menghapus sehingga
jumlah parsialnya dapat dicari dengan mudah. latex: \sum_{k=0}^\infty
ar^k=\frac{a}{1-r}\ (|r|&lt;1),\qquad \sum_{k=1}^\infty\frac1{k^p}\
\begin{cases}\text{konvergen} &amp; p&gt;1\\ \text{divergen} &amp;
p\le1\end{cases}


Deret Taylor menyatakan fungsi sebagai deret pangkat di sekitar titik
a, yang menghampiri fungsi dengan polinomial. Deret Taylor di sekitar
a=0 disebut deret Maclaurin.


$$f(x)=\sum_{k=0}^\infty\frac{f^{(k)}(a)}{k!}(x-a)^k,\qquad e^x=\sum_{k=0}^\infty\frac{x^k}{k!},\quad \sin x=\sum_{k=0}^\infty\frac{(-1)^kx^{2k+1}}{(2k+1)!}$$*** 6.2 Barisan dan Deret di EMT


(Catatan: bagian ini belum lengkap. Anda dapat membaca contoh-contoh
pengguanaan EMT dan Maxima untuk menghitung limit barisan, rumus
jumlah parsial suatu deret, jumlah tak hingga suatu deret konvergen,
dan sebagainya. Anda dapat mengeksplor contoh-contoh di EMT atau
perbagai panduan penggunaan Maxima di software Maxima atau dari
Internet.)


Barisan dapat didefinisikan dengan beberapa cara di dalam EMT, di
antaranya:


* 
dengan cara yang sama seperti mendefinisikan vektor dengan
* elemen-elemen beraturan (menggunakan titik dua ":");

* 
menggunakan perintah "sequence" dan rumus barisan (suku ke -n);

* 
menggunakan perintah "iterate" atau "niterate";

* 
menggunakan fungsi Maxima "create_list" atau "makelist" untuk
* menghasilkan barisan simbolik;

* 
menggunakan fungsi biasa yang inputnya vektor atau barisan;

* 
menggunakan fungsi rekursif.


EMT menyediakan beberapa perintah (fungsi) terkait barisan, yakni:


* 
sum: menghitung jumlah semua elemen suatu barisan

* 
cumsum: jumlah kumulatif suatu barisan

* 
differences: selisih antar elemen-elemen berturutan


EMT juga dapat digunakan untuk menghitung jumlah deret berhingga
maupun deret tak hingga, dengan menggunakan perintah (fungsi) "sum".
Perhitungan dapat dilakukan secara numerik maupun simbolik dan eksak.


Berikut adalah beberapa contoh perhitungan barisan dan deret
menggunakan EMT.


\>&kill(k,x,t,r,s,n) // hapus nilai-nilai lama dari bab sebelumnya (jika ada)


    
                                     done
    

\>1:10 // barisan sederhana


    [1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

\>1:2:30


    [1,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29]

*** 6.3 Iterasi dan Barisan


EMT menyediakan fungsi iterate("g(x)", x0, n) untuk melakukan iterasi


$$x_{k+1}=g(x_k), \ x_0=x_0, k= 1, 2, 3, ..., n.$$Berikut ini disajikan contoh-contoh penggunaan iterasi dan rekursi
dengan EMT. Contoh pertama menunjukkan pertumbuhan dari nilai awal
1000 dengan laju pertambahan 5%, selama 10 periode.


\>q=1.05; iterate("x\*q",1000,n=10)'


             1000 
             1050 
           1102.5 
          1157.63 
          1215.51 
          1276.28 
           1340.1 
           1407.1 
          1477.46 
          1551.33 
          1628.89 

Contoh berikutnya memperlihatkan bahaya menabung di bank pada masa
sekarang! Dengan bunga tabungan sebesar 6% per tahun atau 0.5% per
bulan dipotong pajak 20%, dan biaya administrasi 10000 per bulan,
tabungan sebesar 1 juta tanpa diambil selama sekitar 10 tahunan akan
habis diambil oleh bank!


\>r=0.005; plot2d(iterate("(1+0.8\*r)\*x-10000",1000000,n=130)):


![images/Aplikom5_fixed-387.png](images/Aplikom5_fixed-387.png)

Silakan Anda coba-coba, dengan tabungan minimal berapa agar tidak akan
habis diambil oleh bank dengan ketentuan bunga dan biaya administrasi
seperti di atas.


Berikut adalah perhitungan minimal tabungan agar aman di bank dengan
bunga sebesar r dan biaya administrasi a, pajak bunga 20%.


\>$solve(0.8\*r\*A-a,A), $% with [r=0.005, a=10] 


$$\left[ A=\frac{5\,a}{4\,r} \right] $$$$\left[ A=2500.0 \right] $$Berikut didefinisikan fungsi untuk menghitung saldo tabungan, kemudian
dilakukan iterasi.


\>function saldo(x,r,a) := round((1+0.8\*r)\*x-a,2);

\>iterate({{"saldo",0.005,10}},1000,n=6)


    [1000,  994,  987.98,  981.93,  975.86,  969.76,  963.64]

\>iterate({{"saldo",0.005,10}},2000,n=6)


    [2000,  1998,  1995.99,  1993.97,  1991.95,  1989.92,  1987.88]

\>iterate({{"saldo",0.005,10}},2500,n=6)


    [2500,  2500,  2500,  2500,  2500,  2500,  2500]

Tabungan senilai 2,5 juta akan aman dan tidak akan berubah nilai (jika
tidak ada penarikan), sedangkan jika tabungan awal kurang dari 2,5
juta, lama kelamaan akan berkurang meskipun tidak pernah dilakukan
penarikan uang tabungan.


\>iterate({{"saldo",0.005,10}},3000,n=6)


    [3000,  3002,  3004.01,  3006.03,  3008.05,  3010.08,  3012.12]

Tabungan yang lebih dari 2,5 juta baru akan bertambah jika tidak ada
penarikan.


Untuk barisan yang lebih kompleks dapat digunakan fungsi "sequence()".
Fungsi ini menghitung nilai-nilai x[n] dari semua nilai sebelumnya,
x[1],...,x[n-1] yang diketahui.


Berikut adalah contoh barisan Fibonacci.


$$x_n = x_{n-1}+x_{n-2}, \quad x_1=1, \quad x_2 =1$$\>sequence("x[n-1]+x[n-2]",[1,1],15)


    [1,  1,  2,  3,  5,  8,  13,  21,  34,  55,  89,  144,  233,  377,  610]

Barisan Fibonacci memiliki banyak sifat menarik, salah satunya adalah
akar pangkat ke-n suku ke-n akan konvergen ke pecahan emas:


\>$'(1+sqrt(5))/2=float((1+sqrt(5))/2)


$$\frac{\sqrt{5}+1}{2}=1.618033988749895$$\>plot2d(sequence("x[n-1]+x[n-2]",[1,1],250)^(1/(1:250))):


![images/Aplikom5_fixed-392.png](images/Aplikom5_fixed-392.png)

Barisan yang sama juga dapat dihasilkan dengan menggunakan loop.


\>x=ones(500); for k=3 to 500; x[k]=x[k-1]+x[k-2]; end;


Rekursi dapat dilakukan dengan menggunakan rumus yang tergantung pada
semua elemen sebelumnya. Pada contoh berikut, elemen ke-n merupakan
jumlah (n-1) elemen sebelumnya, dimulai dengan 1 (elemen ke-1). Jelas,
nilai elemen ke-n adalah 2^(n-2), untuk n=2, 4, 5, ....


\>sequence("sum(x)",1,10)


    [1,  1,  2,  4,  8,  16,  32,  64,  128,  256]

Selain menggunakan ekspresi dalam x dan n, kita juga dapat menggunakan
fungsi.


Pada contoh berikut, digunakan iterasi


$$x_n =A \cdot x_{n-1},$$dengan A suatu matriks 2x2, dan setiap x[n] merupakan matriks/vektor
2x1.


\>A=[1,1;1,2]; function suku(x,n) := A.x[,n-1]

\>sequence("suku",[1;1],6)


    Real 2 x 6 matrix
    
                1             2             5            13     ...
                1             3             8            21     ...

Hasil yang sama juga dapat diperoleh dengan menggunakan fungsi
perpangkatan matriks "matrixpower()". Cara ini lebih cepat, karena
hanya menggunakan perkalian matriks sebanyak log_2(n).


$$x_n=A.x_{n-1}=A^2.x_{n-2}=A^3.x_{n-3}= ... = A^{n-1}.x_1.$$\>sequence("matrixpower(A,n).[1;1]",1,6)


    Real 2 x 6 matrix
    
                1             5            13            34     ...
                1             8            21            55     ...

*** 6.4 Spiral Theodorus


Spiral Theodorus (spiral segitiga siku-siku) dapat digambar secara
rekursif. Rumus rekursifnya adalah:


$$x_n = \left( 1 + \frac{i}{\sqrt{n-1}} \right) \, x_{n-1}, \quad x_1=1,$$yang menghasilkan barisan bilangan kompleks.


\>function g(n) := 1+I/sqrt(n)


Rekursinya dapat dijalankan sebanyak 17 untuk menghasilkan barisan 17
bilangan kompleks, kemudian digambar bilangan-bilangan kompleksnya.


\>x=sequence("g(n-1)\*x[n-1]",1,17); plot2d(x,r=3.5); textbox(latex("Spiral\\ Theodorus"),0.4):


![images/Aplikom5_fixed-396.png](images/Aplikom5_fixed-396.png)

Selanjutnya dihubungan titik 0 dengan titik-titik kompleks tersebut
menggunakan loop.


\>for i=1:cols(x); plot2d([0,x[i]],\>add); end:


![images/Aplikom5_fixed-397.png](images/Aplikom5_fixed-397.png)

Spiral tersebut juga dapat didefinisikan menggunakan fungsi rekursif,
yang tidak memmerlukan indeks dan bilangan kompleks. Dalam hal ini
diigunakan vektor kolom pada bidang.


\>function gstep (v) ...


    w=[-v[2];v[1]];
    return v+w/norm(w);
    endfunction
</pre>
Jika dilakukan iterasi 16 kali dimulai dari [1;0] akan didapatkan
matriks yang memuat vektor-vektor dari setiap iterasi.


\>x=iterate("gstep",[1;0],16); plot2d(x[1],x[2],r=3.5,\>points):


![images/Aplikom5_fixed-398.png](images/Aplikom5_fixed-398.png)

*** 6.5 Kekonvergenan


Terkadang kita ingin melakukan iterasi sampai konvergen. Apabila
iterasinya tidak konvergen setelah ditunggu lama, Anda dapat
menghentikannya dengan menekan tombol [ESC].


\>iterate("cos(x)",1) // iterasi x(n+1)=cos(x(n)), dengan x(0)=1.


    0.739085133216

Iterasi tersebut konvergen ke penyelesaian persamaan


$$x = \cos(x).$$Iterasi ini juga dapat dilakukan pada interval, hasilnya adalah
barisan interval yang memuat akar tersebut.


\>hasil := iterate("cos(x)",~1,2~) //iterasi x(n+1)=cos(x(n)), dengan interval awal (1, 2)


    ~0.739085133211,0.7390851332133~

Jika interval hasil tersebut sedikit diperlebar, akan terlihat bahwa
interval tersebut memuat akar persamaan x=cos(x).


\>h=expand(hasil,100), cos(h) << h


    ~0.73908513309,0.73908513333~
    1

Iterasi juga dapat digunakan pada fungsi yang didefinisikan.


\>function f(x) := (x+2/x)/2


Iterasi x(n+1)=f(x(n)) akan konvergen ke akar kuadrat 2.


\>iterate("f",2), sqrt(2)


    1.41421356237
    1.41421356237

Jika pada perintah iterate diberikan tambahan parameter n, maka hasil
iterasinya akan ditampilkan mulai dari iterasi pertama sampai ke-n.


\>iterate("f",2,5)


    [2,  1.5,  1.41667,  1.41422,  1.41421,  1.41421]

Untuk iterasi ini tidak dapat dilakukan terhadap interval.


\>niterate("f",~1,2~,5)


    [ ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~ ]

Perhatikan, hasil iterasinya sama dengan interval awal. Alasannya
adalah perhitungan dengan interval bersifat terlalu longgar. Untuk
meingkatkan perhitungan pada ekspresi dapat digunakan pembagian
intervalnya, menggunakan fungsi ieval().


\>function s(x) := ieval("(x+2/x)/2",x,10)


Selanjutnya dapat dilakukan iterasi hingga diperoleh hasil optimal,
dan intervalnya tidak semakin mengecil. Hasilnya berupa interval yang
memuat akar persamaan:


$$x = \frac{1}{2} \left( x + \frac{2}{x} \right).$$Satu-satunya solusi adalah


$$x = \sqrt2.$$\>iterate("s",~1,2~)


    ~1.41421356236,1.41421356239~

Fungsi "iterate()" juga dapat bekerja pada vektor. Berikut adalah
contoh fungsi vektor, yang menghasilkan rata-rata aritmetika dan
rata-rata geometri.


$$(a_{n+1},b_{n+1}) = \left( \frac{a_n+b_n}{2}, \sqrt{a_nb_n} \right)$$Iterasi ke-n disimpan pada vektor kolom x[n].


\>function g(x) := [(x[1]+x[2])/2;sqrt(x[1]\*x[2])]


Iterasi dengan menggunakan fungsi tersebut akan konvergen ke rata-rata
aritmetika dan geometri dari nilai-nilai awal.


\>iterate("g",[1;5])


          2.60401 
          2.60401 

Hasil tersebut konvergen agak cepat, seperti kita cek sebagai berikut.


\>iterate("g",[1;5],4)


                1             3       2.61803       2.60403       2.60401 
                5       2.23607       2.59002       2.60399       2.60401 

Iterasi pada interval dapat dilakukan dan stabil, namun tidak
menunjukkan bahwa limitnya pada batas-batas yang dihitung.


\>iterate("g",[~1~;~5~],4)


    Interval 2 x 5 matrix
    
    ~0.999999999999999778,1.00000000000000022~     ...
    ~4.99999999999999911,5.00000000000000089~     ...

Iterasi berikut konvergen sangat lambat.


$$x_{n+1} = \sqrt{x_n}.$$\>iterate("sqrt(x)",2,10)


    [2,  1.41421,  1.18921,  1.09051,  1.04427,  1.0219,  1.01089,
    1.00543,  1.00271,  1.00135,  1.00068]

Kekonvergenan iterasi tersebut dapat dipercepatdengan percepatan
Steffenson:


\>steffenson("sqrt(x)",2,10)


    [1.04888,  1.00028,  1,  1]

*** 6.6 Iterasi menggunakan Loop yang ditulis Langsung


Berikut adalah beberapa contoh penggunaan loop untuk melakukan iterasi
yang ditulis langsung pada baris perintah.


\>x=2; repeat x=(x+2/x)/2; until x^2~=2; end; x,


    1.41421356237

Penggabungan matriks menggunakan tanda "|" dapat digunakan untuk
menyimpan semua hasil iterasi.


\>v=[1]; for i=2 to 8; v=v|(v[i-1]\*i); end; v,


    [1,  2,  6,  24,  120,  720,  5040,  40320]

hasil iterasi juga dapat disimpan pada vektor yang sudah ada.


\>v=ones(1,100); for i=2 to cols(v); v[i]=v[i-1]\*i; end; ...  
\>   plot2d(v,logplot=1); textbox(latex(&log(n)),x=0.5):


![images/Aplikom5_fixed-404.png](images/Aplikom5_fixed-404.png)

\>A =[0.5,0.2;0.7,0.1]; b=[2;2]; ...  
\>   x=[1;1]; repeat xnew=A.x-b; until all(xnew~=x); x=xnew; end; ...  
\>   x,


         -7.09677 
         -7.74194 

*** 6.7 Iterasi di dalam Fungsi


Fungsi atau program juga dapat menggunakan iterasi dan dapat digunakan
untuk melakukan iterasi. Berikut adalah beberapa contoh iterasi di
dalam fungsi.


Contoh berikut adalah suatu fungsi untuk menghitung berapa lama suatu
iterasi konvergen. Nilai fungsi tersebut adalah hasil akhir iterasi
dan banyak iterasi sampai konvergen.


\>function map hiter(f$,x0) ...


    x=x0;
    maxiter=0;
    repeat
      xnew=f$(x);
      maxiter=maxiter+1;
      until xnew~=x;
      x=xnew;
    end;
    return maxiter;
    endfunction
</pre>
Misalnya, berikut adalah iterasi untuk mendapatkan hampiran akar
kuadrat 2, cukup cepat, konvergen pada iterasi ke-5, jika dimulai dari
hampiran awal 2.


\>hiter("(x+2/x)/2",2)


    5

Karena fungsinya didefinisikan menggunakan "map". maka nilai awalnya
dapat berupa vektor.


\>x=1.5:0.1:10; hasil=hiter("(x+2/x)/2",x); ...  
\>     plot2d(x,hasil):


![images/Aplikom5_fixed-405.png](images/Aplikom5_fixed-405.png)

Dari gambar di atas terlihat bahwa kekonvergenan iterasinya semakin
lambat, untuk nilai awal semakin besar, namun penambahnnya tidak
kontinu. Kita dapat menemukan kapan maksimum iterasinya bertambah.


\>hasil[1:10]


    [4,  5,  5,  5,  5,  5,  6,  6,  6,  6]

\>x[nonzeros(differences(hasil))]


    [1.5,  2,  3.4,  6.6]

maksimum iterasi sampai konvergen meningkat pada saat nilai awalnya
1.5, 2, 3.4, dan 6.6.


Contoh berikutnya adalah metode Newton pada polinomial kompleks
berderajat 3.


\>p &= x^3-1; newton &= x-p/diff(p,x); $newton


$$x-\frac{x^3-1}{3\,x^2}$$Selanjutnya didefinisikan fungsi untuk melakukan iterasi (aslinya 10
kali).


\>function iterasi(f$,x,n=10) ...


    loop 1 to n; x=f$(x); end;
    return x;
    endfunction
</pre>
Kita mulai dengan menentukan titik-titik grid pada bidang kompleksnya.


\>r=1.5; x=linspace(-r,r,501); Z=x+I\*x'; W=iterasi(newton,Z);


Berikut adalah akar-akar polinomial di atas.


\>z=&solve(p)()


    [ -0.5+0.866025i,  -0.5-0.866025i,  1+0i  ]

Untuk menggambar hasil iterasinya, dihitung jarak dari hasil iterasi
ke-10 ke masing-masing akar, kemudian digunakan untuk menghitung warna
yang akan digambar, yang menunjukkan limit untuk masing-masing nilai
awal.


Fungsi plotrgb() menggunakan jendela gambar terkini untuk menggambar
warna RGB sebagai matriks.


\>C=rgb(min(abs(W-z[1]),1),min(abs(W-z[2]),1),min(abs(W-z[3]),1)); ...  
\>     plot2d(none,-r,r,-r,r); plotrgb(C):


![images/Aplikom5_fixed-407.png](images/Aplikom5_fixed-407.png)

*** 6.8 Iterasi Simbolik


Seperti sudah dibahas sebelumnya, untuk menghasilkan barisan ekspresi
simbolik dengan Maxima dapat digunakan fungsi makelist().


\>&powerdisp:true // untuk menampilkan deret pangkat mulai dari suku berpangkat terkecil


    
                                     true
    

\>deret &= makelist(taylor(exp(x),x,0,k),k,1,3); $deret // barisan deret Taylor untuk e^x


$$\left[ 1+x , 1+x+\frac{x^2}{2} , 1+x+\frac{x^2}{2}+\frac{x^3}{6}
  \right] $$Untuk mengubah barisan deret tersebut menjadi vektor string di EMT
digunakan fungsi mxm2str(). Selanjutnya, vektor string/ekspresi
hasilnya dapat digambar seperti menggambar vektor eskpresi pada EMT.


\>plot2d("exp(x)",0,3); // plot fungsi aslinya, e^x

\>plot2d(mxm2str("deret"),\>add,color=4:6): // plot ketiga deret taylor hampiran fungsi tersebut


![images/Aplikom5_fixed-409.png](images/Aplikom5_fixed-409.png)

Selain cara di atas dapat juga dengan cara menggunakan indeks pada
vektor/list yang dihasilkan.


\>$deret[3]


$$1+x+\frac{x^2}{2}+\frac{x^3}{6}$$\>plot2d(["exp(x)",&deret[1],&deret[2],&deret[3]],0,3,color=1:4):


![images/Aplikom5_fixed-411.png](images/Aplikom5_fixed-411.png)

\>$sum(sin(k\*x)/k,k,1,5)


$$\sin x+\frac{\sin \left(2\,x\right)}{2}+\frac{\sin \left(3\,x
 \right)}{3}+\frac{\sin \left(4\,x\right)}{4}+\frac{\sin \left(5\,x
 \right)}{5}$$Berikut adalah cara menggambar kurva


$$y=\sin(x) + \dfrac{\sin 3x}{3} + \dfrac{\sin 5x}{5} + \ldots.$$\>plot2d(&sum(sin((2\*k+1)\*x)/(2\*k+1),k,0,20),0,2pi):


![images/Aplikom5_fixed-414.png](images/Aplikom5_fixed-414.png)

Hal serupa juga dapat dilakukan dengan menggunakan matriks, misalkan
kita akan menggambar kurva


$$y = \sum_{k=1}^{100} \dfrac{\sin(kx)}{k},\quad 0\le x\le 2\pi.$$\>x=linspace(0,2pi,1000); k=1:100; y=sum(sin(k\*x')/k)'; plot2d(x,y):


![images/Aplikom5_fixed-416.png](images/Aplikom5_fixed-416.png)

*** 6.9 Tabel Fungsi


Terdapat cara menarik untuk menghasilkan barisan dengan ekspresi
Maxima. Perintah mxmtable() berguna untuk menampilkan dan menggambar
barisan dan menghasilkan barisan sebagai vektor kolom.


Sebagai contoh berikut adalah barisan turunan ke-n x^x di x=1.


\>mxmtable("diffat(x^x,x=1,n)","n",1,8,frac=1);


            1 
            2 
            3 
            8 
           10 
           54 
          -42 
          944 

![images/Aplikom5_fixed-417.png](images/Aplikom5_fixed-417.png)

\>$'sum(k, k, 1, n) = factor(ev(sum(k, k, 1, n),simpsum=true)) // simpsum:menghitung deret secara simbolik


$$\sum_{k=1}^{n}{k}=\frac{n\,\left(1+n\right)}{2}$$\>$'sum(1/(3^k+k), k, 0, inf) = factor(ev(sum(1/(3^k+k), k, 0, inf),simpsum=true))


$$\sum_{k=0}^{\infty }{\frac{1}{k+3^{k}}}=\sum_{k=0}^{\infty }{\frac{
 1}{k+3^{k}}}$$Di sini masih gagal, hasilnya tidak dihitung.


\>$'sum(1/x^2, x, 1, inf)= ev(sum(1/x^2, x, 1, inf),simpsum=true) // ev: menghitung nilai ekspresi


$$\sum_{x=1}^{\infty }{\frac{1}{x^2}}=\frac{\pi^2}{6}$$\>$'sum((-1)^(k-1)/k, k, 1, inf) = factor(ev(sum((-1)^(x-1)/x, x, 1, inf),simpsum=true))


$$\sum_{k=1}^{\infty }{\frac{\left(-1\right)^{-1+k}}{k}}=-\sum_{x=1
 }^{\infty }{\frac{\left(-1\right)^{x}}{x}}$$Di sini masih gagal, hasilnya tidak dihitung.


\>$'sum((-1)^k/(2\*k-1), k, 1, inf) = factor(ev(sum((-1)^k/(2\*k-1), k, 1, inf),simpsum=true))


$$\sum_{k=1}^{\infty }{\frac{\left(-1\right)^{k}}{-1+2\,k}}=\sum_{k=1
 }^{\infty }{\frac{\left(-1\right)^{k}}{-1+2\,k}}$$\>$ev(sum(1/n!, n, 0, inf),simpsum=true)


$$\sum_{n=0}^{\infty }{\frac{1}{n!}}$$Di sini masih gagal, hasilnya tidak dihitung, harusnya hasilnya e.
Sebagai gantinya, jumlah sebagian deret tersebut dapat dihitung, dan
hasilnya mendekati e:


\>&float(sum(1/n!,n,0,20)), E


    
                              2.718281828459045
    
    2.71828182846

\>&assume(abs(x)<1); $'sum(a\*x^k, k, 0, inf)=ev(sum(a\*x^k, k, 0, inf),simpsum=true), &forget(abs(x)<1);


$$a\,\sum_{k=0}^{\infty }{x^{k}}=\frac{a}{1-x}$$Deret geometri tak hingga, dengan asumsi rasional antara -1 dan 1.


\>$'sum(x^k/k!,k,0,inf)=ev(sum(x^k/k!,k,0,inf),simpsum=true)


$$\sum_{k=0}^{\infty }{\frac{x^{k}}{k!}}=\sum_{k=0}^{\infty }{\frac{x
 ^{k}}{k!}}$$\>$limit(sum(x^k/k!,k,0,n),n,inf)


$$\lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{x^{k}}{k!}}}$$\>function d(n) &= sum(1/(k^2-k),k,2,n); $'d(n)=d(n)


$$d\left(n\right)=\sum_{k=2}^{n}{\frac{1}{-k+k^2}}$$\>$d(10)=ev(d(10),simpsum=true)


$$\sum_{k=2}^{10}{\frac{1}{-k+k^2}}=\frac{9}{10}$$\>$d(100)=ev(d(100),simpsum=true)


$$\sum_{k=2}^{100}{\frac{1}{-k+k^2}}=\frac{99}{100}$$*** 6.10 Deret Taylor


Deret Taylor suatu fungsi f yang diferensiabel sampai tak hingga di
sekitar x=a adalah:


$$f(x) = \sum_{k=0}^\infty \frac{(x-a)^k f^{(k)}(a)}{k!}.$$\>$'e^x =taylor(exp(x),x,0,10) // deret Taylor e^x di sekitar x=0, sampai suku ke-11


$$e^{x}=1+x+\frac{x^2}{2}+\frac{x^3}{6}+\frac{x^4}{24}+\frac{x^5}{120
 }+\frac{x^6}{720}+\frac{x^7}{5040}+\frac{x^8}{40320}+\frac{x^9}{
 362880}+\frac{x^{10}}{3628800}$$\>$'log(x)=taylor(log(x),x,1,10)// deret log(x) di sekitar x=1


$$\log x=-1-\frac{\left(-1+x\right)^2}{2}+\frac{\left(-1+x\right)^3}{
 3}-\frac{\left(-1+x\right)^4}{4}+\frac{\left(-1+x\right)^5}{5}-
 \frac{\left(-1+x\right)^6}{6}+\frac{\left(-1+x\right)^7}{7}-\frac{
 \left(-1+x\right)^8}{8}+\frac{\left(-1+x\right)^9}{9}-\frac{\left(-1
 +x\right)^{10}}{10}+x$$*** 6.11 Latihan Barisan dan Deret


Soal-soal berikut bertipe sama dengan soal pada buku Kalkulus. Setiap
soal ditulis dalam LaTeX, diselesaikan dengan EMT, dan hasilnya
dijelaskan.


Soal 1 (limit barisan):


$$a_n=\frac{3n^2+1}{n^2+2n},\qquad b_n=\left(1+\frac2n\right)^n,\qquad c_n=n^{1/n},\qquad d_n=\frac{\sin n}{n}$$\>$showev('limit((3\*n^2+1)/(n^2+2\*n),n,inf))


$$\lim_{n\rightarrow \infty }{\frac{1+3\,n^2}{2\,n+n^2}}=3$$\>$showev('limit((1+2/n)^n,n,inf))


$$\lim_{n\rightarrow \infty }{\left(1+\frac{2}{n}\right)^{n}}=e^2$$\>$showev('limit(n^(1/n),n,inf))


$$\lim_{n\rightarrow \infty }{n^{\frac{1}{n}}}=1$$\>$showev('limit(sin(n)/n,n,inf))


$$\lim_{n\rightarrow \infty }{\frac{\sin n}{n}}=0$$$$\lim a_n=3,\qquad \lim b_n=e^2,\qquad \lim c_n=1,\qquad \lim d_n=0$$\>n=[10,100,1000,10000]; (3\*n^2+1)/(n^2+2\*n)


    [2.50833,  2.94127,  2.99401,  2.9994]

\>(1+2/n)^n


    [6.19174,  7.24465,  7.37431,  7.38758]

\>exp(2)


    7.38905609893

\>n^(1/n)


    [1.25893,  1.04713,  1.00693,  1.00092]

\>sin(n)/n


    [-0.0544021,  -0.00506366,  0.00082688,  -3.05614e-05]

Penjelasan: nilai-nilai suku barisan untuk n yang semakin besar
mendekati nilai limit hasil Maxima: a_n menuju 3 (pangkat tertinggi
pembilang dan penyebut sama), b_n menuju e^2=7.389 (bentuk limit
(1+k/n)^n = e^k), c_n menuju 1, dan d_n menuju 0 karena |sin n|&lt;=1
dibagi n yang membesar.


Soal 2 (deret geometri dan jumlahnya):


$$\sum_{k=0}^{\infty}\left(\frac12\right)^k,\qquad \sum_{k=0}^{\infty}\left(\frac13\right)^k$$\>$'sum((1/2)^k,k,0,inf)=ev(sum((1/2)^k,k,0,inf),simpsum=true)


$$\sum_{k=0}^{\infty }{\frac{1}{2^{k}}}=2$$\>$'sum((1/3)^k,k,0,inf)=ev(sum((1/3)^k,k,0,inf),simpsum=true)


$$\sum_{k=0}^{\infty }{\frac{1}{3^{k}}}=\frac{3}{2}$$$$\sum_{k=0}^{\infty}\left(\frac12\right)^k=2,\qquad \sum_{k=0}^{\infty}\left(\frac13\right)^k=\frac32$$\>k=0:60; sum(0.5^k)


    2

\>sum((1/3)^k)


    1.5

Penjelasan: dengan rumus a/(1-r), jumlahnya adalah 1/(1-1/2)=2 dan
1/(1-1/3)=3/2. Jumlah 61 suku pertama secara numerik sudah sama dengan
nilai tersebut (dalam ketelitian EMT).


Soal 3 (deret teleskopik):


$$\sum_{k=1}^{n}\frac{1}{k(k+1)}=\sum_{k=1}^{n}\left(\frac1k-\frac1{k+1}\right)=1-\frac{1}{n+1}=\frac{n}{n+1}$$\>k=1:100; sum(1/(k\*(k+1))), 100/101


    0.990099009901
    0.990099009901

\>plot2d(cumsum(1/(k\*(k+1)))):


![images/Aplikom5_fixed-444.png](images/Aplikom5_fixed-444.png)

Penjelasan: jumlah parsial ke-100 sama dengan 100/101, sesuai rumus.
Karena n/(n+1) menuju 1, jumlah deretnya adalah 1. Grafik jumlah
parsial naik dan mendatar mendekati 1.


Soal 4 (deret harmonik, deret-p, dan deret selang-seling):


$$\sum_{k=1}^{\infty}\frac1k,\qquad \sum_{k=1}^{\infty}\frac{1}{k^2},\qquad \sum_{k=1}^{\infty}\frac{(-1)^{k-1}}{k}$$\>k=1:1000; sum(1/k), sum(1/k^2), pi^2/6, sum((-1)^(k-1)/k), log(2)


    7.48547086055
    1.64393456668
    1.64493406685
    0.69264743056
    0.69314718056

\>plot2d(cumsum(1/k)):


![images/Aplikom5_fixed-446.png](images/Aplikom5_fixed-446.png)

Penjelasan: jumlah 1000 suku pertama deret harmonik adalah 7.485, dan
terus bertambah tanpa batas (sekitar ln n + 0.5772), sehingga deret
divergen. Deret 1/k^2 (p=2&gt;1) konvergen ke pi^2/6=1.6449, dan jumlah
1000 suku sudah mendekatinya. Deret selang-seling (-1)^(k-1)/k
konvergen ke ln 2 = 0.6931 (uji Leibniz).


Soal 5 (uji rasio):


$$\sum_{k=0}^{\infty}\frac{2^k}{k!},\qquad \lim_{k\to\infty}\frac{a_{k+1}}{a_k}=\lim_{k\to\infty}\frac{2}{k+1}$$\>$showev('limit(2/(k+1),k,inf))


$$2\,\left(\lim_{k\rightarrow \infty }{\frac{1}{1+k}}\right)=0$$\>&float(sum(2^k/k!,k,0,20))


    
                              7.389056098930605
    

$$\lim_{k\to\infty}\frac{2}{k+1}=0<1,\qquad \sum_{k=0}^{\infty}\frac{2^k}{k!}=e^2\approx 7.389$$Penjelasan: limit rasio suku berurutan adalah 0, yang kurang dari 1,
sehingga deret konvergen menurut uji rasio. Jumlahnya adalah e^2=7.389
(deret Taylor e^x di x=2); penjumlahan 21 suku pertama pada Maxima
sudah memberikan nilai tersebut.


Soal 6 (deret Taylor dan hampiran fungsi):


$$\sin x=x-\frac{x^3}{3!}+\frac{x^5}{5!}-\frac{x^7}{7!}+\cdots$$\>$'sin(x)=taylor(sin(x),x,0,7)


$$\sin x=x-\frac{x^3}{6}+\frac{x^5}{120}-\frac{x^7}{5040}$$\>tsin &= makelist(taylor(sin(x),x,0,2\*k+1),k,0,3); $tsin


$$\left[ x , x-\frac{x^3}{6} , x-\frac{x^3}{6}+\frac{x^5}{120} , x-
 \frac{x^3}{6}+\frac{x^5}{120}-\frac{x^7}{5040} \right] $$\>plot2d("sin(x)",-2\*pi,2\*pi,-2,2); plot2d(mxm2str("tsin"),\>add,color=4:7):


![images/Aplikom5_fixed-453.png](images/Aplikom5_fixed-453.png)

\>x=1; x-x^3/6+x^5/120-x^7/5040, sin(1)


    0.841468253968
    0.841470984808

Penjelasan: semakin banyak suku yang diambil, polinomial Taylor
semakin menghampiri sin x pada selang yang semakin lebar di sekitar 0;
di luar selang itu polinomial menyimpang tajam. Di x=1 hampiran dengan
4 suku (0.8414683) sudah sangat dekat dengan sin 1 = 0.8414710 (galat
sekitar 3e-6).


## 7. Fungsi Multivariabel

*** 7.1 Uraian Materi


Fungsi dua variabel f memadankan setiap pasangan (x,y) di suatu daerah
D pada bidang dengan satu bilangan z=f(x,y). Grafiknya adalah
permukaan di ruang tiga dimensi, dan kurva kontur (kurva tingkat)
f(x,y)=c adalah irisan permukaan dengan bidang mendatar z=c. Limit dan
kekontinuan didefinisikan serupa dengan fungsi satu variabel, tetapi
limitnya harus sama untuk semua lintasan menuju titik tersebut.


$$z=f(x,y),\qquad \text{Grafik}(f)=\{(x,y,f(x,y)):(x,y)\in D\}$$Turunan parsial terhadap x adalah turunan f terhadap x dengan y
dianggap konstan, dan sebaliknya. Gradien adalah vektor
turunan-turunan parsial yang menunjuk ke arah kenaikan tercepat dan
tegak lurus terhadap kurva kontur. Bidang singgung di (a,b) mendekati
permukaan di sekitar titik tersebut.


$$f_x=\frac{\partial f}{\partial x}=\lim_{h\to0}\frac{f(x+h,y)-f(x,y)}{h},\qquad \nabla f=(f_x,f_y),\qquad z=f(a,b)+f_x(a,b)(x-a)+f_y(a,b)(y-b)$$Titik kritis adalah titik di mana f_x=f_y=0. Dengan uji turunan kedua,
dihitung D = f_xx f_yy - (f_xy)^2: jika D&gt;0 dan f_xx&gt;0 titiknya
minimum lokal; jika D&gt;0 dan f_xx&lt;0 maksimum lokal; jika D&lt;0 titik
pelana; jika D=0 ujinya tidak menentukan.


$$D=f_{xx}f_{yy}-f_{xy}^2$$Integral lipat dua dari f pada daerah R adalah limit jumlah Riemann
dua dimensi, yang menyatakan volume di bawah permukaan z=f(x,y) di
atas R (jika f&gt;=0). Menurut teorema Fubini, integral lipat dua
dihitung sebagai integral berulang. Untuk daerah berbentuk lingkaran
dipakai koordinat kutub dengan dA = r dr dt.


$$\iint_R f\,dA=\int_a^b\!\int_c^d f(x,y)\,dy\,dx,\qquad \iint_R f\,dA=\iint f(r\cos\theta,r\sin\theta)\,r\,dr\,d\theta$$*** 7.2 Grafik Fungsi Dua Variabel


Soal: gambarlah grafik permukaan dan kurva kontur fungsi berikut.


$$f(x,y)=x^2+y^2,\qquad g(x,y)=x^3+y^3-3xy$$\>plot3d("x^2+y^2",r=2):


![images/Aplikom5_fixed-459.png](images/Aplikom5_fixed-459.png)

\>plot2d("x^2+y^2",r=2,level=[0.5,1,2,3,4],n=100):


![images/Aplikom5_fixed-460.png](images/Aplikom5_fixed-460.png)

\>plot3d("x^3+y^3-3\*x\*y",r=2):


![images/Aplikom5_fixed-461.png](images/Aplikom5_fixed-461.png)

\>z &= x^3+y^3-3\*x\*y; plot2d(z,r=2,level=[-2,-1,0,1,2,3],n=100):


![images/Aplikom5_fixed-462.png](images/Aplikom5_fixed-462.png)

Penjelasan: f berupa paraboloid (mangkuk) dengan titik terendah di
titik asal dan kurva kontur berupa lingkaran- lingkaran sepusat.
Permukaan g memiliki lembah di sekitar (1,1) dan pelana di (0,0);
kurva kontur bernilai 0 (daun Descartes) memotong dirinya sendiri di
titik asal, yang menandai titik pelana.


*** 7.3 Turunan Parsial


Soal: untuk g(x,y)=x^3+y^3-3xy, tentukan turunan parsial pertama dan
kedua, titik kritis, dan jenisnya.


$$g(x,y)=x^3+y^3-3xy$$\>function g(x,y) &= x^3+y^3-3\*x\*y


    
                                3            3
                               x  - 3 x y + y
    

\>gx &= diff(g(x,y),x); gy &= diff(g(x,y),y); &gx, &gy


    
                                     2
                                  3 x  - 3 y
    
    
                                            2
                                 - 3 x + 3 y
    

\>gxx &= diff(g(x,y),x,2); gyy &= diff(g(x,y),y,2); gxy &= diff(diff(g(x,y),x),y); &gxx, &gyy, &gxy


    
                                     6 x
    
    
                                     6 y
    
    
                                     - 3
    

$$g_x=3x^2-3y,\quad g_y=3y^2-3x,\quad g_{xx}=6x,\quad g_{yy}=6y,\quad g_{xy}=-3$$\>&solve([gx=0,gy=0],[x,y])


    
                  - 1 - sqrt(3) I      - 1 + sqrt(3) I
            [[x = ---------------, y = ---------------], 
                         2                    2
         - 1 + sqrt(3) I      - 1 - sqrt(3) I
    [x = ---------------, y = ---------------], [x = 1, y = 1], 
                2                    2
    [x = 0, y = 0]]
    

$$3x^2-3y=0,\ 3y^2-3x=0\ \Rightarrow\ y=x^2,\ x^4=x\ \Rightarrow\ (x,y)=(0,0)\ \text{atau}\ (1,1)$$\>Dis &= gxx\*gyy-gxy^2; Dis(x=0,y=0), Dis(x=1,y=1), gxx(x=1), g(1,1)


    -9
    27
    6
    -1

Penjelasan: Maxima juga memberikan dua solusi kompleks (akar pangkat
tiga satuan) yang tidak dipakai; hanya (0,0) dan (1,1) yang real. Di
(0,0), D=-9&lt;0, jadi titik pelana. Di (1,1), D=27&gt;0 dan g_xx=6&gt;0, jadi
minimum lokal dengan nilai g(1,1)=-1. Ini cocok dengan gambar
permukaan pada bagian 7.2.


Bidang singgung dan gradien untuk f(x,y)=x^2+y^2 di titik (1,1):


$$\nabla f(1,1)=(2,2),\qquad z=2+2(x-1)+2(y-1)=2x+2y-2$$\>function f(x,y) &= x^2+y^2


    
                                    2    2
                                   x  + y
    

\>fx1 &= diff(f(x,y),x); fy1 &= diff(f(x,y),y); fx1(x=1,y=1), fy1(x=1,y=1), f(1,1)


    2
    2
    2

Penjelasan: gradien (2,2) di (1,1) menunjuk ke arah kenaikan tercepat
(menjauhi titik asal). Bidang singgungnya adalah z=2x+2y-2, yang
menyinggung paraboloid di (1,1,2).


Contoh limit fungsi dua variabel yang tidak ada:


$$\lim_{(x,y)\to(0,0)}\frac{xy}{x^2+y^2}$$\>function h(x,y) := x\*y/(x^2+y^2)

\>h(0.001,0.001), h(0.001,0)


    0.5
    0

Penjelasan: sepanjang garis y=x nilainya selalu 1/2, sedangkan
sepanjang sumbu x nilainya 0. Karena nilai limit bergantung pada
lintasan, limit tersebut tidak ada.


*** 7.4 Integral Lipat Dua


Soal 1: hitung integral lipat dua pada persegi panjang [0,1] x [0,2].


$$\int_0^1\!\!\int_0^2 (xy+x^2)\,dy\,dx$$\>&integrate(integrate(x\*y+x^2,y,0,2),x,0,1)


    
                                      5
                                      -
                                      3
    

$$\int_0^2(xy+x^2)\,dy=2x+2x^2,\qquad \int_0^1(2x+2x^2)\,dx=1+\frac23=\frac53$$Penjelasan: integral dalam dihitung terlebih dahulu terhadap y (x
dianggap konstan), kemudian hasilnya diintegralkan terhadap x. Hasil
Maxima adalah 5/3 = 1.6667.


Soal 2: daerah bukan persegi panjang, yaitu 0&lt;=y&lt;=x, 0&lt;=x&lt;=1. Hasilnya
harus sama jika urutan integrasi ditukar (0&lt;=y&lt;=1, y&lt;=x&lt;=1).


$$\int_0^1\!\!\int_0^x (x^2+y^2)\,dy\,dx=\int_0^1\!\!\int_y^1 (x^2+y^2)\,dx\,dy$$\>&integrate(integrate(x^2+y^2,y,0,x),x,0,1)


    
                                      1
                                      -
                                      3
    

\>&integrate(integrate(x^2+y^2,x,y,1),y,0,1)


    
                                      1
                                      -
                                      3
    

$$\text{keduanya sama dengan }\frac13$$Penjelasan: kedua urutan integrasi memberikan 1/3, sesuai teorema
Fubini. Daerahnya adalah segitiga dengan titik sudut (0,0), (1,0), dan
(1,1).


Soal 3: integral lipat dua pada daerah yang dibatasi dua kurva, y=x^2
dan y=x:


$$\int_0^1\!\!\int_{x^2}^{x} xy\,dy\,dx=\frac{1}{24}$$\>&integrate(integrate(x\*y,y,x^2,x),x,0,1)


    
                                      1
                                      --
                                      24
    

\>1/24


    0.0416666666667

Penjelasan: titik potong kedua kurva adalah x=0 dan x=1, dan pada
selang itu y=x berada di atas y=x^2. Integral dalamnya (x(x^2-x^4)/2)
diintegralkan terhadap x dari 0 sampai 1 dan hasilnya 1/24.


*** 7.5 Aplikasi


Aplikasi 1 (volume): tentukan volume di bawah permukaan z=4-x^2-y^2
dan di atas persegi [0,1] x [0,1].


$$V=\int_0^1\!\!\int_0^1(4-x^2-y^2)\,dy\,dx=4-\frac13-\frac13=\frac{10}{3}$$\>&integrate(integrate(4-x^2-y^2,y,0,1),x,0,1)


    
                                      10
                                      --
                                      3
    

\>10/3


    3.33333333333

Aplikasi 2 (koordinat kutub): volume benda di bawah paraboloid
z=4-x^2-y^2 dan di atas bidang xy (daerah x^2+y^2&lt;=4).


$$V=\int_0^{2\pi}\!\!\int_0^2(4-r^2)\,r\,dr\,d\theta=2\pi\cdot4=8\pi$$\>&integrate(integrate((4-r^2)\*r,r,0,2),t,0,2\*pi)


    
                                     8 pi
    

\>8\*pi


    25.1327412287

\>plot3d("4-x^2-y^2",r=2):


![images/Aplikom5_fixed-475.png](images/Aplikom5_fixed-475.png)

Penjelasan: pada koordinat kutub, dA = r dr dt dan daerahnya menjadi
persegi panjang 0&lt;=r&lt;=2, 0&lt;=t&lt;=2 pi. Volumenya 8 pi = 25.13. Dengan
koordinat Kartesius perhitungannya jauh lebih rumit.


Aplikasi 3 (massa lamina): lamina berbentuk persegi satuan dengan
kepadatan massa (x+y) satuan massa per satuan luas.


$$M=\int_0^1\!\!\int_0^1(x+y)\,dy\,dx=1$$\>&integrate(integrate(x+y,y,0,1),x,0,1)


    
                                      1
    

Penjelasan: massa lamina adalah integral lipat dua dari fungsi
kepadatan pada daerah lamina, hasilnya 1 satuan massa.


*** 7.6 Latihan Fungsi Multivariabel


Latihan 1: tentukan titik ekstrem fungsi


$$f(x,y)=x^2+xy+y^2-3x-6y$$\>function f(x,y) &= x^2+x\*y+y^2-3\*x-6\*y


    
                                  2                2
                         - 3 x + x  - 6 y + x y + y
    

\>&solve([diff(f(x,y),x)=0,diff(f(x,y),y)=0],[x,y])


    
                               [[x = 0, y = 3]]
    

\>f(0,3)


    -9

$$f_x=2x+y-3=0,\ f_y=x+2y-6=0\Rightarrow(x,y)=(0,3),\quad D=2\cdot2-1^2=3>0,\ f_{xx}=2>0\Rightarrow\text{minimum, } f(0,3)=-9$$Penjelasan: sistem persamaan linear dari turunan-turunan parsial
memberikan satu titik kritis (0,3). Karena D=3&gt;0 dan f_xx=2&gt;0, titik
tersebut adalah minimum lokal (sekaligus minimum global karena f
berbentuk mangkuk) dengan nilai -9.


Latihan 2: volume belahan bola jari-jari 1, yaitu volume di bawah z =
sqrt(1-x^2-y^2) di atas cakram satuan:


$$V=\iint_{x^2+y^2\le1}\sqrt{1-x^2-y^2}\,dA=\int_0^{2\pi}\!\!\int_0^1\sqrt{1-r^2}\,r\,dr\,d\theta=\frac{2\pi}{3}$$\>&integrate(integrate(sqrt(1-r^2)\*r,r,0,1),t,0,2\*pi)


    
                                     2 pi
                                     ----
                                      3
    

\>2\*pi/3


    2.09439510239

\>plot3d("sqrt(max(1-x^2-y^2,0))",r=1):


![images/Aplikom5_fixed-480.png](images/Aplikom5_fixed-480.png)

Penjelasan: volume belahan bola berjari-jari R adalah (2/3) pi R^3,
untuk R=1 sama dengan 2 pi/3 = 2.0944, sesuai hasil integral lipat dua
dalam koordinat kutub.


Latihan 3: carilah fungsi dua variabel lain dari buku Kalkulus,
gambarlah grafik dan kurva kontur, tentukan titik kritis dan jenisnya,
serta hitung integral lipat dua pada suatu daerah.


Penyelesaian. Dipilih fungsi


$$f(x,y)=x^3-12x+y^2$$\>function f(x,y) &= x^3-12\*x+y^2


    
                                         3    2
                               - 12 x + x  + y
    

\>plot3d("x^3-12\*x+y^2",r=4):


![images/Aplikom5_fixed-482.png](images/Aplikom5_fixed-482.png)

\>plot2d("x^3-12\*x+y^2",r=4,level=[-16,-8,0,8,16,24,32],n=100):


![images/Aplikom5_fixed-483.png](images/Aplikom5_fixed-483.png)

Titik kritis diperoleh dari f_x=0 dan f_y=0:


\>&solve([diff(f(x,y),x)=0,diff(f(x,y),y)=0],[x,y])


    
                      [[x = - 2, y = 0], [x = 2, y = 0]]
    

Jenis titik kritis ditentukan dengan uji turunan kedua D=f_xx
f_yy-(f_xy)^2:


\>fxx &= diff(f(x,y),x,2); fyy &= diff(f(x,y),y,2); fxy &= diff(diff(f(x,y),x),y); Dd &= fxx\*fyy-fxy^2;

\>Dd(x=2,y=0), Dd(x=-2,y=0), fxx(x=2,y=0), f(2,0), f(-2,0)


    24
    -24
    12
    -16
    16

$$f_x=3x^2-12=0,\ f_y=2y=0\Rightarrow (x,y)=(2,0)\ \text{atau}\ (-2,0),\qquad D=12x$$Penjelasan: di (2,0) nilai D=24&gt;0 dan f_xx=12&gt;0, sehingga titik
tersebut adalah minimum lokal dengan nilai f(2,0)=-16. Di (-2,0) nilai
D=-24&lt;0, sehingga titik tersebut adalah titik pelana dengan nilai
f(-2,0)=16. Hal ini terlihat pada grafik permukaan dan pada kurva
kontur.


Integral lipat dua pada persegi panjang [0,1] x [0,2]:


\>&integrate(integrate(x^3-12\*x+y^2,y,0,2),x,0,1)


    
                                       53
                                     - --
                                       6
    

\>-53/6


    -8.83333333333

