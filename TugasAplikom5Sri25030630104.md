# TUGAS GRAFIK 3D PEKAN 7-8
materi secara runtut berdasarkan perintah yang ada di besmart.


Hasil yang sudah saya kerjakan ada di bagian paling bawah. 


# MENGGAMBAR KURVA DAN GRAFIK TIGA DIMENSI (3D) DENGAN EMT

Nama          : Sri Wahyuni


NIM           : 25030630104


Program Studi : Matematika F


# Menggambar Plot 3D dengan EMT

Ini adalah pengantar pembuatan grafik 3D di Euler. Grafik 3D
diperlukan untuk memvisualisasikan fungsi dua variabel.


Euler menggambar fungsi-fungsi ini menggunakan algoritma pengurutan
agar bagian di belakang tidak terlihat. Secara umum, Euler menggunakan
proyeksi pusat. Secara bawaan, tampilan dilihat dari kuadran x-y
positif menuju titik asal x=y=z=0. Namun, angle=0° menghasilkan
pandangan searah sumbu y. Sudut pandang dan ketinggian tampilan dapat
diubah.


Euler dapat menggambar:


* 
permukaan dengan bayangan serta garis atau rentang kontur,

* 
kumpulan titik,

* 
kurva parametrik,

* 
permukaan implisit.


Grafik 3D suatu fungsi dibuat dengan plot3d. Cara termudah adalah
menggambar ekspresi dalam x dan y. Parameter r menentukan rentang
grafik di sekitar (0,0).


\>aspect(1.5); plot3d("x^2+sin(y)",-5,5,0,6\*pi):

\>plot3d("x^2+x\*sin(y)",-5,5,0,6\*pi):


