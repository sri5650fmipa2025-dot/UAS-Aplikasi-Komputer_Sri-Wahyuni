# Tugas Pekan 11 dan 12 Aplikasi Komputer
Nama  : Sri Wahyuni


NIM   : 25030630104


Kelas : Matematika F


# Visualisasi dan Perhitungan Geometri dengan EMT

Euler menyediakan beberapa fungsi untuk melakukan visualisasi dan
perhitungan geometri, baik secara numerik maupun analitik (seperti
biasanya tentunya, menggunakan Maxima). Fungsi-fungsi untuk
visualisasi dan perhitungan geometeri tersebut disimpan di dalam file
program "geometry.e", sehingga file tersebut harus dipanggil sebelum
menggunakan fungsi-fungsi atau perintah-perintah untuk geometri.


\>load geometry


    Numerical and symbolic geometry.

## Fungsi-fungsi Geometri

Fungsi-fungsi untuk Menggambar Objek Geometri:


  defaultd:=textheight()*1.5: nilai asli untuk parameter d  
  setPlotrange(x1,x2,y1,y2): menentukan rentang x dan y pada bidang koordinat  
  setPlotRange(r): pusat bidang koordinat (0,0) dan batas-batas sumbu-x dan y adalah -r sd r  
  plotPoint (P, "P"): menggambar titik P dan diberi label "P"  
  plotSegment (A,B, "AB", d): menggambar ruas garis AB, diberi label "AB" sejauh d  
  plotLine (g, "g", d): menggambar garis g diberi label "g" sejauh d  
  plotCircle (c,"c",v,d): Menggambar lingkaran c dan diberi label "c"  
  plotLabel (label, P, V, d): menuliskan label pada posisi P  

Fungsi-fungsi Geometri Analitik (numerik maupun simbolik):


  turn(v, phi): memutar vektor v sejauh phi  
  turnLeft(v):   memutar vektor v ke kiri  
  turnRight(v):  memutar vektor v ke kanan  
  normalize(v): normal vektor v  
  crossProduct(v, w): hasil kali silang vektorv dan w.  
  lineThrough(A, B): garis melalui A dan B, hasilnya [a,b,c] sdh. ax+by=c.  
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
  circleCircleIntersections (c1, c2):  titik potong lingkaran c1 dan c2  
  planeThrough(A, B, C):  bidang melalui titik A, B, C  

Fungsi-fungsi Khusus Untuk Geometri Simbolik:


  getLineEquation (g,x,y): persamaan garis g dinyatakan dalam x dan y  
  getHesseForm (g,x,y,A): bentuk Hesse garis g dinyatakan dalam x dan y dengan titik A pada  
  sisi positif (kanan/atas) garis  
  quad(A,B): kuadrat jarak AB  
  spread(a,b,c): Spread segitiga dengan panjang sisi-sisi a,b,c, yakni sin(alpha)^2 dengan  
  alpha sudut yang menghadap sisi a.  
  crosslaw(a,b,c,sa): persamaan 3 quads dan 1 spread pada segitiga dengan panjang sisi a, b, c.  
  triplespread(sa,sb,sc): persamaan 3 spread sa,sb,sc yang memebntuk suatu segitiga  
  doublespread(sa): Spread sudut rangkap Spread 2*phi, dengan sa=sin(phi)^2 spread a.  

## Contoh 1: Luas, Lingkaran Luar, Lingkaran Dalam Segitiga

Untuk menggambar objek-objek geometri, langkah pertama adalah menentukan rentang sumbu-sumbu
koordinat. Semua objek geometri akan digambar pada satu bidang koordinat, sampai didefinisikan
bidang koordinat yang baru.


\>setPlotRange(-0.5,2.5,-0.5,2.5); // mendefinisikan bidang koordinat baru 


Sekarang tentukan tiga titik dan gambarkan ketiganya.


\>A=[1,0]; plotPoint(A,"A"); // definisi dan gambar tiga titik

\>B=[0,1]; plotPoint(B,"B");

\>C=[2,2]; plotPoint(C,"C");


Selanjutnya, gambarkan tiga ruas garis.


\>plotSegment(A,B,"c"); // c=AB

\>plotSegment(B,C,"a"); // a=BC

\>plotSegment(A,C,"b"); // b=AC


Fungsi-fungsi geometri juga mencakup fungsi untuk
membuat garis dan lingkaran. Bentuk representasi garis
adalah [a,b,c], yang menyatakan persamaan ax+by=c.


\>lineThrough(B,C) // garis yang melalui B dan C


    [-1,  2,  2]

Hitung garis yang melalui A dan tegak lurus terhadap BC.


\>h=perpendicular(A,lineThrough(B,C)); // garis h tegak lurus BC melalui A


Kemudian tentukan titik potong garis tersebut dengan BC.


\>D=lineIntersection(h,lineThrough(B,C)); // D adalah titik potong h dan BC


Gambarkan titik tersebut.


\>plotPoint(D,value=1); // koordinat D ditampilkan

\>aspect(1); plotSegment(A,D): // tampilkan semua gambar hasil plot...()


Hitung luas ABC:


\>norm(A-D)\*norm(B-C)/2 // AD=norm(A-D), BC=norm(B-C)


    1.5

Bandingkan hasilnya dengan rumus determinan.


\>areaTriangle(A,B,C) // hitung luas segitiga langusng dengan fungsi


    1.5

Cara lain menghitung luas segitigas ABC:


\>distance(A,D)\*distance(B,C)/2


    1.5

Sudut pada titik C.


\>degprint(computeAngle(B,C,A))


    36°52'11.63''

Sekarang tentukan lingkaran luar segitiga.


\>c=circleThrough(A,B,C); // lingkaran luar segitiga ABC

\>R=getCircleRadius(c); // jari2 lingkaran luar 

\>O=getCircleCenter(c); // titik pusat lingkaran c 

\>plotPoint(O,"O"); // gambar titik "O"

\>plotCircle(c,"Lingkaran luar segitiga ABC"):


Tampilkan koordinat titik pusat dan jari-jari lingkaran luar.


\>O, R


    [1.16666666667,  1.16666666667]
    1.17851130198

Sekarang akan digambar lingkaran dalam segitiga ABC. Titik pusat lingkaran dalam adalah
titik potong garis-garis bagi sudut.


\>l=angleBisector(A,C,B); // garis bagi <ACB

\>g=angleBisector(C,A,B); // garis bagi <CAB

\>P=lineIntersection(l,g) // titik potong kedua garis bagi sudut


    [0.860379610028,  0.860379610028]

Tambahkan semua objek tersebut ke gambar.


\>color(5); plotLine(l); plotLine(g); color(1); // gambar kedua garis bagi sudut

\>plotPoint(P,"P"); // gambar titik potongnya

\>r=norm(P-projectToLine(P,lineThrough(A,B))) // jari-jari lingkaran dalam


    0.509653732104

\>plotCircle(circleWithCenter(P,r),"Lingkaran dalam segitiga ABC"): // gambar lingkaran dalam


## Latihan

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


# Penyelesaian Latihan Yang telah Saya Kerjakan 

1. Tentukan ketiga titik singgung lingkaran dalam dengan sisi-sisi
segitiga ABC.


Memanggil fungsi geometri


\>load geometry


    Numerical and symbolic geometry.

Menentukan titik-titik segitiga ABC


\>A=[1,0];

\>B=[0,1];

\>C=[2,2];


Menggambar Segitiga ABC


\>setPlotRange(-0.5,2.5,-0.5,2.5);

\>plotPoint(A,"A");

\>plotPoint(B,"B");

\>plotPoint(C,"C");

\>plotSegment(A,B,"c");

\>plotSegment(B,C,"a");

\>plotSegment(A,C,"b");


Menentukan garis bagi dua sudut


\>l=angleBisector(A,C,B);

\>g=angleBisector(C,A,B);


Menentukan titik pusat lingkaran dalam


\>P=lineIntersection(l,g);

\>plotPoint(P,"P");

\>D=projectToLine(P,lineThrough(A,B));

\>E=projectToLine(P,lineThrough(B,C));

\>F=projectToLine(P,lineThrough(C,A));


Menampilkan koordinat titik singgung


\>D


    [0.5,  0.5]

\>E


    [0.632456,  1.31623]

\>F


    [1.31623,  0.632456]

Menggambar titik singgung


\>plotPoint(D,"D");

\>plotPoint(E,"E");

\>plotPoint(F,"F");


2. Gambar segitiga dengan titik-titik sudut ketiga titik singgung
tersebut. Merupakan segitiga apakah itu?


Menggambar segitiga DEF


\>plotSegment(D,E,"DE");

\>plotSegment(E,F,"EF");

\>plotSegment(F,D,"FD");


Menghitung panjang ketiga sisi


\>a1=distance(D,E);

\>b1=distance(E,F);

\>c1=distance(F,D);

\>a1


    0.826905214631

\>b1


    0.966999966873

\>c1


    0.826905214631

