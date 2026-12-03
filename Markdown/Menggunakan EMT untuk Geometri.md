# Visualisasi dan Perhitungan Geometri dengan EMT
Nama : Dea Putri Nugraheni


NIM  : 25030630019


## Daftar Isi

* 
Fungsi-fungsi Geometri

* 
Contoh 1: Luas, Lingkaran Luar, Lingkaran Dalam Segitiga
*   - Latihan Contoh 1
*       - Penyelesaian Latihan Contoh 1

* 
Contoh 2: Geometri Simbolik
*   - Titik Potong Garis dan Lingkaran
*   - Garis Sumbu

* 
Contoh 3: Rumus Heron

* 
Contoh 4: Garis Euler dan Parabola
*   - Parabola

* 
Contoh 5: Trigonometri Rasional
*   - Contoh Lain
*   - Rumus Heron dengan Spread
*   - Aturan Triple Spread
*   - Garis Bagi Sudut
*   - Sudut Tali Busur

* 
Contoh 6: Jarak Minimal pada Bidang
*   - Catatan Pendahuluan
*   - Dua Titik
*   - Tiga Titik
*   - Empat Titik

* 
Contoh 7: Bola Dandelin dengan Povray
*   - Gambar dengan Povray

* 
Contoh 8: Geometri Bumi

* 
Contoh 9: Menggambar Segi Banyak, Ellips, Parabola, dan Hiperbola
*   - Segi Banyak
*   - Ellips
*   - Parabola dari Fungsi Kuadrat
*   - Hiperbola

* 
Contoh 10: Titik Tengah, Garis Berat, dan Titik Berat Segitiga

* 
Contoh 11: Persamaan Lingkaran yang Melalui Tiga Titik

* 
Contoh 12: Parabola dan Ellips yang Diketahui Titik Fokusnya
*   - Parabola dengan Fokus dan Garis Arah
*   - Ellips dengan Dua Titik Fokus

* 
Contoh 13: Perhitungan Geometris: Jarak, Keliling, dan Luas
*   - Jarak Dua Titik
*   - Keliling dan Luas Segitiga
*   - Keliling dan Luas Lingkaran
*   - Hasil Eksak dengan Maxima

* 
Latihan

* 
Penyelesaian Latihan
*   - Latihan 1: Segi-n beraturan
*   - Latihan 2: Parabola melalui 3 titik
*   - Latihan 3: Segi-4 garis singgung
*   - Latihan 4: Ellips dengan fokus P dan Q
*   - Latihan 5: Hiperbola dengan fokus P dan Q


Euler menyediakan beberapa fungsi untuk melakukan visualisasi dan
perhitungan geometri, baik secara numerik maupun analitik (seperti
biasanya tentunya, menggunakan Maxima). Fungsi-fungsi untuk
visualisasi dan perhitungan geometri tersebut disimpan di dalam file
program "geometry.e", sehingga file tersebut harus dipanggil sebelum
menggunakan fungsi-fungsi atau perintah-perintah untuk geometri.


\>load geometry


    Numerical and symbolic geometry.

# Fungsi-fungsi Geometri

Fungsi-fungsi untuk Menggambar Objek Geometri:


  defaultd:=textheight()*1.5: nilai asli untuk parameter d  
  setPlotrange(x1,x2,y1,y2): menentukan rentang x dan y pada bidang  

koordinat


  setPlotRange(r): pusat bidang koordinat (0,0) dan batas-batas
sumbu-x dan y adalah -r sd r


  plotPoint (P, "P"): menggambar titik P dan diberi label "P"


  plotSegment (A,B, "AB", d): menggambar ruas garis AB, diberi label
"AB" sejauh d


  plotLine (g, "g", d): menggambar garis g diberi label "g" sejauh d


  plotCircle (c,"c",v,d): Menggambar lingkaran c dan diberi label "c"


  plotLabel (label, P, V, d): menuliskan label pada posisi P


Fungsi-fungsi Geometri Analitik (numerik maupun simbolik):


  turn(v, phi): memutar vektor v sejauh phi  
  turnLeft(v):   memutar vektor v ke kiri  
  turnRight(v):  memutar vektor v ke kanan  
  normalize(v): normal vektor v  
  crossProduct(v, w): hasil kali silang vektorv dan w.  
  lineThrough(A, B): garis melalui A dan B, hasilnya [a,b,c] sdh.  

ax+by=c.


  lineWithDirection(A,v): garis melalui A searah vektor v


  getLineDirection(g): vektor arah (gradien) garis g


  getNormal(g): vektor normal (tegak lurus) garis g


  getPointOnLine(g):  titik pada garis g


  perpendicular(A, g):  garis melalui A tegak lurus garis g


  parallel (A, g):  garis melalui A sejajar garis g


  lineIntersection(g, h):  titik potong garis g dan h


  projectToLine(A, g):   proyeksi titik A pada garis g


  distance(A, B):  jarak titik A dan B


  distanceSquared(A, B):  kuadrat jarak A dan B


  quadrance(A, B): kuadrat jarak A dan B


  areaTriangle(A, B, C):  luas segitiga ABC


  computeAngle(A, B, C):   besar sudut &lt;ABC


  angleBisector(A, B, C): garis bagi sudut &lt;ABC


  circleWithCenter (A, r): lingkaran dengan pusat A dan jari-jari r


  getCircleCenter(c):  pusat lingkaran c


  getCircleRadius(c):  jari-jari lingkaran c


  circleThrough(A,B,C):  lingkaran melalui A, B, C


  middlePerpendicular(A, B): titik tengah AB


  lineCircleIntersections(g, c): titik potong garis g dan lingkran c


  circleCircleIntersections (c1, c2):  titik potong lingkaran c1 dan
c2


  planeThrough(A, B, C):  bidang melalui titik A, B, C


Fungsi-fungsi Khusus Untuk Geometri Simbolik:


  getLineEquation (g,x,y): persamaan garis g dinyatakan dalam x dan y  
  getHesseForm (g,x,y,A): bentuk Hesse garis g dinyatakan dalam x dan  

y dengan titik A pada


  sisi positif (kanan/atas) garis


  quad(A,B): kuadrat jarak AB


  spread(a,b,c): Spread segitiga dengan panjang sisi-sisi a,b,c, yakni
sin(alpha)^2 dengan


  alpha sudut yang menghadap sisi a.


  crosslaw(a,b,c,sa): persamaan 3 quads dan 1 spread pada segitiga
dengan panjang sisi a, b, c.


  triplespread(sa,sb,sc): persamaan 3 spread sa,sb,sc yang membentuk
suatu segitiga


  doublespread(sa): Spread sudut rangkap Spread 2*phi, dengan
sa=sin(phi)^2 spread a.


# Contoh 1: Luas, Lingkaran Luar, Lingkaran Dalam Segitiga

Untuk menggambar objek-objek geometri, langkah pertama adalah
menentukan rentang sumbu-sumbu koordinat. Semua objek geometri akan
digambar pada satu bidang koordinat, sampai didefinisikan bidang
koordinat yang baru.


\>setPlotRange(-0.5,2.5,-0.5,2.5); // mendefinisikan bidang koordinat baru 

\>A=[1,0]; plotPoint(A,"A"); // definisi dan gambar tiga titik

\>B=[0,1]; plotPoint(B,"B");

\>C=[2,2]; plotPoint(C,"C");

\>plotSegment(A,B,"c"); // c=AB

\>plotSegment(B,C,"a"); // a=BC

\>plotSegment(A,C,"b"); // b=AC

\>lineThrough(B,C) // garis yang melalui B dan C


    [-1,  2,  2]

\>h=perpendicular(A,lineThrough(B,C)); // garis h tegak lurus BC melalui A

\>D=lineIntersection(h,lineThrough(B,C)); // D adalah titik potong h dan BC

\>plotPoint(D,value=1); // koordinat D ditampilkan

\>aspect(1); plotSegment(A,D): // tampilkan semua gambar hasil plot...()


![images/Aplikom6%20(2)-001.png](images/Aplikom6%20(2)-001.png)

Hitung luas ABC:


$$L_{\triangle ABC}= \frac{1}{2}AD.BC.$$\>norm(A-D)\*norm(B-C)/2 // AD=norm(A-D), BC=norm(B-C)


    1.5

\>areaTriangle(A,B,C) // hitung luas segitiga langsung dengan fungsi


    1.5

Cara lain menghitung luas segitiga ABC:


\>distance(A,D)\*distance(B,C)/2


    1.5

\>degprint(computeAngle(B,C,A))


    36°52'11.63''

\>c=circleThrough(A,B,C); // lingkaran luar segitiga ABC

\>R=getCircleRadius(c); // jari2 lingkaran luar 

\>O=getCircleCenter(c); // titik pusat lingkaran c 

\>plotPoint(O,"O"); // gambar titik "O"

\>plotCircle(c,"Lingkaran luar segitiga ABC"):


![images/Aplikom6%20(2)-003.png](images/Aplikom6%20(2)-003.png)

Tampilkan koordinat titik pusat dan jari-jari lingkaran luar.


\>O, R


    [1.16667,  1.16667]
    1.17851130198

Sekarang akan digambar lingkaran dalam segitiga ABC. Titik pusat
lingkaran dalam adalah titik potong garis-garis bagi sudut.


\>l=angleBisector(A,C,B); // garis bagi <ACB

\>g=angleBisector(C,A,B); // garis bagi <CAB

\>P=lineIntersection(l,g) // titik potong kedua garis bagi sudut


    [0.86038,  0.86038]

\>color(5); plotLine(l); plotLine(g); color(1); // gambar kedua garis bagi sudut

\>plotPoint(P,"P"); // gambar titik potongnya

\>r=norm(P-projectToLine(P,lineThrough(A,B))) // jari-jari lingkaran dalam


    0.509653732104

\>plotCircle(circleWithCenter(P,r),"Lingkaran dalam segitiga ABC"): // gambar lingkaran dalam


![images/Aplikom6%20(2)-004.png](images/Aplikom6%20(2)-004.png)

## Latihan Contoh 1

1. Tentukan ketiga titik singgung lingkaran dalam dengan sisi-sisi
segitiga ABC.


2. Gambar segitiga dengan titik-titik sudut ketiga titik singgung
tersebut. Merupakan segitiga apakah itu?


3. Hitung luas segitiga tersebut.


4. Tunjukkan bahwa garis bagi sudut yang ke tiga juga melalui titik
pusat lingkaran dalam.


5. Gambar jari-jari lingkaran dalam.


6. Hitung luas lingkaran luar dan luas lingkaran dalam segitiga ABC.
Adakah hubungan antara luas kedua lingkaran tersebut dengan luas
segitiga ABC?


*** Penyelesaian Latihan Contoh 1 Variabel A, B, C, O, R, P, r dari
Contoh 1 masih dipakai. Digambar ulang pada bidang baru.


\>setPlotRange(-0.5,2.5,-0.5,2.5); aspect(1); color(1);

\>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");

\>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,"");

\>plotCircle(circleWithCenter(P,r),""); plotPoint(P,"P");


