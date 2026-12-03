# Menggambar Grafik 2D dengan EMT
Notebook ini menjelaskan tentang cara menggambar berbagai kurva dan
grafik 2D dengan software EMT. EMT menyediakan fungsi plot2d() untuk
menggambar berbagai kurva dan grafik dua dimensi (2D).


## Identitas, Tujuan, dan Daftar Topik



Nama / NIM / Kelas : Dea Putri Nugraheni/ 25030630019/ Matematika E


Tujuan pembelajaran: setelah mempelajari notebook ini, Anda mampu
menggunakan fungsi plot2d() pada Euler Math Toolbox (EMT) untuk
menggambar berbagai kurva dan grafik dua dimensi (2D), mengatur
tampilannya, serta menggunakannya untuk menyelesaikan masalah pada
Aljabar, Kalkulus, dan Trigonometri.


Notebook ini disusun mengikuti 15 topik berikut. Setiap topik memuat
uraian materi (teori), contoh penyelesaian dengan EMT, dan penjelasan
hasilnya.


* 
Topik 1: Menggambar Grafik Fungsi Satu Variabel dalam Bentuk
* Ekspresi Langsung.

* 
Topik 2: Menggambar Grafik Fungsi Satu Variabel yang Rumusnya
* Disimpan dalam Variabel Ekspresi.

* 
Topik 3: Menggambar Grafik Fungsi Satu Variabel yang Fungsinya
* Didefinisikan sebagai Fungsi Numerik.

* 
Topik 4: Menggambar Grafik Fungsi Satu Variabel yang Fungsinya
* Didefinisikan sebagai Fungsi Simbolik.

* 
Topik 5: Menggambar Beberapa Kurva Sekaligus.

* 
Topik 6: Menggambar Beberapa Kurva dalam Satu Bidang Koordinat.

* 
Topik 7: Menuliskan Label Sumbu Koordinat, Label Kurva, dan
* Keterangan Kurva (Legend).

* 
Topik 8: Mengatur Ukuran Gambar, Format (Style), dan Warna Kurva.

* 
Topik 9: Menggambar Sekumpulan Kurva dengan Satu Perintah plot2d.

* 
Topik 10: Membuat Gambar Kurva yang Bersifat Interaktif.

* 
Topik 11: Menggambar Kurva Fungsi Parametrik.

* 
Topik 12: Menggambar Kurva Fungsi Implisit.

* 
Topik 13: Menggambar Kurva Fungsi Kompleks.

* 
Topik 14: Menggambar Daerah yang Dibatasi oleh Beberapa Kurva.

* 
Topik 15: Menggambar Segi Banyak.


Catatan: pada setiap perintah EMT, tekan ENTER pada baris perintah
(tanda "&gt;") untuk melihat hasilnya. Perintah yang diakhiri titik dua
(:) menyisipkan gambar ke dalam notebook, sedangkan perintah yang
diakhiri titik koma (;) tidak menampilkan hasil.


Uraian Dasar: Fungsi satu variabel y=f(x) memasangkan setiap x pada
daerah asal (domain) dengan tepat satu nilai y. Grafik fungsi adalah
himpunan semua titik (x,f(x)) pada bidang koordinat Kartesius. Untuk
menggambar grafik, EMT menghitung nilai fungsi di banyak titik pada
suatu interval, lalu menghubungkan titik-titik tersebut dengan garis.
Jika fungsi tidak terdefinisi di sebagian interval (misalnya log(x)
untuk x&lt;=0), bagian tersebut tidak digambar.


(Plot Dasar): Ada beberapa fungsi dasar untuk menggambar. Pertama
adalah koordinat layar, yang selalu berkisar dari 0 sampai 1024 pada
setiap sumbu, tanpa peduli apakah layarnya persegi atau tidak. Kedua
adalah koordinat plot, yang dapat diatur dengan setplot(). Pemetaan
antara kedua koordinat tersebut bergantung pada jendela plot yang
sedang aktif. Misalnya, shrinkwindow() bawaan menyisakan ruang untuk
label sumbu dan judul plot.


Pada contoh berikut, kita hanya menggambar beberapa garis acak dengan
berbagai warna. Untuk rincian fungsi-fungsi tersebut, pelajari
fungsi-fungsi inti EMT.


\>clg; // clear screen

\>window(0,0,1024,1024); // use all of the window

\>setplot(0,1,0,1); // set plot coordinates

\>hold on; // start overwrite mode

\>n=100; X=random(n,2); Y=random(n,2);  // get random points

\>colors=rgb(random(n),random(n),random(n)); // get random colors

\>loop 1 to n; color(colors[#]); plot(X[#],Y[#]); end; // plot

\>hold off; // end overwrite mode

\>insimg; // insert to notebook


![images/Aplikom3%20(2)-001.png](images/Aplikom3%20(2)-001.png)

\>reset;


Untuk menampilkan gambar hasil plot di layar notebook, perintah
plot2d() dapat diakhiri dengan titik dua (:). Cara lain adalah
perintah plot2d() diakhiri dengan titik koma (;), kemudian menggunakan
perintah insimg() untuk menampilkan gambar hasil plot.


Grafik perlu "ditahan" (hold) karena perintah plot() akan menghapus
jendela plot sebelumnya. Untuk menghapus semua yang telah kita gambar,
digunakan perintah reset().


Sebagai contoh lain, kita menggambar sebuah plot sebagai sisipan
(inset) di dalam plot yang lain. Hal ini dilakukan dengan
mendefinisikan jendela plot yang lebih kecil. Perhatikan bahwa jendela
ini tidak menyediakan ruang untuk label sumbu di luar jendela plot,
sehingga kita perlu menambahkan margin seperlunya. Perhatikan pula
bahwa kita menyimpan dan mengembalikan jendela penuh, serta menahan
plot yang sedang aktif selama menggambar plot sisipan.


\>plot2d("x^3-x");

\>xw=200; yw=100; ww=300; hw=300;

\>ow=window();

\>window(xw,yw,xw+ww,yw+hw);

\>hold on;

\>barclear(xw-50,yw-10,ww+60,ww+60);

\>plot2d("x^4-x",grid=6):


![images/Aplikom3%20(2)-002.png](images/Aplikom3%20(2)-002.png)

\>hold off;

\>window(ow);


Plot dengan beberapa gambar sekaligus dapat dibuat dengan cara yang
sama. Untuk keperluan ini tersedia fungsi utilitas figure(). ** Aspek
Plot


Plot bawaan menggunakan jendela plot berbentuk persegi. Anda dapat
mengubahnya dengan fungsi aspect(). Jangan lupa mengembalikan aspek
tersebut setelahnya. Anda juga dapat mengubah nilai bawaan ini melalui
menu "Set Aspect" menjadi rasio tertentu atau menjadi ukuran jendela
grafik saat ini.


Perubahan juga dapat dilakukan untuk satu plot saja. Untuk itu, ukuran
area plot diubah dan jendela diatur sedemikian rupa sehingga label
memiliki ruang yang cukup.


\>aspect(2); // rasio panjang dan lebar 2:1

\>plot2d(["sin(x)","cos(x)"],0,2pi):


![images/Aplikom3%20(2)-003.png](images/Aplikom3%20(2)-003.png)

\>aspect();

\>reset;


(Plot 2D di Euler): EMT Math Toolbox dapat membuat plot 2D, baik untuk
data maupun fungsi. EMT memakai fungsi plot2d, yang dapat menggambar
fungsi sekaligus data.


Plot juga dapat dibuat di Maxima dengan Gnuplot atau di Python dengan
Matplotlib.


Euler dapat menggambar plot 2D dari: - ekspresi, - fungsi, variabel,
atau kurva parametrik, - vektor nilai x-y, - awan titik pada bidang, -
kurva implisit dengan level atau daerah level, - fungsi kompleks.


Gaya plot meliputi berbagai gaya garis dan titik, plot batang, dan
plot berarsir.


# Plot Ekspresi atau Variabel

Sebuah ekspresi tunggal dalam "x" (misalnya "4*x^2") atau nama sebuah
fungsi (misalnya "f") menghasilkan grafik fungsi tersebut. Berikut
contoh paling dasar, yang memakai rentang bawaan dan mengatur rentang
y secara otomatis agar sesuai dengan grafik fungsi.


Catatan: Jika baris perintah diakhiri dengan titik dua ":", plot akan
disisipkan ke jendela teks. Jika tidak, tekan TAB untuk melihat plot
bila jendela plot tertutup.


## Topik 1: Menggambar Grafik Fungsi Satu Variabel dalam Bentuk

Ekspresi Langsung Uraian Topik 1: Ekspresi langsung adalah rumus
fungsi y=f(x) yang ditulis sebagai string (di antara tanda kutip
ganda) langsung di dalam perintah plot2d, misalnya plot2d("x^2").
Variabel yang dipakai harus x. Operator dan fungsi yang dapat dipakai
antara lain + - * / ^ (pangkat), sqrt(), exp(), log(), sin(), cos(),
tan(), dan abs().


Bentuk umumnya adalah plot2d("f(x)", a, b, c, d) dengan [a,b] adalah
rentang sumbu x dan [c,d] adalah rentang sumbu y. Jika rentang tidak
ditentukan, EMT memakai x pada [-2,2] dan menyesuaikan rentang y
dengan nilai fungsi. Rentang juga dapat diberikan dengan parameter
xmin, xmax, atau dengan jari-jari r di sekitar titik pusat (cx,cy).


\>plot2d("x^2"):


![images/Aplikom3%20(2)-004.png](images/Aplikom3%20(2)-004.png)

\>aspect(1.5); plot2d("x^3-x"):


![images/Aplikom3%20(2)-005.png](images/Aplikom3%20(2)-005.png)

\>a:=5.6; plot2d("exp(-a\*x^2)/a"); insimg(30); // menampilkan gambar hasil plot setinggi 25 baris


![images/Aplikom3%20(2)-006.png](images/Aplikom3%20(2)-006.png)

Dari beberapa contoh sebelumnya Anda dapat melihat bahwa aslinya
gambar plot menggunakan sumbu X dengan rentang nilai dari -2 sampai
dengan 2. Untuk mengubah rentang nilai X dan Y, Anda dapat menambahkan
nilai-nilai batas X (dan Y) di belakang ekspresi yang digambar.


Rentang plot diatur dengan parameter bernilai berikut: - a,b: rentang
x (bawaan -2,2) - c,d: rentang y (bawaan: menyesuaikan nilai fungsi) -
r: sebagai alternatif, jari-jari di sekitar pusat plot - cx,cy:
koordinat pusat plot (bawaan 0,0)


\>plot2d("x^3-x",-1,2):


![images/Aplikom3%20(2)-007.png](images/Aplikom3%20(2)-007.png)

\>plot2d("sin(x)",-2\*pi,2\*pi): // plot sin(x) pada interval [-2pi, 2pi]


![images/Aplikom3%20(2)-008.png](images/Aplikom3%20(2)-008.png)

\>plot2d("cos(x)","sin(3\*x)",xmin=0,xmax=2pi):


![images/Aplikom3%20(2)-009.png](images/Aplikom3%20(2)-009.png)

Alternatif dari tanda titik dua adalah perintah insimg(lines), yang
menyisipkan plot dengan tinggi sejumlah baris teks tertentu.


Pada pilihan (options), plot dapat ditampilkan: - di jendela terpisah
yang ukurannya dapat diubah, - di jendela notebook.


Gaya yang lebih beragam dapat diperoleh dengan perintah plot khusus.
Dalam hal apa pun, tekan tombol TAB untuk melihat plot jika plot
tersembunyi.


Untuk membagi jendela menjadi beberapa plot, gunakan perintah
figure(). Pada contoh berikut, x^1 sampai x^4 digambar pada 4 bagian
jendela. Perintah figure(0) mengembalikan jendela bawaan.


\>reset;

\>figure(2,2); ...  
\>   for n=1 to 4; figure(n); plot2d("x^"+n); end; ...  
\>   figure(0):


![images/Aplikom3%20(2)-010.png](images/Aplikom3%20(2)-010.png)

Pada plot2d() tersedia beberapa gaya alternatif dengan grid=x. Sebagai
gambaran, berbagai gaya grid ditampilkan dalam satu gambar (lihat
perintah figure() di bawah). Gaya grid=0 tidak disertakan; gaya ini
tidak menampilkan grid maupun bingkai.


\>figure(3,3); ...  
\>   for k=1:9; figure(k); plot2d("x^3-x",-2,1,grid=k); end; ...  
\>   figure(0):


![images/Aplikom3%20(2)-011.png](images/Aplikom3%20(2)-011.png)

Jika argumen plot2d() berupa sebuah ekspresi yang diikuti empat
bilangan, maka keempat bilangan itu adalah rentang x dan y untuk plot.
Alternatifnya, a, b, c, d dapat ditulis sebagai parameter bernilai,
yaitu a=... dan seterusnya.


Pada contoh berikut, kita mengubah gaya grid, menambahkan label, dan
memakai label vertikal untuk sumbu y.


\>aspect(1.5); plot2d("sin(x)",0,2pi,-1.2,1.2,grid=3,xl="x",yl="sin(x)"):


![images/Aplikom3%20(2)-012.png](images/Aplikom3%20(2)-012.png)

\>plot2d("sin(x)+cos(2\*x)",0,4pi):


![images/Aplikom3%20(2)-013.png](images/Aplikom3%20(2)-013.png)

Gambar yang dihasilkan dengan menyisipkan plot ke jendela teks
disimpan di direktori yang sama dengan notebook, secara bawaan pada
subdirektori bernama "images". Gambar-gambar ini juga dipakai oleh
ekspor HTML.


Anda dapat menandai gambar mana pun dan menyalinnya ke clipboard
dengan Ctrl-C. Tentu saja Anda juga dapat mengekspor grafik saat ini
dengan fungsi pada menu File.


Fungsi atau ekspresi pada plot2d dievaluasi secara adaptif. Agar lebih
cepat, matikan plot adaptif dengan &lt;adaptive dan tentukan jumlah
subinterval dengan n=... Hal ini hanya diperlukan pada kasus yang
jarang.


\>plot2d("sign(x)\*exp(-x^2)",-1,1,<adaptive,n=10000):


![images/Aplikom3%20(2)-014.png](images/Aplikom3%20(2)-014.png)

\>plot2d("x^x",r=1.2,cx=1,cy=1):


![images/Aplikom3%20(2)-015.png](images/Aplikom3%20(2)-015.png)

Perhatikan bahwa x^x tidak terdefinisi untuk x&lt;=0. Fungsi plot2d
menangkap galat ini dan mulai menggambar segera setelah fungsi
terdefinisi. Hal ini berlaku untuk semua fungsi yang mengembalikan NAN
di luar daerah definisinya.


\>plot2d("log(x)",-0.1,2):


![images/Aplikom3%20(2)-016.png](images/Aplikom3%20(2)-016.png)

Parameter square=true (atau &gt;square) memilih rentang y secara otomatis
sehingga jendela plot berbentuk persegi. Perhatikan bahwa secara
bawaan Euler memakai ruang persegi di dalam jendela plot.


\>plot2d("x^3-x",\>square):


![images/Aplikom3%20(2)-017.png](images/Aplikom3%20(2)-017.png)

\>plot2d(''integrate("sin(x)\*exp(-x^2)",0,x)'',0,2): // plot integral


![images/Aplikom3%20(2)-018.png](images/Aplikom3%20(2)-018.png)

Jika Anda memerlukan ruang lebih untuk label sumbu y, panggil
shrinkwindow() dengan parameter smaller, atau berikan nilai positif
untuk "smaller" pada plot2d().


\>plot2d("gamma(x)",1,10,yl="y-values",smaller=6,<vertical):


![images/Aplikom3%20(2)-019.png](images/Aplikom3%20(2)-019.png)

Ekspresi simbolik juga dapat digunakan karena disimpan sebagai string
ekspresi biasa.


\>x=linspace(0,2pi,1000); plot2d(sin(5x),cos(7x)):


![images/Aplikom3%20(2)-020.png](images/Aplikom3%20(2)-020.png)

## Topik 2: Menggambar Grafik Fungsi Satu Variabel yang Rumusnya

Disimpan dalam Variabel Ekspresi Uraian Topik 2: Rumus fungsi dapat
disimpan dalam sebuah variabel agar dapat dipakai berulang tanpa
menulis ulang rumusnya. Ada dua cara. - Variabel string, misalnya
ekspr := "x^2*sin(x)". Isinya diperlakukan sebagai   ekspresi numerik
biasa. - Variabel ekspresi simbolik, misalnya expr &amp;= exp(-a*x^2)/a.
Rumus disimpan sebagai   ekspresi Maxima sehingga dapat diturunkan,
diintegralkan, dan disederhanakan. Pada plot2d, variabel tersebut
cukup ditulis namanya tanpa tanda kutip, misalnya plot2d(expr,-2,2).
Ekspresi simbolik baru (misalnya turunan) dapat dibentuk langsung di
dalam plot2d dengan awalan &amp;, misalnya plot2d(&amp;diff(expr,x),&gt;add).
Contoh-contoh berikut menggunakan variabel expr.


\>a:=5.6; expr &= exp(-a\*x^2)/a; // define expression

\>plot2d(expr,-2,2): // plot from -2 to 2


![images/Aplikom3%20(2)-021.png](images/Aplikom3%20(2)-021.png)

\>plot2d(expr,r=1,thickness=2): // plot in a square around (0,0)


![images/Aplikom3%20(2)-022.png](images/Aplikom3%20(2)-022.png)

\>plot2d(&diff(expr,x),\>add,style="--",color=red): // add another plot


![images/Aplikom3%20(2)-023.png](images/Aplikom3%20(2)-023.png)

\>plot2d(&diff(expr,x,2),a=-2,b=2,c=-2,d=1): // plot in rectangle


![images/Aplikom3%20(2)-024.png](images/Aplikom3%20(2)-024.png)

\>plot2d(&diff(expr,x),a=-2,b=2,\>square): // keep plot square


![images/Aplikom3%20(2)-025.png](images/Aplikom3%20(2)-025.png)

\>plot2d("x^2",0,1,steps=1,color=red,n=10):


![images/Aplikom3%20(2)-026.png](images/Aplikom3%20(2)-026.png)

\>plot2d("x^2",\>add,steps=2,color=blue,n=10):


![images/Aplikom3%20(2)-027.png](images/Aplikom3%20(2)-027.png)

# Fungsi Satu Parameter

Fungsi plot terpenting untuk plot bidang adalah plot2d(). Fungsi ini
diimplementasikan dalam bahasa Euler pada berkas "plot.e" yang dimuat
saat program dimulai.


Berikut beberapa contoh yang memakai fungsi. Seperti biasa di EMT,
untuk fungsi yang bekerja pada fungsi atau ekspresi lain, parameter
tambahan (selain x) yang bukan variabel global dapat diteruskan ke
fungsi dengan parameter titik koma atau dengan call collection.


## Topik 3: Menggambar Grafik Fungsi Satu Variabel yang Fungsinya

Didefinisikan sebagai Fungsi Numerik Uraian Topik 3: Fungsi numerik
didefinisikan dengan tanda :=, misalnya function f(x) := x^3-x. Fungsi
ini dievaluasi secara numerik. Fungsi digambar dengan memanggil
namanya sebagai string, yaitu plot2d("f",a,b).


Fungsi boleh memiliki parameter tambahan, misalnya function f(x,a) :=
x^2/a+a*x^2-x. Nilai parameter tambahan diteruskan memakai titik koma,
misalnya plot2d("f",0,1;0.4), atau memakai call collection, misalnya
plot2d({{"f",0.2}},0,1). Fungsi yang memuat percabangan (if) dan akan
dipakai pada vektor perlu diberi kata kunci map, seperti pada contoh
function map f(x) di bagian label LaTeX di bawah.


\>function f(x,a) := x^2/a+a\*x^2-x; // define a function

\>a=0.3; plot2d("f",0,1;a): // plot with a=0.3


![images/Aplikom3%20(2)-028.png](images/Aplikom3%20(2)-028.png)

\>plot2d("f",0,1;0.4): // plot with a=0.4


![images/Aplikom3%20(2)-029.png](images/Aplikom3%20(2)-029.png)

\>plot2d({{"f",0.2}},0,1): // plot with a=0.2


![images/Aplikom3%20(2)-030.png](images/Aplikom3%20(2)-030.png)

\>plot2d({{"f(x,b)",b=0.1}},0,1): // plot with 0.1


![images/Aplikom3%20(2)-031.png](images/Aplikom3%20(2)-031.png)

\>function f(x) := x^3-x; ...  
\>   plot2d("f",r=1):


![images/Aplikom3%20(2)-032.png](images/Aplikom3%20(2)-032.png)

Berikut ringkasan fungsi yang dapat diterima: - ekspresi atau ekspresi
simbolik dalam x, - fungsi atau fungsi simbolik dengan nama berupa
string, misalnya "f", - fungsi simbolik cukup dengan namanya saja,
misalnya f.


Fungsi plot2d() juga menerima fungsi simbolik. Untuk fungsi simbolik,
cukup menuliskan namanya.


## Topik 4: Menggambar Grafik Fungsi Satu Variabel yang Fungsinya

Didefinisikan sebagai Fungsi Simbolik Uraian Topik 4: Fungsi simbolik
didefinisikan dengan tanda &amp;=, misalnya function f(x) &amp;= diff(x^x,x).
Rumus fungsi diproses oleh Maxima sehingga bentuk simboliknya (hasil
turunan, integral, atau penyederhanaan) dapat ditampilkan. Fungsi
simbolik dapat dipanggil secara numerik, misalnya f(2), dapat digambar
langsung dengan plot2d(f,a,b), dan dapat dipakai kembali dalam
ekspresi Maxima dengan awalan &amp;, misalnya &amp;diff(f(x),x).


\>function f(x) &= diff(x^x,x)


    
                                x
                               x  (log(x) + 1)
    

\>plot2d(f,0,2):


![images/Aplikom3%20(2)-033.png](images/Aplikom3%20(2)-033.png)

Tentu saja, untuk ekspresi atau ekspresi simbolik, cukup menuliskan
nama variabelnya untuk menggambarnya.


\>expr &= sin(x)\*exp(-x)


    
                                  - x
                                 E    sin(x)
    

\>plot2d(expr,0,3pi):


![images/Aplikom3%20(2)-034.png](images/Aplikom3%20(2)-034.png)

\>function f(x) &= x^x;

\>plot2d(f,r=1,cx=1,cy=1,color=blue,thickness=2);

\>plot2d(&diff(f(x),x),\>add,color=red,style="-.-"):


![images/Aplikom3%20(2)-035.png](images/Aplikom3%20(2)-035.png)

Untuk gaya garis tersedia beberapa pilihan. - style="...": pilih dari
"-", "--", "-.", ".", ".-.", "-.-". - color: lihat di bawah untuk
warna. - thickness: ketebalan garis, nilai bawaan 1.


Warna dapat dipilih sebagai salah satu warna bawaan, atau sebagai
warna RGB. - 0..15: indeks warna bawaan. - konstanta warna: white,
black, red, green, blue, cyan, olive, lightgray, gray,   darkgray,
orange, lightgreen, turquoise, lightblue, lightorange, yellow. -
rgb(red,green,blue): parameter berupa bilangan real pada [0,1].


(Lihat juga Topik 8 pada subbagian "Styles of 2D Plots" di bawah.)


\>plot2d("exp(-x^2)",r=2,color=red,thickness=3,style="--"):


![images/Aplikom3%20(2)-036.png](images/Aplikom3%20(2)-036.png)

Berikut tampilan warna-warna yang telah didefinisikan di EMT.


\>aspect(2); columnsplot(ones(1,16),lab=0:15,grid=0,color=0:15):


![images/Aplikom3%20(2)-037.png](images/Aplikom3%20(2)-037.png)

Namun Anda dapat memakai warna apa pun, misalnya dengan fungsi rgb().


\>columnsplot(ones(1,16),grid=0,color=rgb(0,0,linspace(0,1,15))):


![images/Aplikom3%20(2)-038.png](images/Aplikom3%20(2)-038.png)

# Menggambar Beberapa Kurva pada bidang koordinat yang sama

Memasukkan lebih dari satu fungsi (beberapa fungsi) ke dalam satu
jendela dapat dilakukan dengan beberapa cara. Salah satunya adalah
memakai &gt;add pada beberapa pemanggilan plot2d, kecuali pemanggilan
yang pertama. Fitur ini telah kita gunakan pada contoh-contoh di atas.


## Topik 6: Menggambar Beberapa Kurva dalam Satu Bidang Koordinat

Uraian Topik 6: Beberapa kurva dalam satu bidang koordinat digambar
dengan memanggil plot2d() beberapa kali. Pemanggilan pertama membuat
sumbu dan rentang plot, sedangkan pemanggilan berikutnya diberi opsi
&gt;add (atau add=true) sehingga memakai jendela dan rentang yang sama.
Setiap kurva dapat dibedakan dengan color, style, dan thickness. Titik
tunggal ditambahkan dengan plot2d(x0,y0,&gt;points,&gt;add). Cara ini cocok
untuk menggambar fungsi bersama turunannya, garis singgung, atau titik
potong dua kurva.


\>aspect(); plot2d("cos(x)",r=2,grid=6); plot2d("x",style=".",\>add):


![images/Aplikom3%20(2)-039.png](images/Aplikom3%20(2)-039.png)

\>aspect(1.5); plot2d("sin(x)",0,2pi); plot2d("cos(x)",color=blue,style="--",\>add):


![images/Aplikom3%20(2)-040.png](images/Aplikom3%20(2)-040.png)

Salah satu kegunaan &gt;add adalah untuk menambahkan titik pada kurva.


\>plot2d("sin(x)",0,pi); plot2d(2,sin(2),\>points,\>add):


![images/Aplikom3%20(2)-041.png](images/Aplikom3%20(2)-041.png)

Kita menambahkan titik potong dengan sebuah label (pada posisi "cl",
yaitu center left, tengah kiri), lalu menyisipkan hasilnya ke
notebook. Kita juga menambahkan judul pada plot.


\>plot2d(["cos(x)","x"],r=1.1,cx=0.5,cy=0.5, ...  
\>     color=[black,blue],style=["-","."], ...  
\>     grid=1);

\>x0=solve("cos(x)-x",1);  ...  
\>     plot2d(x0,x0,\>points,\>add,title="Intersection Demo");  ...  
\>     label("cos(x) = x",x0,x0,pos="cl",offset=20):


![images/Aplikom3%20(2)-042.png](images/Aplikom3%20(2)-042.png)

Pada demo berikut, kita menggambar fungsi sinc(x)=sin(x)/x beserta
ekspansi Taylor orde ke-8 dan ke-16. Ekspansi ini kita hitung dengan
Maxima melalui ekspresi simbolik. Plot dibuat dengan perintah
multibaris yang memanggil plot2d() tiga kali. Pemanggilan kedua dan
ketiga memakai flag &gt;add sehingga memakai rentang sebelumnya. Kita
menambahkan kotak label yang menjelaskan fungsi-fungsinya.


\>$taylor(sin(x)/x,x,0,4)


$$\frac{x^4}{120}-\frac{x^2}{6}+1$$$\frac{x^4}{120}-\frac{x^2}{6}+1$


\>plot2d("sinc(x)",0,4pi,color=green,thickness=2); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,8),\>add,color=blue,style="--"); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,16),\>add,color=red,style="-.-"); ...  
\>     labelbox(["sinc","T8","T16"],styles=["-","--","-.-"], ...  
\>       colors=[black,blue,red]):