Silakan lakukan modifikasi agar gambar "talang bergelombang" tersebut tidak lurus melainkan
melengkung/melingkar, baik
melingkar secara mendatar maupun melingkar turun/naik (seperti papan peluncur pada kolam renang.
Temukan rumusnya.


# Fungsi Dua Variabel

Untuk membuat grafik suatu fungsi, gunakan:


* 
ekspresi sederhana dalam x dan y,

* 
nama fungsi dua variabel,

* 
atau matriks data.


Tampilan bawaan berupa kisi kawat terisi dengan warna berbeda pada kedua sisinya. Jumlah interval
kisi bawaan adalah 10, tetapi permukaan dibentuk dari 40×40 persegi panjang. Pengaturan tersebut
dapat diubah.


* 
n=40, n=[40,40]: jumlah pembagian untuk membentuk permukaan pada tiap arah.

* 
grid=10, grid=[10,10]: jumlah interval garis kisi pada tiap arah.


Contoh ini menggunakan nilai bawaan n=40 dan grid=10.


\>plot3d("x^2+y^2"):


Interaksi pengguna dapat dilakukan melalui parameter &gt;user. Pengguna dapat menekan tombol berikut.


* 
left, right, up, down: mengubah sudut pandang.

* 
+, -: memperbesar atau memperkecil tampilan.

* 
a: menghasilkan gambar anaglif (lihat penjelasan di bawah).

* 
l: mengaktifkan atau menonaktifkan perubahan arah sumber cahaya (lihat di bawah).

* 
space: mengembalikan tampilan awal.

* 
return: mengakhiri interaksi.


\>plot3d("exp(-x^2+y^2)",\>user, ...  
\>     title="Turn with the vector keys (press return to finish)"):


Rentang grafik fungsi dapat ditentukan dengan:


* 
a,b: rentang sumbu x.

* 
c,d: rentang sumbu y.

* 
r: daerah persegi simetris di sekitar (0,0).

* 
n: jumlah subinterval untuk menggambar grafik.


Beberapa parameter dapat digunakan untuk mengatur skala fungsi atau mengubah tampilan grafik.


fscale: mengatur skala nilai fungsi (nilai bawaan adalah &lt;fscale).


scale: bilangan atau vektor 1×2 untuk mengatur skala arah x dan y.


frame: jenis bingkai (bawaan 1).


\>plot3d("exp(-(x^2+y^2)/5)",r=10,n=80,fscale=4,scale=1.2,frame=3,\>user):


Sudut dan posisi tampilan dapat diubah dengan berbagai cara.


* 
distance: jarak pandang ke grafik.

* 
zoom: tingkat pembesaran.

* 
angle: sudut terhadap arah sumbu y negatif dalam radian.

* 
height: ketinggian sudut pandang dalam radian.


Nilai bawaannya dapat dilihat atau diubah menggunakan fungsi view(), yang mengembalikan parameter
dalam urutan di atas.


\>view


    [5,  2.6,  2,  0.4]

Jarak pandang yang lebih dekat membutuhkan pembesaran lebih kecil. Efeknya menyerupai lensa sudut
lebar.


Pada contoh berikut, angle=0 dan height=0 memberikan pandangan dari arah sumbu y negatif. Dalam
keadaan ini, label sumbu y disembunyikan.


\>plot3d("x^2+y",distance=3,zoom=1,angle=pi/2,height=0):


Tampilan grafik selalu diarahkan ke pusat kubus grafik. Pusat tersebut dapat digeser menggunakan
parameter center.


\>plot3d("x^4+y^2",a=0,b=1,c=-1,d=1,angle=-20°,height=20°, ...  
\>     center=[0.4,0,0],zoom=5):


Grafik diskalakan agar sesuai dengan kubus satuan ketika ditampilkan. Karena itu, jarak pandang atau
zoom tidak perlu diubah sesuai ukuran grafik. Akan tetapi, label tetap menunjukkan ukuran sebenarnya.


Jika pengaturan tersebut dimatikan dengan scale=false, Anda perlu mengatur distance atau zoom dan
memindahkan center agar seluruh grafik masuk ke jendela gambar.


\>plot3d("5\*exp(-x^2-y^2)",r=2,<fscale,<scale,distance=13,height=50°, ...  
\>     center=[0,0,-2],frame=3):


Grafik polar juga tersedia. Parameter polar=true menghasilkan grafik polar. Fungsinya tetap harus
berupa fungsi x dan y. Parameter fscale mengatur skala fungsi secara tersendiri; tanpa parameter ini,
fungsi diskalakan agar masuk ke dalam kubus.


\>plot3d("1/(x^2+y^2+1)",r=5,\>polar, ...  
\>   fscale=2,\>hue,n=100,zoom=4,\>contour,color=blue):

\>function f(r) := exp(-r/2)\*cos(r); ...  
\>   plot3d("f(x^2+y^2)",\>polar,scale=[1,1,0.4],r=pi,frame=3,zoom=4):


Parameter rotate memutar grafik fungsi dalam x mengelilingi suatu sumbu.


* 
rotate=1: menggunakan sumbu x.

* 
rotate=2: menggunakan sumbu z.


\>plot3d("x^2+1",a=-1,b=1,rotate=true,grid=5):

\>plot3d("x^2+1",a=-1,b=1,rotate=2,grid=5):

\>plot3d("sqrt(25-x^2)",a=0,b=5,rotate=1):


\>plot3d("x\*sin(x)",a=0,b=6pi,rotate=2):


Berikut adalah grafik yang memuat tiga fungsi.


\>plot3d("x","x^2+y^2","y",r=2,zoom=3.5,frame=3):


# Grafik Kontur

Euler secara bawaan menambahkan garis kisi pada grafik. Sebagai alternatif, kita dapat menggunakan
garis kontur dengan satu warna atau spektrum warna. Euler juga dapat menampilkan ketinggian fungsi
melalui bayangan warna. Semua grafik 3D di Euler dapat menghasilkan anaglif merah/sian.


* 
&gt;hue: mengaktifkan bayangan warna alih-alih kisi kawat.

* 
&gt;contour: menggambar garis kontur otomatis pada grafik.

* 
level=... (atau levels): vektor nilai untuk garis kontur.


Pengaturan bawaan level="auto" menghitung sejumlah kontur secara otomatis. Seperti yang terlihat,
kontur tersebut sebenarnya berupa rentang nilai.


Gaya bawaan dapat diubah. Contoh grafik kontur berikut memakai kisi lebih rapat berukuran 100×100
titik, mengatur skala fungsi dan grafik, serta menggunakan sudut pandang berbeda.


\>plot3d("exp(-x^2-y^2)",r=2,n=100,level="thin", ...  
\>    \>contour,\>spectral,fscale=1,scale=1.1,angle=45°,height=20°):

\>plot3d("exp(x\*y)",angle=100°,\>contour,color=green):


Bayangan bawaan menggunakan warna abu-abu, tetapi tersedia juga rentang warna spektral.


* 
&gt;spectral: menggunakan skema spektral bawaan.

* 
color=...: menggunakan warna atau skema spektral khusus.


Pada grafik berikut, kita menggunakan skema spektral bawaan dan menambah jumlah titik agar permukaan
tampak sangat halus.


\>plot3d("x^2+y^2",\>spectral,\>contour,n=100):


Selain kontur otomatis, kita dapat menentukan sendiri nilai garis kontur. Hasilnya berupa garis
kontur tipis, bukan rentang tingkatan.


\>plot3d("x^2-y^2",0,5,0,5,level=-1:0.1:1,color=redgreen):


Dalam grafik berikut, digunakan dua pita tingkat yang cukup lebar, dari -0.1 hingga 1 dan dari 0.9
hingga 1. Data dimasukkan sebagai matriks yang kolomnya berisi batas tingkat.


Selain itu, kisi dengan 10 interval pada setiap arah ditampilkan di atas grafik.


\>plot3d("x^2+y^3",level=[-0.1,0.9;0,1], ...  
\>     \>spectral,angle=30°,grid=10,contourcolor=gray):


Pada contoh berikut, kita menggambar himpunan titik yang memenuhi:


Kita menggunakan satu garis tipis sebagai garis kontur.


\>plot3d("x^y-y^x",level=0,a=0,b=6,c=0,d=6,contourcolor=red,n=100):


Bidang kontur dapat ditampilkan di bawah grafik. Warna dan jaraknya terhadap grafik dapat ditentukan.


\>plot3d("x^2+y^4",\>cp,cpcolor=green,cpdelta=0.2):


Berikut beberapa gaya tambahan. Bingkai selalu dinonaktifkan, dan berbagai skema warna digunakan
untuk grafik serta kisi.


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


Tersedia beberapa skema spektral lain yang diberi nomor 1 sampai 9. Anda juga dapat menggunakan
color=value, dengan nilai value berupa:


* 
spectral: rentang warna dari biru sampai merah.

* 
white: rentang warna yang lebih pucat.

* 
yellowblue,purplegreen,blueyellow,greenred.

* 
blueyellow,greenpurple,yellowblue,redgreen.


\>figure(3,3); ...  
\>   for i=1:9;  ...  
\>     figure(i); plot3d("x^2+y^2",spectral=i,\>contour,\>cp,<frame,zoom=4);  ...  
\>   end; ...  
\>   figure(0):


Saat interaksi pengguna berlangsung, sumber cahaya dapat diubah dengan tombol l dan tombol panah.
Sumber cahaya juga dapat diatur melalui parameter.


* 
light: arah datangnya cahaya.

* 
amb: cahaya sekitar bernilai antara 0 dan 1.


Perhatikan bahwa program tidak membedakan sisi-sisi grafik dan tidak menghasilkan bayangan objek.
Untuk memperoleh bayangan, diperlukan Povray.


\>plot3d("-x^2-y^2", ...  
\>     hue=true,light=[0,1,1],amb=0,user=true, ...  
\>     title="Press l and cursor keys (return to exit)"):


Parameter color mengubah warna permukaan. Warna garis kontur juga dapat diubah.


\>plot3d("-x^2-y^2",color=rgb(0.2,0.2,0),hue=true,frame=false, ...  
\>     zoom=3,contourcolor=red,level=-2:0.1:1,dl=0.01):


Nilai color=0 menghasilkan efek pelangi khusus.


\>plot3d("x^2/(x^2+y^2+1)",color=0,hue=true,grid=10):


Permukaan juga dapat dibuat transparan.


\>plot3d("x^2+y^2",\>transparent,grid=10,wirecolor=red):


# Grafik Implisit

Grafik implisit juga dapat dibuat dalam tiga dimensi. Euler menghasilkan irisan melalui objek. Fitur
plot3d mencakup grafik implisit yang menunjukkan himpunan titik nol suatu fungsi tiga variabel, yaitu
penyelesaian dari:


Penyelesaiannya dapat divisualisasikan melalui irisan yang sejajar dengan bidang x-y, x-z, dan y-z.


* 
implicit=1: irisan sejajar bidang y-z.

* 
implicit=2: irisan sejajar bidang x-z.

* 
implicit=4: irisan sejajar bidang x-y.


Nilai-nilai tersebut dapat dijumlahkan untuk menggabungkan jenis irisan. Pada contoh ini kita
menggambar:


\>plot3d("x^2+y^3+z\*y-1",r=5,implicit=3):

\>c=1; d=1;

\>plot3d("((x^2+y^2-c^2)^2+(z^2-1)^2)\*((y^2+z^2-c^2)^2+(x^2-1)^2)\*((z^2+x^2-c^2)^2+(y^2-1)^2)-d",r=2,<frame,\>implicit,\>user): 


\>plot3d("x^2+y^2+4\*x\*z+z^3",\>implicit,r=2,zoom=2.5):


# Menggambar Data 3D

Seperti plot2d, plot3d juga menerima data. Untuk objek 3D, kita perlu menyediakan matriks nilai x, y,
dan z, atau tiga fungsi maupun ekspresi fx(x,y), fy(x,y), fz(x,y).


Karena x, y, dan z berupa matriks, diasumsikan bahwa (t,s) membentuk kisi persegi. Dengan demikian,
kita dapat menggambar hasil pemetaan persegi panjang ke ruang tiga dimensi.


Bahasa matriks Euler dapat digunakan untuk menghasilkan koordinat secara efisien.


Pada contoh berikut, digunakan vektor nilai t dan vektor kolom nilai s untuk memparameterkan
permukaan bola. Daerah tertentu, dalam hal ini daerah kutub, dapat diberi tanda pada gambar.


\>t=linspace(0,2pi,180); s=linspace(-pi/2,pi/2,90)'; ...  
\>   x=cos(s)\*cos(t); y=cos(s)\*sin(t); z=sin(s); ...  
\>   plot3d(x,y,z,\>hue, ...  
\>   color=blue,<frame,grid=[10,20], ...  
\>   values=s,contourcolor=red,level=[90°-24°;90°-22°], ...  
\>   scale=1.4,height=50°):


Berikut salah satu contoh grafik suatu fungsi.


\>t=-1:0.1:1; s=(-1:0.1:1)'; plot3d(t,s,t\*s,grid=10):


Namun, kita dapat membuat berbagai macam permukaan. Berikut permukaan yang sama yang dinyatakan
sebagai fungsi:


\>plot3d(t\*s,t,s,angle=180°,grid=10):


Dengan pengaturan lebih lanjut, beragam permukaan dapat dibuat.


Pada contoh berikut, kita menampilkan bola yang terdistorsi dengan efek bayangan. Koordinat bola yang
biasa digunakan adalah:


dengan:


Koordinat ini kemudian didistorsi menggunakan faktor:


\>t=linspace(0,2pi,320); s=linspace(-pi/2,pi/2,160)'; ...  
\>   d=1+0.2\*(cos(4\*t)+cos(8\*s)); ...  
\>   plot3d(cos(t)\*cos(s)\*d,sin(t)\*cos(s)\*d,sin(s)\*d,hue=1, ...  
\>     light=[1,0,1],frame=0,zoom=5):


Kumpulan titik juga dapat digambar. Untuk menampilkan data titik dalam ruang, diperlukan tiga vektor
koordinat titik.


Gaya gambarnya sama seperti pada plot2d dengan points=true;


\>n=500;  ...  
\>     plot3d(normal(1,n),normal(1,n),normal(1,n),points=true,style="."):


Kurva 3D juga dapat digambar. Dalam kasus ini, lebih mudah menghitung titik-titik kurva terlebih
dahulu. Untuk kurva pada bidang, digunakan rangkaian koordinat dan parameter wire=true.


\>t=linspace(0,8pi,500); ...  
\>   plot3d(sin(t),cos(t),t/10,\>wire,zoom=3):

\>t=linspace(0,4pi,1000); plot3d(cos(t),sin(t),t/2pi,\>wire, ...  
\>   linewidth=3,wirecolor=blue):

\>X=cumsum(normal(3,100)); ...  
\>    plot3d(X[1],X[2],X[3],\>anaglyph,\>wire):


EMT juga mendukung gambar anaglif. Untuk melihat efek tersebut, diperlukan kacamata merah/sian.


\> plot3d("x^2+y^3",\>anaglyph,\>contour,angle=30°):


Skema warna spektral sering dipakai pada grafik untuk memperjelas perbedaan ketinggian nilai fungsi.


\>plot3d("x^2\*y^3-y",\>spectral,\>contour,zoom=3.2):


Euler juga dapat menggambar permukaan parametrik ketika parameter menghasilkan nilai x, y, dan z dari
pemetaan kisi persegi panjang ke ruang tiga dimensi.


Dalam demonstrasi berikut, kita menetapkan parameter u dan v, lalu menghasilkan koordinat ruang dari
kedua parameter tersebut.


\>u=linspace(-1,1,10); v=linspace(0,2\*pi,50)'; ...  
\>   X=(3+u\*cos(v/2))\*cos(v); Y=(3+u\*cos(v/2))\*sin(v); Z=u\*sin(v/2); ...  
\>   plot3d(X,Y,Z,\>anaglyph,<frame,\>wire,scale=2.3):


Berikut contoh yang lebih rumit dan tampak mengesankan ketika dilihat dengan kacamata merah/sian.


\>u:=linspace(-pi,pi,160); v:=linspace(-pi,pi,400)';  ...  
\>   x:=(4\*(1+.25\*sin(3\*v))+cos(u))\*cos(2\*v); ...  
\>   y:=(4\*(1+.25\*sin(3\*v))+cos(u))\*sin(2\*v); ...  
\>    z=sin(u)+2\*cos(3\*v); ...  
\>   plot3d(x,y,z,frame=0,scale=1.5,hue=1,light=[1,0,-1],zoom=2.8,\>anaglyph):


# Grafik Statistik

Grafik batang juga dapat dibuat. Untuk itu, diperlukan:


* 
x: vektor baris dengan n+1 elemen.

* 
y: vektor kolom dengan n+1 elemen.

* 
z: matriks nilai berukuran n×n.


Matriks z boleh lebih besar, tetapi hanya n×n nilai yang digunakan.


Pada contoh, nilai-nilai dihitung terlebih dahulu, lalu x dan y disesuaikan agar vektornya berpusat
pada nilai yang dipakai.


\>x=-1:0.1:1; y=x'; z=x^2+y^2; ...  
\>   xa=(x|1.1)-0.05; ya=(y\_1.1)-0.05; ...  
\>   plot3d(xa,ya,z,bar=true):


Grafik suatu permukaan dapat dibagi menjadi dua bagian atau lebih.


\>x=-1:0.1:1; y=x'; z=x+y; d=zeros(size(x)); ...  
\>   plot3d(x,y,z,disconnect=2:2:20):


Jika Anda memuat atau menghasilkan matriks data M dari suatu berkas dan ingin menggambarnya dalam 3D,
Anda dapat menskalakan matriks ke rentang [-1,1] dengan scale(M), atau menggunakan &gt;zscale. Keduanya
dapat digabungkan dengan faktor skala individual tambahan.


\>i=1:20; j=i'; ...  
\>   plot3d(i\*j^2+100\*normal(20,20),\>zscale,scale=[1,1,1.5],angle=-40°,zoom=1.8):

\>Z=intrandom(5,100,6); v=zeros(5,6); ...  
\>   loop 1 to 5; v[#]=getmultiplicities(1:6,Z[#]); end; ...  
\>   columnsplot3d(v',scols=1:5,ccols=[1:5]):


# Permukaan Benda Putar

\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>   style="#",color=red,<outline, ...  
\>   level=[-2;0],n=100):

\>ekspresi &= (x^2+y^2-1)^3-x^2\*y^3; $ekspresi


Kita ingin memutar kurva berbentuk hati mengelilingi sumbu y. Berikut ekspresi yang mendefinisikan
bentuk hati:


Selanjutnya, kita tetapkan:


\>function fr(r,a) &= ekspresi with [x=r\*cos(a),y=r\*sin(a)] | trigreduce; $fr(r,a)


Dengan bentuk ini, kita dapat mendefinisikan fungsi numerik yang menyelesaikan r ketika a diketahui.
Fungsi tersebut digunakan untuk menggambar bentuk hati hasil putaran sebagai permukaan parametrik.


\>function map f(a) := bisect("fr",0,2;a); ...  
\>   t=linspace(-pi/2,pi/2,100); r=f(t);  ...  
\>   s=linspace(pi,2pi,100)'; ...  
\>   plot3d(r\*cos(t)\*sin(s),r\*cos(t)\*cos(s),r\*sin(t), ...  
\>   \>hue,<frame,color=red,zoom=4,amb=0,max=0.7,grid=12,height=50°):


Berikut merupakan grafik 3D dari gambar di atas yang diputar mengelilingi sumbu z. Kita
mendefinisikan fungsi yang menjelaskan objek tersebut.


\>function f(x,y,z) ...


    r=x^2+y^2;
    return (r+z^2-1)^3-r*z^3;
     endfunction
</pre>
\>plot3d("f(x,y,z)", ...  
\>   xmin=0,xmax=1.2,ymin=-1.2,ymax=1.2,zmin=-1.2,zmax=1.4, ...  
\>   implicit=1,angle=-30°,zoom=2.5,n=[10,100,60],\>anaglyph):


# Grafik 3D Khusus

Fungsi plot3d sangat berguna, tetapi tidak dapat memenuhi semua kebutuhan. Dengan rutin dasar lain,
kita dapat membuat grafik objek apa pun beserta bingkainya.


Walaupun Euler bukan program khusus pemodelan 3D, Euler dapat menggabungkan beberapa objek dasar.
Kita mencoba memvisualisasikan paraboloid dan bidang singgungnya.


\>function myplot ...


      y=-1:0.01:1; x=(-1:0.01:1)';
      plot3d(x,y,0.2*(x-0.1)/2,<scale,<frame,>hue, ..
        hues=0.5,>contour,color=orange);
      h=holding(1);
      plot3d(x,y,(x^2+y^2)/2,<scale,<frame,>contour,>hue);
      holding(h);
    endfunction
</pre>
Sekarang framedplot() menyediakan bingkai dan mengatur sudut pandang.


\>framedplot("myplot",[-1,1,-1,1,0,1],height=0,angle=-30°, ...  
\>     center=[0,0,-0.7],zoom=3):


Dengan cara serupa, kita dapat menggambar bidang kontur secara manual. Perhatikan bahwa plot3d()
secara bawaan mengatur jendela menjadi fullwindow(), dan plotcontourplane() mengasumsikan pengaturan
tersebut.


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


# Animasi

Euler dapat menghitung terlebih dahulu bingkai-bingkai yang akan dipakai untuk animasi.


Salah satu fungsi yang memanfaatkan teknik ini ialah rotate. Fungsi tersebut dapat mengubah sudut
pandang dan menggambar ulang grafik 3D. Untuk setiap gambar baru, fungsi memanggil addpage(). Setelah
itu, seluruh gambar dianimasikan.


Pelajari kode sumber rotate untuk mengetahui rinciannya.


\>function testplot () := plot3d("x^2+y^3"); ...  
\>   rotate("testplot"); testplot():


# Menggambar dengan Povray

Dengan bantuan berkas Euler povray.e, Euler dapat menghasilkan berkas Povray dengan tampilan yang
menarik.


Anda perlu memasang Povray (32-bit atau 64-bit) dari http://www.povray.org/, lalu memasukkan
subdirektori "bin" Povray ke PATH lingkungan sistem, atau mengatur variabel "defaultpovray" dengan
jalur lengkap ke "pvengine.exe".


Antarmuka Povray di Euler menghasilkan berkas Povray pada direktori pengguna dan memanggil Povray
untuk memprosesnya. Nama berkas bawaannya current.pov, dan direktorinya eulerhome(), biasanya
c:\Users\Username\Euler. Povray menghasilkan berkas PNG yang dapat dimuat Euler ke notebook. Gunakan
povclear() untuk membersihkan berkas-berkas tersebut.


Fungsi pov3d mirip dengan plot3d. Fungsi ini dapat menghasilkan grafik f(x,y) atau permukaan dari
koordinat X,Y,Z dalam matriks, termasuk garis kontur jika diperlukan. Fungsi ini menjalankan perender
sinar secara otomatis dan memuat hasilnya ke notebook Euler.


Selain pov3d(), ada banyak fungsi pembentuk objek Povray. Fungsi-fungsi tersebut mengembalikan string
yang berisi kode Povray untuk objek. Untuk menggunakannya, mulailah berkas Povray dengan povstart(),
lalu tulis objek ke berkas adegan menggunakan writeln(...), dan akhiri dengan povend(). Secara
bawaan, perender sinar akan berjalan dan gambar PNG disisipkan ke notebook Euler.


Fungsi objek memiliki parameter "look" berupa string berisi kode Povray untuk tekstur dan tampilan
akhir objek. Fungsi povlook() dapat menghasilkan string ini, dengan parameter warna, transparansi,
bayangan Phong, dan lainnya.


Perhatikan bahwa Povray menggunakan sistem koordinat yang berbeda. Antarmuka ini mengonversi semua
koordinat ke sistem Povray. Karena itu, kita tetap dapat menggunakan sistem koordinat Euler dengan
sumbu z mengarah vertikal ke atas serta sumbu x, y, z mengikuti aturan tangan kanan.


Anda perlu memuat berkas povray.


\>load povray;


Pastikan direktori bin Povray sudah tercantum dalam PATH. Jika belum, ubah variabel berikut agar
memuat jalur ke berkas yang dapat dijalankan dari Povray.


\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Sebagai contoh awal, kita menggambar fungsi sederhana. Perintah berikut menghasilkan berkas Povray di
direktori pengguna dan menjalankan penelusuran sinar pada berkas tersebut.


Saat perintah dijalankan, antarmuka grafis Povray seharusnya terbuka, memproses berkas, lalu menutup
secara otomatis. Demi keamanan, sistem mungkin meminta izin untuk menjalankan berkas executable. Anda
dapat menekan Cancel untuk menghentikan pertanyaan berikutnya. Anda mungkin juga perlu menekan OK
pada jendela Povray untuk mengonfirmasi dialog awal.


\>plot3d("x^2+y^2",zoom=2):

\>pov3d("x^2+y^2",zoom=3);


    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Kita dapat membuat fungsi menjadi transparan dan menambahkan tampilan akhir yang berbeda. Garis
kontur juga dapat ditambahkan pada grafik fungsi.


\>pov3d("x^2+y^3",axiscolor=red,angle=-45°,\>anaglyph, ...  
\>     look=povlook(cyan,0.2),level=-1:0.5:1,zoom=3.8);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Kadang-kadang skala otomatis suatu fungsi perlu dinonaktifkan agar skalanya dapat diatur secara manual.


Kita menggambar himpunan titik pada bidang kompleks, dengan hasil kali jarak ke titik 1 dan -1
bernilai 1.


\>pov3d("((x-1)^2+y^2)\*((x+1)^2+y^2)/40",r=2, ...  
\>     angle=-120°,level=1/40,dlevel=0.005,light=[-1,1,1],height=10°,n=50, ...  
\>     <fscale,zoom=3.8);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

# Menggambar dengan Koordinat

Selain menggunakan fungsi, kita dapat menggambar dengan koordinat. Seperti pada plot3d, diperlukan
tiga matriks untuk mendefinisikan objek.


Pada contoh ini, suatu fungsi diputar mengelilingi sumbu z.


\>function f(x) := x^3-x+1; ...  
\>   x=-1:0.01:1; t=linspace(0,2pi,50)'; ...  
\>   Z=x; X=cos(t)\*f(x); Y=sin(t)\*f(x); ...  
\>   pov3d(X,Y,Z,angle=40°,look=povlook(red,0.1),height=50°,axis=0,zoom=4,light=[10,5,15]);


    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Pada contoh berikut, kita menggambar gelombang teredam. Gelombang dibuat menggunakan bahasa matriks
Euler.


Kita juga menunjukkan cara menambahkan objek lain ke adegan pov3d. Untuk pembentukan objek, lihat
contoh-contoh berikut. Perhatikan bahwa plot3d menskalakan gambar agar sesuai dengan kubus satuan.


\>r=linspace(0,1,80); phi=linspace(0,2pi,80)'; ...  
\>   x=r\*cos(phi); y=r\*sin(phi); z=exp(-5\*r)\*cos(8\*pi\*r)/3;  ...  
\>   pov3d(x,y,z,zoom=6,axis=0,height=30°,add=povsphere([0.5,0,0.25],0.15,povlook(red)), ...  
\>     w=500,h=300);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Dengan metode bayangan tingkat lanjut dari Povray, jumlah titik yang sedikit pun dapat menghasilkan
permukaan yang sangat halus. Hanya pada batas dan daerah bayangan, pendekatan tersebut mungkin
terlihat.


Untuk itu, kita perlu menambahkan vektor normal pada setiap titik matriks.


\>Z &= x^2\*y^3


    
                                     2  3
                                    x  y
    

Persamaan permukaan dinyatakan sebagai [x,y,Z]. Kita menghitung dua turunan terhadap x dan y, lalu
mengambil hasil kali silangnya sebagai vektor normal.


\>dx &= diff([x,y,Z],x); dy &= diff([x,y,Z],y);


Vektor normal didefinisikan sebagai hasil kali silang kedua turunan tersebut, kemudian fungsi
koordinatnya didefinisikan.


\>N &= crossproduct(dx,dy); NX &= N[1]; NY &= N[2]; NZ &= N[3]; N,


    
                                   3       2  2
                           [- 2 x y , - 3 x  y , 1]
    

Kita hanya menggunakan 25 titik.


\>x=-1:0.5:1; y=x';

\>pov3d(x,y,Z(x,y),angle=10°, ...  
\>     xv=NX(x,y),yv=NY(x,y),zv=NZ(x,y),<shadow);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Contoh berikut adalah simpul trefoil yang dibuat oleh A. Busser di Povray. Versi yang lebih baik
tersedia pada contoh lain.


  <a href="Examples\Trefoil Knot.html">Trefoil Knot</a>  

Untuk memperoleh tampilan bagus tanpa terlalu banyak titik, kita menambahkan vektor normal. Kita
menggunakan Maxima untuk menghitung vektor normal. Pertama, didefinisikan tiga fungsi koordinat
sebagai ekspresi simbolik.


\>X &= ((4+sin(3\*y))+cos(x))\*cos(2\*y); ...  
\>   Y &= ((4+sin(3\*y))+cos(x))\*sin(2\*y); ...  
\>   Z &= sin(x)+2\*cos(3\*y);


Selanjutnya, dihitung dua vektor turunan terhadap x dan y.


\>dx &= diff([X,Y,Z],x); dy &= diff([X,Y,Z],y);


Sekarang dihitung vektor normal sebagai hasil kali silang kedua turunan.


\>dn &= crossproduct(dx,dy);


Selanjutnya, semua ekspresi dievaluasi secara numerik.


\>x:=linspace(-%pi,%pi,40); y:=linspace(-%pi,%pi,100)';


Vektor normal diperoleh dengan mengevaluasi ekspresi simbolik dn[i] untuk i=1,2,3. Sintaks yang
digunakan ialah &amp;"expression"(parameters). Ini merupakan alternatif metode pada contoh sebelumnya,
yaitu mendefinisikan dahulu ekspresi simbolik NX, NY, dan NZ.


\>pov3d(X(x,y),Y(x,y),Z(x,y),\>anaglyph,axis=0,zoom=5,w=450,h=350, ...  
\>     <shadow,look=povlook(blue), ...  
\>     xv=&"dn[1]"(x,y), yv=&"dn[2]"(x,y), zv=&"dn[3]"(x,y));


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Kita juga dapat membuat kisi dalam ruang 3D.


\>povstart(zoom=4); ...  
\>   x=-1:0.5:1; r=1-(x+1)^2/6; ...  
\>   t=(0°:30°:360°)'; y=r\*cos(t); z=r\*sin(t); ...  
\>   writeln(povgrid(x,y,z,d=0.02,dballs=0.05)); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Dengan povgrid(), kurva juga dapat dibuat.


\>povstart(center=[0,0,1],zoom=3.6); ...  
\>   t=linspace(0,2,1000); r=exp(-t); ...  
\>   x=cos(2\*pi\*10\*t)\*r; y=sin(2\*pi\*10\*t)\*r; z=t; ...  
\>   writeln(povgrid(x,y,z,povlook(red))); ...  
\>   writeAxis(0,2,axis=3); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

# Objek Povray

Sebelumnya, kita menggunakan pov3d untuk menggambar permukaan. Antarmuka Povray di Euler juga dapat
menghasilkan objek Povray. Objek ini disimpan sebagai string di Euler dan perlu ditulis ke berkas
Povray.


Kita memulai keluaran dengan povstart().


\>povstart(zoom=4);


Pertama, kita mendefinisikan tiga tabung, lalu menyimpannya sebagai string di Euler.


Fungsi seperti povx() hanya mengembalikan vektor [1,0,0], yang juga dapat langsung digunakan.


\>c1=povcylinder(-povx,povx,1,povlook(red)); ...  
\>   c2=povcylinder(-povy,povy,1,povlook(yellow)); ...  
\>   c3=povcylinder(-povz,povz,1,povlook(blue)); ...  
\>  
String tersebut memuat kode Povray yang pada tahap ini belum perlu kita pahami.


\>c2


    cylinder { &lt;0,0,-1&gt;, &lt;0,0,1&gt;, 1
     texture { pigment { color rgb &lt;0.941176,0.941176,0.392157&gt; }  } 
     finish { ambient 0.2 } 
     }

Seperti terlihat, kita menambahkan tekstur dengan tiga warna berbeda pada objek.


Hal itu dilakukan menggunakan povlook(), yang mengembalikan string berisi kode Povray yang sesuai.
Kita dapat memakai warna bawaan Euler atau menentukan sendiri warnanya. Kita juga dapat menambahkan
transparansi atau mengubah cahaya sekitar.


\>povlook(rgb(0.1,0.2,0.3),0.1,0.5)


     texture { pigment { color rgbf &lt;0.101961,0.2,0.301961,0.1&gt; }  } 
     finish { ambient 0.5 } 
    

Sekarang kita mendefinisikan objek irisan dan menuliskan hasilnya ke berkas.


\>writeln(povintersection([c1,c2,c3]));


Irisan tiga tabung sulit dibayangkan apabila belum pernah melihatnya.


\>povend;


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Fungsi-fungsi berikut membentuk fraktal secara rekursif.


Fungsi pertama menunjukkan cara Euler menangani objek Povray sederhana. Fungsi povbox() mengembalikan
string yang berisi koordinat kotak, tekstur, dan tampilan akhir.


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


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Operasi selisih memungkinkan kita mengurangi suatu objek dengan objek lain. Seperti operasi irisan,
operasi ini merupakan bagian dari objek CSG di Povray.


\>povstart(light=[5,-5,5],fade=10);


Pada demonstrasi ini, objek didefinisikan langsung dalam Povray, bukan sebagai string di Euler.
Definisi tersebut langsung ditulis ke berkas.


Koordinat kotak bernilai -1 berarti [-1,-1,-1].


\>povdefine("mycube",povbox(-1,1));


Objek ini dapat digunakan dalam povobject(), yang mengembalikan string seperti biasa.


\>c1=povobject("mycube",povlook(red));


Kita membuat kubus kedua, lalu memutar dan sedikit mengubah skalanya.


\>c2=povobject("mycube",povlook(yellow),translate=[1,1,1], ...  
\>     rotate=xrotate(10°)+yrotate(10°), scale=1.2);


Selanjutnya, kita mengambil selisih kedua objek.


\>writeln(povdifference(c1,c2));


Sekarang, tambahkan tiga sumbu.


\>writeAxis(-1.2,1.2,axis=1); ...  
\>   writeAxis(-1.2,1.2,axis=2); ...  
\>   writeAxis(-1.2,1.2,axis=4); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

# Fungsi Implisit

Povray dapat menggambar himpunan titik yang memenuhi f(x,y,z)=0, seperti parameter implicit pada
plot3d. Namun, hasil tampilannya lebih baik.


Sintaks fungsinya sedikit berbeda. Keluaran dari ekspresi Maxima atau Euler tidak dapat digunakan
secara langsung.


\>povstart(angle=70°,height=50°,zoom=4);

\>c=0.1; d=0.1; ...  
\>   writeln(povsurface("(pow(pow(x,2)+pow(y,2)-pow(c,2),2)+pow(pow(z,2)-1,2))\*(pow(pow(y,2)+pow(z,2)-pow(c,2),2)+pow(pow(x,2)-1,2))\*(pow(pow(z,2)+pow(x,2)-pow(c,2),2)+pow(pow(y,2)-1,2))-d",povlook(red))); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

\>povstart(angle=25°,height=10°); 

\>writeln(povsurface("pow(x,2)+pow(y,2)\*pow(z,2)-1",povlook(blue),povbox(-2,2,"")));

\>povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

\>povstart(angle=70°,height=50°,zoom=4);


Buat permukaan implisit. Perhatikan perbedaan sintaks pada ekspresi tersebut.


\>writeln(povsurface("pow(x,2)\*y-pow(y,3)-pow(z,2)",povlook(green))); ...  
\>   writeAxes(); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

# Objek Jaring (Mesh)

Contoh ini menunjukkan cara membuat objek jaring dan menggambarnya dengan informasi tambahan.


Kita ingin memaksimalkan xy dengan syarat x+y=1 dan memperlihatkan kondisi ketika garis-garis kontur
saling bersinggungan.


\>povstart(angle=-10°,center=[0.5,0.5,0.5],zoom=7);


Objek terlalu besar untuk disimpan dalam string seperti sebelumnya. Karena itu, kita
mendefinisikannya dalam berkas Povray dengan #declare. Fungsi povtriangle() melakukan hal tersebut
secara otomatis dan menerima vektor normal sebagaimana pov3d().


Perintah berikut mendefinisikan objek jaring dan langsung menuliskannya ke berkas.


\>x=0:0.02:1; y=x'; z=x\*y; vx=-y; vy=-x; vz=1;

\>mesh=povtriangles(x,y,z,"",vx,vy,vz);


Sekarang kita mendefinisikan dua cakram yang akan diiriskan dengan permukaan.


\>cl=povdisc([0.5,0.5,0],[1,1,0],2); ...  
\>   ll=povdisc([0,0,1/4],[0,0,1],2);


Tuliskan permukaan setelah dikurangi kedua cakram.


\>writeln(povdifference(mesh,povunion([cl,ll]),povlook(green)));


Tuliskan hasil kedua operasi irisan.


\>writeln(povintersection([mesh,cl],povlook(red))); ...  
\>   writeln(povintersection([mesh,ll],povlook(gray)));


Tuliskan sebuah titik pada nilai maksimum.


\>writeln(povpoint([1/2,1/2,1/4],povlook(gray),size=2\*defaultpointsize));


Tambahkan sumbu-sumbu, lalu selesaikan.


\>writeAxes(0,1,0,1,0,1,d=0.015); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

# Anaglif dalam Povray

Untuk menghasilkan anaglif bagi kacamata merah/sian, Povray harus dijalankan dua kali dari posisi
kamera yang berbeda. Proses ini menghasilkan dua berkas Povray dan dua berkas PNG yang dimuat melalui
fungsi loadanaglyph().


Tentu saja, kacamata merah/sian diperlukan agar contoh-contoh berikut dapat dilihat dengan benar.


Fungsi pov3d() memiliki opsi sederhana untuk menghasilkan gambar anaglif.


\>pov3d("-exp(-x^2-y^2)/2",r=2,height=45°,\>anaglyph, ...  
\>     center=[0,0,0.5],zoom=3.5);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Jika membuat adegan yang berisi objek, Anda perlu menempatkan proses pembuatan adegan dalam sebuah
fungsi, lalu menjalankannya dua kali dengan nilai parameter anaglyph yang berbeda.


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
Fungsi povanaglyph() menangani seluruh proses tersebut. Parameternya merupakan gabungan dari
parameter povstart() dan povend().


\>povanaglyph("myscene",zoom=4.5);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povanaglyph:
        povray(currentfile,w,h,aspect,exit); 

# Mendefinisikan Objek Sendiri

Antarmuka Povray dalam Euler menyediakan banyak objek, tetapi tidak terbatas pada objek tersebut.
Anda dapat membuat objek sendiri dengan menggabungkan objek lain maupun mendefinisikan objek yang
benar-benar baru.


Di sini, kita mendemonstrasikan torus. Perintah Povray untuk bentuk ini adalah "torus". Maka kita
mengembalikan string berisi perintah tersebut beserta parameternya. Perhatikan bahwa torus selalu
berpusat pada titik asal.


\>function povdonat (r1,r2,look="") ...


      return "torus {"+r1+","+r2+look+"}";
    endfunction
</pre>
Berikut adalah torus pertama kita.


\>t1=povdonat(0.8,0.2)


    torus {0.8,0.2}

Mari gunakan objek ini untuk membuat torus kedua dengan menggeser dan memutarnya.


\>t2=povobject(t1,rotate=xrotate(90°),translate=[0.8,0,0])


    object { torus {0.8,0.2}
     rotate 90 *x 
     translate &lt;0.8,0,0&gt;
     }

Sekarang kedua objek ditempatkan ke dalam satu adegan. Untuk tampilannya, kita menggunakan bayangan
Phong (Phong Shading).


\>povstart(center=[0.4,0,0],angle=0°,zoom=3.8,aspect=1.5); ...  
\>   writeln(povobject(t1,povlook(green,phong=1))); ...  
\>   writeln(povobject(t2,povlook(green,phong=1))); ...  
\>  
&gt;povend();


memanggil program Povray. Namun, jika terjadi kesalahan, pesan kesalahannya tidak ditampilkan. Oleh
karena itu, gunakan:


&gt;povend(&lt;exit);


jika ada proses yang tidak berjalan semestinya. Dengan cara ini, jendela Povray tetap terbuka.


\>povend(h=320,w=480);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Berikut contoh yang lebih kompleks. Kita menyelesaikan persoalan:


lalu menampilkan titik-titik yang memenuhi kendala dan nilai optimumnya pada grafik 3D.


\>A=[10,8,4;5,6,8;6,3,2;9,5,6];

\>b=[10,10,10,10]';

\>c=[1,1,1];


Pertama, periksa apakah contoh ini mempunyai penyelesaian.


\>x=simplex(A,b,c,\>max,\>check)'


    [0,  1,  0.5]

Ya, terdapat penyelesaian.


Selanjutnya, kita mendefinisikan dua objek. Objek pertama adalah bidang:


\>function oneplane (a,b,look="") ...


      return povplane(a,b,look)
    endfunction
</pre>
Kemudian, kita mendefinisikan irisan semua setengah ruang dan sebuah kubus.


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


Dan sebuah penanda kesalahan pada arah titik optimum.


\>writeln(povarrow(x,c\*0.5,povlook(red)));


Kita menambahkan teks pada layar. Teks juga merupakan objek 3D, sehingga perlu ditempatkan dan
diputar sesuai sudut pandang.


\>writeln(povtext("Linear Problem",[0,0.2,1.3],size=0.05,rotate=5°)); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

# Contoh Lainnya

Anda dapat menemukan contoh Povray lainnya di Euler pada berkas-berkas berikut.


  <a href="Examples/Dandelin Spheres.html">Examples/Dandelin Spheres</a>  

  <a href="Examples/Donat Math.html">Examples/Donat Math</a>  

  <a href="Examples/Trefoil Knot.html">Examples/Trefoil Knot</a>  

  <a href="Examples/Optimization by Affine Scaling.html">Examples/Optimization by Affine Scaling</a>  

============================================================


Catatan tambahan saya pada tugas 7 dan 8
============================================================


# TUGAS GRAFIK 3D PEKAN 7-8

Keterangan: Saya mengerjakan Tugas ini dengan susunan dan uraian
materi secara runtut berdasarkan perintah yang ada di besmart.


# MENGGAMBAR KURVA DAN GRAFIK TIGA DIMENSI (3D) DENGAN EMT

Nama          : Sri Wahyuni


NIM           : 25030630104


Program Studi : Matematika F


# 1. Menggambar Grafik Fungsi Dua Variabel dalam Bentuk Ekspresi

# 1.1 Uraian materi

Fungsi dua variabel adalah fungsi yang nilai keluarannya bergantung
pada dua variabel bebas, yaitu x dan y. Bentuk umumnya adalah


\[ z=f(x,y). \]


Grafik fungsi tersebut merupakan himpunan titik


\[ G=\{(x,y,z)\mid z=f(x,y)\} \]


di ruang tiga dimensi. Setiap pasangan (x,y) pada daerah definisi
menghasilkan satu nilai z. Bentuk permukaan bergantung pada rumus
fungsi: dapat berupa paraboloid, bidang, gelombang, atau bentuk
lainnya.


EMT menyediakan perintah `plot3d()` untuk menggambar permukaan. Rumus
fungsi dapat langsung ditulis sebagai ekspresi di dalam tanda kutip.


# 1.2 Contoh soal

Gambarkan permukaan fungsi


\[ z=2x^2+y^2 \]


pada daerah \(-2\leq x\leq2\) dan \(-2\leq y\leq2\).


# 1.3 Kode EMT

\>plot3d("2\*x^2+y^2",a=-2,b=2,c=-2,d=2,n=60,grid=10):


# 1.4 Penjelasan kode

* 
`plot3d(...)` memanggil fungsi penggambar permukaan 3D.

* 
`"2*x^2+y^2"` adalah ekspresi fungsi yang akan digambar.

* 
`a=-2,b=2` menetapkan batas bawah dan atas x.

* 
`c=-2,d=2` menetapkan batas bawah dan atas y.

* 
`n=60` mengatur jumlah pembagian untuk evaluasi permukaan.

* 
`grid=10` mengatur tampilan kisi pada grafik.


# 1.5 Interpretasi matematis grafik

Grafik berbentuk paraboloid elips yang terbuka ke atas. Karena kedua suku kuadrat bernilai tidak negatif, nilai minimum fungsi adalah 0 pada titik \((0,0)\). Dengan demikian, titik terendah permukaan adalah \((0,0,0)\). Koefisien 2 pada \(x^2\) menyebabkan permukaan naik lebih cepat pada arah x daripada arah y.


# 1.6 Kesimpulan

Perintah `plot3d()` dapat menggambar fungsi dua variabel secara langsung. Batas domain dan jumlah pembagian dapat diatur agar bentuk permukaan terlihat sesuai kebutuhan.


---

# 2. Menggambar Grafik Fungsi Dua Variabel yang Rumusnya Disimpan dalam Variabel Ekspresi

# 2.1 Uraian materi

Selain menuliskan rumus langsung pada `plot3d()`, EMT memungkinkan rumus disimpan terlebih dahulu ke dalam variabel ekspresi. Variabel ekspresi biasanya berupa teks (string) yang memuat rumus matematika. Cara ini berguna ketika rumus akan digunakan berulang kali atau dibandingkan dengan rumus lain.


Dalam EMT, operator `:=` dapat digunakan untuk menyimpan ekspresi sebagai string.


# 2.2 Contoh soal

Gambarkan fungsi


\[
z=e^{-\frac{x^2+y^2}{4}}
\]


pada daerah \(-3\leq x\leq3\) dan \(-3\leq y\leq3\).


# 2.3 Kode EMT

\>expr := "exp(-(x^2+y^2)/4)";

\>plot3d(expr,a=-3,b=3,c=-3,d=3,n=60,grid=10):


# 2.4 Penjelasan kode

* 
`expr` adalah nama variabel yang menyimpan rumus fungsi.

* 
`:=` merupakan operator penugasan dalam EMT.

* 
`"exp(...)"` menyatakan fungsi eksponensial \(e^{(\cdot)}\).

* 
`plot3d(expr,...)` menggambar ekspresi yang tersimpan di dalam variabel `expr`.

* 
`a,b,c,d` mengatur daerah yang ditampilkan.

* 
`n=60` membuat evaluasi permukaan lebih rapat.


# 2.5 Interpretasi matematis grafik

Grafik membentuk bukit yang simetris terhadap sumbu z. Nilai fungsi maksimum adalah 1 ketika \(x=0\) dan \(y=0\). Ketika jarak titik \((x,y)\) dari titik asal semakin besar, nilai eksponensial semakin kecil dan mendekati nol.


# 2.6 Kesimpulan

Menyimpan rumus dalam variabel ekspresi membuat kode lebih mudah dikelola. Jika rumus berubah, pengguna cukup mengganti isi variabel tanpa perlu mengubah struktur perintah `plot3d()`.


---

# 3. Menggambar Grafik Fungsi Dua Variabel yang Didefinisikan sebagai Fungsi Numerik

# 3.1 Uraian materi

Fungsi numerik adalah fungsi yang didefinisikan agar dapat menerima nilai masukan dan menghasilkan nilai numerik. Pada EMT, fungsi dapat dibuat menggunakan kata kunci `function` dan operator `:=`.


Setelah fungsi didefinisikan, nama fungsi dapat diberikan kepada `plot3d()` sebagai ekspresi. EMT akan mengevaluasi fungsi pada titik-titik kisi yang diperlukan untuk membentuk permukaan.


# 3.2 Contoh soal

Diberikan fungsi


\[
f(x,y)=x^2-xy+2y^2.
\]


Gambarkan grafik fungsi pada daerah \(-2\leq x,y\leq2\).


# 3.3 Kode EMT

\>function f(x,y) := x^2-x\*y+2\*y^2;

\>plot3d("f",a=-2,b=2,c=-2,d=2,n=60,grid=10):


# 3.4 Penjelasan kode

* 
`function f(x,y)` mendefinisikan fungsi bernama `f` dengan dua masukan, yaitu x dan y.

* 
`:=` menyatakan definisi fungsi numerik.

* 
`x^2-x*y+2*y^2` adalah rumus fungsi.

* 
`plot3d("f",...)` meminta EMT menggambar fungsi bernama `f`.

* 
`a,b,c,d` menetapkan batas domain grafik.


# 3.5 Interpretasi matematis grafik

Bentuk kuadrat \(x^2-xy+2y^2\) bernilai positif untuk setiap pasangan \((x,y)\) selain \((0,0)\). Oleh karena itu, permukaan membentuk paraboloid elips yang terbuka ke atas dan mempunyai titik minimum di \((0,0,0)\). Suku silang \(-xy\) membuat arah utama kelengkungan tidak tepat sejajar dengan kedua sumbu koordinat.


# 3.6 Kesimpulan

Definisi fungsi numerik membuat rumus dapat digunakan kembali. Cara ini bermanfaat ketika satu fungsi akan digambar dengan beberapa rentang atau pengaturan tampilan yang berbeda.


---

# 4. Menggambar Grafik Fungsi Dua Variabel yang Didefinisikan sebagai Fungsi Simbolik

# 4.1 Uraian materi

EMT terintegrasi dengan Maxima untuk melakukan perhitungan aljabar simbolik. Fungsi simbolik memungkinkan rumus diproses sebagai objek matematika, bukan hanya sebagai teks biasa. Operator `&amp;=` digunakan untuk mendefinisikan fungsi simbolik satu baris.


Fungsi simbolik dapat dimanfaatkan dalam manipulasi aljabar, seperti diferensiasi, penyederhanaan, dan evaluasi numerik. Setelah didefinisikan, fungsi simbolik dapat digunakan untuk membuat grafik 3D.


# 4.2 Contoh soal

Definisikan fungsi simbolik


\[
g(x,y)=x^2+xy+y^2
\]


kemudian gambarkan permukaannya pada daerah \([-2,2]\times[-2,2]\).


# 4.3 Kode EMT

\>function g(x,y) &= x^2+x\*y+y^2;

\>plot3d("g",a=-2,b=2,c=-2,d=2,n=60,grid=10):


# 4.4 Penjelasan kode

* 
`function g(x,y)` menyatakan fungsi bernama g dengan dua variabel.

* 
`&amp;=` mendefinisikan fungsi secara simbolik melalui Maxima.

* 
`x^2+x*y+y^2` merupakan ekspresi aljabar fungsi.

* 
`plot3d("g",...)` menggambar fungsi simbolik tersebut secara numerik pada domain yang ditentukan.


# 4.5 Interpretasi matematis grafik

Grafik berbentuk paraboloid elips yang terbuka ke atas. Bentuk kuadratnya dapat ditulis sebagai


\[
x^2+xy+y^2=
\left(x+\frac{y}{2}\right)^2+\frac{3}{4}y^2.
\]


Kedua suku di ruas kanan tidak negatif. Nilai minimum 0 dicapai hanya ketika \(x=0\) dan \(y=0\). Titik minimum permukaan adalah \((0,0,0)\).


# 4.6 Kesimpulan

Fungsi simbolik memadukan kemampuan aljabar Maxima dengan visualisasi numerik EMT. Cara ini tepat ketika grafik merupakan bagian dari kajian matematika simbolik.


---

# 5. Menggambar Data X, Y, dan Z pada Ruang Tiga Dimensi

# 5.1 Uraian materi

Grafik 3D tidak hanya dapat dibuat dari rumus fungsi. Grafik juga dapat dibentuk dari data koordinat. Setiap titik di ruang tiga dimensi ditentukan oleh tiga koordinat, yaitu \((x,y,z)\).


Untuk menggambar permukaan dari data teratur, EMT menggunakan tiga objek koordinat yang saling bersesuaian. Matriks X, Y, dan Z harus memiliki susunan yang cocok. Matriks Z menyimpan tinggi permukaan pada setiap pasangan koordinat X dan Y.


# 5.2 Contoh soal

Bentuk data permukaan untuk fungsi


\[
z=x^2+y^2
\]


dengan nilai x dan y dari -2 sampai 2.


# 5.3 Kode EMT

\>x=-2:0.1:2;

\>y=x';

\>z=x^2+y^2;

\>plot3d(x,y,z,\>hue,grid=10,frame=3):


# 5.4 Penjelasan kode

* 
`x=-2:0.1:2` membentuk vektor x dari -2 sampai 2 dengan kenaikan 0,1.

* 
`y=x'` membentuk vektor kolom y dari transpose vektor x.

* 
`z=x^2+y^2` membentuk matriks nilai fungsi pada pasangan koordinat.

* 
`plot3d(x,y,z,...)` menggambar permukaan berdasarkan koordinat data.

* 
`&gt;hue` mengaktifkan pewarnaan berdasarkan nilai permukaan.

* 
`grid=10` menampilkan kisi grafik.

* 
`frame=3` memilih jenis bingkai grafik.


# 5.5 Interpretasi matematis grafik

Data membentuk paraboloid yang sama seperti pada Subtopik 1. Perbedaannya adalah permukaan sekarang dibangun dari matriks koordinat, bukan dengan memberikan ekspresi fungsi secara langsung kepada `plot3d()`. Titik terendah berada di pusat kisi, yaitu \((0,0,0)\).


# 5.6 Kesimpulan

Data X, Y, dan Z dapat digunakan untuk menggambar permukaan hasil pengukuran, simulasi, atau perhitungan numerik. Kesesuaian ukuran dan susunan data merupakan syarat penting.


---

# 6. Membuat Grafik 3D Interaktif dan Animasi Grafik 3D

# 6.1 Uraian materi

Grafik interaktif memungkinkan pengguna mengubah sudut pandang tanpa mengubah rumus fungsi. Pada EMT, interaksi dapat diaktifkan menggunakan parameter `&gt;user`.


Selain interaksi langsung, EMT menyediakan fungsi `rotate()` untuk membuat rangkaian tampilan dengan sudut pandang yang berubah. Rangkaian tersebut dapat ditampilkan sebagai animasi.


# 6.2 Contoh soal

Gambarkan fungsi


\[
z=\exp(-x^2-y^2)
\]


secara interaktif sehingga permukaan dapat dilihat dari beberapa arah.


# 6.3 Kode EMT – Grafik interaktif

\>plot3d("exp(-x^2-y^2)",r=2,n=60,\>user,title="Grafik Interaktif 3D"):


# 6.4 Penjelasan kode dan tombol interaksi

* 
`r=2` menentukan rentang persegi simetris dari -2 sampai 2 pada arah x dan y.

* 
`n=60` mengatur kerapatan pembentukan permukaan.

* 
`&gt;user` mengaktifkan interaksi pengguna.

* 
`title` memberikan judul pada grafik.


Tombol interaksi yang tersedia menurut tutorial EMT:


* 
`left`, `right`, `up`, dan `down`: mengubah sudut pandang.

* 
`+` dan `-`: memperbesar atau memperkecil tampilan.

* 
`a`: menghasilkan tampilan anaglif.

* 
`l`: mengaktifkan atau menonaktifkan perubahan arah sumber cahaya.

* 
`space`: mengembalikan tampilan awal.

* 
`return`: mengakhiri interaksi.


# 6.5 Contoh animasi rotasi

\>function grafikrotasi () := plot3d("sin(x)\*cos(y)",r=3,n=40);

\>rotate("grafikrotasi");

\>grafikrotasi():


# 6.6 Penjelasan kode animasi

* 
`function grafikrotasi()` mendefinisikan prosedur untuk menggambar permukaan.

* 
`plot3d(...)` membuat grafik fungsi sinus dan kosinus.

* 
`rotate("grafikrotasi")` mengatur rangkaian perubahan sudut pandang untuk prosedur tersebut.

* 
`grafikrotasi()` menjalankan prosedur grafik.


# 6.7 Interpretasi matematis grafik

Fungsi eksponensial pada contoh pertama membentuk bukit dengan puncak di titik asal. Fitur interaktif hanya mengubah cara pengguna melihat permukaan, bukan mengubah nilai fungsi. Pada contoh animasi, permukaan bergelombang karena nilai sinus dan kosinus berubah secara periodik.


# 6.8 Kesimpulan

Fitur interaktif dan animasi membantu memahami bentuk permukaan dari berbagai arah. Keduanya merupakan fasilitas visualisasi, bukan perubahan terhadap definisi matematis fungsi.


---

# 7. Menggambar Fungsi Parametrik Tiga Dimensi

# 7.1 Uraian materi

Permukaan parametrik dinyatakan menggunakan dua parameter, misalnya u dan v. Koordinat ruangnya ditentukan oleh tiga persamaan:


\[
x=x(u,v),\qquad y=y(u,v),\qquad z=z(u,v).
\]


Berbeda dari fungsi eksplisit \(z=f(x,y)\), pada bentuk parametrik ketiga koordinat ditentukan secara bersamaan oleh parameter. Bentuk ini sangat berguna untuk menggambar bola, torus, silinder, dan permukaan geometri lainnya.


Dalam contoh EMT, variabel x dan y pada ekspresi parametrik berperan sebagai parameter u dan v.


# 7.2 Contoh soal

Gambarkan bola satuan dengan persamaan parametrik:


\[
\begin{aligned}
x(u,v)&amp;=\cos u\cos v,\\
y(u,v)&amp;=\sin u\cos v,\\
z(u,v)&amp;=\sin v,
\end{aligned}
\]


dengan \(0\leq u\leq2\pi\) dan \(-\pi/2\leq v\leq\pi/2\).


# 7.3 Kode EMT

\>plot3d("cos(x)\*cos(y)","sin(x)\*cos(y)", "sin(y)", a=0,b=2\*pi, c=-pi/2,d=pi/2,  n=60,\>hue,frame=3):

\>      

\>   

\>   

\>   


# 7.4 Penjelasan kode

* 
Ekspresi pertama menentukan koordinat X.

* 
Ekspresi kedua menentukan koordinat Y.

* 
Ekspresi ketiga menentukan koordinat Z.

* 
`a=0,b=2*pi` menentukan rentang parameter pertama.

* 
`c=-pi/2,d=pi/2` menentukan rentang parameter kedua.

* 
`n=60` mengatur kerapatan kisi parametrik.

* 
`&gt;hue` mengaktifkan pewarnaan permukaan.


# 7.5 Interpretasi matematis grafik

Permukaan yang terbentuk adalah bola satuan. Hal ini dapat diperiksa dengan menjumlahkan kuadrat ketiga koordinat:


\[
x^2+y^2+z^2
=\cos^2v(\cos^2u+\sin^2u)+\sin^2v
=1.
\]


Jadi, setiap titik pada permukaan memenuhi persamaan bola berjari-jari 1 dan berpusat di titik asal.


# 7.6 Kesimpulan

Persamaan parametrik memudahkan penggambaran permukaan yang sulit dinyatakan sebagai satu fungsi eksplisit \(z=f(x,y)\).


---

# 8. Menggambar Fungsi Implisit Tiga Dimensi

# 8.1 Uraian materi

Permukaan implisit dinyatakan dalam bentuk


\[
F(x,y,z)=0.
\]


Pada bentuk ini, z tidak harus diisolasi sebagai fungsi dari x dan y. Salah satu contoh paling umum adalah bola:


\[
x^2+y^2+z^2-R^2=0.
\]


EMT dapat menampilkan permukaan implisit melalui irisan-irisan yang sejajar dengan bidang koordinat. Parameter `implicit` menentukan arah irisan yang ditampilkan.


# 8.2 Contoh soal

Gambarkan bola berjari-jari 3 yang berpusat di titik asal:


\[
x^2+y^2+z^2=9.
\]


# 8.3 Kode EMT

\>plot3d("x^2+y^2+z^2-9",r=3.5,implicit=7,n=40,zoom=3):


# 8.4 Penjelasan kode

* 
`"x^2+y^2+z^2-9"` merupakan fungsi implisit \(F(x,y,z)\).

* 
`r=3.5` memberikan rentang simetris yang cukup untuk menampilkan bola.

* 
`implicit=7` menggabungkan tiga arah irisan, yaitu 1, 2, dan 4.

* 
`n=40` menentukan kerapatan perhitungan.

* 
`zoom=3` mengatur pembesaran tampilan.


Dalam EMT, `implicit=1` memilih irisan sejajar bidang yz, `implicit=2` sejajar bidang xz, dan `implicit=4` sejajar bidang xy. Nilai-nilai tersebut dapat dijumlahkan untuk menggabungkan arah irisan.


# 8.5 Interpretasi matematis grafik

Persamaan tersebut menyatakan semua titik yang berjarak 3 satuan dari titik asal. Oleh karena itu, permukaannya berbentuk bola dengan jari-jari 3. Irisan bola oleh bidang koordinat menghasilkan lingkaran-lingkaran yang membantu memperlihatkan bentuk permukaan.


# 8.6 Kesimpulan

Grafik implisit digunakan ketika hubungan x, y, dan z lebih alami ditulis sebagai satu persamaan \(F(x,y,z)=0\), tanpa harus menyelesaikannya terlebih dahulu untuk z.


---

# 9. Menggambar Titik pada Ruang Tiga Dimensi

# 9.1 Uraian materi

Titik pada ruang tiga dimensi ditentukan oleh tiga koordinat, yaitu


\[
P=(x,y,z).
\]


Koordinat x menyatakan posisi pada arah mendatar pertama, y pada arah mendatar kedua, dan z menyatakan ketinggian. Kumpulan titik dapat ditampilkan sebagai awan titik (point cloud).


Pada EMT, parameter `&gt;points` digunakan agar data ditampilkan sebagai titik-titik, bukan sebagai permukaan yang saling terhubung.


# 9.2 Contoh soal

Gambarkan empat titik berikut:


\[
A(1,2,3),\quad B(-1,2,1),\quad
C(2,-1,2),\quad D(0,0,0).
\]


# 9.3 Kode EMT

\>x=[1,-1,2,0];

\>y=[2,2,-1,0];

\>z=[3,1,2,0];

\>plot3d(x,y,z,\>points,style="o",zoom=3,\>user):


\>       


# 9.4 Penjelasan kode

* 
`x` menyimpan koordinat x keempat titik.

* 
`y` menyimpan koordinat y keempat titik.

* 
`z` menyimpan koordinat z keempat titik.

* 
Urutan elemen pada ketiga vektor harus bersesuaian.

* 
`&gt;points` menampilkan data sebagai titik-titik.

* 
`style="o"` memilih bentuk penanda lingkaran.

* 
`zoom=3` mengatur pembesaran.

* 
`&gt;user` memungkinkan tampilan diputar.


# 9.5 Interpretasi matematis grafik

Grafik menampilkan empat titik yang terpisah di ruang. Titik D berada tepat pada titik asal, sedangkan A, B, dan C berada pada posisi sesuai koordinat masing-masing. Tidak ada permukaan yang menghubungkan titik-titik tersebut.


# 9.6 Kesimpulan

Perintah `plot3d()` dengan `&gt;points` dapat digunakan untuk memvisualisasikan kumpulan koordinat 3D, misalnya hasil pengukuran atau data eksperimen.


---

# 10. Mengatur Tampilan, Warna, dan Sudut Pandang Grafik Permukaan 3D

# 10.1 Uraian materi

Visualisasi permukaan 3D dapat diperjelas dengan mengatur warna, bingkai, pusat pandang, jarak kamera, pembesaran, dan sudut pandang.


Beberapa parameter penting pada EMT adalah:


* 
`color`: menentukan warna permukaan.

* 
`angle`: mengatur sudut azimut kamera.

* 
`height`: mengatur elevasi atau ketinggian pandang.

* 
`zoom`: mengatur pembesaran.

* 
`distance`: mengatur jarak pandang.

* 
`center`: mengatur pusat yang menjadi sasaran pandang.

* 
`frame`: mengatur bingkai grafik.

* 
`scale`: mengatur skala tampilan permukaan.


Sudut `angle` dan `height` dinyatakan dalam radian, tetapi EMT juga menerima simbol derajat `°`.


# 10.2 Contoh soal

Gambarkan paraboloid


\[
z=x^2+y^2
\]


dengan warna biru dan sudut pandang tertentu.


# 10.3 Kode EMT

\>plot3d("x^2+y^2",r=2,n=70, color=blue,angle=35°,height=25°, zoom=3,frame=3):


# 10.4 Penjelasan kode

* 
`r=2` menentukan rentang x dan y dari -2 sampai 2.

* 
`n=70` mengatur kerapatan permukaan.

* 
`color=blue` memilih warna biru.

* 
`angle=35°` mengatur sudut azimut.

* 
`height=25°` mengatur elevasi kamera.

* 
`zoom=3` memperbesar tampilan.

* 
`frame=3` menampilkan bingkai dengan gaya yang dipilih EMT.


# 10.5 Interpretasi matematis grafik

Perubahan warna dan sudut pandang tidak mengubah persamaan \(z=x^2+y^2\). Permukaan tetap merupakan paraboloid dengan titik minimum di \((0,0,0)\). Pengaturan tampilan hanya membantu memperjelas bentuk dan kedalaman grafik.


# 10.6 Kesimpulan

Pengaturan tampilan sangat penting untuk menghasilkan visualisasi yang mudah dibaca. Namun, parameter visual harus dibedakan dari parameter matematis yang menentukan fungsi.


---

# 11. Menampilkan Garis Kontur dan Bidang Kontur Permukaan 3D

# 11.1 Uraian materi

Garis kontur adalah kurva pada bidang xy yang menghubungkan titik-titik dengan nilai fungsi yang sama. Untuk fungsi \(z=f(x,y)\), garis kontur pada tingkat k memenuhi


\[
f(x,y)=k.
\]


Bidang kontur pada EMT menampilkan proyeksi garis-garis tingkat tersebut pada sebuah bidang di bawah permukaan 3D. Fitur ini membantu menghubungkan bentuk permukaan dengan peta kontur dua dimensi.


# 11.2 Contoh soal

Gambarkan permukaan


\[
z=x^2+y^2
\]


dengan garis kontur dan bidang kontur.


# 11.3 Kode EMT – Garis kontur

\>plot3d("x^2+y^2",r=3,n=80, \>contour,\>spectral, angle=40°,height=25°):

\>       

\> 


# 11.4 Penjelasan kode garis kontur

* 
`&gt;contour` menampilkan garis kontur pada permukaan.

* 
`&gt;spectral` menggunakan pewarnaan spektral.

* 
`r=3` menentukan rentang daerah.

* 
`n=80` memperhalus pembentukan permukaan.

* 
`angle` dan `height` mengatur sudut pandang.


# 11.5 Kode EMT – Bidang kontur

\>plot3d("x^2+y^2",r=3,n=80,\>cp,cpcolor=green,cpdelta=0.2,angle=40°,height=25°):

\>       

\>    


# 11.6 Penjelasan kode bidang kontur

* 
`&gt;cp` mengaktifkan bidang kontur di bawah permukaan.

* 
`cpcolor=green` menentukan warna bidang kontur.

* 
`cpdelta=0.2` mengatur jarak relatif bidang kontur dari permukaan.

* 
Parameter lainnya mengatur rentang, kerapatan, dan sudut pandang.


# 11.7 Interpretasi matematis grafik

Persamaan kontur untuk \(z=x^2+y^2\) adalah


\[
x^2+y^2=k.
\]


Untuk \(k&gt;0\), persamaan tersebut membentuk lingkaran yang berpusat di titik asal dengan jari-jari \(\sqrt{k}\). Semakin besar nilai k, semakin jauh lingkaran kontur dari pusat. Hal ini sesuai dengan permukaan paraboloid yang semakin tinggi ketika menjauh dari titik asal.


# 11.8 Kesimpulan

Garis kontur dan bidang kontur membantu memperlihatkan perubahan nilai fungsi. Keduanya berguna untuk menghubungkan visualisasi 3D dengan konsep kurva level dalam kalkulus multivariabel.


---

# 12. Menggambar Grafik Tiga Dimensi dalam Modus Anaglif

# 12.1 Uraian materi

Anaglif merupakan teknik visualisasi stereoskopis yang menggabungkan dua tampilan dari sudut pandang sedikit berbeda. Gambar biasanya menggunakan pasangan warna merah dan sian. Jika diamati dengan kacamata anaglif yang sesuai, kedua gambar diterima secara terpisah oleh mata sehingga menimbulkan kesan kedalaman.


EMT menyediakan parameter `&gt;anaglyph` untuk menghasilkan tampilan anaglif pada grafik 3D.


# 12.2 Contoh soal

Gambarkan permukaan gelombang


\[
z=\sin(x^2+y^2)
\]


dalam modus anaglif.


# 12.3 Kode EMT

\>plot3d("sin(x^2+y^2)",r=3,n=70,\>anaglyph,\>contour,angle=30°):

\>    

\>      


# 12.4 Penjelasan kode

* 
`"sin(x^2+y^2)"` merupakan fungsi yang akan divisualisasikan.

* 
`r=3` menentukan rentang x dan y.

* 
`n=70` mengatur kerapatan permukaan.

* 
`&gt;anaglyph` mengaktifkan tampilan stereoskopis.

* 
`&gt;contour` menambahkan garis kontur.

* 
`angle=30°` mengatur sudut pandang.


# 12.5 Interpretasi matematis grafik

Fungsi \(\sin(x^2+y^2)\) menghasilkan gelombang yang simetris secara radial. Nilai fungsi berubah secara periodik ketika jarak dari titik asal bertambah. Mode anaglif tidak mengubah nilai fungsi, tetapi membantu pengamat merasakan kedalaman permukaan.


# 12.6 Kesimpulan

Modus anaglif merupakan pilihan visualisasi untuk memperjelas kesan ruang. Pengamatan efek stereoskopis memerlukan kacamata merah-sian yang sesuai.


---

# 13. Menggambar Diagram Batang Tiga Dimensi

# 13.1 Uraian materi

Diagram batang 3D menyajikan data dalam bentuk balok atau kolom. Posisi balok ditentukan oleh koordinat x dan y, sedangkan tinggi balok ditentukan oleh nilai z.


Pada EMT, parameter `&gt;bar` dapat digunakan pada data permukaan dengan kisi x-y teratur. Vektor batas interval x dan y harus sesuai dengan ukuran matriks tinggi z.


# 13.2 Contoh soal

Buat diagram batang 3D untuk data fungsi


\[
z=x^2+y^2
\]


pada pusat-pusat sel kisi dari -1,5 sampai 1,5.


# 13.3 Kode EMT

\>xb=-2:1:2;

\>yb=xb;


\>xc=-1.5:1:1.5;

\>yc=xc';


\>z=xc^2+yc^2;


\>plot3d(xb,yb,z,\>bar,grid=5,frame=3):


    Matrix 1x5 and 4x4 not compatible in size!
    Try "trace errors" to inspect local variables after errors.
    plot3d:
        n=size(xx,yy,zz)-1;

# 13.4 Penjelasan kode

* 
`xb` dan `yb` menyimpan batas-batas interval batang.

* 
`xc` menyimpan titik tengah interval pada arah x.

* 
`yc=xc'` membentuk vektor kolom titik tengah pada arah y.

* 
`z=xc^2+yc^2` membentuk matriks tinggi batang pada setiap sel kisi.

* 
`&gt;bar` mengaktifkan diagram batang 3D.

* 
`grid=5` mengatur kisi yang terlihat.

* 
`frame=3` menampilkan bingkai grafik.


**Catatan ukuran data:** Pada contoh ini, masing-masing vektor batas mempunyai lima nilai, sedangkan matriks tinggi memiliki empat baris dan empat kolom karena terdapat empat interval pada setiap arah.


# 13.5 Interpretasi matematis grafik

Tinggi setiap batang merupakan nilai \(x^2+y^2\) pada pusat sel yang bersesuaian. Batang di bagian tepi memiliki tinggi lebih besar daripada batang di sekitar pusat. Hal ini sesuai dengan sifat fungsi yang minimum di titik asal dan meningkat ketika jarak dari titik asal membesar.


# 13.6 Kesimpulan

Diagram batang 3D cocok untuk menyajikan data pada kisi teratur. Ukuran vektor batas interval dan matriks tinggi perlu disesuaikan agar setiap batang memiliki lokasi dan ukuran yang benar.


---

# 14. Menggambar Permukaan Benda Putar

# 14.1 Uraian materi

Permukaan benda putar terbentuk ketika suatu kurva diputar mengelilingi suatu sumbu. Dalam kalkulus, konsep ini berkaitan dengan geometri ruang dan perhitungan luas permukaan maupun volume benda putar.


EMT menyediakan parameter `rotate` pada `plot3d()` untuk memutar kurva yang dinyatakan sebagai fungsi satu variabel.


* 
`rotate=1` menggunakan sumbu x.

* 
`rotate=2` menggunakan sumbu z.


# 14.2 Contoh soal pertama

Gambarkan permukaan hasil rotasi kurva


\[
z=x^2+1,\qquad -1\leq x\leq1
\]


terhadap sumbu x.


# 14.3 Kode EMT pertama

\>plot3d("x^2+1",a=-1,b=1,rotate=1,grid=5,angle=35°,height=25°):


\>    


# 14.4 Penjelasan kode pertama

* 
`"x^2+1"` merupakan persamaan kurva yang akan diputar.

* 
`a=-1,b=1` menentukan interval x.

* 
`rotate=1` menentukan sumbu putar, yaitu sumbu x.

* 
`grid=5` menampilkan kisi pada permukaan.

* 
`angle` dan `height` mengatur sudut pandang.


# 14.5 Interpretasi matematis grafik pertama

Kurva \(z=x^2+1\) memiliki nilai minimum 1 pada x=0. Ketika kurva diputar mengelilingi sumbu x, terbentuk permukaan dengan jarak radial dari sumbu putar sebesar \(x^2+1\). Permukaan menyempit di sekitar x=0 dan melebar ke arah kedua ujung interval.


# 14.6 Contoh soal kedua

Gambarkan permukaan hasil rotasi kurva


\[
z=\sqrt{25-x^2},\qquad 0\leq x\leq5
\]


terhadap sumbu x.


# 14.7 Kode EMT kedua

\>plot3d("sqrt(25-x^2)",a=0,b=5,rotate=1,grid=5,angle=35°,height=25°):

\>       

\>   


# 14.8 Interpretasi matematis grafik kedua

Kurva memenuhi hubungan \(x^2+z^2=25\) pada bagian atas lingkaran di bidang xz. Ketika diputar mengelilingi sumbu x, kurva menghasilkan permukaan setengah bola berjari-jari 5. Karena interval x yang digunakan adalah 0 sampai 5, bagian yang ditampilkan merupakan setengah bola pada sisi x tidak negatif.


# 14.9 Kesimpulan

Perintah `rotate` dapat digunakan untuk memvisualisasikan permukaan benda putar. Pemilihan sumbu putar dan interval kurva menentukan bentuk bagian permukaan yang dihasilkan.


---

# 15. Menggambar Grafik 3D dengan Povray di EMT

# 15.1 Uraian materi

Povray adalah perangkat lunak perender (ray tracer) yang dapat menghasilkan gambar dengan pencahayaan, bayangan, dan tampilan visual yang lebih realistis. EMT menyediakan antarmuka untuk membuat berkas adegan Povray dan menjalankan perender tersebut.


Berbeda dari `plot3d()` standar yang menggunakan proyeksi grafis EMT, `pov3d()` mengirimkan deskripsi permukaan ke Povray untuk dirender. Fitur ini memerlukan Povray terpasang dan jalur programnya dikenali oleh EMT.


# 15.2 Persiapan perangkat lunak

Sebelum menjalankan contoh, pastikan Povray telah dipasang. EMT perlu mengetahui lokasi program `pvengine.exe`. Salah satu cara adalah menambahkan folder `bin` Povray ke PATH sistem. Cara lain adalah mengatur variabel `defaultpovray` dengan lokasi executable yang benar.


Contoh berikut hanya ilustrasi format lokasi. Ganti dengan lokasi instalasi yang benar pada komputer masing-masing:


\>defaultpovray := "C:\\\\Program Files\\\\POV-Ray\\\\bin\\\\pvengine.exe";


Jika lokasi instalasi berbeda, jangan menyalin alamat contoh secara mentah.


# 15.3 Contoh soal

Gambarkan permukaan fungsi


\[
z=\cos(x^2+y^2)
\]


menggunakan Povray pada daerah sekitar titik asal.


# 15.4 Kode EMT

\>load povray;

\>pov3d("cos(x^2+y^2)",r=3,n=60,zoom=3,angle=35°,height=25°);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

\>  


# 15.5 Penjelasan kode

* 
`load povray` memuat perintah dan fungsi antarmuka Povray ke EMT.

* 
`pov3d()` merupakan perintah untuk merender grafik 3D menggunakan Povray.

* 
`"cos(x^2+y^2)"` adalah ekspresi permukaan.

* 
`r=3` menentukan rentang persegi di sekitar titik asal.

* 
`n=60` mengatur resolusi permukaan.

* 
`zoom=3` mengatur pembesaran kamera.

* 
`angle=35°` dan `height=25°` mengatur sudut pandang.


# 15.6 Interpretasi matematis grafik

Permukaan \(\cos(x^2+y^2)\) memiliki nilai maksimum 1 di titik asal. Nilai fungsi berubah secara periodik ketika jarak radial bertambah. Hasil Povray menampilkan permukaan gelombang tersebut dengan efek pencahayaan dan perenderan yang berbeda dari grafik standar EMT.


# 15.7 Kesimpulan

Povray memperluas kemampuan visualisasi EMT untuk menghasilkan gambar 3D yang lebih realistis. Jika muncul pesan bahwa Povray tidak ditemukan, periksa instalasi dan pengaturan jalur executable. Pesan tersebut berkaitan dengan dependensi perangkat lunak, bukan selalu kesalahan rumus fungsi.


---

# 16. Contoh Soal Tambahan dari Kalkulus, Trigonometri, dan Geometri

Bagian ini merupakan pengayaan di luar 15 subtopik utama. Contoh-contoh berikut dapat digunakan untuk menunjukkan penerapan visualisasi 3D pada materi matematika.


# 16.1 Aplikasi kalkulus: paraboloid dengan titik minimum bergeser

**Soal**


Gambarkan fungsi


\[
f(x,y)=(x-2)^2+2(y+1)^2-4.
\]


Tentukan titik minimum berdasarkan bentuk fungsi.


**Penyelesaian matematis**


Karena kuadrat selalu tidak negatif, nilai minimum terjadi ketika


\[
x-2=0,\qquad y+1=0.
\]


Dengan demikian, titik minimum adalah \((2,-1)\), dan nilai minimumnya adalah -4. Titik terendah permukaan adalah \((2,-1,-4)\).


**Kode EMT**


\>plot3d("(x-2)^2+2\*(y+1)^2-4",a=-2,b=5,c=-4,d=2,n=80,\>contour,\>spectral, angle=35°,height=25°):

\>      

\>     

\>       


**Interpretasi grafik**


Permukaan berbentuk paraboloid elips yang terbuka ke atas. Berbeda dari paraboloid yang berpusat di titik asal, titik minimumnya bergeser ke \((2,-1)\).


# 16.2 Aplikasi trigonometri: gelombang dua arah

**Soal**


Gambarkan fungsi


\[
z=\sin x+\cos y
\]


pada daerah \(-2\pi\leq x,y\leq2\pi\).


**Kode EMT**


\>plot3d("sin(x)+cos(y)",a=-2\*pi,b=2\*pi,c=-2\*pi,d=2\*pi,n=80,\>contour,\>spectral):

\>      

\>       

\>     


**Interpretasi grafik**


Grafik merupakan gabungan gelombang sinus pada arah x dan kosinus pada arah y. Karena masing-masing fungsi sinus dan kosinus bernilai antara -1 dan 1, nilai z berada antara -2 dan 2.


# 16.3 Aplikasi geometri: kerucut

**Soal**


Gambarkan bagian atas kerucut


\[
z=\sqrt{x^2+y^2}
\]


pada daerah \(-2\leq x,y\leq2\).


**Kode EMT**


\>plot3d("sqrt(x^2+y^2)",a=-2,b=2,c=-2,d=2,n=70,grid=10,frame=3):

\>    

\>     


**Interpretasi grafik**


Permukaan berbentuk kerucut dengan puncak di titik asal. Ketinggian z sama dengan jarak titik \((x,y)\) dari titik asal. Semakin jauh posisi pada bidang xy, semakin tinggi permukaan.


# 16.4 Aplikasi geometri: elipsoid

**Soal**


Gambarkan bagian atas elipsoid


\[
\frac{x^2}{9}+\frac{y^2}{4}+z^2=1.
\]


**Penyelesaian matematis**


Untuk bagian atas, persamaan diselesaikan terhadap z:


\[
z=\sqrt{1-\frac{x^2}{9}-\frac{y^2}{4}}.
\]


Agar nilai di dalam akar tidak negatif, domainnya memenuhi


\[
\frac{x^2}{9}+\frac{y^2}{4}\leq1.
\]


**Kode EMT – Bagian atas**


\>plot3d("sqrt(1-x^2/9-y^2/4)",a=-3,b=3,c=-2,d=2,n=80,\>hue,frame=3):


    Illegal value NAN in : operator.
    ticks:
        res=(round(a/tick1,0):round(b/tick1,0))*tick1;
     %frametick:
        ti=ticks(h1,h2,n=2);
     %frameticks:
        %frametick(of[5],of[6],xl,yl,f[5],xl,yl,f[6],xz,yz,zz,zlabel, ...
    framedsolidhue:
        %frameticks(frame,sframe,xlabel,ylabel,zlabel,fr);
    f3dplotlight:
        =nc,=dl,=limits,=cp,=cpcolor,=cplevel,=cpdelta,=zlim);
    Try "trace errors" to inspect local variables after errors.
    plot3d:
        =nc,=cp,=cplevel,=cpcolor,=cpdelta,=zlim);

\>       

\>     


**Kode EMT – Bagian bawah**


\>plot3d("-sqrt(1-x^2/9-y^2/4)",a=-3,b=3,c=-2,d=2,n=80,\>hue,frame=3):


    Illegal value NAN in : operator.
    ticks:
        res=(round(a/tick1,0):round(b/tick1,0))*tick1;
     %frametick:
        ti=ticks(h1,h2,n=2);
     %frameticks:
        %frametick(of[5],of[6],xl,yl,f[5],xl,yl,f[6],xz,yz,zz,zlabel, ...
    framedsolidhue:
        %frameticks(frame,sframe,xlabel,ylabel,zlabel,fr);
    f3dplotlight:
        =nc,=dl,=limits,=cp,=cpcolor,=cplevel,=cpdelta,=zlim);
    Try "trace errors" to inspect local variables after errors.
    plot3d:
        =nc,=cp,=cplevel,=cpcolor,=cpdelta,=zlim);