1. Titik singgung = proyeksi titik pusat lingkaran dalam P pada ketiga
sisi.


\>Ta=projectToLine(P,lineThrough(B,C)); // pada sisi BC

\>Tb=projectToLine(P,lineThrough(A,C)); // pada sisi CA

\>Tc=projectToLine(P,lineThrough(A,B)); // pada sisi AB

\>Ta, Tb, Tc


    [0.632456,  1.31623]
    [1.31623,  0.632456]
    [0.5,  0.5]

2. Segitiga titik singgung (segitiga kontak).


\>color(3); plotSegment(Ta,Tb,""); plotSegment(Tb,Tc,""); plotSegment(Tc,Ta,""); color(1);

\>plotPoint(Ta,"Ta"); plotPoint(Tb,"Tb"); plotPoint(Tc,"Tc");

\>degprint(computeAngle(Tb,Ta,Tc)), degprint(computeAngle(Ta,Tb,Tc)), degprint(computeAngle(Ta,Tc,Tb))


    54°13'2.91''
    54°13'2.91''
    71°33'54.18''

Ketiga sudutnya lancip (kurang dari 90), dua sudut sama besar. Jadi
segitiga lancip sama kaki (karena CA=CB). Segitiga kontak selalu
lancip. 3. Luas segitiga titik singgung.


\>Lt=abs(areaTriangle(Ta,Tb,Tc))


    0.324341649025

4. Garis bagi sudut ketiga (&lt;ABC) juga melalui P.


\>l3=angleBisector(A,B,C); color(5); plotLine(l3); color(1);

\>distance(P,projectToLine(P,l3)) // sama dengan 0 (kesalahan numerik sangat kecil)


    0

5. Jari-jari lingkaran dalam (tegak lurus sisi di titik singgung).


\>color(2); plotSegment(P,Ta,"r"); plotSegment(P,Tb,""); plotSegment(P,Tc,""); color(1):


![images/Aplikom6%20(2)-005.png](images/Aplikom6%20(2)-005.png)

\>distance(P,Ta), distance(P,Tb), distance(P,Tc), r


    0.509653732104
    0.509653732104
    0.509653732104
    0.509653732104

6. Luas lingkaran luar, lingkaran dalam, dan hubungannya dengan luas
segitiga.


\>sa=distance(B,C); sb=distance(A,C); sc=distance(A,B); ss=(sa+sb+sc)/2; Ls=abs(areaTriangle(A,B,C));

\>Lluar=pi\*R^2, Ldalam=pi\*r^2, Ls


    4.36332312999
    0.81601903655
    1.5

\>Ls/ss, r // r = L/s


    0.509653732104
    0.509653732104

\>sa\*sb\*sc/(4\*Ls), R // R = abc/(4L)


    1.17851130198
    1.17851130198

\>Ldalam/Lluar, (r/R)^2 // perbandingan luas dua lingkaran = (r/R)^2


    0.187017787187
    0.187017787187

\>Lt, Ls\*r/(2\*R) // luas segitiga kontak = L\*r/(2R)


    0.324341649025
    0.324341649025

\>distance(O,P)^2, R^2-2\*R\*r // rumus Euler: OP^2 = R^2-2Rr, sehingga R\>=2r


    0.187623522129
    0.187623522129

Jadi luas lingkaran dalam &lt; luas segitiga &lt; luas lingkaran luar.
Hubungannya: L=r*s, L=abc/(4R), dan Lluar/Ldalam=(R/r)^2 &gt;= 4.


# Contoh 2: Geometri Simbolik

\>A &= [1,0]; B &= [0,1]; C &= [2,2]; // menentukan tiga titik A, B, C

\>c &= lineThrough(B,C) // c=BC


    
                                 [- 1, 2, 2]
    

\>$getLineEquation(c,x,y), $solve(%,y) | expand // persamaan garis c


$$2\,y-x=2$$$$\left[ y=\frac{x}{2}+1 \right] $$\>$getLineEquation(lineThrough([x1,y1],[x2,y2]),x,y), $solve(%,y) // persamaan garis melalui(x1, y1) dan (x2, y2)


$$x\,\left({\it y_1}-{\it y_2}\right)+\left({\it x_2}-{\it x_1}
 \right)\,y={\it x_1}\,\left({\it y_1}-{\it y_2}\right)+\left(
 {\it x_2}-{\it x_1}\right)\,{\it y_1}$$$$\left[ y=\frac{-\left({\it x_1}-x\right)\,{\it y_2}-\left(x-
 {\it x_2}\right)\,{\it y_1}}{{\it x_2}-{\it x_1}} \right] $$\>$getLineEquation(lineThrough(A,[x1,y1]),x,y) // persamaan garis melalui A dan (x1, y1)


$$\left({\it x_1}-1\right)\,y-x\,{\it y_1}=-{\it y_1}$$\>h &= perpendicular(A,lineThrough(B,C)) // h melalui A tegak lurus BC


    
                                  [2, 1, 2]
    

\>Q &= lineIntersection(c,h) // Q titik potong garis c=BC dan h


    
                                     2  6
                                    [-, -]
                                     5  5
    

\>$projectToLine(A,lineThrough(B,C)) // proyeksi A pada BC


$$\left[ \frac{2}{5} , \frac{6}{5} \right] $$\>$distance(A,Q) // jarak AQ


$$\frac{3}{\sqrt{5}}$$\>cc &= circleThrough(A,B,C); $cc // (titik pusat dan jari-jari) lingkaran melalui A, B, C


$$\left[ \frac{7}{6} , \frac{7}{6} , \frac{5}{3\,\sqrt{2}} \right] $$\>r&=getCircleRadius(cc); $r , $float(r) // tampilkan nilai jari-jari


$$\frac{5}{3\,\sqrt{2}}$$$$1.178511301977579$$\>$computeAngle(A,C,B) // nilai <ACB


$$\arccos \left(\frac{4}{5}\right)$$\>$solve(getLineEquation(angleBisector(A,C,B),x,y),y)[1] // persamaan garis bagi <ACB


$$y=x$$\>P &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A)); $P // titik potong 2 garis bagi sudut


$$\left[ \frac{\sqrt{2}\,\sqrt{5}+2}{6} , \frac{\sqrt{2}\,\sqrt{5}+2
 }{6} \right] $$\>P() // hasilnya sama dengan perhitungan sebelumnya


    [0.86038,  0.86038]

## Titik Potong Garis dan Lingkaran

\>A &:= [1,0]; c=circleWithCenter(A,4);

\>B &:= [1,2]; C &:= [2,1]; l=lineThrough(B,C);

\>setPlotRange(5); plotCircle(c); plotLine(l);

\>{P1,P2,f}=lineCircleIntersections(l,c);

\>P1, P2, f


    [4.64575,  -1.64575]
    [-0.645751,  3.64575]
    2

\>plotPoint(P1); plotPoint(P2):


![images/Aplikom6%20(2)-019.png](images/Aplikom6%20(2)-019.png)

\>c &= circleWithCenter(A,4) // lingkaran dengan pusat A jari-jari 4


    
                                  [1, 0, 4]
    

\>l &= lineThrough(B,C) // garis l melalui B dan C


    
                                  [1, 1, 3]
    

\>$lineCircleIntersections(l,c) | radcan, // titik potong lingkaran c dan garis l


$$\left[ \left[ \sqrt{7}+2 , 1-\sqrt{7} \right]  , \left[ 2-\sqrt{7}
  , \sqrt{7}+1 \right]  \right] $$Akan ditunjukkan bahwa sudut-sudut yang menghadap busur yang sama
adalah sama besar.


\>C=A+normalize([-2,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>C=A+normalize([-4,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>insimg;


![images/Aplikom6%20(2)-021.png](images/Aplikom6%20(2)-021.png)

## Garis Sumbu

Berikut adalah langkah-langkah menggambar garis sumbu ruas garis AB:


1. Gambar lingkaran dengan pusat A melalui B.


2. Gambar lingkaran dengan pusat B melalui A.


3. Tarik garis melalui kedua titik potong kedua lingkaran tersebut.
Garis ini merupakan garis sumbu (melalui titik tengah dan tegak lurus)
AB.


\>A=[2,2]; B=[-1,-2];

\>c1=circleWithCenter(A,distance(A,B));

\>c2=circleWithCenter(B,distance(A,B));

\>{P1,P2,f}=circleCircleIntersections(c1,c2);

\>l=lineThrough(P1,P2);

\>setPlotRange(5); plotCircle(c1); plotCircle(c2);

\>plotPoint(A); plotPoint(B); plotSegment(A,B); plotLine(l):


![images/Aplikom6%20(2)-022.png](images/Aplikom6%20(2)-022.png)

\>A &= [a1,a2]; B &= [b1,b2];

\>c1 &= circleWithCenter(A,distance(A,B));

\>c2 &= circleWithCenter(B,distance(A,B));

\>P &= circleCircleIntersections(c1,c2); P1 &= P[1]; P2 &= P[2];

\>g &= getLineEquation(lineThrough(P1,P2),x,y);

\>$solve(g,y)


$$\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}
 ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}
  \right] $$\>$solve(getLineEquation(middlePerpendicular(A,B),x,y),y)


$$\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}
 ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}
  \right] $$\>h &=getLineEquation(lineThrough(A,B),x,y);

\>$solve(h,y)


$$\left[ y=\frac{\left({\it b_2}-{\it a_2}\right)\,x-{\it a_1}\,
 {\it b_2}+{\it a_2}\,{\it b_1}}{{\it b_1}-{\it a_1}} \right] $$Perhatikan hasil kali gradien garis g dan h adalah:


$$\frac{-(b_1-a_1)}{(b_2-a_2)}\times \frac{(b_2-a_2)}{(b_1-a_1)} = -1.$$Artinya kedua garis tegak lurus.


# Contoh 3: Rumus Heron

Rumus Heron menyatakan bahwa luas segitiga dengan panjang sisi-sisi a,
b dan c adalah:


$$L = \sqrt{s(s-a)(s-b)(s-c)}\quad \text{ dengan } s=(a+b+c)/2,$$atau bisa ditulis dalam bentuk lain:


$$L = \frac{1}{4}\sqrt{(a+b+c)(b+c-a)(a+c-b)(a+b-c)}$$Untuk membuktikan hal ini kita misalkan C(0,0), B(a,0) dan A(x,y),
b=AC, c=AB. Luas segitiga ABC adalah


$$L_{\triangle ABC}=\frac{1}{2}a\times y.$$Nilai y didapat dengan menyelesaikan sistem persamaan:


$$x^2+y^2=b^2, \quad (x-a)^2+y^2=c^2.$$\>setPlotRange(-1,10,-1,8); plotPoint([0,0], "C(0,0)"); plotPoint([5.5,0], "B(a,0)");  ...  
\>    plotPoint([7.5,6], "A(x,y)");

\>plotSegment([0,0],[5.5,0], "a",25); plotSegment([5.5,0],[7.5,6],"c",15);  ...  
\>   plotSegment([0,0],[7.5,6],"b",25); 

\>plotSegment([7.5,6],[7.5,0],"t=y",25):