![images/Aplikom3%20(2)-044.png](images/Aplikom3%20(2)-044.png)

Pada contoh berikut, kita membangkitkan polinomial Bernstein.


\>plot2d("(1-x)^10",0,1); // plot first function

\>for i=1 to 10; plot2d("bin(10,i)\*x^i\*(1-x)^(10-i)",\>add); end;

\>insimg;


![images/Aplikom3%20(2)-045.png](images/Aplikom3%20(2)-045.png)

## Topik 5: Menggambar Beberapa Kurva Sekaligus Uraian Topik 5:

Beberapa kurva dapat digambar sekaligus dalam satu perintah plot2d()
dengan memberikan salah satu dari berikut. - Vektor ekspresi (string),
misalnya ["sin(x)","cos(x)"]. - Vektor x dan matriks y, dengan setiap
baris matriks y adalah satu kurva. - Matriks x dan matriks y yang
berukuran sama, yang digambar baris demi baris. Parameter color,
style, dan thickness dapat berupa vektor dengan panjang yang sama
dengan banyaknya kurva sehingga setiap kurva dapat diberi warna, gaya,
dan ketebalan sendiri.


Metode kedua adalah memakai pasangan matriks nilai x dan matriks nilai
y yang berukuran sama. Kita membangkitkan matriks nilai dengan satu
polinomial Bernstein pada setiap barisnya. Untuk itu, kita cukup
memakai vektor kolom i. Lihat pengantar tentang bahasa matriks untuk
mempelajari rincian lebih lanjut.


\>x=linspace(0,1,500);

\>n=10; k=(0:n)'; // n is row vector, k is column vector

\>y=bin(n,k)\*x^k\*(1-x)^(n-k); // y is a matrix then

\>plot2d(x,y):


![images/Aplikom3%20(2)-046.png](images/Aplikom3%20(2)-046.png)

Perhatikan bahwa parameter color dapat berupa vektor. Dalam hal ini,
setiap warna dipakai untuk setiap baris matriks.


\>x=linspace(0,1,200); y=x^(1:10)'; plot2d(x,y,color=1:10):


![images/Aplikom3%20(2)-047.png](images/Aplikom3%20(2)-047.png)

Metode lain adalah memakai vektor ekspresi (string). Anda kemudian
dapat memakai larik warna, larik gaya, dan larik ketebalan dengan
panjang yang sama.


\>plot2d(["sin(x)","cos(x)"],0,2pi,color=4:5): 


![images/Aplikom3%20(2)-048.png](images/Aplikom3%20(2)-048.png)

\>plot2d(["sin(x)","cos(x)"],0,2pi): // plot vector of expressions


![images/Aplikom3%20(2)-049.png](images/Aplikom3%20(2)-049.png)

Kita dapat memperoleh vektor seperti itu dari Maxima dengan makelist()
dan mxm2str().


\>v &= makelist(binomial(10,i)\*x^i\*(1-x)^(10-i),i,0,10) // make list


    
                   10            9              8  2             7  3
           [(1 - x)  , 10 (1 - x)  x, 45 (1 - x)  x , 120 (1 - x)  x , 
               6  4             5  5             4  6             3  7
    210 (1 - x)  x , 252 (1 - x)  x , 210 (1 - x)  x , 120 (1 - x)  x , 
              2  8              9   10
    45 (1 - x)  x , 10 (1 - x) x , x  ]
    

\>mxm2str(v) // get a vector of strings from the symbolic vector


    (1-x)^10
    10*(1-x)^9*x
    45*(1-x)^8*x^2
    120*(1-x)^7*x^3
    210*(1-x)^6*x^4
    252*(1-x)^5*x^5
    210*(1-x)^4*x^6
    120*(1-x)^3*x^7
    45*(1-x)^2*x^8
    10*(1-x)*x^9
    x^10

\>plot2d(mxm2str(v),0,1): // plot functions


![images/Aplikom3%20(2)-050.png](images/Aplikom3%20(2)-050.png)

## Topik 9: Menggambar Sekumpulan Kurva dengan Satu Perintah plot2d

Uraian Topik 9: Sekumpulan (keluarga) kurva dengan rumus yang sama
tetapi parameter berbeda dapat digambar dengan satu perintah plot2d().
Caranya, gunakan vektor kolom untuk parameter, misalnya n=(1:10)',
sehingga ekspresi seperti "x^n" menghasilkan matriks fungsi dengan
satu fungsi pada setiap baris. Semua fungsi digambar dalam satu plot,
dan larik warna dipakai untuk setiap baris. Hasilnya sama dengan
memakai loop dan &gt;add, tetapi lebih ringkas dan lebih cepat.


Alternatif lain adalah memakai bahasa matriks Euler. Jika suatu
ekspresi menghasilkan matriks fungsi, dengan satu fungsi pada tiap
baris, semua fungsi tersebut digambar dalam satu plot. Untuk itu,
gunakan vektor parameter berbentuk vektor kolom. Jika larik warna
ditambahkan, warna tersebut dipakai untuk setiap baris plot.


\>n=(1:10)'; plot2d("x^n",0,1,color=1:10):


![images/Aplikom3%20(2)-051.png](images/Aplikom3%20(2)-051.png)

