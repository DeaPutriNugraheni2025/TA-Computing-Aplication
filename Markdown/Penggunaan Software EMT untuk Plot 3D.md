# Menggambar Plot 3D dengan EMT
Nama: Dea Putri Nugraheni (25030630019)


Notebook ini membahas cara menggambar kurva dan grafik tiga dimensi
(3D) menggunakan software Euler Math Toolbox (EMT atau Euler). Plot 3D
diperlukan untuk memvisualisasikan fungsi dua variabel.


Euler menggambar fungsi tersebut dengan algoritma pengurutan (sorting)
agar bagian yang berada di latar belakang tersembunyi. Pada umumnya
Euler memakai proyeksi pusat. Pengaturan bawaan (default) memandang
dari kuadran x-y positif ke arah titik asal x=y=z=0, sedangkan
angle=0° memandang dari arah sumbu y. Sudut pandang dan tinggi pandang
dapat diubah.


Euler dapat menggambar


* 
permukaan dengan arsiran (shading) dan garis level atau rentang
* level,

* 
awan titik,

* 
kurva parametrik,

* 
permukaan implisit.


DAFTAR ISI


 1. Grafik Fungsi Dua Variabel: Ekspresi Langsung  
 2. Grafik Fungsi Dua Variabel: Variabel Ekspresi  
 3. Grafik Fungsi Dua Variabel: Fungsi Numerik  
 4. Grafik Fungsi Dua Variabel: Fungsi Simbolik  
 5. Menggambar Data x, y, z pada Ruang 3D  
 6. Grafik 3D Interaktif dan Animasi  
 7. Menggambar Fungsi Parametrik 3D  
 8. Menggambar Fungsi Implisit 3D  
 9. Menggambar Titik pada Ruang 3D  



10. Tampilan, Warna, dan Sudut Pandang Permukaan 3D


11. Kontur dan Bidang Kontur Permukaan 3D


12. Grafik 3D Mode Anaglif


13. Diagram Batang 3D


14. Permukaan Benda Putar


15. Grafik 3D dengan Povray di EMT


16. Contoh Soal Tambahan: Kalkulus, Aljabar, Trigonometri


# 1. Grafik Fungsi Dua Variabel: Ekspresi Langsung

## Uraian Materi

Fungsi dua variabel z=f(x,y) memetakan setiap titik (x,y) pada bidang
ke satu bilangan real z. Grafiknya adalah himpunan titik


$$G = \{ (x,y,z) \in \mathbb{R}^3 : z = f(x,y), \ (x,y) \in D_f \}$$yang berupa sebuah permukaan di ruang tiga dimensi. Untuk
menggambarnya digunakan perintah plot3d. Cara paling mudah adalah
menuliskan ekspresi dalam x dan y secara langsung di dalam tanda
kutip. Parameter r mengatur jangkauan plot di sekitar (0,0), yaitu
daerah -r &lt;= x &lt;= r dan -r &lt;= y &lt;= r.


Bentuk umum perintahnya adalah plot3d("ekspresi",a,b,c,d), dengan a,b
adalah jangkauan x dan c,d adalah jangkauan y.


## Contoh

\>aspect(1.5); plot3d("x^2+sin(y)",-5,5,0,6\*pi):


![images/Aplikom4_fixed-002.png](images/Aplikom4_fixed-002.png)

Hasil: permukaan berbentuk "talang bergelombang". Pada arah x,
grafiknya berbentuk parabola x^2 (cekung ke atas), sedangkan pada arah
y, grafiknya bergelombang mengikuti sin(y) sepanjang tiga periode
penuh (0 sampai 6*pi).


\>plot3d("x^2+x\*sin(y)",-5,5,0,6\*pi):


![images/Aplikom4_fixed-003.png](images/Aplikom4_fixed-003.png)