![images/Aplikom6%20(2)-031.png](images/Aplikom6%20(2)-031.png)

\>&remvalue(); &remvalue(a,b,c,d,x,y,u,v); &assume(a\>0); sol &= solve([x^2+y^2=b^2,(x-a)^2+y^2=c^2],[x,y])


    
                     2    2    2
                  - c  + b  + a
            [[x = --------------, y = 
                       2 a
              4      2  2      2  2    4      2  2    4
      sqrt(- c  + 2 b  c  + 2 a  c  - b  + 2 a  b  - a )
    - --------------------------------------------------], 
                             2 a
            2    2    2
         - c  + b  + a
    [x = --------------, y = 
              2 a
            4      2  2      2  2    4      2  2    4
    sqrt(- c  + 2 b  c  + 2 a  c  - b  + 2 a  b  - a )
    --------------------------------------------------]]
                           2 a
    

Agar langkah-langkah berikutnya tidak bergantung pada urutan solusi
dari solve, kedua solusi ditulis ulang secara eksplisit (hasilnya sama
dengan di atas).


\>xs &= (b^2+a^2-c^2)/(2\*a); ys &= sqrt(b^2-xs^2);

\>sol &= [[x=xs,y=-ys],[x=xs,y=ys]];

\>ysol &= y with sol[2][2]; $'y=sqrt(factor(ysol^2))


$$y=\frac{\sqrt{\left(-c+b+a\right)\,\left(c-b+a\right)\,\left(c+b-a
 \right)\,\left(c+b+a\right)}}{2\,a}$$\>function H(a,b,c) &= sqrt(factor((ysol\*a/2)^2)); $'H(a,b,c)=H(a,b,c)


$$H\left(a , b , c\right)=\frac{\sqrt{\left(-c+b+a\right)\,\left(c-b+
 a\right)\,\left(c+b-a\right)\,\left(c+b+a\right)}}{4}$$\>$'Luas=H(2,5,6) // luas segitiga dengan panjang sisi-sisi 2, 5, 6


$${\it Luas}=\frac{3\,\sqrt{39}}{4}$$\>H(3,4,5) //luas segitiga siku-siku dengan panjang sisi 3, 4, 5


    6

Agar grafik dihitung secara numerik (tanpa nilai kompleks di ujung
interval), dipakai fungsi numerik yang sama dengan rumus Heron di
atas.


\>function Hn(a,b,c) := sqrt(max((-c+b+a)\*(c-b+a)\*(c+b-a)\*(c+b+a),0))/4;

\>aspect (1.5); plot2d("Hn(3,4,x)",1,7): // Kurva luas segitiga dengan panjang sisi 3, 4, x (1<= x <=7)


![images/Aplikom6%20(2)-035.png](images/Aplikom6%20(2)-035.png)

\>&remvalue(a,b,c); // a,b,c harus bebas (c sebelumnya berisi lingkaran dari Contoh 2)

\>$solve(diff(H(a,b,c)^2,c)=0,c)


$$\left[ c=-\sqrt{b^2+a^2} , c=\sqrt{b^2+a^2} , c=0 \right] $$\>s1 &= subst(d-c,b,sol[2]); $s1


$$\left[ x=\frac{\left(d-c\right)^2-c^2+a^2}{2\,a} , y=\sqrt{\left(d-
 c\right)^2-\frac{\left(\left(d-c\right)^2-c^2+a^2\right)^2}{4\,a^2}}
  \right] $$\>function fx(a,c,d) &= rhs(s1[1]); $fx(a,c,d), function fy(a,c,d) &= rhs(s1[2]); $fy(a,c,d)


$$\frac{\left(d-c\right)^2-c^2+a^2}{2\,a}$$$$\sqrt{\left(d-c\right)^2-\frac{\left(\left(d-c\right)^2-c^2+a^2
 \right)^2}{4\,a^2}}$$\>aspect(1); plot2d(&fx(3,x,5),&fy(3,x,5),xmin=1.001,xmax=3.999,square=1):


![images/Aplikom6%20(2)-040.png](images/Aplikom6%20(2)-040.png)

$$\frac{(x-x_m)^2}{u^2}+\frac{(y-y_m)}{v^2}=1,$$\>$ratsimp((fx(a,c,d)-a/2)^2/u^2+fy(a,c,d)^2/v^2 with [u=d/2,v=sqrt(d^2-a^2)/2])


$$1$$\>eqns &= [diff(H(a,b,d-(a+b))^2,a)=0,diff(H(a,b,d-(a+b))^2,b)=0]; $eqns


$$\left[ \frac{d\,\left(d-2\,a\right)\,\left(d-2\,b\right)}{8}-\frac{
 \left(-d+2\,b+2\,a\right)\,d\,\left(d-2\,b\right)}{8}=0 , \frac{d\,
 \left(d-2\,a\right)\,\left(d-2\,b\right)}{8}-\frac{\left(-d+2\,b+2\,
 a\right)\,d\,\left(d-2\,a\right)}{8}=0 \right] $$\>$solve(eqns,[a,b])


$$\left[ \left[ a=\frac{d}{3} , b=\frac{d}{3} \right]  , \left[ a=0
  , b=\frac{d}{2} \right]  , \left[ a=\frac{d}{2} , b=0 \right]  , 
 \left[ a=\frac{d}{2} , b=\frac{d}{2} \right]  \right] $$\>&solve([diff(H(a,b,c)^2,a)=la,diff(H(a,b,c)^2,b)=la, ...  
\>      diff(H(a,b,c)^2,c)=la,a+b+c=d],[a,b,c,la])


    
                         d      d
            [[a = 0, b = -, c = -, la = 0], 
                         2      2
         d             d                d      d
    [a = -, b = 0, c = -, la = 0], [a = -, b = -, c = 0, la = 0], 
         2             2                2      2
                                3
         d      d      d       d
    [a = -, b = -, c = -, la = ---]]
         3      3      3       108
    

\>A &= at([x,y],sol[2]); $A


$$\left[ \frac{-c^2+b^2+a^2}{2\,a} , \sqrt{b^2-\frac{\left(-c^2+b^2+a
 ^2\right)^2}{4\,a^2}} \right] $$\>B &= [0,0]; $B, C &= [a,0]; $C


$$\left[ 0 , 0 \right] $$$$\left[ a , 0 \right] $$\>setPlotRange(0,5,-2,3); ...  
\>   a=4; b=3; c=2; ...  
\>   plotPoint(mxmeval("B"),"B"); plotPoint(mxmeval("C"),"C"); ...  
\>   plotPoint(mxmeval("A"),"A"):


![images/Aplikom6%20(2)-048.png](images/Aplikom6%20(2)-048.png)

\>plotSegment(mxmeval("A"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("A")):


![images/Aplikom6%20(2)-049.png](images/Aplikom6%20(2)-049.png)

\>h &= middlePerpendicular(A,B); g &= middlePerpendicular(B,C);

\>U &= lineIntersection(h,g);

\>&assume(a\>0,b\>0,c\>0); $distance(U,B) | radcan


$$\frac{i\,a\,b\,c}{\sqrt{c-b-a}\,\sqrt{c-b+a}\,\sqrt{c+b-a}\,\sqrt{c
 +b+a}}$$\>plotPoint(U()); ...  
\>   plotCircle(circleWithCenter(mxmeval("U"),mxmeval("distance(U,C)"))):


![images/Aplikom6%20(2)-051.png](images/Aplikom6%20(2)-051.png)

$$\frac{a}{\sin(\alpha)}=2r$$\>$c^2/sin(computeAngle(A,B,C))^2  | factor


$$-\frac{4\,a^2\,b^2\,c^2}{\left(c-b-a\right)\,\left(c-b+a\right)\,
 \left(c+b-a\right)\,\left(c+b+a\right)}$$# Contoh 4: Garis Euler dan Parabola

\>&remvalue(); A::=[-1,-1]; B::=[2,0]; C::=[1,2];

\>setPlotRange(3); plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");

\>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,""):


![images/Aplikom6%20(2)-054.png](images/Aplikom6%20(2)-054.png)

\>$areaTriangle(A,B,C)


$$-\frac{7}{2}$$\>c &= lineThrough(A,B)


    
                                [- 1, 3, - 2]
    

\>$getLineEquation(c,x,y)


$$3\,y-x=-2$$\>$getHesseForm(c,x,y,C), $at(%,[x=C[1],y=C[2]])


$$\frac{3\,y-x+2}{\sqrt{10}}$$$$\frac{7}{\sqrt{10}}$$\>LL &= circleThrough(A,B,C); $getCircleEquation(LL,x,y)


$$\left(y-\frac{5}{14}\right)^2+\left(x-\frac{3}{14}\right)^2=\frac{
 325}{98}$$\>O &= getCircleCenter(LL); $O


$$\left[ \frac{3}{14} , \frac{5}{14} \right] $$\>plotCircle(LL()); plotPoint(O(),"O"):


![images/Aplikom6%20(2)-061.png](images/Aplikom6%20(2)-061.png)

\>H &= lineIntersection(perpendicular(A,lineThrough(C,B)),...  
\>     perpendicular(B,lineThrough(A,C))); $H


$$\left[ \frac{11}{7} , \frac{2}{7} \right] $$\>el &= lineThrough(H,O); $getLineEquation(el,x,y)


$$-\frac{19\,y}{14}-\frac{x}{14}=-\frac{1}{2}$$\>plotPoint(H(),"H"); plotLine(el(),"Garis Euler"):


![images/Aplikom6%20(2)-064.png](images/Aplikom6%20(2)-064.png)

\>M &= (A+B+C)/3; $getLineEquation(el,x,y) with [x=M[1],y=M[2]]


$$-\frac{1}{2}=-\frac{1}{2}$$\>plotPoint(M(),"M"): // titik berat


![images/Aplikom6%20(2)-066.png](images/Aplikom6%20(2)-066.png)

\>$distance(M,H)/distance(M,O)|radcan


$$2$$\>$computeAngle(A,C,B), degprint(%())


$$\arccos \left(\frac{4}{\sqrt{5}\,\sqrt{13}}\right)$$    60°15'18.43''

\>Q &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A))|radcan; $Q


$$\left[ \frac{\left(2^{\frac{3}{2}}+1\right)\,\sqrt{5}\,\sqrt{13}-15
 \,\sqrt{2}+3}{14} , \frac{\left(\sqrt{2}-3\right)\,\sqrt{5}\,\sqrt{
 13}+5\,2^{\frac{3}{2}}+5}{14} \right] $$\>r &= distance(Q,projectToLine(Q,lineThrough(A,B)))|ratsimp; $r


$$\frac{\sqrt{\left(-41\,\sqrt{2}-31\right)\,\sqrt{5}\,\sqrt{13}+115
 \,\sqrt{2}+614}}{7\,\sqrt{2}}$$\>LD &=  circleWithCenter(Q,r); // Lingkaran dalam

\>color(5); plotCircle(LD()):


![images/Aplikom6%20(2)-071.png](images/Aplikom6%20(2)-071.png)

## Parabola

Selanjutnya akan dicari persamaan tempat kedudukan titik-titik yang
berjarak sama ke titik C dan ke garis AB.