Menghitung Luas DEF


\>areaTriangle(D,E,F)


    0.324341649025

3. Hitung luas segitiga tersebut.


Menghitung luas segitiga DEF


\>LDEF=areaTriangle(D,E,F);


Menampilkan hasil luas 


\>LDEF


    0.324341649025

4. Tunjukkan bahwa garis bagi sudut yang ke tiga juga melalui titik
pusat lingkaran dalam.


Menentukan garis bagi sudut B


\>m=angleBisector(A,B,C);


Menggambar ketiga garis bagi sudut 


\>color(5);

\>plotLine(l);

\>plotLine(g);

\>plotLine(m);

\>color(1);


Menentukan titik potong garis bagi sudut B


\>Q=lineIntersection(g,m);


Menampilkan koordinat titik potong


\>Q


    [0.86038,  0.86038]

Menghitung jarak P ke garis bagi sudut B


\>jarak=distance(P,projectToLine(P,m));


Menampilkan hasil


\>jarak


    0

5. Gambar jari-jari lingkaran dalam.


Menentukan jari-jari lingkaran dalam


\>r=distance(P,D);


Menggambar lingkaran dalam


\>c1=circleWithCenter(P,r);

\>plotCircle(c1,"Lingkaran dalam");


Menggambar jari-jari lingkaran dalam


\>plotSegment(P,D,"r");

\>plotSegment(P,E,"r");

\>plotSegment(P,F,"r");


Menampilkan panjang jari-jari


\>r


    0.509653732104

6. Hitung luas lingkaran luar dan luas lingkaran dalam segitiga ABC.
Adakah hubungan antara luas kedua lingkaran tersebut dengan luas
segitiga ABC?


Menentukan lingkaran luar segitiga ABC


\>c2=circleThrough(A,B,C);


Menentukan pusat lingkaran luar


\>O=getCircleCenter(c2);


Menentukan jari-jari lingkaran luar


\>R=getCircleRadius(c2);


Menghitung luas lingkaran luar


\>Luar=pi\*R^2;


Menghitung luas lingkaran dalam


\>Dalam=pi\*r^2;


Menampilkan hasil perhitungan


\>O


    [1.16667,  1.16667]

\>R


    1.17851130198

\>r


    0.509653732104

\>Luar


    4.36332312999

\>Dalam


    0.81601903655

Menghitung luas segitiga ABC


\>LABC=areaTriangle(A,B,C);


Membandingkan luas lingkaran dengan luas segitiga


\>Luar/LABC


    2.90888208666

\>Dalam/LABC


    0.544012691033

Menggambar lingkaran luar


\>plotCircle(c2,"Lingkaran luar");


# Contoh 2: Geometri Smbolik

Kita dapat melakukan perhitungan geometri secara eksak dan simbolik menggunakan Maxima.


File geometry.e menyediakan fungsi-fungsi yang sama (bahkan lebih banyak) di
Maxima. Dengan demikian, sekarang kita dapat melakukan perhitungan simbolik.


\>A &= [1,0]; B &= [0,1]; C &= [2,2]; // menentukan tiga titik A, B, C


Fungsi-fungsi untuk garis dan lingkaran bekerja seperti
fungsi Euler, tetapi menghasilkan perhitungan simbolik.


\>c &= lineThrough(B,C) // c=BC


    
                                            [- 1, 2, 2]
    

Persamaan sebuah garis dapat diperoleh dengan mudah.


\>$getLineEquation(c,x,y), $solve(%,y) | expand // persamaan garis c

\>$getLineEquation(lineThrough([x1,y1],[x2,y2]),x,y), $solve(%,y) // persamaan garis melalui(x1, y1) dan (x2, y2)

\>$getLineEquation(lineThrough(A,[x1,y1]),x,y) // persamaan garis melalui A dan (x1, y1)

\>h &= perpendicular(A,lineThrough(B,C)) // h melalui A tegak lurus BC


    
                                             [2, 1, 2]
    

\>Q &= lineIntersection(c,h) // Q titik potong garis c=BC dan h


    
                                                2  6
                                               [-, -]
                                                5  5
    

\>$projectToLine(A,lineThrough(B,C)) // proyeksi A pada BC

\>$distance(A,Q) // jarak AQ

\>cc &= circleThrough(A,B,C); $cc // (titik pusat dan jari-jari) lingkaran melalui A, B, C

\>r&=getCircleRadius(cc); $r , $float(r) // tampilkan nilai jari-jari

\>$computeAngle(A,C,B) // nilai <ACB

\>$solve(getLineEquation(angleBisector(A,C,B),x,y),y)[1] // persamaan garis bagi <ACB

\>P &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A)); $P // titik potong 2 garis bagi sudut

\>P() // hasilnya sama dengan perhitungan sebelumnya


    [0.860379610028,  0.860379610028]

## Perpotongan Garis dan Lingkaran

Tentu saja, kita juga dapat menentukan perpotongan garis dengan lingkaran maupun perpotongan dua lingkaran.


\>A &:= [1,0]; c=circleWithCenter(A,4);

\>B &:= [1,2]; C &:= [2,1]; l=lineThrough(B,C);

\>setPlotRange(5); plotCircle(c); plotLine(l);


Perpotongan sebuah garis dengan lingkaran
menghasilkan dua titik dan banyaknya titik potong.


\>{P1,P2,f}=lineCircleIntersections(l,c);

\>P1, P2, f


    [4.64575,  -1.64575]
    [-0.645751,  3.64575]
    2

\>plotPoint(P1); plotPoint(P2):


Perhitungan yang sama dapat dilakukan dengan Maxima.


\>c &= circleWithCenter(A,4) // lingkaran dengan pusat A jari-jari 4


    
                                             [1, 0, 4]
    

\>l &= lineThrough(B,C) // garis l melalui B dan C


    
                                             [1, 1, 3]
    

\>$lineCircleIntersections(l,c) | radcan, // titik potong lingkaran c dan garis l


Akan ditunjukkan bahwa sudut-sudut yang menghadap bsuusr yang sama adalah sama besar.


