# Tugas Pekan 5 dan 6 Aplikasi Komputer


NIM   : 25030630104


Kelas : Matematika F


# Menggambar Grafik 2D dengan EMT

Buku catatan ini menjelaskan cara menggambar berbagai kurva dan grafik
2D menggunakan perangkat lunak EMT. EMT menyediakan fungsi `plot2d()`
untuk menggambar berbagai kurva dan grafik dua dimensi (2D).


# Grafik Dasar

Terdapat fungsi-fungsi grafik yang sangat dasar. Ada koordinat layar,
yang rentangnya selalu antara 0 hingga 1024 pada setiap sumbu,
terlepas dari apakah layar berbentuk persegi atau tidak. Selain itu,
ada koordinat grafik, yang dapat diatur menggunakan fungsi setplot().
Pemetaan antara koordinat-koordinat tersebut bergantung pada jendela
grafik yang sedang aktif. Misalnya, fungsi shrinkwindow() default
menyisakan ruang untuk label sumbu dan judul grafik.


Dalam contoh ini, kita hanya menggambar beberapa garis acak dengan
berbagai warna. Untuk detail mengenai fungsi-fungsi ini, pelajari
fungsi-fungsi inti EMT.


\>clg; // bersihkan layar

\>window(0,0,1024,1024); // gunakan seluruh area jendela

\>setplot(0,1,0,1); // atur koordinat grafik

\>hold on; // mulai mode penimpaan

\>n=100; X=random(n,2); Y=random(n,2);  // buat titik-titik acak

\>colors=rgb(random(n),random(n),random(n)); // buat warna-warna acak