Ekspresi dan fungsi satu baris dapat melihat variabel global. Jika
Anda tidak dapat memakai variabel global, gunakan fungsi dengan
parameter tambahan dan teruskan parameter itu sebagai parameter titik
koma. Hati-hati, letakkan semua parameter bernilai (assigned
parameters) di akhir perintah plot2d. Pada contoh, kita meneruskan a=5
ke fungsi f yang kita gambar dari -10 sampai 10.


\>function f(x,a) := 1/a\*exp(-x^2/a); ...  
\>   plot2d("f",-10,10;5,thickness=2,title="a=5"):


![images/Aplikom3%20(2)-052.png](images/Aplikom3%20(2)-052.png)

Alternatifnya, gunakan sebuah collection berisi nama fungsi dan semua
parameter tambahan. Daftar khusus ini disebut call collection, dan
itulah cara yang dianjurkan untuk meneruskan argumen ke fungsi yang
dirinya sendiri menjadi argumen fungsi lain. Pada contoh berikut, kita
memakai loop untuk menggambar beberapa fungsi (lihat tutorial
pemrograman tentang loop for).


\>plot2d({{"f",1}},-10,10); ...  
\>   for a=2:10; plot2d({{"f",a}},\>add); end:


![images/Aplikom3%20(2)-053.png](images/Aplikom3%20(2)-053.png)

Hasil yang sama dapat diperoleh dengan cara berikut memakai bahasa
matriks EMT. Setiap baris matriks f(x,a) adalah satu fungsi. Selain
itu, kita dapat menentukan warna untuk setiap baris matriks. Klik
ganda pada fungsi getspectral() untuk melihat penjelasannya.


\>x=-10:0.01:10; a=(1:10)'; plot2d(x,f(x,a),color=getspectral(a/10)):


![images/Aplikom3%20(2)-054.png](images/Aplikom3%20(2)-054.png)

## Label Teks

Hiasan sederhana dapat berupa: - judul dengan title="...", - label
sumbu x dan y dengan xl="...", yl="...", - label teks lain dengan
label("...",x,y).


Perintah label menggambar pada plot saat ini di koordinat plot (x,y).
Perintah ini dapat menerima argumen posisi.


Uraian Topik 7: Label sumbu koordinat (xl, yl, atau fungsi xlabel()
dan ylabel()), judul (title), label pada titik tertentu (label()), dan
keterangan kurva atau legend (labelbox()) membuat grafik mudah dibaca.
Posisi label ditentukan dengan parameter pos, misalnya "cl" (center
left), "lc" (lower center), atau "ur" (upper right), dan jaraknya
dengan offset. Teks dapat memuat karakter Unicode maupun rumus LaTeX
melalui fungsi latex().


\>plot2d("x^3-x",-1,2,title="y=x^3-x",yl="y",xl="x"):


![images/Aplikom3%20(2)-055.png](images/Aplikom3%20(2)-055.png)

\>expr := "log(x)/x"; ...  
\>     plot2d(expr,0.5,5,title="y="+expr,xl="x",yl="y"); ...  
\>     label("(1,0)",1,0); label("Max",E,expr(E),pos="lc"):


![images/Aplikom3%20(2)-056.png](images/Aplikom3%20(2)-056.png)

Tersedia juga fungsi labelbox(), yang dapat menampilkan fungsi dan
sebuah teks. Fungsi ini menerima vektor string dan vektor warna, satu
item untuk setiap fungsi.


\>function f(x) &= x^2\*exp(-x^2);  ...  
\>   plot2d(&f(x),a=-3,b=3,c=-1,d=1);  ...  
\>   plot2d(&diff(f(x),x),\>add,color=blue,style="--"); ...  
\>   labelbox(["function","derivative"],styles=["-","--"], ...  
\>      colors=[black,blue],w=0.4):


![images/Aplikom3%20(2)-057.png](images/Aplikom3%20(2)-057.png)

Secara bawaan kotak diletakkan di kanan atas, tetapi &gt;left
menempatkannya di kiri atas. Anda dapat memindahkannya ke tempat mana
pun. Posisi jangkarnya adalah sudut kanan atas kotak, dan angkanya
merupakan pecahan dari ukuran jendela grafik. Lebarnya otomatis.


Untuk plot titik, kotak label juga dapat dipakai. Tambahkan parameter
&gt;points, atau vektor flag, satu untuk setiap label. Pada contoh
berikut hanya ada satu fungsi, sehingga kita dapat memakai string,
bukan vektor string. Pada contoh ini warna teks diatur menjadi hitam.


\>n=10; plot2d(0:n,bin(n,0:n),\>addpoints); ...  
\>   labelbox("Binomials",styles="[]",\>points,x=0.1,y=0.1, ...  
\>   tcolor=black,\>left):


![images/Aplikom3%20(2)-058.png](images/Aplikom3%20(2)-058.png)

Gaya plot ini juga tersedia pada statplot(). Seperti pada plot2d(),
warna dapat diatur untuk setiap baris plot. Ada lebih banyak plot
khusus untuk keperluan statistik (lihat tutorial tentang statistik).


\>statplot(1:10,random(2,10),color=[red,blue]):


![images/Aplikom3%20(2)-059.png](images/Aplikom3%20(2)-059.png)

Fitur serupa adalah fungsi textbox(). Lebarnya secara bawaan adalah
lebar maksimum baris teks, tetapi dapat diatur oleh pengguna.


\>function f(x) &= exp(-x)\*sin(2\*pi\*x); ...  
\>   plot2d("f(x)",0,2pi); ...  
\>   textbox(latex("\\text{Example of a damped oscillation}\\ f(x)=e^{-x}sin(2\\pi x)"),w=0.85):


![images/Aplikom3%20(2)-060.png](images/Aplikom3%20(2)-060.png)

Label teks, judul, kotak label, dan teks lain dapat berisi string
Unicode (lihat sintaks EMT untuk keterangan lebih lanjut tentang
string Unicode).


\>plot2d("x^3-x",title=u"x &rarr; x&sup3; - x"):


![images/Aplikom3%20(2)-061.png](images/Aplikom3%20(2)-061.png)

Label pada sumbu x dan y dapat dibuat vertikal, demikian pula
sumbunya.


\>plot2d("sinc(x)",0,2pi,xl="x",yl=u"x &rarr; sinc(x)",\>vertical):


![images/Aplikom3%20(2)-062.png](images/Aplikom3%20(2)-062.png)

## LaTeX

Anda juga dapat menggambar rumus LaTeX jika sistem LaTeX telah
terpasang. Disarankan memakai MiKTeX. Lokasi program "latex" dan
"dvipng" harus berada pada path sistem, atau LaTeX harus diatur pada
menu opsi.


Perhatikan bahwa penguraian LaTeX berjalan lambat. Jika Anda ingin
memakai LaTeX pada plot animasi, panggil latex() satu kali sebelum
loop dan pakai hasilnya (berupa gambar dalam matriks RGB).


Pada plot berikut, kita memakai LaTeX untuk label sumbu x dan y,
sebuah label, sebuah kotak label, dan judul plot.


\>plot2d("exp(-x)\*sin(x)/x",a=0,b=2pi,c=0,d=1,grid=6,color=blue, ...  
\>     title=latex("\\text{Function $\\Phi$}"), ...  
\>     xl=latex("\\phi"),yl=latex("\\Phi(\\phi)")); ...  
\>   textbox( ...  
\>     latex("\\Phi(\\phi) = e^{-\\phi} \\frac{\\sin(\\phi)}{\\phi}"),x=0.8,y=0.5); ...  
\>   label(latex("\\Phi",color=blue),1,0.4):


![images/Aplikom3%20(2)-063.png](images/Aplikom3%20(2)-063.png)

Sering kali kita menginginkan jarak yang tidak seragam dan label teks
pada sumbu x. Kita dapat memakai xaxis() dan yaxis() seperti yang akan
ditunjukkan nanti.


Cara termudah adalah membuat plot kosong dengan bingkai memakai
grid=4, lalu menambahkan grid dengan ygrid() dan xgrid(). Pada contoh
berikut, kita memakai tiga string LaTeX sebagai label pada sumbu x
dengan xtick().


\>plot2d("sinc(x)",0,2pi,grid=4,<ticks); ...  
\>   ygrid(-2:0.5:2,grid=6); ...  
\>   xgrid([0:2]\*pi,<ticks,grid=6);  ...  
\>   xtick([0,pi,2pi],["0","\\pi","2\\pi"],\>latex):


![images/Aplikom3%20(2)-064.png](images/Aplikom3%20(2)-064.png)

Tentu saja, fungsi juga dapat dipakai.


\>function map f(x) ...


    if x>0 then return x^4
    else return x^2
    endif
    endfunction
</pre>
Parameter "map" membantu agar fungsi dapat dipakai pada vektor. Untuk
plot ini sebenarnya tidak diperlukan. Namun, untuk menunjukkan bahwa
vektorisasi berguna, kita menambahkan beberapa titik penting pada plot
di x=-1, x=0, dan x=1.


Pada plot berikut, kita juga memasukkan kode LaTeX. Kita memakainya
untuk dua label dan sebuah kotak teks. Tentu saja Anda hanya dapat
memakai LaTeX jika LaTeX telah terpasang dengan benar.


\>plot2d("f",-1,1,xl="x",yl="f(x)",grid=6);  ...  
\>   plot2d([-1,0,1],f([-1,0,1]),\>points,\>add); ...  
\>   label(latex("x^3"),0.72,f(0.72)); ...  
\>   label(latex("x^2"),-0.52,f(-0.52),pos="ll"); ...  
\>   textbox( ...  
\>     latex("f(x)=\\begin{cases} x^3 & x\>0 \\\\ x^2 & x \\le 0\\end{cases}"), ...  
\>     x=0.7,y=0.2):


![images/Aplikom3%20(2)-065.png](images/Aplikom3%20(2)-065.png)

## Interaksi Pengguna

Saat menggambar fungsi atau ekspresi, parameter &gt;user memungkinkan
pengguna memperbesar atau memperkecil (zoom) dan menggeser plot dengan
tombol panah atau mouse. Pengguna dapat: - zoom dengan + atau -, -
menggeser plot dengan tombol panah, - memilih jendela plot dengan
mouse, - mengembalikan tampilan dengan tombol spasi, - keluar dengan
return.


Tombol spasi akan mengembalikan plot ke jendela plot semula. Saat
menggambar data, flag &gt;user hanya menunggu penekanan tombol.


Uraian Topik 10: Kurva interaktif adalah plot yang dapat diubah oleh
pengguna saat program berjalan. EMT menyediakan &gt;user (zoom dan
geser), dragpoints() (menggeser titik pada plot), dan dragvalues()
(mengubah nilai parameter dengan slider). Fitur ini membantu
mempelajari pengaruh parameter terhadap bentuk kurva. Catatan:
interaksi hanya dapat dicoba ketika notebook dijalankan di EMT. Pada
berkas PDF hanya gambar hasil akhirnya yang tampil.


\>plot2d({{"x^3-a\*x",a=1}},\>user,title="Press any key!"):


![images/Aplikom3%20(2)-066.png](images/Aplikom3%20(2)-066.png)

\>plot2d("exp(x)\*sin(x)",user=true, ...  
\>     title="+/- or cursor keys (return to exit)"):


![images/Aplikom3%20(2)-067.png](images/Aplikom3%20(2)-067.png)

Berikut ini menunjukkan cara interaksi pengguna yang lebih lanjut
(lihat tutorial pemrograman untuk rinciannya). Fungsi bawaan
mousedrag() menunggu kejadian mouse atau keyboard. Fungsi ini
melaporkan mouse ditekan, mouse digerakkan, atau mouse dilepas, serta
penekanan tombol. Fungsi dragpoints() memanfaatkannya dan membiarkan
pengguna menggeser titik mana pun pada plot.


Pertama-tama kita memerlukan fungsi plot. Sebagai contoh, kita
menginterpolasi 5 titik dengan polinomial. Fungsi tersebut harus
menggambar pada area plot yang tetap.


\>function plotf(xp,yp,select) ...


      d=interp(xp,yp);
      plot2d("interpval(xp,d,x)";d,xp,r=2);
      plot2d(xp,yp,>points,>add);
      if select>0 then
        plot2d(xp[select],yp[select],color=red,>points,>add);
      endif;
      title("Drag one point, or press space or return!");
    endfunction
</pre>
Perhatikan parameter titik koma pada plot2d (d dan xp), yang
diteruskan ke evaluasi fungsi interp(). Tanpa ini, kita harus menulis
terlebih dahulu fungsi plotinterp() yang mengakses nilai-nilainya
secara global.


Sekarang kita bangkitkan beberapa nilai acak dan biarkan pengguna
menggeser titik- titiknya.


\>t=-1:0.5:1; dragpoints("plotf",t,random(size(t))-0.5):


![images/Aplikom3%20(2)-068.png](images/Aplikom3%20(2)-068.png)

Ada pula fungsi yang menggambar fungsi lain bergantung pada vektor
parameter, dan membiarkan pengguna menyesuaikan parameter tersebut.
Pertama-tama kita memerlukan fungsi plot.


\>function plotf([a,b]) := plot2d("exp(a\*x)\*cos(2pi\*b\*x)",0,2pi;a,b);


Kemudian kita memerlukan nama-nama parameter, nilai awal, dan matriks
rentang berukuran nx2, serta (opsional) sebuah baris judul. Ada slider
interaktif yang nilainya dapat diatur pengguna. Fungsi dragvalues()
menyediakannya.


\>dragvalues("plotf",["a","b"],[-1,2],[[-2,2];[1,10]], ...  
\>     heading="Drag these values:",hcolor=black):


![images/Aplikom3%20(2)-069.png](images/Aplikom3%20(2)-069.png)

Nilai yang digeser dapat dibatasi pada bilangan bulat. Sebagai contoh,
kita menulis fungsi plot yang menggambar polinomial Taylor berderajat
n untuk fungsi kosinus.


\>function plotf(n) ...


    plot2d("cos(x)",0,2pi,>square,grid=6);
    plot2d(&"taylor(cos(x),x,0,@n)",color=blue,>add);
    textbox("Taylor polynomial of degree "+n,0.1,0.02,style="t",>left);
    endfunction
</pre>
Sekarang kita biarkan derajat n bervariasi dari 0 sampai 20 dalam 20
langkah. Hasil dragvalues() dipakai untuk menggambar sketsa dengan n
tersebut dan menyisipkan plot ke dalam notebook.


\>nd=dragvalues("plotf","degree",2,[0,20],20,y=0.8, ...  
\>      heading="Drag the value:"); ...  
\>   plotf(nd):


![images/Aplikom3%20(2)-070.png](images/Aplikom3%20(2)-070.png)

Berikut adalah demonstrasi sederhana fungsi tersebut. Pengguna dapat
menggambar di atas jendela plot sehingga meninggalkan jejak titik.


\>function dragtest ...


      plot2d(none,r=1,title="Drag with the mouse, or press any key!");
      start=0;
      repeat
        {flag,m,time}=mousedrag();
        if flag==0 then return; endif;
        if flag==2 then
          hold on; mark(m[1],m[2]); hold off;
        endif;
      end
    endfunction
</pre>
\>dragtest // lihat hasilnya dan cobalah lakukan!


## Gaya Plot 2D

Secara bawaan EMT menghitung tanda sumbu (tick) secara otomatis dan
menambahkan label pada setiap tick. Hal ini dapat diubah dengan
parameter grid. Gaya bawaan sumbu dan label dapat dimodifikasi. Selain
itu, label dan judul dapat ditambahkan secara manual. Untuk kembali ke
gaya bawaan, gunakan reset().


Uraian Topik 8: Ukuran gambar diatur dengan aspect() (rasio lebar
terhadap tinggi), window(), atau fullwindow(). Format atau gaya gambar
diatur dengan parameter grid (jenis grid dan sumbu), frame (bingkai),
style (gaya garis "-", "--", "-.", ... atau gaya titik dan isian), dan
thickness (ketebalan garis). Warna kurva diatur dengan color, yaitu
indeks warna 0..15, konstanta warna (red, blue, green, ...), atau
rgb(r,g,b) dengan r, g, b pada [0,1]. Warna isian diatur dengan
fillcolor. Setelah mengubah pengaturan, gunakan reset() agar kembali
ke nilai bawaan.


\>aspect();

\>figure(3,4); ...  
\>    figure(1); plot2d("x^3-x",grid=0); ... // no grid, frame or axis