\>C=A+normalize([-2,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>C=A+normalize([-4,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>insimg;


## Garis Sumbu

Berikut adalah langkah-langkah menggambar garis sumbu ruas garis AB:


1. Gambar lingkaran dengan pusat A melalui B.


2. Gambar lingkaran dengan pusat B melalui A.


3. Tarik garis melallui kedua titik potong kedua lingkaran tersebut. Garis ini merupakan
garis sumbu (melalui titik tengah dan tegak lurus) AB.


\>A=[2,2]; B=[-1,-2];

\>c1=circleWithCenter(A,distance(A,B));

\>c2=circleWithCenter(B,distance(A,B));

\>{P1,P2,f}=circleCircleIntersections(c1,c2);

\>l=lineThrough(P1,P2);

\>setPlotRange(5); plotCircle(c1); plotCircle(c2);

\>plotPoint(A); plotPoint(B); plotSegment(A,B); plotLine(l):


Selanjutnya, lakukan hal yang sama di Maxima menggunakan koordinat umum.


\>A &= [a1,a2]; B &= [b1,b2];

\>c1 &= circleWithCenter(A,distance(A,B));

\>c2 &= circleWithCenter(B,distance(A,B));

\>P &= circleCircleIntersections(c1,c2); P1 &= P[1]; P2 &= P[2];


Persamaan titik potongnya cukup rumit. Namun, kita dapat
menyederhanakannya dengan menyelesaikan persamaan terhadap y.


\>g &= getLineEquation(lineThrough(P1,P2),x,y);

\>$solve(g,y)


Hasilnya memang sama dengan garis sumbu ruas garis, meskipun
dihitung menggunakan cara yang sama sekali berbeda.


\>$solve(getLineEquation(middlePerpendicular(A,B),x,y),y)

\>h &=getLineEquation(lineThrough(A,B),x,y);

\>$solve(h,y)


Perhatikan hasil kali gradien garis g dan h adalah:


Artinya kedua garis tegak lurus.


# Contoh 3: Rumus Heron

Rumus Heron menyatakan bahwa luas segitiga dengan panjang sisi-sisi a, b dan c adalah:


atau bisa ditulis dalam bentuk lain:


Untuk membuktikan hal ini kita misalkan C(0,0), B(a,0) dan A(x,y), b=AC, c=AB. Luas segitiga
ABC adalah


Nilai y didapat dengan menyelesaikan sistem persamaan:


\>setPlotRange(-1,10,-1,8); plotPoint([0,0], "C(0,0)"); plotPoint([5.5,0], "B(a,0)");  ...  
\>    plotPoint([7.5,6], "A(x,y)");

\>plotSegment([0,0],[5.5,0], "a",25); plotSegment([5.5,0],[7.5,6],"c",15);  ...  
\>   plotSegment([0,0],[7.5,6],"b",25); 

\>plotSegment([7.5,6],[7.5,0],"t=y",25):

\>&assume(a\>0); sol &= solve([x^2+y^2=b^2,(x-a)^2+y^2=c^2],[x,y])


    
                    2    2    2                4      2  2      2  2    4      2  2    4
                 - c  + b  + a         sqrt(- c  + 2 b  c  + 2 a  c  - b  + 2 a  b  - a )
           [[x = --------------, y = - --------------------------------------------------], 
                      2 a                                     2 a
                               2    2    2              4      2  2      2  2    4      2  2    4
                            - c  + b  + a       sqrt(- c  + 2 b  c  + 2 a  c  - b  + 2 a  b  - a )
                       [x = --------------, y = --------------------------------------------------]]
                                 2 a                                   2 a
    

Ambil penyelesaian untuk y.


\>ysol &= y with sol[2][2]; $'y=sqrt(factor(ysol^2))


Kita memperoleh rumus Heron.


\>function H(a,b,c) &= sqrt(factor((ysol\*a/2)^2)); $'H(a,b,c)=H(a,b,c)

\>$'Luas=H(2,5,6) // luas segitiga dengan panjang sisi-sisi 2, 5, 6


Tentu saja, segitiga siku-siku merupakan kasus yang sudah dikenal.


\>H(3,4,5) //luas segitiga siku-siku dengan panjang sisi 3, 4, 5


    6

Jelas pula bahwa segitiga tersebut mempunyai luas
maksimum jika dua sisinya mempunyai panjang 3 dan 4.


\>aspect (1.5); plot2d(&H(3,4,x),1,7): // Kurva luas segitiga sengan panjang sisi 3, 4, x (1<= x <=7)


Kasus umumnya juga dapat dihitung.


\>$solve(diff(H(a,b,c)^2,c)=0,c)


Sekarang cari himpunan semua titik yang memenuhi b+c=d untuk suatu
konstanta d. Himpunan titik tersebut diketahui membentuk elips.


\>s1 &= subst(d-c,b,sol[2]); $s1


Kemudian bentuk fungsi-fungsi berdasarkan hasil tersebut.


\>function fx(a,c,d) &= rhs(s1[1]); $fx(a,c,d), function fy(a,c,d) &= rhs(s1[2]); $fy(a,c,d)


Sekarang kita dapat menggambar himpunan titik tersebut. Panjang sisi
b bervariasi dari 1 sampai 4. Kita tahu bahwa hasilnya berupa elips.


\>aspect(1); plot2d(&fx(3,x,5),&fy(3,x,5),xmin=1,xmax=4,square=1):


Kita dapat memeriksa persamaan umum elips ini, yaitu


dengan (xm,ym) sebagai pusat serta u dan v sebagai panjang setengah sumbu.


\>$ratsimp((fx(a,c,d)-a/2)^2/u^2+fy(a,c,d)^2/v^2 with [u=d/2,v=sqrt(d^2-a^2)/2])


Terlihat bahwa tinggi dan luas segitiga mencapai nilai maksimum ketika
x=0. Jadi, luas segitiga dengan a+b+c=d paling besar ketika segitiga
tersebut sama sisi. Kita akan membuktikannya secara analitik.


\>eqns &= [diff(H(a,b,d-(a+b))^2,a)=0,diff(H(a,b,d-(a+b))^2,b)=0]; $eqns


Kita memperoleh beberapa nilai minimum yang berkaitan dengan segitiga
yang salah satu sisinya bernilai 0, serta penyelesaian a=b=c=d/3.


\>$solve(eqns,[a,b])


Ada pula metode Lagrange untuk memaksimumkan H(a,b,c)^2 dengan kendala a+b+d=d.


\>&solve([diff(H(a,b,c)^2,a)=la,diff(H(a,b,c)^2,b)=la, ...  
\>      diff(H(a,b,c)^2,c)=la,a+b+c=d],[a,b,c,la])


    
                         d      d                d             d
            [[a = 0, b = -, c = -, la = 0], [a = -, b = 0, c = -, la = 0], 
                         2      2                2             2
                                                                                            3
                                      d      d                       d      d      d       d
                                 [a = -, b = -, c = 0, la = 0], [a = -, b = -, c = -, la = ---]]
                                      2      2                       3      3      3       108
    

Kita dapat menggambarkan keadaan tersebut.


Pertama, tentukan titik-titik di Maxima.


\>A &= at([x,y],sol[2]); $A

\>B &= [0,0]; $B, C &= [a,0]; $C


Selanjutnya, tentukan rentang gambar dan gambarkan titik-titiknya.


\>setPlotRange(0,5,-2,3); ...  
\>   a=4; b=3; c=2; ...  
\>   plotPoint(mxmeval("B"),"B"); plotPoint(mxmeval("C"),"C"); ...  
\>   plotPoint(mxmeval("A"),"A"):


Gambarkan ruas-ruas garis.


\>plotSegment(mxmeval("A"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("A")):


Hitung garis sumbu ruas garis di Maxima.


\>h &= middlePerpendicular(A,B); g &= middlePerpendicular(B,C);


Kemudian tentukan pusat lingkaran luarnya.


\>U &= lineIntersection(h,g);


Kita memperoleh rumus jari-jari lingkaran luar.


\>&assume(a\>0,b\>0,c\>0); $distance(U,B) | radcan


Tambahkan lingkaran tersebut ke gambar.


\>plotPoint(U()); ...  
\>   plotCircle(circleWithCenter(mxmeval("U"),mxmeval("distance(U,C)"))):


Dengan geometri, kita memperoleh rumus sederhana berikut


untuk jari-jari tersebut. Kita dapat memeriksa kebenarannya menggunakan Maxima.
Maxima baru dapat memfaktorkan persamaan ini jika kedua ruasnya dikuadratkan.


\>$c^2/sin(computeAngle(A,B,C))^2  | factor


# Contoh 4: Garis Euler dan Parabola

Garis Euler adalah garis yang ditentukan oleh setiap segitiga yang tidak
sama sisi. Garis penting pada segitiga ini melalui beberapa titik
istimewa, antara lain titik tinggi (ortosenter), pusat lingkaran luar,
titik berat (sentroid), titik Exeter, dan pusat lingkaran sembilan titik.


Sebagai contoh, kita akan menghitung dan menggambar garis Euler pada sebuah segitiga.


Pertama, tentukan titik-titik sudut segitiga di Euler. Kita menggunakan
definisi yang juga dapat ditampilkan dalam bentuk simbolik.


\>A::=[-1,-1]; B::=[2,0]; C::=[1,2];


Untuk menggambar objek geometri, tentukan daerah gambar dan tambahkan titik-titiknya.
Semua objek geometri yang digambar akan masuk ke bidang gambar yang sedang digunakan.


\>setPlotRange(3); plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");


Kita juga dapat menambahkan sisi-sisi segitiga.


\>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,""):


Berikut luas segitiga yang dihitung menggunakan rumus determinan.
Tentu saja, kita perlu mengambil nilai mutlak hasilnya.


\>$areaTriangle(A,B,C)


Kita dapat menghitung koefisien-koefisien garis yang memuat sisi c.


\>c &= lineThrough(A,B)


    
                                           [- 1, 3, - 2]
    

Kita juga dapat memperoleh rumus persamaan garis tersebut.


\>$getLineEquation(c,x,y)


Untuk bentuk Hesse, kita harus menentukan sebuah titik
yang terletak di sisi positif bentuk Hesse. Memasukkan
titik tersebut akan menghasilkan jarak positif ke garis.


\>$getHesseForm(c,x,y,C), $at(%,[x=C[1],y=C[2]])


Sekarang hitung lingkaran luar segitiga ABC.


\>LL &= circleThrough(A,B,C); $getCircleEquation(LL,x,y)

\>O &= getCircleCenter(LL); $O


Gambarkan lingkaran beserta pusatnya. Cu dan U berbentuk
simbolik; kita evaluasi ekspresi tersebut untuk Euler.


\>plotCircle(LL()); plotPoint(O(),"O"):


Titik potong garis-garis tinggi segitiga ABC (ortosenter)
dapat dihitung secara numerik dengan perintah berikut.


\>H &= lineIntersection(perpendicular(A,lineThrough(C,B)),...  
\>     perpendicular(B,lineThrough(A,C))); $H


Sekarang kita dapat menghitung garis Euler segitiga.


\>el &= lineThrough(H,O); $getLineEquation(el,x,y)


Tambahkan garis tersebut ke gambar.


\>plotPoint(H(),"H"); plotLine(el(),"Garis Euler"):


Titik berat seharusnya terletak pada garis ini.


\>M &= (A+B+C)/3; $getLineEquation(el,x,y) with [x=M[1],y=M[2]]

\>plotPoint(M(),"M"): // titik berat


Menurut teori, MH=2*MO. Kita perlu menyederhanakan hasilnya menggunakan radcan untuk membuktikannya.


\>$distance(M,H)/distance(M,O)|radcan


Kumpulan fungsi ini juga menyediakan fungsi-fungsi untuk sudut.


\>$computeAngle(A,C,B), degprint(%())


    60°15'18.43''

Persamaan pusat lingkaran dalam tidak terlalu sederhana.


\>Q &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A))|radcan; $Q


Mari hitung juga ekspresi jari-jari lingkaran dalam.


\>r &= distance(Q,projectToLine(Q,lineThrough(A,B)))|ratsimp; $r

\>LD &=  circleWithCenter(Q,r); // Lingkaran dalam


Tambahkan lingkaran tersebut ke gambar.


\>color(5); plotCircle(LD()):


## Parabola

Selanjutnya akan dicari persamaan tempat kedudukan titik-titik yang berjarak sama ke titik C
dan ke garis AB.


\>p &= getHesseForm(lineThrough(A,B),x,y,C)-distance([x,y],C); $p='0


Persamaan tersebut dapat digambar menjadi satu dengan gambar sebelumnya.


\>plot2d(p,level=0,add=1,contourcolor=6):


Persamaan ini seharusnya dapat dinyatakan sebagai suatu fungsi, tetapi
pemecah persamaan bawaan Maxima hanya dapat menemukan penyelesaiannya
setelah persamaan dikuadratkan. Akibatnya, muncul penyelesaian semu.


\>akar &= solve(getHesseForm(lineThrough(A,B),x,y,C)^2-distance([x,y],C)^2,y)


    
            [y = - 3 x - sqrt(70) sqrt(9 - 2 x) + 26, y = - 3 x + sqrt(70) sqrt(9 - 2 x) + 26]
    

Penyelesaian pertama adalah


maxima: akar[1]


Dengan menambahkan penyelesaian pertama ke gambar, terlihat bahwa kurva tersebut benar-benar merupakan
tempat kedudukan titik yang kita cari. Menurut teori, kurva ini adalah parabola yang diputar.


\>plot2d(&rhs(akar[1]),add=1):

\>function g(x) &= rhs(akar[1]); $'g(x)= g(x)// fungsi yang mendefinisikan kurva di atas

\>T &=[-1, g(-1)]; // ambil sebarang titik pada kurva tersebut

\>dTC &= distance(T,C); $fullratsimp(dTC), $float(%) // jarak T ke C

\>U &= projectToLine(T,lineThrough(A,B)); $U // proyeksi T pada garis AB 

\>dU2AB &= distance(T,U); $fullratsimp(dU2AB), $float(%) // jatak T ke AB


Ternyata jarak T ke C sama dengan jarak T ke AB. Coba Anda pilih titik T yang lain dan
ulangi perhitungan-perhitungan di atas untuk menunjukkan bahwa hasilnya juga sama.


# Contoh 5: Trigonometri Rasional

Bagian ini terinspirasi oleh ceramah N.J. Wildberger. Dalam bukunya "Divine Proportions",
Wildberger mengusulkan penggantian konsep jarak dan sudut klasik dengan kuadrans
(quadrance) dan spread. Dengan konsep tersebut, kita dapat menghindari penggunaan
fungsi trigonometri pada banyak contoh dan tetap menggunakan perhitungan rasional.


Berikut ini saya memperkenalkan konsep-konsep tersebut dan menyelesaikan beberapa
persoalan. Di sini digunakan perhitungan simbolik Maxima, yang sebenarnya menyembunyikan
keunggulan utama trigonometri rasional, yaitu perhitungan dapat dilakukan hanya
dengan kertas dan pensil. Anda dapat mencoba memeriksa hasilnya tanpa komputer.


Intinya, perhitungan rasional secara simbolik sering menghasilkan bentuk
yang sederhana. Sebaliknya, trigonometri klasik dapat memberikan ekspresi
trigonometri rumit yang hanya bisa dinyatakan sebagai pendekatan numerik.


\>load geometry;


Sebagai pengantar pertama, gunakan segitiga siku-siku dengan
perbandingan sisi Mesir yang terkenal, yaitu 3, 4, dan 5.
Perintah berikut merupakan perintah Euler untuk menggambar
geometri bidang yang tersedia dalam file "geometry.e".


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg(30);


Tentu saja,


dengan wa sebagai sudut di A. Cara biasa untuk menghitung sudut ini adalah
menggunakan invers fungsi sinus. Hasilnya merupakan sudut yang sulit dinyatakan
dalam bentuk sederhana dan hanya dapat ditampilkan sebagai nilai pendekatan.


\>wa := arcsin(3/5); degprint(wa)


    36°52'11.63''

Trigonometri rasional berusaha menghindari masalah ini.


Konsep pertama dalam trigonometri rasional adalah
kuadrans (quadrance), yang menggantikan jarak. Kuadrans
adalah kuadrat jarak. Pada pembahasan berikut, a,
b, dan c menyatakan kuadrans sisi-sisi segitiga.
Dengan demikian, teorema Pythagoras menjadi a+b=c.


\>a &= 3^2; b &= 4^2; c &= 5^2; &a+b=c


    
                                              25 = 25
    

Konsep kedua dalam trigonometri rasional adalah spread, yang mengukur besar bukaan
antara dua garis. Nilainya 0 untuk garis-garis sejajar dan 1 untuk garis-garis
saling tegak lurus. Spread sama dengan kuadrat sinus sudut antara kedua garis.


Spread antara garis AB dan AC pada gambar di atas didefinisikan sebagai


dengan a dan c adalah kuadrans dari suatu segitiga siku-siku yang memiliki satu titik sudut di A.


\>sa &= a/c; $sa


Tentu saja, ini lebih mudah dihitung dibandingkan sudutnya. Namun,
kita kehilangan sifat bahwa sudut dapat dijumlahkan dengan mudah.


Kita juga dapat mengubah nilai pendekatan sudut wa
menjadi spread dan menampilkannya sebagai pecahan.


\>fracprint(sin(wa)^2)


    9/25

Aturan cosinus dalam trigonometri klasik dapat dinyatakan sebagai "hukum silang" (cross law) berikut.


Di sini a, b, dan c adalah kuadrans sisi-sisi segitiga, sedangkan sa merupakan
spread pada titik sudut A. Seperti biasa, sisi a berhadapan dengan titik sudut A.


Hukum-hukum tersebut telah diimplementasikan dalam file geometry.e yang dimuat ke Euler.


\>$crosslaw(aa,bb,cc,saa)


Dalam contoh ini, kita memperoleh


\>$crosslaw(a,b,c,sa)


Gunakan hukum silang untuk mencari spread di A. Caranya,
bentuk hukum silang menggunakan kuadrans a, b, dan c, lalu
selesaikan persamaan terhadap spread sa yang belum diketahui.


Perhitungan ini mudah dilakukan dengan tangan, tetapi di sini kita menggunakan
Maxima. Tentu saja, hasilnya sama dengan yang telah diperoleh sebelumnya.


\>$crosslaw(a,b,c,x), $solve(%,x)


Hal ini sudah kita ketahui. Definisi spread
merupakan kasus khusus dari hukum silang.


Kita juga dapat menyelesaikannya untuk a, b, dan c secara
umum. Hasilnya adalah rumus untuk menghitung spread
sebuah sudut segitiga dari kuadrans ketiga sisinya.


\>$solve(crosslaw(aa,bb,cc,x),x)


Hasilnya dapat dijadikan fungsi. Namun, fungsi semacam
itu sudah tersedia dalam file geometry.e pada Euler.


\>$spread(a,b,c)


Sebagai contoh, fungsi tersebut dapat digunakan untuk menghitung sudut segitiga dengan sisi-sisi


Hasilnya berupa bilangan rasional, yang tidak mudah diperoleh jika menggunakan trigonometri klasik.


\>$spread(a,a,4\*a/7)


Berikut besar sudut dalam derajat.


\>degprint(arcsin(sqrt(6/7)))


    67°47'32.44''

## Contoh Lain

Sekarang kita coba contoh yang lebih lanjut.


Tentukan tiga titik sudut segitiga sebagai berikut.


\>A&:=[1,2]; B&:=[4,3]; C&:=[0,4]; ...  
\>   setPlotRange(-1,5,1,7); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


Dengan teorema Pythagoras, jarak antara dua titik mudah
dihitung. Pertama, gunakan fungsi distance dari file
geometri Euler. Fungsi distance menggunakan geometri klasik.


\>$distance(A,B)


Euler juga menyediakan fungsi untuk
menghitung kuadrans antara dua titik.


Dalam contoh berikut, karena c+b tidak sama dengan
a, segitiga tersebut bukan segitiga siku-siku.


\>c &= quad(A,B); $c, b &= quad(A,C); $b, a &= quad(B,C); $a,


Pertama, hitung sudut dengan cara tradisional. Fungsi computeAngle menggunakan cara biasa
berdasarkan hasil kali titik dua vektor. Hasilnya adalah pendekatan bilangan desimal.


\>wb &= computeAngle(A,B,C); $wb, $(wb/pi\*180)()


    32.4711922908

Dengan kertas dan pensil, hal yang sama dapat dihitung menggunakan hukum silang.
Masukkan kuadrans a, b, dan c ke dalam hukum silang dan selesaikan terhadap x.


\>$crosslaw(a,b,c,x), $solve(%,x), //(b+c-a)^=4b.c(1-x)


Itulah yang dilakukan oleh fungsi spread dalam file "geometry.e".


\>sb &= spread(b,a,c); $sb


Maxima memperoleh hasil yang sama dengan trigonometri biasa jika kita memaksanya
melakukan penyederhanaan. Maxima dapat menyederhanakan suku sin(arccos(...)) menjadi
bentuk pecahan. Kebanyakan pelajar mungkin sulit melakukannya secara manual.


\>$sin(computeAngle(A,B,C))^2


Setelah mengetahui spread di B, kita dapat menghitung tinggi ha pada sisi a. Ingat bahwa


sesuai definisinya.


\>ha &= c\*sb; $ha


Gambar berikut dibuat dengan program geometri
C.a.R. yang dapat menggambar kuadrans dan spread.


image: (20) Rational_Geometry_CaR.png


Menurut definisi, panjang ha merupakan akar kuadrat dari kuadransnya.


\>$sqrt(ha)


Sekarang kita dapat menghitung luas segitiga. Jangan
lupa bahwa yang kita gunakan adalah kuadrans!


\>$sqrt(ha)\*sqrt(a)/2


Rumus determinan yang biasa memberikan hasil yang sama.


\>$areaTriangle(B,A,C)


## Rumus Heron

Sekarang selesaikan persoalan ini secara umum!


\>&remvalue(a,b,c,sb,ha);


Pertama, hitung spread di B untuk segitiga dengan sisi a, b, dan c.
Kemudian hitung kuadrat luasnya (disebut juga "quadrea"), faktorkan
menggunakan Maxima, dan kita memperoleh rumus Heron yang terkenal.


Memang, perhitungan ini sulit dilakukan hanya dengan kertas dan pensil.


\>$spread(b^2,c^2,a^2), $factor(%\*c^2\*a^2/4)


## Aturan Tiga Spread

Kelemahan spread adalah nilainya tidak bisa langsung dijumlahkan seperti sudut.


Namun, tiga spread pada segitiga memenuhi "aturan tiga spread" berikut.


\>&remvalue(sa,sb,sc); $triplespread(sa,sb,sc)


Aturan ini berlaku untuk setiap tiga sudut yang jumlahnya 180°.


Karena spread dari


adalah sama, aturan tiga spread juga berlaku jika


Karena spread dari sudut negatif juga sama, aturan tiga spread berlaku pula jika


Sebagai contoh, kita dapat menghitung spread dari sudut 60°, yaitu 3/4. Namun, persamaan
tersebut juga mempunyai penyelesaian kedua, yaitu ketika semua spread bernilai 0.


\>$solve(triplespread(x,x,x),x)


Spread dari sudut 90° jelas bernilai 1. Jika dua sudut
berjumlah 90°, spread keduanya memenuhi persamaan tiga
spread dengan a,b,1. Perhitungan berikut menghasilkan a+b=1.


\>$triplespread(x,y,1), $solve(%,x)


Karena spread sudut 180°-t sama dengan spread sudut
t, rumus tiga spread juga berlaku jika satu sudut
merupakan jumlah atau selisih dua sudut lainnya.


Dengan demikian, kita dapat mencari spread dari sudut rangkap. Perhatikan bahwa
lagi-lagi terdapat dua penyelesaian. Kita jadikan hasilnya sebagai fungsi.


\>$solve(triplespread(a,a,x),x), function doublespread(a) &= factor(rhs(%[1]))


    
                                           - 4 (a - 1) a
    

## Garis Bagi Sudut

Berikut keadaan yang sudah kita kenal.


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


Mari hitung panjang garis bagi sudut di A. Namun, kita
ingin menyelesaikannya untuk a, b, dan c secara umum.


\>&remvalue(a,b,c);


Pertama, hitung spread dari sudut di A yang
dibagi dua menggunakan rumus tiga spread.


Masalah pada rumus ini muncul kembali: terdapat dua
penyelesaian. Kita harus memilih yang benar. Penyelesaian
lainnya berkaitan dengan pembagian dua sudut 180°-wa.


\>$triplespread(x,x,a/(a+b)), $solve(%,x), sa2 &= rhs(%[1]); $sa2


Mari periksa hasilnya pada segitiga siku-siku dengan perbandingan Mesir.


\>$sa2 with [a=3^2,b=4^2]


Kita dapat menampilkan sudut di Euler
setelah mengubah spread menjadi radian.


\>wa2 := arcsin(sqrt(1/10)); degprint(wa2)


    18°26'5.82''

Titik P adalah perpotongan garis bagi sudut dengan sumbu-y.


\>P := [0,tan(wa2)\*4]


    [0,  1.33333]

\>plotPoint(P,"P"); plotSegment(A,P):


Mari periksa sudut-sudut pada contoh khusus ini.


\>computeAngle(C,A,P), computeAngle(P,A,B)


    0.321750554397
    0.321750554397

Sekarang hitung panjang garis bagi sudut AP.


Kita menggunakan teorema sinus pada segitiga
APC. Teorema tersebut menyatakan bahwa


berlaku pada setiap segitiga. Setelah dikuadratkan, persamaan ini menjadi "hukum spread"


dengan a, b, dan c menyatakan kuadrans.


Karena spread CPA adalah 1-sa2, kita memperoleh bisa/1=b/(1-sa2)
sehingga dapat menghitung bisa (kuadrans garis bagi sudut).


\>&factor(ratsimp(b/(1-sa2))); bisa &= %; $bisa


Mari periksa rumus ini menggunakan nilai-nilai pada segitiga Mesir.


\>sqrt(mxmeval("at(bisa,[a=3^2,b=4^2])")), distance(A,P)


    4.21637021356
    4.21637021356

Kita juga dapat menghitung P menggunakan rumus spread.


\>py&=factor(ratsimp(sa2\*bisa)); $py


Nilainya sama dengan yang diperoleh dari rumus trigonometri.


\>sqrt(mxmeval("at(py,[a=3^2,b=4^2])"))


    1.33333333333

## Sudut Keliling yang Menghadap Tali Busur

Perhatikan keadaan berikut.


\>setPlotRange(1.2); ...  
\>   color(1); plotCircle(circleWithCenter([0,0],1)); ...  
\>   A:=[cos(1),sin(1)]; B:=[cos(2),sin(2)]; C:=[cos(6),sin(6)]; ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   color(3); plotSegment(A,B,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   color(1); O:=[0,0];  plotPoint(O,"0"); ...  
\>   plotSegment(A,O); plotSegment(B,O); plotSegment(C,O,"r"); ...  
\>   insimg;


Kita dapat menggunakan Maxima untuk menyelesaikan rumus tiga spread
terhadap r pada sudut-sudut di pusat O. Dengan demikian, kita memperoleh
rumus kuadrat jari-jari lingkaran luar berdasarkan kuadrans sisi-sisinya.


Kali ini, Maxima menghasilkan beberapa akar kompleks yang kita abaikan.


\>&remvalue(a,b,c,r); // hapus nilai-nilai sebelumnya untuk perhitungan baru

\>rabc &= rhs(solve(triplespread(spread(b,r,r),spread(a,r,r),spread(c,r,r)),r)[4]); $rabc


Hasilnya dapat dijadikan fungsi Euler.


\>function periradius(a,b,c) &= rabc;


Mari periksa hasilnya untuk titik A, B, dan C.


\>a:=quadrance(B,C); b:=quadrance(A,C); c:=quadrance(A,B);


Jari-jarinya memang bernilai 1.


\>periradius(a,b,c)


    1

Faktanya, spread CBA hanya bergantung pada b dan
c. Inilah teorema sudut yang menghadap tali busur.


\>$spread(b,a,c)\*rabc | ratsimp


Spread tersebut adalah b/(4r), sehingga kita mengetahui bahwa sudut
keliling yang menghadap tali busur b besarnya setengah sudut pusat.


\>$doublespread(b/(4\*r))-spread(b,r,r) | ratsimp


# Contoh 6: Jarak Minimal pada Bidang

## Catatan Awal

Fungsi yang memasangkan setiap titik M di bidang dengan jarak AM dari suatu titik tetap
A mempunyai kurva kontur yang cukup sederhana, yaitu lingkaran-lingkaran berpusat di A.


\>&remvalue();

\>A=[-1,-1];

\>function d1(x,y):=sqrt((x-A[1])^2+(y-A[2])^2)

\>fcontour("d1",xmin=-2,xmax=0,ymin=-2,ymax=0,hue=1, ...  
\>   title="If you see ellipses, please set your window square"):


Grafiknya juga cukup sederhana, yaitu bagian atas sebuah kerucut.


\>plot3d("d1",xmin=-2,xmax=0,ymin=-2,ymax=0):


Tentu saja, nilai minimum 0 dicapai di titik A.


## Dua Titik

Sekarang perhatikan fungsi MA+MB dengan A dan B sebagai dua titik tetap.
Sudah diketahui bahwa kurva konturnya berbentuk elips dengan titik fokus A
dan B, kecuali pada nilai minimum AB yang tetap di sepanjang ruas garis [AB].


\>B=[1,-1];

\>function d2(x,y):=d1(x,y)+sqrt((x-B[1])^2+(y-B[2])^2)

\>fcontour("d2",xmin=-2,xmax=2,ymin=-3,ymax=1,hue=1):


Grafiknya lebih menarik.


\>plot3d("d2",xmin=-2,xmax=2,ymin=-3,ymax=1):


Pembatasan fungsi pada garis (AB) lebih dikenal.


\>plot2d("abs(x+1)+abs(x-1)",xmin=-3,xmax=3):


## Tiga Titik

Sekarang persoalannya lebih rumit. Tidak banyak yang mengetahui bahwa MA+MB+MC mencapai
minimum pada suatu titik di bidang, tetapi menentukan titik tersebut tidak mudah.


1) Jika salah satu sudut segitiga ABC lebih besar daripada 120° (misalnya sudut
A), maka nilai minimum dicapai tepat di titik tersebut (misalnya sebesar AB+AC).


Contoh:


\>C=[-4,1];

\>function d3(x,y):=d2(x,y)+sqrt((x-C[1])^2+(y-C[2])^2)

\>plot3d("d3",xmin=-5,xmax=3,ymin=-4,ymax=4);

\>insimg;

\>fcontour("d3",xmin=-4,xmax=1,ymin=-2,ymax=2,hue=1,title="The minimum is on A");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


2) Jika semua sudut segitiga ABC kurang dari 120°, nilai
minimum dicapai di titik F di dalam segitiga. Titik F
merupakan satu-satunya titik yang melihat ketiga sisi
segitiga ABC dengan sudut yang sama, masing-masing 120°.


\>C=[-0.5,1];

\>plot3d("d3",xmin=-2,xmax=2,ymin=-2,ymax=2):

\>fcontour("d3",xmin=-2,xmax=2,ymin=-2,ymax=2,hue=1,title="The Fermat point");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


Kegiatan menarik adalah menggambar gambar di atas menggunakan perangkat lunak geometri;
misalnya, ada program berbasis Java yang memiliki perintah untuk menggambar "garis kontur".


Temuan-temuan di atas dikaitkan dengan hakim asal Prancis, Pierre de Fermat. Ia menulis surat
kepada para peminat matematika lainnya, seperti pendeta Marin Mersenne dan Blaise Pascal yang
bekerja di bidang perpajakan. Karena itu, titik tunggal F yang meminimumkan FA+FB+FC disebut titik
Fermat pada segitiga. Namun, tampaknya beberapa tahun sebelumnya ilmuwan Italia Torricelli sudah
menemukan titik tersebut! Meskipun begitu, secara tradisional titik ini dilambangkan dengan F.


## Empat Titik

Langkah selanjutnya adalah menambahkan titik keempat D dan mencoba meminimumkan
MA+MB+MC+MD. Bayangkan Anda penyedia layanan televisi kabel yang harus menentukan
lokasi antena agar dapat melayani empat desa dengan panjang kabel sesedikit mungkin!


\>D=[1,1];

\>function d4(x,y):=d3(x,y)+sqrt((x-D[1])^2+(y-D[2])^2)

\>plot3d("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5):

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],points=1,add=1,color=12);