\>loop 1 to n; color(colors[#]); plot(X[#],Y[#]); end; // gambar titik-titik

\>hold off; // akhiri mode penimpaan

\>insimg; // sisipkan gambar ke buku catatan

\>reset;


Grafik perlu dipertahankan, karena perintah plot() akan menghapus
jendela plot.


Untuk menghapus semua yang telah kita buat, kita menggunakan reset().


Untuk menampilkan gambar hasil plot di layar notebook, perintah
plot2d() dapat diakhiri dengan tanda titik dua (:). Cara lain adalah
dengan mengakhiri perintah plot2d() menggunakan tanda titik koma (;),
kemudian menggunakan perintah insimg() untuk menampilkan gambar hasil
plot.


Sebagai contoh lain, kita menggambar plot sebagai inset di dalam plot
lain. Hal ini dilakukan dengan mendefinisikan jendela plot yang lebih
kecil. Perhatikan bahwa jendela ini tidak menyediakan ruang untuk
label sumbu di luar jendela plot. Kita harus menambahkan margin sesuai
kebutuhan. Perhatikan bahwa kita menyimpan dan memulihkan jendela
penuh, serta mempertahankan plot saat ini saat kita menggambar inset.


\>plot2d("x^3-x");

\>xw=200; yw=100; ww=300; hw=300;

\>ow=window();

\>window(xw,yw,xw+ww,yw+hw);

\>hold on;

\>barclear(xw-50,yw-10,ww+60,ww+60);

\>plot2d("x^4-x",grid=6):

\>hold off;

\>window(ow);


Pembuatan grafik dengan beberapa gambar dilakukan dengan cara yang
sama. Untuk itu, tersedia fungsi `figure()`.


## Aspek Grafik

Grafik default menggunakan jendela grafik berbentuk persegi. Anda
dapat mengubahnya dengan fungsi `aspect()`. Jangan lupa untuk
mengembalikan aspeknya ke pengaturan awal nanti. Anda juga dapat
mengubah pengaturan default ini melalui menu dengan opsi “Set Aspect”
ke rasio aspek tertentu atau ke ukuran jendela grafik saat ini.


Namun, Anda juga dapat mengubahnya hanya untuk satu plot. Untuk ini,
ukuran area plot saat ini diubah, dan jendela diatur sedemikian rupa
sehingga label memiliki ruang yang cukup.


\>aspect(2); // rasio panjang dan lebar 2:1

\>plot2d(["sin(x)","cos(x)"],0,2pi):

\>aspect();

\>reset;


Fungsi reset() mengembalikan pengaturan default plot, termasuk rasio
aspek.


# Plot 2D di Euler

EMT Math Toolbox memiliki fitur plot 2D, baik untuk data maupun
fungsi. EMT menggunakan fungsi plot2d. Fungsi ini dapat memplot fungsi
dan data.


Plot dapat dibuat di Maxima menggunakan Gnuplot atau di Python
menggunakan Math Plot Lib.


Euler dapat membuat grafik 2D dari


* 
ekspresi

* 
fungsi, variabel, atau kurva terparameter,

* 
vektor nilai x-y,

* 
awan titik di bidang,

* 
kurva implisit dengan tingkat atau daerah tingkat.

* 
Fungsi kompleks


Gaya grafik mencakup berbagai gaya untuk garis dan titik, grafik
batang, serta grafik berarsir.


# Membuat Grafik Ekspresi atau Variabel

Sebuah ekspresi tunggal dalam “x” (misalnya “4*x^2”) atau nama suatu
fungsi (misalnya “f”) akan menghasilkan grafik fungsi tersebut.


Berikut adalah contoh paling dasar, yang menggunakan rentang default
dan menetapkan rentang y yang sesuai agar grafik fungsi tersebut pas.


Catatan: Jika Anda mengakhiri baris perintah dengan tanda titik dua
“:”, grafik akan disisipkan ke dalam jendela teks. Jika tidak, tekan
TAB untuk melihat grafik jika jendela grafik tertutup.


\>plot2d("x^2"):

\>aspect(1.5); plot2d("x^3-x"):

\>a:=5.6; plot2d("exp(-a\*x^2)/a"); insimg(30); // menampilkan gambar hasil plot setinggi 25 baris


Dari contoh-contoh sebelumnya, Anda dapat melihat bahwa grafik asli
menggunakan sumbu X dengan rentang nilai dari -2 hingga 2. Untuk
mengubah rentang nilai X dan Y, Anda dapat menambahkan nilai batas X
(dan Y) setelah ekspresi penggambaran.


Rentang plot ditetapkan dengan parameter-parameter berikut


* 
a,b: rentang x (default -2,2)

* 
c,d: rentang y (default: skala dengan nilai-nilai)

* 
r: sebagai alternatif, jari-jari di sekitar pusat plot

* 
cx,cy: koordinat pusat plot (default 0,0)


\>plot2d("x^3-x",-1,2):

\>plot2d("sin(x)",-2\*pi,2\*pi): // plot sin(x) pada interval [-2pi, 2pi]

\>plot2d("cos(x)","sin(3\*x)",xmin=0,xmax=2pi):


Alternatif untuk tanda titik dua adalah perintah `insimg(lines)`, yang
menyisipkan grafik yang menempati sejumlah baris teks yang ditentukan.


Pada opsi-opsinya, grafik dapat diatur agar ditampilkan


* 
di jendela terpisah yang ukurannya dapat disesuaikan,

* 
di jendela notebook.


Gaya tampilan lainnya dapat dicapai dengan perintah grafik khusus.


Bagaimanapun, tekan tombol tab untuk melihat grafik jika grafik
tersebut tersembunyi.


Untuk membagi jendela menjadi beberapa plot, gunakan perintah
`figure()`. Dalam contoh ini, kita memplot x^1 hingga x^4 ke dalam 4
bagian jendela. Perintah `figure(0)` akan mengembalikan jendela ke
pengaturan default.


\>reset;

\>figure(2,2); ...  
\>   for n=1 to 4; figure(n); plot2d("x^"+n); end; ...  
\>   figure(0):


Dalam fungsi `plot2d()`, tersedia beberapa gaya alternatif dengan opsi
`grid=x`. Sebagai gambaran umum, kami menampilkan berbagai gaya kisi
dalam satu gambar (lihat di bawah untuk perintah `figure()`). Gaya
`grid=0` tidak disertakan. Gaya ini tidak menampilkan kisi maupun
bingkai.


\>figure(3,3); ...  
\>   for k=1:9; figure(k); plot2d("x^3-x",-2,1,grid=k); end; ...  
\>   figure(0):


Jika argumen yang diberikan kepada fungsi `plot2d()` berupa ekspresi
yang diikuti oleh empat bilangan, maka bilangan-bilangan tersebut
merupakan rentang x dan y untuk grafik tersebut.


Sebagai alternatif, a, b, c, dan d dapat ditentukan sebagai parameter
yang ditetapkan, misalnya `a=...`, dan seterusnya.


Pada contoh berikut, kita mengubah gaya kisi, menambahkan label, dan
menggunakan label vertikal untuk sumbu y.


\>aspect(1.5); plot2d("sin(x)",0,2pi,-1.2,1.2,grid=3,xl="x",yl="sin(x)"):

\>plot2d("sin(x)+cos(2\*x)",0,4pi):


Gambar yang dihasilkan dengan menyisipkan plot ke dalam jendela teks
disimpan di direktori yang sama dengan notebook, secara default di
dalam subdirektori bernama “images”. Gambar-gambar tersebut juga
digunakan oleh fitur ekspor HTML.


Anda dapat dengan mudah menandai gambar apa pun dan menyalinnya ke
clipboard dengan menekan Ctrl-C. Tentu saja, Anda juga dapat
mengekspor grafik saat ini menggunakan fungsi-fungsi di menu File.


Fungsi atau ekspresi dalam plot2d dievaluasi secara adaptif. Untuk
kecepatan yang lebih tinggi, nonaktifkan plot adaptif dengan &lt;adaptive
dan tentukan jumlah subinterval dengan n=... Hal ini seharusnya hanya
diperlukan dalam kasus yang jarang terjadi.


\>plot2d("sign(x)\*exp(-x^2)",-1,1,<adaptive,n=10000):

\>plot2d("x^x",r=1.2,cx=1,cy=1):


Perlu diperhatikan bahwa x^x tidak terdefinisi untuk x &lt;= 0. Fungsi
plot2d mendeteksi kesalahan ini, dan mulai membuat grafik segera
setelah fungsi tersebut terdefinisi. Hal ini berlaku untuk semua
fungsi yang mengembalikan nilai NAN di luar rentang definisinya.


\>plot2d("log(x)",-0.1,2):


Parameter `square=true` (atau `&gt;square`) secara otomatis memilih
rentang sumbu y sehingga jendela plot yang dihasilkan berbentuk
persegi. Perlu dicatat bahwa secara default, Euler menggunakan ruang
berbentuk persegi di dalam jendela plot.


\>plot2d("x^3-x",\>square):

\>plot2d(''integrate("sin(x)\*exp(-x^2)",0,x)'',0,2): // gambar integral


Jika Anda membutuhkan ruang yang lebih luas untuk label sumbu y,
panggil fungsi `shrinkwindow()` dengan parameter `smaller`, atau
tetapkan nilai positif untuk “smaller” dalam fungsi `plot2d()`.


\>plot2d("gamma(x)",1,10,yl="y-values",smaller=6,<vertical):


Ekspresi simbolik juga dapat digunakan, karena ekspresi tersebut
disimpan sebagai ekspresi string sederhana.


\>x=linspace(0,2pi,1000); plot2d(sin(5x),cos(7x)):

\>a:=5.6; expr &= exp(-a\*x^2)/a; // definisikan ekspresi

\>plot2d(expr,-2,2): // gambar grafik dari -2 hingga 2

\>plot2d(expr,r=1,thickness=2): // gambar pada area persegi di sekitar (0,0)

\>plot2d(&diff(expr,x),\>add,style="--",color=red): // tambahkan grafik lain

\>plot2d(&diff(expr,x,2),a=-2,b=2,c=-2,d=1): // gambar pada area persegi panjang

\>plot2d(&diff(expr,x),a=-2,b=2,\>square): // pertahankan area grafik berbentuk persegi

\>plot2d("x^2",0,1,steps=1,color=red,n=10):

\>plot2d("x^2",\>add,steps=2,color=blue,n=10):


# Fungsi dengan Satu Parameter

Fungsi penggambaran yang paling penting untuk grafik planar adalah
plot2d(). Fungsi ini diimplementasikan dalam bahasa Euler pada berkas
“plot.e”, yang dimuat pada awal program.


Berikut adalah beberapa contoh penggunaan fungsi. Seperti biasa dalam
EMT, pada fungsi yang digunakan untuk fungsi atau ekspresi lain, Anda
dapat memberikan parameter tambahan (selain x) yang bukan merupakan
variabel global kepada fungsi tersebut dengan menggunakan parameter
titik koma atau dengan kumpulan panggilan.


\>function f(x,a) := x^2/a+a\*x^2-x; // definisikan sebuah fungsi

\>a=0.3; plot2d("f",0,1;a): // gambar dengan a=0.3

\>plot2d("f",0,1;0.4): // gambar dengan a=0.4

\>plot2d({{"f",0.2}},0,1): // gambar dengan a=0.2

\>plot2d({{"f(x,b)",b=0.1}},0,1): // gambar dengan nilai 0.1

\>function f(x) := x^3-x; ...  
\>   plot2d("f",r=1):


Berikut ini adalah ringkasan fungsi-fungsi yang didukung


* 
ekspresi atau ekspresi simbolik dalam x

* 
fungsi atau fungsi simbolik berdasarkan namanya, seperti “f”

* 
fungsi simbolik hanya dengan nama f


Fungsi plot2d() juga mendukung fungsi simbolik. Untuk fungsi simbolik,
cukup menggunakan namanya saja.


\>function f(x) &= diff(x^x,x)


    
                                x
                               x  (log(x) + 1)
    

\>plot2d(f,0,2):


Tentu saja, untuk ekspresi atau ekspresi simbolik, nama variabelnya
saja sudah cukup untuk memplotnya.


\>expr &= sin(x)\*exp(-x)


    
                                  - x
                                 E    sin(x)
    

\>plot2d(expr,0,3pi):

\>function f(x) &= x^x;

\>plot2d(f,r=1,cx=1,cy=1,color=blue,thickness=2);

\>plot2d(&diff(f(x),x),\>add,color=red,style="-.-"):


Untuk gaya garis, tersedia berbagai pilihan.


Untuk gaya garis, tersedia berbagai pilihan.


* 
style="...". Pilih dari “-”, “--”, “-.”, “.”, “.-.”, “-.-”.

* 
color: Lihat di bawah untuk pilihan warna.

* 
thickness: Nilai defaultnya adalah 1.


Warna dapat dipilih dari salah satu warna default, atau sebagai nilai
RGB.


* 
0..15: indeks warna default.

* 
konstanta warna: putih, hitam, merah, hijau, biru, cyan, zaitun,
* abu-abu muda, abu-abu, abu-abu gelap, oranye, hijau muda, turquoise,
* biru muda, oranye muda, kuning

* 
rgb(merah,hijau,biru): parameternya adalah bilangan real dalam
* rentang [0,1].


\>plot2d("exp(-x^2)",r=2,color=red,thickness=3,style="--"):


Berikut ini adalah tampilan warna-warna bawaan EMT.


\>aspect(2); columnsplot(ones(1,16),lab=0:15,grid=0,color=0:15):


Tapi kamu bisa menggunakan warna apa saja.


\>columnsplot(ones(1,16),grid=0,color=rgb(0,0,linspace(0,1,15))):


# Menggambar Beberapa Kurva pada bidang koordinat yang sama

Penggambaran lebih dari satu fungsi (beberapa fungsi) dalam satu
jendela dapat dilakukan dengan berbagai cara. Salah satu caranya
adalah dengan menggunakan opsi &gt;add untuk beberapa panggilan fungsi
plot2d, kecuali panggilan pertama. Kami telah menggunakan fitur ini
dalam contoh-contoh di atas. Anda dapat menggunakan warna apa pun.


\>aspect(); plot2d("cos(x)",r=2,grid=6); plot2d("x",style=".",\>add):

\>aspect(1.5); plot2d("sin(x)",0,2pi); plot2d("cos(x)",color=blue,style="--",\>add):


Salah satu kegunaan &gt;add adalah untuk menambahkan titik pada kurva.


\>plot2d("sin(x)",0,pi); plot2d(2,sin(2),\>points,\>add):


Kami menambahkan titik potong dengan label (pada posisi “cl” untuk
tengah kiri), lalu menyisipkan hasilnya ke dalam notebook. Kami juga
menambahkan judul pada grafik tersebut.


\>plot2d(["cos(x)","x"],r=1.1,cx=0.5,cy=0.5, ...  
\>     color=[black,blue],style=["-","."], ...  
\>     grid=1);

\>x0=solve("cos(x)-x",1);  ...  
\>     plot2d(x0,x0,\>points,\>add,title="Intersection Demo");  ...  
\>     label("cos(x) = x",x0,x0,pos="cl",offset=20):


Dalam demo berikut, kami menggambar grafik fungsi sinc(x) = sin(x)/x
beserta deret Taylor ke-8 dan ke-16-nya. Kami menghitung deret ini
menggunakan Maxima melalui ekspresi simbolik.


Grafik ini dibuat dengan perintah multi-baris berikut yang berisi tiga
panggilan ke fungsi plot2d(). Panggilan kedua dan ketiga dilengkapi
dengan bendera &gt;add, sehingga grafik-grafik tersebut menggunakan
rentang nilai yang sama dengan grafik sebelumnya.


Kami menambahkan kotak label yang menjelaskan fungsi-fungsi tersebut.


\>$taylor(sin(x)/x,x,0,4)

\>plot2d("sinc(x)",0,4pi,color=green,thickness=2); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,8),\>add,color=blue,style="--"); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,16),\>add,color=red,style="-.-"); ...  
\>     labelbox(["sinc","T8","T16"],styles=["-","--","-.-"], ...  
\>       colors=[black,blue,red]):


Pada contoh berikut, kita menghitung polinomial Bernstein.


\>plot2d("(1-x)^10",0,1); // gambar fungsi pertama

\>for i=1 to 10; plot2d("bin(10,i)\*x^i\*(1-x)^(10-i)",\>add); end;

\>insimg;


Metode kedua adalah dengan menggunakan sepasang matriks nilai x dan
matriks nilai y yang berukuran sama.


Kita membuat matriks nilai yang berisi satu polinomial Bernstein di
setiap barisnya. Untuk itu, kita cukup menggunakan vektor kolom yang
berisi angka i. Silakan baca bagian pengantar tentang bahasa matriks
untuk mengetahui detail selengkapnya.


\>x=linspace(0,1,500);

\>n=10; k=(0:n)'; // n adalah vektor baris, k adalah vektor kolom