Hasil: bentuknya mirip talang, tetapi tinggi gelombangnya bergantung
pada x. Suku x*sin(y) membuat gelombang semakin besar di tepi (|x|
besar) dan hilang di sepanjang x=0, sehingga permukaan tampak
"terpilin". Silakan lakukan modifikasi agar gambar "talang
bergelombang" tersebut tidak lurus melainkan melengkung/melingkar,
baik melingkar secara mendatar maupun melingkar turun/naik (seperti
papan peluncur pada kolam renang. Temukan rumusnya.


## Penyelesaian: Talang Bergelombang yang Melengkung

Talang lurus pada contoh pertama berbentuk z = x^2 + sin(y). Di sini x
adalah koordinat penampang (lebar talang) dan y adalah koordinat
sepanjang talang. Agar talang melengkung, sumbu panjang talang kita
"bengkokkan" mengikuti lintasan lengkung, sedangkan penampang x^2 dan
gelombang sin tetap dipertahankan. Kita gunakan bentuk parametrik
dengan parameter u (posisi pada lebar talang) dan s (posisi sepanjang
talang).


(a) Talang melingkar mendatar. Lintasan pusat talang berupa lingkaran
berjari-jari R pada bidang mendatar. Jika sudut putar adalah t, maka
panjang busur s = R*t dan penampang berada pada jarak u dari lintasan
pusat:


$$X=(R+u)\cos t,\quad Y=(R+u)\sin t,\quad Z=u^2+\sin(Rt),\quad -2\le u\le 2,\ 0\le t\le \tfrac{3\pi}{2}$$(b) Talang melingkar sambil turun (seperti papan peluncur spiral).
Cukup kurangi tinggi dengan suku yang sebanding dengan sudut putar,
misalnya 0.8*t:


$$Z=u^2+\sin(Rt)-0.8\,t$$(c) Talang melengkung turun pada bidang tegak (seperti papan peluncur
kolam renang yang curam di atas dan landai di bawah). Lintasan pusat
berupa seperempat lingkaran bertitik pusat (Y,Z)=(R,R), sehingga


$$X=u,\quad Y=R(1-\cos\psi),\quad Z=R(1-\sin\psi)+u^2+0.3\sin(R\psi),\quad \tfrac{\pi}{6}\le\psi\le\tfrac{\pi}{2}$$Talang yang melengkung naik diperoleh dengan membalik tanda tinggi
lintasan, yaitu Z=-R*(1-sin(psi))+u^2+0.3*sin(R*psi).


\>R=6; u=linspace(-2,2,41); t=linspace(0,3pi/2,200)'; ...  
\>   X=(R+u)\*cos(t); Y=(R+u)\*sin(t); Z=u^2+sin(R\*t); ...  
\>   plot3d(X,Y,Z,\>hue,color=blue,<frame,height=40°):


![images/Aplikom4_fixed-007.png](images/Aplikom4_fixed-007.png)

Hasil (a): talang bergelombang yang melengkung mengikuti busur tiga
perempat lingkaran. Penampangnya tetap berbentuk parabola dan
gelombangnya tetap berjarak sama sepanjang lintasan lengkung.


\>R=6; u=linspace(-2,2,41); t=linspace(0,3pi/2,200)'; ...  
\>   X=(R+u)\*cos(t); Y=(R+u)\*sin(t); Z=u^2+sin(R\*t)-0.8\*t; ...  
\>   plot3d(X,Y,Z,\>hue,color=blue,<frame,height=40°):


![images/Aplikom4_fixed-008.png](images/Aplikom4_fixed-008.png)

Hasil (b): talang berbentuk spiral yang semakin turun. Bagian ujung
akhir lebih rendah daripada ujung awal.


\>R=6; u=linspace(-2,2,41); ps=linspace(pi/6,pi/2,100)'; ...  
\>   X=u+0\*ps; Y=R\*(1-cos(ps))+0\*u; Z=R\*(1-sin(ps))+u^2+0.3\*sin(R\*ps); ...  
\>   plot3d(X,Y,Z,\>hue,color=green,<frame,angle=-60°,height=20°):


![images/Aplikom4_fixed-009.png](images/Aplikom4_fixed-009.png)

Hasil (c): talang bergelombang yang melengkung turun, curam di bagian
atas dan makin landai di bagian bawah, seperti papan peluncur pada
kolam renang.


## Pengaturan Dasar: Jumlah Pembagian Grid dan Interval

Untuk grafik suatu fungsi dapat digunakan


* 
ekspresi sederhana dalam x dan y,

* 
nama fungsi dua variabel,

* 
atau matriks data.


Pengaturan bawaan berupa jaring kawat (wire grid) terisi dengan warna
berbeda pada kedua sisinya. Perhatikan bahwa jumlah interval grid
bawaan adalah 10, tetapi plot memakai 40x40 persegi panjang untuk
membangun permukaan. Hal ini dapat diubah.


* 
n=40, n=[40,40]: jumlah garis grid pada setiap arah

* 
grid=10, grid=[10,10]: jumlah garis grid pada setiap arah.


Kita gunakan n=40 dan grid=10 (bawaan).


\>plot3d("x^2+y^2"):


![images/Aplikom4_fixed-010.png](images/Aplikom4_fixed-010.png)

Hasil: paraboloid z=x^2+y^2 pada daerah bawaan -1 &lt;= x,y &lt;= 1. Titik
terendahnya (0,0,0) dan permukaannya naik ke semua arah dengan simetri
putar terhadap sumbu z. Jangkauan plot untuk fungsi dapat ditentukan
dengan


* 
a,b: jangkauan x

* 
c,d: jangkauan y

* 
r: persegi simetris di sekitar (0,0)

* 
n: jumlah subinterval untuk plot.


Terdapat beberapa parameter untuk menskalakan fungsi atau mengubah
tampilan grafik.


fscale: menskalakan nilai fungsi (bawaan adalah &lt;fscale).


scale: bilangan atau vektor 1x2 untuk menskalakan ke arah x dan y.


frame: jenis bingkai (bawaan 1).


\>plot3d("exp(-(x^2+y^2)/5)",r=10,n=80,fscale=4,scale=1.2,frame=3,\>user):


![images/Aplikom4_fixed-011.png](images/Aplikom4_fixed-011.png)

Hasil: permukaan berbentuk lonceng (fungsi Gauss) yang puncaknya di
(0,0) bernilai 1 dan menurun mendekati 0 di tepi daerah r=10. Dengan
&gt;user, grafik dapat diputar memakai tombol panah.


## Soal Latihan 1.1

Gambarlah grafik fungsi z = x^2 - y^2 (permukaan pelana) pada daerah
-2 &lt;= x,y &lt;= 2, dan grafik fungsi z = sin(x) cos(y) pada daerah -pi &lt;=
x,y &lt;= pi.


\>plot3d("x^2-y^2",r=2,\>hue,zoom=3):


![images/Aplikom4_fixed-012.png](images/Aplikom4_fixed-012.png)

Penjelasan hasil: permukaan berbentuk pelana kuda. Di sepanjang sumbu
x, grafik melengkung ke atas (z=x^2), sedangkan di sepanjang sumbu y
melengkung ke bawah (z=-y^2). Titik (0,0,0) adalah titik pelana, bukan
titik maksimum maupun minimum.


\>plot3d("sin(x)\*cos(y)",-pi,pi,-pi,pi,\>hue,n=60,zoom=3):


![images/Aplikom4_fixed-013.png](images/Aplikom4_fixed-013.png)

Penjelasan hasil: permukaan berbentuk gelombang dua arah seperti kotak
telur. Nilainya berkisar antara -1 dan 1, dengan puncak dan lembah
yang bergantian setiap jarak pi pada arah x maupun y.


# 2. Grafik Fungsi Dua Variabel: Variabel Ekspresi

## Uraian Materi

Rumus fungsi dapat disimpan terlebih dahulu dalam sebuah variabel
bertipe string (teks), misalnya rumus="x^2+y^2". Variabel tersebut
kemudian dipakai sebagai argumen pertama plot3d tanpa tanda kutip.
Cara ini bermanfaat jika rumus yang sama dipakai berulang kali, atau
jika kita ingin menyusun rumus baru dengan menggabungkan beberapa
string. Di dalam ekspresi juga boleh terdapat variabel global lain
(misalnya parameter a dan b) yang nilainya sudah ditetapkan
sebelumnya.


## Contoh

\>rumus="x^2-y^2"; plot3d(rumus,r=2,\>hue,zoom=3):


![images/Aplikom4_fixed-014.png](images/Aplikom4_fixed-014.png)

Hasil: gambar yang sama dengan menuliskan "x^2-y^2" langsung, yaitu
permukaan pelana. Perbedaannya, rumus kini tersimpan dalam variabel
rumus sehingga dapat dipakai lagi.


\>rumus1="sin(x)\*cos(y)"; rumus2="exp(-(x^2+y^2)/4)"; ...  
\>   figure(1,2); ...  
\>   figure(1); plot3d(rumus1,-pi,pi,-pi,pi,\>hue); ...  
\>   figure(2); plot3d(rumus2,r=4,\>hue,\>contour); ...  
\>   figure(0):


![images/Aplikom4_fixed-015.png](images/Aplikom4_fixed-015.png)

Hasil: dua grafik berdampingan dalam satu jendela (figure). Grafik
kiri berupa gelombang sin(x)cos(y), grafik kanan berupa lonceng Gauss
dengan garis kontur.


\>rumus3="("+rumus1+")\*("+rumus2+")"; rumus3


    (sin(x)*cos(y))*(exp(-(x^2+y^2)/4))

\>plot3d(rumus3,r=4,\>spectral,\>contour,zoom=3.5):


![images/Aplikom4_fixed-016.png](images/Aplikom4_fixed-016.png)

Hasil: variabel rumus3 berisi string hasil penggabungan, yaitu
(sin(x)*cos(y))*(exp(-(x^2+y^2)/4)). Grafiknya berupa gelombang yang
amplitudonya meredam menuju 0 saat menjauhi titik asal.


\>a=1; b=2; plot3d("x^2/a^2+y^2/b^2",r=3,\>hue,zoom=3):


![images/Aplikom4_fixed-017.png](images/Aplikom4_fixed-017.png)

Hasil: paraboloid eliptik. Karena b=2 lebih besar dari a=1, penampang
mendatarnya berupa elips yang lebih lebar pada arah y. Nilai a dan b
diambil dari variabel global.


## Soal Latihan 2.1

Simpan rumus z = x*y*exp(-x^2-y^2) dalam sebuah variabel, kemudian
gambarlah grafiknya pada daerah |x|,|y| &lt;= 2.


\>fz="x\*y\*exp(-x^2-y^2)"; plot3d(fz,r=2,\>hue,\>contour,zoom=3):


![images/Aplikom4_fixed-018.png](images/Aplikom4_fixed-018.png)

Penjelasan hasil: permukaan memiliki dua puncak dan dua lembah pada
keempat kuadran, karena tanda z mengikuti tanda x*y (positif di
kuadran I dan III, negatif di kuadran II dan IV). Faktor eksponensial
membuat nilainya mengecil menuju 0 jauh dari titik asal.


# 3. Grafik Fungsi Dua Variabel: Fungsi Numerik

## Uraian Materi

Fungsi dua variabel dapat didefinisikan sebagai fungsi numerik di EMT
dengan sintaks


function nama(x,y) := ekspresi


atau dengan beberapa baris perintah yang diakhiri return dan
endfunction. Fungsi numerik dihitung dengan nilai bilangan (bukan
simbol). Karena plot3d memanggil fungsi dengan argumen berupa matriks,
rumus dalam fungsi harus ditulis dengan operasi elemen demi elemen
(tanpa if atau loop yang hanya bekerja untuk bilangan tunggal).
Setelah didefinisikan, fungsi dipanggil di dalam plot3d dengan
menuliskan "nama(x,y)".


## Contoh

\>function fn(x,y) := x\*exp(-x^2-y^2)

\>fn(1,0.5)


    0.28650479686

\>plot3d("fn(x,y)",r=2,n=60,\>hue,zoom=3):


![images/Aplikom4_fixed-019.png](images/Aplikom4_fixed-019.png)

Hasil: nilai fn(1,0.5) dihitung langsung oleh EMT. Grafiknya memiliki
satu puncak di sisi x positif dan satu lembah di sisi x negatif,
karena fungsi ganjil terhadap x.


\>function kerucut(x,y) := sqrt(x^2+y^2)

\>plot3d("kerucut(x,y)",r=2,\>hue,\>contour,zoom=3):


![images/Aplikom4_fixed-020.png](images/Aplikom4_fixed-020.png)

Hasil: permukaan kerucut dengan puncak di titik asal. Garis kontur
berupa lingkaran-lingkaran konsentris.


\>function riak (x,y) ...


      r=sqrt(x^2+y^2);
      return cos(2*r)*exp(-r/3);
    endfunction
</pre>
\>plot3d("riak(x,y)",r=8,n=80,\>spectral,zoom=4):


![images/Aplikom4_fixed-021.png](images/Aplikom4_fixed-021.png)

Hasil: gelombang melingkar seperti riak air akibat batu yang
dijatuhkan. Amplitudonya mengecil secara eksponensial ketika menjauhi
pusat.


## Plot Polar

Plot polar juga tersedia. Parameter polar=true menggambar plot polar.
Fungsinya tetap harus berupa fungsi dari x dan y. Parameter "fscale"
menskalakan fungsi dengan skala tersendiri. Jika tidak digunakan,
fungsi diskalakan agar muat di dalam kubus.


\>plot3d("1/(x^2+y^2+1)",r=5,\>polar, ...  
\>   fscale=2,\>hue,n=100,zoom=4,\>contour,color=blue):


![images/Aplikom4_fixed-022.png](images/Aplikom4_fixed-022.png)

Hasil: permukaan berbentuk topi atau lonceng dengan daerah asal berupa
cakram (lingkaran) berjari-jari 5, bukan persegi. Puncaknya bernilai 1
di titik asal.


\>function f(r) := exp(-r/2)\*cos(r); ...  
\>   plot3d("f(x^2+y^2)",\>polar,scale=[1,1,0.4],r=pi,frame=3,zoom=4):


![images/Aplikom4_fixed-023.png](images/Aplikom4_fixed-023.png)

Hasil: fungsi satu variabel f yang diterapkan pada x^2+y^2
menghasilkan permukaan bergelombang melingkar dengan simetri putar
terhadap sumbu z. Di sini f dipanggil dengan argumen matriks x^2+y^2.


## Soal Latihan 3.1

Definisikan fungsi numerik h(x,y) = sin(x^2+y^2)/(1+x^2+y^2) dan
gambarlah grafiknya pada daerah |x|,|y| &lt;= 3.


\>function hh(x,y) := sin(x^2+y^2)/(1+x^2+y^2)

\>plot3d("hh(x,y)",r=3,n=80,\>spectral,zoom=3.5):


![images/Aplikom4_fixed-024.png](images/Aplikom4_fixed-024.png)

Penjelasan hasil: permukaan bergelombang melingkar. Gelombangnya
semakin rapat ke arah tepi karena argumen sinus x^2+y^2 tumbuh
kuadratik, sedangkan amplitudonya mengecil karena penyebut 1+x^2+y^2.


# 4. Grafik Fungsi Dua Variabel: Fungsi Simbolik

## Uraian Materi

Fungsi simbolik didefinisikan dengan operator &amp;= . Dengan sintaks


function nama(x,y) &amp;= ekspresi


EMT mendefinisikan fungsi tersebut secara simbolik (diolah oleh
Maxima) sekaligus sebagai fungsi numerik. Dengan demikian fungsi dapat
ditampilkan rumusnya dengan $nama(x,y), diturunkan atau diintegralkan
secara simbolik, dan juga digambar dengan plot3d("nama(x,y)").


## Contoh

\>function fs(x,y) &= x^3-3\*x\*y^2; $fs(x,y)


$$x^3-3\,x\,y^2$$\>plot3d("fs(x,y)",r=2,\>hue,\>contour,zoom=3):


![images/Aplikom4_fixed-026.png](images/Aplikom4_fixed-026.png)

Hasil: permukaan pelana monyet (monkey saddle), yaitu permukaan dengan
tiga lekukan naik dan tiga lekukan turun di sekitar titik asal. Rumus
fs ditampilkan dalam bentuk LaTeX.


\>fx &= diff(fs(x,y),x); $fx


$$3\,x^2-3\,y^2$$\>fy &= diff(fs(x,y),y); $fy


$$-6\,x\,y$$Hasil: turunan parsial fs terhadap x dan y dihitung secara simbolik,
yaitu 3x^2-3y^2 dan -6xy. Keduanya bernilai nol di titik asal sehingga
titik asal adalah titik kritis.


\>plot3d("3\*x^2-3\*y^2",r=2,\>hue,\>contour,zoom=3):


![images/Aplikom4_fixed-029.png](images/Aplikom4_fixed-029.png)

Hasil: grafik turunan parsial fs terhadap x, yaitu permukaan pelana
lain dengan titik pelana di (0,0).


## Soal Latihan 4.1

Misalkan g(x,y) = sin(x)*cos(y). Tentukan turunan parsial g terhadap x
dan y secara simbolik, lalu gambarlah grafik g.


\>function g(x,y) &= sin(x)\*cos(y); $g(x,y)


$$\sin x\,\cos y$$\>gx &= diff(g(x,y),x); $gx


$$\cos x\,\cos y$$\>gy &= diff(g(x,y),y); $gy


$$-\sin x\,\sin y$$\>plot3d("g(x,y)",-pi,pi,-pi,pi,\>spectral,\>contour,n=60,zoom=3):


![images/Aplikom4_fixed-033.png](images/Aplikom4_fixed-033.png)

Penjelasan hasil: g_x = cos(x)cos(y) dan g_y = -sin(x)sin(y). Pada
titik (pi/2, 0) nilai kedua turunan parsial nol, dan pada grafik titik
tersebut adalah puncak gelombang.


# 5. Menggambar Data x, y, z pada Ruang 3D

## Uraian Materi

Sama seperti plot2d, plot3d menerima data. Untuk objek 3D, kita perlu
memberikan matriks nilai x, y, dan z, atau tiga fungsi atau ekspresi
fx(x,y), fy(x,y), fz(x,y).


$$\gamma(t,s) = (x(t,s),y(t,s),z(t,s))$$Karena x, y, z berupa matriks, diasumsikan bahwa (t,s) menjalani
sebuah grid persegi. Akibatnya, kita dapat menggambar bayangan persegi
panjang di ruang.


Kita dapat memakai bahasa matriks Euler untuk menghasilkan koordinat
secara efektif.


## Contoh

Pada contoh berikut, kita gunakan vektor baris nilai t dan vektor
kolom nilai s untuk memparameterkan permukaan bola. Pada gambar, kita
dapat menandai daerah tertentu, dalam hal ini daerah kutub.


\>t=linspace(0,2pi,180); s=linspace(-pi/2,pi/2,90)'; ...  
\>   x=cos(s)\*cos(t); y=cos(s)\*sin(t); z=sin(s); ...  
\>   plot3d(x,y,z,\>hue, ...  
\>   color=blue,<frame,grid=[10,20], ...  
\>   values=s,contourcolor=red,level=[90°-24°;90°-22°], ...  
\>   scale=1.4,height=50°):


![images/Aplikom4_fixed-035.png](images/Aplikom4_fixed-035.png)

Hasil: bola satuan berwarna biru. Dua garis lintang (pada lintang 66°
dan 68° dari kutub) ditandai dengan warna merah membentuk pita di
dekat kutub utara. Vektor baris t menjalankan bujur, vektor kolom s
menjalankan lintang. Berikut contoh yang merupakan grafik sebuah
fungsi.


\>t=-1:0.1:1; s=(-1:0.1:1)'; plot3d(t,s,t\*s,grid=10):


![images/Aplikom4_fixed-036.png](images/Aplikom4_fixed-036.png)

Hasil: grafik z=t*s berbentuk pelana (paraboloid hiperbolik), karena
x=t, y=s, dan z=t*s. Namun kita dapat membuat berbagai macam
permukaan. Berikut permukaan yang sama sebagai fungsi


$$x = y \, z$$\>plot3d(t\*s,t,s,angle=180°,grid=10):


![images/Aplikom4_fixed-038.png](images/Aplikom4_fixed-038.png)

Hasil: permukaan pelana yang sama, tetapi dengan peran sumbu yang
ditukar sehingga x=y*z, dilihat dari sudut 180°. Dengan usaha lebih,
kita dapat menghasilkan banyak permukaan.


Pada contoh berikut kita membuat tampilan berarsir sebuah bola yang
terdistorsi. Koordinat biasa untuk bola adalah


$$\gamma(t,s) = (\cos(t)\cos(s),\sin(t)\sin(s),\cos(s))$$dengan


$$0 \le t \le 2\pi, \quad \frac{-\pi}{2} \le s \le \frac{\pi}{2}.$$Kita distorsi dengan faktor


$$d(t,s) = \frac{\cos(4t)+\cos(8s)}{4}.$$\>t=linspace(0,2pi,320); s=linspace(-pi/2,pi/2,160)'; ...  
\>   d=1+0.2\*(cos(4\*t)+cos(8\*s)); ...  
\>   plot3d(cos(t)\*cos(s)\*d,sin(t)\*cos(s)\*d,sin(s)\*d,hue=1, ...  
\>     light=[1,0,1],frame=0,zoom=5):


![images/Aplikom4_fixed-042.png](images/Aplikom4_fixed-042.png)

Hasil: bola yang permukaannya "keriput" teratur seperti bola
bertekstur. Setiap titik bola digeser sepanjang jari-jari dengan
faktor d(t,s) sehingga muncul benjolan dan lekukan yang periodik.
Catatan: rumus di atas adalah koordinat bola standar yang ditulis
ulang pada contoh program (dengan x=cos(t)cos(s), y=sin(t)cos(s),
z=sin(s)), sehingga hasilnya benar-benar sebuah bola.


## Contoh Tambahan

\>t=linspace(0,2pi,100); s=linspace(0,2pi,60)'; ...  
\>   R=3; r=1; ...  
\>   x=(R+r\*cos(s))\*cos(t); y=(R+r\*cos(s))\*sin(t); z=r\*sin(s); ...  
\>   plot3d(x,y,z,\>hue,color=orange,zoom=3.5):


![images/Aplikom4_fixed-043.png](images/Aplikom4_fixed-043.png)

Hasil: torus (bentuk donat) dengan jari-jari besar R=3 dan jari-jari
tabung r=1. Matriks x, y, z berukuran 60x100 sehingga permukaan
tersusun dari 60x100 titik.


\>x=linspace(-pi,pi,60); y=x'; z=sin(x)\*cos(y); ...  
\>   plot3d(x,y,z,\>spectral,\>contour,zoom=3):


![images/Aplikom4_fixed-044.png](images/Aplikom4_fixed-044.png)

Hasil: grafik fungsi z=sin(x)cos(y) yang dibuat dari data matriks,
bukan dari ekspresi. Warna spektral menunjukkan ketinggian: biru untuk
nilai rendah dan merah untuk nilai tinggi.


## Soal Latihan 5.1

Gambarlah elipsoid dengan semi-sumbu 3, 2, dan 1, yaitu permukaan


$$\frac{x^2}{9}+\frac{y^2}{4}+z^2=1$$dengan memparameterkannya sebagai x=3cos(s)cos(t), y=2cos(s)sin(t),
z=sin(s).


\>t=linspace(0,2pi,120); s=linspace(-pi/2,pi/2,60)'; ...  
\>   x=3\*cos(s)\*cos(t); y=2\*cos(s)\*sin(t); z=sin(s); ...  
\>   plot3d(x,y,z,\>hue,color=green,<scale,distance=12,zoom=3):


![images/Aplikom4_fixed-046.png](images/Aplikom4_fixed-046.png)

Penjelasan hasil: bola satuan diregangkan 3 kali pada sumbu x, 2 kali
pada sumbu y, dan tetap pada sumbu z sehingga terbentuk elipsoid
pipih. Opsi &lt;scale menjaga perbandingan ukuran sumbu agar tidak
dinormalkan ke kubus satuan.


# 6. Grafik 3D Interaktif dan Animasi

## Uraian Materi

Grafik 3D di EMT dapat dibuat interaktif sehingga sudut pandangnya
dapat diubah langsung oleh pengguna, dan dapat dianimasikan dengan
memutar sudut pandang secara otomatis. Interaksi ini membantu kita
memahami bentuk permukaan dari berbagai arah.


## Interaksi Pengguna

Interaksi pengguna dimungkinkan dengan parameter &gt;user. Pengguna dapat
menekan tombol-tombol berikut.


* 
left,right,up,down: memutar sudut pandang

* 
+,-: memperbesar atau memperkecil gambar

* 
a: menghasilkan anaglif (lihat bagian 12)

* 
l: menghidupkan/mematikan pemutaran sumber cahaya (lihat bagian 10)

* 
spasi: mengembalikan ke pengaturan bawaan

* 
return: mengakhiri interaksi


\>plot3d("exp(-x^2+y^2)",\>user, ...  
\>     title="Turn with the vector keys (press return to finish)"):


![images/Aplikom4_fixed-047.png](images/Aplikom4_fixed-047.png)

Hasil: permukaan exp(-x^2+y^2) digambar dalam mode interaktif. Judul
pada gambar menjadi petunjuk bagi pengguna untuk memutar gambar dengan
tombol panah dan menekan return untuk selesai.


\>plot3d("sin(x)\*cos(y)",r=pi,\>hue,\>user,title="Putar dengan tombol panah (tekan return untuk selesai)"):


![images/Aplikom4_fixed-048.png](images/Aplikom4_fixed-048.png)

Hasil: gelombang sin(x)cos(y) dalam mode interaktif dengan judul
berbahasa Indonesia. Cobalah tombol +, -, dan spasi.


## Animasi

Euler dapat menggunakan frame untuk menghitung animasi terlebih
dahulu.


Salah satu fungsi yang memakai teknik ini adalah rotate. Fungsi ini
dapat mengubah sudut pandang dan menggambar ulang plot 3D. Fungsi ini
memanggil addpage() untuk setiap plot baru. Pada akhirnya, fungsi ini
menganimasikan plot-plot tersebut.


Silakan pelajari sumber (source) dari rotate untuk melihat detail
lebih lanjut.


\>function testplot () := plot3d("x^2+y^3"); ...  
\>   rotate("testplot"); testplot():


![images/Aplikom4_fixed-049.png](images/Aplikom4_fixed-049.png)

Hasil: permukaan x^2+y^3 diputar otomatis mengelilingi sumbu tegak
sehingga terlihat dari semua sisi. Fungsi testplot() dipanggil kembali
agar gambar terakhir tetap tampil.


\>function gelombang () := plot3d("sin(sqrt(x^2+y^2))",r=8,n=60,\>hue,zoom=3.5); ...  
\>   rotate("gelombang"); gelombang():


![images/Aplikom4_fixed-050.png](images/Aplikom4_fixed-050.png)

Hasil: animasi putar untuk permukaan riak air sin(sqrt(x^2+y^2)).
Karena permukaannya simetris putar, bentuknya tampak sama dari semua
arah azimut, tetapi perubahan ketinggian pandang tetap terlihat.


## Soal Latihan 6.1

Buatlah animasi putar untuk permukaan z = x*y*exp(-(x^2+y^2)/2).


\>function pelana () := plot3d("x\*y\*exp(-(x^2+y^2)/2)",r=3,n=50,\>spectral,zoom=3.5); ...  
\>   rotate("pelana"); pelana():


![images/Aplikom4_fixed-051.png](images/Aplikom4_fixed-051.png)

Penjelasan hasil: permukaan memiliki dua puncak dan dua lembah. Saat
diputar, terlihat bahwa puncak berada pada kuadran I dan III,
sedangkan lembah pada kuadran II dan IV.


# 7. Menggambar Fungsi Parametrik 3D

## Uraian Materi

Kurva parametrik di ruang berbentuk r(t) = (x(t), y(t), z(t)),
sedangkan permukaan parametrik berbentuk


$$\gamma(u,v) = (x(u,v),\, y(u,v),\, z(u,v)),\quad (u,v)\in D$$Di EMT, permukaan parametrik digambar dengan memberikan tiga ekspresi
atau tiga matriks koordinat. Kurva parametrik digambar dengan
mempersiapkan titik-titiknya terlebih dahulu (memakai linspace),
kemudian memakai plot3d dengan opsi &gt;wire.


## Contoh: Permukaan dengan Tiga Fungsi

Berikut adalah plot dengan tiga fungsi.


\>plot3d("x","x^2+y^2","y",r=2,zoom=3.5,frame=3):


![images/Aplikom4_fixed-053.png](images/Aplikom4_fixed-053.png)

Hasil: permukaan parametrik dengan x=x, y=x^2+y^2, z=y. Karena
y=x^2+z^2, permukaannya sebuah paraboloid yang sumbunya sejajar sumbu
y.


## Contoh: Kurva Parametrik

Kita juga dapat menggambar kurva di ruang 3D. Dalam hal ini, lebih
mudah menghitung titik-titik kurva terlebih dahulu. Untuk kurva pada
bidang kita memakai barisan koordinat dan parameter wire=true.


\>t=linspace(0,8pi,500); ...  
\>   plot3d(sin(t),cos(t),t/10,\>wire,zoom=3):


![images/Aplikom4_fixed-054.png](images/Aplikom4_fixed-054.png)

Hasil: kurva berbentuk pegas (heliks) dengan empat putaran.
Proyeksinya pada bidang-xy berupa lingkaran sedangkan tingginya naik
beraturan sebesar t/10.


\>t=linspace(0,4pi,1000); plot3d(cos(t),sin(t),t/2pi,\>wire, ...  
\>   linewidth=3,wirecolor=blue):


![images/Aplikom4_fixed-055.png](images/Aplikom4_fixed-055.png)

Hasil: heliks berwarna biru dengan garis lebih tebal (linewidth=3).
Tinggi naik 1 satuan setiap satu putaran penuh (2*pi).


## Contoh: Permukaan Parametrik

Euler juga dapat menggambar permukaan parametrik, ketika
parameter-parameternya adalah nilai x, y, dan z dari bayangan suatu
grid persegi panjang di ruang.


Pada demo berikut, kita siapkan parameter u dan v, kemudian menghitung
koordinat ruang dari parameter tersebut.


\>u=linspace(-1,1,10); v=linspace(0,2\*pi,50)'; ...  
\>   X=(3+u\*cos(v/2))\*cos(v); Y=(3+u\*cos(v/2))\*sin(v); Z=u\*sin(v/2); ...  
\>   plot3d(X,Y,Z,\>anaglyph,<frame,\>wire,scale=2.3):


![images/Aplikom4_fixed-056.png](images/Aplikom4_fixed-056.png)

Hasil: pita Möbius, yaitu permukaan satu sisi yang dibuat dengan
memutar setengah putaran (v/2) pita selebar 2 satuan sepanjang
lingkaran berjari-jari 3. Mode anaglif memerlukan kacamata merah/cyan
untuk melihat efek 3D-nya. Berikut contoh yang lebih rumit, yang
tampak mengagumkan dengan kacamata merah/cyan.


\>u:=linspace(-pi,pi,160); v:=linspace(-pi,pi,400)';  ...  
\>   x:=(4\*(1+.25\*sin(3\*v))+cos(u))\*cos(2\*v); ...  
\>   y:=(4\*(1+.25\*sin(3\*v))+cos(u))\*sin(2\*v); ...  
\>    z=sin(u)+2\*cos(3\*v); ...  
\>   plot3d(x,y,z,frame=0,scale=1.5,hue=1,light=[1,0,-1],zoom=2.8,\>anaglyph):


![images/Aplikom4_fixed-057.png](images/Aplikom4_fixed-057.png)

Hasil: simpul tabung (knot) berbentuk tali yang melilit dua kali.
Penampang tabung (cos(u), sin(u)) bergerak mengikuti lintasan yang
radiusnya berosilasi 4*(1+0.25*sin(3v)).


## Contoh Tambahan

\>plot3d("cos(x)\*cos(y)","sin(x)\*cos(y)","sin(y)", ...  
\>     xmin=0,xmax=2pi,ymin=-pi/2,ymax=pi/2,\>hue,zoom=3):


![images/Aplikom4_fixed-058.png](images/Aplikom4_fixed-058.png)

Hasil: bola satuan yang digambar dari tiga ekspresi parametrik dengan
x sebagai bujur dan y sebagai lintang.


\>u=linspace(0,4pi,120); v=linspace(0,1,12)'; ...  
\>   plot3d(v\*cos(u),v\*sin(u),u/2,\>hue,color=orange,zoom=3):


![images/Aplikom4_fixed-059.png](images/Aplikom4_fixed-059.png)

Hasil: permukaan heliks (helikoid) seperti tangga spiral. Untuk setiap
nilai u, titik-titik pada jari-jari v membentuk garis lurus yang naik
seiring putaran.


## Soal Latihan 7.1

Gambarlah kerucut x = v*cos(u), y = v*sin(u), z = v dengan 0 &lt;= u &lt;=
2*pi dan 0 &lt;= v &lt;= 2, serta kurva r(t) = (cos t, sin 2t, sin 3t) untuk
0 &lt;= t &lt;= 2*pi.


\>u=linspace(0,2pi,60); v=linspace(0,2,20)'; ...  
\>   plot3d(v\*cos(u),v\*sin(u),v+0\*u,\>hue,color=red,zoom=3):


![images/Aplikom4_fixed-060.png](images/Aplikom4_fixed-060.png)

Penjelasan hasil: kerucut tegak dengan puncak di titik asal, terbuka
ke atas, dan setengah sudut puncak 45° karena jari-jari sama dengan
tinggi (v=z). Ekspresi v+0*u dipakai agar z berupa matriks berukuran
sama dengan x dan y.


\>t=linspace(0,2pi,500); plot3d(cos(t),sin(2\*t),sin(3\*t),\>wire,wirecolor=red,linewidth=2,zoom=3):


![images/Aplikom4_fixed-061.png](images/Aplikom4_fixed-061.png)

Penjelasan hasil: kurva tertutup dengan bentuk seperti bola
tenis/jahitan bola, yaitu kurva Lissajous 3D karena ketiga koordinat
berupa fungsi trigonometri dengan frekuensi berbeda.


# 8. Menggambar Fungsi Implisit 3D

## Uraian Materi

Terdapat pula plot implisit dalam tiga dimensi. Euler membuat
potongan-potongan melalui objek. Fitur plot3d mencakup plot implisit.
Plot ini menunjukkan himpunan nol (zero set) suatu fungsi tiga
variabel.


Solusi dari


$$f(x,y,z) = 0$$dapat divisualisasikan dalam potongan yang sejajar bidang x-y, bidang
x-z, dan bidang y-z.


* 
implicit=1: potongan sejajar bidang y-z

* 
implicit=2: potongan sejajar bidang x-z

* 
implicit=4: potongan sejajar bidang x-y


Jumlahkan nilai-nilai ini jika diinginkan. Pada contoh berikut kita
menggambar


$$M = \{ (x,y,z) : x^2+y^3+zy=1 \}$$\>plot3d("x^2+y^3+z\*y-1",r=5,implicit=3):


![images/Aplikom4_fixed-064.png](images/Aplikom4_fixed-064.png)

Hasil: dengan implicit=3 (=1+2), permukaan ditampilkan lewat potongan
sejajar bidang y-z dan bidang x-z, sehingga tampak sebagai dua
keluarga kurva pada permukaan.


\>c=1; d=1;

\>plot3d("((x^2+y^2-c^2)^2+(z^2-1)^2)\*((y^2+z^2-c^2)^2+(x^2-1)^2)\*((z^2+x^2-c^2)^2+(y^2-1)^2)-d",r=2,<frame,\>implicit,\>user): 


![images/Aplikom4_fixed-065.png](images/Aplikom4_fixed-065.png)

Catatan: pesan galat di atas muncul dari sisa pemanggilan pov3d pada
percobaan sebelumnya (fungsi implisit yang sangat rumit dengan banyak
suku). Permukaan yang sama dapat digambar dengan baik memakai Povray
(lihat bagian 15, Fungsi Implisit pada Povray).


\>plot3d("x^2+y^2+4\*x\*z+z^3",\>implicit,r=2,zoom=2.5):


![images/Aplikom4_fixed-066.png](images/Aplikom4_fixed-066.png)

Hasil: permukaan implisit x^2+y^2+4xz+z^3=0 digambar dengan seluruh
potongan (&gt;implicit), sehingga terlihat sebagai permukaan mulus yang
melewati titik asal.


## Contoh Tambahan

\>plot3d("x^2+y^2+z^2-4",\>implicit,r=3,zoom=3):


![images/Aplikom4_fixed-067.png](images/Aplikom4_fixed-067.png)

Hasil: bola berjari-jari 2 yang berpusat di titik asal, yaitu himpunan
nol dari x^2+y^2+z^2-4.


\>plot3d("(sqrt(x^2+y^2)-2)^2+z^2-1",\>implicit,r=3.5,zoom=3):


![images/Aplikom4_fixed-068.png](images/Aplikom4_fixed-068.png)

Hasil: torus dengan jari-jari besar 2 dan jari-jari tabung 1.
Persamaannya menyatakan jarak titik ke lingkaran pusat (x^2+y^2=4,
z=0) sama dengan 1.


## Soal Latihan 8.1

Gambarlah hiperboloid berdaun satu


$$x^2+y^2-z^2=1$$\>plot3d("x^2+y^2-z^2-1",\>implicit,r=2.5,zoom=3):


![images/Aplikom4_fixed-070.png](images/Aplikom4_fixed-070.png)

Penjelasan hasil: permukaan berbentuk "pinggang ramping" (seperti
menara pendingin). Penampang mendatarnya (z=konstan) berupa lingkaran
berjari-jari sqrt(1+z^2) sehingga membesar ke atas dan ke bawah,
minimum di z=0 dengan jari-jari 1.


# 9. Menggambar Titik pada Ruang 3D

## Uraian Materi

Sama seperti plot2d, plot3d dapat menggambar titik-titik data di
ruang. Untuk itu diperlukan tiga vektor yang berisi koordinat x, y,
dan z titik-titik tersebut, serta parameter points=true. Gaya (style)
penandanya sama seperti pada plot2d, misalnya ".", "*", dan "o". Awan
titik berguna untuk menampilkan data hasil pengukuran atau simulasi.


## Contoh

Awan titik juga dapat digambar. Untuk menggambar data titik di ruang,
kita memerlukan tiga vektor untuk koordinat titik-titik tersebut.


Gaya penandanya sama seperti pada plot2d dengan points=true;


\>n=500;  ...  
\>     plot3d(normal(1,n),normal(1,n),normal(1,n),points=true,style="."):


![images/Aplikom4_fixed-071.png](images/Aplikom4_fixed-071.png)

Hasil: 500 titik acak berdistribusi normal baku pada setiap koordinat.
Titik-titik membentuk awan berbentuk bola yang lebih padat di sekitar
titik asal.


## Contoh Tambahan

\>n=400; t=random(1,n)\*2pi; s=arccos(2\*random(1,n)-1); ...  
\>   plot3d(sin(s)\*cos(t),sin(s)\*sin(t),cos(s),points=true,style="."):


![images/Aplikom4_fixed-072.png](images/Aplikom4_fixed-072.png)

Hasil: 400 titik acak yang tersebar merata pada permukaan bola satuan.
Pemilihan s=arccos(2*random-1) diperlukan agar titik tidak menumpuk di
kutub.


\>plot3d([0,1,2,3],[0,1,0,1],[0,2,1,3],points=true,style="\*"):


![images/Aplikom4_fixed-073.png](images/Aplikom4_fixed-073.png)

Hasil: empat titik tertentu (0,0,0), (1,1,2), (2,0,1), dan (3,1,3)
yang digambar dengan tanda bintang. Titik pada ruang 3D juga dapat
digambar dengan Povray memakai povpoint (lihat bagian 15).


## Soal Latihan 9.1

Gambarlah 300 titik yang terletak di sepanjang heliks (cos t, sin t,
t/5) dengan 0 &lt;= t &lt;= 6*pi.


\>t=linspace(0,6pi,300); plot3d(cos(t),sin(t),t/5,points=true,style="."):


![images/Aplikom4_fixed-074.png](images/Aplikom4_fixed-074.png)

Penjelasan hasil: titik-titik tersusun seperti pegas. Kerapatan titik
sama sepanjang kurva karena t dibagi merata, dan ketinggian naik
2*pi/5 setiap satu putaran.


# 10. Tampilan, Warna, dan Sudut Pandang Permukaan 3D

## Uraian Materi

Tampilan grafik 3D ditentukan oleh posisi pengamat (jarak, sudut, dan
tinggi pandang), perbesaran (zoom), titik pusat pandang, serta warna
dan pencahayaan permukaan. Semua hal ini dapat diatur lewat parameter
plot3d tanpa mengubah rumus fungsinya. Pengaturan yang tepat membuat
bentuk permukaan lebih mudah dipahami.


## Sudut Pandang

Tampilan dapat diubah dengan banyak cara.


* 
distance: jarak pandang ke plot.

* 
zoom: nilai perbesaran.

* 
angle: sudut terhadap sumbu y negatif dalam radian.

* 
height: tinggi pandang dalam radian.


Nilai bawaan dapat dilihat atau diubah dengan fungsi view(). Fungsi
ini mengembalikan parameter dengan urutan di atas.


\>view


    [5,  2.6,  2,  0.4]

Hasil: nilai bawaan adalah distance=5, zoom=2.6, angle=2 (radian), dan
height=0.4 (radian). Jarak yang lebih dekat memerlukan zoom yang lebih
kecil. Efeknya lebih mirip lensa sudut lebar.


Pada contoh berikut, angle=0 dan height=0 memandang dari sumbu y
negatif. Label sumbu y disembunyikan dalam kasus ini.


\>plot3d("x^2+y",distance=3,zoom=1,angle=pi/2,height=0):


![images/Aplikom4_fixed-075.png](images/Aplikom4_fixed-075.png)

Hasil: permukaan x^2+y dilihat tepat dari samping (height=0) sehingga
hanya tampak seperti satu bidang miring dan kurva parabola pada
tepinya. Jarak pandang yang dekat memberi efek lensa sudut lebar. Plot
selalu memandang ke pusat kubus plot. Anda dapat menggeser pusat
tersebut dengan parameter center.


\>plot3d("x^4+y^2",a=0,b=1,c=-1,d=1,angle=-20°,height=20°, ...  
\>     center=[0.4,0,0],zoom=5):


![images/Aplikom4_fixed-076.png](images/Aplikom4_fixed-076.png)

Hasil: permukaan x^4+y^2 pada daerah 0&lt;=x&lt;=1 dan -1&lt;=y&lt;=1 dilihat dari
sudut -20° dengan ketinggian 20°. Pusat pandang digeser ke x=0.4 dan
gambar diperbesar (zoom=5) agar permukaan memenuhi jendela. Plot
diskalakan agar muat di dalam kubus satuan untuk tampilan. Sehingga
tidak perlu mengubah jarak atau zoom bergantung pada ukuran plot.
Label pada sumbu tetap merujuk pada ukuran sebenarnya.


Jika Anda mematikan hal ini dengan scale=false, Anda harus memastikan
sendiri bahwa plot tetap muat di dalam jendela plot, dengan mengubah
jarak pandang atau zoom, dan menggeser pusat.


\>plot3d("5\*exp(-x^2-y^2)",r=2,<fscale,<scale,distance=13,height=50°, ...  
\>     center=[0,0,-2],frame=3):


![images/Aplikom4_fixed-077.png](images/Aplikom4_fixed-077.png)

Hasil: lonceng Gauss setinggi 5 digambar dengan ukuran sebenarnya
(tanpa penskalaan). Jarak pandang 13 dan pusat digeser ke bawah (z=-2)
supaya seluruh permukaan terlihat.


## Warna Permukaan dan Skema Spektral

Pengarsiran bawaan memakai warna abu-abu. Tetapi rentang warna
spektral juga tersedia.


* 
&gt;spectral: memakai skema spektral bawaan

* 
color=...: memakai warna khusus atau skema spektral


Pada plot berikut, kita memakai skema spektral bawaan dan menambah
jumlah titik agar tampilan sangat halus.


\>plot3d("x^2+y^2",\>spectral,\>contour,n=100):


![images/Aplikom4_fixed-078.png](images/Aplikom4_fixed-078.png)

Hasil: paraboloid berwarna dari biru (rendah di pusat) sampai merah
(tinggi di tepi) dengan garis kontur berupa lingkaran. Dengan n=100
permukaan tampak sangat halus. Sering kali skema warna spektral
dipakai untuk plot. Hal ini menekankan ketinggian fungsi.


\>plot3d("x^2\*y^3-y",\>spectral,\>contour,zoom=3.2):


![images/Aplikom4_fixed-079.png](images/Aplikom4_fixed-079.png)

Hasil: warna menunjukkan nilai z sehingga lembah (biru) dan puncak
(merah) mudah dibedakan. Terdapat beberapa skema spektral lain,
bernomor 1 sampai 9. Tetapi Anda juga dapat memakai color=value,
dengan value


* 
spectral: untuk rentang dari biru ke merah

* 
white: untuk rentang yang lebih pudar

* 
yellowblue,purplegreen,blueyellow,greenred

* 
blueyellow, greenpurple,yellowblue,redgreen


\>figure(3,3); ...  
\>   for i=1:9;  ...  
\>     figure(i); plot3d("x^2+y^2",spectral=i,\>contour,\>cp,<frame,zoom=4);  ...  
\>   end; ...  
\>   figure(0):


![images/Aplikom4_fixed-080.png](images/Aplikom4_fixed-080.png)

Hasil: sembilan gambar paraboloid yang sama dengan sembilan skema
spektral berbeda (nomor 1 sampai 9), lengkap dengan garis kontur dan
bidang kontur di bawahnya. Parameter color mengubah warna permukaan.
Warna garis level juga dapat diubah.


\>plot3d("-x^2-y^2",color=rgb(0.2,0.2,0),hue=true,frame=false, ...  
\>     zoom=3,contourcolor=red,level=-2:0.1:1,dl=0.01):


![images/Aplikom4_fixed-081.png](images/Aplikom4_fixed-081.png)

Hasil: paraboloid terbuka ke bawah berwarna cokelat tua
(rgb(0.2,0.2,0)) dengan garis level merah tipis pada ketinggian -2
sampai 1 setiap 0.1. Bingkai dimatikan sehingga gambar tampak bersih.
Warna 0 memberikan efek pelangi yang khusus.


\>plot3d("x^2/(x^2+y^2+1)",color=0,hue=true,grid=10):


![images/Aplikom4_fixed-082.png](images/Aplikom4_fixed-082.png)

Hasil: permukaan diwarnai dengan efek pelangi (warna berganti menurut
ketinggian), dilengkapi grid 10 interval. Permukaan juga dapat dibuat
transparan.


\>plot3d("x^2+y^2",\>transparent,grid=10,wirecolor=red):


![images/Aplikom4_fixed-083.png](images/Aplikom4_fixed-083.png)

Hasil: paraboloid transparan sehingga bagian belakang permukaan
tampak. Kawat grid diberi warna merah.


## Pencahayaan

Sumber cahaya dapat diubah dengan tombol l dan tombol kursor selama
interaksi pengguna. Sumber cahaya juga dapat diatur dengan parameter.


* 
light: arah datangnya cahaya

* 
amb: cahaya sekitar (ambient) antara 0 dan 1


Perhatikan bahwa program tidak membedakan sisi-sisi plot. Tidak ada
bayangan. Untuk itu Anda memerlukan Povray.


\>plot3d("-x^2-y^2", ...  
\>     hue=true,light=[0,1,1],amb=0,user=true, ...  
\>     title="Press l and cursor keys (return to exit)"):


![images/Aplikom4_fixed-084.png](images/Aplikom4_fixed-084.png)

Hasil: permukaan diterangi dari arah [0,1,1] tanpa cahaya sekitar
(amb=0), sehingga sisi yang membelakangi cahaya tampak gelap. Tekan l
dan tombol panah untuk memindahkan sumber cahaya, lalu return untuk
selesai.


## Soal Latihan 10.1

Gambarlah permukaan pelana z = x^2 - y^2 dari empat sudut pandang
berbeda (angle = 90°, 180°, 270°, dan 360°) dalam satu jendela.


\>figure(2,2); ...  
\>   for i=1:4; ...  
\>     figure(i); plot3d("x^2-y^2",r=2,\>hue,angle=i\*90°,height=30°,zoom=4); ...  
\>   end; ...  
\>   figure(0):


![images/Aplikom4_fixed-085.png](images/Aplikom4_fixed-085.png)

Penjelasan hasil: keempat gambar menunjukkan permukaan yang sama
setelah diputar 90° pada setiap gambar. Karena pelana x^2-y^2 simetris
terhadap putaran 180° (angle=90° tampak sama dengan 270°, dan 180°
sama dengan 360°), gambar pertama dan ketiga tampak mirip, begitu pula
gambar kedua dan keempat.


# 11. Kontur dan Bidang Kontur Permukaan 3D

## Uraian Materi

Kurva kontur (garis ketinggian, garis level) dari fungsi z=f(x,y)
adalah himpunan titik (x,y) yang membuat f(x,y)=k untuk suatu
konstanta k. Pada grafik 3D, kontur adalah perpotongan permukaan
dengan bidang mendatar z=k. Bidang kontur (contour plane) adalah
proyeksi kontur-kontur tersebut pada sebuah bidang mendatar di bawah
permukaan, sehingga menyerupai peta topografi.


Untuk plot, Euler menambahkan garis grid. Sebagai gantinya
dimungkinkan memakai garis level dan arsiran (hue) satu warna atau
arsiran berwarna spektral. Euler dapat menggambar tinggi fungsi pada
plot dengan pengarsiran. Pada semua plot 3D Euler dapat membuat
anaglif merah/cyan.


* 
&gt;hue: menyalakan pengarsiran ringan sebagai ganti kawat.

* 
&gt;contour: menggambar garis kontur otomatis pada plot.

* 
level=... (atau levels): vektor nilai untuk garis kontur.


Nilai bawaan adalah level="auto", yang menghitung beberapa garis level
secara otomatis. Seperti terlihat pada plot, level sebenarnya adalah
rentang level.


Gaya bawaan dapat diubah. Untuk plot kontur berikut, kita memakai grid
yang lebih halus dengan 100x100 titik, menskalakan fungsi dan plot,
dan memakai sudut pandang yang berbeda.


\>plot3d("exp(-x^2-y^2)",r=2,n=100,level="thin", ...  
\>    \>contour,\>spectral,fscale=1,scale=1.1,angle=45°,height=20°):


![images/Aplikom4_fixed-086.png](images/Aplikom4_fixed-086.png)

Hasil: lonceng Gauss dengan garis kontur tipis berwarna spektral.
Garis kontur berupa lingkaran-lingkaran konsentris yang makin rapat di
lereng yang curam.


\>plot3d("exp(x\*y)",angle=100°,\>contour,color=green):


![images/Aplikom4_fixed-087.png](images/Aplikom4_fixed-087.png)

Hasil: permukaan exp(x*y) berwarna hijau dengan pita kontur. Nilainya
kecil (mendekati 0) di kuadran II dan IV dan naik sangat cepat di
kuadran I dan III. Sebagai ganti garis level otomatis, kita juga dapat
menetapkan nilai garis level. Hal ini akan menghasilkan garis level
tipis, bukan rentang level.


\>plot3d("x^2-y^2",0,5,0,5,level=-1:0.1:1,color=redgreen):


![images/Aplikom4_fixed-088.png](images/Aplikom4_fixed-088.png)

Hasil: permukaan pelana pada kuadran pertama dengan garis level tipis
untuk nilai -1 sampai 1 setiap 0.1, diwarnai dengan skema merah-hijau.
Pada plot berikut, kita memakai dua pita level yang sangat lebar dari
-0.1 sampai 1, dan dari 0.9 sampai 1. Hal ini dimasukkan sebagai
matriks dengan batas level sebagai kolom.


Selain itu, kita menumpangkan grid dengan 10 interval pada setiap
arah.


\>plot3d("x^2+y^3",level=[-0.1,0.9;0,1], ...  
\>     \>spectral,angle=30°,grid=10,contourcolor=gray):


![images/Aplikom4_fixed-089.png](images/Aplikom4_fixed-089.png)

Hasil: dua pita level berwarna ditampilkan pada permukaan x^2+y^3,
ditumpangi grid 10x10 berwarna abu-abu. Pada contoh berikut, kita
menggambar himpunan titik yang memenuhi


$$f(x,y) = x^y-y^x = 0$$Kita memakai satu garis tipis sebagai garis level.


\>plot3d("x^y-y^x",level=0,a=0,b=6,c=0,d=6,contourcolor=red,n=100):


![images/Aplikom4_fixed-091.png](images/Aplikom4_fixed-091.png)

Hasil: garis merah menunjukkan semua titik (x,y) dengan x^y=y^x.
Terlihat garis lurus y=x dan sebuah cabang kurva yang memotongnya di
titik (e,e), serta melewati (2,4) dan (4,2).


## Bidang Kontur

Dimungkinkan untuk menampilkan bidang kontur di bawah plot. Warna dan
jarak ke plot dapat ditentukan.


\>plot3d("x^2+y^4",\>cp,cpcolor=green,cpdelta=0.2):


![images/Aplikom4_fixed-092.png](images/Aplikom4_fixed-092.png)

Hasil: permukaan x^2+y^4 dengan bidang kontur hijau di bawahnya pada
jarak 0.2 dari permukaan. Berikut beberapa gaya lagi. Kita selalu
mematikan bingkai, dan memakai berbagai skema warna untuk plot dan
grid.


\>figure(2,2); ...  
\>   expr="y^3-x^2"; ...  
\>   figure(1);  ...  
\>     plot3d(expr,<frame,\>cp,cpcolor=spectral); ...  
\>   figure(2);  ...  
\>     plot3d(expr,<frame,\>spectral,grid=10,cp=2); ...  
\>   figure(3);  ...  
\>     plot3d(expr,<frame,\>contour,color=gray,nc=5,cp=3,cpcolor=greenred); ...  
\>   figure(4);  ...  
\>     plot3d(expr,<frame,\>hue,grid=10,\>transparent,\>cp,cpcolor=gray); ...  
\>   figure(0):


![images/Aplikom4_fixed-093.png](images/Aplikom4_fixed-093.png)

Hasil: empat tampilan permukaan y^3-x^2 dengan variasi bidang kontur
(cp=1, 2, 3) dan skema warna berbeda.


## Plot 3D Khusus: Bidang Singgung dan Bidang Kontur Manual

Fungsi plot3d memang bagus, tetapi tidak memenuhi semua kebutuhan.
Selain rutin-rutin yang lebih dasar, dimungkinkan untuk mendapatkan
plot berbingkai dari objek apa pun yang Anda inginkan.


Meskipun Euler bukan program 3D, Euler dapat menggabungkan beberapa
objek dasar. Kita coba memvisualisasikan sebuah paraboloid dan bidang
singgungnya.


\>function myplot ...


      y=-1:0.01:1; x=(-1:0.01:1)';
      plot3d(x,y,0.2*(x-0.1)/2,<scale,<frame,>hue, ..
        hues=0.5,>contour,color=orange);
      h=holding(1);
      plot3d(x,y,(x^2+y^2)/2,<scale,<frame,>contour,>hue);
      holding(h);
    endfunction
</pre>
Sekarang framedplot() menyediakan bingkai dan mengatur tampilan.


\>framedplot("myplot",[-1,1,-1,1,0,1],height=0,angle=-30°, ...  
\>     center=[0,0,-0.7],zoom=3):


![images/Aplikom4_fixed-094.png](images/Aplikom4_fixed-094.png)

Hasil: paraboloid z=(x^2+y^2)/2 (berwarna) dan bidang singgungnya
berwarna oranye di dekat titik (0.1,0). Karena dilihat dari ketinggian
0, bidang singgung tampak sebagai garis miring yang menyinggung kurva
paraboloid. Dengan cara yang sama, Anda dapat menggambar bidang kontur
secara manual. Perhatikan bahwa plot3d() mengatur jendela menjadi
fullwindow() secara bawaan, tetapi plotcontourplane() mengasumsikan
hal itu.


\>x=-1:0.02:1.1; y=x'; z=x^2-y^4;

\>function myplot (x,y,z) ...  
\>  
<pre class="udf">      zoom(2);
      wi=fullwindow();
      plotcontourplane(x,y,z,level="auto",<scale);
      plot3d(x,y,z,>hue,<scale,>add,color=white,level="thin");
      window(wi);
      reset();
    endfunction
</pre>
\>myplot(x,y,z):


![images/Aplikom4_fixed-095.png](images/Aplikom4_fixed-095.png)

Hasil: permukaan putih z=x^2-y^4 dengan bidang kontur berwarna
tergambar di bawahnya. Kurva kontur pada bidang bawah merupakan
proyeksi garis ketinggian permukaan.


## Soal Latihan 11.1

Gambarlah permukaan z = x^2 + y^2 pada |x|,|y| &lt;= 2 dengan garis
kontur untuk z = 1, 2, ..., 7 beserta bidang konturnya.


\>plot3d("x^2+y^2",r=2,\>hue,\>contour,level=1:1:7,\>cp,cpcolor=spectral,zoom=3.5):


![images/Aplikom4_fixed-096.png](images/Aplikom4_fixed-096.png)

Penjelasan hasil: garis kontur berupa lingkaran-lingkaran konsentris
dengan jari-jari akar(k) untuk k=1,...,7. Lingkaran makin rapat ke
arah luar karena permukaan makin curam. Bidang kontur di bawah
menampilkan lingkaran yang sama sebagai peta ketinggian.


# 12. Grafik 3D Mode Anaglif

## Uraian Materi

Anaglif adalah teknik gambar stereoskopik: dua gambar dari posisi mata
kiri dan kanan yang sedikit berbeda ditumpuk dengan warna merah dan
cyan. Bila dilihat dengan kacamata merah/cyan, otak menggabungkan
kedua gambar sehingga tampak kedalaman (3D). Di EMT, mode ini
diaktifkan dengan parameter &gt;anaglyph pada plot3d, atau dengan menekan
tombol a pada mode interaktif.


## Contoh

EMT juga dapat menggambar dalam mode anaglif. Untuk melihat plot
semacam ini, Anda memerlukan kacamata merah/cyan.


\> plot3d("x^2+y^3",\>anaglyph,\>contour,angle=30°):


![images/Aplikom4_fixed-097.png](images/Aplikom4_fixed-097.png)

Hasil: permukaan x^2+y^3 dengan garis kontur digambar dua kali dengan
warna merah dan cyan. Tanpa kacamata, gambar tampak berbayang ganda;
dengan kacamata merah/cyan, permukaan tampak menonjol keluar layar.


\>X=cumsum(normal(3,100)); ...  
\>    plot3d(X[1],X[2],X[3],\>anaglyph,\>wire):


![images/Aplikom4_fixed-098.png](images/Aplikom4_fixed-098.png)

Hasil: lintasan acak (random walk) tiga dimensi dengan 100 langkah.
Setiap koordinat adalah jumlah kumulatif bilangan acak normal. Mode
anaglif membantu melihat posisi kurva di kedalaman ruang. Contoh
anaglif lain dengan permukaan parametrik, yaitu pita Möbius dan simpul
tabung, dapat dilihat pada bagian 7.


\>plot3d("exp(-x^2-y^2)",r=2,\>anaglyph,\>hue,zoom=3):


![images/Aplikom4_fixed-099.png](images/Aplikom4_fixed-099.png)

Hasil: lonceng Gauss dalam mode anaglif. Puncak lonceng tampak
menonjol ke arah pengamat.


## Soal Latihan 12.1

Gambarlah paraboloid z = x^2 + y^2 dalam mode anaglif dengan warna
spektral dan garis kontur.


\>plot3d("x^2+y^2",\>anaglyph,\>spectral,\>contour,zoom=3):


![images/Aplikom4_fixed-100.png](images/Aplikom4_fixed-100.png)

Penjelasan hasil: paraboloid tampak berkedalaman jika dilihat dengan
kacamata merah/cyan. Bagian dasar (titik asal) terlihat lebih jauh
dari tepi mangkuk yang tampak lebih dekat ke pengamat.


# 13. Diagram Batang 3D

## Uraian Materi

Diagram batang 3D menampilkan nilai-nilai z pada grid (x,y) sebagai
balok-balok tegak, sehingga cocok untuk data statistik seperti tabel
frekuensi dua arah. Diagram batang juga dimungkinkan di plot3d. Untuk
itu kita harus memberikan


* 
x: vektor baris dengan n+1 elemen

* 
y: vektor kolom dengan n+1 elemen

* 
z: matriks nxn berisi nilai.


z boleh lebih besar, tetapi hanya nilai nxn yang akan dipakai.


## Contoh

Pada contoh ini, pertama-tama kita hitung nilainya. Kemudian kita
sesuaikan x dan y sehingga vektor-vektor tersebut berpusat pada
nilai-nilai yang dipakai.


\>x=-1:0.1:1; y=x'; z=x^2+y^2; ...  
\>   xa=(x|1.1)-0.05; ya=(y\_1.1)-0.05; ...  
\>   plot3d(xa,ya,z,bar=true):


![images/Aplikom4_fixed-101.png](images/Aplikom4_fixed-101.png)

Hasil: diagram batang 3D untuk z=x^2+y^2. Tinggi batang terendah di
tengah (0,0) dan makin tinggi menuju sudut. Vektor xa dan ya dibuat
n+1 elemen (22) agar setiap batang berpusat pada nilai x dan y
aslinya. Dimungkinkan untuk membagi plot permukaan menjadi dua bagian
atau lebih.


\>x=-1:0.1:1; y=x'; z=x+y; d=zeros(size(x)); ...  
\>   plot3d(x,y,z,disconnect=2:2:20):


![images/Aplikom4_fixed-102.png](images/Aplikom4_fixed-102.png)

Hasil: bidang z=x+y terpisah menjadi beberapa bagian (strip) karena
baris ke-2,4,...,20 diputus (disconnect). Jika Anda memuat atau
membuat matriks data M dari berkas dan perlu memplotnya dalam 3D, Anda
dapat menskalakan matriks ke [-1,1] dengan scale(M), atau menskalakan
matriks dengan &gt;zscale. Hal ini dapat digabungkan dengan faktor skala
individual yang diterapkan tambahan.


\>i=1:20; j=i'; ...  
\>   plot3d(i\*j^2+100\*normal(20,20),\>zscale,scale=[1,1,1.5],angle=-40°,zoom=1.8):


![images/Aplikom4_fixed-103.png](images/Aplikom4_fixed-103.png)

Hasil: permukaan dari data matriks 20x20 berupa i*j^2 ditambah derau
acak normal. Opsi &gt;zscale menskalakan nilai z agar muat dalam kubus,
dan scale=[1,1,1.5] meninggikan sumbu z 1.5 kali. Berikut contoh
diagram batang kolom untuk data frekuensi. Dadu bersisi 6 dilempar 100
kali sebanyak 5 percobaan, lalu dihitung banyaknya kemunculan tiap
mata dadu pada setiap percobaan.


\>Z=intrandom(5,100,6); v=zeros(5,6); ...  
\>   loop 1 to 5; v[#]=getmultiplicities(1:6,Z[#]); end; ...  
\>   columnsplot3d(v',scols=1:5,ccols=[1:5]):


![images/Aplikom4_fixed-104.png](images/Aplikom4_fixed-104.png)

Hasil: lima deret kolom, masing-masing untuk satu percobaan, dengan
enam kolom (mata dadu 1 sampai 6). Tinggi kolom adalah frekuensi
kemunculan, rata-rata sekitar 100/6 yaitu kira-kira 17.


## Soal Latihan 13.1

Gambarlah diagram batang 3D untuk tabel perkalian 1 sampai 5, yaitu
z(i,j)=i*j.


\>x=0:5; y=x'; z=(1:5)\*(1:5)'; ...  
\>   plot3d(x,y,z,bar=true,zoom=3):


![images/Aplikom4_fixed-105.png](images/Aplikom4_fixed-105.png)

Penjelasan hasil: tinggi batang pada posisi (i,j) sama dengan i*j.
Batang tertinggi (25) berada di sudut (5,5) dan terendah (1) di sudut
(1,1). Diagram simetris terhadap bidang i=j karena perkalian bersifat
komutatif.


# 14. Permukaan Benda Putar

## Uraian Materi

Permukaan benda putar diperoleh dengan memutar kurva y=f(x) pada
interval [a,b] mengelilingi sebuah sumbu. Jika kurva diputar
mengelilingi sumbu x, maka titik pada permukaan memenuhi
y^2+z^2=f(x)^2. Dalam Kalkulus, volume benda putar tersebut (metode
cakram) adalah


$$V=\pi\int_a^b \left[f(x)\right]^2\,dx$$Di EMT, benda putar digambar dengan parameter rotate pada plot3d atau
dengan menyusun permukaan parametrik secara manual.


## Parameter rotate

Parameter rotate memutar suatu fungsi dalam x mengelilingi sebuah
sumbu.


* 
rotate=1: memakai sumbu x

* 
rotate=2: memakai sumbu z


\>plot3d("x^2+1",a=-1,b=1,rotate=true,grid=5):


![images/Aplikom4_fixed-107.png](images/Aplikom4_fixed-107.png)

Hasil: kurva y=x^2+1 pada [-1,1] diputar mengelilingi sumbu x sehingga
membentuk permukaan seperti gentong dengan jari-jari tertinggi 2 di
ujung-ujungnya dan jari-jari terendah 1 di tengah.


\>plot3d("x^2+1",a=-1,b=1,rotate=2,grid=5):


![images/Aplikom4_fixed-108.png](images/Aplikom4_fixed-108.png)

Hasil: kurva yang sama diputar mengelilingi sumbu z sehingga membentuk
permukaan seperti mangkuk atau piring cekung.


\>plot3d("sqrt(25-x^2)",a=0,b=5,rotate=1):


![images/Aplikom4_fixed-109.png](images/Aplikom4_fixed-109.png)

Hasil: seperempat lingkaran berjari-jari 5 diputar mengelilingi sumbu
x menghasilkan belahan bola (setengah bola) berjari-jari 5.


\>plot3d("x\*sin(x)",a=0,b=6pi,rotate=2):


![images/Aplikom4_fixed-110.png](images/Aplikom4_fixed-110.png)

Hasil: kurva x*sin(x) diputar mengelilingi sumbu z. Karena nilai
fungsi berganti tanda, permukaan berbentuk gelombang bergantian
naik-turun dengan amplitudo yang membesar.


## Memutar Kurva Jantung

\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>   style="#",color=red,<outline, ...  
\>   level=[-2;0],n=100):


![images/Aplikom4_fixed-111.png](images/Aplikom4_fixed-111.png)

Hasil: kurva berbentuk hati (jantung) pada bidang, digambar sebagai
himpunan titik yang memenuhi (x^2+y^2-1)^3-x^2*y^3 &lt;= 0 dan diwarnai
merah.


\>ekspresi &= (x^2+y^2-1)^3-x^2\*y^3; $ekspresi


$$\left(y^2+x^2-1\right)^3-x^2\,y^3$$Hasil: ekspresi kurva jantung disimpan secara simbolik dalam variabel
ekspresi dan ditampilkan dalam bentuk LaTeX. Kita ingin memutar kurva
jantung mengelilingi sumbu y. Berikut ekspresi yang mendefinisikan
jantung:


$$f(x,y)=(x^2+y^2-1)^3-x^2.y^3.$$Selanjutnya kita misalkan


$$x=r.cos(a),\quad y=r.sin(a).$$\>function fr(r,a) &= ekspresi with [x=r\*cos(a),y=r\*sin(a)] | trigreduce; $fr(r,a)


$$\left(r^2-1\right)^3+\frac{\left(\sin \left(5\,a\right)-\sin \left(  3\,a\right)-2\,\sin a\right)\,r^5}{16}$$Hasil: persamaan jantung dalam koordinat polar (r,a) setelah
disederhanakan dengan trigreduce. Untuk setiap sudut a persamaan ini
dapat dicari akarnya r. Hal ini memungkinkan kita mendefinisikan
fungsi numerik yang menyelesaikan r, jika a diberikan. Dengan fungsi
tersebut kita dapat menggambar jantung yang diputar sebagai permukaan
parametrik.


\>function map f(a) := bisect("fr",0,2;a); ...  
\>   t=linspace(-pi/2,pi/2,100); r=f(t);  ...  
\>   s=linspace(pi,2pi,100)'; ...  
\>   plot3d(r\*cos(t)\*sin(s),r\*cos(t)\*cos(s),r\*sin(t), ...  
\>   \>hue,<frame,color=red,zoom=4,amb=0,max=0.7,grid=12,height=50°):


![images/Aplikom4_fixed-116.png](images/Aplikom4_fixed-116.png)

Hasil: jantung tiga dimensi berwarna merah. Fungsi f(a) mencari
jari-jari r pada setiap sudut a dengan metode bisection (bagi dua),
kemudian titik-titik tersebut diputar pada sudut s untuk membentuk
permukaan. Berikut adalah plot 3D dari gambar di atas yang diputar
mengelilingi sumbu z. Kita definisikan fungsi yang menggambarkan objek
tersebut.


\>function f(x,y,z) ...


    r=x^2+y^2;
    return (r+z^2-1)^3-r*z^3;
     endfunction
</pre>
\>plot3d("f(x,y,z)", ...  
\>   xmin=0,xmax=1.2,ymin=-1.2,ymax=1.2,zmin=-1.2,zmax=1.4, ...  
\>   implicit=1,angle=-30°,zoom=2.5,n=[10,100,60],\>anaglyph):


![images/Aplikom4_fixed-117.png](images/Aplikom4_fixed-117.png)

Hasil: permukaan jantung tiga dimensi sebagai himpunan nol fungsi tiga
variabel f(x,y,z)=0, dengan r=x^2+y^2 yang merupakan kuadrat jarak ke
sumbu z. Hanya setengah bagian (x&gt;=0) yang digambar dan mode anaglif
dipakai.


## Soal Latihan 14.1

Daerah di bawah kurva y=x^2 untuk 0 &lt;= x &lt;= 2 diputar mengelilingi
sumbu x. Gambarlah benda putarnya dan hitunglah volumenya.


\>plot3d("x^2",a=0,b=2,rotate=1,\>hue,grid=10):


![images/Aplikom4_fixed-118.png](images/Aplikom4_fixed-118.png)

\>$&integrate(%pi\*(x^2)^2,x,0,2)


$$\frac{32\,\pi}{5}$$Penjelasan hasil: benda putar berbentuk terompet yang makin melebar ke
arah x=2 (jari-jari 4 di ujung) dan lancip di x=0. Volumenya V = pi *
integral dari 0 sampai 2 dari x^4 dx = 32*pi/5, sekitar 20.11 satuan
volume.


# 15. Grafik 3D dengan Povray di EMT

## Uraian Materi

Dengan bantuan berkas Euler povray.e, Euler dapat menghasilkan berkas
Povray. Hasilnya sangat indah dipandang. Povray adalah perangkat lunak
ray tracing, yaitu menghitung gambar dengan melacak sinar cahaya
sehingga menghasilkan bayangan, pantulan, dan transparansi yang
realistis (hal yang tidak dimiliki plot3d).


Anda perlu menginstal Povray (32bit atau 64bit) dari
  <a href="http://www.povray.org/, dan menaruh sub-direktori "bin" dari Povray ke dalam environment path, atau mengatur variabel "defaultpovray" dengan path lengkap yang menunjuk ke "pvengine.exe".">http://www.povray.org/, dan menaruh sub-direktori "bin" dari Povray ke dalam environment path, atau mengatur variabel "defaultpovray" dengan path lengkap yang menunjuk ke "pvengine.exe".</a>


Antarmuka Povray dari Euler menghasilkan berkas-berkas Povray di
direktori home pengguna, dan memanggil Povray untuk memproses
berkas-berkas tersebut. Nama berkas bawaan adalah current.pov, dan
direktori bawaannya adalah eulerhome(), biasanya
c:\Users\Username\Euler. Povray menghasilkan berkas PNG, yang dapat
dimuat oleh Euler ke dalam notebook. Untuk membersihkan berkas-berkas
ini, gunakan povclear().


Fungsi pov3d memiliki semangat yang sama dengan plot3d. Fungsi ini
dapat menghasilkan grafik fungsi f(x,y), atau sebuah permukaan dengan
koordinat X,Y,Z dalam matriks, termasuk garis level opsional. Fungsi
ini memulai raytracer secara otomatis, dan memuat adegan (scene) ke
dalam notebook Euler.


Selain pov3d(), terdapat banyak fungsi yang menghasilkan objek Povray.
Fungsi-fungsi ini mengembalikan string yang berisi kode Povray untuk
objek tersebut. Untuk memakai fungsi-fungsi ini, mulailah berkas
Povray dengan povstart(). Kemudian gunakan writeln(...) untuk menulis
objek ke berkas adegan. Terakhir, akhiri berkas dengan povend().
Secara bawaan, raytracer akan berjalan, dan PNG akan disisipkan ke
dalam notebook Euler.


Fungsi-fungsi objek memiliki parameter bernama "look", yang memerlukan
string berisi kode Povray untuk tekstur dan finishing objek. Fungsi
povlook() dapat dipakai untuk menghasilkan string ini. Fungsi ini
memiliki parameter untuk warna, transparansi, Phong Shading, dan
sebagainya.


Perhatikan bahwa semesta Povray memiliki sistem koordinat yang lain.
Antarmuka ini menerjemahkan semua koordinat ke sistem Povray. Jadi
Anda dapat tetap berpikir dalam sistem koordinat Euler dengan sumbu z
menunjuk vertikal ke atas, dan sumbu x,y,z dalam kaidah tangan kanan.


Anda perlu memuat berkas povray.


\>load povray;


Pastikan direktori bin Povray berada di path. Jika belum, ubah
variabel berikut sehingga berisi path ke berkas eksekusi povray.


\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Hasil: variabel defaultpovray berisi lokasi program Povray di
komputer. Sesuaikan dengan lokasi instalasi Anda.


## Plot Fungsi dengan Povray

Untuk kesan pertama, kita gambar sebuah fungsi sederhana. Perintah
berikut menghasilkan berkas povray di direktori pengguna Anda, dan
menjalankan Povray untuk melakukan ray tracing pada berkas tersebut.


Jika Anda menjalankan perintah berikut, GUI Povray seharusnya terbuka,
menjalankan berkas, dan menutup secara otomatis. Karena alasan
keamanan, Anda akan ditanya apakah ingin mengizinkan berkas exe
dijalankan. Anda dapat menekan cancel untuk menghentikan pertanyaan
selanjutnya. Anda mungkin perlu menekan OK di jendela Povray untuk
menyetujui dialog awal Povray.


\>plot3d("x^2+y^2",zoom=2):


![images/Aplikom4_fixed-120.png](images/Aplikom4_fixed-120.png)

Hasil: paraboloid yang digambar dengan plot3d biasa, sebagai
pembanding terhadap hasil Povray.


\>pov3d("x^2+y^2",zoom=3);


![images/Aplikom4_fixed-121.png](images/Aplikom4_fixed-121.png)

Hasil: paraboloid yang sama digambar dengan ray tracing. Permukaan
tampak lebih realistis dengan pencahayaan dan bayangan halus. Kita
dapat membuat fungsi menjadi transparan dan menambahkan finishing
lain. Kita juga dapat menambahkan garis level pada plot fungsi.


\>pov3d("x^2+y^3",axiscolor=red,angle=-45°,\>anaglyph, ...  
\>     look=povlook(cyan,0.2),level=-1:0.5:1,zoom=3.8);


![images/Aplikom4_fixed-122.png](images/Aplikom4_fixed-122.png)

Hasil: permukaan x^2+y^3 berwarna cyan transparan (transparansi 0.2)
dengan garis level dari -1 sampai 1 setiap 0.5, sumbu berwarna merah,
dalam mode anaglif. Terkadang perlu mencegah penskalaan fungsi, dan
menskalakan fungsi secara manual.


Kita menggambar himpunan titik pada bidang kompleks, yang hasil kali
jaraknya ke 1 dan -1 sama dengan 1.


\>pov3d("((x-1)^2+y^2)\*((x+1)^2+y^2)/40",r=2, ...  
\>     angle=-120°,level=1/40,dlevel=0.005,light=[-1,1,1],height=10°,n=50, ...  
\>     <fscale,zoom=3.8);


![images/Aplikom4_fixed-123.png](images/Aplikom4_fixed-123.png)

Hasil: permukaan jarak ganda (hasil kali kuadrat jarak ke 1 dan -1,
dibagi 40) dengan satu garis level tebal pada ketinggian 1/40. Garis
level ini adalah lemniskat Bernoulli (bentuk angka delapan).


## Menggambar dengan Koordinat

Sebagai ganti fungsi, kita dapat menggambar dengan koordinat. Seperti
pada plot3d, kita memerlukan tiga matriks untuk mendefinisikan objek.


Pada contoh ini kita memutar sebuah fungsi mengelilingi sumbu z.


\>function f(x) := x^3-x+1; ...  
\>   x=-1:0.01:1; t=linspace(0,2pi,50)'; ...  
\>   Z=x; X=cos(t)\*f(x); Y=sin(t)\*f(x); ...  
\>   pov3d(X,Y,Z,angle=40°,look=povlook(red,0.1),height=50°,axis=0,zoom=4,light=[10,5,15]);


![images/Aplikom4_fixed-124.png](images/Aplikom4_fixed-124.png)

Hasil: benda putar berwarna merah yang terbentuk dari memutar kurva
x=f(z)=z^3-z+1 mengelilingi sumbu z. Jari-jari benda berubah menurut f
sehingga bentuknya seperti vas. Pada contoh berikut, kita menggambar
gelombang teredam. Kita membangkitkan gelombang dengan bahasa matriks
Euler.


Kita juga menunjukkan bagaimana sebuah objek tambahan dapat
ditambahkan pada adegan pov3d. Untuk pembangkitan objek, lihat
contoh-contoh berikut. Perhatikan bahwa plot3d menskalakan plot
sehingga muat di dalam kubus satuan.


\>r=linspace(0,1,80); phi=linspace(0,2pi,80)'; ...  
\>   x=r\*cos(phi); y=r\*sin(phi); z=exp(-5\*r)\*cos(8\*pi\*r)/3;  ...  
\>   pov3d(x,y,z,zoom=6,axis=0,height=30°,add=povsphere([0.5,0,0.25],0.15,povlook(red)), ...  
\>     w=500,h=300);


![images/Aplikom4_fixed-125.png](images/Aplikom4_fixed-125.png)

Hasil: gelombang teredam melingkar (seperti riak air) dengan sebuah
bola merah kecil yang diletakkan di (0.5, 0, 0.25) sebagai objek
tambahan (add=povsphere(...)). Dengan metode shading lanjutan dari
Povray, sangat sedikit titik pun dapat menghasilkan permukaan yang
sangat mulus. Hanya pada tepi dan bayangan trik ini mungkin terlihat.


Untuk itu, kita perlu menambahkan vektor normal pada setiap titik
matriks.


\>Z &= x^2\*y^3


    
                                     2  3
                                    x  y
    

Persamaan permukaannya adalah [x,y,Z]. Kita hitung dua turunan
terhadap x dan y, lalu mengambil perkalian silangnya sebagai vektor
normal.


\>dx &= diff([x,y,Z],x); dy &= diff([x,y,Z],y);


Kita definisikan vektor normal sebagai perkalian silang kedua turunan
ini, dan mendefinisikan fungsi-fungsi koordinat.


\>N &= crossproduct(dx,dy); NX &= N[1]; NY &= N[2]; NZ &= N[3]; N,


    
                                   3       2  2
                           [- 2 x y , - 3 x  y , 1]
    

Kita hanya memakai 25 titik.


\>x=-1:0.5:1; y=x';

\>pov3d(x,y,Z(x,y),angle=10°, ...  
\>     xv=NX(x,y),yv=NY(x,y),zv=NZ(x,y),<shadow);


![images/Aplikom4_fixed-126.png](images/Aplikom4_fixed-126.png)

Hasil: permukaan z=x^2*y^3 tampak mulus walaupun hanya dibangun dari
5x5 titik, karena Povray memakai vektor normal (hasil perkalian silang
turunan parsial) untuk menghitung pencahayaan di setiap titik. Berikut
adalah simpul trefoil yang dibuat oleh A. Busser dalam Povray. Ada
versi yang lebih baik dari contoh ini di dalam Examples.


Lihat: Examples\Trefoil Knot | Trefoil Knot


Untuk tampilan yang bagus dengan titik yang tidak terlalu banyak, kita
tambahkan vektor normal di sini. Kita memakai Maxima untuk menghitung
vektor normal. Pertama, tiga fungsi untuk koordinat sebagai ekspresi
simbolik.


\>X &= ((4+sin(3\*y))+cos(x))\*cos(2\*y); ...  
\>   Y &= ((4+sin(3\*y))+cos(x))\*sin(2\*y); ...  
\>   Z &= sin(x)+2\*cos(3\*y);


Kemudian dua vektor turunan terhadap x dan y.


\>dx &= diff([X,Y,Z],x); dy &= diff([X,Y,Z],y);


Sekarang vektor normal, yang merupakan perkalian silang dari kedua
turunan.


\>dn &= crossproduct(dx,dy);


Sekarang kita evaluasi semua ini secara numerik.


\>x:=linspace(-%pi,%pi,40); y:=linspace(-%pi,%pi,100)';


Vektor-vektor normal adalah hasil evaluasi ekspresi simbolik dn[i]
untuk i=1,2,3. Sintaksnya adalah &amp;"ekspresi"(parameter). Ini merupakan
alternatif dari metode pada contoh sebelumnya, di mana kita
mendefinisikan ekspresi simbolik NX, NY, NZ terlebih dahulu.


\>pov3d(X(x,y),Y(x,y),Z(x,y),\>anaglyph,axis=0,zoom=5,w=450,h=350, ...  
\>     <shadow,look=povlook(blue), ...  
\>     xv=&"dn[1]"(x,y), yv=&"dn[2]"(x,y), zv=&"dn[3]"(x,y));


![images/Aplikom4_fixed-127.png](images/Aplikom4_fixed-127.png)

Hasil: simpul trefoil berwarna biru dalam mode anaglif. Vektor normal
dihitung secara simbolik oleh Maxima sehingga permukaan tabung tampak
mulus walaupun hanya memakai 40x100 titik. Kita juga dapat membuat
grid dalam 3D.


\>povstart(zoom=4); ...  
\>   x=-1:0.5:1; r=1-(x+1)^2/6; ...  
\>   t=(0°:30°:360°)'; y=r\*cos(t); z=r\*sin(t); ...  
\>   writeln(povgrid(x,y,z,d=0.02,dballs=0.05)); ...  
\>   povend();


![images/Aplikom4_fixed-128.png](images/Aplikom4_fixed-128.png)

Hasil: kerangka kawat (grid) berbentuk benda putar yang runcing di
kedua ujungnya. Setiap simpul diberi bola kecil (dballs=0.05) dan
setiap garis berupa tabung tipis (d=0.02). Dengan povgrid(), kurva
juga dimungkinkan.


\>povstart(center=[0,0,1],zoom=3.6); ...  
\>   t=linspace(0,2,1000); r=exp(-t); ...  
\>   x=cos(2\*pi\*10\*t)\*r; y=sin(2\*pi\*10\*t)\*r; z=t; ...  
\>   writeln(povgrid(x,y,z,povlook(red))); ...  
\>   writeAxis(0,2,axis=3); ...  
\>   povend();


![images/Aplikom4_fixed-129.png](images/Aplikom4_fixed-129.png)

Hasil: kurva spiral merah yang menyempit seperti kerucut (jari-jari
exp(-t)), melakukan 10 putaran ketika t naik dari 0 sampai 2. Sumbu z
digambar dengan writeAxis.


## Objek-Objek Povray

Di atas, kita memakai pov3d untuk menggambar permukaan. Antarmuka
povray pada Euler juga dapat menghasilkan objek-objek Povray.
Objek-objek ini disimpan sebagai string di dalam Euler, dan perlu
ditulis ke berkas Povray.


Kita mulai keluaran dengan povstart().


\>povstart(zoom=4);


Pertama kita definisikan tiga silinder, dan menyimpannya dalam string
di Euler.


Fungsi povx() dan sebagainya hanya mengembalikan vektor [1,0,0], yang
dapat dipakai sebagai gantinya.


\>c1=povcylinder(-povx,povx,1,povlook(red)); ...  
\>   c2=povcylinder(-povy,povy,1,povlook(yellow)); ...  
\>   c3=povcylinder(-povz,povz,1,povlook(blue)); ...  
\>  
String tersebut berisi kode Povray, yang tidak perlu kita pahami pada
tahap ini.


\>c2


    cylinder { &lt;0,0,-1&gt;, &lt;0,0,1&gt;, 1
     texture { pigment { color rgb &lt;0.941176,0.941176,0.392157&gt; }  } 
     finish { ambient 0.2 } 
     }

Seperti yang Anda lihat, kita menambahkan tekstur pada objek-objek
dalam tiga warna yang berbeda.


Hal itu dilakukan oleh povlook(), yang mengembalikan string dengan
kode Povray yang relevan. Kita dapat memakai warna bawaan Euler, atau
mendefinisikan warna sendiri. Kita juga dapat menambahkan
transparansi, atau mengubah cahaya sekitar.


\>povlook(rgb(0.1,0.2,0.3),0.1,0.5)


     texture { pigment { color rgbf &lt;0.101961,0.2,0.301961,0.1&gt; }  } 
     finish { ambient 0.5 } 
    

Sekarang kita definisikan objek irisan (intersection), dan menulis
hasilnya ke berkas.


\>writeln(povintersection([c1,c2,c3]));


Irisan tiga silinder sulit dibayangkan jika Anda belum pernah
melihatnya sebelumnya.


\>povend;


![images/Aplikom4_fixed-130.png](images/Aplikom4_fixed-130.png)

Hasil: irisan tiga silinder berjari-jari 1 yang saling tegak lurus
(silinder merah sepanjang sumbu x, kuning sepanjang sumbu y, dan biru
sepanjang sumbu z) berupa benda tertutup dengan permukaan berwarna
tiga. Fungsi-fungsi berikut menghasilkan fraktal secara rekursif.


Fungsi pertama menunjukkan bagaimana Euler menangani objek Povray
sederhana. Fungsi povbox() mengembalikan string yang berisi koordinat
kotak, tekstur, dan finishing.


\>function onebox(x,y,z,d) := povbox([x,y,z],[x+d,y+d,z+d],povlook());

\>function fractal (x,y,z,h,n) ...  
\>  
<pre class="udf">     if n==1 then writeln(onebox(x,y,z,h));
     else
       h=h/3;
       fractal(x,y,z,h,n-1);
       fractal(x+2*h,y,z,h,n-1);
       fractal(x,y+2*h,z,h,n-1);
       fractal(x,y,z+2*h,h,n-1);
       fractal(x+2*h,y+2*h,z,h,n-1);
       fractal(x+2*h,y,z+2*h,h,n-1);
       fractal(x,y+2*h,z+2*h,h,n-1);
       fractal(x+2*h,y+2*h,z+2*h,h,n-1);
       fractal(x+h,y+h,z+h,h,n-1);
     endif;
    endfunction
</pre>
\>povstart(fade=10,<shadow);

\>fractal(-1,-1,-1,2,4);

\>povend();


![images/Aplikom4_fixed-131.png](images/Aplikom4_fixed-131.png)

Hasil: fraktal berbentuk spons Menger-like. Kubus besar dibagi menjadi
3x3x3 kubus kecil, lalu kubus-kubus pada 8 sudut dan 1 di pusat
dipertahankan, dan proses diulang rekursif sampai kedalaman n=4.
Selisih (difference) memungkinkan memotong satu objek dari objek lain.
Seperti irisan, selisih adalah bagian dari objek CSG dalam Povray.


\>povstart(light=[5,-5,5],fade=10);


Untuk demonstrasi ini, kita mendefinisikan sebuah objek di Povray,
bukan memakai string di Euler. Definisi ditulis ke berkas segera.


Koordinat kotak -1 hanya berarti [-1,-1,-1].


\>povdefine("mycube",povbox(-1,1));


Kita dapat memakai objek ini dalam povobject(), yang mengembalikan
string seperti biasa.


\>c1=povobject("mycube",povlook(red));


Kita buat kubus kedua, dan memutar serta menskalakannya sedikit.


\>c2=povobject("mycube",povlook(yellow),translate=[1,1,1], ...  
\>     rotate=xrotate(10°)+yrotate(10°), scale=1.2);


Kemudian kita ambil selisih kedua objek tersebut.


\>writeln(povdifference(c1,c2));


Sekarang tambahkan tiga sumbu.


\>writeAxis(-1.2,1.2,axis=1); ...  
\>   writeAxis(-1.2,1.2,axis=2); ...  
\>   writeAxis(-1.2,1.2,axis=4); ...  
\>   povend();


![images/Aplikom4_fixed-132.png](images/Aplikom4_fixed-132.png)

Hasil: kubus merah yang salah satu sudutnya "digigit" oleh kubus
kuning yang lebih besar dan sedikit diputar, ditambah tiga sumbu
koordinat.


## Fungsi Implisit pada Povray

Povray dapat menggambar himpunan di mana f(x,y,z)=0, sama seperti
parameter implicit pada plot3d. Hasilnya tampak jauh lebih bagus.


Sintaks untuk fungsinya sedikit berbeda. Anda tidak dapat memakai
keluaran dari ekspresi Maxima atau Euler.


$$((x^2+y^2-c^2)^2+(z^2-1)^2)*((y^2+z^2-c^2)^2+(x^2-1)^2)*((z^2+x^2-c^2)^2+(y^2-1)^2)=d$$\>povstart(angle=70°,height=50°,zoom=4);


Catatan: variabel Euler (c dan d) tidak dikenali Povray, jadi nilainya
(c=0.1, d=0.1) ditulis langsung di dalam rumus.


\>writeln(povsurface("(pow(pow(x,2)+pow(y,2)-0.01,2)+pow(pow(z,2)-1,2))\*(pow(pow(y,2)+pow(z,2)-0.01,2)+pow(pow(x,2)-1,2))\*(pow(pow(z,2)+pow(x,2)-0.01,2)+pow(pow(y,2)-1,2))-0.1",povlook(red))); ...  
\>   povend();


![images/Aplikom4_fixed-134.png](images/Aplikom4_fixed-134.png)

Contoh kedua: rumus diskalakan (x-&gt;2x, dst.) agar permukaan
x^2+y^2*z^2=1 pada [-2,2]^3 muat di kotak bawaan Povray [-1,1]^3,
sehingga tidak perlu povbox() (yang menyebabkan Povray error).


\>povstart(angle=25°,height=10°);

\>writeln(povsurface("pow(2\*x,2)+pow(2\*y,2)\*pow(2\*z,2)-1",povlook(blue)));

\>povend();


![images/Aplikom4_fixed-135.png](images/Aplikom4_fixed-135.png)

Hasil: permukaan x^2+y^2*z^2=1 berwarna biru di dalam kotak [-2,2]^3.
Permukaan melebar tak terbatas ke arah sumbu x sehingga dipotong oleh
kotak.


\>povstart(angle=70°,height=50°,zoom=4);


Membuat permukaan implisit. Perhatikan perbedaan sintaks di dalam
ekspresi.


\>writeln(povsurface("pow(x,2)\*y-pow(y,3)-pow(z,2)",povlook(green))); ...  
\>   writeAxes(); ...  
\>   povend();


![images/Aplikom4_fixed-136.png](images/Aplikom4_fixed-136.png)

Hasil: permukaan x^2*y-y^3-z^2=0 berwarna hijau dengan sumbu
koordinat. Permukaan ini memiliki bentuk "pelana" yang simetris
terhadap bidang z=0.


## Objek Mesh

Pada contoh ini, kita tunjukkan cara membuat objek mesh, dan
menggambarnya dengan informasi tambahan.


Kita ingin memaksimumkan xy dengan syarat x+y=1 dan mendemonstrasikan
persinggungan garis-garis level.


\>povstart(angle=-10°,center=[0.5,0.5,0.5],zoom=7);


Kita tidak dapat menyimpan objek dalam string seperti sebelumnya,
karena terlalu besar. Jadi kita definisikan objek dalam berkas Povray
dengan #declare. Fungsi povtriangle() melakukan hal ini secara
otomatis. Fungsi ini dapat menerima vektor normal seperti pov3d().


Berikut mendefinisikan objek mesh, dan langsung menuliskannya ke
berkas.


\>x=0:0.02:1; y=x'; z=x\*y; vx=-y; vy=-x; vz=1;

\>mesh=povtriangles(x,y,z,"",vx,vy,vz);


Sekarang kita definisikan dua cakram (disc), yang akan diiriskan
dengan permukaan.


\>cl=povdisc([0.5,0.5,0],[1,1,0],2); ...  
\>   ll=povdisc([0,0,1/4],[0,0,1],2);


Tulis permukaan dikurangi dua cakram tersebut.


\>writeln(povdifference(mesh,povunion([cl,ll]),povlook(green)));


Tulis dua irisan.


\>writeln(povintersection([mesh,cl],povlook(red))); ...  
\>   writeln(povintersection([mesh,ll],povlook(gray)));


Tulis sebuah titik di titik maksimum.


\>writeln(povpoint([1/2,1/2,1/4],povlook(gray),size=2\*defaultpointsize));


Tambahkan sumbu dan selesaikan.


\>writeAxes(0,1,0,1,0,1,d=0.015); ...  
\>   povend();


![images/Aplikom4_fixed-137.png](images/Aplikom4_fixed-137.png)

Hasil: permukaan z=xy berwarna hijau. Kurva merah adalah perpotongan
permukaan dengan bidang x+y=1 (kendala), dan kurva abu-abu adalah
garis level z=1/4. Keduanya bersinggungan di titik maksimum (1/2, 1/2,
1/4), yang ditandai dengan bola abu-abu. Ini menunjukkan bahwa pada
titik maksimum bersyarat, garis level menyinggung kurva kendala.


## Anaglif pada Povray

Untuk menghasilkan anaglif bagi kacamata merah/cyan, Povray harus
dijalankan dua kali dari posisi kamera yang berbeda. Povray
menghasilkan dua berkas Povray dan dua berkas PNG, yang dimuat dengan
fungsi loadanaglyph().


Tentu saja, Anda memerlukan kacamata merah/cyan untuk melihat
contoh-contoh berikut dengan benar.


Fungsi pov3d() memiliki sakelar sederhana untuk menghasilkan anaglif.


\>pov3d("-exp(-x^2-y^2)/2",r=2,height=45°,\>anaglyph, ...  
\>     center=[0,0,0.5],zoom=3.5);


![images/Aplikom4_fixed-138.png](images/Aplikom4_fixed-138.png)

Hasil: lonceng terbalik (lembah) dengan kedalaman 1/2 dalam bentuk
anaglif hasil ray tracing. Jika Anda membuat adegan dengan
objek-objek, Anda perlu menaruh pembangkitan adegan di dalam sebuah
fungsi, dan menjalankannya dua kali dengan nilai berbeda untuk
parameter anaglyph.


\>function myscene ...


      s=povsphere(povc,1);
      cl=povcylinder(-povz,povz,0.5);
      clx=povobject(cl,rotate=xrotate(90°));
      cly=povobject(cl,rotate=yrotate(90°));
      c=povbox([-1,-1,0],1);
      un=povunion([cl,clx,cly,c]);
      obj=povdifference(s,un,povlook(red));
      writeln(obj);
      writeAxes();
    endfunction
</pre>
Fungsi povanaglyph() melakukan semua ini. Parameternya seperti pada
povstart() dan povend() yang digabungkan.


\>povanaglyph("myscene",zoom=4.5);


![images/Aplikom4_fixed-139.png](images/Aplikom4_fixed-139.png)

Hasil: bola merah yang dilubangi oleh tiga silinder tegak lurus dan
sebuah kotak, dilihat dalam mode anaglif.


## Mendefinisikan Objek Sendiri

Antarmuka povray pada Euler berisi banyak objek. Tetapi Anda tidak
terbatas pada objek-objek tersebut. Anda dapat membuat objek sendiri,
yang menggabungkan objek lain, atau objek yang sama sekali baru.


Kita mendemonstrasikan sebuah torus. Perintah Povray untuk ini adalah
"torus". Jadi kita mengembalikan string dengan perintah ini dan
parameternya. Perhatikan bahwa torus selalu berpusat di titik asal.


\>function povdonat (r1,r2,look="") ...


      return "torus {"+r1+","+r2+look+"}";
    endfunction
</pre>
Berikut torus pertama kita.


\>t1=povdonat(0.8,0.2)


    torus {0.8,0.2}

Mari kita pakai objek ini untuk membuat torus kedua, yang digeser dan
diputar.


\>t2=povobject(t1,rotate=xrotate(90°),translate=[0.8,0,0])


    object { torus {0.8,0.2}
     rotate 90 *x 
     translate &lt;0.8,0,0&gt;
     }

Sekarang kita tempatkan objek-objek ini ke dalam sebuah adegan. Untuk
tampilannya, kita memakai Phong Shading.


\>povstart(center=[0.4,0,0],angle=0°,zoom=3.8,aspect=1.5); ...  
\>   writeln(povobject(t1,povlook(green,phong=1))); ...  
\>   writeln(povobject(t2,povlook(green,phong=1))); ...  
\>  
 &gt;povend();  

memanggil program Povray. Namun, jika terjadi galat, galat tersebut
tidak ditampilkan. Karena itu gunakan


 &gt;povend(&lt;exit);  

jika ada yang tidak berjalan. Hal ini akan membiarkan jendela Povray
tetap terbuka.


\>povend(h=320,w=480);


![images/Aplikom4_fixed-140.png](images/Aplikom4_fixed-140.png)

Catatan: galat "Function povstart not found" muncul bila berkas
povray.e belum dimuat (perintah load povray; belum dijalankan pada
sesi tersebut). Pastikan perintah &gt;load povray; dijalankan lebih dulu,
kemudian ulangi perintah di atas. Berikut contoh yang lebih rumit.
Kita menyelesaikan masalah


$$Ax \le b, \quad x \ge 0, \quad c.x \to \text{Max.}$$dan menampilkan titik-titik layak serta titik optimum dalam plot 3D.


\>A=[10,8,4;5,6,8;6,3,2;9,5,6];

\>b=[10,10,10,10]';

\>c=[1,1,1];


Pertama, mari kita periksa apakah contoh ini memiliki solusi.


\>x=simplex(A,b,c,\>max,\>check)'


    [0,  1,  0.5]

Ya, memiliki solusi. Hasil: simplex menghasilkan solusi optimum x=(0,
1, 0.5) dengan nilai tujuan c.x = 1.5.


Selanjutnya kita definisikan dua objek. Yang pertama adalah bidang


$$a \cdot x \le b$$\>function oneplane (a,b,look="") ...


      return povplane(a,b,look)
    endfunction
</pre>
Kemudian kita definisikan irisan semua ruang setengah dan sebuah
kubus.


\>function adm (A, b, r, look="") ...


      ol=[];
      loop 1 to rows(A); ol=ol|oneplane(A[#],b[#]); end;
      ol=ol|povbox([0,0,0],[r,r,r]);
      return povintersection(ol,look);
    endfunction
</pre>
Sekarang kita dapat menggambar adegannya.


\>povstart(angle=120°,center=[0.5,0.5,0.5],zoom=3.5); ...  
\>   writeln(adm(A,b,2,povlook(green,0.4))); ...  
\>   writeAxes(0,1.3,0,1.6,0,1.5); ...  
\>  
Berikut adalah lingkaran di sekitar titik optimum.


\>writeln(povintersection([povsphere(x,0.5),povplane(c,c.x')], ...  
\>     povlook(red,0.9)));


Dan sebuah panah pada arah optimum.


\>writeln(povarrow(x,c\*0.5,povlook(red)));


Kita tambahkan teks pada layar. Teks hanyalah objek 3D. Kita perlu
menempatkan dan memutarnya sesuai pandangan kita.


\>writeln(povtext("Linear Problem",[0,0.2,1.3],size=0.05,rotate=5°)); ...  
\>   povend();


![images/Aplikom4_fixed-143.png](images/Aplikom4_fixed-143.png)

Hasil: daerah layak (polihedron hijau transparan) dari program linear.
Lingkaran merah adalah irisan bola kecil di sekitar titik optimum
dengan bidang c.x = konstanta, panah merah menunjukkan arah gradien c,
dan tulisan "Linear Problem" ditempatkan di atas gambar.


## Contoh-Contoh Lain

Anda dapat menemukan beberapa contoh lain untuk Povray di Euler pada
berkas-berkas berikut.


Lihat: Examples/Dandelin Spheres


Lihat: Examples/Donat Math


Lihat: Examples/Trefoil Knot


Lihat: Examples/Optimization by Affine Scaling


## Soal Latihan 15.1

Gambarlah bola berjari-jari 1 yang dilubangi sebuah silinder
berjari-jari 0.5 sepanjang sumbu z dengan Povray.


\>povstart(zoom=4); ...  
\>   writeln(povdifference(povsphere(povc,1),povcylinder(-povz,povz,0.5),povlook(red))); ...  
\>   povend();


![images/Aplikom4_fixed-144.png](images/Aplikom4_fixed-144.png)

Penjelasan hasil: bola merah dengan lubang tembus berbentuk silinder.
Fungsi povdifference(A,B) mengurangkan objek B (silinder) dari objek A
(bola), sehingga bagian bola yang berada di dalam silinder
dihilangkan.


# 16. Contoh Soal Tambahan: Kalkulus, Aljabar, Trigonometri

Contoh-contoh soal berikut disusun mengikuti soal-soal yang lazim pada
buku Kalkulus, Aljabar Linear, dan Trigonometri. Setiap contoh berisi
soal (ditulis dengan LaTeX), penyelesaian dengan EMT, dan penjelasan
hasilnya.


## Soal 16.1 (Kalkulus: Volume di Bawah Paraboloid)

Hitunglah volume benda yang dibatasi oleh paraboloid z = 4 - x^2 - y^2
dan bidang xy (z &gt;= 0), serta gambarlah benda tersebut.


$$V=\iint_D (4-x^2-y^2)\,dA=\int_0^{2\pi}\!\!\int_0^{2}(4-r^2)\,r\,dr\,d\theta$$\>plot3d("4-x^2-y^2",r=2,\>polar,\>hue,\>contour,zoom=3.5):


![images/Aplikom4_fixed-146.png](images/Aplikom4_fixed-146.png)

\>$&integrate(integrate((4-r^2)\*r,r,0,2),t,0,2\*%pi)


$$8\,\pi$$Penjelasan hasil: grafik berupa kubah (mangkuk terbalik) dengan puncak
(0,0,4) yang menyentuh bidang xy pada lingkaran berjari-jari 2 (opsi
&gt;polar membatasi daerah asal pada cakram berjari-jari 2). Dalam
koordinat polar, integral dalam bernilai 4 sehingga volumenya 4 * 2*pi
= 8*pi, sekitar 25.13 satuan volume.


## Soal 16.2 (Kalkulus: Titik Kritis dan Uji Turunan Kedua)

Tentukan titik-titik kritis fungsi f(x,y) = x^3 - 3x + y^2, tentukan
jenisnya, dan gambarlah grafiknya.


$$f_x=3x^2-3=0,\quad f_y=2y=0,\quad D=f_{xx}f_{yy}-f_{xy}^2=12x$$\>function fk(x,y) &= x^3-3\*x+y^2; $fk(x,y)


$$y^2+x^3-3\,x$$\>$&solve([diff(fk(x,y),x)=0,diff(fk(x,y),y)=0],[x,y])


$$\left[ \left[ x=1 , y=0 \right]  , \left[ x=-1 , y=0 \right]    \right] $$\>plot3d("x^3-3\*x+y^2",-2.5,2.5,-2,2,\>hue,\>contour,zoom=3.5):


![images/Aplikom4_fixed-151.png](images/Aplikom4_fixed-151.png)

Penjelasan hasil: titik kritisnya (-1,0) dan (1,0). Di (1,0) nilai
D=12&gt;0 dan f_xx=6&gt;0 sehingga merupakan minimum lokal dengan nilai
f=-2. Di (-1,0) nilai D=-12&lt;0 sehingga merupakan titik pelana dengan
nilai f=2. Hal ini terlihat pada grafik: lembah di sisi kanan (x=1)
dan bentuk pelana di sisi kiri (x=-1).


## Soal 16.3 (Aljabar Linear: Perpotongan Dua Bidang)

Gambarlah bidang x + y + 4z = 2 dan bidang x - y - 2z = 0, kemudian
tentukan garis perpotongannya.


$$\begin{cases} x+y+4z=2 \\ x-y-2z=0 \end{cases}$$\>$&solve([x+y+4\*z=2,x-y-2\*z=0],[x,y])


$$\left[ \left[ x=1-z , y=1-3\,z \right]  \right] $$\>function duabidang ...


      y=-2:0.1:2; x=(-2:0.1:2)';
      plot3d(x,y,(2-x-y)/4,<scale,<frame,>hue,color=blue);
      h=holding(1);
      plot3d(x,y,(x-y)/2,<scale,<frame,>hue,color=red);
      holding(h);
    endfunction
</pre>
\>framedplot("duabidang",[-2,2,-2,2,-2,2],angle=-30°,height=30°,zoom=3):


![images/Aplikom4_fixed-154.png](images/Aplikom4_fixed-154.png)

Penjelasan hasil: dua bidang yang tidak sejajar berpotongan di sebuah
garis. Dengan mengeliminasi x dan y diperoleh x = 1 - z dan y = 1 -
3z, sehingga garis perpotongannya berbentuk (x,y,z) = (1-z, 1-3z, z),
atau (1,1,0) + z(-1,-3,1). Pada gambar, bidang biru dan bidang merah
saling memotong sepanjang garis tersebut.


## Soal 16.4 (Aljabar Linear: Permukaan Kuadrik)

Gambarlah empat permukaan kuadrik: paraboloid eliptik z = x^2 + y^2,
paraboloid hiperbolik z = x^2 - y^2, kerucut z = sqrt(x^2+y^2), dan
hiperboloid z = sqrt(1+x^2+y^2).


\>figure(2,2); ...  
\>   figure(1); plot3d("x^2+y^2",r=2,\>hue,<frame); ...  
\>   figure(2); plot3d("x^2-y^2",r=2,\>hue,<frame); ...  
\>   figure(3); plot3d("sqrt(x^2+y^2)",r=2,\>hue,<frame); ...  
\>   figure(4); plot3d("sqrt(1+x^2+y^2)",r=2,\>hue,<frame); ...  
\>   figure(0):


![images/Aplikom4_fixed-155.png](images/Aplikom4_fixed-155.png)

Penjelasan hasil: gambar 1 berupa mangkuk (penampang mendatar berupa
lingkaran), gambar 2 berupa pelana (penampang mendatar berupa
hiperbola), gambar 3 berupa kerucut dengan titik puncak di titik asal,
dan gambar 4 berupa satu lembar hiperboloid yang mirip kerucut tetapi
mulus di titik asal (bernilai 1, bukan 0).


## Soal 16.5 (Trigonometri: Permukaan Gelombang Sinus dan Kosinus)

Gambarlah permukaan z = sin(x) + cos(y) untuk -2*pi &lt;= x,y &lt;= 2*pi,
lalu tentukan nilai maksimum, minimum, dan periodenya.


$$z=\sin x+\cos y,\qquad -2\le z\le 2,\qquad \text{periode } 2\pi \text{ pada arah } x \text{ dan } y$$\>plot3d("sin(x)+cos(y)",-2pi,2pi,-2pi,2pi,\>spectral,\>contour,n=60,zoom=3):


![images/Aplikom4_fixed-157.png](images/Aplikom4_fixed-157.png)

Penjelasan hasil: permukaan berulang setiap 2*pi pada arah x maupun y.
Nilai maksimum z=2 dicapai ketika sin x=1 dan cos y=1 (warna merah),
dan nilai minimum z=-2 ketika sin x=-1 dan cos y=-1 (warna biru). Pola
puncak dan lembah tersusun teratur seperti kotak telur.


## Soal 16.6 (Trigonometri: Kurva Spiral pada Bola)

Gambarlah kurva spiral pada bola satuan yang dinyatakan oleh persamaan
parametrik


$$x=\sin w\cos 20w,\quad y=\sin w\sin 20w,\quad z=\cos w,\qquad 0\le w\le\pi$$\>w=linspace(0,pi,800); ...  
\>   plot3d(sin(w)\*cos(20\*w),sin(w)\*sin(20\*w),cos(w),\>wire,wirecolor=red,linewidth=2,zoom=3):


![images/Aplikom4_fixed-159.png](images/Aplikom4_fixed-159.png)

Penjelasan hasil: kurva berupa pita spiral yang melilit permukaan bola dari kutub utara (w=0) sampai kutub selatan
(w=pi) dengan 10 putaran penuh. Karena x^2+y^2+z^2 = sin^2 w + cos^2 w = 1, semua titik kurva berada tepat pada bola
satuan.