\>insimg;


Nilai minimum tetap ada dan dicapai pada
titik yang bukan A, B, C, maupun D.


\>function f(x):=d4(x[1],x[2])

\>neldermin("f",[0.2,0.2])


    [0.142858,  0.142857]

Dalam kasus ini, koordinat titik optimal tampaknya berupa
bilangan rasional atau mendekati bilangan rasional.


Jika ABCD merupakan persegi, kita menduga
titik optimal berada di pusat ABCD.


\>C=[-1,1];

\>plot3d("d4",xmin=-1,xmax=1,ymin=-1,ymax=1):

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],add=1,color=12,points=1);

\>insimg;


# Contoh 7: Bola Dandelin dengan Povray

Demonstrasi ini dapat dijalankan jika Povray sudah
terpasang dan pvengine.exe tersedia di jalur program.


Pertama, hitung jari-jari bola-bolanya.


Pada gambar di bawah, terlihat bahwa kita memerlukan dua lingkaran yang menyinggung
dua garis pembentuk kerucut serta sebuah garis yang membentuk bidang pemotong kerucut.


Gunakan file geometry.e dari Euler untuk keperluan ini.


\>load geometry;


Pertama, tentukan dua garis pembentuk kerucut.


\>g1 &= lineThrough([0,0],[1,a])


    
                                            [- a, 1, 0]
    