\>       

\>  


**Interpretasi grafik**


Kedua grafik menunjukkan bagian atas dan bawah elipsoid. Jika digabungkan secara matematis, keduanya membentuk permukaan tertutup dengan panjang semi-sumbu 3 pada arah x, 2 pada arah y, dan 1 pada arah z.


---

# 17. Ringkasan Parameter Penting pada `plot3d()`

| Parameter | Kegunaan |
|---|---|
| `a,b` | Batas bawah dan atas variabel x |
| `c,d` | Batas bawah dan atas variabel y |
| `r` | Rentang simetris di sekitar titik asal |
| `n` | Jumlah pembagian untuk pembentukan grafik |
| `grid` | Pengaturan kisi permukaan |
| `angle` | Sudut azimut pandangan |
| `height` | Sudut elevasi pandangan |
| `zoom` | Pembesaran tampilan |
| `distance` | Jarak pandang kamera |
| `center` | Pusat pandang grafik |
| `color` | Warna permukaan |
| `&gt;hue` | Pewarnaan berdasarkan nilai/arsiran |
| `&gt;spectral` | Pewarnaan spektral |
| `&gt;contour` | Garis kontur pada permukaan |
| `&gt;cp` | Bidang kontur di bawah permukaan |
| `&gt;user` | Interaksi pengguna |
| `implicit` | Grafik persamaan implisit 3D |
| `&gt;points` | Menampilkan kumpulan titik |
| `&gt;bar` | Diagram batang 3D |
| `&gt;anaglyph` | Tampilan stereoskopis anaglif |
| `polar` atau `&gt;polar` | Mode grafik polar |
| `rotate` | Memutar kurva menjadi permukaan putar |
| `frame` | Pengaturan bingkai grafik |