\>y=bin(n,k)\*x^k\*(1-x)^(n-k); // hasilnya, y berupa matriks

\>plot2d(x,y):


Perlu diperhatikan bahwa parameter warna dapat berupa vektor. Dalam
hal ini, setiap warna akan digunakan untuk setiap baris matriks.


\>x=linspace(0,1,200); y=x^(1:10)'; plot2d(x,y,color=1:10):


Metode lainnya adalah dengan menggunakan vektor ekspresi (string).
Anda kemudian dapat menggunakan array warna, array gaya, dan array
ketebalan yang memiliki panjang yang sama.


\>plot2d(["sin(x)","cos(x)"],0,2pi,color=4:5): 

\>plot2d(["sin(x)","cos(x)"],0,2pi): // gambar vektor ekspresi


Kita dapat memperoleh vektor semacam itu dari Maxima dengan
menggunakan fungsi makelist() dan mxm2str().


\>v &= makelist(binomial(10,i)\*x^i\*(1-x)^(10-i),i,0,10) // buat sebuah daftar


    
                   10            9              8  2             7  3
           [(1 - x)  , 10 (1 - x)  x, 45 (1 - x)  x , 120 (1 - x)  x , 
               6  4             5  5             4  6             3  7
    210 (1 - x)  x , 252 (1 - x)  x , 210 (1 - x)  x , 120 (1 - x)  x , 
              2  8              9   10
    45 (1 - x)  x , 10 (1 - x) x , x  ]
    

\>mxm2str(v) // dapatkan vektor string dari vektor simbolik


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

\>plot2d(mxm2str(v),0,1): // gambar fungsi-fungsi


Alternatif lainnya adalah menggunakan bahasa matriks Euler.


Jika suatu ekspresi menghasilkan matriks fungsi, dengan satu fungsi di
setiap baris, semua fungsi tersebut akan digambarkan dalam satu
grafik.


Untuk itu, gunakan vektor parameter dalam bentuk vektor kolom. Jika
ditambahkan array warna, array tersebut akan digunakan untuk setiap
baris grafik.


\>n=(1:10)'; plot2d("x^n",0,1,color=1:10):


Ekspresi dan fungsi satu baris dapat mengakses variabel global.


Jika Anda tidak dapat menggunakan variabel global, Anda perlu
menggunakan fungsi dengan parameter tambahan, dan meneruskan parameter
ini sebagai parameter titik koma.


Pastikan untuk menempatkan semua parameter yang ditetapkan di bagian
akhir perintah plot2d. Dalam contoh ini, kita meneruskan a=5 ke fungsi
f, yang kita plot dari -10 hingga 10.


\>function f(x,a) := 1/a\*exp(-x^2/a); ...  
\>   plot2d("f",-10,10;5,thickness=2,title="a=5"):


Sebagai alternatif, gunakan koleksi yang berisi nama fungsi dan semua
parameter tambahan. Daftar khusus ini disebut “call collections”, dan
itulah cara yang disarankan untuk meneruskan argumen ke suatu fungsi
yang sendiri diteruskan sebagai argumen ke fungsi lain.


Pada contoh berikut, kita menggunakan perulangan untuk menggambar
grafik beberapa fungsi (lihat tutorial tentang perulangan dalam
pemrograman).


\>plot2d({{"f",1}},-10,10); ...  
\>   for a=2:10; plot2d({{"f",a}},\>add); end:


Kita dapat memperoleh hasil yang sama dengan cara berikut ini
menggunakan notasi matriks EMT. Setiap baris matriks f(x,a) mewakili
satu fungsi. Selain itu, kita dapat menetapkan warna pada setiap baris
matriks tersebut. Klik dua kali fungsi getspectral() untuk melihat
penjelasannya.


\>x=-10:0.01:10; a=(1:10)'; plot2d(x,f(x,a),color=getspectral(a/10)):


## Label Teks

Dekorasi sederhana dapat berupa


* 
judul dengan title="..."

* 
label x dan y dengan xl="...", yl="..."

* 
label teks lain dengan label(“...”,x,y)


Perintah label akan menggambar label ke dalam plot saat ini pada
koordinat plot (x,y). Perintah ini dapat menerima argumen posisi.


\>plot2d("x^3-x",-1,2,title="y=x^3-x",yl="y",xl="x"):

\>expr := "log(x)/x"; ...  
\>     plot2d(expr,0.5,5,title="y="+expr,xl="x",yl="y"); ...  
\>     label("(1,0)",1,0); label("Max",E,expr(E),pos="lc"):


Ada pula fungsi labelbox() yang dapat menampilkan keterangan fungsi dan teks.
Fungsi ini menerima vektor string dan warna, dengan satu elemen untuk setiap fungsi.


\>function f(x) &= x^2\*exp(-x^2);  ...  
\>   plot2d(&f(x),a=-3,b=3,c=-1,d=1);  ...  
\>   plot2d(&diff(f(x),x),\>add,color=blue,style="--"); ...  
\>   labelbox(["function","derivative"],styles=["-","--"], ...  
\>      colors=[black,blue],w=0.4):


Secara default, kotak tersebut ditempatkan di pojok kanan atas, tetapi
perintah &gt;left akan menempatkannya di pojok kiri atas. Anda dapat
memindahkannya ke mana pun yang Anda inginkan. Posisi penempatan
adalah sudut kanan atas kotak, dan angka-angka tersebut merupakan
pecahan dari ukuran jendela grafik. Lebarnya disesuaikan secara
otomatis.


Untuk plot titik, kotak label juga dapat digunakan. Tambahkan
parameter &gt;points, atau vektor bendera, satu untuk setiap label.


Pada contoh berikut, hanya ada satu fungsi. Jadi, kita dapat
menggunakan string alih-alih vektor string. Kita mengatur warna teks
menjadi hitam untuk contoh ini.


\>n=10; plot2d(0:n,bin(n,0:n),\>addpoints); ...  
\>   labelbox("Binomials",styles="[]",\>points,x=0.1,y=0.1, ...  
\>   tcolor=black,\>left):


Gaya plot ini juga tersedia di fungsi statplot(). Sama seperti pada
fungsi plot2d(), warna dapat diatur untuk setiap baris pada plot.
Terdapat beberapa jenis plot khusus lainnya untuk keperluan statistik
(lihat tutorial tentang statistik).


\>statplot(1:10,random(2,10),color=[red,blue]):


Fitur serupa adalah fungsi textbox().


Secara default, lebarnya sama dengan lebar maksimum baris teks. Namun,
pengguna juga dapat mengaturnya sendiri.


\>function f(x) &= exp(-x)\*sin(2\*pi\*x); ...  
\>   plot2d("f(x)",0,2pi); ...  
\>   textbox(latex("\\text{Example of a damped oscillation}\\ f(x)=e^{-x}sin(2\\pi x)"),w=0.85):


Label teks, judul, kotak label, dan teks lainnya dapat berisi string
Unicode (lihat sintaks EMT untuk informasi lebih lanjut mengenai
string Unicode).


\>plot2d("x^3-x",title=u"x &rarr; x&sup3; - x"):


Label pada sumbu x dan y dapat ditempatkan secara vertikal, sama
seperti sumbu itu sendiri.


\>plot2d("sinc(x)",0,2pi,xl="x",yl=u"x &rarr; sinc(x)",\>vertical):


## LaTeX

Anda juga dapat menggambar rumus LaTeX jika sistem LaTeX telah
terpasang. Disarankan menggunakan MiKTeX. Jalur program “latex” dan “dvipng”
harus tercantum dalam PATH sistem, atau LaTeX perlu diatur melalui menu opsi.


Perhatikan bahwa pemrosesan LaTeX relatif lambat. Jika menggunakan LaTeX dalam grafik animasi,
panggil latex() sekali sebelum perulangan dan gunakan hasilnya, yaitu gambar dalam matriks RGB.


Pada grafik berikut, LaTeX digunakan untuk label sumbu
x dan y, sebuah label, kotak label, serta judul grafik.


\>plot2d("exp(-x)\*sin(x)/x",a=0,b=2pi,c=0,d=1,grid=6,color=blue, ...  
\>     title=latex("\\text{Function $\\Phi$}"), ...  
\>     xl=latex("\\phi"),yl=latex("\\Phi(\\phi)")); ...  
\>   textbox( ...  
\>     latex("\\Phi(\\phi) = e^{-\\phi} \\frac{\\sin(\\phi)}{\\phi}"),x=0.8,y=0.5); ...  
\>   label(latex("\\Phi",color=blue),1,0.4):


Sering kali kita memerlukan jarak yang tidak seragam dan label teks pada sumbu x.
Kita dapat menggunakan xaxis() dan yaxis(), seperti yang akan ditunjukkan nanti.


Cara termudah adalah membuat grafik kosong dengan bingkai menggunakan
grid=4, lalu menambahkan garis kisi memakai ygrid() dan xgrid(). Pada
contoh berikut, tiga string LaTeX dipakai sebagai label sumbu x melalui xtick().


\>plot2d("sinc(x)",0,2pi,grid=4,<ticks); ...  
\>   ygrid(-2:0.5:2,grid=6); ...  
\>   xgrid([0:2]\*pi,<ticks,grid=6);  ...  
\>   xtick([0,pi,2pi],["0","\\pi","2\\pi"],\>latex):