\>g2 &= lineThrough([0,0],[-1,a])


    
                                           [- a, - 1, 0]
    

Kemudian tentukan garis ketiga.


\>g &= lineThrough([-1,0],[1,1])


    
                                            [- 1, 2, 1]
    

Gambarkan semua objek yang telah dibuat.


\>setPlotRange(-1,1,0,2);

\>color(black); plotLine(g(),"")

\>a:=2; color(blue); plotLine(g1(),""), plotLine(g2(),""):


Sekarang ambil titik umum pada sumbu-y.


\>P &= [0,u]


    
                                               [0, u]
    

Hitung jaraknya ke garis g1.


\>d1 &= distance(P,projectToLine(P,g1)); $d1


Hitung jaraknya ke garis g.


\>d &= distance(P,projectToLine(P,g)); $d


Tentukan pusat dua lingkaran
ketika jarak-jarak tersebut sama.


\>sol &= solve(d1^2=d^2,u); $sol


Terdapat dua penyelesaian.


Evaluasi penyelesaian simboliknya untuk
memperoleh kedua pusat serta kedua jarak.


\>u := sol()


    [0.333333,  1]

\>dd := d()


    [0.149071,  0.447214]

Gambarkan lingkaran-lingkaran tersebut.


\>color(red);

\>plotCircle(circleWithCenter([0,u[1]],dd[1]),"");