\>p &= getHesseForm(lineThrough(A,B),x,y,C)-distance([x,y],C); $p='0


$$\frac{3\,y-x+2}{\sqrt{10}}-\sqrt{\left(2-y\right)^2+\left(1-x
 \right)^2}=0$$Persamaan tersebut dapat digambar menjadi satu dengan gambar
sebelumnya.


\>plot2d(p,level=0,add=1,contourcolor=6):


![images/Aplikom6%20(2)-073.png](images/Aplikom6%20(2)-073.png)

\>akar &= solve(getHesseForm(lineThrough(A,B),x,y,C)^2-distance([x,y],C)^2,y)


    
            [y = - 3 x - sqrt(70) sqrt(9 - 2 x) + 26, 
                                  y = - 3 x + sqrt(70) sqrt(9 - 2 x) + 26]
    

$$y=-3\,x-\sqrt{70}\,\sqrt{9-2\,x}+26$$\>plot2d(&rhs(akar[1]),add=1):


![images/Aplikom6%20(2)-075.png](images/Aplikom6%20(2)-075.png)

\>function g(x) &= rhs(akar[1]); $'g(x)= g(x)// fungsi yang mendefinisikan kurva di atas


$$g\left(x\right)=-3\,x-\sqrt{70}\,\sqrt{9-2\,x}+26$$\>T &=[-1, g(-1)]; // ambil sebarang titik pada kurva tersebut

\>dTC &= distance(T,C); $fullratsimp(dTC), $float(%) // jarak T ke C


$$\sqrt{1503-54\,\sqrt{11}\,\sqrt{70}}$$$$2.135605779339061$$\>U &= projectToLine(T,lineThrough(A,B)); $U // proyeksi T pada garis AB 


$$\left[ \frac{80-3\,\sqrt{11}\,\sqrt{70}}{10} , \frac{20-\sqrt{11}\,
 \sqrt{70}}{10} \right] $$\>dU2AB &= distance(T,U); $fullratsimp(dU2AB), $float(%) // jarak T ke AB


$$\sqrt{1503-54\,\sqrt{11}\,\sqrt{70}}$$$$2.135605779339061$$Ternyata jarak T ke C sama dengan jarak T ke AB. Berikut dicoba
beberapa titik T yang lain.


\>xs=[-2,-1,0,1,2,3]; H=zeros(cols(xs),2);

\>loop 1 to cols(xs); T2=[xs[#],g(xs[#])]; H[#]=[distance(T2,C),distance(T2,projectToLine(T2,lineThrough(A,B)))]; end;

\>H // kolom 1: jarak ke C, kolom 2: jarak ke garis AB. Keduanya selalu sama.


           3.0046        3.0046 
          2.13561       2.13561 
          1.48646       1.48646 
          1.13594       1.13594 
          1.22543       1.22543 
          2.06366       2.06366 

\>T2=[0,g(0)]; U2=projectToLine(T2,lineThrough(A,B)); color(3);

\>plotPoint(T2,"T2"); plotSegment(T2,C,""); plotSegment(T2,U2,""); color(1):


![images/Aplikom6%20(2)-082.png](images/Aplikom6%20(2)-082.png)

# Contoh 5: Trigonometri Rasional

\>load geometry;

\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg(30);


![images/Aplikom6%20(2)-083.png](images/Aplikom6%20(2)-083.png)

$$\sin(w_a)=\frac{a}{c},$$\>wa := arcsin(3/5); degprint(wa)


    36°52'11.63''

\>a &= 3^2; b &= 4^2; c &= 5^2; &a+b=c


    
                                   25 = 25
    

$$s_a = \sin(\alpha)^2 = \frac{a}{c},$$\>sa &= a/c; $sa


$$\frac{9}{25}$$\>fracprint(sin(wa)^2)


    9/25

$$(c+b-a)^2 = 4 b c \, (1-s_a)$$\>$crosslaw(aa,bb,cc,saa)


$$\left[ \left({\it bb}-{\it aa}+\frac{7}{6}\right)^2 , \left(
 {\it bb}-{\it aa}+\frac{7}{6}\right)^2 , \left({\it bb}-{\it aa}+
 \frac{5}{3\,\sqrt{2}}\right)^2 \right] =\left[ \frac{14\,{\it bb}\,
 \left(1-{\it saa}\right)}{3} , \frac{14\,{\it bb}\,\left(1-{\it saa}
 \right)}{3} , \frac{5\,2^{\frac{3}{2}}\,{\it bb}\,\left(1-{\it saa}
 \right)}{3} \right] $$\>$crosslaw(a,b,c,sa)


$$1024=1024$$\>$crosslaw(a,b,c,x), $solve(%,x)


$$1024=1600\,\left(1-x\right)$$$$\left[ x=\frac{9}{25} \right] $$\>$solve(crosslaw(aa,bb,cc,x),x)


$$\left[ \left[ \frac{168\,{\it bb}\,x+36\,{\it bb}^2+\left(-72\,
 {\it aa}-84\right)\,{\it bb}+36\,{\it aa}^2-84\,{\it aa}+49}{36} , 
 \frac{168\,{\it bb}\,x+36\,{\it bb}^2+\left(-72\,{\it aa}-84\right)
 \,{\it bb}+36\,{\it aa}^2-84\,{\it aa}+49}{36} , \frac{15\,2^{\frac{
 5}{2}}\,{\it bb}\,x+18\,{\it bb}^2+\left(-36\,{\it aa}-15\,2^{\frac{
 3}{2}}\right)\,{\it bb}+18\,{\it aa}^2-15\,2^{\frac{3}{2}}\,{\it aa}
 +25}{18} \right] =0 \right] $$\>$spread(a,b,c)


$$\frac{9}{25}$$$$a, \quad a, \quad \frac{4a}{7}$$\>$spread(a,a,4\*a/7)


$$\frac{6}{7}$$\>degprint(arcsin(sqrt(6/7)))


    67°47'32.44''

## Contoh Lain

\>A&:=[1,2]; B&:=[4,3]; C&:=[0,4]; ...  
\>   setPlotRange(-1,5,1,7); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


![images/Aplikom6%20(2)-096.png](images/Aplikom6%20(2)-096.png)

\>$distance(A,B)


$$\sqrt{10}$$\>c &= quad(A,B); $c, b &= quad(A,C); $b, a &= quad(B,C); $a,


$$10$$$$5$$$$17$$$$A=<1,2>\quad B=<4,3>,\quad C=<0,4>$$$$\mathbf{a}=C-B=<-4,1>,\quad \mathbf{c}=A-B=<-3,-1>,\quad \beta=\angle ABC$$$$\mathbf{a}.\mathbf{c}=|\mathbf{a}|.|\mathbf{c}|\cos \beta$$$$\cos \angle ABC =\cos\beta=\frac{\mathbf{a}.\mathbf{c}}{|\mathbf{a}|.|\mathbf{c}|}=\frac{12-1}{\sqrt{17}\sqrt{10}}=\frac{11}{\sqrt{17}\sqrt{10}}$$\>wb &= computeAngle(A,B,C); $wb, $(wb/pi\*180)()


$$\arccos \left(\frac{11}{\sqrt{10}\,\sqrt{17}}\right)$$    32.4711922908

\>$crosslaw(a,b,c,x), $solve(%,x), //(b+c-a)^=4b.c(1-x)


$$4=200\,\left(1-x\right)$$$$\left[ x=\frac{49}{50} \right] $$\>sb &= spread(b,a,c); $sb


$$\frac{49}{170}$$\>$sin(computeAngle(A,B,C))^2


$$\frac{49}{170}$$$$s_b=\frac{h_a}{c}$$\>ha &= c\*sb; $ha


$$\frac{49}{17}$$\>$sqrt(ha)


$$\frac{7}{\sqrt{17}}$$\>$sqrt(ha)\*sqrt(a)/2


$$\frac{7}{2}$$\>$areaTriangle(B,A,C)


$$\frac{7}{2}$$## Rumus Heron dengan Spread

\>&remvalue(a,b,c,sb,ha);

\>$spread(b^2,c^2,a^2), $factor(%\*c^2\*a^2/4)


$$\frac{-c^4-\left(-2\,b^2-2\,a^2\right)\,c^2-b^4+2\,a^2\,b^2-a^4}{4
 \,a^2\,c^2}$$$$\frac{\left(-c+b+a\right)\,\left(c-b+a\right)\,\left(c+b-a\right)\,
 \left(c+b+a\right)}{16}$$## Aturan Triple Spread

\>&remvalue(sa,sb,sc); $triplespread(sa,sb,sc)


$$\left({\it sc}+{\it sb}+{\it sa}\right)^2=2\,\left({\it sc}^2+
 {\it sb}^2+{\it sa}^2\right)+4\,{\it sa}\,{\it sb}\,{\it sc}$$$$\alpha+\beta+\gamma=\pi$$$$\alpha, \pi-\alpha$$$$\alpha+\beta=\gamma$$$$\alpha+\beta+\gamma=0$$\>$solve(triplespread(x,x,x),x)


$$\left[ x=\frac{3}{4} , x=0 \right] $$\>$triplespread(x,y,1), $solve(%,x)


$$\left(y+x+1\right)^2=2\,\left(y^2+x^2+1\right)+4\,x\,y$$$$\left[ x=1-y \right] $$\>$solve(triplespread(a,a,x),x), function doublespread(a) &= factor(rhs(%[1]))


$$\left[ x=4\,a-4\,a^2 , x=0 \right] $$    
                                - 4 (a - 1) a
    

## Garis Bagi Sudut

\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


![images/Aplikom6%20(2)-126.png](images/Aplikom6%20(2)-126.png)

\>&remvalue(a,b,c);

\>$triplespread(x,x,a/(a+b)), $solve(%,x), sa2 &= rhs(%[1]); $sa2


$$\left(2\,x+\frac{a}{b+a}\right)^2=2\,\left(2\,x^2+\frac{a^2}{\left(
 b+a\right)^2}\right)+\frac{4\,a\,x^2}{b+a}$$$$\left[ x=\frac{-\sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a} , x=\frac{
 \sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a} \right] $$$$\frac{-\sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a}$$\>$sa2 with [a=3^2,b=4^2]


$$\frac{1}{10}$$\>wa2 := arcsin(sqrt(1/10)); degprint(wa2)


    18°26'5.82''

\>P := [0,tan(wa2)\*4]


    [0,  1.33333]

\>plotPoint(P,"P"); plotSegment(A,P):


![images/Aplikom6%20(2)-131.png](images/Aplikom6%20(2)-131.png)

\>computeAngle(C,A,P), computeAngle(P,A,B)


    0.321750554397
    0.321750554397

$$\frac{BC}{\sin(w_a)} = \frac{AC}{\sin(w_b)} = \frac{AB}{\sin(w_c)}$$$$\frac{a}{s_a} = \frac{b}{s_b} = \frac{c}{s_b}$$\>&factor(ratsimp(b/(1-sa2))); bisa &= %; $bisa


$$\frac{2\,b\,\left(b+a\right)}{\sqrt{b}\,\sqrt{b+a}+b+a}$$\>sqrt(mxmeval("at(bisa,[a=3^2,b=4^2])")), distance(A,P)


    4.21637021356
    4.21637021356

\>py&=factor(ratsimp(sa2\*bisa)); $py


$$-\frac{b\,\left(\sqrt{b}\,\sqrt{b+a}-b-a\right)}{\sqrt{b}\,\sqrt{b+
 a}+b+a}$$\>sqrt(mxmeval("at(py,[a=3^2,b=4^2])"))


    1.33333333333

## Sudut Tali Busur

\>setPlotRange(1.2); ...  
\>   color(1); plotCircle(circleWithCenter([0,0],1)); ...  
\>   A:=[cos(1),sin(1)]; B:=[cos(2),sin(2)]; C:=[cos(6),sin(6)]; ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   color(3); plotSegment(A,B,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   color(1); O:=[0,0];  plotPoint(O,"0"); ...  
\>   plotSegment(A,O); plotSegment(B,O); plotSegment(C,O,"r"); ...  
\>   insimg;


![images/Aplikom6%20(2)-136.png](images/Aplikom6%20(2)-136.png)

\>&remvalue(a,b,c,r); // hapus nilai-nilai sebelumnya untuk perhitungan baru

\>rabc &= rhs(solve(triplespread(spread(b,r,r),spread(a,r,r),spread(c,r,r)),r)[4]); $rabc


$$-\frac{a\,b\,c}{c^2-2\,b\,c+a\,\left(-2\,c-2\,b\right)+b^2+a^2}$$\>function periradius(a,b,c) &= rabc;

\>a:=quadrance(B,C); b:=quadrance(A,C); c:=quadrance(A,B);

\>periradius(a,b,c)


    1

\>$spread(b,a,c)\*rabc | ratsimp


$$\frac{b}{4}$$\>$doublespread(b/(4\*r))-spread(b,r,r) | ratsimp


$$0$$# Contoh 6: Jarak Minimal pada Bidang

## Catatan Pendahuluan

\>&remvalue();

\>A=[-1,-1];

\>function d1(x,y):=sqrt((x-A[1])^2+(y-A[2])^2)

\>fcontour("d1",xmin=-2,xmax=0,ymin=-2,ymax=0,hue=1, ...  
\>   title="Jika tampak ellips, atur jendela menjadi persegi"):


![images/Aplikom6%20(2)-140.png](images/Aplikom6%20(2)-140.png)

\>plot3d("d1",xmin=-2,xmax=0,ymin=-2,ymax=0):


![images/Aplikom6%20(2)-141.png](images/Aplikom6%20(2)-141.png)

## Dua Titik

\>B=[1,-1];

\>function d2(x,y):=d1(x,y)+sqrt((x-B[1])^2+(y-B[2])^2)

\>fcontour("d2",xmin=-2,xmax=2,ymin=-3,ymax=1,hue=1):


![images/Aplikom6%20(2)-142.png](images/Aplikom6%20(2)-142.png)

\>plot3d("d2",xmin=-2,xmax=2,ymin=-3,ymax=1):


![images/Aplikom6%20(2)-143.png](images/Aplikom6%20(2)-143.png)

\>plot2d("abs(x+1)+abs(x-1)",xmin=-3,xmax=3):


![images/Aplikom6%20(2)-144.png](images/Aplikom6%20(2)-144.png)

## Tiga Titik

\>C=[-4,1];

\>function d3(x,y):=d2(x,y)+sqrt((x-C[1])^2+(y-C[2])^2)

\>plot3d("d3",xmin=-5,xmax=3,ymin=-4,ymax=4);

\>insimg;


![images/Aplikom6%20(2)-145.png](images/Aplikom6%20(2)-145.png)

\>fcontour("d3",xmin=-4,xmax=1,ymin=-2,ymax=2,hue=1,title="Titik minimum berada di A");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


![images/Aplikom6%20(2)-146.png](images/Aplikom6%20(2)-146.png)

\>C=[-0.5,1];

\>plot3d("d3",xmin=-2,xmax=2,ymin=-2,ymax=2):


![images/Aplikom6%20(2)-147.png](images/Aplikom6%20(2)-147.png)

\>fcontour("d3",xmin=-2,xmax=2,ymin=-2,ymax=2,hue=1,title="Titik Fermat");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


![images/Aplikom6%20(2)-148.png](images/Aplikom6%20(2)-148.png)

## Empat Titik

\>D=[1,1];

\>function d4(x,y):=d3(x,y)+sqrt((x-D[1])^2+(y-D[2])^2)

\>plot3d("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5):


![images/Aplikom6%20(2)-149.png](images/Aplikom6%20(2)-149.png)

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],points=1,add=1,color=12);

\>insimg;


![images/Aplikom6%20(2)-150.png](images/Aplikom6%20(2)-150.png)

\>function f(x):=d4(x[1],x[2])

\>neldermin("f",[0.2,0.2])


    [0.142858,  0.142857]

\>C=[-1,1];

\>plot3d("d4",xmin=-1,xmax=1,ymin=-1,ymax=1):


![images/Aplikom6%20(2)-151.png](images/Aplikom6%20(2)-151.png)

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],add=1,color=12,points=1);