Tentu saja, fungsi juga dapat digunakan.


\>function map f(x) ...


    if x>0 then return x^4
    else return x^2
    endif
    endfunction
</pre>
Parameter “map” memungkinkan fungsi digunakan pada vektor. Parameter ini


sebenarnya tidak diperlukan untuk grafik tersebut. Namun, untuk menunjukkan


manfaat vektorisasi, kita menambahkan titik-titik penting pada x=-1, x=0, dan x=1.


Dalam grafik berikut, kita juga memasukkan beberapa kode


LaTeX untuk dua label dan sebuah kotak teks. LaTeX hanya dapat


digunakan jika sudah terpasang dan dikonfigurasi dengan benar.


\>plot2d("f",-1,1,xl="x",yl="f(x)",grid=6);  ...  
\>   plot2d([-1,0,1],f([-1,0,1]),\>points,\>add); ...  
\>   label(latex("x^3"),0.72,f(0.72)); ...  
\>   label(latex("x^2"),-0.52,f(-0.52),pos="ll"); ...  
\>   textbox( ...  
\>     latex("f(x)=\\begin{cases} x^3 & x\>0 \\\\ x^2 & x \\le 0\\end{cases}"), ...  
\>     x=0.7,y=0.2):


## Interaksi Pengguna

Saat menggambar fungsi atau ekspresi, parameter &gt;user memungkinkan pengguna memperbesar,
memperkecil, dan menggeser grafik melalui tombol panah atau tetikus. Pengguna dapat melakukan hal-hal berikut.


* 
memperbesar atau memperkecil tampilan dengan + atau -

* 
menggeser grafik dengan tombol panah

* 
memilih area grafik dengan tetikus

* 
mengembalikan tampilan dengan tombol spasi

* 
keluar dengan tombol Enter


Tombol spasi mengembalikan grafik ke area tampilan semula.


Saat menggambar data, opsi &gt;user hanya akan menunggu pengguna menekan tombol.


\>plot2d({{"x^3-a\*x",a=1}},\>user,title="Press any key!"):

\>plot2d("exp(x)\*sin(x)",user=true, ...  
\>     title="+/- or cursor keys (return to exit)"):


Contoh berikut menunjukkan cara interaksi pengguna yang lebih
lanjut (lihat tutorial pemrograman untuk penjelasan lengkap).


Fungsi bawaan mousedrag() menunggu peristiwa tetikus atau papan ketik, lalu melaporkan
penekanan tombol tetikus, gerakan tetikus, pelepasan tombol, dan penekanan tombol papan
ketik. Fungsi dragpoints() memanfaatkannya agar pengguna dapat menggeser setiap titik pada grafik.


Pertama, kita memerlukan fungsi untuk menggambar grafik. Sebagai contoh, kita
menginterpolasi lima titik menggunakan polinomial. Grafik harus dibuat pada area yang tetap.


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
Perhatikan parameter setelah titik koma dalam plot2d(), yaitu d dan xp,
yang diteruskan untuk mengevaluasi fungsi interp(). Tanpa cara ini, kita
perlu membuat fungsi plotinterp() yang mengakses nilainya sebagai variabel global.


Sekarang kita membuat beberapa nilai acak dan memungkinkan pengguna menggeser titik-titiknya.


\>t=-1:0.5:1; dragpoints("plotf",t,random(size(t))-0.5):


Ada juga fungsi yang menggambar fungsi lain berdasarkan sebuah vektor
parameter serta memungkinkan pengguna mengubah nilai parameter tersebut.


Pertama, kita memerlukan fungsi pembuat grafik.


\>function plotf([a,b]) := plot2d("exp(a\*x)\*cos(2pi\*b\*x)",0,2pi;a,b);


Selanjutnya, kita memerlukan nama parameter, nilai awal, dan
matriks rentang berukuran n×2, serta sebuah baris judul jika diinginkan.


Tersedia penggeser interaktif untuk mengatur nilai secara
langsung. Fasilitas ini disediakan oleh fungsi dragvalues().


\>dragvalues("plotf",["a","b"],[-1,2],[[-2,2];[1,10]], ...  
\>     heading="Drag these values:",hcolor=black):


Nilai yang digeser dapat dibatasi menjadi bilangan bulat. Sebagai contoh, kita
membuat fungsi grafik untuk menggambar polinomial Taylor derajat n dari fungsi kosinus.


\>function plotf(n) ...


    plot2d("cos(x)",0,2pi,>square,grid=6);
    plot2d(&"taylor(cos(x),x,0,@n)",color=blue,>add);
    textbox("Taylor polynomial of degree "+n,0.1,0.02,style="t",>left);
    endfunction
</pre>
Sekarang derajat n dapat berubah dari 0 hingga 20 dalam 20 langkah. Hasil dragvalues()
digunakan untuk menggambar grafik dengan derajat n tersebut, lalu menyisipkannya ke dalam buku catatan.


\>nd=dragvalues("plotf","degree",2,[0,20],20,y=0.8, ...  
\>      heading="Drag the value:"); ...  
\>   plotf(nd):


Berikut adalah contoh sederhana penggunaan fungsi ini. Pengguna dapat
menggambar di atas jendela grafik sehingga terbentuk jejak titik-titik.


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


## Gaya Grafik 2D

Secara default, EMT menghitung tanda skala sumbu secara otomatis dan
menambahkan label pada setiap tanda. Pengaturan ini dapat diubah dengan parameter
grid. Gaya bawaan untuk sumbu dan label juga dapat dimodifikasi. Label dan judul
dapat ditambahkan secara manual. Untuk mengembalikan gaya bawaan, gunakan reset().


\>aspect();

\>figure(3,4); ...  
\>    figure(1); plot2d("x^3-x",grid=0); ... // tanpa kisi, bingkai, atau sumbu

\> figure(2); plot2d("x^3-x",grid=1); ... // sumbu x dan y

\> figure(3); plot2d("x^3-x",grid=2); ... // tanda skala bawaan

\> figure(4); plot2d("x^3-x",grid=3); ... // sumbu x dan y dengan label di bagian dalam

\> figure(5); plot2d("x^3-x",grid=4); ... // tanpa tanda skala, hanya label

\> figure(6); plot2d("x^3-x",grid=5); ... // pengaturan bawaan tanpa margin

\> figure(7); plot2d("x^3-x",grid=6); ... // hanya sumbu

\> figure(8); plot2d("x^3-x",grid=7); ... // hanya sumbu, tanda skala pada sumbu

\> figure(9); plot2d("x^3-x",grid=8); ... // hanya sumbu, tanda skala lebih rapat pada sumbu

\> figure(10); plot2d("x^3-x",grid=9); ... // pengaturan bawaan, tanda skala kecil di bagian dalam

\> figure(11); plot2d("x^3-x",grid=10); ...// tanpa tanda skala, hanya sumbu

\> figure(0):


Parameter &lt;frame menonaktifkan bingkai, sedangkan
framecolor=blue mengubah warna bingkai menjadi biru.


Jika ingin menentukan tanda skala sendiri, gunakan style=0 dan tambahkan komponen lain setelahnya.


\>aspect(1.5); 

\>plot2d("x^3-x",grid=0); // gambar grafik

\>frame; xgrid([-1,0,1]); ygrid(0): // tambahkan bingkai dan kisi


Contoh berikut memperlihatkan penambahan judul grafik serta label sumbu.


\>plot2d("exp(x)",-1,1);

\>textcolor(black); // atur warna teks menjadi hitam

\>title(latex("y=e^x")); // judul di atas grafik

\>xlabel(latex("x")); // "x" untuk sumbu x

\>ylabel(latex("y"),\>vertical); // "y" vertikal untuk sumbu y

\>label(latex("(0,1)"),0,1,color=blue): // beri label pada sebuah titik


Sumbu dapat digambar secara terpisah melalui xaxis() dan yaxis().


\>plot2d("x^3-x",<grid,<frame);

\>xaxis(0,xx=-2:1,style="-\>"); yaxis(0,yy=-5:5,style="-\>"):


Teks pada grafik dapat ditampilkan menggunakan label(). Dalam contoh berikut, “lc”
berarti tengah bawah (lower center), yang menentukan posisi label terhadap koordinat grafik.


\>function f(x) &= x^3-x


    
                                     3
                                    x  - x
    

\>plot2d(f,-1,1,\>square);

\>x0=fmin(f,0,1); // hitung titik minimum

\>label("Rel. Min.",x0,f(x0),pos="lc"): // tambahkan label pada titik tersebut


Kotak teks juga tersedia.


\>plot2d(&f(x),-1,1,-2,2); // fungsi

\>plot2d(&diff(f(x),x),\>add,style="--",color=red); // turunan

\>labelbox(["f","f'"],["-","--"],[black,red]): // kotak label

\>plot2d(["exp(x)","1+x"],color=[black,blue],style=["-","-.-"]):

\>gridstyle("-\>",color=gray,textcolor=gray,framecolor=gray);  ...  
\>    plot2d("x^3-x",grid=1);   ...  
\>    settitle("y=x^3-x",color=black); ...  
\>    label("x",2,0,pos="bc",color=gray);  ...  
\>    label("y",0,6,pos="cl",color=gray); ...  
\>    reset():


Untuk pengaturan yang lebih terperinci, sumbu x dan y dapat dibuat secara manual.