\>plotCircle(circleWithCenter([0,u[2]],dd[2]),"");

\>insimg;


## Menggambar dengan Povray

Selanjutnya gambarkan semuanya menggunakan Povray. Anda dapat mengubah perintah dalam
rangkaian perintah Povray di bawah, lalu menjalankan ulang semuanya dengan Shift-Return.


Pertama, muat fungsi-fungsi Povray.


\>load povray;

\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Atur adegan visualisasi sesuai kebutuhan.


\>povstart(zoom=11,center=[0,0,0.5],height=10°,angle=140°);


Selanjutnya, tulis dua bola ke dalam file Povray.


\>writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));

\>writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));


Kemudian gambarkan kerucut transparan.


\>writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));


Buat bidang yang dibatasi oleh kerucut.


\>gp=g();

\>pc=povcone([0,0,0],0,[0,0,a],1,"");

\>vp=[gp[1],0,gp[2]]; dp=gp[3];

\>writeln(povplane(vp,dp,povlook(blue,0.5),pc));


Sekarang tentukan dua titik pada lingkaran
tempat bola-bola menyinggung kerucut.


\>function turnz(v) := return [-v[2],v[1],v[3]]

\>P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);

\>writeln(povpoint(P1,povlook(yellow)));

\>P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);

\>writeln(povpoint(P2,povlook(yellow)));


Kemudian tentukan dua titik tempat bola-bola menyinggung
bidang. Kedua titik ini merupakan fokus elips.


\>P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];

\>writeln(povpoint(P3,povlook(yellow)));

\>P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];

\>writeln(povpoint(P4,povlook(yellow)));


Selanjutnya, hitung titik potong garis P1P2 dengan bidang.


\>t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)\*(P2-P1);

\>writeln(povpoint(P5,povlook(yellow)));


Hubungkan titik-titik dengan ruas garis.


\>writeln(povsegment(P1,P2,povlook(yellow)));

\>writeln(povsegment(P5,P3,povlook(yellow)));

\>writeln(povsegment(P5,P4,povlook(yellow)));


Sekarang buat pita abu-abu pada tempat bola-bola menyinggung kerucut.


\>pcw=povcone([0,0,0],0,[0,0,a],1.01);

\>pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc1],povlook(gray)));

\>pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc2],povlook(gray)));


Jalankan program Povray.


\>povend();


Untuk menghasilkan tampilan anaglif, semua objek perlu dimasukkan ke dalam
fungsi adegan visualisasi. Fungsi ini akan digunakan dua kali nanti.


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
Untuk menikmati efek berikut, diperlukan kacamata merah/sian.


\>povanaglyph("scene",zoom=11,center=[0,0,0.5],height=10°,angle=140°);


# Contoh 8: Geometri Bumi