\>insimg;


![images/Aplikom6%20(2)-152.png](images/Aplikom6%20(2)-152.png)

# Contoh 7: Bola Dandelin dengan Povray

\>load geometry;

\>g1 &= lineThrough([0,0],[1,a])


    
                                 [- a, 1, 0]
    

\>g2 &= lineThrough([0,0],[-1,a])


    
                                [- a, - 1, 0]
    

\>g &= lineThrough([-1,0],[1,1])


    
                                 [- 1, 2, 1]
    

\>setPlotRange(-1,1,0,2);

\>color(black); plotLine(g(),"")

\>a:=2; color(blue); plotLine(g1(),""), plotLine(g2(),""):


![images/Aplikom6%20(2)-153.png](images/Aplikom6%20(2)-153.png)

\>P &= [0,u]


    
                                    [0, u]
    

\>d1 &= distance(P,projectToLine(P,g1)); $d1


$$\sqrt{\left(\frac{a^2\,u}{a^2+1}-u\right)^2+\frac{a^2\,u^2}{\left(a
 ^2+1\right)^2}}$$\>d &= distance(P,projectToLine(P,g)); $d


$$\sqrt{\left(\frac{u+2}{5}-u\right)^2+\frac{\left(2\,u-1\right)^2}{
 25}}$$\>sol &= solve(d1^2=d^2,u); $sol


$$\left[ u=\frac{-\sqrt{5}\,\sqrt{a^2+1}+2\,a^2+2}{4\,a^2-1} , u=
 \frac{\sqrt{5}\,\sqrt{a^2+1}+2\,a^2+2}{4\,a^2-1} \right] $$\>u := sol()


    [0.333333,  1]

\>dd := d()


    [0.149071,  0.447214]

\>color(red);

\>plotCircle(circleWithCenter([0,u[1]],dd[1]),"");

\>plotCircle(circleWithCenter([0,u[2]],dd[2]),"");

\>insimg;


![images/Aplikom6%20(2)-157.png](images/Aplikom6%20(2)-157.png)

## Gambar dengan Povray

\>load povray;

\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

\>povstart(zoom=11,center=[0,0,0.5],height=10°,angle=140°);

\>writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));

\>writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));

\>writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));

\>gp=g();

\>pc=povcone([0,0,0],0,[0,0,a],1,"");

\>vp=[gp[1],0,gp[2]]; dp=gp[3];

\>writeln(povplane(vp,dp,povlook(blue,0.5),pc));

\>function turnz (v) := [-v[2],v[1],v[3]]

\>P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);

\>writeln(povpoint(P1,povlook(yellow)));

\>P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);

\>writeln(povpoint(P2,povlook(yellow)));

\>P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];

\>writeln(povpoint(P3,povlook(yellow)));

\>P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];

\>writeln(povpoint(P4,povlook(yellow)));

\>t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)\*(P2-P1);

\>writeln(povpoint(P5,povlook(yellow)));

\>writeln(povsegment(P1,P2,povlook(yellow)));

\>writeln(povsegment(P5,P3,povlook(yellow)));

\>writeln(povsegment(P5,P4,povlook(yellow)));

\>pcw=povcone([0,0,0],0,[0,0,a],1.01);

\>pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc1],povlook(gray)));

\>pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc2],povlook(gray)));

\>povend();


![images/Aplikom6%20(2)-158.png](images/Aplikom6%20(2)-158.png)

\>function scene () ...


    global a,u,dd,g,g1,defaultpointsize;
    writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));
    writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));
    writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));
    gp=g();
    pc=povcone([0,0,0],0,[0,0,a],1,"");
    vp=[gp[1],0,gp[2]]; dp=gp[3];
    writeln(povplane(vp,dp,povlook(blue,0.5),pc));
    P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);
    writeln(povpoint(P1,povlook(yellow)));
    P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);
    writeln(povpoint(P2,povlook(yellow)));
    P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];
    writeln(povpoint(P3,povlook(yellow)));
    P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];
    writeln(povpoint(P4,povlook(yellow)));
    t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)*(P2-P1);
    writeln(povpoint(P5,povlook(yellow)));
    writeln(povsegment(P1,P2,povlook(yellow)));
    writeln(povsegment(P5,P3,povlook(yellow)));
    writeln(povsegment(P5,P4,povlook(yellow)));
    pcw=povcone([0,0,0],0,[0,0,a],1.01);
    pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);
    writeln(povintersection([pcw,pc1],povlook(gray)));
    pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);
    writeln(povintersection([pcw,pc2],povlook(gray)));
    endfunction
</pre>
\>povanaglyph("scene",zoom=11,center=[0,0,0.5],height=10°,angle=140°);


![images/Aplikom6%20(2)-159.png](images/Aplikom6%20(2)-159.png)

# Contoh 8: Geometri Bumi

\>load "spherical.e";

\>FMIPA=[rad(-7,-46.467),rad(110,23.05)]


    [-0.13569,  1.92657]

\>sposprint(FMIPA) // posisi garis lintang dan garis bujur FMIPA UNY


    S 7°46.467' E 110°23.050'

\>Solo=[rad(-7,-34.333),rad(110,49.683)]; Semarang=[rad(-6,-59.05),rad(110,24.533)];

\>sposprint(Solo), sposprint(Semarang),


    S 7°34.333' E 110°49.683'
    S 6°59.050' E 110°24.533'

\>br=svector(FMIPA,Solo); degprint(br[1]), br[2]\*rearth(7°)-\>km // perkiraan jarak FMIPA-Solo


    65°20'26.60''
    53.8945384608

perkiraan jarak FMIPA-Semarang


\>esdist(FMIPA,Semarang)-\>" km"


    88.0114026318 km

\>sdegprint(esdir(FMIPA,Solo))


         65.34°

\>asum=sangle(Solo,FMIPA,Semarang)+sangle(FMIPA,Solo,Semarang)+sangle(FMIPA,Semarang,Solo); degprint(asum)


    180°0'10.77''