Perintah fullwindow() memperluas jendela grafik karena ruang
untuk label di luar area grafik tidak lagi diperlukan. Gunakan
shrinkwindow() atau reset() untuk kembali ke pengaturan bawaan.


\>fullwindow; ...  
\>    gridstyle(color=darkgray,textcolor=darkgray); ...  
\>    plot2d(["2^x","1","2^(-x)"],a=-2,b=2,c=0,d=4,<grid,color=4:6,<frame); ...  
\>    xaxis(0,-2:1,style="-\>"); xaxis(0,2,"x",<axis); ...  
\>    yaxis(0,4,"y",style="-\>"); ...  
\>    yaxis(-2,1:4,\>left); ...  
\>    yaxis(2,2^(-2:2),style=".",<left); ...  
\>    labelbox(["2^x","1","2^-x"],colors=4:6,x=0.8,y=0.2); ...  
\>    reset:


Berikut adalah contoh lain yang menggunakan string
Unicode dan menempatkan sumbu di luar area grafik.


\>aspect(1.5); 

\>plot2d(["sin(x)","cos(x)"],0,2pi,color=[red,green],<grid,<frame); ...  
\>    xaxis(-1.1,(0:2)\*pi,xt=["0",u"&pi;",u"2&pi;"],style="-",\>ticks,\>zero);  ...  
\>    xgrid((0:0.5:2)\*pi,<ticks); ...  
\>    yaxis(-0.1\*pi,-1:0.2:1,style="-",\>zero,\>grid); ...  
\>    labelbox(["sin","cos"],colors=[red,green],x=0.5,y=0.2,\>left); ...  
\>    xlabel(u"&phi;"); ylabel(u"f(&phi;)"):


# Menggambar Data 2D

Jika x dan y merupakan vektor data, nilainya digunakan sebagai
koordinat x dan y sebuah kurva. Batas a, b, c, dan d atau jari-jari r
dapat ditentukan; jika tidak, jendela grafik disesuaikan otomatis dengan
data. Opsi &gt;square juga dapat dipakai untuk mempertahankan skala persegi.


Menggambar ekspresi merupakan bentuk singkat dari penggambaran data.
Untuk grafik data, diperlukan satu atau beberapa baris nilai x dan y.
Berdasarkan rentang serta nilai x, plot2d() menghitung data grafik,
secara default melalui evaluasi fungsi secara adaptif. Gunakan &gt;points untuk
menggambar titik saja dan &gt;addpoints untuk menampilkan garis sekaligus titik.


Namun, data juga dapat dimasukkan secara langsung.


* 
Gunakan vektor baris untuk x dan y jika hanya ada satu fungsi.

* 
Matriks x dan y digambarkan baris demi baris.


Berikut adalah contoh dengan satu baris data x dan y.


\>x=-10:0.1:10; y=exp(-x^2)\*x; plot2d(x,y):


Data juga dapat digambar sebagai titik menggunakan points=true. Seperti pada
poligon, titik-titik sudut digunakan, tetapi garis penghubung tidak digambar.


* 
style="...": Pilih salah satu dari "[]", "&lt;&gt;", "o",
* ".", "..", "+", "*", "[]#", "&lt;&gt;#", "o#", "..#", "#", "|".


Untuk menggambar kumpulan titik, gunakan &gt;points. Jika color berupa vektor


warna, setiap titik memperoleh warna berbeda. Untuk koordinat berbentuk
matriks dan warna berbentuk vektor kolom, warna diterapkan pada tiap baris matriks.


Parameter &gt;addpoints menambahkan titik pada ruas garis untuk grafik data.


\>xdata=[1,1.5,2.5,3,4]; ydata=[3,3.1,2.8,2.9,2.7]; // data

\>plot2d(xdata,ydata,a=0.5,b=4.5,c=2.5,d=3.5,style="."); // garis

\>plot2d(xdata,ydata,\>points,\>add,style="o"): // tambahkan titik-titik

\>p=polyfit(xdata,ydata,1); // dapatkan garis regresi

\>plot2d("polyval(p,x)",\>add,color=red): // tambahkan grafik garis


# Menggambar Daerah Yang Dibatasi Kurva

Grafik data pada dasarnya berbentuk poligon. Kita juga dapat menggambar kurva atau kurva berwarna isi.


* 
filled=true mengisi bagian dalam grafik.

* 
style="...": Pilih dari "#", "/", "\", "\/".

* 
fillcolor: Lihat pilihan warna yang tersedia di atas.


Warna isi ditentukan oleh argumen fillcolor. Opsi &lt;outline
mencegah penggambaran garis batas untuk semua gaya kecuali gaya bawaan.


\>t=linspace(0,2pi,1000); // parameter untuk kurva

\>x=sin(t)\*exp(t/pi); y=cos(t)\*exp(t/pi); // x(t) dan y(t)

\>figure(1,2); aspect(16/9)

\>figure(1); plot2d(x,y,r=10); // gambar kurva

\>figure(2); plot2d(x,y,r=10,\>filled,style="/",fillcolor=red); // isi area kurva

\>figure(0):


Pada contoh berikut, kita menggambar elips terisi dan dua segi enam
terisi dengan kurva tertutup berisi enam titik serta gaya isian yang berbeda.


\>x=linspace(0,2pi,1000); plot2d(sin(x),cos(x)\*0.5,r=1,\>filled,style="/"):

\>t=linspace(0,2pi,6); ...  
\>   plot2d(cos(t),sin(t),\>filled,style="/",fillcolor=red,r=1.2):

\>t=linspace(0,2pi,6); plot2d(cos(t),sin(t),\>filled,style="#"):


Contoh lainnya adalah segi tujuh, yang dibuat menggunakan tujuh titik pada lingkaran satuan.


\>t=linspace(0,2pi,7);  ...  
\>    plot2d(cos(t),sin(t),r=1,\>filled,style="/",fillcolor=red):


Himpunan berikut merepresentasikan nilai maksimum dari empat kondisi
linear yang kurang dari atau sama dengan 3, yaitu A[k].v&lt;=3 untuk
setiap baris A. Agar sudut-sudutnya tampak rapi, gunakan n yang cukup besar.


\>A=[2,1;1,2;-1,0;0,-1];

\>function f(x,y) := max([x,y].A');

\>plot2d("f",r=4,level=[0;3],color=green,n=111):


Keunggulan utama bahasa matriks adalah
kemampuannya menghasilkan tabel nilai fungsi secara mudah.


\>t=linspace(0,2pi,1000); x=cos(3\*t); y=sin(4\*t);




Sekarang kita mempunyai vektor nilai x dan y. plot2d() dapat


menggambarkan nilai-nilai tersebut sebagai kurva yang menghubungkan


titik-titik. Area grafik juga dapat diisi. Dalam kasus ini, hasil


isiannya terlihat baik berkat aturan lilitan (winding rule) yang digunakan.


\>plot2d(x,y,<grid,<frame,\>filled):


Vektor interval dapat digambarkan terhadap nilai x sebagai


daerah terisi di antara batas bawah dan batas atas interval.


Cara ini berguna untuk menampilkan


galat komputasi maupun galat statistik.


\>t=0:0.1:1; ...  
\>    plot2d(t,interval(t-random(size(t)),t+random(size(t))),style="|");  ...  
\>    plot2d(t,t,add=true):


Jika x merupakan vektor terurut dan y merupakan vektor
interval, plot2d() menggambar daerah berisi yang dibatasi
interval pada bidang. Gaya isiannya sama seperti gaya isian poligon.


\>t=-1:0.01:1; x=~t-0.01,t+0.01~; y=x^3-x;

\>plot2d(t,y):


Daerah nilai suatu fungsi juga dapat diisi. Untuk itu,


level harus berupa matriks berukuran 2×n. Baris pertama


memuat batas bawah, sedangkan baris kedua memuat batas atas.


\>expr := "2\*x^2+x\*y+3\*y^4+y"; // definisikan ekspresi f(x,y)

\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1




Kita juga dapat mengisi rentang nilai seperti berikut.


\>plot2d("(x^2+y^2)^2-x^2+y^2",r=1.2,level=[-1;0],style="/"):

\>plot2d("cos(x)","sin(x)^3",xmin=0,xmax=2pi,\>filled,style="/"):


# Grafik Fungsi Parametrik

Nilai x tidak harus terurut. Pasangan (x,y) cukup untuk mendeskripsikan
sebuah kurva. Jika x terurut, kurva tersebut merupakan grafik suatu fungsi.


Pada contoh berikut, kita menggambar spiral.


Untuk memperoleh grafik yang halus, kita memerlukan sangat banyak titik atau fungsi
adaptive() untuk mengevaluasi ekspresi (lihat dokumentasi adaptive() untuk penjelasan lebih lanjut).


\>t=linspace(0,1,1000); ...  
\>   plot2d(t\*cos(2\*pi\*t),t\*sin(2\*pi\*t),r=1):


Sebagai alternatif, kurva dapat dinyatakan dengan dua
ekspresi. Contoh berikut menggambar kurva yang sama seperti di atas.


\>plot2d("x\*cos(2\*pi\*x)","x\*sin(2\*pi\*x)",xmin=0,xmax=1,r=1):

\>t=linspace(0,1,1000); r=exp(-t); x=r\*cos(2pi\*t); y=r\*sin(2pi\*t);

\>plot2d(x,y,r=1):


Pada contoh selanjutnya, kita menggambar kurva berikut.


dengan


\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t); ...  
\>   plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5):