Pada lembar kerja ini, kita akan melakukan beberapa perhitungan geometri bola. Fungsi-fungsinya
terdapat di file "spherical.e" dalam folder contoh. Kita harus memuat file itu terlebih dahulu.


\>load "spherical.e";


Untuk memasukkan posisi geografis, gunakan vektor dua koordinat
dalam radian (lintang utara dan bujur timur; nilai negatif
untuk selatan dan barat). Berikut koordinat kampus FMIPA UNY.


\>FMIPA=[rad(-7,-46.467),rad(110,23.05)]


    [-0.13569,  1.92657]

Posisi ini dapat ditampilkan menggunakan sposprint (perintah untuk menampilkan posisi pada bola).


\>sposprint(FMIPA) // posisi garis lintang dan garis bujur FMIPA UNY


    S 7°46.467' E 110°23.050'

Mari tambahkan dua kota lain, Solo dan Semarang.


\>Solo=[rad(-7,-34.333),rad(110,49.683)]; Semarang=[rad(-6,-59.05),rad(110,24.533)];

\>sposprint(Solo), sposprint(Semarang),


    S 7°34.333' E 110°49.683'
    S 6°59.050' E 110°24.533'

Pertama, hitung vektor dari satu titik ke titik lainnya pada bola ideal.
Vektor ini berbentuk [arah,jarak] dalam radian. Untuk menghitung jarak
di permukaan Bumi, kalikan dengan jari-jari Bumi pada lintang 7°.


\>br=svector(FMIPA,Solo); degprint(br[1]), br[2]\*rearth(7°)-\>km // perkiraan jarak FMIPA-Solo


    65°20'26.60''
    53.8945384608

Hasil ini merupakan pendekatan yang baik. Fungsi-fungsi
berikut menggunakan pendekatan yang lebih akurat.
Untuk jarak sependek ini, hasilnya hampir sama.


\>esdist(FMIPA,Semarang)-\>" km" // perkiraan jarak FMIPA-Semarang


    88.0114026318 km

Ada fungsi untuk menghitung arah dengan memperhitungkan bentuk elipsoid
Bumi. Sekali lagi, kita menampilkan hasilnya dalam format yang lebih lanjut.


\>sdegprint(esdir(FMIPA,Solo))


         65.34°

Jumlah sudut segitiga pada permukaan bola lebih besar daripada 180°.


\>asum=sangle(Solo,FMIPA,Semarang)+sangle(FMIPA,Solo,Semarang)+sangle(FMIPA,Semarang,Solo); degprint(asum)


    180°0'10.77''

Hal ini dapat digunakan untuk menghitung luas segitiga.
Catatan: untuk segitiga kecil, hasilnya tidak
akurat karena kesalahan pengurangan pada asum-pi.


\>(asum-pi)\*rearth(48°)^2-\>" km^2" // perkiraan luas segitiga FMIPA-Solo-Semarang


    2123.67056312 km^2

Ada fungsi khusus yang menggunakan lintang rata-rata
segitiga untuk menghitung jari-jari Bumi sekaligus menangani
kesalahan pembulatan pada segitiga yang sangat kecil.


\>esarea(Solo,FMIPA,Semarang)-\>" km^2", //perkiraan yang sama dengan fungsi esarea()


    2123.64310526 km^2

Kita juga dapat menambahkan vektor pada posisi. Sebuah vektor berisi
arah dan jarak, keduanya dalam radian. Untuk memperoleh vektor gunakan
svector, dan untuk menambahkan vektor pada posisi gunakan saddvector.


\>v=svector(FMIPA,Solo); sposprint(saddvector(FMIPA,v)), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

Fungsi-fungsi tersebut menganggap Bumi sebagai bola ideal. Perhitungan serupa dapat diterapkan pada Bumi.


\>sposprint(esadd(FMIPA,esdir(FMIPA,Solo),esdist(FMIPA,Solo))), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

Mari beralih ke contoh yang lebih jauh, yaitu Tugu Jogja dan Monas
Jakarta (menggunakan Google Earth untuk mencari koordinatnya).


\>Tugu=[-7.7833°,110.3661°]; Monas=[-6.175°,106.811944°];

\>sposprint(Tugu), sposprint(Monas)


    S 7°46.998' E 110°21.966'
    S 6°10.500' E 106°48.717'

Menurut Google Earth, jaraknya 429,66 km.
Kita memperoleh nilai pendekatan yang baik.


\>esdist(Tugu,Monas)-\>" km" // perkiraan jarak Tugu Jogja - Monas Jakarta


    431.565659488 km

Arah yang diperoleh sama dengan arah yang dihitung menggunakan Google Earth.


\>degprint(esdir(Tugu,Monas))


    294°17'2.85''

Namun, jika arah dan jarak ditambahkan ke posisi awal, kita tidak
lagi mendapatkan posisi tujuan yang tepat. Hal itu terjadi
karena kita tidak menghitung fungsi invers secara eksak, melainkan
menggunakan pendekatan jari-jari Bumi sepanjang lintasan.


\>sposprint(esadd(Tugu,esdir(Tugu,Monas),esdist(Tugu,Monas)))


    S 6°10.500' E 106°48.717'

Meskipun demikian, kesalahannya tidak besar.


\>sposprint(Monas),


    S 6°10.500' E 106°48.717'

Tentu saja, kita tidak dapat bergerak dari satu tempat ke tempat lain dengan arah
kompas yang selalu sama jika ingin menempuh jalur terpendek. Bayangkan Anda
terbang ke arah timur laut dari titik mana pun di Bumi. Lintasan Anda akan berputar
menuju Kutub Utara. Lingkaran besar tidak mengikuti arah kompas yang konstan!


Perhitungan berikut menunjukkan bahwa posisi akhir akan jauh
meleset jika kita mempertahankan arah yang sama selama perjalanan.


\>dist=esdist(Tugu,Monas); hd=esdir(Tugu,Monas);


Sekarang tambahkan satu per sepuluh jarak sebanyak sepuluh kali, menggunakan arah menuju Monas yang dihitung di Tugu.


\>p=Tugu; loop 1 to 10; p=esadd(p,hd,dist/10); end;


Hasilnya meleset jauh.


\>sposprint(p), skmprint(esdist(p,Monas))


    S 6°11.250' E 106°48.372'
         1.529km

Sebagai contoh lain, ambil dua titik di
Bumi dengan garis lintang yang sama.


\>P1=[30°,10°]; P2=[30°,50°];


Lintasan terpendek dari P1 ke P2 bukan mengikuti lingkaran lintang 30°,
melainkan lintasan yang awalnya mengarah 10° lebih ke utara dari P1.


\>sdegprint(esdir(P1,P2))


         79.69°

Namun, jika kita terus mengikuti arah kompas tersebut, lintasan akan berputar
menuju Kutub Utara! Jadi, arah harus disesuaikan sepanjang perjalanan.
Sebagai pendekatan kasar, kita menyesuaikannya setiap 1/10 dari jarak total.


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

Jaraknya belum tepat karena mempertahankan arah
yang sama terlalu lama menambah sedikit kesalahan.


\>skmprint(esdist(p,P2))


         0.203km

Kita memperoleh pendekatan yang baik jika memperbarui
arah setiap 1/100 dari jarak total Tugu ke Monas.


\>p=Tugu; dist=esdist(Tugu,Monas); ...  
\>     loop 1 to 100; p=esadd(p,esdir(p,Monas),dist/100); end;

\>skmprint(esdist(p,Monas))


         0.000km

Untuk keperluan navigasi, fungsi navigate dapat menghasilkan urutan
posisi GPS di sepanjang lintasan lingkaran besar menuju Monas.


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

Kita buat fungsi untuk menggambar Bumi, kedua
posisi, dan titik-titik posisi di antaranya.


\>function testplot ...


    useglobal;
    plotearth;
    plotpos(Tugu,"Tugu Jogja"); plotpos(Monas,"Tugu Monas");
    plotposline(v);
    endfunction
</pre>
Sekarang gambarkan semuanya.


\>plot3d("testplot",angle=25, height=6,\>own,\>user,zoom=4):


Atau gunakan plot3d untuk menghasilkan tampilan anaglif.
Hasilnya tampak menarik dengan kacamata merah/sian.


\>plot3d("testplot",angle=25,height=6,distance=5,own=1,anaglyph=1,zoom=4):


# Latihan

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
singgung apabila hasil kali panjang sisi-sisi yang berhadapan sama.


4. Gambarlah suatu ellips jika diketahui kedua titik fokusnya,
misalnya P dan Q. Ingat ellips dengan fokus P dan Q adalah tempat
kedudukan titik-titik yang jumlah jarak ke P dan ke Q selalu sama
(konstan).


5. Gambarlah suatu hiperbola jika diketahui kedua titik fokusnya,
misalnya P dan Q. Ingat ellips dengan fokus P dan Q adalah tempat
kedudukan titik-titik yang selisih jarak ke P dan ke Q selalu sama
(konstan).