perkiraan luas segitiga FMIPA-Solo-Semarang


\>(asum-pi)\*rearth(48°)^2-\>" km^2"


    2116.02948749 km^2

perkiraan yang sama dengan fungsi esarea()


\>esarea(Solo,FMIPA,Semarang)-\>" km^2"


    2123.64310526 km^2

\>v=svector(FMIPA,Solo); sposprint(saddvector(FMIPA,v)), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

\>sposprint(esadd(FMIPA,esdir(FMIPA,Solo),esdist(FMIPA,Solo))), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

Contoh berikutnya adalah Tugu Jogja dan Monas Jakarta (menggunakan
Google Earth untuk mencari koordinatnya).


\>Tugu=[-7.7833°,110.3661°]; Monas=[-6.175°,106.811944°];

\>sposprint(Tugu), sposprint(Monas)


    S 7°46.998' E 110°21.966'
    S 6°10.500' E 106°48.717'

perkiraan jarak Tugu Jogja - Monas Jakarta


\>esdist(Tugu,Monas)-\>" km"


    431.565659488 km

\>degprint(esdir(Tugu,Monas))


    294°17'2.85''

\>sposprint(esadd(Tugu,esdir(Tugu,Monas),esdist(Tugu,Monas)))


    S 6°10.500' E 106°48.717'

\>sposprint(Monas),


    S 6°10.500' E 106°48.717'

\>dist=esdist(Tugu,Monas); hd=esdir(Tugu,Monas);

\>p=Tugu; loop 1 to 10; p=esadd(p,hd,dist/10); end;

\>sposprint(p), skmprint(esdist(p,Monas))


    S 6°11.250' E 106°48.372'
         1.529km

\>P1=[30°,10°]; P2=[30°,50°];

\>sdegprint(esdir(P1,P2))


         79.69°

\>p=P1;  dist=esdist(P1,P2); ...  
\>     loop 1 to 10; dir=esdir(p,P2); sdegprint(dir), p=esadd(p,dir,dist/10); end;


         79.69°
         81.67°
         83.71°
         85.78°
         87.89°
         90.00°
         92.12°
         94.22°
         96.29°
         98.33°

\>skmprint(esdist(p,P2))


         0.203km

\>p=Tugu; dist=esdist(Tugu,Monas); ...  
\>     loop 1 to 100; p=esadd(p,esdir(p,Monas),dist/100); end;

\>skmprint(esdist(p,Monas))


         0.000km