\> figure(2); plot2d("x^3-x",grid=1); ... // x-y-axis

\> figure(3); plot2d("x^3-x",grid=2); ... // default ticks

\> figure(4); plot2d("x^3-x",grid=3); ... // x-y- axis with labels inside

\> figure(5); plot2d("x^3-x",grid=4); ... // no ticks, only labels

\> figure(6); plot2d("x^3-x",grid=5); ... // default, but no margin

\> figure(7); plot2d("x^3-x",grid=6); ... // axes only

\> figure(8); plot2d("x^3-x",grid=7); ... // axes only, ticks at axis

\> figure(9); plot2d("x^3-x",grid=8); ... // axes only, finer ticks at axis

\> figure(10); plot2d("x^3-x",grid=9); ... // default, small ticks inside

\> figure(11); plot2d("x^3-x",grid=10); ...// no ticks, axes only

\> figure(0):


![images/Aplikom3%20(2)-071.png](images/Aplikom3%20(2)-071.png)

Parameter &lt;frame mematikan bingkai, dan framecolor=blue mengatur warna
bingkai menjadi biru. Jika Anda menginginkan tick sendiri, Anda dapat
memakai style=0, lalu menambahkan semuanya kemudian.


\>aspect(1.5); 

\>plot2d("x^3-x",grid=0); // plot

\>frame; xgrid([-1,0,1]); ygrid(0): // add frame and grid


![images/Aplikom3%20(2)-072.png](images/Aplikom3%20(2)-072.png)

Untuk judul plot dan label sumbu, lihat contoh berikut.


\>plot2d("exp(x)",-1,1);

\>textcolor(black); // set the text color to black

\>title(latex("y=e^x")); // title above the plot

\>xlabel(latex("x")); // "x" for x-axis

\>ylabel(latex("y"),\>vertical); // vertical "y" for y-axis

\>label(latex("(0,1)"),0,1,color=blue): // label a point


![images/Aplikom3%20(2)-073.png](images/Aplikom3%20(2)-073.png)

Sumbu dapat digambar secara terpisah dengan xaxis() dan yaxis().


\>plot2d("x^3-x",<grid,<frame);

\>xaxis(0,xx=-2:1,style="-\>"); yaxis(0,yy=-5:5,style="-\>"):


![images/Aplikom3%20(2)-074.png](images/Aplikom3%20(2)-074.png)

Teks pada plot dapat diatur dengan label(). Pada contoh berikut, "lc"
berarti lower center (bawah tengah). Parameter ini mengatur posisi
label relatif terhadap koordinat plot.


\>function f(x) &= x^3-x


    
                                     3
                                    x  - x
    

\>plot2d(f,-1,1,\>square);

\>x0=fmin(f,0,1); // compute point of minimum

\>label("Rel. Min.",x0,f(x0),pos="lc"): // add a label there


![images/Aplikom3%20(2)-075.png](images/Aplikom3%20(2)-075.png)

Tersedia juga kotak teks.


\>plot2d(&f(x),-1,1,-2,2); // function

\>plot2d(&diff(f(x),x),\>add,style="--",color=red); // derivative

\>labelbox(["f","f'"],["-","--"],[black,red]): // label box


![images/Aplikom3%20(2)-076.png](images/Aplikom3%20(2)-076.png)

\>plot2d(["exp(x)","1+x"],color=[black,blue],style=["-","-.-"]):


![images/Aplikom3%20(2)-077.png](images/Aplikom3%20(2)-077.png)

\>gridstyle("-\>",color=gray,textcolor=gray,framecolor=gray);  ...  
\>    plot2d("x^3-x",grid=1);   ...  
\>    settitle("y=x^3-x",color=black); ...  
\>    label("x",2,0,pos="bc",color=gray);  ...  
\>    label("y",0,6,pos="cl",color=gray); ...  
\>    reset():


![images/Aplikom3%20(2)-078.png](images/Aplikom3%20(2)-078.png)

Untuk kendali yang lebih besar, sumbu x dan sumbu y dapat dibuat
secara manual. Perintah fullwindow() memperluas jendela plot karena
kita tidak lagi memerlukan ruang untuk label di luar jendela plot.
Gunakan shrinkwindow() atau reset() untuk mengembalikan ke pengaturan
bawaan.


\>fullwindow; ...  
\>    gridstyle(color=darkgray,textcolor=darkgray); ...  
\>    plot2d(["2^x","1","2^(-x)"],a=-2,b=2,c=0,d=4,<grid,color=4:6,<frame); ...  
\>    xaxis(0,-2:1,style="-\>"); xaxis(0,2,"x",<axis); ...  
\>    yaxis(0,4,"y",style="-\>"); ...  
\>    yaxis(-2,1:4,\>left); ...  
\>    yaxis(2,2^(-2:2),style=".",<left); ...  
\>    labelbox(["2^x","1","2^-x"],colors=4:6,x=0.8,y=0.2); ...  
\>    reset:


![images/Aplikom3%20(2)-079.png](images/Aplikom3%20(2)-079.png)

Berikut contoh lain, yang memakai string Unicode dan sumbu di luar
area plot.


\>aspect(1.5); 

\>plot2d(["sin(x)","cos(x)"],0,2pi,color=[red,green],<grid,<frame); ...  
\>    xaxis(-1.1,(0:2)\*pi,xt=["0",u"&pi;",u"2&pi;"],style="-",\>ticks,\>zero);  ...  
\>    xgrid((0:0.5:2)\*pi,<ticks); ...  
\>    yaxis(-0.1\*pi,-1:0.2:1,style="-",\>zero,\>grid); ...  
\>    labelbox(["sin","cos"],colors=[red,green],x=0.5,y=0.2,\>left); ...  
\>    xlabel(u"&phi;"); ylabel(u"f(&phi;)"):


![images/Aplikom3%20(2)-080.png](images/Aplikom3%20(2)-080.png)

# Plot Data 2D

Jika x dan y adalah vektor data, data tersebut dipakai sebagai
koordinat x dan y dari sebuah kurva. Dalam hal ini, a, b, c, d, atau
jari-jari r dapat ditentukan, atau jendela plot menyesuaikan diri
secara otomatis dengan data. Alternatifnya, &gt;square dapat dipakai
untuk mempertahankan rasio persegi.


Menggambar sebuah ekspresi hanyalah singkatan dari plot data. Untuk
plot data, diperlukan satu atau lebih baris nilai x dan satu atau
lebih baris nilai y. Dari rentang dan nilai x, fungsi plot2d
menghitung data yang akan digambar, secara bawaan dengan evaluasi
adaptif. Untuk plot titik gunakan "&gt;points", untuk campuran garis dan
titik gunakan "&gt;addpoints".


Namun Anda juga dapat memasukkan data secara langsung. - Gunakan
vektor baris untuk x dan y untuk satu fungsi. - Matriks x dan y
digambar baris demi baris. Berikut contoh dengan satu baris untuk x
dan y.


\>x=-10:0.1:10; y=exp(-x^2)\*x; plot2d(x,y):


![images/Aplikom3%20(2)-081.png](images/Aplikom3%20(2)-081.png)

Data juga dapat digambar sebagai titik. Gunakan points=true untuk itu.
Plot ini bekerja seperti poligon, tetapi hanya menggambar
sudut-sudutnya. - style="...": pilih dari "[]", "&lt;&gt;", "o", ".", "..",
"+", "*", "[]#", "&lt;&gt;#", "o#",   "..#", "#", "|".


Untuk menggambar himpunan titik, gunakan &gt;points. Jika color berupa
vektor warna, setiap titik mendapat warna yang berbeda. Untuk matriks
koordinat dan vektor kolom, warna berlaku untuk baris-baris matriks.
Parameter &gt;addpoints menambahkan titik pada ruas garis untuk plot
data.


\>xdata=[1,1.5,2.5,3,4]; ydata=[3,3.1,2.8,2.9,2.7]; // data

\>plot2d(xdata,ydata,a=0.5,b=4.5,c=2.5,d=3.5,style="."); // lines

\>plot2d(xdata,ydata,\>points,\>add,style="o"): // add points


![images/Aplikom3%20(2)-082.png](images/Aplikom3%20(2)-082.png)

\>p=polyfit(xdata,ydata,1); // get regression line

\>plot2d("polyval(p,x)",\>add,color=red): // add plot of line


![images/Aplikom3%20(2)-083.png](images/Aplikom3%20(2)-083.png)

# Menggambar Daerah Yang Dibatasi Kurva

Plot data sebenarnya adalah poligon. Kita juga dapat menggambar kurva
atau kurva yang berisi (terarsir). - filled=true mengisi plot. -
style="...": pilih dari "#", "/", "\", "\/". - fillcolor: warna isian
(lihat warna yang tersedia di atas).


Warna isian ditentukan oleh argumen "fillcolor", dan opsi &lt;outline
mencegah penggambaran batas untuk semua gaya selain gaya bawaan.


Uraian Topik 14: Daerah yang dibatasi oleh beberapa kurva digambar
dengan membentuk poligon tertutup, lalu mengisinya dengan opsi
&gt;filled. Untuk daerah di antara dua grafik fungsi, yaitu y=f(x) di
bagian bawah dan y=g(x) di bagian atas pada interval [a,b], poligonnya
dibentuk dengan menelusuri kurva bawah dari a ke b, kemudian kurva
atas dari b kembali ke a. Daerah juga dapat didefinisikan secara
implisit memakai level=[batas bawah; batas atas] pada plot2d. Luas
daerah dihitung dengan integral tentu, yaitu luas = integral dari a
sampai b untuk (g(x)-f(x)) dx. Contoh soal tambahan ada pada bagian
"Contoh Soal dan Penyelesaian dengan EMT".


\>t=linspace(0,2pi,1000); // parameter for curve

\>x=sin(t)\*exp(t/pi); y=cos(t)\*exp(t/pi); // x(t) and y(t)

\>figure(1,2); aspect(16/9)

\>figure(1); plot2d(x,y,r=10); // plot curve

\>figure(2); plot2d(x,y,r=10,\>filled,style="/",fillcolor=red); // fill curve

\>figure(0):


![images/Aplikom3%20(2)-084.png](images/Aplikom3%20(2)-084.png)

## Topik 15: Menggambar Segi Banyak Uraian Topik 15: Segi banyak

(poligon) adalah bangun datar tertutup yang dibatasi oleh ruas-ruas
garis lurus. Segi-n beraturan memiliki n sisi yang sama panjang dan n
sudut yang sama besar. Titik-titik sudutnya terletak pada sebuah
lingkaran berjari-jari R, yaitu (R cos t, R sin t) dengan t = 2*pi*k/n
untuk k=0,1,...,n. Di EMT, poligon digambar dengan plot2d(x,y), dengan
x dan y adalah koordinat titik-titik sudut. Titik pertama diulang pada
akhir daftar agar poligon tertutup. Opsi &gt;filled mengisi poligon
dengan warna atau pola. Luas segi-n beraturan dengan jari-jari R
adalah (n/2)*R^2*sin(2*pi/n).


Pada contoh berikut, kita menggambar sebuah elips berisi dan dua segi
enam berisi memakai kurva tertutup dengan 6 titik dengan gaya isian
yang berbeda.


Catatan tambahan: linspace(0,2pi,6) menghasilkan 6 titik, tetapi titik
pertama (t=0) dan titik terakhir (t=2pi) berimpit. Jadi hanya ada 5
titik sudut yang berbeda, dan bangun yang terbentuk sebenarnya berupa
segi lima. Untuk segi-n, gunakan linspace(0,2pi,n+1).


\>x=linspace(0,2pi,1000); plot2d(sin(x),cos(x)\*0.5,r=1,\>filled,style="/"):


![images/Aplikom3%20(2)-085.png](images/Aplikom3%20(2)-085.png)

\>t=linspace(0,2pi,6); ...  
\>   plot2d(cos(t),sin(t),\>filled,style="/",fillcolor=red,r=1.2):


![images/Aplikom3%20(2)-086.png](images/Aplikom3%20(2)-086.png)

\>t=linspace(0,2pi,6); plot2d(cos(t),sin(t),\>filled,style="#"):


![images/Aplikom3%20(2)-087.png](images/Aplikom3%20(2)-087.png)

Contoh lain adalah segi tujuh, yang kita buat dengan 7 titik pada
lingkaran satuan.


Catatan tambahan: sesuai catatan di atas, linspace(0,2pi,7) memberikan
6 titik sudut yang berbeda sehingga bangun yang terbentuk adalah segi
enam. Untuk segi tujuh, gunakan linspace(0,2pi,8).


\>t=linspace(0,2pi,7);  ...  
\>    plot2d(cos(t),sin(t),r=1,\>filled,style="/",fillcolor=red):


![images/Aplikom3%20(2)-088.png](images/Aplikom3%20(2)-088.png)

Berikut adalah himpunan titik yang nilai maksimum dari empat kondisi
linearnya kurang dari atau sama dengan 3. Artinya A[k].v&lt;=3 untuk
semua baris A. Agar sudut-sudutnya tampak bagus, kita memakai n yang
relatif besar.


\>A=[2,1;1,2;-1,0;0,-1];

\>function f(x,y) := max([x,y].A');

\>plot2d("f",r=4,level=[0;3],color=green,n=111):


![images/Aplikom3%20(2)-089.png](images/Aplikom3%20(2)-089.png)

Inti dari bahasa matriks adalah memungkinkan pembuatan tabel fungsi
dengan mudah.


\>t=linspace(0,2pi,1000); x=cos(3\*t); y=sin(4\*t);


Kita sekarang memiliki vektor x dan y. Fungsi plot2d() dapat
menggambar nilai-nilai ini sebagai kurva yang menghubungkan
titik-titik tersebut. Plot dapat diarsir. Dalam hal ini, hasilnya
bagus karena aturan lilitan (winding rule) yang dipakai untuk
pengisian.


\>plot2d(x,y,<grid,<frame,\>filled):


![images/Aplikom3%20(2)-090.png](images/Aplikom3%20(2)-090.png)

Vektor interval digambar terhadap nilai x sebagai daerah berisi di
antara nilai bawah dan nilai atas interval. Hal ini berguna untuk
menggambar galat perhitungan, tetapi juga dapat dipakai untuk galat
statistik.


\>t=0:0.1:1; ...  
\>    plot2d(t,interval(t-random(size(t)),t+random(size(t))),style="|");  ...  
\>    plot2d(t,t,add=true):


![images/Aplikom3%20(2)-091.png](images/Aplikom3%20(2)-091.png)

Jika x adalah vektor terurut dan y adalah vektor interval, plot2d akan
menggambar rentang interval yang terisi pada bidang. Gaya isian sama
dengan gaya poligon.


\>t=-1:0.01:1; x=~t-0.01,t+0.01~; y=x^3-x;

\>plot2d(t,y):


![images/Aplikom3%20(2)-092.png](images/Aplikom3%20(2)-092.png)

Daerah nilai suatu fungsi tertentu dapat diarsir. Untuk itu, level
harus berupa matriks 2xn. Baris pertama adalah batas bawah dan baris
kedua berisi batas atas.


\>expr := "2\*x^2+x\*y+3\*y^4+y"; // define an expression f(x,y)

\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


![images/Aplikom3%20(2)-093.png](images/Aplikom3%20(2)-093.png)

Kita juga dapat mengarsir rentang nilai seperti pada rumus di atas.


\>plot2d("(x^2+y^2)^2-x^2+y^2",r=1.2,level=[-1;0],style="/"):


![images/Aplikom3%20(2)-094.png](images/Aplikom3%20(2)-094.png)

\>plot2d("cos(x)","sin(x)^3",xmin=0,xmax=2pi,\>filled,style="/"):


![images/Aplikom3%20(2)-095.png](images/Aplikom3%20(2)-095.png)

# Grafik Fungsi Parametrik

(Fungsi Parametrik): Nilai-nilai x tidak harus terurut. Pasangan (x,y)
sekadar menggambarkan sebuah kurva. Jika x terurut, kurva tersebut
adalah grafik sebuah fungsi. Pada contoh berikut, kita menggambar
spiral gamma(t) = t*(cos(2*pi*t), sin(2*pi*t)) seperti rumus di atas.
Kita memerlukan sangat banyak titik agar tampak mulus, atau memakai
fungsi adaptive() untuk mengevaluasi ekspresi (lihat fungsi adaptive()
untuk rincian lebih lanjut).


Uraian Topik 11: Kurva parametrik dinyatakan oleh pasangan fungsi
x=x(t) dan y=y(t) dengan parameter t pada suatu interval. Contohnya
lingkaran (x=r cos t, y=r sin t), elips (x=a cos t, y=b sin t), dan
sikloid (x=t-sin t, y=1-cos t). Kurva dalam koordinat kutub r=r(t)
diubah menjadi bentuk parametrik x=r(t) cos t, y=r(t) sin t. Di EMT
ada dua cara. Pertama, buat vektor parameter t=linspace(t0,t1,n),
hitung vektor x dan y, lalu panggil plot2d(x,y). Kedua, tulis dua
ekspresi string dalam x sebagai parameter, yaitu
plot2d("x(t)","y(t)",xmin=..,xmax=..).


\>t=linspace(0,1,1000); ...  
\>   plot2d(t\*cos(2\*pi\*t),t\*sin(2\*pi\*t),r=1):


![images/Aplikom3%20(2)-096.png](images/Aplikom3%20(2)-096.png)

Alternatifnya, dua ekspresi dapat dipakai untuk menggambar kurva.
Perintah berikut menggambar kurva yang sama seperti di atas.


\>plot2d("x\*cos(2\*pi\*x)","x\*sin(2\*pi\*x)",xmin=0,xmax=1,r=1):


![images/Aplikom3%20(2)-097.png](images/Aplikom3%20(2)-097.png)

\>t=linspace(0,1,1000); r=exp(-t); x=r\*cos(2pi\*t); y=r\*sin(2pi\*t);

\>plot2d(x,y,r=1):


![images/Aplikom3%20(2)-098.png](images/Aplikom3%20(2)-098.png)

Pada contoh berikut, kita menggambar kurva gamma(t) = (r(t) cos t,
r(t) sin t) dengan r(t) = 1 + sin(3t)/2, seperti rumus di atas.


\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t); ...  
\>   plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5):