# Penyelesaian Latihan 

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


Menggambar segi-n beraturan


Memanggil geometri


\>load geometry


    Numerical and symbolic geometry.

Menentukan titik pusat, banyak sisi, dan jari-jari


\>O=[0,0];

\>n=6;

\>r=3;


Menentukan sudut pusat


\>alpha=2\*pi/n;


Menentukan koordinat titik sudut


\>V=zeros(n,2);

\>loop 1 to n; t=pi/2+(#-1)\*alpha; V[#]=O+r\*[cos(t),sin(t)]; end;


 Mengatur tampilan  

\>setPlotRange(4);

\>aspect(1);


Menggambar lingkaran luar


\>plotCircle(circleWithCenter(O,r),"Lingkaran luar");


Menggambar titik pusat


\>plotPoint(O,"O");


Menggambar titik sudut


\>loop 1 to n; plotPoint(V[#],""); end;


Menggambar sisi segi-n


\>loop 1 to n-1; plotSegment(V[#],V[#+1]); end;

\>plotSegment(V[n],V[1]);


Menampilkan koordinat titik sudut


\>V


                0             3 
         -2.59808           1.5 
         -2.59808          -1.5 
                0            -3 
          2.59808          -1.5 
          2.59808           1.5 

2. Gambarlah suatu parabola yang melalui 3 titik yang diketahui.


Petunjuk:


- Misalkan persamaan parabolanya y= ax^2+bx+c.


- Substitusikan koordinat titik-titik yang diketahui ke persamaan
tersebut.


- Selesaikan SPL yang terbentuk untuk mendapatkan nilai-nilai a, b, c.


Menggambar parabola melalui 3 titik


Menentukan tiga titik


\>A=[-1,1];

\>B=[0,0];

\>C=[1,1];


Mengambil koordinat x dan y


\>x1=A[1]; y1=A[2];

\>x2=B[1]; y2=B[2];

\>x3=C[1]; y3=C[2];


Membentuk matriks SPL


\>M=[x1^2,x1,1;x2^2,x2,1;x3^2,x3,1];

\>Y=[y1;y2;y3];


Menentukan nilai a, b, dan c


\>abc=inv(M)


              0.5            -1           0.5 
             -0.5             0           0.5 
                0             1             0 

\>a=abc[1];

\>b=abc[2];

\>c=abc[3];


Menampilkan koefisien


\>a


    [0.5,  -1,  0.5]

\>b


    [-0.5,  0,  0.5]

\>c


    [0,  1,  0]

Membentuk fungsi parabola


\>function f(x) := a\*x^2+b\*x+c


Menggambar titik-titik yang diketahui


\>setPlotRange(-3,3,-1,5);

\>aspect(1);

\>plotPoint(A,"A");

\>plotPoint(B,"B");

\>plotPoint(C,"C");


Menggambar parabola menggunakan titik-titik pendekatan


\>N=100;

\>X=linspace(-2,2,N);

\>loop 1 to N-1;plotSegment([X[#],f(X[#])],[X[#+1],f(X[#+1])]);end;


    Arguments for fromscreen are [c r]!
    toscreen:
        if y==none then return _toscreen(x);
    plotLabel:
        c=toscreen(p);
    Try "trace errors" to inspect local variables after errors.
    plotSegment:
        plotLabel(name,A+v/2,[-v[2],v[1]],d);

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
singgung apabila hasil kali panjang sisi-sisi yang berhadapan sama.


Menggambar segi-4 garis singgung


Menentukan empat titik sudut


\>A=[0,2];

\>B=[2,0];

\>C=[0,-2];

\>D=[-2,0];


Mengatur tampilan


\>setPlotRange(-3,3,-3,3);

\>aspect(1);


Menggambar titik-titik sudut


\>plotPoint(A,"A");

\>plotPoint(B,"B");

\>plotPoint(C,"C");

\>plotPoint(D,"D");


Menggambar segi-4 ABCD


\>plotSegment(A,B);

\>plotSegment(B,C);

\>plotSegment(C,D);

\>plotSegment(D,A);


Menghitung panjang sisi-sisi


\>AB=distance(A,B);

\>BC=distance(B,C);

\>CD=distance(C,D);

\>DA=distance(D,A);

\>AB


    2.82842712475

\>BC


    2.82842712475

\>CD


    2.82842712475

\>DA


    2.82842712475

Menentukan garis bagi keempat sudut


\>g1=angleBisector(D,A,B);

\>g2=angleBisector(A,B,C);

\>g3=angleBisector(B,C,D);

\>g4=angleBisector(C,D,A);


Menggambar garis bagi sudut


\>color(5);

\>plotLine(g1);

\>plotLine(g2);

\>plotLine(g3);

\>plotLine(g4);

\>color(1);


Menentukan titik potong garis bagi sudut


\>I=lineIntersection(g1,g2);

\>plotPoint(I,"I");


Memeriksa apakah garis bagi sudut lainnya melalui I


\>e3=distance(I,projectToLine(I,g3));

\>e4=distance(I,projectToLine(I,g4));

\>e3


    0

\>e4


    0

Menghitung jumlah panjang sisi yang berhadapan


\>S1=AB+CD;

\>S2=BC+DA;

\>S1


    5.65685424949

\>S2


    5.65685424949

Menghitung hasil kali panjang sisi yang berhadapan


\>K1=AB\*CD;

\>K2=BC\*DA;

\>K1


    8

\>K2


    8

4. Gambarlah suatu ellips jika diketahui kedua titik fokusnya,
misalnya P dan Q. Ingat ellips dengan fokus P dan Q adalah tempat
kedudukan titik-titik yang jumlah jarak ke P dan ke Q selalu sama
(konstan).


Menggambar ellips berdasarkan dua titik fokus


Menentukan titik fokus


\>P=[-2,0];

\>Q=[2,0];


Menentukan jumlah jarak kedua fokus


\>k=6;


Menentukan pusat ellips


\>O=(P+Q)/2;


Menentukan jarak fokus ke pusat


\>c=distance(O,Q);


Menentukan panjang sumbu utama


\>a=k/2;


Menentukan panjang sumbu minor


\>b=sqrt(a^2-c^2);


Menentukan vektor arah sumbu utama


\>e=(Q-P)/distance(P,Q);


Menentukan vektor arah sumbu minor


\>v=[-e[2],e[1]];


Menampilkan nilai a, b, dan c


\>a


    3

\>b


    2.2360679775

\>c


    2

 Mengatur tampilan  

\>setPlotRange(-4,4,-3,3);

\>aspect(1);


Menggambar titik fokus dan pusat


\>plotPoint(P,"P");

\>plotPoint(Q,"Q");

\>plotPoint(O,"O");


Menggambar ellips


\>N=200;

\>T=linspace(0,2\*pi,N);

\>V=zeros(N,2);

\>loop 1 to N; V[#]=O+a\*cos(T[#])\*e+b\*sin(T[#])\*v; end;


Menghubungkan titik-titik ellips


\>loop 1 to N-1; plotSegment(V[#],V[#+1]); end;


Menutup Kurva Ellips


\>plotSegment(V[N],V[1]);


5. Gambarlah suatu hiperbola jika diketahui kedua titik fokusnya,
misalnya P dan Q. Ingat ellips dengan fokus P dan Q adalah tempat
kedudukan titik-titik yang selisih jarak ke P dan ke Q selalu sama
(konstan).


Menggambar hiperbola berdasarkan dua titik fokus


Menentukan titik fokus


\>P=[-2,0];

\>Q=[2,0];


Menentukan selisih jarak kedua fokus


\>k=2;


Menentukan pusat hiperbola


\>O=(P+Q)/2;


Menentukan jarak fokus ke pusat


\>c=distance(O,Q);


Menentukan nilai a


\>a=k/2;


Menentukan nilai b


\>b=sqrt(c^2-a^2);


Menentukan vektor arah sumbu utama


\>e=(Q-P)/distance(P,Q);


Menentukan vektor arah sumbu minor


\>v=[-e[2],e[1]];


Menampilkan nilai a, b, dan c


\>a


    1

\>b


    1.73205080757

\>c


    2

Mengatur tampilan


\>setPlotRange(-5,5,-5,5);

\>aspect(1);


Menggambar titik fokus dan pusat


\>plotPoint(P,"P");

\>plotPoint(Q,"Q");

\>plotPoint(O,"O");


Menentukan nilai parameter


\>N=150;

\>T=linspace(-2,2,N);


Menyiapkan koordinat cabang kanan dan kiri


\>V1=zeros(N,2);

\>V2=zeros(N,2);


Menghitung koordinat hiperbola


\>loop 1 to N; V1[#]=O+a\*cosh(T[#])\*e+b\*sinh(T[#])\*v; V2[#]=O-a\*cosh(T[#])\*e+b\*sinh(T[#])\*v; end;


Menggambar cabang kedua


\>loop 1 to N-1; plotSegment(V2[#],V2[#+1]); end;