\>load spherical; v=navigate(Tugu,Monas,10); ...  
\>     loop 1 to rows(v); sposprint(v[#]), end;


    S 7°46.998' E 110°21.966'
    S 7°37.422' E 110°0.573'
    S 7°27.829' E 109°39.196'
    S 7°18.219' E 109°17.834'
    S 7°8.592' E 108°56.488'
    S 6°58.948' E 108°35.157'
    S 6°49.289' E 108°13.841'
    S 6°39.614' E 107°52.539'
    S 6°29.924' E 107°31.251'
    S 6°20.219' E 107°9.977'
    S 6°10.500' E 106°48.717'

\>function testplot ...


    useglobal;
    plotearth;
    plotpos(Tugu,"Tugu Jogja"); plotpos(Monas,"Tugu Monas");
    plotposline(v);
    endfunction
</pre>
\>plot3d("testplot",angle=25, height=6,\>own,\>user,zoom=4):


![images/Aplikom6%20(2)-160.png](images/Aplikom6%20(2)-160.png)

\>plot3d("testplot",angle=25,height=6,distance=5,own=1,anaglyph=1,zoom=4):


![images/Aplikom6%20(2)-161.png](images/Aplikom6%20(2)-161.png)

# Contoh 9: Menggambar Segi Banyak, Ellips, Parabola, dan Hiperbola

Fungsi-fungsi pada file geometry.e dapat menggambar titik, ruas garis,
garis, dan lingkaran. Objek-objek lain, yaitu segi banyak, ellips,
parabola, dan hiperbola, digambar dengan menggabungkan fungsi-fungsi
tersebut dengan perintah plot2d pada bidang koordinat yang sama.


\>load geometry;


## Segi Banyak

Segi banyak digambar dengan menghubungkan titik-titik sudutnya secara
berurutan menggunakan ruas garis. Berikut adalah segi-5 yang kelima
titik sudutnya diketahui.


\>aspect(1); setPlotRange(-5,5,-5,5); color(1);

\>V=[-4,-2]\_[3,-3]\_[4,2]\_[0,4]\_[-3,3]; // titik-titik sudut disusun per baris

\>n=rows(V); // banyak titik sudut

\>loop 1 to n; plotSegment(V[#],V[mod(#,n)+1],""); plotPoint(V[#]); end;

\>insimg;


![images/Aplikom6%20(2)-162.png](images/Aplikom6%20(2)-162.png)

Untuk segi-n beraturan dengan pusat O dan jari-jari lingkaran luar r,
titik-titik sudutnya adalah (O1+r cos t, O2+r sin t) dengan t
kelipatan 360°/n. Berikut adalah fungsi untuk menggambarnya.


\>function plotSegiN (O,n,r) ...


      t=(0:n-1)*2*pi/n+pi/2;
      V=(O[1]+r*cos(t))'|(O[2]+r*sin(t))';
      loop 1 to n; plotSegment(V[#],V[mod(#,n)+1],""); end;
      plotPoint(O,"O");
    endfunction
</pre>
Gambar segi-6 beraturan dan segi-3 beraturan dengan pusat dan
lingkaran luar yang sama.


\>aspect(1); setPlotRange(-4,4,-4,4); plotCircle(circleWithCenter([0,0],3));

\>color(2); plotSegiN([0,0],6,3); color(3); plotSegiN([0,0],3,3):


![images/Aplikom6%20(2)-163.png](images/Aplikom6%20(2)-163.png)

## Ellips

Ellips dengan pusat M, setengah sumbu mendatar a, dan setengah sumbu
tegak b memiliki persamaan parameter x=M1+a cos t dan y=M2+b sin t
dengan 0&lt;=t&lt;=2pi. Kedua titik fokusnya berjarak c=sqrt(a^2-b^2) dari
pusat (untuk a&gt;b).


\>aspect(1); setPlotRange(-6,8,-6,8); color(1);

\>M=[1,0]; a=5; b=3; c=sqrt(a^2-b^2) // pusat, setengah sumbu a dan b, serta jarak fokus c


    4

\>t=(0:200)\*2\*pi/200; plot2d(M[1]+a\*cos(t),M[2]+b\*sin(t),add=1);

\>F1=M-[c,0]; F2=M+[c,0]; // titik-titik fokus

\>T=[M[1]+a\*cos(1),M[2]+b\*sin(1)]; // sebuah titik pada ellips

\>plotPoint(M,"M"); plotPoint(F1,"F1"); plotPoint(F2,"F2"); plotPoint(T,"T"):


![images/Aplikom6%20(2)-164.png](images/Aplikom6%20(2)-164.png)

Setiap titik pada ellips memiliki jumlah jarak ke kedua fokus yang
sama, yaitu 2a.


\>distance(T,F1)+distance(T,F2)


    10

## Parabola dari Fungsi Kuadrat

Grafik fungsi kuadrat y=ax^2+bx+c adalah parabola dengan puncak di
titik (-b/(2a), c-b^2/(4a)) dan sumbu simetri x=-b/(2a).


\>setPlotRange(-6,10,-6,10); color(1);

\>a=1/4; b=-1; c=-2; S=[-b/(2\*a),c-b^2/(4\*a)] // koefisien dan titik puncak


    [2,  -3]

\>plot2d("a\*x^2+b\*x+c",add=1); // gambar parabola

\>plotPoint(S,"S"); plotLine(lineThrough(S,[S[1],0]),""):


![images/Aplikom6%20(2)-165.png](images/Aplikom6%20(2)-165.png)

## Hiperbola

Hiperbola x^2/a^2-y^2/b^2=1 digambar dengan persamaan parameter x=a
cosh t dan y=b sinh t (cabang kanan), serta x=-a cosh t dan y=b sinh t
(cabang kiri). Titik-titik fokusnya (-c,0) dan (c,0) dengan
c=sqrt(a^2+b^2), sedangkan asimtotnya y=(b/a)x dan y=-(b/a)x.


\>aspect(1); setPlotRange(-8,8,-8,8); color(1);

\>a=3; b=2; c=sqrt(a^2+b^2) // setengah sumbu a dan b, serta jarak fokus c


    3.60555127546

\>t=(-150:150)\*1.5/150;

\>plot2d(a\*cosh(t),b\*sinh(t),add=1); plot2d(-a\*cosh(t),b\*sinh(t),add=1);

\>color(5); plotLine(lineThrough([0,0],[a,b])); plotLine(lineThrough([0,0],[a,-b]));

\>color(1); plotPoint([-c,0],"F1"); plotPoint([c,0],"F2"):


![images/Aplikom6%20(2)-166.png](images/Aplikom6%20(2)-166.png)

Setiap titik pada hiperbola memiliki selisih jarak ke kedua fokus
sebesar 2a (mutlak).


\>T=[a\*cosh(1),b\*sinh(1)]; abs(distance(T,[-c,0])-distance(T,[c,0]))


    6

# Contoh 10: Titik Tengah, Garis Berat, dan Titik Berat Segitiga

Titik tengah ruas garis AB adalah (A+B)/2. Garis berat segitiga adalah
garis yang ditarik dari suatu titik sudut ke titik tengah sisi di
hadapannya. Ketiga garis berat berpotongan di satu titik, yaitu titik
berat segitiga.


\>aspect(1); setPlotRange(-1,7,-1,7); color(1);

\>A=[0,0]; B=[6,0]; C=[2,5]; // titik-titik sudut segitiga ABC

\>Ma=(B+C)/2, Mb=(A+C)/2, Mc=(A+B)/2 // titik tengah sisi BC, AC, dan AB


    [4,  2.5]
    [1,  2.5]
    [3,  0]

\>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");

\>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,"");

\>plotPoint(Ma,"Ma"); plotPoint(Mb,"Mb"); plotPoint(Mc,"Mc");


Persamaan ketiga garis berat (dalam bentuk [a,b,c] untuk ax+by=c):


\>ga=lineThrough(A,Ma); gb=lineThrough(B,Mb); gc=lineThrough(C,Mc);

\>ga, gb, gc


    [-2.5,  4,  0]
    [-2.5,  -5,  -15]
    [5,  1,  15]

\>color(5); plotSegment(A,Ma,""); plotSegment(B,Mb,""); plotSegment(C,Mc,""); color(1);


Titik berat G adalah titik potong garis-garis berat.


\>G=lineIntersection(ga,gb) // titik potong dua garis berat


    [2.66667,  1.66667]

\>plotPoint(G,"G"):


![images/Aplikom6%20(2)-167.png](images/Aplikom6%20(2)-167.png)

Garis berat yang ketiga juga melalui G, dan G sama dengan rata-rata
ketiga titik sudut.


\>lineIntersection(gb,gc), (A+B+C)/3


    [2.66667,  1.66667]
    [2.66667,  1.66667]

Titik berat membagi setiap garis berat dengan perbandingan 2:1.


\>distance(A,G)/distance(G,Ma)


    2

Dengan Maxima, hasilnya dapat dinyatakan secara eksak.


\>&remvalue(); A &:= [0,0]; B &:= [6,0]; C &:= [2,5];

\>Ma &= (B+C)/2; Mb &= (A+C)/2; $Ma, $Mb // titik tengah sisi BC dan AC


$$\left[ 4 , \frac{5}{2} \right] $$$$\left[ 1 , \frac{5}{2} \right] $$\>ga &= lineThrough(A,Ma); gb &= lineThrough(B,Mb); // dua garis berat

\>$getLineEquation(ga,x,y), $getLineEquation(gb,x,y) // persamaan kedua garis berat


$$4\,y-\frac{5\,x}{2}=0$$$$-5\,y-\frac{5\,x}{2}=-15$$\>G &= lineIntersection(ga,gb); $G // titik berat


$$\left[ \frac{8}{3} , \frac{5}{3} \right] $$\>$G-(A+B+C)/3 // hasilnya [0,0], artinya G=(A+B+C)/3


$$\left[ 0 , 0 \right] $$# Contoh 11: Persamaan Lingkaran yang Melalui Tiga Titik

Lingkaran yang melalui tiga titik A, B, dan C yang tidak segaris
adalah lingkaran luar segitiga ABC. Hasil fungsi circleThrough berupa
vektor [x,y,r] dengan (x,y) adalah titik pusat dan r adalah jari-jari
lingkaran.


\>aspect(1); setPlotRange(-6,10,-3,13); color(1);

\>A=[5,7]; B=[-2,6]; C=[7,3]; // tiga titik yang diketahui

\>c=circleThrough(A,B,C) // lingkaran melalui A, B, dan C


    [2,  3,  5]

\>O=getCircleCenter(c), r=getCircleRadius(c) // titik pusat dan jari-jari


    [2,  3]
    5

\>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); plotPoint(O,"O");

\>plotCircle(c,"Lingkaran melalui A, B, C"):


![images/Aplikom6%20(2)-174.png](images/Aplikom6%20(2)-174.png)

Persamaan lingkarannya dapat ditentukan secara simbolik dengan Maxima.


\>&remvalue(); A &:= [5,7]; B &:= [-2,6]; C &:= [7,3];

\>cc &= circleThrough(A,B,C); $cc // [pusat x, pusat y, jari-jari]


$$\left[ 2 , 3 , 5 \right] $$\>$getCircleEquation(cc,x,y), $getCircleEquation(cc,x,y) | expand // bentuk baku dan umum


$$\left(y-3\right)^2+\left(x-2\right)^2=25$$$$y^2-6\,y+x^2-4\,x+13=25$$Bentuk umum persamaan lingkaran adalah x^2+y^2+px+qy+s=0 dengan titik
pusat (-p/2,-q/2) dan jari-jari r=sqrt(p^2/4+q^2/4-s). Untuk lingkaran
di atas, p=-4, q=-6, dan s=-12.


\>p=-4; q=-6; s=-12; [-p/2,-q/2], sqrt(p^2/4+q^2/4-s)


    [2,  3]
    5

# Contoh 12: Parabola dan Ellips yang Diketahui Titik Fokusnya

## Parabola dengan Fokus dan Garis Arah

Parabola adalah tempat kedudukan titik-titik yang berjarak sama ke
suatu titik tetap (fokus) dan ke suatu garis tetap (garis arah atau
direktriks). Misalkan fokusnya F(0,2) dan garis arahnya y=-2.


\>aspect(1); setPlotRange(-8,8,-4,12); color(1);

\>F=[0,2]; g=lineThrough([0,-2],[1,-2]) // fokus dan garis arah y=-2


    [0,  1,  -2]

\>plotPoint(F,"F"); plotLine(g,"g"):


![images/Aplikom6%20(2)-178.png](images/Aplikom6%20(2)-178.png)

Persamaan parabola dicari dengan menyamakan kuadrat jarak titik (x,y)
ke garis arah (bentuk Hesse) dan kuadrat jaraknya ke fokus.


\>&remvalue(); F &:= [0,2]; g &:= lineThrough([0,-2],[1,-2]);

\>$getHesseForm(g,x,y,F) // jarak titik (x,y) ke garis g, positif pada sisi F


$$y+2$$\>pers &= getHesseForm(g,x,y,F)^2-distance([x,y],F)^2; $pers='0


$$\left(y+2\right)^2-\left(2-y\right)^2-x^2=0$$\>$solve(pers,y) // persamaan parabola


$$\left[ y=\frac{x^2}{8} \right] $$Jadi persamaan parabolanya y=x^2/8. Berikut adalah gambar parabola
tersebut dan sebuah titik T pada parabola yang jaraknya ke F dan ke
garis arah g sama besar.


\>plot2d("x^2/8",add=1); T=[6,4.5]; plotPoint(T,"T"):


![images/Aplikom6%20(2)-182.png](images/Aplikom6%20(2)-182.png)

\>distance(T,F), distance(T,projectToLine(T,g))


    6.5
    6.5

## Ellips dengan Dua Titik Fokus

Ellips adalah tempat kedudukan titik-titik yang jumlah jaraknya ke dua
titik tetap (fokus) selalu sama, misalnya 2a. Misalkan fokusnya
F1(-3,0) dan F2(3,0) dengan 2a=10.


\>&remvalue(); F1 &:= [-3,0]; F2 &:= [3,0];

\>d1 &= distance([x,y],F1); d2 &= distance([x,y],F2); // jarak titik (x,y) ke F1 dan F2

\>$d1+d2=10 // syarat ellips


$$\sqrt{y^2+\left(3-x\right)^2}+\sqrt{y^2+\left(-x-3\right)^2}=10$$Selisih kuadrat kedua jarak tersebut adalah


\>$expand(d1^2-d2^2)


$$12\,x$$Karena d1+d2=10, maka d1-d2=12x/10=6x/5, sehingga d2=5-3x/5.
Substitusi ke d2^2:


\>$solve(d2^2=(5-3\*x/5)^2,y)


$$\left[ y=-\frac{4\,\sqrt{25-x^2}}{5} , y=\frac{4\,\sqrt{25-x^2}}{5}
  \right] $$Hasil di atas ekuivalen dengan x^2/25+y^2/16=1, yaitu ellips dengan
a=5 dan b=4. Untuk dua fokus P dan Q sembarang dan jumlah jarak s=2a,
ellips digambar dengan persamaan parameter yang diputar sebesar sudut
kemiringan ruas garis PQ.


\>aspect(1); setPlotRange(-5,7,-5,7); color(1);

\>P=[-1,-1]; Q=[3,2]; s=8; // fokus P dan Q, serta jumlah jarak ke fokus s=2a

\>M=(P+Q)/2; c=distance(P,Q)/2; a=s/2; b=sqrt(a^2-c^2) // pusat, jarak fokus, a, dan b


    3.1224989992

\>phi=atan2(Q[2]-P[2],Q[1]-P[1]); // sudut kemiringan ruas garis PQ

\>t=(0:200)\*2\*pi/200;

\>xe=M[1]+a\*cos(t)\*cos(phi)-b\*sin(t)\*sin(phi);

\>ye=M[2]+a\*cos(t)\*sin(phi)+b\*sin(t)\*cos(phi);

\>plot2d(xe,ye,add=1); plotSegment(P,Q,""); plotPoint(P,"P"); plotPoint(Q,"Q");

\>T=[xe[30],ye[30]]; plotPoint(T,"T"):


![images/Aplikom6%20(2)-186.png](images/Aplikom6%20(2)-186.png)

\>distance(T,P)+distance(T,Q) // jumlah jarak ke kedua fokus sama dengan s


    8.33115630989

# Contoh 13: Perhitungan Geometris: Jarak, Keliling, dan Luas

Berikut adalah beberapa perhitungan geometris dasar dengan EMT, yaitu
jarak dua titik (panjang ruas garis), keliling dan luas segitiga,
serta keliling dan luas lingkaran. Sebagai contoh digunakan segitiga
ABC dengan A(-2,-1), B(4,1), dan C(0,5).


\>aspect(1); setPlotRange(-5,7,-3,9); color(1);

\>A=[-2,-1]; B=[4,1]; C=[0,5];

\>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");

\>plotSegment(A,B,"c"); plotSegment(B,C,"a"); plotSegment(C,A,"b"):


![images/Aplikom6%20(2)-187.png](images/Aplikom6%20(2)-187.png)

## Jarak Dua Titik

Jarak dua titik sama dengan panjang ruas garis yang menghubungkan
kedua titik tersebut.


\>c=distance(A,B), a=distance(B,C), b=distance(C,A) // panjang sisi-sisi segitiga ABC


    6.32455532034
    5.65685424949
    6.32455532034

\>norm(B-C) // jarak juga dapat dihitung dengan norm


    5.65685424949

## Keliling dan Luas Segitiga

\>K=a+b+c // keliling segitiga ABC


    18.3059648902

\>L=abs(areaTriangle(A,B,C)) // luas segitiga ABC (hasil areaTriangle bertanda)


    16

\>s=K/2; sqrt(s\*(s-a)\*(s-b)\*(s-c)) // luas segitiga dengan rumus Heron


    16

## Keliling dan Luas Lingkaran

Pertama, ditentukan lingkaran luar segitiga ABC. Luas lingkaran adalah
pi*r^2 dan kelilingnya 2*pi*r.


\>cl=circleThrough(A,B,C); R=getCircleRadius(cl) // jari-jari lingkaran luar


    3.53553390593

\>pi\*R^2, 2\*pi\*R // luas dan keliling lingkaran luar


    39.2699081699
    22.2144146908

\>plotPoint(getCircleCenter(cl),"O"); plotCircle(cl,"Lingkaran luar segitiga ABC"):


![images/Aplikom6%20(2)-188.png](images/Aplikom6%20(2)-188.png)

Jari-jari lingkaran dalam adalah r=L/s, dengan L luas dan s setengah
keliling segitiga.


\>r=L/s // jari-jari lingkaran dalam


    1.7480640978

\>pi\*r^2, 2\*pi\*r // luas dan keliling lingkaran dalam


    9.59985291891
    10.9834106553

\>I=(a\*A+b\*B+c\*C)/K; // titik pusat lingkaran dalam (a=BC, b=CA, c=AB)

\>plotPoint(I,"I"); plotCircle(circleWithCenter(I,r),"Lingkaran dalam"):


![images/Aplikom6%20(2)-189.png](images/Aplikom6%20(2)-189.png)

## Hasil Eksak dengan Maxima

\>&remvalue(); A &:= [-2,-1]; B &:= [4,1]; C &:= [0,5];

\>$distance(A,B), $distance(B,C), $distance(C,A) // panjang sisi-sisi segitiga ABC


$$2\,\sqrt{10}$$$$2^{\frac{5}{2}}$$$$2\,\sqrt{10}$$\>K &= distance(A,B)+distance(B,C)+distance(C,A); $K, $float(K) // keliling segitiga


$$4\,\sqrt{10}+2^{\frac{5}{2}}$$$$18.3059648901659$$\>L &= abs(areaTriangle(A,B,C)); $L // luas segitiga


$$16$$\>cc &= circleThrough(A,B,C); r &= getCircleRadius(cc); $r // jari-jari lingkaran luar


$$\frac{5}{\sqrt{2}}$$\>$%pi\*r^2, $2\*%pi\*r // luas dan keliling lingkaran luar


$$\frac{25\,\pi}{2}$$$$5\,\sqrt{2}\,\pi$$# Latihan

1. Gambarlah segi-n beraturan jika diketahui titik pusat O, n, dan
jarak titik pusat ke titik-titik sudut segi-n tersebut (jari-jari
lingkaran luar segi-n), r.


Petunjuk:


* 
Besar sudut pusat yang menghadap masing-masing sisi segi-n adalah
* (360/n).

* 
Titik-titik sudut segi-n merupakan perpotongan lingkaran luar segi-n
* dan garis-garis yang melalui pusat dan saling membentuk sudut sebesar
* kelipatan (360/n).

* 
Untuk n ganjil, pilih salah satu titik sudut adalah di atas.

* 
Untuk n genap, pilih 2 titik di kanan dan kiri lurus dengan titik
* pusat.

* 
Anda dapat menggambar segi-3, 4, 5, 6, 7, dst beraturan.


2. Gambarlah suatu parabola yang melalui 3 titik yang diketahui.


Petunjuk:


- Misalkan persamaan parabolanya y= ax^2+bx+c.


- Substitusikan koordinat titik-titik yang diketahui ke persamaan
tersebut.


- Selesaikan SPL yang terbentuk untuk mendapatkan nilai-nilai a, b, c.


3. Gambarlah suatu segi-4 yang diketahui keempat titik sudutnya,
misalnya A, B, C, D.


   - Tentukan apakah segi-4 tersebut merupakan segi-4 garis singgung
(sisinya-sisintya merupakan garis singgung lingkaran yang sama yakni
lingkaran dalam segi-4 tersebut).


   - Suatu segi-4 merupakan segi-4 garis singgung apabila keempat
garis bagi sudutnya bertemu di satu titik.


   - Jika segi-4 tersebut merupakan segi-4 garis singgung, gambar
lingkaran dalamnya.


   - Tunjukkan bahwa syarat suatu segi-4 merupakan segi-4 garis
singgung apabila jumlah panjang sisi-sisi yang berhadapan sama
(Teorema Pitot; hasil kali tidak berlaku).


4. Gambarlah suatu ellips jika diketahui kedua titik fokusnya,
misalnya P dan Q. Ingat ellips dengan fokus P dan Q adalah tempat
kedudukan titik-titik yang jumlah jarak ke P dan ke Q selalu sama
(konstan).


5. Gambarlah suatu hiperbola jika diketahui kedua titik fokusnya,
misalnya P dan Q. Ingat hiperbola dengan fokus P dan Q adalah tempat
kedudukan titik-titik yang selisih jarak ke P dan ke Q selalu sama
(konstan).


# Penyelesaian Latihan ** Latihan 1: Segi-n beraturan Titik sudut:

perpotongan lingkaran luar dengan garis-garis melalui pusat yang
saling membentuk sudut 360/n. Untuk n ganjil satu titik sudut di atas,
untuk n genap dua titik di kanan dan kiri.


\>function titikSegiN (O,n,r) ...


      if mod(n,2)==1 then t0=pi/2; else t0=0; endif;
      t=t0+(0:n-1)*2*pi/n;
      return (O[1]+r*cos(t))'|(O[2]+r*sin(t))';
    endfunction
</pre>
\>function gambarSegiN (O,n,r) ...


      V=titikSegiN(O,n,r);
      plotCircle(circleWithCenter(O,r),"");
      loop 1 to n; plotSegment(V[#],V[mod(#,n)+1],""); plotPoint(V[#]); end;
      plotPoint(O,"O");
    endfunction
</pre>
\>aspect(1); setPlotRange(-3,9,-9,3); color(1);

\>loop 3 to 8; gambarSegiN([4\*mod(#-3,3),-4.5\*floor((#-3)/3)],#,1.7); end;

\>insimg;


![images/Aplikom6%20(2)-199.png](images/Aplikom6%20(2)-199.png)

## Latihan 2: Parabola melalui 3 titik Titik (-3,5), (0,-1), (3,2).

Substitusi ke y=ax^2+bx+c menghasilkan SPL 3 persamaan.


\>X=[-3,0,3]; Y=[5,-1,2];

\>M3=(X^2)'|X'|ones(3,1); abc=M3\\Y'; ka=abc[1]; kb=abc[2]; kc=abc[3]; ka, kb, kc


    0.5
    -0.5
    -1

\>aspect(1); setPlotRange(-5,6,-3,8); color(1);

\>xx=-3.5:0.05:4.5; plot2d(xx,ka\*xx^2+kb\*xx+kc,add=1);

\>plotPoint([X[1],Y[1]],"P1"); plotPoint([X[2],Y[2]],"P2"); plotPoint([X[3],Y[3]],"P3");

\>S=[-kb/(2\*ka),kc-kb^2/(4\*ka)]; plotPoint(S,"S"); plotLine(lineThrough(S,[S[1],S[2]+1]),""):


![images/Aplikom6%20(2)-200.png](images/Aplikom6%20(2)-200.png)

## Latihan 3: Segi-4 garis singgung Syarat (Teorema Pitot):

AB+CD=BC+DA (jumlah, bukan hasil kali). Bukti: panjang garis singgung
dari satu titik sudut ke lingkaran dalam sama, sehingga
AB+CD=(xA+xB)+(xC+xD)=BC+DA.


\>A=[0,0]; B=[6,0]; C=[3,4]; D=[0,4];

\>distance(A,B)+distance(C,D), distance(B,C)+distance(D,A) // sama (9 dan 9): garis singgung


    9
    9

\>distance(A,B)\*distance(C,D), distance(B,C)\*distance(D,A) // hasil kali berbeda (18 dan 20)


    18
    20

\>I=lineIntersection(angleBisector(D,A,B),angleBisector(A,B,C)) // titik potong 2 garis bagi


    [2,  2]

\>distance(I,projectToLine(I,angleBisector(B,C,D))), distance(I,projectToLine(I,angleBisector(C,D,A)))


    0
    0

\>rr=distance(I,projectToLine(I,lineThrough(A,B))) // jari-jari lingkaran dalam


    2

\>aspect(1); setPlotRange(-2,8,-2,8); color(1);

\>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); plotPoint(D,"D");

\>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,D,""); plotSegment(D,A,"");

\>color(5); plotLine(angleBisector(D,A,B)); plotLine(angleBisector(A,B,C)); plotLine(angleBisector(B,C,D)); plotLine(angleBisector(C,D,A)); color(1);

\>plotPoint(I,"I"); plotCircle(circleWithCenter(I,rr),"Lingkaran dalam"):


![images/Aplikom6%20(2)-201.png](images/Aplikom6%20(2)-201.png)

Contoh yang bukan garis singgung: C diganti [5,4], keempat garis bagi
tidak bertemu di satu titik.


\>C2=[5,4]; distance(A,B)+distance(C2,D), distance(B,C2)+distance(D,A)


    11
    8.12310562562

## Latihan 4: Ellips dengan fokus P dan Q

\>function plotElips (P,Q,s) ...


      M=(P+Q)/2; c=distance(P,Q)/2; a=s/2;
      if a<=c then error("jumlah jarak harus lebih besar dari jarak kedua fokus"); endif;
      b=sqrt(a^2-c^2); phi=atan2(Q[2]-P[2],Q[1]-P[1]); t=(0:200)*2*pi/200;
      plot2d(M[1]+a*cos(t)*cos(phi)-b*sin(t)*sin(phi),M[2]+a*cos(t)*sin(phi)+b*sin(t)*cos(phi),add=1);
      plotSegment(P,Q,""); plotPoint(P,"P"); plotPoint(Q,"Q"); plotPoint(M,"M");
    endfunction
</pre>
\>aspect(1); setPlotRange(-8,8,-8,8); color(1);

\>P=[-3,-2]; Q=[2,1]; plotElips(P,Q,9):


![images/Aplikom6%20(2)-202.png](images/Aplikom6%20(2)-202.png)

Pemeriksaan: untuk titik T pada ellips, jarak ke P ditambah jarak ke Q
sama dengan 9.


\>M=(P+Q)/2; c=distance(P,Q)/2; a=9/2; b=sqrt(a^2-c^2); phi=atan2(Q[2]-P[2],Q[1]-P[1]); t=1.1;

\>T=[M[1]+a\*cos(t)\*cos(phi)-b\*sin(t)\*sin(phi),M[2]+a\*cos(t)\*sin(phi)+b\*sin(t)\*cos(phi)];

\>distance(T,P)+distance(T,Q)


    9.3696775006

## Latihan 5: Hiperbola dengan fokus P dan Q Selisih mutlak jarak ke

kedua fokus sama dengan 2a (a&lt;c). Sumbu hiperbola searah ruas PQ.


\>function plotHiperbola (P,Q,s) ...


      M=(P+Q)/2; c=distance(P,Q)/2; a=s/2;
      if a>=c then error("selisih jarak harus lebih kecil dari jarak kedua fokus"); endif;
      b=sqrt(c^2-a^2); phi=atan2(Q[2]-P[2],Q[1]-P[1]); t=(-150:150)*1.5/150;
      x1=a*cosh(t); y1=b*sinh(t);
      plot2d(M[1]+x1*cos(phi)-y1*sin(phi),M[2]+x1*sin(phi)+y1*cos(phi),add=1);
      plot2d(M[1]-x1*cos(phi)-y1*sin(phi),M[2]-x1*sin(phi)+y1*cos(phi),add=1);
      w=atan(b/a); color(5);
      plotLine(lineThrough(M,M+[cos(phi+w),sin(phi+w)])); plotLine(lineThrough(M,M+[cos(phi-w),sin(phi-w)]));
      color(1); plotSegment(P,Q,""); plotPoint(P,"P"); plotPoint(Q,"Q"); plotPoint(M,"M");
    endfunction
</pre>
\>aspect(1); setPlotRange(-8,10,-8,10); color(1);

\>P=[-2,-1]; Q=[4,3]; plotHiperbola(P,Q,4):


![images/Aplikom6%20(2)-203.png](images/Aplikom6%20(2)-203.png)

Pemeriksaan: |TP-TQ| = 2a = 4 untuk titik T pada hiperbola (a=2, b=3).


\>M=(P+Q)/2; c=distance(P,Q)/2; a=2; b=sqrt(c^2-a^2); phi=atan2(Q[2]-P[2],Q[1]-P[1]); t=0.7;

\>x1=a\*cosh(t); y1=b\*sinh(t);

\>T=[M[1]+x1\*cos(phi)-y1\*sin(phi),M[2]+x1\*sin(phi)+y1\*cos(phi)];

\>abs(distance(T,P)-distance(T,Q))


    2.15312477312