![images/Aplikom3%20(2)-099.png](images/Aplikom3%20(2)-099.png)

# Menggambar Grafik Bilangan Kompleks

(Grafik Bilangan Kompleks): Larik bilangan kompleks juga dapat
digambar. Titik-titik kisi akan dihubungkan. Jika jumlah garis kisi
ditentukan (atau vektor 1x2 jumlah garis kisi) pada argumen cgrid,
hanya garis kisi sebanyak itu yang terlihat. Matriks bilangan kompleks
otomatis digambar sebagai kisi pada bidang kompleks.


Pada contoh berikut, kita menggambar bayangan lingkaran satuan di
bawah fungsi eksponensial. Parameter cgrid menyembunyikan sebagian
kurva kisi.


Uraian Topik 13: Bilangan kompleks z=x+iy digambar sebagai titik (x,y)
pada bidang kompleks, dengan sumbu mendatar sebagai bagian real dan
sumbu tegak sebagai bagian imajiner. Vektor bilangan kompleks digambar
sebagai kurva, misalnya lingkaran satuan exp(i t) untuk t pada
[0,2pi]. Matriks bilangan kompleks digambar sebagai kisi sehingga
transformasi w=f(z), misalnya z^2 atau exp(z), dapat divisualisasikan
sebagai bayangan kisi. Fungsi re(z) dan im(z) mengambil bagian real
dan bagian imajiner.


\>aspect(); r=linspace(0,1,50); a=linspace(0,2pi,80)'; z=r\*exp(I\*a);...  
\>   plot2d(z,a=-1.25,b=1.25,c=-1.25,d=1.25,cgrid=10):


![images/Aplikom3%20(2)-100.png](images/Aplikom3%20(2)-100.png)

\>aspect(1.25); r=linspace(0,1,50); a=linspace(0,2pi,200)'; z=r\*exp(I\*a);

\>plot2d(exp(z),cgrid=[40,10]):


![images/Aplikom3%20(2)-101.png](images/Aplikom3%20(2)-101.png)

\>r=linspace(0,1,10); a=linspace(0,2pi,40)'; z=r\*exp(I\*a);

\>plot2d(exp(z),\>points,\>add):


![images/Aplikom3%20(2)-102.png](images/Aplikom3%20(2)-102.png)

Vektor bilangan kompleks otomatis digambar sebagai kurva pada bidang
kompleks dengan bagian real dan bagian imajinernya. Pada contoh di
atas, kita menggambar lingkaran satuan gamma(t)=e^(it). Perintah di
bawah menggambar kurva exp(I*t)+exp(4*I*t), yaitu jumlah dua eksponen
kompleks.


\>t=linspace(0,2pi,1000); ...  
\>   plot2d(exp(I\*t)+exp(4\*I\*t),r=2):


![images/Aplikom3%20(2)-103.png](images/Aplikom3%20(2)-103.png)

# Plot Statistik

Ada banyak fungsi yang khusus dipakai untuk plot statistik. Salah satu
yang sering dipakai adalah plot kolom (column plot). Jumlah kumulatif
dari nilai-nilai berdistribusi normal 0-1 menghasilkan jalan acak
(random walk).


\>plot2d(cumsum(randnormal(1,1000))):


![images/Aplikom3%20(2)-104.png](images/Aplikom3%20(2)-104.png)

Memakai dua baris menampilkan jalan acak dua dimensi.


\>X=cumsum(randnormal(2,1000)); plot2d(X[1],X[2]):


![images/Aplikom3%20(2)-105.png](images/Aplikom3%20(2)-105.png)

\>columnsplot(cumsum(random(10)),style="/",color=blue):


![images/Aplikom3%20(2)-106.png](images/Aplikom3%20(2)-106.png)

Plot kolom juga dapat menampilkan string sebagai label.


\>months=["Jan","Feb","Mar","Apr","May","Jun", ...  
\>     "Jul","Aug","Sep","Oct","Nov","Dec"];

\>values=[10,12,12,18,22,28,30,26,22,18,12,8];

\>columnsplot(values,lab=months,color=red,style="-");

\>title("Temperature"):


![images/Aplikom3%20(2)-107.png](images/Aplikom3%20(2)-107.png)

\>k=0:10;

\>plot2d(k,bin(10,k),\>bar):


![images/Aplikom3%20(2)-108.png](images/Aplikom3%20(2)-108.png)

\>plot2d(k,bin(10,k)); plot2d(k,bin(10,k),\>points,\>add):


![images/Aplikom3%20(2)-109.png](images/Aplikom3%20(2)-109.png)

\>plot2d(normal(1000),normal(1000),\>points,grid=6,style=".."):


![images/Aplikom3%20(2)-110.png](images/Aplikom3%20(2)-110.png)

\>plot2d(normal(1,1000),\>distribution,style="O"):


![images/Aplikom3%20(2)-111.png](images/Aplikom3%20(2)-111.png)

\>plot2d("qnormal",0,5;2.5,0.5,\>filled):


![images/Aplikom3%20(2)-112.png](images/Aplikom3%20(2)-112.png)

Untuk menggambar distribusi statistik hasil percobaan, Anda dapat
memakai distribution=n pada plot2d.


\>w=randexponential(1,1000); // exponential distribution

\>plot2d(w,\>distribution): // or distribution=n with n intervals


![images/Aplikom3%20(2)-113.png](images/Aplikom3%20(2)-113.png)

Atau Anda dapat menghitung distribusi dari data, lalu menggambar
hasilnya dengan &gt;bar pada plot2d, atau dengan plot kolom.


\>w=normal(1000); // 0-1-normal distribution

\>{x,y}=histo(w,10,v=[-6,-4,-2,-1,0,1,2,4,6]); // interval bounds v

\>plot2d(x,y,\>bar):


![images/Aplikom3%20(2)-114.png](images/Aplikom3%20(2)-114.png)

Fungsi statplot() mengatur gaya dengan sebuah string sederhana.


\>statplot(1:10,cumsum(random(10)),"b"):


![images/Aplikom3%20(2)-115.png](images/Aplikom3%20(2)-115.png)

\>n=10; i=0:n; ...  
\>   plot2d(i,bin(n,i)/2^n,a=0,b=10,c=0,d=0.3); ...  
\>   plot2d(i,bin(n,i)/2^n,points=true,style="ow",add=true,color=blue):


![images/Aplikom3%20(2)-116.png](images/Aplikom3%20(2)-116.png)

Selain itu, data dapat digambar sebagai batang. Dalam hal ini, x harus
terurut dan satu elemen lebih panjang daripada y. Batang membentang
dari x[i] sampai x[i+1] dengan nilai y[i]. Jika x berukuran sama
dengan y, x akan diperpanjang satu elemen dengan jarak terakhir. Gaya
isian dapat dipakai seperti di atas.


\>n=10; k=bin(n,0:n); ...  
\>   plot2d(-0.5:n+0.5,k,bar=true,fillcolor=lightgray):


![images/Aplikom3%20(2)-117.png](images/Aplikom3%20(2)-117.png)

Data untuk plot batang (bar=1) dan histogram (histogram=1) dapat
diberikan secara eksplisit pada xv dan yv, atau dihitung dari
distribusi empiris pada xv dengan &gt;distribution (atau distribution=n).
Histogram dari nilai xv dihitung otomatis dengan &gt;histogram. Jika
&gt;even ditentukan, nilai xv dihitung pada interval bilangan bulat.


\>plot2d(normal(10000),distribution=50):


![images/Aplikom3%20(2)-118.png](images/Aplikom3%20(2)-118.png)

\>k=0:10; m=bin(10,k); x=(0:11)-0.5; plot2d(x,m,\>bar):


![images/Aplikom3%20(2)-119.png](images/Aplikom3%20(2)-119.png)

\>columnsplot(m,k):


![images/Aplikom3%20(2)-120.png](images/Aplikom3%20(2)-120.png)

\>plot2d(random(600)\*6,histogram=6):


![images/Aplikom3%20(2)-121.png](images/Aplikom3%20(2)-121.png)

Untuk distribusi, ada parameter distribution=n yang menghitung nilai
secara otomatis dan menampilkan distribusi relatif dengan n
subinterval.


\>plot2d(normal(1,1000),distribution=10,style="\\/"):


![images/Aplikom3%20(2)-122.png](images/Aplikom3%20(2)-122.png)

Dengan parameter even=true, interval bilangan bulat dipakai.


\>plot2d(intrandom(1,1000,10),distribution=10,even=true):


![images/Aplikom3%20(2)-123.png](images/Aplikom3%20(2)-123.png)

Perhatikan bahwa ada banyak plot statistik yang mungkin berguna. Lihat
tutorial tentang statistik.


\>columnsplot(getmultiplicities(1:6,intrandom(1,6000,6))):


![images/Aplikom3%20(2)-124.png](images/Aplikom3%20(2)-124.png)

\>plot2d(normal(1,1000),\>distribution); ...  
\>     plot2d("qnormal(x)",color=red,thickness=2,\>add):


![images/Aplikom3%20(2)-125.png](images/Aplikom3%20(2)-125.png)

Ada pula banyak plot khusus untuk statistik. Boxplot menunjukkan
kuartil dari distribusi ini beserta banyak pencilan. Menurut definisi,
pencilan pada boxplot adalah data yang melebihi 1,5 kali jangkauan 50%
tengah dari plot.


\>M=normal(5,1000); boxplot(quartiles(M)):


![images/Aplikom3%20(2)-126.png](images/Aplikom3%20(2)-126.png)

# Fungsi Implisit

Plot implisit menampilkan garis level yang memenuhi f(x,y)=level,
dengan "level" dapat berupa nilai tunggal atau vektor nilai. Jika
level="auto", akan ada nc garis level yang tersebar merata antara
minimum dan maksimum fungsi. Warna yang lebih gelap atau lebih terang
dapat ditambahkan dengan &gt;hue untuk menunjukkan nilai fungsi. Untuk
fungsi implisit, xv harus berupa fungsi atau ekspresi dalam parameter
x dan y, atau alternatifnya xv dapat berupa matriks nilai.


Euler dapat menandai garis level f(x,y)=c dari fungsi apa pun. Untuk
menggambar himpunan f(x,y)=c untuk satu atau lebih konstanta c, Anda
dapat memakai plot2d() dengan plot implisitnya pada bidang. Parameter
untuk c adalah level=c, dengan c dapat berupa vektor garis level.
Selain itu, skema warna dapat digambar di latar belakang untuk
menunjukkan nilai fungsi pada setiap titik. Parameter "n" menentukan
kehalusan plot.


Uraian Topik 12: Kurva implisit adalah kurva yang dinyatakan oleh
persamaan F(x,y)=0 (atau F(x,y)=c) tanpa perlu diselesaikan menjadi
y=f(x). Contohnya lingkaran x^2+y^2=r^2, elips x^2/a^2+y^2/b^2=1, dan
hiperbola x^2/a^2-y^2/b^2=1. Di EMT, tulis F(x,y) sebagai ekspresi
dalam x dan y, lalu gunakan parameter level=c, misalnya
plot2d("x^2+y^2-4",r=3,level=0). Parameter n mengatur kehalusan kurva,
dan &gt;hue memberi warna latar sesuai nilai fungsi.


\>aspect(1.5); 

\>plot2d("x^2+y^2-x\*y-x",r=1.5,level=0,contourcolor=red):


![images/Aplikom3%20(2)-127.png](images/Aplikom3%20(2)-127.png)

\>expr := "2\*x^2+x\*y+3\*y^4+y"; // define an expression f(x,y)

\>plot2d(expr,level=0): // Solutions of f(x,y)=0


![images/Aplikom3%20(2)-128.png](images/Aplikom3%20(2)-128.png)

\>plot2d(expr,level=0:0.5:20,\>hue,contourcolor=white,n=200): // nice


![images/Aplikom3%20(2)-129.png](images/Aplikom3%20(2)-129.png)

\>plot2d(expr,level=0:0.5:20,\>hue,\>spectral,n=200,grid=4): // nicer


![images/Aplikom3%20(2)-130.png](images/Aplikom3%20(2)-130.png)

Hal ini juga berlaku untuk plot data. Namun Anda harus menentukan
rentang untuk label sumbu.


\>x=-2:0.05:1; y=x'; z=expr(x,y);

\>plot2d(z,level=0,a=-1,b=2,c=-2,d=1,\>hue):


![images/Aplikom3%20(2)-131.png](images/Aplikom3%20(2)-131.png)

\>plot2d("x^3-y^2",\>contour,\>hue,\>spectral):


![images/Aplikom3%20(2)-132.png](images/Aplikom3%20(2)-132.png)

\>plot2d("x^3-y^2",level=0,contourwidth=3,\>add,contourcolor=red):


![images/Aplikom3%20(2)-133.png](images/Aplikom3%20(2)-133.png)

\>z=z+normal(size(z))\*0.2;

\>plot2d(z,level=0.5,a=-1,b=2,c=-2,d=1):


![images/Aplikom3%20(2)-134.png](images/Aplikom3%20(2)-134.png)

\>plot2d(expr,level=[0:0.2:5;0.05:0.2:5.05],color=lightgray):


![images/Aplikom3%20(2)-135.png](images/Aplikom3%20(2)-135.png)

\>plot2d("x^2+y^3+x\*y",level=1,r=4,n=100):


![images/Aplikom3%20(2)-136.png](images/Aplikom3%20(2)-136.png)

\>plot2d("x^2+2\*y^2-x\*y",level=0:0.1:10,n=100,contourcolor=white,\>hue):


![images/Aplikom3%20(2)-137.png](images/Aplikom3%20(2)-137.png)

Himpunan a &lt;= f(x,y) &lt;= b juga dapat diarsir dengan rentang level.
Daerah nilai suatu fungsi tertentu dapat diarsir. Untuk itu, level
harus berupa matriks 2xn. Baris pertama adalah batas bawah dan baris
kedua berisi batas atas.


\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


![images/Aplikom3%20(2)-138.png](images/Aplikom3%20(2)-138.png)

Plot implisit juga dapat menampilkan rentang level. Dalam hal ini,
level harus berupa matriks 2xn berisi interval level, dengan baris
pertama berisi awal dan baris kedua berisi akhir setiap interval.
Alternatifnya, vektor baris sederhana dapat dipakai untuk level, dan
parameter dl memperluas nilai-nilai level menjadi interval.


\>plot2d("x^4+y^4",r=1.5,level=[0;1],color=blue,style="/"):


![images/Aplikom3%20(2)-139.png](images/Aplikom3%20(2)-139.png)

\>plot2d("x^2+y^3+x\*y",level=[0,2,4;1,3,5],style="/",r=2,n=100):