# Menggambar Grafik Bilangan Kompleks

Larik bilangan kompleks juga dapat digambar. Titik-titik pada kisinya
akan dihubungkan. Jika jumlah garis kisi (atau vektor berukuran 1×2)
ditentukan melalui argumen cgrid, hanya garis-garis tersebut yang ditampilkan.


Matriks bilangan kompleks akan otomatis digambar sebagai kisi pada bidang kompleks.


Pada contoh berikut, kita menggambar citra lingkaran satuan di bawah
fungsi eksponensial. Parameter cgrid menyembunyikan sebagian garis kisi.


\>aspect(); r=linspace(0,1,50); a=linspace(0,2pi,80)'; z=r\*exp(I\*a);...  
\>   plot2d(z,a=-1.25,b=1.25,c=-1.25,d=1.25,cgrid=10):

\>aspect(1.25); r=linspace(0,1,50); a=linspace(0,2pi,200)'; z=r\*exp(I\*a);

\>plot2d(exp(z),cgrid=[40,10]):

\>r=linspace(0,1,10); a=linspace(0,2pi,40)'; z=r\*exp(I\*a);

\>plot2d(exp(z),\>points,\>add):


Vektor bilangan kompleks secara otomatis digambarkan sebagai kurva
pada bidang kompleks menggunakan bagian real dan bagian imajinernya.


Pada contoh ini, kita menggambar lingkaran satuan dengan


\>t=linspace(0,2pi,1000); ...  
\>   plot2d(exp(I\*t)+exp(4\*I\*t),r=2):


# Grafik Statistik

Terdapat banyak fungsi yang dikhususkan untuk membuat grafik
statistik. Salah satu yang sering digunakan adalah grafik kolom.


Jumlah kumulatif nilai yang berdistribusi normal baku (rata-rata 0, simpangan baku 1) menghasilkan gerak acak.


\>plot2d(cumsum(randnormal(1,1000))):


Dengan dua baris data, gerak acak dapat ditampilkan dalam dua dimensi.


\>X=cumsum(randnormal(2,1000)); plot2d(X[1],X[2]):

\>columnsplot(cumsum(random(10)),style="/",color=blue):


Fungsi ini juga dapat menampilkan string sebagai label.


\>months=["Jan","Feb","Mar","Apr","May","Jun", ...  
\>     "Jul","Aug","Sep","Oct","Nov","Dec"];

\>values=[10,12,12,18,22,28,30,26,22,18,12,8];

\>columnsplot(values,lab=months,color=red,style="-");

\>title("Temperature"):

\>k=0:10;

\>plot2d(k,bin(10,k),\>bar):

\>plot2d(k,bin(10,k)); plot2d(k,bin(10,k),\>points,\>add):

\>plot2d(normal(1000),normal(1000),\>points,grid=6,style=".."):

\>plot2d(normal(1,1000),\>distribution,style="O"):

\>plot2d("qnormal",0,5;2.5,0.5,\>filled):


Untuk menggambar distribusi statistik
empiris, gunakan distribution=n pada plot2d().


\>w=randexponential(1,1000); // distribusi eksponensial

\>plot2d(w,\>distribution): // atau gunakan distribution=n dengan n interval


Sebagai alternatif, hitung distribusi dari data lalu gambar
hasilnya dengan &gt;bar dalam plot3d atau dengan grafik kolom.


\>w=normal(1000); // distribusi normal baku (0,1)

\>{x,y}=histo(w,10,v=[-6,-4,-2,-1,0,1,2,4,6]); // batas-batas interval v

\>plot2d(x,y,\>bar):


Fungsi statplot() menetapkan gaya grafik menggunakan string sederhana.


\>statplot(1:10,cumsum(random(10)),"b"):

\>n=10; i=0:n; ...  
\>   plot2d(i,bin(n,i)/2^n,a=0,b=10,c=0,d=0.3); ...  
\>   plot2d(i,bin(n,i)/2^n,points=true,style="ow",add=true,color=blue):


Selain itu, data dapat digambar sebagai batang. Dalam hal ini, x harus terurut dan jumlah
elemennya satu lebih banyak daripada y. Batang membentang dari x[i] sampai x[i+1] dengan tinggi
y[i]. Jika x berukuran sama dengan y, nilai x akan diperpanjang satu elemen menggunakan jarak terakhir.


Gaya isian dapat digunakan sebagaimana contoh sebelumnya.


\>n=10; k=bin(n,0:n); ...  
\>   plot2d(-0.5:n+0.5,k,bar=true,fillcolor=lightgray):


Data grafik batang (bar=1) dan histogram (histogram=1) dapat
diberikan langsung melalui xv dan yv, atau dihitung dari
distribusi empiris dalam xv menggunakan &gt;distribution (atau
distribution=n). Histogram nilai xv dihitung otomatis dengan
&gt;histogram. Jika &gt;even ditetapkan, nilai xv dihitung pada interval bilangan bulat.


\>plot2d(normal(10000),distribution=50):

\>k=0:10; m=bin(10,k); x=(0:11)-0.5; plot2d(x,m,\>bar):

\>columnsplot(m,k):

\>plot2d(random(600)\*6,histogram=6):


Untuk distribusi, parameter distribution=n secara otomatis
menghitung nilai dan menampilkan distribusi relatif dalam n subinterval.


\>plot2d(normal(1,1000),distribution=10,style="\\/"):


Dengan parameter even=true, interval bilangan bulat akan digunakan.


\>plot2d(intrandom(1,1000,10),distribution=10,even=true):


Perhatikan bahwa masih banyak grafik statistik lain
yang dapat dimanfaatkan. Lihat tutorial tentang statistik.


\>columnsplot(getmultiplicities(1:6,intrandom(1,6000,6))):

\>plot2d(normal(1,1000),\>distribution); ...  
\>     plot2d("qnormal(x)",color=red,thickness=2,\>add):


Ada pula berbagai grafik statistik khusus. Diagram kotak (boxplot) menampilkan
kuartil distribusi dan nilai pencilan. Berdasarkan definisi, pencilan dalam boxplot
adalah data yang terletak lebih dari 1,5 kali rentang 50% data tengah di luar kuartil.


\>M=normal(5,1000); boxplot(quartiles(M)):


# Fungsi Implisit

Grafik implisit menampilkan garis level yang memenuhi f(x,y)=level,
dengan level berupa satu nilai atau vektor nilai. Jika level="auto",
akan digambar nc garis level yang tersebar merata dari nilai minimum
sampai maksimum fungsi. Parameter &gt;hue dapat memberikan gradasi warna untuk
menunjukkan nilai fungsi. Pada grafik implisit, xv harus berupa fungsi atau
ekspresi dalam x dan y; sebagai alternatif, xv dapat berupa matriks nilai.


Euler dapat menandai garis level


dari fungsi apa pun.


Untuk menggambar himpunan f(x,y)=c bagi satu atau beberapa
konstanta c, gunakan plot2d() dalam mode grafik implisit.
Parameter level=c memungkinkan c berupa vektor nilai level. Skema
warna juga dapat ditambahkan di latar belakang untuk menunjukkan nilai
fungsi di setiap titik. Parameter n menentukan tingkat kehalusan grafik.


\>aspect(1.5); 

\>plot2d("x^2+y^2-x\*y-x",r=1.5,level=0,contourcolor=red):

\>expr := "2\*x^2+x\*y+3\*y^4+y"; // definisikan ekspresi f(x,y)

\>plot2d(expr,level=0): // penyelesaian f(x,y)=0

\>plot2d(expr,level=0:0.5:20,\>hue,contourcolor=white,n=200): // bagus

\>plot2d(expr,level=0:0.5:20,\>hue,\>spectral,n=200,grid=4): // lebih bagus


Metode ini juga berfungsi untuk grafik data.


Namun, rentang untuk label sumbu harus ditentukan.


\>x=-2:0.05:1; y=x'; z=expr(x,y);

\>plot2d(z,level=0,a=-1,b=2,c=-2,d=1,\>hue):

\>plot2d("x^3-y^2",\>contour,\>hue,\>spectral):

\>plot2d("x^3-y^2",level=0,contourwidth=3,\>add,contourcolor=red):

\>z=z+normal(size(z))\*0.2;

\>plot2d(z,level=0.5,a=-1,b=2,c=-2,d=1):

\>plot2d(expr,level=[0:0.2:5;0.05:0.2:5.05],color=lightgray):

\>plot2d("x^2+y^3+x\*y",level=1,r=4,n=100):

\>plot2d("x^2+2\*y^2-x\*y",level=0:0.1:10,n=100,contourcolor=white,\>hue):


Daerah berikut juga dapat diisi.


menggunakan rentang level.


Daerah nilai suatu fungsi dapat diisi dengan
menentukan level sebagai matriks 2×n. Baris pertama
berisi batas bawah dan baris kedua berisi batas atas.


\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


Grafik implisit juga dapat menampilkan rentang level. Dalam hal ini, level harus
berupa matriks 2×n yang berisi interval-interval level; baris pertama berisi batas
awal dan baris kedua berisi batas akhir tiap interval. Alternatifnya, gunakan vektor
baris sederhana untuk level dan parameter dl untuk memperluas nilainya menjadi interval.