---

# 18. Kesimpulan Umum

Berdasarkan seluruh materi, Euler Math Toolbox menyediakan berbagai fasilitas untuk menggambar dan mempelajari kurva maupun permukaan tiga dimensi. Grafik fungsi dua variabel dapat dibuat dari ekspresi langsung, variabel ekspresi, fungsi numerik, maupun fungsi simbolik. EMT juga dapat menggambar permukaan dari data koordinat, fungsi parametrik, dan persamaan implisit.


Selain membentuk grafik, EMT menyediakan pengaturan tampilan, pewarnaan, sudut pandang, garis kontur, bidang kontur, mode anaglif, diagram batang, animasi, dan permukaan benda putar. Integrasi dengan Povray memberikan pilihan perenderan yang lebih realistis apabila perangkat lunak pendukung telah terpasang.


Dengan mempelajari perintah-perintah tersebut, mahasiswa dapat menghubungkan konsep kalkulus multivariabel, geometri ruang, aljabar, dan trigonometri dengan representasi visual. Visualisasi 3D membantu memahami bentuk permukaan, titik ekstrem, simetri, kurva level, serta hubungan antara persamaan matematika dan objek geometris.


---

# 19. Daftar Pustaka dan Sumber Belajar

1. Grothmann, René. *Euler Math Toolbox – 3D Plots in Euler*. Dokumentasi dan tutorial resmi Euler Math Toolbox.
2. Grothmann, René. *Euler Math Toolbox – Reference: Plot Functions*. Dokumentasi resmi fungsi `plot3d()`.
3. Grothmann, René. *Povray with Euler*. Dokumentasi resmi antarmuka Povray pada EMT.
4. Stewart, James. *Calculus: Early Transcendentals*. Cengage Learning. Materi fungsi beberapa variabel, permukaan, dan koordinat ruang.
5. Catatan perkuliahan KB Pekan 7–8 dan notebook EMT yang diberikan dosen.