![images/Aplikom3%20(2)-140.png](images/Aplikom3%20(2)-140.png)

\>plot2d("x^2+y^3+x\*y",level=-10:20,r=2,style="-",dl=0.1,n=100):


![images/Aplikom3%20(2)-141.png](images/Aplikom3%20(2)-141.png)

\>plot2d("sin(x)\*cos(y)",r=pi,\>hue,\>levels,n=100):


![images/Aplikom3%20(2)-142.png](images/Aplikom3%20(2)-142.png)

Kita juga dapat menandai suatu daerah a &lt;= f(x,y) &lt;= b. Hal ini
dilakukan dengan menambahkan level yang memiliki dua baris.


\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>     style="#",color=red,<outline, ...  
\>     level=[-2;0],n=100):


![images/Aplikom3%20(2)-143.png](images/Aplikom3%20(2)-143.png)

Level tertentu dapat ditentukan. Misalnya, kita dapat menggambar
penyelesaian persamaan x^3 - x*y + x^2*y^2 = 6 seperti rumus di atas.
(Catatan: pada perintah di bawah, level yang dipakai adalah level=1.)


\>plot2d("x^3-x\*y+x^2\*y^2",r=6,level=1,n=100):


![images/Aplikom3%20(2)-144.png](images/Aplikom3%20(2)-144.png)