\>plot2d("x^4+y^4",r=1.5,level=[0;1],color=blue,style="/"):

\>plot2d("x^2+y^3+x\*y",level=[0,2,4;1,3,5],style="/",r=2,n=100):

\>plot2d("x^2+y^3+x\*y",level=-10:20,r=2,style="-",dl=0.1,n=100):

\>plot2d("sin(x)\*cos(y)",r=pi,\>hue,\>levels,n=100):


Daerah berikut juga dapat ditandai.


Hal ini dilakukan dengan menambahkan level yang terdiri atas dua baris.


\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>     style="#",color=red,<outline, ...  
\>     level=[-2;0],n=100):


Kita dapat menentukan level tertentu. Sebagai contoh,
kita dapat menggambar penyelesaian persamaan seperti berikut.


\>plot2d("x^3-x\*y+x^2\*y^2",r=6,level=1,n=100):

\>function starplot1 (v, style="/", color=green, lab=none) ...  
\>  
<pre class="udf">      if !holding() then clg; endif;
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
Grafik ini tidak menggunakan kisi atau tanda skala sumbu. Selain itu, seluruh jendela digunakan untuk menggambar grafik.


Sebelum menguji grafik ini, kita memanggil reset untuk mengembalikan pengaturan bawaan
grafik. Langkah ini tidak diperlukan jika Anda yakin grafik akan berjalan dengan benar.


\>reset; starplot1(normal(1,10)+5,color=red,lab=1:10):


Terkadang kita ingin menggambar sesuatu yang hampir dapat dikerjakan plot2d(), tetapi tidak sepenuhnya.


Fungsi berikut membuat grafik impuls dengan skala logaritmik.
plot2d() mendukung grafik logaritmik, tetapi tidak untuk batang impuls.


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
Mari kita uji menggunakan nilai berdistribusi eksponensial.


\>aspect(1.5); x=1:10; y=-log(random(size(x)))\*200; ...  
\>   logimpulseplot1(x,y):


Mari animasikan sebuah kurva 2D melalui penggambaran
langsung. Perintah plot(x,y) menggambar kurva pada jendela
grafik, sedangkan setplot(a,b,c,d) menentukan batas jendela tersebut.


Fungsi wait(0) memaksa grafik segera ditampilkan pada jendela grafik. Tanpa
perintah ini, penggambaran ulang hanya dilakukan pada selang waktu tertentu.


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
Tekan tombol apa saja untuk menghentikan animasi.


\>animliss(2,3); // lihat hasilnya, jika sudah puas, tekan ENTER


# Grafik Logaritmik

EMT menggunakan parameter "logplot" untuk mengatur skala logaritmik.


Grafik dapat menggunakan skala logaritmik pada sumbu y dengan logplot=1,
pada kedua sumbu x dan y dengan logplot=2, atau pada sumbu x dengan logplot=3.


* 
logplot=1: sumbu y logaritmik

* 
logplot=2: sumbu x dan y logaritmik

* 
logplot=3: sumbu x logaritmik


\>plot2d("exp(x^3-x)\*x^2",1,5,logplot=1):

\>plot2d("exp(x+sin(x))",0,100,logplot=1):

\>plot2d("exp(x+sin(x))",10,100,logplot=2):

\>plot2d("gamma(x)",1,10,logplot=1):

\>plot2d("log(x\*(2+sin(x/100)))",10,1000,logplot=3):


Pengaturan ini juga berlaku pada grafik data.


\>x=10^(1:20); y=x^2-x;

\>plot2d(x,y,logplot=2):


# Contoh soal yang telah saya tambahkan

Saya menambahkan contoh soal berdasarkan referensi dari buku Algebra
and Trigonometry, Fourth Edition karya James Stewart, Lothar Redlin,
dan Saleem Watson serta Euler Math Toolbox: An Introduction karya René
Grothmann.


# Aljabar - Grafik Fungsi Linear 

SOAL 1:


f(x)=2x+3


Gambarkan grafik fungsi linear pada interval -5 &lt;= x &lt;= 5.


Tentukan titik potong dengan sumbu X dan sumbu Y.


Mendefinisikan fungsi


\>function linear1(x) := 2\*x+3


Menentukan gradien


\>m := 2


    2

\>m


    2

Menentukan titik potong sumbu X


\>x0 := -3/2


    -1.5

Menentukan titik potong sumbu Y


\>y0 := linear1(0)


    3

 Menghitung beberapa nilai fungsi  

\>linear1(-5)


    -7

\>linear1(0)


    3

\>linear1(5)


    13

 Menggambar grafik  

\>plot2d("linear1(x)",-5,5,xl="x",yl="y"):


# Aljabar – Grafik fungsi kuadrat (parabola)

SOAL 2:


f(x)=x^2-4x+3


Gambarkan grafik parabola.


Tentukan titik puncak dan titik potong sumbu koordinat.


Mendefinisikan fungsi


\>function kuadrat2(x) := x^2-4\*x+3


Menentukan koefisien


\>a := 1


    1

\>b := -4 


    -4

\> c := 3


    3

Menentukan titik puncak


\>xp := -b/(2\*a)


    2

\>yp := kuadrat2(xp) 


    -1

\>xp


    2

\>yp


    -1

Menentukan diskriminan


\>D := b^2-4\*a\*c


    4

Menentukan akar-akar persamaan


\>x1 := (-b-sqrt(D))/(2\*a)


    1

\>x2 := (-b+sqrt(D))/(2\*a)


    3

\>x1


    1

\>x1


    1

Menentukan titik potong sumbu Y


\>kuadrat2(0)


    3

Menghitung beberapa nilai fungsi


\>kuadrat2(-2)


    15

\>kuadrat2(0)


    3

\>kuadrat2(2)


    -1

\>kuadrat2(4)


    3

\>kuadrat2(6)


    15

 Menggambar grafik  

\>plot2d("kuadrat2(x)",-2,6,xl="x",yl="y"):


# Aljabar – Grafik fungsi rasional

SOAL 3:


f(x)=\frac{1}{x}


Gambarkan grafik fungsi rasional.


Identifikasi asimtot vertikal dan horizontal.


Mendefinisikan fungsi 


\>function rasional3(x) := 1/x


    

 Menghitung nilai fungsi  

\>y1 := 1/(-5)


    -0.2

\>y2 := 1/(-2)


    -0.5

\>y3 := 1/(-1)


    -1

\>y4 := 1/1


    1

\>y5 := 1/2


    0.5

\>y6 := 1/5


    0.2

Menampilkan hasil perhitungan


\>[y1,y2,y3,y4,y5,y6]


    [-0.2,  -0.5,  -1,  1,  0.5,  0.2]

Menentukan domain


x tidak sama dengan 0


Menentukan asimtot tegak


 x = 0


Menentukan asimtot mendatar


y = 0


Menggambar cabang kiri


\>plot2d("1/x",-5,-0.1):


Menggambar cabang kanan


\>plot2d("1/x",0.1,5,\>add):


# Trigonometri – Grafik fungsi sinus dan cosinus

SOAL 4:


f(x)=\sin x


g(x)=\cos x


Gambarkan kedua grafik pada interval 0 &lt;= x &lt;= 2*pi.


Tentukan amplitudo dan periode.


Mendefinisikan fungsi sinus


\>function sinus4(x) := sin(x)


Mendefinisikan fungsi cosinus


\>function cosinus4(x) := cos(x)


    

Menentukan amplitudo


\>A := 1


    1

\>A


    1

Menentukan periode


\>T := 2\*pi


    6.28318530718

\>T


    6.28318530718

Menghitung nilai fungsi sinus


\>sin(0)


    0

\>sin(pi/2)


    1

\>sin(pi)


    0

\>sin(3\*pi/2)


    -1

\>sin(2\*pi)


    0

 Menghitung nilai fungsi cosinus  

\>cos(0)


    1

\>cos(pi/2)


    0

\>cos(pi)


    -1

\>cos(3\*pi/2)


    0

\>cos(2\*pi)


    1

Menggambar grafik sinus


\>plot2d("sin(x)",-2\*pi,2\*pi,xl="x",yl="y"):


Menggambar grafik cosinus


\>plot2d("cos(x)",-2\*pi,2\*pi,\>add):


# Geometri Analitik – Grafik lingkaran

SOAL 5:


x^2+y^2=9


Gambarkan lingkaran dengan pusat (0,0).


Tentukan jari-jari dan titik potong sumbu koordinat.


Menentukan pusat lingkaran


\>h := 0


    0

\>k := 0


    0

Menentukan jari-jari


\>r := sqrt(25)


    5

\>r


    5

Mendefinisikan bagian atas lingkaran


\>function atas5(x) := sqrt(25-x^2)


Mendefinisikan bagian bawah lingkaran


\>function bawah5(x) := -sqrt(25-x^2)


Menghitung beberapa titik lingkaran


\>atas5(-5)


    0

\>atas5(0)


    5

\>atas5(5)


    0

\>bawah5(-5)


    0

\>bawah5(0)


    -5

\>bawah5(5)


    0

Menggambar bagian atas lingkaran


\>plot2d("atas5(x)",-5,5,xl="x",yl="y"):


 Menggambar bagian bawah lingkaran  

\>plot2d("bawah5(x)",-5,5,\>add):


# Kalkulus – Grafik fungsi eksponensial dan garis singgung