\>function starplot1 (v, style="/", color=green, lab=none) ...


      if !holding() then clg; endif;
      w=window(); window(0,0,1024,1024);
      h=holding(1);
      r=max(abs(v))*1.2;
      setplot(-r,r,-r,r);
      n=cols(v); t=linspace(0,2pi,n);
      v=v|v[1]; c=v*cos(t); s=v*sin(t);
      cl=barcolor(color); st=barstyle(style);
      loop 1 to n
        polygon([0,c[#],c[#+1]],[0,s[#],s[#+1]],1);
        if lab!=none then
          rlab=v[#]+r*0.1;
          {col,row}=toscreen(cos(t[#])*rlab,sin(t[#])*rlab);
          ctext(""+lab[#],col,row-textheight()/2);
        endif;
      end;
      barcolor(cl); barstyle(st);
      holding(h);
      window(w);
    endfunction
</pre>
Di sini tidak ada grid maupun tick sumbu. Selain itu, kita memakai
seluruh jendela untuk plot. Kita memanggil reset sebelum menguji plot
ini untuk mengembalikan pengaturan grafik bawaan. Hal ini tidak perlu
dilakukan jika Anda yakin plot Anda berfungsi.


\>reset; starplot1(normal(1,10)+5,color=red,lab=1:10):


![images/Aplikom3%20(2)-145.png](images/Aplikom3%20(2)-145.png)

Kadang-kadang Anda ingin menggambar sesuatu yang hampir bisa dilakukan
oleh plot2d tetapi ternyata tidak bisa. Pada fungsi berikut, kita
membuat plot impuls logaritmik. Fungsi plot2d dapat membuat plot
logaritmik, tetapi tidak untuk batang impuls.


\>function logimpulseplot1 (x,y) ...


      {x0,y0}=makeimpulse(x,log(y)/log(10));
      plot2d(x0,y0,>bar,grid=0);
      h=holding(1);
      frame();
      xgrid(ticks(x));
      p=plot();
      for i=-10 to 10;
        if i<=p[4] and i>=p[3] then
           ygrid(i,yt="10^"+i);
        endif;
      end;
      holding(h);
    endfunction
</pre>
Mari kita uji dengan nilai-nilai yang berdistribusi eksponensial.


\>aspect(1.5); x=1:10; y=-log(random(size(x)))\*200; ...  
\>   logimpulseplot1(x,y):


![images/Aplikom3%20(2)-146.png](images/Aplikom3%20(2)-146.png)

Mari kita membuat animasi kurva 2D memakai plot langsung. Perintah
plot(x,y) hanya menggambar kurva ke dalam jendela plot. Perintah
setplot(a,b,c,d) mengatur jendela tersebut. Fungsi wait(0) memaksa
plot muncul pada jendela grafik. Jika tidak, penggambaran ulang
terjadi pada selang waktu yang jarang.


\>function animliss (n,m) ...


    t=linspace(0,2pi,500);
    f=0;
    c=framecolor(0);
    l=linewidth(2);
    setplot(-1,1,-1,1);
    repeat
      clg;
      plot(sin(n*t),cos(m*t+f));
      wait(0);
      if testkey() then break; endif;
      f=f+0.02;
    end;
    framecolor(c);
    linewidth(l);
    endfunction
</pre>
Tekan sembarang tombol untuk menghentikan animasi ini.


\>animliss(2,3); // lihat hasilnya, jika sudah puas, tekan ENTER


# Plot Logaritmik

EMT memakai parameter "logplot" untuk skala logaritmik. Plot
logaritmik dapat dibuat dengan skala logaritmik pada y dengan
logplot=1, dengan skala logaritmik pada x dan y dengan logplot=2, atau
dengan skala logaritmik pada x dengan logplot=3. - logplot=1: y
logaritmik - logplot=2: x-y logaritmik - logplot=3: x logaritmik


\>plot2d("exp(x^3-x)\*x^2",1,5,logplot=1):


![images/Aplikom3%20(2)-147.png](images/Aplikom3%20(2)-147.png)

\>plot2d("exp(x+sin(x))",0,100,logplot=1):


![images/Aplikom3%20(2)-148.png](images/Aplikom3%20(2)-148.png)

\>plot2d("exp(x+sin(x))",10,100,logplot=2):


![images/Aplikom3%20(2)-149.png](images/Aplikom3%20(2)-149.png)

\>plot2d("gamma(x)",1,10,logplot=1):


![images/Aplikom3%20(2)-150.png](images/Aplikom3%20(2)-150.png)

\>plot2d("log(x\*(2+sin(x/100)))",10,1000,logplot=3):


![images/Aplikom3%20(2)-151.png](images/Aplikom3%20(2)-151.png)

Hal ini juga berlaku untuk plot data.


\>x=10^(1:20); y=x^2-x;

\>plot2d(x,y,logplot=2):


![images/Aplikom3%20(2)-152.png](images/Aplikom3%20(2)-152.png)

# Contoh Soal dan Penyelesaian dengan EMT (Aljabar, Kalkulus, dan

Trigonometri) Bagian ini memuat contoh soal tambahan menggambar kurva
atau grafik 2D untuk setiap topik. Soal-soal tersebut bertipe soal
yang lazim dijumpai pada buku Aljabar, Kalkulus, dan Trigonometri.
Setiap contoh terdiri atas (1) soal (rumusnya ditulis dengan format
LaTeX), (2) penyelesaian dengan EMT, dan (3) penjelasan hasil
(output). Uraian materi (teori) untuk setiap topik terdapat pada
subbagian "Topik N" di bagian atas notebook ini.


Catatan: Setiap contoh dimulai dengan perintah reset agar pengaturan
plot kembali ke nilai bawaan dan tidak dipengaruhi contoh sebelumnya.
Tekan ENTER pada setiap baris perintah untuk melihat gambar dan
hasilnya.


## Soal Topik 1: Grafik Fungsi dalam Bentuk Ekspresi Langsung

Soal 1.1 (Aljabar). Gambarlah grafik fungsi kuadrat berikut pada
interval -1 &lt;= x &lt;= 5. Kemudian tentukan titik potong dengan sumbu X,
titik potong dengan sumbu Y, dan titik puncaknya.


$f(x)=x^{2}-4x+3$


Penyelesaian dengan EMT:


\>reset;

\>plot2d("x^2-4\*x+3",-1,5,-2,6,grid=6,title="y=x^2-4x+3",xl="x",yl="y"); ...  
\>     plot2d([1,3,2,0],[0,0,-1,3],\>points,\>add,style="o#",color=red); ...  
\>     label("(2,-1)",2,-1,pos="lc"):


![images/Aplikom3%20(2)-153.png](images/Aplikom3%20(2)-153.png)

\>&solve(x^2-4\*x+3=0,x)


    
                                [x = 3, x = 1]
    

Penjelasan hasil: Grafik berupa parabola yang terbuka ke atas karena
koefisien x^2 bernilai positif (a=1). Perintah solve menghasilkan x=1
dan x=3, sehingga grafik memotong sumbu X di titik (1,0) dan (3,0).
Titik puncak berada di x=-b/(2a)=4/2=2 dengan nilai f(2)=4-8+3=-1,
yaitu titik puncak (2,-1), yang merupakan titik minimum. Grafik
memotong sumbu Y di f(0)=3, yaitu titik (0,3). Keempat titik tersebut
ditandai dengan lingkaran merah pada gambar.


Soal 1.2 (Trigonometri). Gambarlah grafik fungsi berikut pada interval
0 &lt;= x &lt;= 2*pi, kemudian tentukan amplitudo, periode, nilai maksimum,
dan nilai minimumnya.


$y=2\sin(2x)+1$


Penyelesaian dengan EMT:


\>plot2d("2\*sin(2\*x)+1",0,2pi,-2,4,grid=6,title="y=2 sin(2x)+1",xl="x",yl="y"); ...  
\>     plot2d("0\*x+1",\>add,color=gray,style="--"):


![images/Aplikom3%20(2)-154.png](images/Aplikom3%20(2)-154.png)

Penjelasan hasil: Grafik berupa gelombang sinus dengan amplitudo 2 dan
periode 2*pi/2 = pi, sehingga pada interval [0,2*pi] terlihat dua
gelombang penuh. Garis putus-putus abu-abu y=1 adalah garis tengah
gelombang (hasil pergeseran ke atas sebesar 1). Nilai maksimumnya
1+2=3 dan nilai minimumnya 1-2=-1.


## Soal Topik 2: Grafik Fungsi yang Rumusnya Disimpan dalam Variabel

Ekspresi


Soal 2.1 (Kalkulus). Simpan rumus fungsi berikut dalam variabel
ekspresi, gambar grafiknya bersama grafik turunan pertamanya, kemudian
tentukan titik-titik stasioner fungsi tersebut.


$f(x)=x^{3}-3x+2$


Penyelesaian dengan EMT:


\>reset;

\>fx &= x^3-3\*x+2


    
                                  3
                                 x  - 3 x + 2
    

\>plot2d(fx,-2.5,2.5,-4,8,grid=6,color=blue,title="f(x) (biru) dan f'(x) (merah)",xl="x",yl="y"); ...  
\>     plot2d(&diff(fx,x),\>add,color=red,style="--"):


![images/Aplikom3%20(2)-155.png](images/Aplikom3%20(2)-155.png)

\>&diff(fx,x)


    
                                      2
                                   3 x  - 3
    

\>&solve(diff(fx,x)=0,x)


    
                               [x = - 1, x = 1]
    

\>&factor(fx)


    
                                      2
                               (x - 1)  (x + 2)
    

Penjelasan hasil: Variabel fx menyimpan ekspresi simbolik sehingga
dapat digambar dengan menuliskan namanya, dan dapat diturunkan dengan
diff. Turunannya adalah f'(x)=3x^2-3. Persamaan f'(x)=0 memberikan
x=-1 dan x=1, yaitu absis titik stasioner. Grafik biru (fungsi)
mencapai maksimum lokal f(-1)=4 dan minimum lokal f(1)=0. Pada grafik
terlihat parabola merah (turunan) memotong sumbu X tepat di x=-1 dan
x=1, dan nilainya negatif di antara kedua titik tersebut, yaitu fungsi
turun pada selang -1&lt;x&lt;1. Perintah factor menunjukkan f(x)=(x-1)^2
(x+2), sehingga grafik menyinggung sumbu X di x=1 dan memotongnya di
x=-2.


Soal 2.2 (Trigonometri). Simpan rumus berikut dalam variabel string,
lalu gambar grafiknya pada interval -4*pi &lt;= x &lt;= 4*pi.


$y=x\sin(x)$


Penyelesaian dengan EMT:


\>rumus="x\*sin(x)";

\>plot2d(rumus,-4\*pi,4\*pi,grid=6,title="y="+rumus,xl="x",yl="y"):


![images/Aplikom3%20(2)-156.png](images/Aplikom3%20(2)-156.png)

Penjelasan hasil: Grafik berupa gelombang sinus yang amplitudonya
membesar secara linear terhadap |x|, dengan selubung y=x dan y=-x.
Grafik simetris terhadap sumbu Y karena x*sin(x) adalah fungsi genap
(perkalian dua fungsi ganjil). Grafik memotong sumbu X di x=k*pi untuk
setiap bilangan bulat k.


## Soal Topik 3: Grafik Fungsi yang Didefinisikan sebagai Fungsi

Numerik


Soal 3.1 (Kalkulus). Definisikan fungsi numerik berikut, gambar
grafiknya, dan tentukan nilai maksimum dan minimum lokalnya.


$g(x)=\frac{x}{x^{2}+1}$


Penyelesaian dengan EMT:


\>reset;

\>function g(x) := x/(x^2+1)

\>plot2d("g",-6,6,grid=6,title="g(x)=x/(x^2+1)",xl="x",yl="y"); ...  
\>     plot2d([-1,1],[g(-1),g(1)],\>points,\>add,style="o#",color=red):


![images/Aplikom3%20(2)-157.png](images/Aplikom3%20(2)-157.png)

\>g(1), g(-1)


    0.5
    -0.5

Penjelasan hasil: Fungsi g didefinisikan dengan tanda := sehingga
bersifat numerik, dan digambar dengan memanggil namanya sebagai string
"g". Pemanggilan g(1) dan g(-1) menghasilkan 0,5 dan -0,5. Grafik
berupa kurva ganjil (simetris terhadap titik asal) dengan nilai
maksimum lokal 0,5 di x=1 dan nilai minimum lokal -0,5 di x=-1, sesuai
dengan g'(x)=(1-x^2)/(x^2+1)^2 yang bernilai nol di x=1 dan x=-1.
Untuk |x| besar, grafik mendekati sumbu X (y=0) yang merupakan asimtot
datar.


Soal 3.2 (Trigonometri). Definisikan fungsi dengan parameter tambahan,
lalu gambar grafiknya untuk a=2 dan b=3.


$h(x)=a\sin(bx)$


Penyelesaian dengan EMT:


\>function h(x,a,b) := a\*sin(b\*x)

\>plot2d("h",0,2pi;2,3,grid=6,title="h(x)=a sin(bx), a=2, b=3",xl="x",yl="y"):


![images/Aplikom3%20(2)-158.png](images/Aplikom3%20(2)-158.png)

Penjelasan hasil: Nilai parameter a=2 dan b=3 diteruskan ke fungsi h
dengan tanda titik koma. Grafiknya adalah gelombang sinus dengan
amplitudo 2 dan periode 2*pi/3, sehingga pada interval [0,2*pi]
terlihat tiga gelombang penuh.


## Soal Topik 4: Grafik Fungsi yang Didefinisikan sebagai Fungsi

Simbolik


Soal 4.1 (Kalkulus). Diberikan fungsi berikut. Gambar grafiknya,
tentukan titik stasioner beserta jenisnya, dan hitung luas daerah di
bawah kurva pada interval [0,3].


$f(x)=x^{3}-6x^{2}+9x$


Penyelesaian dengan EMT:


\>reset;

\>function pk(x) &= x^3-6\*x^2+9\*x


    
                                3      2
                               x  - 6 x  + 9 x
    

\>plot2d(pk,-1,5,-2,6,grid=6,title="y=x^3-6x^2+9x",xl="x",yl="y"); ...  
\>     plot2d([1,3],[4,0],\>points,\>add,style="o#",color=red); ...  
\>     label("maks (1,4)",1,4,pos="ur"); label("min (3,0)",3,0,pos="lr"):


![images/Aplikom3%20(2)-159.png](images/Aplikom3%20(2)-159.png)

\>&diff(pk(x),x)


    
                                  2
                               3 x  - 12 x + 9
    

\>&solve(diff(pk(x),x)=0,x)


    
                                [x = 3, x = 1]
    

\>&diff(pk(x),x,2)


    
                                   6 x - 12
    

\>&integrate(pk(x),x,0,3)


    
                                      27
                                      --
                                      4
    

Penjelasan hasil: Fungsi pk didefinisikan secara simbolik dengan &amp;=,
sehingga dapat diturunkan dan diintegralkan. Turunan pertama
3x^2-12x+9=3(x-1)(x-3) bernilai nol di x=1 dan x=3. Turunan kedua
6x-12 bernilai -6 di x=1 (negatif, jadi maksimum lokal dengan f(1)=4)
dan bernilai 6 di x=3 (positif, jadi minimum lokal dengan f(3)=0).
Karena f(x)=x(x-3)^2 tidak negatif pada [0,3], luas daerah di bawah
kurva pada [0,3] sama dengan integral tentunya, yaitu 27/4 = 6,75.


## Soal Topik 5: Menggambar Beberapa Kurva Sekaligus

Soal 5.1 (Trigonometri). Gambarlah grafik fungsi-fungsi berikut dalam
satu perintah plot2d pada interval 0 &lt;= x &lt;= 2*pi, dan bandingkan
periodenya.


$y=\sin(x),\ y=\sin(2x),\ y=\sin(3x)$


Penyelesaian dengan EMT:


\>reset;

\>plot2d(["sin(x)","sin(2\*x)","sin(3\*x)"],0,2pi,color=[red,blue,green],grid=6, ...  
\>     title="y=sin(kx), k=1,2,3",xl="x",yl="y"); ...  
\>     labelbox(["k=1","k=2","k=3"],colors=[red,blue,green]):


![images/Aplikom3%20(2)-160.png](images/Aplikom3%20(2)-160.png)

Penjelasan hasil: Satu perintah plot2d dengan vektor ekspresi
menggambar tiga kurva sekaligus, masing-masing dengan warna berbeda.
Semakin besar k, semakin pendek periodenya, yaitu 2*pi/k. Pada
interval [0,2*pi] terlihat 1, 2, dan 3 gelombang penuh. Ketiganya
memiliki amplitudo yang sama, yaitu 1.


Soal 5.2 (Aljabar). Gambarlah grafik fungsi pangkat berikut dengan
memakai matriks nilai y dalam satu perintah plot2d.


$y=x^{k},\ k=1,2,3,4$


Penyelesaian dengan EMT:


\>x=linspace(-1.5,1.5,300); k=(1:4)';

\>plot2d(x,x^k,a=-1.5,b=1.5,c=-2,d=3,color=1:4,grid=6,title="y=x^k, k=1,2,3,4",xl="x",yl="y"):


![images/Aplikom3%20(2)-161.png](images/Aplikom3%20(2)-161.png)

Penjelasan hasil: Matriks x^k memiliki 4 baris (satu baris untuk
setiap nilai k) dan setiap barisnya digambar dengan warna yang
berbeda. Pangkat genap (k=2 dan k=4) menghasilkan kurva simetris
terhadap sumbu Y yang berada di atas sumbu X. Pangkat ganjil (k=1 dan
k=3) menghasilkan kurva yang simetris terhadap titik asal. Semua kurva
melalui titik (0,0) dan (1,1). Pada |x|&lt;1, kurva dengan pangkat lebih
besar lebih dekat ke sumbu X, sedangkan pada |x|&gt;1 kurva dengan
pangkat lebih besar naik lebih cepat.


## Soal Topik 6: Menggambar Beberapa Kurva dalam Satu Bidang Koordinat

Soal 6.1 (Kalkulus). Gambarlah parabola berikut bersama garis
singgungnya di titik (1,1), kemudian tandai titik singgungnya.


$y=x^{2},\ y=2x-1$


Penyelesaian dengan EMT:


\>reset;

\>plot2d("x^2",-1,3,-1,6,grid=6,title="Parabola dan garis singgung di (1,1)",xl="x",yl="y"); ...  
\>     plot2d("2\*x-1",\>add,color=red,style="--"); ...  
\>     plot2d(1,1,\>points,\>add,style="o#",color=blue); ...  
\>     label("(1,1)",1,1,pos="cl"):


![images/Aplikom3%20(2)-162.png](images/Aplikom3%20(2)-162.png)

Penjelasan hasil: Pemanggilan pertama plot2d membuat sumbu dan
menggambar parabola. Pemanggilan berikutnya dengan &gt;add menambahkan
garis singgung dan titik singgung pada bidang koordinat yang sama.
Gradien garis singgung di x=1 adalah turunan y'=2x, yaitu 2, sehingga
persamaannya y-1=2(x-1) atau y=2x-1. Pada gambar, garis merah
putus-putus menyentuh parabola hanya di titik (1,1).


Soal 6.2 (Aljabar). Tentukan titik potong parabola dan garis berikut,
lalu gambar keduanya dalam satu bidang koordinat.


$y=x^{2},\ y=x+2$


Penyelesaian dengan EMT:


\>&solve(x^2=x+2,x)


    
                               [x = 2, x = - 1]
    

\>plot2d(["x^2","x+2"],-2,3,-1,6,grid=6,color=[blue,red],title="Perpotongan parabola dan garis",xl="x",yl="y"); ...  
\>     plot2d([-1,2],[1,4],\>points,\>add,style="o#",color=black):


![images/Aplikom3%20(2)-163.png](images/Aplikom3%20(2)-163.png)

Penjelasan hasil: Persamaan x^2=x+2 setara dengan
x^2-x-2=(x-2)(x+1)=0, sehingga x=-1 atau x=2. Titik potongnya adalah
(-1,1) dan (2,4). Pada gambar, kedua titik tersebut ditandai dengan
lingkaran hitam, tepat di tempat parabola biru dan garis merah
berpotongan. Di antara kedua titik, garis berada di atas parabola,
sehingga x+2&gt;x^2 untuk -1&lt;x&lt;2.


## Soal Topik 7: Label Sumbu, Label Kurva, dan Keterangan Kurva

(Legend)


Soal 7.1 (Trigonometri). Gambarlah grafik sinus dan kosinus pada
interval 0 &lt;= x &lt;= 2*pi dalam satu bidang koordinat. Lengkapi gambar
dengan judul, label sumbu, keterangan kurva (legend), dan label pada
titik-titik potong.


$y=\sin x,\ y=\cos x$


Penyelesaian dengan EMT:


\>reset; aspect(1.5);

\>plot2d(["sin(x)","cos(x)"],0,2pi,-1.2,1.2,color=[blue,red],grid=6, ...  
\>     title="Grafik Sinus dan Kosinus",xl="x (radian)",yl="y"); ...  
\>     plot2d([pi/4,5\*pi/4],[sqrt(2)/2,-sqrt(2)/2],\>points,\>add,style="o#",color=black); ...  
\>     label("(pi/4, 0.707)",pi/4,sqrt(2)/2,pos="ur"); ...  
\>     label("(5pi/4, -0.707)",5\*pi/4,-sqrt(2)/2,pos="ll"); ...  
\>     labelbox(["sin(x)","cos(x)"],colors=[blue,red]):


![images/Aplikom3%20(2)-164.png](images/Aplikom3%20(2)-164.png)

\>reset;


Penjelasan hasil: Parameter title, xl, dan yl memberi judul dan label
pada sumbu. Fungsi labelbox() menampilkan keterangan kurva (legend)
sehingga pembaca tahu kurva biru adalah sin(x) dan kurva merah adalah
cos(x). Fungsi label() menuliskan teks pada titik tertentu. Kedua
kurva berpotongan jika sin(x)=cos(x), yaitu tan(x)=1, sehingga x=pi/4
dan x=5*pi/4 pada interval ini. Nilai y di titik-titik potong tersebut
adalah sqrt(2)/2, yang kira-kira 0,707, dan -sqrt(2)/2.


## Soal Topik 8: Ukuran Gambar, Format (Style), dan Warna Kurva

Soal 8.1 (Aljabar). Gambarlah grafik fungsi-fungsi berikut dengan
warna, gaya garis, dan ketebalan yang berbeda, kemudian ubah rasio
ukuran gambarnya.


$y=x,\ y=x^{2},\ y=x^{3}$


Penyelesaian dengan EMT:


\>reset; aspect(1.5);

\>plot2d(["x","x^2","x^3"],-1.5,1.5,-3,3,color=[red,green,blue], ...  
\>     style=["-","--","-."],thickness=[1,2,3],grid=6, ...  
\>     title="Variasi warna, gaya garis, dan ketebalan",xl="x",yl="y"); ...  
\>     labelbox(["y=x","y=x^2","y=x^3"],styles=["-","--","-."],colors=[red,green,blue]):


![images/Aplikom3%20(2)-165.png](images/Aplikom3%20(2)-165.png)

\>aspect(2); plot2d("x^2",-2,2,color=rgb(0.8,0.4,0.1),thickness=3,title="aspect(2), warna RGB"):


![images/Aplikom3%20(2)-166.png](images/Aplikom3%20(2)-166.png)

\>reset;


Penjelasan hasil: Gambar pertama memakai rasio aspek 1,5 dengan tiga
kurva yang masing-masing berwarna merah, hijau, dan biru, bergaya
garis lurus, putus-putus, dan titik-garis, serta berketebalan 1, 2,
dan 3. Gambar kedua memakai aspect(2) sehingga gambar menjadi dua kali
lebih lebar daripada tingginya, dan warna kurva ditentukan dengan
rgb(0.8,0.4,0.1) yang menghasilkan warna oranye kecokelatan. Perintah
reset mengembalikan rasio dan pengaturan bawaan.


## Soal Topik 9: Sekumpulan Kurva dengan Satu Perintah plot2d

Soal 9.1 (Aljabar). Gambarlah keluarga parabola berikut untuk c = -2,
-1, 0, 1, 2 dengan satu perintah plot2d.


$y=x^{2}+c$


Penyelesaian dengan EMT:


\>reset;

\>c=(-2:2)';

\>plot2d("x^2+c",-2,2,-3,5,grid=6,color=1:5,title="Keluarga parabola y=x^2+c",xl="x",yl="y"):


![images/Aplikom3%20(2)-167.png](images/Aplikom3%20(2)-167.png)

Penjelasan hasil: Karena c berupa vektor kolom, ekspresi "x^2+c"
menghasilkan matriks dengan lima baris, dan setiap baris digambar
dengan warna berbeda. Kelima parabola memiliki bentuk yang sama, hanya
saja bergeser ke atas atau ke bawah sejauh c satuan. Titik puncaknya
adalah (0,c) sehingga titik-titik puncak itu berada pada sumbu Y.


Soal 9.2 (Aljabar). Gambarlah keluarga garis lurus yang melalui titik
(0,1) dengan gradien m = -3, -2, ..., 3.


$y=mx+1$


Penyelesaian dengan EMT:


\>m=(-3:3)';

\>plot2d("m\*x+1",-2,2,-5,7,grid=6,color=1:7,title="Garis melalui (0,1) dengan gradien m",xl="x",yl="y"):


![images/Aplikom3%20(2)-168.png](images/Aplikom3%20(2)-168.png)

Penjelasan hasil: Ketujuh garis berpotongan di titik (0,1), karena
untuk x=0 nilai y selalu 1 untuk semua m. Gradien yang makin besar
membuat garis makin curam. Gradien negatif menghasilkan garis turun
dan gradien nol menghasilkan garis mendatar y=1.


## Soal Topik 10: Gambar Kurva yang Bersifat Interaktif

Soal 10.1 (Trigonometri). Selidiki pengaruh amplitudo a dan frekuensi
b terhadap bentuk grafik berikut secara interaktif.


$y=a\sin(bx)$


Penyelesaian dengan EMT:


\>reset;

\>function plotg([a,b]) := plot2d("a\*sin(b\*x)",0,2pi,-5,5;a,b);

\>dragvalues("plotg",["a","b"],[1,2],[[0,5];[1,6]],heading="Geser nilai a dan b:",hcolor=black):


![images/Aplikom3%20(2)-169.png](images/Aplikom3%20(2)-169.png)

\>plot2d({{"sin(a\*x)",a=2}},0,2pi,\>user,title="Tekan +/- atau panah; ENTER=selesai"):


![images/Aplikom3%20(2)-170.png](images/Aplikom3%20(2)-170.png)

Penjelasan hasil: Perintah dragvalues() menampilkan dua slider, yaitu
a (rentang 0 sampai 5) dan b (rentang 1 sampai 6). Saat slider
digeser, grafik digambar ulang. Nilai a yang makin besar membuat
gelombang makin tinggi (amplitudo a), sedangkan b yang makin besar
membuat gelombang makin rapat (periode 2*pi/b). Perintah plot2d dengan
&gt;user memungkinkan pengguna memperbesar atau memperkecil gambar dengan
tombol + dan -, menggesernya dengan tombol panah, mengembalikan
tampilan dengan spasi, dan keluar dengan ENTER. Catatan: pada berkas
PDF hanya tampil gambar terakhirnya.


## Soal Topik 11: Kurva Fungsi Parametrik

Soal 11.1 (Kalkulus). Gambarlah kurva-kurva parametrik berikut.


$x=3\cos t,\ y=2\sin t,\ 0\le t\le 2\pi \ \mbox{(elips)}$ $x=t-\sin
t,\ y=1-\cos t,\ 0\le t\le 4\pi \ \mbox{(sikloid)}$


Penyelesaian dengan EMT:


\>reset;

\>t=linspace(0,2pi,500);

\>plot2d(3\*cos(t),2\*sin(t),r=4,grid=6,title="Elips x=3cos t, y=2sin t",xl="x",yl="y"):


![images/Aplikom3%20(2)-171.png](images/Aplikom3%20(2)-171.png)

\>t=linspace(0,4pi,1000);

\>plot2d(t-sin(t),1-cos(t),\>square,grid=6,title="Sikloid",xl="x",yl="y"):


![images/Aplikom3%20(2)-172.png](images/Aplikom3%20(2)-172.png)

Penjelasan hasil: Gambar pertama adalah elips dengan setengah sumbu
mendatar 3 dan setengah sumbu tegak 2, berpusat di titik asal. Setiap
nilai t menghasilkan satu titik (x,y) pada kurva. Gambar kedua adalah
sikloid, yaitu lintasan sebuah titik pada lingkaran berjari-jari 1
yang menggelinding pada sumbu X. Untuk 0&lt;=t&lt;=4*pi terlihat dua busur
sikloid, dengan titik puncak pada y=2 dan titik-titik cusp (lancip)
pada sumbu X di x=0, 2*pi, dan 4*pi.


Soal 11.2 (Trigonometri). Gambarlah kurva kutub berikut (kardioid) dan
kurva Lissajous.


$r=1+\cos\theta \ \Rightarrow\ x=r\cos\theta,\ y=r\sin\theta$ $x=\sin
3t,\ y=\sin 2t$


Penyelesaian dengan EMT:


\>t=linspace(0,2pi,1000); rr=1+cos(t);

\>plot2d(rr\*cos(t),rr\*sin(t),\>square,grid=6,title="Kardioid r=1+cos(t)",xl="x",yl="y"):


![images/Aplikom3%20(2)-173.png](images/Aplikom3%20(2)-173.png)

\>plot2d(sin(3\*t),sin(2\*t),r=1.2,grid=6,title="Kurva Lissajous x=sin 3t, y=sin 2t"):


![images/Aplikom3%20(2)-174.png](images/Aplikom3%20(2)-174.png)

Penjelasan hasil: Kardioid berbentuk seperti hati dengan lekukan
(cusp) di titik asal dan memanjang sampai x=2 di sisi kanan. Kurva
Lissajous berbentuk simpul tertutup yang seluruhnya berada di dalam
persegi |x|&lt;=1 dan |y|&lt;=1. Perbandingan frekuensi 3:2 membuat kurva
menyentuh sisi kiri dan kanan persegi sebanyak 3 kali, dan sisi atas
dan bawah sebanyak 2 kali.


## Soal Topik 12: Kurva Fungsi Implisit

Soal 12.1 (Aljabar). Gambarlah kurva-kurva berikut, kemudian tentukan
titik potong lingkaran dengan garis y=x.


$x^{2}+y^{2}=4 \ \mbox{(lingkaran)}$
$\frac{x^{2}}{9}+\frac{y^{2}}{4}=1 \ \mbox{(elips)}$ $x^{2}-y^{2}=1 \
\mbox{(hiperbola)}$ $x^{3}+y^{3}=3xy \ \mbox{(folium Descartes)}$


Penyelesaian dengan EMT:


\>reset;

\>figure(2,2); ...  
\>   figure(1); plot2d("x^2+y^2-4",r=3,level=0,n=100,title="Lingkaran"); ...  
\>   figure(2); plot2d("x^2/9+y^2/4-1",a=-4,b=4,c=-3,d=3,level=0,n=100,title="Elips"); ...  
\>   figure(3); plot2d("x^2-y^2-1",r=4,level=0,n=200,title="Hiperbola"); ...  
\>   figure(4); plot2d("x^3+y^3-3\*x\*y",r=3,level=0,n=200,title="Folium Descartes"); ...  
\>   figure(0):


![images/Aplikom3%20(2)-175.png](images/Aplikom3%20(2)-175.png)

\>&solve([x^2+y^2=4,y=x],[x,y])


    
            [[x = - sqrt(2), y = - sqrt(2)], [x = sqrt(2), y = sqrt(2)]]
    

Penjelasan hasil: Setiap persamaan ditulis dalam bentuk F(x,y)=0 lalu
digambar dengan level=0. Lingkaran berpusat di titik asal dengan
jari-jari 2. Elips memotong sumbu X di x=-3 dan x=3 serta memotong
sumbu Y di y=-2 dan y=2. Hiperbola terdiri atas dua cabang yang
memotong sumbu X di x=-1 dan x=1. Folium Descartes memiliki simpul
(loop) pada kuadran pertama dan melewati titik asal. Perintah solve
menghasilkan dua titik potong lingkaran dengan garis y=x, yaitu
(sqrt(2),sqrt(2)) dan (-sqrt(2),-sqrt(2)).


## Soal Topik 13: Kurva Fungsi Kompleks

Soal 13.1 (Aljabar). Gambarlah bayangan kisi persegi di bidang
kompleks di bawah pemetaan w=z^2. Kemudian gambarlah akar-akar ke-6
dari 1.


$w=z^{2},\ z=x+iy,\ -1\le x,y\le 1$ $z^{6}=1 \ \Rightarrow\
z_k=e^{2\pi i k/6},\ k=0,1,\ldots,5$


Penyelesaian dengan EMT:


\>reset;

\>x=linspace(-1,1,21); y=linspace(-1,1,21)'; z=x+I\*y;

\>figure(1,2); ...  
\>   figure(1); plot2d(z,cgrid=10,title="Kisi z"); ...  
\>   figure(2); plot2d(z^2,cgrid=10,title="Bayangan w=z^2"); ...  
\>   figure(0):


![images/Aplikom3%20(2)-176.png](images/Aplikom3%20(2)-176.png)

\>t=linspace(0,2pi,500); n=6; w=exp(2\*pi\*I\*(0:n-1)/n);

\>plot2d(cos(t),sin(t),r=1.3,color=gray,title="Akar ke-6 dari 1"); ...  
\>     plot2d(re(w),im(w),\>points,\>add,style="o#",color=red):


![images/Aplikom3%20(2)-177.png](images/Aplikom3%20(2)-177.png)

Penjelasan hasil: Matriks z membentuk kisi persegi pada bidang
kompleks. Bayangan kisi di bawah z^2 berbentuk kisi melengkung
berbentuk parabola, karena garis-garis x=konstanta dan y=konstanta
masing-masing dipetakan menjadi parabola. Pada pemetaan ini, sudut di
sekitar titik asal digandakan. Pada gambar kedua, keenam akar ke-6
dari 1 tampak sebagai titik-titik merah yang membagi lingkaran satuan
menjadi enam bagian sama besar (setiap 60 derajat), dan titik (1,0)
termasuk salah satunya. Titik-titik tersebut adalah titik sudut segi
enam beraturan.


## Soal Topik 14: Daerah yang Dibatasi oleh Beberapa Kurva

Soal 14.1 (Kalkulus). Gambarlah daerah yang dibatasi oleh kurva y=x^2
dan garis y=x, kemudian hitung luasnya.


$y=x^{2},\ y=x,\ L=\int_{0}^{1}(x-x^{2})\ dx$


Penyelesaian dengan EMT:


\>reset;

\>t=linspace(0,1,200); x=t|flipx(t); y=t^2|flipx(t);

\>plot2d(x,y,\>filled,style="/",fillcolor=lightblue,a=-0.2,b=1.2,c=-0.2,d=1.2,grid=6, ...  
\>     title="Daerah antara y=x^2 dan y=x",xl="x",yl="y"); ...  
\>     plot2d("x",\>add,color=red); plot2d("x^2",\>add,color=blue); ...  
\>     labelbox(["y=x","y=x^2"],colors=[red,blue]):


![images/Aplikom3%20(2)-178.png](images/Aplikom3%20(2)-178.png)

\>&integrate(x-x^2,x,0,1)


    
                                      1
                                      -
                                      6
    

\>integrate("x-x^2",0,1)


    0.166666666667

Penjelasan hasil: Kurva y=x^2 dan y=x berpotongan di x=0 dan x=1.
Poligon tertutup dibentuk dengan menelusuri kurva bawah y=x^2 dari x=0
ke x=1, lalu kurva atas y=x dari x=1 kembali ke x=0 (flipx membalik
urutan vektor). Daerah di antara kedua kurva tampak terarsir biru
muda. Pada interval ini y=x berada di atas y=x^2 sehingga luasnya
adalah integral dari (x-x^2), yaitu 1/2-1/3=1/6, kira-kira 0,1667.
Hasil integrasi simbolik dan numerik sama.


Soal 14.2 (Trigonometri dan Kalkulus). Gambarlah daerah yang dibatasi
oleh kurva sinus dan kosinus pada interval [pi/4, 5*pi/4], kemudian
hitung luasnya. Selain itu, gambarlah cincin 1 &lt;= x^2+y^2 &lt;= 4.


$y=\sin x,\ y=\cos x$ $L=\int_{\pi/4}^{5\pi/4}(\sin x-\cos x)\ dx$
$1\le x^{2}+y^{2}\le 4$


Penyelesaian dengan EMT:


\>reset;

\>t=linspace(pi/4,5\*pi/4,300); x=t|flipx(t); y=cos(t)|flipx(sin(t));

\>plot2d(x,y,\>filled,style="/",fillcolor=gray,grid=6,title="Daerah antara sin x dan cos x",xl="x",yl="y"); ...  
\>     plot2d("sin(x)",\>add,color=blue); plot2d("cos(x)",\>add,color=red):


![images/Aplikom3%20(2)-179.png](images/Aplikom3%20(2)-179.png)

\>&integrate(sin(x)-cos(x),x,%pi/4,5\*%pi/4)


    
                                      3/2
                                     2
    

\>integrate("sin(x)-cos(x)",pi/4,5\*pi/4)


    2.82842712475

\>plot2d("x^2+y^2",r=2.5,level=[1;4],style="/",color=green,n=100,title="1 <= x^2+y^2 <= 4"):


![images/Aplikom3%20(2)-180.png](images/Aplikom3%20(2)-180.png)

Penjelasan hasil: Pada interval [pi/4, 5*pi/4], sin(x) berada di atas
cos(x), dan kedua kurva berpotongan di ujung-ujung interval (x=pi/4
dan x=5*pi/4). Luas daerahnya adalah 2*sqrt(2), kira-kira 2,828, yang
sama dengan hasil integrasi numerik. Gambar terakhir menunjukkan
daerah berbentuk cincin di antara lingkaran berjari-jari 1 dan 2, yang
diperoleh dari level=[1;4] (baris pertama batas bawah, baris kedua
batas atas) pada fungsi x^2+y^2. Luas cincin ini adalah pi*(4-1)=3*pi.


## Soal Topik 15: Segi Banyak

Soal 15.1 (Trigonometri dan Aljabar). Buatlah fungsi untuk menggambar
segi-n beraturan dengan jari-jari R, gambar segi-3 sampai segi-8,
kemudian hitung luas masing-masing untuk R=1. Gambarlah pula bintang
segi lima (pentagram).


$L_{n}=\frac{n}{2}\ R^{2}\ \sin\frac{2\pi}{n}$
$(x_k,y_k)=(R\cos\frac{2\pi k}{n},\ R\sin\frac{2\pi k}{n}),\
k=0,\ldots,n$


Penyelesaian dengan EMT:


\>reset;

\>function segibanyak (n, jari=1, warna=red) ...  
\>  
<pre class="udf">      t=linspace(0,2pi,n+1)+pi/2;
      plot2d(jari*cos(t),jari*sin(t),>filled,style="/",fillcolor=warna,r=1.3*jari);
    endfunction
</pre>
\>segibanyak(5):


![images/Aplikom3%20(2)-181.png](images/Aplikom3%20(2)-181.png)

\>figure(2,3); ...  
\>   for n=3 to 8; figure(n-2); segibanyak(n); end; ...  
\>   figure(0):


![images/Aplikom3%20(2)-182.png](images/Aplikom3%20(2)-182.png)

\>n=3:8; (n/2)\*sin(2pi/n)


    [1.29904,  2,  2.37764,  2.59808,  2.73641,  2.82843]

\>t=linspace(0,4pi,6)+pi/2;

\>plot2d(cos(t),sin(t),r=1.3,color=blue,title="Pentagram"):


![images/Aplikom3%20(2)-183.png](images/Aplikom3%20(2)-183.png)

Penjelasan hasil: Fungsi segibanyak membuat n+1 titik pada lingkaran dengan sudut
2*pi*k/n (ditambah pi/2 agar satu titik sudut berada di atas), lalu mengisi poligon
tertutup tersebut. Karena titik pertama diulang di akhir, bangun yang terbentuk benar-
benar segi-n. Gambar pertama adalah segi lima, dan rangkaian gambar berikutnya
menampilkan segi-3 (segitiga sama sisi) sampai segi-8 (segi delapan beraturan).
Perintah terakhir menghitung luas segi-3 sampai segi-8 untuk R=1: kira-kira 1,299; 2;
2,378; 2,598; 2,736; dan 2,828. Nilainya makin mendekati luas lingkaran satuan, yaitu
pi, kira-kira 3,142, ketika n makin besar. Pentagram digambar dengan menghubungkan
setiap titik sudut ke-2 dari segi lima beraturan, yaitu dengan sudut kelipatan 4*pi/5
(144 derajat).


# Ringkasan

Pada notebook ini telah dibahas 15 topik menggambar kurva dan grafik 2D dengan EMT.
Fungsi utama yang dipakai adalah plot2d(). Rumus fungsi dapat ditulis langsung sebagai
ekspresi (Topik 1), disimpan dalam variabel ekspresi (Topik 2), atau didefinisikan
sebagai fungsi numerik (Topik 3) atau fungsi simbolik (Topik 4). Beberapa kurva dapat
digambar sekaligus dengan satu perintah (Topik 5 dan 9) atau dengan &gt;add pada bidang
koordinat yang sama (Topik 6). Tampilan grafik diperjelas dengan label, legend,
ukuran, gaya, dan warna (Topik 7 dan 8) serta dapat dibuat interaktif (Topik 10).
Selain grafik fungsi y=f(x), plot2d() dapat menggambar kurva parametrik (Topik 11),
kurva implisit (Topik 12), bilangan kompleks (Topik 13), daerah yang dibatasi kurva
(Topik 14), dan segi banyak (Topik 15).
* Rujukan Lengkap Fungsi plot2d()
plot2d adalah fungsi plot serbaguna untuk plot pada bidang (plot 2D).
Fungsi ini dapat menggambar fungsi satu variabel, plot data, kurva pada bidang, plot
batang, kisi bilangan kompleks, dan plot implisit fungsi dua variabel.


Parameter:
- x,y: persamaan, fungsi, atau vektor data.
- a,b,c,d: area plot (bawaan a=-2, b=2).
- r: jika r diatur, maka a=cx-r, b=cx+r, c=cy-r, d=cy+r. Nilai r dapat berupa vektor
  [rx,ry] atau [rx1,rx2,ry1,ry2].
- xmin,xmax: rentang parameter untuk kurva.
- auto: menentukan rentang y secara otomatis (bawaan).
- square: jika true, usahakan rentang x-y berbentuk persegi.
- n: jumlah interval (bawaan adaptif).
- grid: 0 = tanpa grid dan label, 1 = hanya sumbu, 2 = grid normal, 3 = sumbu di
  dalam, 4 = tanpa grid, 5 = grid penuh termasuk margin, 6 = tick pada bingkai, 7 =
  hanya sumbu, 8 = hanya sumbu dengan sub-tick.
- frame: 0 = tanpa bingkai.
- framecolor: warna bingkai dan grid.
- margin: bilangan antara 0 dan 0,4 untuk margin di sekitar plot.
- color: warna kurva. Jika berupa vektor warna, setiap warna dipakai untuk setiap
  baris matriks plot. Pada plot titik, harus berupa vektor kolom. Jika berupa vektor
  baris atau matriks warna penuh, setiap titik data mendapat warnanya sendiri.
- thickness: ketebalan garis kurva. Nilainya dapat kurang dari 1 untuk garis yang
  sangat tipis.
- style: gaya garis, penanda, dan isian. Untuk titik: "[]", "&lt;&gt;", ".", "..", "...",
  "*", "+", "|", "-", "o", "[]#", "&lt;&gt;#", "o#" (bentuk terisi), "[]w", "&lt;&gt;w", "ow"
  (tidak transparan). Untuk garis: "-", "--", "-.", ".", ".-.", "-.-", "-&gt;". Untuk
  poligon terisi atau plot batang: "#", "#O", "O", "/", "\", "\/", "+", "|", "-", "t".
- points: menggambar titik tunggal, bukan ruas garis.
- addpoints: jika true, menggambar ruas garis dan titik.
- add: menambahkan plot pada plot yang sudah ada.
- user: mengaktifkan interaksi pengguna untuk fungsi.
- delta: ukuran langkah untuk interaksi pengguna.
- bar: plot batang (x adalah batas interval, y adalah nilai interval).
- histogram: menggambar frekuensi x pada n subinterval.
- distribution=n: menggambar distribusi x dengan n subinterval.
- even: memakai nilai bilangan bulat untuk histogram otomatis.
- steps: menggambar fungsi sebagai fungsi tangga (steps=1,2).
- adaptive: memakai plot adaptif (n adalah jumlah langkah minimal).
- level: menggambar garis level fungsi implisit dua variabel.
- outline: menggambar batas daerah level.
- hue: menambahkan warna latar untuk menunjukkan nilai fungsi.
- contour: memakai plot level dengan level otomatis.
- nc: jumlah garis level otomatis.
- title: judul plot (bawaan kosong).
- xl, yl: label sumbu x dan sumbu y.
- smaller: jika &gt;0, ruang di sebelah kiri untuk label diperbesar.
- vertical: mengaktifkan atau mematikan label vertikal. Nilai 1 hanya untuk teks
  vertikal, nilai 2 memakai label numerik vertikal pada sumbu y.
- filled: mengisi plot kurva.
- fillcolor: warna isian untuk batang dan kurva terisi.
- logplot: skala logaritmik; 1 = logaritmik pada y, 2 = logaritmik pada x dan y, 3 =
  logaritmik pada x.
- own: string yang menunjuk ke rutin plot buatan sendiri.
- maps: memetakan ekspresi (0 lebih cepat); fungsi selalu dipetakan.
- contourcolor, contourwidth: warna dan lebar garis kontur.
- clipping: mengaktifkan atau mematikan pemotongan gambar (bawaan aktif).
- cgrid: menentukan jumlah garis kisi pada plot kisi kompleks. Sebaiknya merupakan
  pembagi dari ukuran matriks dikurangi 1, dan dapat berupa vektor [cx,cy].


Ringkasan: plot2d dapat menggambar ekspresi, call collection atau fungsi satu
variabel, kurva parametrik, data x terhadap data y, fungsi implisit, plot batang, kisi
kompleks, dan poligon. Jika fungsi atau ekspresi diberikan untuk xv, plot2d menghitung
nilai pada rentang yang diberikan; rentang y dihitung otomatis kecuali c dan d atau
jari-jari r ditentukan. Plot fungsi memakai evaluasi adaptif secara bawaan. Untuk
mempercepat plot fungsi yang rumit, matikan dengan &lt;adaptive dan kurangi n. Selain
itu, plot2d() secara bawaan memetakan ekspresi elemen demi elemen; jika ekspresi atau
fungsi Anda dapat menerima vektor x, hal itu dapat dimatikan dengan &lt;maps agar lebih
cepat. Jika ekspresi atau fungsi diberikan untuk xv dan yv sekaligus, plot2d()
menghitung kurva dengan nilai xv sebagai koordinat x dan nilai yv sebagai koordinat y.
Dalam hal ini rentang parameter ditentukan dengan xmin dan xmax. Ekspresi di dalam
string harus selalu merupakan ekspresi dalam variabel parameter x.