## SOAL 6A. Grafik Fungsi Eksponensial:

f(x)=e^x


Interval: -3 &lt;= x &lt;= 3


Tentukan turunan pertama dan gambarkan grafiknya.


Gambarkan garis singgung pada x=0.


Mendefinisikan fungsi eksponensial


\>function eksponen6(x) := exp(x)

\>eksponen6(-3)


    0.0497870683679

\>eksponen6(-1)


    0.367879441171

\>eksponen6(0)


    1

\>eksponen6(1)


    2.71828182846

\>eksponen6(3)


    20.0855369232

\>y0 := eksponen6(0)


    1

\>y0


    1

\>plot2d("eksponen6(x)",-3,3,xl="x",yl="y"):


## SOAL 6B. Grafik Fungsi Tangen:

Gambarkan grafik fungsi 


y = tan(x)


Interval: -1.4 &lt;= x &lt;= 1.4


Tentukan titik potong dan asimtot tegaknya.


Mendefinisikan fungsi tangen


\>function tangen6(x) := tan(x)


    

\>tan(-1)


    -1.55740772465

\>tan(-0.5)


    -0.546302489844

\>tan(0)


    0

\>tan(0.5)


    0.546302489844

\>tan(1)


    1.55740772465

\>tan(0)


    0

\>plot2d("tan(x)",-1.4,1.4,xl="x",yl="y"):


# Rujukan Lengkap Fungsi plot2d()

  function plot2d (xv, yv, btest, a, b, c, d, xmin, xmax, r, n,  ..  
  logplot, grid, frame, framecolor, square, color, thickness, style, ..  
  auto, add, user, delta, points, addpoints, pointstyle, bar, histogram,  ..  
  distribution, even, steps, own, adaptive, hue, level, contour,  ..  
  nc, filled, fillcolor, outline, title, xl, yl, maps, contourcolor, ..  
  contourwidth, ticks, margin, clipping, cx, cy, insimg, spectral,  ..  
  cgrid, vertical, smaller, dl, niveau, levels)  

Fungsi serbaguna untuk menggambar grafik pada bidang (grafik 2D). Fungsi ini
dapat membuat grafik fungsi satu variabel, grafik data, kurva bidang, grafik
batang, kisi bilangan kompleks, serta grafik implisit dari fungsi dua variabel.


Parameter




x,y : persamaan, fungsi, atau vektor data


a,b,c,d : area grafik (bawaan a=-2,b=2)


r : jika r ditentukan, maka a=cx-r, b=cx+r, c=cy-r,


d=cy+r. r dapat berupa vektor [rx,ry] atau [rx1,rx2,ry1,ry2].


xmin,xmax : rentang parameter untuk kurva


auto : menentukan rentang y secara otomatis (bawaan)


square : jika true, berusaha mempertahankan rentang x-y berbentuk persegi


n : jumlah interval (bawaan: adaptif)


grid : 0 = tanpa kisi dan label,


1 = hanya sumbu,


2 = kisi normal (lihat keterangan jumlah garis kisi di bawah)


3 = sumbu di bagian dalam


4 = tanpa kisi


5 = kisi penuh termasuk margin


6 = tanda skala pada bingkai


7 = hanya sumbu


8 = hanya sumbu, dengan tanda skala kecil


frame : 0 = tanpa bingkai


framecolor : warna bingkai dan kisi


margin : angka antara 0 dan 0.4 untuk margin di sekitar grafik


color : warna kurva. Jika berupa vektor warna,


setiap warna digunakan pada baris matriks grafik.


Untuk grafik titik, sebaiknya gunakan vektor kolom.


Jika grafik titik memakai vektor baris atau matriks


warna penuh, setiap titik data memperoleh warna tersendiri.


thickness : ketebalan garis kurva. Nilainya boleh


kurang dari 1 untuk menghasilkan garis yang sangat tipis.


style : gaya grafik untuk garis, penanda, dan isian.


Untuk titik, gunakan


            "[]", "&lt;&gt;", ".", "..", "...",


            "*", "+", "|", "-", "o"


"[]#", "&lt;&gt;#", "o#" (bentuk terisi)


"[]w", "&lt;&gt;w", "ow" (tidak transparan)


Untuk garis, gunakan


            "-", "--", "-.", ".", ".-.", "-.-", "-&gt;"


Untuk poligon atau grafik batang terisi, gunakan


            "#", "#O", "O", "/", "\", "\/",


            "+", "|", "-", "t"


points : menggambar titik tunggal, bukan ruas garis


addpoints : jika true, menggambar ruas garis dan titik


add : menambahkan grafik ke grafik yang sudah ada


user : mengaktifkan interaksi pengguna untuk fungsi


delta : ukuran langkah saat interaksi pengguna


bar : grafik batang (x adalah batas interval, y adalah nilainya)


histogram : menggambar frekuensi x dalam n subinterval


distribution=n : menggambar distribusi x dalam n subinterval


even : menggunakan nilai bilangan bulat untuk histogram otomatis


steps : menggambar fungsi sebagai fungsi tangga (steps=1,2)


adaptive : menggunakan grafik adaptif (n adalah jumlah langkah minimum)


level : menggambar garis level dari fungsi implisit dua variabel


outline : menggambar batas daerah level




Jika level berupa matriks 2×n, rentang level akan digambar


menggunakan warna dan gaya isian yang ditentukan. Jika outline


bernilai true, batasnya digambar dengan warna kontur. Fitur ini dapat


menandai daerah yang nilai f(x,y)-nya berada di antara batas tertentu.




hue : menambahkan gradasi warna pada


grafik level untuk menunjukkan nilai fungsi


contour : menggunakan grafik level dengan nilai level otomatis


nc : jumlah garis level otomatis


title : judul grafik (bawaan "")


xl, yl : label untuk sumbu x dan y


smaller : jika &gt;0, ruang di sebelah kiri untuk label menjadi lebih besar


vertical  :


Mengaktifkan atau menonaktifkan label vertikal. Pengaturan ini mengubah variabel


global verticallabels secara lokal untuk satu grafik. Nilai 1 hanya


mengaktifkan teks vertikal, sedangkan nilai 2 menggunakan label angka vertikal pada sumbu y.


filled : mengisi area di dalam kurva


fillcolor : warna isian untuk grafik batang dan kurva terisi


outline : garis batas untuk poligon terisi


logplot : mengatur grafik logaritmik


1 = skala logaritmik pada y,


2 = skala logaritmik pada x dan y,


3 = skala logaritmik pada x


own       :


String yang menunjuk ke prosedur penggambaran sendiri.


Dengan &gt;user, interaksi pengguna sama seperti pada plot2d().


Rentang akan diatur sebelum setiap pemanggilan fungsi tersebut.


maps : memetakan ekspresi (0 lebih cepat); fungsi selalu dipetakan


contourcolor : warna garis kontur


contourwidth : lebar garis kontur


clipping : mengaktifkan atau menonaktifkan pemotongan tampilan (bawaan true)


title     :


Parameter ini digunakan untuk memberi deskripsi pada


grafik. Judul akan muncul di atas grafik. Label sumbu x dan


y dapat ditambahkan melalui xl="string" atau yl="string".


Label lainnya dapat ditambahkan melalui label() atau


labelbox(). Judul dapat berupa string Unicode atau gambar rumus LaTeX.


cgrid     :


Menentukan jumlah garis kisi pada grafik bilangan kompleks.


Nilainya sebaiknya merupakan faktor dari ukuran matriks


dikurangi 1 (jumlah subinterval). cgrid dapat berupa vektor [cx,cy].


Ringkasan


Fungsi ini dapat menggambar


* 
ekspresi, kumpulan pemanggilan, atau fungsi satu variabel,

* 
kurva parametrik,

* 
data x terhadap data y,

* 
fungsi implisit,

* 
grafik batang,

* 
kisi bilangan kompleks,

* 
poligon.


Jika xv diberikan sebagai fungsi atau ekspresi, plot2d()


menghitung nilai pada rentang yang ditentukan berdasarkan


fungsi atau ekspresi tersebut. Ekspresinya harus menggunakan


variabel x. Rentang harus ditentukan dengan parameter a dan b,


kecuali jika menggunakan rentang bawaan [-2,2]. Rentang y


dihitung otomatis, kecuali c dan d ditentukan, atau digunakan


jari-jari r yang menghasilkan rentang [-r,r] untuk x dan y. Untuk


grafik fungsi, plot2d() secara default menggunakan evaluasi


adaptif. Agar penggambaran fungsi kompleks lebih cepat, nonaktifkan


dengan &lt;adaptive dan, bila perlu, kurangi jumlah interval n. Secara


default, plot2d() juga menggunakan pemetaan, yaitu menghitung grafik


per elemen. Jika ekspresi atau fungsi dapat menangani vektor x secara


langsung, nonaktifkan pemetaan dengan &lt;maps agar evaluasi lebih cepat.


Perhatikan bahwa grafik adaptif selalu dihitung elemen demi


elemen. Jika fungsi atau ekspresi diberikan untuk xv dan yv


sekaligus, plot2d() menghitung kurva dengan nilai xv sebagai


koordinat x dan nilai yv sebagai koordinat y. Dalam hal ini,


rentang parameter sebaiknya ditentukan melalui xmin dan xmax.


Ekspresi di dalam string harus selalu menggunakan variabel parameter x.


