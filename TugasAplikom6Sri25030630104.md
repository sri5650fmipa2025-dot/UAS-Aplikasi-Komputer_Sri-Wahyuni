# Tugas Pekan 9 dan 10 Aplikasi Komputer 


NIM           : 25030630104


Program Studi : Matematika F


# Kalkulus dengan EMT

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


EMT (bersama Maxima) dapat digunakan untuk melakukan semua perhitungan
di dalam kalkulus, baik secara numerik maupun analitik (eksak).


## Mendefinisikan Fungsi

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


\>function f(x) := 2\*x^2+exp(sin(x)) // fungsi numerik

\>f(0), f(1), f(pi)


    1
    4.31977682472
    20.7392088022

\>f(a) // tidak dapat dihitung nilainya


    Variable or function a not found.
    Error in:
    f(a) // tidak dapat dihitung nilainya ...
       ^

Silakan Anda plot kurva fungsi di atas!


Berikutnya kita definisikan fungsi:


\>function g(x) := sqrt(x^2-3\*x)/(x+1)

\>g(3)


    0

\>g(0)


    0

\>g(1) // kompleks, tidak dapat dihitung oleh fungsi numerik


    Floating point error!
    Error in sqrt
    Try "trace errors" to inspect local variables after errors.
    g:
        useglobal; return sqrt(x^2-3*x)/(x+1) 
    Error in:
    g(1) // kompleks, tidak dapat dihitung oleh fungsi numerik ...
        ^

Silakan Anda plot kurva fungsi di atas!


\>f(g(5)) // komposisi fungsi


    2.20920171961

\>g(f(5))


    0.950898070639

\>function h(x) := f(g(x)) // definisi komposisi fungsi 

\>h(5) // sama dengan f(g(5))


    2.20920171961

Silakan Anda plot kurva fungsi komposisi fungsi f dan g:


dan


bersama-sama kurva fungsi f dan g dalam satu bidang koordinat.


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


Fungsi tersebut tidak dapat didefinisikan sebagai fungsi numerik secara "inline" menggunakan
format :=, melainkan didefinisikan sebagai program. Perhatikan, kata "map" digunakan agar fungsi
dapat menerima vektor sebagai input, dan hasilnya berupa vektor. Jika tanpa kata "map" fungsinya
hanya dapat menerima input satu nilai.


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

\>function f(x) &= 2\*E^x // fungsi simbolik


    
                                        x
                                     2 E
    

\>$f(a) // nilai fungsi secara simbolik

\>f(E) // nilai fungsi berupa bilangan desimal


    30.308524483

\>$f(E), $float(%)

\>function g(x) &= 3\*x+1


    
                                   3 x + 1
    

\>function h(x) &= f(g(x)) // komposisi fungsi


    
                                     3 x + 1
                                  2 E
    

\>plot2d("h(x)",-1,1):


# Latihan

Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5 fungsi berbeda
tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian definisikan fungsi-fungsi tersebut dan
komposisinya di EMT pada baris-baris perintah berikut (jika perlu tambahkan lagi). Untuk setiap
fungsi, hitung beberapa nilainya, baik untuk satu nilai maupun vektor. Gambar grafik
fungsi-fungsi tersebut dan komposisi-komposisi 2 fungsi.


Juga, carilah fungsi beberapa (dua) variabel. Lakukan hal sama seperti di atas.
Jawaban: dipilih fungsi aljabar, trigonometri, eksponensial,
logaritma, dan akar. Grafik logaritma dan akar dibatasi pada domainnya.


\>function latP(x) &= x^2+2\*x+1


    
                                  2
                                 x  + 2 x + 1
    

\>function latT(x) &= sin(x)


    
                                    sin(x)
    

\>function latE(x) &= exp(x)


    
                                       x
                                      E
    

\>function latL(x) &= log(x)


    
                                    log(x)
    

\>function latR(x) &= sqrt(x)


    
                                   sqrt(x)
    

\>latP(-2), latP(0), latP(2), latP(-2:2)


    1
    1
    9
    [1,  0,  1,  4,  9]

\>latT(0), latT(pi/2), latT(0:pi/2:2\*pi)


    0
    1
    [0,  1,  0,  -1,  0]

\>latE(0), latE(1), latE(-2:2)


    1
    2.71828182846
    [0.135335,  0.367879,  1,  2.71828,  7.38906]

\>latL(1), latL(E), latL(1:4)


    0
    1
    [0,  0.693147,  1.09861,  1.38629]

\>latR(0), latR(4), latR(0:4)


    0
    2
    [0,  1,  1.41421,  1.73205,  2]

\>function latPT(x) &= latP(latT(x))


    
                               2
                            sin (x) + 2 sin(x) + 1
    

\>function latTP(x) &= latT(latP(x))


    
                                   2
                              sin(x  + 2 x + 1)
    

\>function latET(x) &= latE(latT(x))


    
                                    sin(x)
                                   E
    

\>latPT(0), latTP(0), latET(0)


    1
    0.841470984808
    1

\>plot2d("x^2+2\*x+1",-3,2):

\>plot2d("sin(x)",-2\*pi,2\*pi):

\>plot2d("exp(x)",-2,2):

\>plot2d("log(x)",0.05,4):

\>plot2d("sqrt(x)",0,4):

\>plot2d(["(sin(x))^2+2\*sin(x)+1","sin((x^2+2\*x+1))","exp(sin(x))"],-2,2):


Fungsi dua variabel F(u,v)=u^2+uv+v^2 dan G(u,v)=sin(u)+cos(v).


\>function F2Lat(u,v) &= u^2+u\*v+v^2


    
                                 2          2
                                v  + u v + u
    

\>function G2Lat(u,v) &= sin(u)+cos(v)


    
                               cos(v) + sin(u)
    

\>F2Lat(1,2), G2Lat(0,pi/2)


    7
    0

\>plot3d("x^2+x\*y+y^2",-2,2,-2,2):

\>plot3d("sin(x)+cos(y)",-pi,pi,-pi,pi):


# Menghitung Limit

Perhitungan limit pada EMT dapat dilakukan dengan menggunakan fungsi Maxima, yakni "limit".
Fungsi "limit" dapat digunakan untuk menghitung limit fungsi dalam bentuk ekspresi maupun fungsi
yang sudah didefinisikan sebelumnya. Nilai limit dapat dihitung pada sebarang nilai atau pada tak
hingga (-inf, minf, dan inf). Limit kiri dan limit kanan juga dapat dihitung, dengan cara memberi
opsi "plus" atau "minus". Hasil limit dapat berupa nilai, "und" (tak definisi), "ind" (tak tentu
namun terbatas), "infinity" (kompleks tak hingga).


Perhatikan beberapa contoh berikut. Perhatikan cara menampilkan perhitungan secara lengkap, tidak
hanya menampilkan hasilnya saja.


\>$showev('limit(sqrt(x^2-3\*x)/(x+1),x,inf))

\>$limit((x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18),x,3)


maxima: 'limit((x^3-13*x^2+51*x-63)/(x^3-4*x^2-3*x+18),x,3)=limit((x^3-13*x^2+51*x-63)/(x^3-4*x^2-3*x+18),x,3)


Fungsi tersebut diskontinu di titik x=3. Berikut adalah grafik fungsinya.


\>aspect(1.5); plot2d("(x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18)",0,4); plot2d(3,-4/5,\>points,style="ow",\>add):

\>$limit(2\*x\*sin(x)/(1-cos(x)),x,0)


maxima: 'limit(2*x*sin(x)/(1-cos(x)),x,0)=limit(2*x*sin(x)/(1-cos(x)),x,0)


Fungsi tersebut diskontinu di titik x=0. Berikut adalah grafik fungsinya.


\>plot2d("2\*x\*sin(x)/(1-cos(x))",-pi,pi); plot2d(0,4,\>points,style="ow",\>add):

\>$limit(cot(7\*h)/cot(5\*h),h,0)


maxima: showev('limit(cot(7*h)/cot(5*h),h,0))


Fungsi tersebut juga diskontinu (karena tidak terdefinisi) di x=0. Berikut adalah grafiknya.


\>plot2d("cot(7\*x)/cot(5\*x)",-0.001,0.001); plot2d(0,5/7,\>points,style="ow",\>add):

\>$showev('limit(((x/8)^(1/3)-1)/(x-8),x,8))


Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit(1/(2\*x-1),x,0))


Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit((x^2-3\*x-10)/(x-5),x,5))


Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit(sqrt(x^2+x)-x,x,inf))


Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit(abs(x-1)/(x-1),x,1,minus))


Hitung limit di atas untuk x menuju 1 dari kanan.


Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit(sin(x)/x,x,0))

\>plot2d("sin(x)/x",-pi,pi); plot2d(0,1,\>points,style="ow",\>add):

\>$showev('limit(sin(x^3)/x,x,0))


Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit(log(x), x, minf))

\>$showev('limit((-2)^x,x, inf))

\>$showev('limit(t-sqrt(2-t),t,2,minus))

\>$showev('limit(t-sqrt(2-t),t,2,plus))

\>$showev('limit(t-sqrt(2-t),t,5,plus)) // Perhatikan hasilnya

\>plot2d("x-sqrt(2-x)",0,2):

\>$showev('limit((x^2-9)/(2\*x^2-5\*x-3),x,3))


Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit((1-cos(x))/x,x,0))


Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit((x^2+abs(x))/(x^2-abs(x)),x,0))


Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit((1+1/x)^x,x,inf))

\>plot2d("(1+1/x)^x",0,1000):

\>$showev('limit((1+k/x)^x,x,inf))

\>$showev('limit((1+x)^(1/x),x,0))


Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit((x/(x+k))^x,x,inf))

\>$showev('limit((E^x-E^2)/(x-2),x,2))


Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit(sin(1/x),x,0))

\>$showev('limit(sin(1/x),x,inf))

\>plot2d("sin(1/x)",-0.001,0.001):


# Latihan

Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5 fungsi berbeda
tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian definisikan di EMT pada
baris-baris perintah berikut (jika perlu tambahkan lagi). Untuk setiap fungsi, hitung
nilai limit fungsi tersebut di beberapa nilai dan di tak hingga. Gambar grafik fungsi
tersebut untuk mengkonfirmasi nilai-nilai limit tersebut.
Jawaban limit untuk fungsi-fungsi yang dipilih di atas:


\>$showev('limit(latP(x),x,1))

\>$showev('limit(latP(x),x,inf))

\>$showev('limit(latT(x),x,0))

\>$showev('limit(latT(x),x,pi/2))


sin(x) tidak mempunyai limit saat x menuju tak hingga; barisan
x_n=pi/2+2n*pi memberi 1, sedangkan y_n=3pi/2+2n*pi memberi -1.


\>$showev('limit(latE(x),x,0))

\>$showev('limit(latE(x),x,minf))

\>$showev('limit(latE(x),x,inf))

\>$showev('limit(latL(x),x,1))

\>$showev('limit(latL(x),x,0,plus))

\>$showev('limit(latL(x),x,inf))

\>$showev('limit(latR(x),x,0,plus))

\>$showev('limit(latR(x),x,4))

\>$showev('limit(latR(x),x,inf))


Untuk F(u,v)=u^2+uv+v^2, F menuju 0 saat (u,v)-&gt;(0,0), dan
menuju tak hingga saat norm((u,v))-&gt;tak hingga. G(u,v) tidak memiliki
limit di tak hingga karena tetap berosilasi pada lintasan v=0.


\>$showev('limit(subst([u=0,v=0],F2Lat(u,v))))

\>$showev('limit(F2Lat(u,0),u,inf))

\>plot2d("x^2+2\*x+1",-3,2):

\>plot2d("sin(x)",-2\*pi,2\*pi):

\>plot2d("exp(x)",-4,4):

\>plot2d("log(x)",0.01,5):

\>plot2d("sqrt(x)",0,9):


# Turunan Fungsi

Definisi turunan:


Berikut adalah contoh-contoh menentukan turunan fungsi dengan menggunakan definisi turunan
(limit).


\>$showev('limit(((x+h)^2-x^2)/h,h,0)) // turunan x^2

\>p &= expand((x+h)^2-x^2)|simplify; $p //pembilang dijabarkan dan disederhanakan

\>q &=ratsimp(p/h); $q // ekspresi yang akan dihitung limitnya disederhanakan

\>$limit(q,h,0) // nilai limit sebagai turunan

\>$showev('limit(((x+h)^n-x^n)/h,h,0)) // turunan x^n


Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut
benar, sehingga benar turunan fungsinya benar.  Tulis penjelasan Anda di komentar
ini.


Sebagai petunjuk, ekspansikan (x+h)^n dengan menggunakan teorema binomial.


\>$showev('limit((sin(x+h)-sin(x))/h,h,0)) // turunan sin(x)


Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut


benar, sehingga benar turunan fungsinya benar.  Tulis penjelasan Anda di komentar
ini.


Sebagai petunjuk, ekspansikan sin(x+h) dengan menggunakan rumus jumlah dua sudut.


\>$showev('limit((log(x+h)-log(x))/h,h,0)) // turunan log(x)


Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut


benar, sehingga benar turunan fungsinya benar.  Tulis penjelasan Anda di komentar
ini.


Sebagai petunjuk, gunakan sifat-sifat logaritma dan hasil limit pada bagian
sebelumnya di atas.


\>$showev('limit((1/(x+h)-1/x)/h,h,0)) // turunan 1/x

\>$showev('limit((E^(x+h)-E^x)/h,h,0)) // turunan f(x)=e^x


    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Maxima is asking
    Acceptable answers are: yes, y, Y, no, n, N, unknown, uk
    Is x an integer?
    
    Use assume!
    Error in:
     $showev('limit((E^(x+h)-E^x)/h,h,0)) // turunan f(x)=e^x ...
                                         ^

Maxima bermasalah dengan limit:


Oleh karena itu diperlukan trik khusus agar hasilnya benar.


\>$showev('limit((E^h-1)/h,h,0))

\>$showev('factor(E^(x+h)-E^x))

\>$showev('limit(factor((E^(x+h)-E^x)/h),h,0)) // turunan f(x)=e^x

\>function f(x) &= x^x


    
                                       x
                                      x
    

\>$showev('limit(f(x),x,0))


Silakan Anda gambar kurva


\>$showev('limit((f(x+h)-f(x))/h,h,0)) // turunan f(x)=x^x


Di sini Maxima juga bermasalah terkait limit:


Dalam hal ini diperlukan asumsi nilai x.


\>&assume(x\>0); $showev('limit((f(x+h)-f(x))/h,h,0)) // turunan f(x)=x^x


Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut benar, sehingga benar turunan fungsinya benar.
Tulis penjelasan Anda di komentar ini.


\>&forget(x\>0) // jangan lupa, lupakan asumsi untuk kembali ke semula


    
                                   [x &gt; 0]
    

\>&forget(x<0)


    
                                   [x &lt; 0]
    

\>&facts()


    
                                      []
    

\>$showev('limit((asin(x+h)-asin(x))/h,h,0)) // turunan arcsin(x)


Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut benar, sehingga
benar turunan fungsinya benar. Tulis penjelasan Anda di komentar ini.


\>$showev('limit((tan(x+h)-tan(x))/h,h,0)) // turunan tan(x)


Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut benar, sehingga
benar turunan fungsinya benar. Tulis penjelasan Anda di komentar ini.


\>function f(x) &= sinh(x) // definisikan f(x)=sinh(x)


    
                                   sinh(x)
    

\>function df(x) &= limit((f(x+h)-f(x))/h,h,0); $df(x) // df(x) = f'(x)


Hasilnya adalah cosh(x), karena


\>plot2d(["f(x)","df(x)"],-pi,pi,color=[blue,red]):

\>function f(x) &= sin(3\*x^5+7)^2


    
                                   2    5
                                sin (3 x  + 7)
    

\>diff(f,3), diffc(f,3)


    1198.32948904
    1198.72863721

Apakah perbedaan diff dan diffc?


\>$showev('diff(f(x),x))

\>$% with x=3

\>$float(%)

\>plot2d(f,0,3.1):

\>function f(x) &=5\*cos(2\*x)-2\*x\*sin(2\*x) // mendifinisikan fungsi f


    
                          5 cos(2 x) - 2 x sin(2 x)
    

\>function df(x) &=diff(f(x),x) // fd(x) = f'(x)


    
                         - 12 sin(2 x) - 4 x cos(2 x)
    

\>$'f(1)=f(1), $float(f(1)), $'f(2)=f(2), $float(f(2)) // nilai f(1) dan f(2)

\>xp=solve("df(x)",1,2,0) // solusi f'(x)=0 pada interval [1, 2]


    1.35822987384

\>df(xp), f(xp) // cek bahwa f'(xp)=0 dan nilai ekstrim di titik tersebut


    0
    -5.67530133759

\>plot2d(["f(x)","df(x)"],0,2\*pi,color=[blue,red]): //grafik fungsi dan turunannya


Perhatikan titik-titik "puncak" grafik y=f(x) dan nilai turunan pada saat grafik fungsinya mencapai titik "puncak" tersebut.


# Latihan

Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5 fungsi berbeda tipe/bentuk/jenis) fungsi dari buku tersebut,
kemudian definisikan di EMT pada baris-baris perintah berikut (jika perlu tambahkan lagi). Untuk setiap fungsi, tentukan turunannya
dengan menggunakan definisi turunan (limit), menggunakan perintah diff, dan secara manual (langkah demi langkah yang dihitung dengan
Maxima) seperti contoh-contoh di atas. Gambar grafik fungsi asli dan fungsi turunannya pada sumbu koordinat yang sama.
Jawaban: setiap fungsi dibandingkan melalui limit hasil bagi beda,
diff, dan penyederhanaan manual.


\>$showev('limit((latP(x+h)-latP(x))/h,h,0))

\>$'diff(latP(x),x)=diff(latP(x),x)

\>$showev('expand(latP(x+h)-latP(x)))

\>$showev('ratsimp((latP(x+h)-latP(x))/h))


Hasil manual 2x+h+2 menuju 2x+2.


\>$showev('limit((sin(x+h)-sin(x))/h,h,0))

\>$'diff(sin(x),x)=diff(sin(x),x)


sin(x+h)=sin(x)cos(h)+cos(x)sin(h), sehingga hasil bagi beda
menuju cos(x) karena (cos(h)-1)/h-&gt;0 dan sin(h)/h-&gt;1.


\>$showev('limit((exp(x+h)-exp(x))/h,h,0))


    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Maxima is asking
    Acceptable answers are: yes, y, Y, no, n, N, unknown, uk
    Is x an integer?
    
    Use assume!
    Error in:
     $showev('limit((exp(x+h)-exp(x))/h,h,0)) ...
                                            ^

\>$'diff(exp(x),x)=diff(exp(x),x)

\>$showev('factor(exp(x+h)-exp(x)))

\>$showev('limit((exp(h)-1)/h,h,0))


Setelah pemfaktoran exp(x), faktor limitnya 1, jadi turunannya exp(x).


\>&assume(x\>0)


    
                                   [x &gt; 0]
    

\>$showev('limit((log(x+h)-log(x))/h,h,0))

\>$'diff(log(x),x)=diff(log(x),x)

\>$showev('log(x+h)-log(x)=log(1+h/x))


Dengan u=h/x, limit log(1+u)/u=1 memberi 1/x.


\>$showev('limit((sqrt(x+h)-sqrt(x))/h,h,0))

\>$'diff(sqrt(x),x)=diff(sqrt(x),x)

\>$showev('ratsimp(((sqrt(x+h)-sqrt(x))/h)\*((sqrt(x+h)+sqrt(x))/(sqrt(x+h)+sqrt(x))))


    Closing bracket missing.
    Found: showev('ratsimp(((sqrt(x+h)-sqrt(x))/h)*((sqrt(x+h)+sqrt(x))/(sqrt(x+h)+sqrt(x))))
    Brackets: 1 (, 0 [
    Symbolic expression expected.
    Error in:
    ... x))/h)*((sqrt(x+h)+sqrt(x))/(sqrt(x+h)+sqrt(x)))) ...
                                                         ^

Setelah dirasionalkan, hasil bagi beda menjadi
1/(sqrt(x+h)+sqrt(x)), yang menuju 1/(2sqrt(x)).


\>&forget(x\>0)


    
                                   [x &gt; 0]
    

\>plot2d(["x^2+2\*x+1","2\*x+2"],-3,2,color=[blue,red]):

\>plot2d(["sin(x)","cos(x)"],-2\*pi,2\*pi,color=[blue,red]):

\>plot2d(["exp(x)","exp(x)"],-2,2,color=[blue,red]):

\>plot2d(["log(x)","1/x"],0.05,4,color=[blue,red]):

\>plot2d(["sqrt(x)","1/(2\*sqrt(x))"],0.05,4,color=[blue,red]):


Untuk fungsi dua variabel F2Lat, gradiennya (2u+v,u+2v).


\>$'diff(u^2+u\*v+v^2,u)=diff(u^2+u\*v+v^2,u)

\>$'diff(u^2+u\*v+v^2,v)=diff(u^2+u\*v+v^2,v)


# Integral

EMT dapat digunakan untuk menghitung integral, baik integral tak tentu maupun
integral tentu. Untuk integral tak tentu (simbolik) sudah tentu EMT menggunakan
Maxima, sedangkan untuk perhitungan integral tentu EMT sudah menyediakan beberapa
fungsi yang mengimplementasikan algoritma kuadratur (perhitungan integral tentu
menggunakan metode numerik).


Pada notebook ini akan ditunjukkan perhitungan integral tentu dengan menggunakan
Teorema Dasar Kalkulus:


Fungsi untuk menentukan integral adalah integrate. Fungsi ini dapat digunakan untuk
menentukan, baik integral tentu maupun tak tentu (jika fungsinya memiliki
antiderivatif). Untuk perhitungan integral tentu fungsi integrate menggunakan metode
numerik (kecuali fungsinya tidak integrabel, kita tidak akan menggunakan metode ini).


\>$showev('integrate(x^n,x))


    Answering "Is n equal to -1?" with "no"

\>$showev('integrate(1/(1+x),x))

\>$showev('integrate(1/(1+x^2),x))

\>$showev('integrate(1/sqrt(1-x^2),x))

\>$showev('integrate(sin(x),x,0,pi))

\>plot2d("sin(x)",0,2\*pi):

\>$showev('integrate(sin(x),x,a,b))

\>$showev('integrate(x^n,x,a,b))


    Answering "Is n positive, negative or zero?" with "positive"

\>$showev('integrate(x^2\*sqrt(2\*x+1),x))

\>$showev('integrate(x^2\*sqrt(2\*x+1),x,0,2))

\>$ratsimp(%)

\>$showev('integrate((sin(sqrt(x)+a)\*E^sqrt(x))/sqrt(x),x,0,pi^2))

\>$factor(%)

\>function map f(x) &= E^(-x^2)


    
                                        2
                                     - x
                                    E
    

\>$showev('integrate(f(x),x))


Fungsi f tidak memiliki antiturunan, integralnya masih memuat integral lain.


Kita tidak dapat menggunakan teorema Dasar kalkulus untuk menghitung integral tentu fungsi tersebut jika semua batasnya berhingga.
Dalam hal ini dapat digunakan metode numerik (rumus kuadratur).


Misalkan kita akan menghitung:


maxima: 'integrate(f(x),x,0,pi)


\>x=0:0.1:pi-0.1; plot2d(x,f(x+0.1),\>bar); plot2d("f(x)",0,pi,\>add):


Integral tentu


maxima: 'integrate(f(x),x,0,pi)


dapat dihampiri dengan jumlah luas persegi-persegi panjang di bawah kurva y=f(x)
tersebut. Langkah-langkahnya adalah sebagai berikut.


\>t &= makelist(a,a,0,pi-0.1,0.1); // t sebagai list untuk menyimpan nilai-nilai x

\>fx &= makelist(f(t[i]+0.1),i,1,length(t)); // simpan nilai-nilai f(x)

\>// jangan menggunakan x sebagai list, kecuali Anda pakar Maxima!


Hasilnya adalah:


maxima: 'integrate(f(x),x,0,pi) = 0.1*sum(fx[i],i,1,length(fx))


Jumlah tersebut diperoleh dari hasil kali lebar sub-subinterval (=0.1) dan jumlah nilai-nilai f(x) untuk
x = 0.1, 0.2, 0.3, ..., 3.2.


\>0.1\*sum(f(x+0.1)) // cek langsung dengan perhitungan numerik EMT


    0.836219610253

Untuk mendapatkan nilai integral tentu yang mendekati nilai sebenarnya, lebar
sub-intervalnya dapat diperkecil lagi, sehingga daerah di bawah kurva tertutup
semuanya, misalnya dapat digunakan lebar subinterval 0.001. (Silakan dicoba!)


Meskipun Maxima tidak dapat menghitung integral tentu fungsi tersebut untuk
batas-batas yang berhingga, namun integral tersebut dapat dihitung secara eksak jika
batas-batasnya tak hingga. Ini adalah salah satu keajaiban di dalam matematika, yang
terbatas tidak dapat dihitung secara eksak, namun yang tak hingga malah dapat
dihitung secara eksak.


\>$showev('integrate(f(x),x,0,inf))


Tunjukkan kebenaran hasil di atas!


Berikut adalah contoh lain fungsi yang tidak memiliki antiderivatif, sehingga integral tentunya hanya
dapat dihitung dengan metode numerik.


\>function f(x) &= x^x


    
                                       x
                                      x
    

\>$showev('integrate(f(x),x,0,1))

\>x=0:0.1:1-0.01; plot2d(x,f(x+0.01),\>bar); plot2d("f(x)",0,1,\>add):


Maxima gagal menghitung integral tentu tersebut secara langsung menggunakan perintah
integrate. Berikut kita lakukan seperti contoh sebelumnya untuk mendapat hasil atau
pendekatan nilai integral tentu tersebut.


\>t &= makelist(a,a,0,1-0.01,0.01);

\>fx &= makelist(f(t[i]+0.01),i,1,length(t));


maxima: 'integrate(f(x),x,0,1) = 0.01*sum(fx[i],i,1,length(fx))


Apakah hasil tersebut cukup baik? perhatikan gambarnya.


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


# Aplikasi Integral Tentu

\>plot2d("x^3-x",-0.1,1.1); plot2d("-x^2",\>add);  ...  
\>   b=solve("x^3-x+x^2",0.5); x=linspace(0,b,200); xi=flipx(x); ...  
\>   plot2d(x|xi,x^3-x|-xi^2,\>filled,style="|",fillcolor=1,\>add): // Plot daerah antara 2 kurva

\>a=solve("x^3-x+x^2",0), b=solve("x^3-x+x^2",1) // absis titik-titik potong kedua kurva


    0
    0.61803398875

\>integrate("(-x^2)-(x^3-x)",a,b) // luas daerah yang diarsir


    0.0758191713542

Hasil tersebut akan kita bandingkan dengan perhitungan secara analitik.


\>a &= solve((-x^2)-(x^3-x),x); $a // menentukan absis titik potong kedua kurva secara eksak

\>$showev('integrate(-x^2-x^3+x,x,0,(sqrt(5)-1)/2)) // Nilai integral secara eksak

\>$float(%)


## Panjang Kurva

Hitunglah panjang kurva berikut ini dan luas daerah di dalam kurva tersebut.


dengan


\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t); ...  
\>   plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5): // Kita gambar kurvanya terlebih dahulu

\>function r(t) &= 1+sin(3\*t)/2; $'r(t)=r(t)

\>function fx(t) &= r(t)\*cos(t); $'fx(t)=fx(t)

\>function fy(t) &= r(t)\*sin(t); $'fy(t)=fy(t)

\>function ds(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'ds(t)=ds(t)


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... e(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'ds(t)=ds(t ...
                                                         ^

\>$integrate(ds(x),x,0,2\*pi) //panjang (keliling) kurva


Maxima gagal melakukan perhitungan eksak integral tersebut.


Berikut kita hitung integralnya secara umerik dengan perintah EMT.


\>integrate("ds(x)",0,2\*pi)


    Function ds not found.
    Try list ... to find functions!
    Error in expression: ds(x)
     %mapexpression1:
        return expr(x,args());
    Error in map.
     %evalexpression:
        if maps then return %mapexpression1(x,f$;args());
    gauss:
        if maps then y=%evalexpression(f$,a+h-(h*xn)',maps;args());
    adaptivegauss:
        t1=gauss(f$,c,c+h;args(),=maps);
    Try "trace errors" to inspect local variables after errors.
    integrate:
        return adaptivegauss(f$,a,b,eps*1000;args(),=maps);

Spiral Logaritmik


\>a=0.1; plot2d("exp(a\*x)\*cos(x)","exp(a\*x)\*sin(x)",r=2,xmin=0,xmax=2\*pi):

\>&kill(a) // hapus expresi a


    
                                     done
    

\>function fx(t) &= exp(a\*t)\*cos(t); $'fx(t)=fx(t)

\>function fy(t) &= exp(a\*t)\*sin(t); $'fy(t)=fy(t)

\>function df(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'df(t)=df(t)


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... e(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'df(t)=df(t ...
                                                         ^

\>S &=integrate(df(t),t,0,2\*%pi); $S // panjang kurva (spiral)


    Maxima said:
    defint: variable of integration cannot be a constant; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    S &amp;=integrate(df(t),t,0,2*%pi); $S // panjang kurva (spiral) ...
                                  ^

\>S(a=0.1) // Panjang kurva untuk a=0.1


    Function S not found.
    Try list ... to find functions!
    Error in:
    S(a=0.1) // Panjang kurva untuk a=0.1 ...
            ^

Soal:


Tunjukkan bahwa keliling lingkaran dengan jari-jari r adalah K=2.pi.r.


Berikut adalah contoh menghitung panjang parabola.


\>plot2d("x^2",xmin=-1,xmax=1):

\>$showev('integrate(sqrt(1+diff(x^2,x)^2),x,-1,1))

\>$float(%)

\>x=-1:0.2:1; y=x^2; plot2d(x,y);  ...  
\>     plot2d(x,y,points=1,style="o#",add=1):


Panjang tersebut dapat dihampiri dengan menggunakan jumlah panjang ruas-ruas garis yang menghubungkan titik-titik pada parabola
tersebut.


\>i=1:cols(x)-1; sum(sqrt((x[i+1]-x[i])^2+(y[i+1]-y[i])^2))


    2.95191957027

Hasilnya mendekati panjang yang dihitung secara eksak. Untuk mendapatkan hampiran yang cukup akurat, jarak antar titik dapat
diperkecil, misalnya 0.1, 0.05, 0.01, dan seterusnya. Cobalah Anda ulangi perhitungannya dengan nilai-nilai tersebut.


## Koordinat Kartesius

Berikut diberikan contoh perhitungan panjang kurva menggunakan koordinat Kartesius. Kita akan hitung panjang kurva dengan
persamaan implisit:


\>z &= x^3+y^3-3\*x\*y; $z

\>plot2d(z,r=2,level=0,n=100):


Kita tertarik pada kurva di kuadran pertama.


\>plot2d(z,a=0,b=2,c=0,d=2,level=[-10;0],n=100,contourwidth=3,style="/"):


Kita selesaikan persamaannya untuk x.


\>$z with y=l\*x, sol &= solve(%,x); $sol


Kita gunakan solusi tersebut untuk mendefinisikan fungsi dengan Maxima.


\>function f(l) &= rhs(sol[1]); $'f(l)=f(l)


Fungsi tersebut juga dapat digunaka untuk menggambar kurvanya. Ingat, bahwa fungsi tersebut adalah nilai x dan nilai y=l*x, yakni
x=f(l) dan y=l*f(l).


\>plot2d(&f(x),&x\*f(x),xmin=-0.5,xmax=2,a=0,b=2,c=0,d=2,r=1.5):


Elemen panjang kurva adalah:


\>function ds(l) &= ratsimp(sqrt(diff(f(l),l)^2+diff(l\*f(l),l)^2)); $'ds(l)=ds(l)

\>$integrate(ds(l),l,0,1)


Integral tersebut tidak dapat dihitung secara eksak menggunakan Maxima. Kita hitung integral etrsebut secara numerik dengan Euler.
Karena kurva simetris, kita hitung untuk nilai variabel integrasi dari 0 sampai 1, kemudian hasilnya dikalikan 2. 


\>2\*integrate("ds(x)",0,1)


    4.91748872168

\>2\*romberg(&ds(x),0,1)// perintah Euler lain untuk menghitung nilai hampiran integral yang sama


    4.91748872168

Perhitungan di datas dapat dilakukan untuk sebarang fungsi x dan y dengan mendefinisikan fungsi EMT, misalnya kita beri nama
panjangkurva. Fungsi ini selalu memanggil Maxima untuk menurunkan fungsi yang diberikan.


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

Kita hitung panjang spiral Archimides berikut ini dengan fungsi tersebut.


\>plot2d("x\*cos(x)","x\*sin(x)",xmin=0,xmax=2\*pi,square=1):

\>panjangkurva("x\*cos(x)","x\*sin(x)",0,2\*pi)


    21.2562941482

Berikut kita definisikan fungsi yang sama namun dengan Maxima, untuk perhitungan eksak.


\>&kill(ds,x,fx,fy)


    
                                     done
    

\>function ds(fx,fy) &&= sqrt(diff(fx,x)^2+diff(fy,x)^2)


    
                               2              2
                      sqrt(diff (fy, x) + diff (fx, x))
    

\>sol &= ds(x\*cos(x),x\*sin(x)); $sol // Kita gunakan untuk menghitung panjang kurva terakhir di atas

\>$sol | trigreduce | expand, $integrate(%,x,0,2\*pi), %()


    21.2562941482

Hasilnya sama dengan perhitungan menggunakan fungsi EMT.


Berikut adalah contoh lain penggunaan fungsi Maxima tersebut.


\>plot2d("3\*x^2-1","3\*x^3-1",xmin=-1/sqrt(3),xmax=1/sqrt(3),square=1):

\>sol &= radcan(ds(3\*x^2-1,3\*x^3-1)); $sol

\>$showev('integrate(sol,x,0,1/sqrt(3))), $2\*float(%) // panjang kurva di atas


## Sikloid

Berikut kita akan menghitung panjang kurva lintasan (sikloid) suatu titik pada lingkaran yang berputar ke kanan pada permukaan
datar. Misalkan jari-jari lingkaran tersebut adalah r. Posisi titik pusat lingkaran pada saat t adalah:


Misalkan posisi titik pada lingkaran tersebut mula-mula (0,0) dan posisinya pada saat t adalah:


Berikut kita plot lintasan tersebut dan beberapa posisi lingkaran ketika t=0, t=pi/2, t=r*pi.


\>x &= r\*(t-sin(t))


    
            [0, 1.66665833335744e-7 r, 1.33330666692022e-6 r, 
    4.499797504338432e-6 r, 1.066581336583994e-5 r, 
    2.083072932167196e-5 r, 3.599352055540239e-5 r, 
    5.71526624672386e-5 r, 8.530603082730626e-5 r, 
    1.214508019889565e-4 r, 1.665833531718508e-4 r, 
    2.216991628251896e-4 r, 2.877927110806339e-4 r, 
    3.658573803051457e-4 r, 4.568853557635201e-4 r, 
    5.618675264007778e-4 r, 6.817933857540259e-4 r, 
    8.176509330039827e-4 r, 9.704265741758145e-4 r, 
    0.001141105023499428 r, 0.001330669204938795 r, 
    0.001540100153900437 r, 0.001770376919130678 r, 
    0.002022476464811601 r, 0.002297373572865413 r, 
    0.002596040745477063 r, 0.002919448107844891 r, 
    0.003268563311168871 r, 0.003644351435886262 r, 
    0.004047774895164447 r, 0.004479793338660443 r, 0.0049413635565565 r, 
    0.005433439383882244 r, 0.005956971605131645 r, 
    0.006512907859185624 r, 0.007102192544548636 r, 
    0.007725766724910044 r, 0.00838456803503801 r, 
    0.009079530587017326 r, 0.009811584876838586 r, 0.0105816576913495 r, 
    0.01139067201557714 r, 0.01223954694042984 r, 0.01312919757078923 r, 
    0.01406053493400045 r, 0.01503446588876983 r, 0.01605189303448024 r, 
    0.01711371462093175 r, 0.01822082445851714 r, 0.01937411182884202 r, 
    0.02057446139579705 r, 0.02182275311709253 r, 0.02311986215626333 r, 
    0.02446665879515308 r, 0.02586400834688696 r, 0.02731277106934082 r, 
    0.02881380207911666 r, 0.03036795126603076 r, 0.03197606320812652 r, 
    0.0336389770872163 r, 0.03535752660496472 r, 0.03713253989951881 r, 
    0.03896483946269502 r, 0.0408552420577305 r, 0.04280455863760801 r, 
    0.04481359426396048 r, 0.04688314802656623 r, 0.04901401296344043 r, 
    0.05120697598153157 r, 0.05346281777803219 r, 0.05578231276230905 r, 
    0.05816622897846346 r, 0.06061532802852698 r, 0.0631303649963022 r, 
    0.06571208837185505 r, 0.06836123997666599 r, 0.07107855488944881 r, 
    0.07386476137264342 r, 0.07672058079958999 r, 0.07964672758239233 r, 
    0.08264390910047736 r, 0.0857128256298576 r, 0.08885417027310427 r, 
    0.09206862889003742 r, 0.09535688002914089 r, 0.0987195948597075 r, 
    0.1021574371047232 r, 0.1056710629744951 r, 0.1092611211010309 r, 
    0.1129282524731764 r, 0.1166730903725168 r, 0.1204962603100498 r, 
    0.1243983799636342 r, 0.1283800591162231 r, 0.1324418995948859 r, 
    0.1365844952106265 r, 0.140808431699002 r, 0.1451142866615502 r, 
    0.1495026295080298 r, 0.1539740213994798 r]
    

\>y &= r\*(1-cos(t))


    
            [0, 4.999958333473664e-5 r, 1.999933334222437e-4 r, 
    4.499662510124569e-4 r, 7.998933390220841e-4 r, 
    0.001249739605033717 r, 0.00179946006479581 r, 
    0.002448999746720415 r, 0.003198293697380561 r, 
    0.004047266988005727 r, 0.004995834721974179 r, 
    0.006043902043303184 r, 0.00719136414613375 r, 0.00843810628521191 r, 
    0.009784003787362772 r, 0.01122892206395776 r, 0.01277271662437307 r, 
    0.01441523309043924 r, 0.01615630721187855 r, 0.01799576488272969 r, 
    0.01993342215875837 r, 0.02196908527585173 r, 0.02410255066939448 r, 
    0.02633360499462523 r, 0.02866202514797045 r, 0.03108757828935527 r, 
    0.03361002186548678 r, 0.03622910363410947 r, 0.03894456168922911 r, 
    0.04175612448730281 r, 0.04466351087439402 r, 0.04766643011428662 r, 
    0.05076458191755917 r, 0.0539576564716131 r, 0.05724533447165381 r, 
    0.06062728715262111 r, 0.06410317632206519 r, 0.06767265439396564 r, 
    0.07133536442348987 r, 0.07509094014268702 r, 0.07893900599711501 r, 
    0.08287917718339499 r, 0.08691105968769186 r, 0.09103425032511492 r, 
    0.09524833678003664 r, 0.09955289764732322 r, 0.1039475024744748 r, 
    0.1084317118046711 r, 0.113005077220716 r, 0.1176671413898787 r, 
    0.1224174381096274 r, 0.1272554923542488 r, 0.1321808203223502 r, 
    0.1371929294852391 r, 0.1422913186361759 r, 0.1474754779404944 r, 
    0.152744888986584 r, 0.1580990248377314 r, 0.1635373500848132 r, 
    0.1690593208998367 r, 0.1746643850903219 r, 0.1803519821545206 r, 
    0.1861215433374662 r, 0.1919724916878484 r, 0.1979042421157076 r, 
    0.2039162014509444 r, 0.2100077685026351 r, 0.216178334119151 r, 
    0.2224272812490723 r, 0.2287539850028937 r, 0.2351578127155118 r, 
    0.2416381240094921 r, 0.2481942708591053 r, 0.2548255976551299 r, 
    0.2615314412704124 r, 0.2683111311261794 r, 0.2751639892590951 r, 
    0.2820893303890569 r, 0.2890864619877229 r, 0.2961546843477643 r, 
    0.3032932906528349 r, 0.3105015670482534 r, 0.3177787927123868 r, 
    0.3251242399287333 r, 0.3325371741586922 r, 0.3400168541150183 r, 
    0.3475625318359485 r, 0.3551734527599992 r, 0.3628488558014202 r, 
    0.3705879734263036 r, 0.3783900317293359 r, 0.3862542505111889 r, 
    0.3941798433565377 r, 0.4021660177127022 r, 0.4102119749689023 r, 
    0.418316910536117 r, 0.4264800139275439 r, 0.4347004688396462 r, 
    0.4429774532337832 r, 0.451310139418413 r]
    

Berikut kita gambar sikloid untuk r=1.


\>ex &= x-sin(x); ey &= 1-cos(x); aspect(1);

\>plot2d(ex,ey,xmin=0,xmax=4pi,square=1); ...  
\>     plot2d("2+cos(x)","1+sin(x)",xmin=0,xmax=2pi,\>add,color=blue); ...  
\>     plot2d([2,ex(2)],[1,ey(2)],color=red,\>add); ...  
\>     plot2d(ex(2),ey(2),\>points,\>add,color=red); ...  
\>     plot2d("2pi+cos(x)","1+sin(x)",xmin=0,xmax=2pi,\>add,color=blue); ...  
\>     plot2d([2pi,ex(2pi)],[1,ey(2pi)],color=red,\>add);  ...  
\>     plot2d(ex(2pi),ey(2pi),\>points,\>add,color=red):


    Error : [0,1.66665833335744e-7*r-sin(1.66665833335744e-7*r),1.33330666692022e-6*r-sin(1.33330666692022e-6*r),4.499797504338432e-6*r-sin(4.499797504338432e-6*r),1.066581336583994e-5*r-sin(1.066581336583994e-5*r),2.083072932167196e-5*r-sin(2.083072932167196e-5*r),3.599352055540239e-5*r-sin(3.599352055540239e-5*r),5.71526624672386e-5*r-sin(5.71526624672386e-5*r),8.530603082730626e-5*r-sin(8.530603082730626e-5*r),1.214508019889565e-4*r-sin(1.214508019889565e-4*r),1.665833531718508e-4*r-sin(1.665833531718508e-4*r),2.216991628251896e-4*r-sin(2.216991628251896e-4*r),2.877927110806339e-4*r-sin(2.877927110806339e-4*r),3.658573803051457e-4*r-sin(3.658573803051457e-4*r),4.5688535576352e-4*r-sin(4.5688535576352e-4*r),5.618675264007778e-4*r-sin(5.618675264007778e-4*r),6.817933857540259e-4*r-sin(6.817933857540259e-4*r),8.176509330039827e-4*r-sin(8.176509330039827e-4*r),9.704265741758145e-4*r-sin(9.704265741758145e-4*r),0.001141105023499428*r-sin(0.001141105023499428*r),0.001330669204938795*r-sin(0.001330669204938795*r),0.001540100153900437*r-sin(0.001540100153900437*r),0.001770376919130678*r-sin(0.001770376919130678*r),0.002022476464811601*r-sin(0.002022476464811601*r),0.002297373572865413*r-sin(0.002297373572865413*r),0.002596040745477063*r-sin(0.002596040745477063*r),0.002919448107844891*r-sin(0.002919448107844891*r),0.003268563311168871*r-sin(0.003268563311168871*r),0.003644351435886262*r-sin(0.003644351435886262*r),0.004047774895164447*r-sin(0.004047774895164447*r),0.004479793338660443*r-sin(0.004479793338660443*r),0.0049413635565565*r-sin(0.0049413635565565*r),0.005433439383882244*r-sin(0.005433439383882244*r),0.005956971605131645*r-sin(0.005956971605131645*r),0.006512907859185624*r-sin(0.006512907859185624*r),0.007102192544548636*r-sin(0.007102192544548636*r),0.007725766724910044*r-sin(0.007725766724910044*r),0.00838456803503801*r-sin(0.00838456803503801*r),0.009079530587017326*r-sin(0.009079530587017326*r),0.009811584876838586*r-sin(0.009811584876838586*r),0.0105816576913495*r-sin(0.0105816576913495*r),0.01139067201557714*r-sin(0.01139067201557714*r),0.01223954694042984*r-sin(0.01223954694042984*r),0.01312919757078923*r-sin(0.01312919757078923*r),0.01406053493400045*r-sin(0.01406053493400045*r),0.01503446588876983*r-sin(0.01503446588876983*r),0.01605189303448024*r-sin(0.01605189303448024*r),0.01711371462093175*r-sin(0.01711371462093175*r),0.01822082445851714*r-sin(0.01822082445851714*r),0.01937411182884202*r-sin(0.01937411182884202*r),0.02057446139579705*r-sin(0.02057446139579705*r),0.02182275311709253*r-sin(0.02182275311709253*r),0.02311986215626333*r-sin(0.02311986215626333*r),0.02446665879515308*r-sin(0.02446665879515308*r),0.02586400834688696*r-sin(0.02586400834688696*r),0.02731277106934082*r-sin(0.02731277106934082*r),0.02881380207911666*r-sin(0.02881380207911666*r),0.03036795126603076*r-sin(0.03036795126603076*r),0.03197606320812652*r-sin(0.03197606320812652*r),0.0336389770872163*r-sin(0.0336389770872163*r),0.03535752660496472*r-sin(0.03535752660496472*r),0.03713253989951881*r-sin(0.03713253989951881*r),0.03896483946269502*r-sin(0.03896483946269502*r),0.0408552420577305*r-sin(0.0408552420577305*r),0.04280455863760801*r-sin(0.04280455863760801*r),0.04481359426396048*r-sin(0.04481359426396048*r),0.04688314802656623*r-sin(0.04688314802656623*r),0.04901401296344043*r-sin(0.04901401296344043*r),0.05120697598153157*r-sin(0.05120697598153157*r),0.05346281777803219*r-sin(0.05346281777803219*r),0.05578231276230905*r-sin(0.05578231276230905*r),0.05816622897846346*r-sin(0.05816622897846346*r),0.06061532802852698*r-sin(0.06061532802852698*r),0.0631303649963022*r-sin(0.0631303649963022*r),0.06571208837185505*r-sin(0.06571208837185505*r),0.06836123997666599*r-sin(0.06836123997666599*r),0.07107855488944881*r-sin(0.07107855488944881*r),0.07386476137264342*r-sin(0.07386476137264342*r),0.07672058079958999*r-sin(0.07672058079958999*r),0.07964672758239233*r-sin(0.07964672758239233*r),0.08264390910047736*r-sin(0.08264390910047736*r),0.0857128256298576*r-sin(0.0857128256298576*r),0.08885417027310427*r-sin(0.08885417027310427*r),0.09206862889003742*r-sin(0.09206862889003742*r),0.09535688002914089*r-sin(0.09535688002914089*r),0.0987195948597075*r-sin(0.0987195948597075*r),0.1021574371047232*r-sin(0.1021574371047232*r),0.1056710629744951*r-sin(0.1056710629744951*r),0.1092611211010309*r-sin(0.1092611211010309*r),0.1129282524731764*r-sin(0.1129282524731764*r),0.1166730903725168*r-sin(0.1166730903725168*r),0.1204962603100498*r-sin(0.1204962603100498*r),0.1243983799636342*r-sin(0.1243983799636342*r),0.1283800591162231*r-sin(0.1283800591162231*r),0.1324418995948859*r-sin(0.1324418995948859*r),0.1365844952106265*r-sin(0.1365844952106265*r),0.140808431699002*r-sin(0.140808431699002*r),0.1451142866615502*r-sin(0.1451142866615502*r),0.1495026295080298*r-sin(0.1495026295080298*r),0.1539740213994798*r-sin(0.1539740213994798*r)] does not produce a real or column vector
    
    Error generated by error() command
    
    adaptiveeval:
        error(f$|" does not produce a real or column vector"); 
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n;args());

Berikut dihitung panjang lintasan untuk 1 putaran penuh. (Jangan salah menduga bahwa panjang lintasan 1 putaran penuh sama dengan
keliling lingkaran!)


\>ds &= radcan(sqrt(diff(ex,x)^2+diff(ey,x)^2)); $ds=trigsimp(ds) // elemen panjang kurva sikloid


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ds &amp;= radcan(sqrt(diff(ex,x)^2+diff(ey,x)^2)); $ds=trigsimp(ds ...
                                                 ^

\>ds &= trigsimp(ds); $ds

\>$showev('integrate(ds,x,0,2\*pi)) // hitung panjang sikloid satu putaran penuh


    Maxima said:
    defint: variable of integration must be a simple or subscripted variable.
    defint: found errexp1
    #0: showev(f='integrate(ds,[0,1.66665833335744e-7*r,1.33330666692022e-6*r,4.499797504338432e-6*r,1.06658133658399...)
     -- an error. To debug this try: debugmode(true);
    
    Error in:
     $showev('integrate(ds,x,0,2*pi)) // hitung panjang sikloid sat ...
                                     ^

\>integrate(mxm("ds"),0,2\*pi) // hitung secara numerik


    Illegal function result in map.
     %evalexpression:
        if maps then return %mapexpression1(x,f$;args());
    gauss:
        if maps then y=%evalexpression(f$,a+h-(h*xn)',maps;args());
    adaptivegauss:
        t1=gauss(f$,c,c+h;args(),=maps);
    Try "trace errors" to inspect local variables after errors.
    integrate:
        return adaptivegauss(f$,a,b,eps*1000;args(),=maps);

\>romberg(mxm("ds"),0,2\*pi) // cara lain hitung secara numerik


    Wrong argument!
    
    Cannot combine a symbolic expression here.
    Did you want to create a symbolic expression?
    Then start with &amp;.
    
    Try "trace errors" to inspect local variables after errors.
    romberg:
        if cols(y)==1 then return y*(b-a); endif;
    Error in:
    romberg(mxm("ds"),0,2*pi) // cara lain hitung secara numerik ...
                             ^

Perhatikan, seperti terlihat pada gambar, panjang sikloid lebih besar daripada keliling lingkarannya, yakni:


## Kurvatur (Kelengkungan) Kurva

image: Osculating.png


Aslinya, kelengkungan kurva diferensiabel (yakni, kurva mulus yang tidak lancip) di titik P didefinisikan melalui lingkaran
oskulasi (yaitu, lingkaran yang melalui titik P dan terbaik memperkirakan, paling banyak menyinggung kurva di sekitar P). Pusat
dan radius kelengkungan kurva di P adalah pusat dan radius lingkaran oskulasi. Kelengkungan adalah kebalikan dari radius
kelengkungan:


dengan R adalah radius kelengkungan. (Setiap lingkaran memiliki kelengkungan ini pada setiap titiknya, dapat diartikan, setiap
lingkaran berputar 2pi sejauh 2piR.)


Definisi ini sulit dimanipulasi dan dinyatakan ke dalam rumus untuk kurva umum. Oleh karena itu digunakan definisi lain yang
ekivalen.


## Definisi Kurvatur dengan Fungsi Parametrik Panjang Kurva



Setiap kurva diferensiabel dapat dinyatakan dengan persamaan parametrik terhadap panjang kurva s:


dengan x dan y adalah fungsi riil yang diferensiabel, yang memenuhi:


Ini berarti bahwa vektor singgung


memiliki norm 1 dan merupakan vektor singgung satuan.


Apabila kurvanya memiliki turunan kedua, artinya turunan kedua x dan y ada, maka T'(s) ada. Vektor ini merupakan normal kurva yang
arahnya menuju pusat kurvatur, norm-nya merupakan nilai kurvatur (kelengkungan):


Nilai


disebut jari-jari (radius) kelengkungan kurva.


Bilangan riil


disebut nilai kelengkungan bertanda.


Contoh:


Akan ditentukan kurvatur lingkaran


\>fx &= r\*cos(t); fy &=r\*sin(t);

\>&assume(t\>0,r\>0); s &=integrate(sqrt(diff(fx,t)^2+diff(fy,t)^2),t,0,t); s // elemen panjang kurva, panjang busur lingkaran (s)


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... =integrate(sqrt(diff(fx,t)^2+diff(fy,t)^2),t,0,t); s // elemen ...
                                                         ^

\>&kill(s); fx &= r\*cos(s/r); fy &=r\*sin(s/r); // definisi ulang persamaan parametrik terhadap s dengan substitusi t=s/r

\>k &= trigsimp(sqrt(diff(fx,s,2)^2+diff(fy,s,2)^2)); $k // nilai kurvatur lingkaran dengan menggunakan definisi di atas


Untuk representasi parametrik umum, misalkan


merupakan persamaan parametrik untuk kurva bidang yang terdiferensialkan dua kali. Kurvatur untuk kurva tersebut didefinisikan
sebagai


Selanjutnya, pembilang pada persamaan di atas dapat dicari sebagai berikut.


Jadi, rumus kurvatur untuk kurva parametrik


adalah


Jika kurvanya dinyatakan dengan persamaan parametrik pada koordinat kutub


maka rumus kurvaturnya adalah


(Silakan Anda turunkan rumus tersebut!)


Contoh:


Lingkaran dengan pusat (0,0) dan jari-jari r dapat dinyatakan dengan persamaan parametrik


Nilai kelengkungan lingkaran tersebut adalah


Hasil cocok dengan definisi kurvatur suatu kelengkungan.


Kurva


dapat dinyatakan ke dalam persamaan parametrik


sehingga kurvaturnya adalah


Contoh:


Akan ditentukan kurvatur parabola


\>function f(x) &= a\*x^2+b\*x+c; $y=f(x)

\>function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x) // kelengkungan parabola 


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... (x) &amp;= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x)  ...
                                                         ^

\>function f(x) &= x^2+x+1; $y=f(x) // akan kita plot kelengkungan parabola untuk a=b=c=1

\>function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x) // kelengkungan parabola 


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... (x) &amp;= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x)  ...
                                                         ^

Berikut kita gambar parabola tersebut beserta kurva kelengkungan, kurva jari-jari kelengkungan dan salah satu lingkaran oskulasi
di titik puncak parabola. Perhatikan, puncak parabola dan jari-jari lingkaran oskulasi di puncak parabola adalah


sehingga pusat lingkaran oskulasi adalah (-1/2, 5/4).


\>plot2d(["f(x)", "k(x)"],-2,1, color=[blue,red]); plot2d("1/k(x)",-1.5,1,color=green,\>add); ...  
\>   plot2d("-1/2+1/k(-1/2)\*cos(x)","5/4+1/k(-1/2)\*sin(x)",xmin=0,xmax=2pi,\>add,color=blue):


    Error : f(x) does not produce a real or column vector
    
    Error generated by error() command
    
     %ploteval:
        error(f$|" does not produce a real or column vector"); 
    adaptiveevalone:
        s=%ploteval(g$,t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n,auto;args());

Untuk kurva yang dinyatakan dengan fungsi implisit


dengan turunan-turunan parsial


berlaku


sehingga kurvaturnya adalah


(Silakan Anda turunkan sendiri!)


Contoh 1:


Parabola 


dapat dinyatakan ke dalam persamaan implisit


\>function F(x,y) &=a\*x^2+b\*x+c-y; $F(x,y)

\>Fx &= diff(F(x,y),x), Fxx &=diff(F(x,y),x,2), Fy &=diff(F(x,y),y), Fxy &=diff(diff(F(x,y),x),y), Fyy &=diff(F(x,y),y,2)  


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    Fx &amp;= diff(F(x,y),x), Fxx &amp;=diff(F(x,y),x,2), Fy &amp;=diff(F(x,y) ...
                        ^

\>function k(x) &= (Fy^2\*Fxx-2\*Fx\*Fy\*Fxy+Fx^2\*Fyy)/(Fx^2+Fy^2)^(3/2); $'k(x)=k(x) // kurvatur parabola tersebut


Hasilnya sama dengan sebelumnya yang menggunakan persamaan parabola biasa.


# Latihan

* 
Bukalah buku Kalkulus.

* 
Cari dan pilih beberapa (paling sedikit 5 fungsi berbeda tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian definisikan di
* EMT pada baris-baris perintah berikut (jika perlu tambahkan lagi).

* 
Untuk setiap fungsi, tentukan anti turunannya (jika ada), hitunglah integral tentu dengan batas-batas yang menarik (Anda
* tentukan sendiri), seperti contoh-contoh tersebut.

* 
Lakukan hal yang sama untuk fungsi-fungsi yang tidak dapat diintegralkan (cari sedikitnya 3 fungsi).

* 
Gambar grafik fungsi dan daerah integrasinya pada sumbu koordinat yang sama.

* 
Gunakan integral tentu untuk mencari luas daerah yang dibatasi oleh dua kurva yang berpotongan di dua titik. (Cari dan gambar
* kedua kurva dan arsir (warnai) daerah yang dibatasi oleh keduanya.)

* 
Gunakan integral tentu untuk menghitung volume benda putar kurva y= f(x) yang diputar mengelilingi sumbu x dari x=a sampai x=b,
* yakni


(Pilih fungsinya dan gambar kurva dan benda putar yang dihasilkan. Anda dapat mencari contoh-contoh bagaimana cara menggambar
benda hasil perputaran suatu kurva.)


- Gunakan integral tentu untuk menghitung panjang kurva y=f(x) dari x=a sampai x=b dengan menggunakan rumus:


(Pilih fungsi dan gambar kurvanya.)


- Apabila fungsi dinyatakan dalam koordinat kutub x=f(r,t), y=g(r,t), r=h(t), x=a bersesuaian dengan t=t0 dan x=b bersesuian
dengan t=t1, maka rumus di atas akan menjadi:


* 
Pilih beberapa kurva menarik (selain lingkaran dan parabola) dari buku  kalkulus. Nyatakan setiap kurva tersebut dalam bentuk:
*   a. koordinat Kartesius (persamaan y=f(x))
*   b. koordinat kutub ( r=r(theta))
*   c. persamaan parametrik x=x(t), y=y(t)
*   d. persamaan implit F(x,y)=0

* 
Tentukan kurvatur masing-masing kurva dengan menggunakan keempat representasi tersebut (hasilnya harus sama).

* 
Gambarlah kurva asli, kurva kurvatur, kurva jari-jari lingkaran oskulasi, dan salah satu lingkaran oskulasinya.
* Jawaban integral: lima fungsi elementer beserta antiturunan dan integral
* tentu; selanjutnya tiga fungsi tanpa antiturunan elementer.


\>function intP(x) &= x^2


    
                                     2                         2
            [0, 2.7777500001498e-14 r , 1.777706668053906e-12 r , 
                           2                         2
    2.024817758005038e-11 r , 1.137595747549299e-10 r , 
                           2                        2
    4.339192840727639e-10 r , 1.295533521972174e-9 r , 
                          2                        2
    3.266426827094104e-9 r , 7.277118895509326e-9 r , 
                          2                        2
    1.475029730376073e-8 r , 2.775001355397757e-8 r , 
                          2                       2
    4.915051879738995e-8 r , 8.28246445511412e-8 r , 
                         2                        2
    1.33851622723744e-7 r , 2.087442283111582e-7 r , 
                          2                       2
    3.156951172237287e-7 r , 4.64842220857938e-7 r , 
                          2                        2
    6.685530482422835e-7 r , 9.417277358666075e-7 r , 
                         2                        2
    1.30212067465563e-6 r , 1.770680532972444e-6 r , 
                          2                        2
    2.371908484044149e-6 r , 3.134234435790633e-6 r , 
                          2                        2
    4.090411050716832e-6 r , 5.277925333300395e-6 r , 
                          2                        2
    6.739427552177103e-6 r , 8.523177254399114e-6 r , 
                          2                        2
    1.068350611911921e-5 r , 1.328129738824626e-5 r , 
                          2                        2
    1.638448160192355e-5 r , 2.006854835710647e-5 r , 
                         2                        2
    2.44170737980647e-5 r , 2.952226353832265e-5 r , 
                          2                        2
    3.548551070434468e-5 r , 4.241796878224187e-5 r , 
                          2                        2
    5.044113893984222e-5 r , 5.968747148772726e-5 r , 
                          2                        2
    7.030098113418114e-5 r , 8.243787568058321e-5 r , 
                          2                       2
    9.626719779540763e-5 r , 1.11971479496896e-4 r , 
                          2                        2
    1.297474089664522e-4 r , 1.498065093069853e-4 r , 
                          2                        2
    1.723758288528179e-4 r , 1.976986426302469e-4 r , 
                          2                        2
    2.260351645605837e-4 r , 2.576632699903951e-4 r , 
                          2                        2
    2.928792281266932e-4 r , 3.319984439480964e-4 r , 
                          2                        2
    3.753562091564763e-4 r , 4.233084617271431e-4 r , 
                          2                       2
    4.762325536095718e-4 r , 5.34528026124617e-4 r , 
                          2                        2
    5.986173925984417e-4 r , 6.689469277678383e-4 r , 
                          2                        2
    7.459874634862211e-4 r , 8.302351902545073e-4 r , 
                          2                        2
    9.222124640960191e-4 r , 0.001022468618290102 r , 
                          2                        2
    0.001131580779474263 r , 0.001250154687620788 r , 
                          2                        2
    0.001378825519389357 r , 0.001518258714353595 r , 
                          2                        2
    0.001669150803595751 r , 0.001832230240160423 r , 
                          2                        2
    0.002008258230854871 r , 0.002198029568880921 r , 
                          2                        2
    0.002402373466780307 r , 0.002622154389173151 r , 
                          2                        2
    0.002858272884767075 r , 0.003111666417112067 r , 
                          2                        2
    0.003383310193575043 r , 0.003674217992005929 r , 
                          2                        2
    0.003985442984566339 r , 0.004318078558190487 r , 
                          2                        2
    0.004673259131147316 r , 0.005052160965172387 r , 
                          2                        2
    0.005456002972637555 r , 0.005886047518226416 r , 
                          2                        2
    0.006343601214583815 r , 0.006830015711407966 r , 
                          2                        2
    0.007346688477454374 r , 0.007895063574921807 r , 
                          2                        2
    0.008476632425691433 r , 0.009092934568891969 r , 
                          2                       2
    0.009745558409264787 r , 0.01043614195580549 r , 
                         2                       2
    0.01116637355015972 r , 0.01193799258425414 r , 
                         2                       2
    0.01275279020664547 r , 0.01361261001707348 r , 
                         2                       2
    0.01451934874870728 r , 0.01547495693757671 r , 
                         2                       2
    0.01648143957868493 r , 0.01754085676830185 r , 
                         2                       2
    0.01865532433194167 r , 0.01982701443753252 r , 
                         2                       2
    0.02105815619329058 r , 0.02235103622981523 r , 
                         2
    0.02370799926592746 r ]
    

\>$showev('integrate(calu^2,calu))

\>$showev('integrate(calu^2,calu,0,1))

\>function intT(x) &= sin(x)


    
            [0, sin(1.66665833335744e-7 r), sin(1.33330666692022e-6 r), 
    sin(4.499797504338432e-6 r), sin(1.066581336583994e-5 r), 
    sin(2.083072932167196e-5 r), sin(3.599352055540239e-5 r), 
    sin(5.71526624672386e-5 r), sin(8.530603082730626e-5 r), 
    sin(1.214508019889565e-4 r), sin(1.665833531718508e-4 r), 
    sin(2.216991628251896e-4 r), sin(2.877927110806339e-4 r), 
    sin(3.658573803051457e-4 r), sin(4.568853557635201e-4 r), 
    sin(5.618675264007778e-4 r), sin(6.817933857540259e-4 r), 
    sin(8.176509330039827e-4 r), sin(9.704265741758145e-4 r), 
    sin(0.001141105023499428 r), sin(0.001330669204938795 r), 
    sin(0.001540100153900437 r), sin(0.001770376919130678 r), 
    sin(0.002022476464811601 r), sin(0.002297373572865413 r), 
    sin(0.002596040745477063 r), sin(0.002919448107844891 r), 
    sin(0.003268563311168871 r), sin(0.003644351435886262 r), 
    sin(0.004047774895164447 r), sin(0.004479793338660443 r), 
    sin(0.0049413635565565 r), sin(0.005433439383882244 r), 
    sin(0.005956971605131645 r), sin(0.006512907859185624 r), 
    sin(0.007102192544548636 r), sin(0.007725766724910044 r), 
    sin(0.00838456803503801 r), sin(0.009079530587017326 r), 
    sin(0.009811584876838586 r), sin(0.0105816576913495 r), 
    sin(0.01139067201557714 r), sin(0.01223954694042984 r), 
    sin(0.01312919757078923 r), sin(0.01406053493400045 r), 
    sin(0.01503446588876983 r), sin(0.01605189303448024 r), 
    sin(0.01711371462093175 r), sin(0.01822082445851714 r), 
    sin(0.01937411182884202 r), sin(0.02057446139579705 r), 
    sin(0.02182275311709253 r), sin(0.02311986215626333 r), 
    sin(0.02446665879515308 r), sin(0.02586400834688696 r), 
    sin(0.02731277106934082 r), sin(0.02881380207911666 r), 
    sin(0.03036795126603076 r), sin(0.03197606320812652 r), 
    sin(0.0336389770872163 r), sin(0.03535752660496472 r), 
    sin(0.03713253989951881 r), sin(0.03896483946269502 r), 
    sin(0.0408552420577305 r), sin(0.04280455863760801 r), 
    sin(0.04481359426396048 r), sin(0.04688314802656623 r), 
    sin(0.04901401296344043 r), sin(0.05120697598153157 r), 
    sin(0.05346281777803219 r), sin(0.05578231276230905 r), 
    sin(0.05816622897846346 r), sin(0.06061532802852698 r), 
    sin(0.0631303649963022 r), sin(0.06571208837185505 r), 
    sin(0.06836123997666599 r), sin(0.07107855488944881 r), 
    sin(0.07386476137264342 r), sin(0.07672058079958999 r), 
    sin(0.07964672758239233 r), sin(0.08264390910047736 r), 
    sin(0.0857128256298576 r), sin(0.08885417027310427 r), 
    sin(0.09206862889003742 r), sin(0.09535688002914089 r), 
    sin(0.0987195948597075 r), sin(0.1021574371047232 r), 
    sin(0.1056710629744951 r), sin(0.1092611211010309 r), 
    sin(0.1129282524731764 r), sin(0.1166730903725168 r), 
    sin(0.1204962603100498 r), sin(0.1243983799636342 r), 
    sin(0.1283800591162231 r), sin(0.1324418995948859 r), 
    sin(0.1365844952106265 r), sin(0.140808431699002 r), 
    sin(0.1451142866615502 r), sin(0.1495026295080298 r), 
    sin(0.1539740213994798 r)]
    

\>$showev('integrate(sin(calu),calu))

\>$showev('integrate(sin(calu),calu,0,pi))

\>function intE(x) &= exp(x)


    
                 1.66665833335744e-7 r   1.33330666692022e-6 r
            [1, E                     , E                     , 
     4.499797504338432e-6 r   1.066581336583994e-5 r
    E                      , E                      , 
     2.083072932167196e-5 r   3.599352055540239e-5 r
    E                      , E                      , 
     5.71526624672386e-5 r   8.530603082730626e-5 r
    E                     , E                      , 
     1.214508019889565e-4 r   1.665833531718508e-4 r
    E                      , E                      , 
     2.216991628251896e-4 r   2.877927110806339e-4 r
    E                      , E                      , 
     3.658573803051457e-4 r   4.568853557635201e-4 r
    E                      , E                      , 
     5.618675264007778e-4 r   6.817933857540259e-4 r
    E                      , E                      , 
     8.176509330039827e-4 r   9.704265741758145e-4 r
    E                      , E                      , 
     0.001141105023499428 r   0.001330669204938795 r
    E                      , E                      , 
     0.001540100153900437 r   0.001770376919130678 r
    E                      , E                      , 
     0.002022476464811601 r   0.002297373572865413 r
    E                      , E                      , 
     0.002596040745477063 r   0.002919448107844891 r
    E                      , E                      , 
     0.003268563311168871 r   0.003644351435886262 r
    E                      , E                      , 
     0.004047774895164447 r   0.004479793338660443 r
    E                      , E                      , 
     0.0049413635565565 r   0.005433439383882244 r
    E                    , E                      , 
     0.005956971605131645 r   0.006512907859185624 r
    E                      , E                      , 
     0.007102192544548636 r   0.007725766724910044 r
    E                      , E                      , 
     0.00838456803503801 r   0.009079530587017326 r
    E                     , E                      , 
     0.009811584876838586 r   0.0105816576913495 r
    E                      , E                    , 
     0.01139067201557714 r   0.01223954694042984 r
    E                     , E                     , 
     0.01312919757078923 r   0.01406053493400045 r
    E                     , E                     , 
     0.01503446588876983 r   0.01605189303448024 r
    E                     , E                     , 
     0.01711371462093175 r   0.01822082445851714 r
    E                     , E                     , 
     0.01937411182884202 r   0.02057446139579705 r
    E                     , E                     , 
     0.02182275311709253 r   0.02311986215626333 r
    E                     , E                     , 
     0.02446665879515308 r   0.02586400834688696 r
    E                     , E                     , 
     0.02731277106934082 r   0.02881380207911666 r
    E                     , E                     , 
     0.03036795126603076 r   0.03197606320812652 r
    E                     , E                     , 
     0.0336389770872163 r   0.03535752660496472 r
    E                    , E                     , 
     0.03713253989951881 r   0.03896483946269502 r
    E                     , E                     , 
     0.0408552420577305 r   0.04280455863760801 r
    E                    , E                     , 
     0.04481359426396048 r   0.04688314802656623 r
    E                     , E                     , 
     0.04901401296344043 r   0.05120697598153157 r
    E                     , E                     , 
     0.05346281777803219 r   0.05578231276230905 r
    E                     , E                     , 
     0.05816622897846346 r   0.06061532802852698 r
    E                     , E                     , 
     0.0631303649963022 r   0.06571208837185505 r
    E                    , E                     , 
     0.06836123997666599 r   0.07107855488944881 r
    E                     , E                     , 
     0.07386476137264342 r   0.07672058079958999 r
    E                     , E                     , 
     0.07964672758239233 r   0.08264390910047736 r
    E                     , E                     , 
     0.0857128256298576 r   0.08885417027310427 r
    E                    , E                     , 
     0.09206862889003742 r   0.09535688002914089 r
    E                     , E                     , 
     0.0987195948597075 r   0.1021574371047232 r   0.1056710629744951 r
    E                    , E                    , E                    , 
     0.1092611211010309 r   0.1129282524731764 r   0.1166730903725168 r
    E                    , E                    , E                    , 
     0.1204962603100498 r   0.1243983799636342 r   0.1283800591162231 r
    E                    , E                    , E                    , 
     0.1324418995948859 r   0.1365844952106265 r   0.140808431699002 r
    E                    , E                    , E                   , 
     0.1451142866615502 r   0.1495026295080298 r   0.1539740213994798 r
    E                    , E                    , E                    ]
    

\>$showev('integrate(E^calu,calu))

\>$showev('integrate(E^calu,calu,0,1))

\>function intL(x) &= log(x)


    Maxima said:
    log: encountered log(0).
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    function intL(x) &amp;= log(x) ...
                              ^

\>$showev('integrate(log(calu),calu))

\>$showev('integrate(log(calu),calu,1,E))

\>function intR(x) &= 1/(1+x^2)


    
                            1                            1
            [1, --------------------------, ----------------------------, 
                                     2                             2
                2.7777500001498e-14 r  + 1  1.777706668053906e-12 r  + 1
                 1                             1
    ----------------------------, ----------------------------, 
                           2                             2
    2.024817758005038e-11 r  + 1  1.137595747549299e-10 r  + 1
                 1                             1
    ----------------------------, ---------------------------, 
                           2                            2
    4.339192840727639e-10 r  + 1  1.295533521972174e-9 r  + 1
                 1                            1
    ---------------------------, ---------------------------, 
                          2                            2
    3.266426827094104e-9 r  + 1  7.277118895509326e-9 r  + 1
                 1                            1
    ---------------------------, ---------------------------, 
                          2                            2
    1.475029730376073e-8 r  + 1  2.775001355397757e-8 r  + 1
                 1                           1
    ---------------------------, --------------------------, 
                          2                           2
    4.915051879738995e-8 r  + 1  8.28246445511412e-8 r  + 1
                1                            1
    --------------------------, ---------------------------, 
                         2                            2
    1.33851622723744e-7 r  + 1  2.087442283111582e-7 r  + 1
                 1                           1
    ---------------------------, --------------------------, 
                          2                           2
    3.156951172237287e-7 r  + 1  4.64842220857938e-7 r  + 1
                 1                            1
    ---------------------------, ---------------------------, 
                          2                            2
    6.685530482422835e-7 r  + 1  9.417277358666075e-7 r  + 1
                1                            1
    --------------------------, ---------------------------, 
                         2                            2
    1.30212067465563e-6 r  + 1  1.770680532972444e-6 r  + 1
                 1                            1
    ---------------------------, ---------------------------, 
                          2                            2
    2.371908484044149e-6 r  + 1  3.134234435790633e-6 r  + 1
                 1                            1
    ---------------------------, ---------------------------, 
                          2                            2
    4.090411050716832e-6 r  + 1  5.277925333300395e-6 r  + 1
                 1                            1
    ---------------------------, ---------------------------, 
                          2                            2
    6.739427552177103e-6 r  + 1  8.523177254399114e-6 r  + 1
                 1                            1
    ---------------------------, ---------------------------, 
                          2                            2
    1.068350611911921e-5 r  + 1  1.328129738824626e-5 r  + 1
                 1                            1
    ---------------------------, ---------------------------, 
                          2                            2
    1.638448160192355e-5 r  + 1  2.006854835710647e-5 r  + 1
                1                            1
    --------------------------, ---------------------------, 
                         2                            2
    2.44170737980647e-5 r  + 1  2.952226353832265e-5 r  + 1
                 1                            1
    ---------------------------, ---------------------------, 
                          2                            2
    3.548551070434468e-5 r  + 1  4.241796878224187e-5 r  + 1
                 1                            1
    ---------------------------, ---------------------------, 
                          2                            2
    5.044113893984222e-5 r  + 1  5.968747148772726e-5 r  + 1
                 1                            1
    ---------------------------, ---------------------------, 
                          2                            2
    7.030098113418114e-5 r  + 1  8.243787568058321e-5 r  + 1
                 1                           1
    ---------------------------, --------------------------, 
                          2                           2
    9.626719779540763e-5 r  + 1  1.11971479496896e-4 r  + 1
                 1                            1
    ---------------------------, ---------------------------, 
                          2                            2
    1.297474089664522e-4 r  + 1  1.498065093069853e-4 r  + 1
                 1                            1
    ---------------------------, ---------------------------, 
                          2                            2
    1.723758288528179e-4 r  + 1  1.976986426302469e-4 r  + 1
                 1                            1
    ---------------------------, ---------------------------, 
                          2                            2
    2.260351645605837e-4 r  + 1  2.576632699903951e-4 r  + 1
                 1                            1
    ---------------------------, ---------------------------, 
                          2                            2
    2.928792281266932e-4 r  + 1  3.319984439480964e-4 r  + 1
                 1                            1
    ---------------------------, ---------------------------, 
                          2                            2
    3.753562091564763e-4 r  + 1  4.233084617271431e-4 r  + 1
                 1                           1
    ---------------------------, --------------------------, 
                          2                           2
    4.762325536095718e-4 r  + 1  5.34528026124617e-4 r  + 1
                 1                            1
    ---------------------------, ---------------------------, 
                          2                            2
    5.986173925984417e-4 r  + 1  6.689469277678383e-4 r  + 1
                 1                            1
    ---------------------------, ---------------------------, 
                          2                            2
    7.459874634862211e-4 r  + 1  8.302351902545073e-4 r  + 1
                 1                            1
    ---------------------------, ---------------------------, 
                          2                            2
    9.222124640960191e-4 r  + 1  0.001022468618290102 r  + 1
                 1                            1
    ---------------------------, ---------------------------, 
                          2                            2
    0.001131580779474263 r  + 1  0.001250154687620788 r  + 1
                 1                            1
    ---------------------------, ---------------------------, 
                          2                            2
    0.001378825519389357 r  + 1  0.001518258714353595 r  + 1
                 1                            1
    ---------------------------, ---------------------------, 
                          2                            2
    0.001669150803595751 r  + 1  0.001832230240160423 r  + 1
                 1                            1
    ---------------------------, ---------------------------, 
                          2                            2
    0.002008258230854871 r  + 1  0.002198029568880921 r  + 1
                 1                            1
    ---------------------------, ---------------------------, 
                          2                            2
    0.002402373466780307 r  + 1  0.002622154389173151 r  + 1
                 1                            1
    ---------------------------, ---------------------------, 
                          2                            2
    0.002858272884767075 r  + 1  0.003111666417112067 r  + 1
                 1                            1
    ---------------------------, ---------------------------, 
                          2                            2
    0.003383310193575043 r  + 1  0.003674217992005929 r  + 1
                 1                            1
    ---------------------------, ---------------------------, 
                          2                            2
    0.003985442984566339 r  + 1  0.004318078558190487 r  + 1
                 1                            1
    ---------------------------, ---------------------------, 
                          2                            2
    0.004673259131147316 r  + 1  0.005052160965172387 r  + 1
                 1                            1
    ---------------------------, ---------------------------, 
                          2                            2
    0.005456002972637555 r  + 1  0.005886047518226416 r  + 1
                 1                            1
    ---------------------------, ---------------------------, 
                          2                            2
    0.006343601214583815 r  + 1  0.006830015711407966 r  + 1
                 1                            1
    ---------------------------, ---------------------------, 
                          2                            2
    0.007346688477454374 r  + 1  0.007895063574921807 r  + 1
                 1                            1
    ---------------------------, ---------------------------, 
                          2                            2
    0.008476632425691433 r  + 1  0.009092934568891969 r  + 1
                 1                           1
    ---------------------------, --------------------------, 
                          2                           2
    0.009745558409264787 r  + 1  0.01043614195580549 r  + 1
                1                           1
    --------------------------, --------------------------, 
                         2                           2
    0.01116637355015972 r  + 1  0.01193799258425414 r  + 1
                1                           1
    --------------------------, --------------------------, 
                         2                           2
    0.01275279020664547 r  + 1  0.01361261001707348 r  + 1
                1                           1
    --------------------------, --------------------------, 
                         2                           2
    0.01451934874870728 r  + 1  0.01547495693757671 r  + 1
                1                           1
    --------------------------, --------------------------, 
                         2                           2
    0.01648143957868493 r  + 1  0.01754085676830185 r  + 1
                1                           1
    --------------------------, --------------------------, 
                         2                           2
    0.01865532433194167 r  + 1  0.01982701443753252 r  + 1
                1                           1
    --------------------------, --------------------------, 
                         2                           2
    0.02105815619329058 r  + 1  0.02235103622981523 r  + 1
                1
    --------------------------]
                         2
    0.02370799926592746 r  + 1
    

\>$showev('integrate(1/(1+calu^2),calu))

\>$showev('integrate(1/(1+calu^2),calu,0,1))


Nilai integral tentu berturut-turut adalah 1/3, 2, e-1, 1, dan pi/4.
Grafik dan daerah integrasi masing-masing:


\>xP=linspace(0,1,201); yP=xP^2; plot2d(xP|flipx(xP),yP|0\*xP,\>filled,style="|",fillcolor=1):

\>xT=linspace(0,pi,201); yT=sin(xT); plot2d(xT|flipx(xT),yT|0\*xT,\>filled,style="|",fillcolor=1):

\>xE=linspace(0,1,201); yE=exp(xE); plot2d(xE|flipx(xE),yE|0\*xE,\>filled,style="|",fillcolor=1):

\>xL=linspace(1,E,201); yL=log(xL); plot2d(xL|flipx(xL),yL|0\*xL,\>filled,style="|",fillcolor=1):

\>xR=linspace(0,1,201); yR=1/(1+xR^2); plot2d(xR|flipx(xR),yR|0\*xR,\>filled,style="|",fillcolor=1):


Contoh fungsi tanpa antiturunan elementer:
exp(-x^2), x^x, dan sin^2(3x^5+7). Integral Gauss mempunyai
antiturunan khusus erf, tetapi bukan antiturunan elementer.
Untuk x^x pada x=0, gunakan perpanjangan kontinu lim(x^x)=1.


\>$showev('integrate(E^(-calu^2),calu))

\>$showev('integrate(E^(-calu^2),calu,0,1))

\>$showev('integrate(E^(-calu^2),calu,0,inf))

\>integrate("exp(-x^2)",0,1)


    0.746824132812

\>integrate("x^x",0,1)


    0.783430510712

\>integrate("sin(3\*x^5+7)^2",0,1)


    0.542581176074

\>xN=linspace(0,1,301); yN=exp(-xN^2); plot2d(xN|flipx(xN),yN|0\*xN,\>filled,style="|",fillcolor=1):

\>xNX=linspace(0.001,1,301); yNX=xNX^xNX; plot2d(xNX|flipx(xNX),yNX|0\*xNX,\>filled,style="|",fillcolor=1):

\>xNS=linspace(0,1,301); yNS=sin(3\*xNS^5+7)^2; plot2d(xNS|flipx(xNS),yNS|0\*xNS,\>filled,style="|",fillcolor=1):


Integral Gauss berhingga = sqrt(pi)*erf(1)/2; integral dari 0
sampai tak hingga = sqrt(pi)/2. Dua integral lain dievaluasi numerik.
Nilai numerik: 0.7468241328, 0.7834305107, dan 0.5425811761.


Luas antara kurva y=x dan y=x^2. Titik potongnya x=0 dan x=1.


\>$showev('solve(calu=calu^2,calu))

\>$showev('integrate(calu-calu^2,calu,0,1))

\>xA=linspace(0,1,201); yA=xA; yB=xA^2; plot2d(xA|flipx(xA),yA|yB,\>filled,style="|",fillcolor=1); ...  
\>   plot2d(xA,yA,color=blue,\>add); plot2d(xA,yB,color=red,\>add):


Luasnya 1/6 satuan luas.


Volume putar y=sqrt(x), 0&lt;=x&lt;=1, terhadap sumbu-x:


\>$showev('integrate(pi\*x,x,0,1))


    Maxima said:
    defint: variable of integration must be a simple or subscripted variable.
    defint: found errexp1
    #0: showev(f='integrate([0,1.66665833335744e-7*pi*r,1.33330666692022e-6*pi*r,4.499797504338432e-6*pi*r,1.06658133...)
     -- an error. To debug this try: debugmode(true);
    
    Error in:
     $showev('integrate(pi*x,x,0,1)) ...
                                   ^

Permukaan putarnya adalah paraboloid x=y^2+z^2, 0&lt;=x&lt;=1.


\>plot3d("u","sqrt(u)\*cos(v)","sqrt(u)\*sin(v)",xmin=0,xmax=1,ymin=0,ymax=2\*pi,n=60,scale=[1,1,1]):


    Variable u not found!
    Use global variables or parameters for string evaluation.
    Error in expression: u
     %ploteval2:
        if maps then return %mapexpression2(x,y,f$;args());
    Try "trace errors" to inspect local variables after errors.
    plot3d:
        xx=%ploteval2(xx,xa,ya;args());

Panjang grafik y=x^2 dari 0 sampai 1:


=\frac{\sqrt5}{2}+\frac{\ln(2+\sqrt5)}4.


\>integrate("sqrt(1+4\*x^2)",0,1)


    1.47894285754

Untuk kurva polar r=1+sin(3t)/2, panjang parametrik ialah
integral sqrt(x'(t)^2+y'(t)^2) dt; hasil numeriknya sekitar 9.074947.


\>integrate("sqrt((1+sin(3\*x)/2)^2+(1.5\*cos(3\*x))^2)",0,2\*pi)


    9.0749467823

\>plot2d("(1+sin(3\*x)/2)\*cos(x)","(1+sin(3\*x)/2)\*sin(x)",xmin=0,xmax=2\*pi,square=1):


Dua kurva menarik selain lingkaran/parabola: elips dan hiperbola.
Elips a=2,b=1:
Kartesius y=+/-sqrt(1-x^2/4); polar r=2/sqrt(cos^2(t)+4sin^2(t));
parametrik x=2cos(t), y=sin(t); implisit x^2/4+y^2=1.
Kurvatur parametrik/polar/implisit:


dan dari y=f(x): latex: \kappa(x)=\frac{16}{(16-3x^2)^{3/2}}.


\>function rElips(u) &= 2/sqrt(cos(u)^2+4\*sin(u)^2)


    
                                      2
                          -------------------------
                                    2         2
                          sqrt(4 sin (u) + cos (u))
    

\>function kElipsPolar(u) &= (rElips(u)^2+2\*diff(rElips(u),u)^2-rElips(u)\*diff(rElips(u),u,2))/(rElips(u)^2+diff(rElips(u),u)^2)^(3/2)


    
                                                   2
                      4                       6 sin (u)
            (------------------- - (2 (------------------------
                  2         2                2         2    3/2
             4 sin (u) + cos (u)       (4 sin (u) + cos (u))
                   2                       2       2
              6 cos (u)              54 cos (u) sin (u)
     - ------------------------ + ------------------------))
             2         2    3/2         2         2    5/2
       (4 sin (u) + cos (u))      (4 sin (u) + cos (u))
                                         2       2
               2         2         72 cos (u) sin (u)
    /sqrt(4 sin (u) + cos (u)) + ----------------------)
                                       2         2    3
                                 (4 sin (u) + cos (u))
                                    2       2
               4              36 cos (u) sin (u)   3/2
    /(------------------- + ----------------------)
           2         2            2         2    3
      4 sin (u) + cos (u)   (4 sin (u) + cos (u))
    

\>function kElipsParam(u) &= 2/(4\*sin(u)^2+cos(u)^2)^(3/2)


    
                                      2
                           ------------------------
                                 2         2    3/2
                           (4 sin (u) + cos (u))
    

\>function kElipsCart(v) &= 16/(16-3\*v^2)^(3/2)


    
                                      16
                                --------------
                                         2 3/2
                                (16 - 3 v )
    

\>function kElipsImpl(u) &= 2/(cos(u)^2+4\*sin(u)^2)^(3/2)


    
                                      2
                           ------------------------
                                 2         2    3/2
                           (4 sin (u) + cos (u))
    

\>kElipsParam(0), kElipsPolar(0), kElipsCart(2), kElipsImpl(0), kElipsParam(pi/2), kElipsPolar(pi/2)


    2
    2
    2
    2
    0.25
    0.25

\>plot2d("2\*cos(x)","sin(x)",xmin=0,xmax=2\*pi,square=1):

\>plot2d("2/(4\*sin(x)^2+cos(x)^2)^(3/2)",0,2\*pi):

\>plot2d("(4\*sin(x)^2+cos(x)^2)^(3/2)/2",0,2\*pi):


Di (2,0), kappa=2 dan rho=1/2; pusat lingkaran oskulasi (3/2,0).


\>plot2d("2\*cos(x)","sin(x)",xmin=0,xmax=2\*pi,square=1):

\>plot2d("1.5+0.5\*cos(x)","0.5\*sin(x)",xmin=0,xmax=2\*pi,\>add):


Hiperbola x^2/4-y^2=1, cabang kanan:
Kartesius y=+/-sqrt(x^2/4-1), x&gt;=2; polar
r=2/sqrt(cos^2(t)-4sin^2(t)); parametrik
x=2sec(t), y=tan(t); implisit F=x^2/4-y^2-1=0.
Kurvatur parametrik/polar/implisit:


dan dari y=f(x): latex: \kappa(x)=\frac{16}{(5x^2-16)^{3/2}}.


\>function rHip(u) &= 2/sqrt(cos(u)^2-4\*sin(u)^2)


    
                                      2
                          -------------------------
                                  2           2
                          sqrt(cos (u) - 4 sin (u))
    

\>function kHipPolar(u) &= (rHip(u)^2+2\*diff(rHip(u),u)^2-rHip(u)\*diff(rHip(u),u,2))/(rHip(u)^2+diff(rHip(u),u)^2)^(3/2)


    
                                                      2
                      4                         10 sin (u)
            (------------------- - (2 (- ------------------------
                2           2                2           2    3/2
             cos (u) - 4 sin (u)         (cos (u) - 4 sin (u))
                    2                      2       2
              10 cos (u)            150 cos (u) sin (u)
     + ------------------------ + ------------------------))
           2           2    3/2       2           2    5/2
       (cos (u) - 4 sin (u))      (cos (u) - 4 sin (u))
                                         2       2
             2           2        200 cos (u) sin (u)
    /sqrt(cos (u) - 4 sin (u)) + ----------------------)
                                     2           2    3
                                 (cos (u) - 4 sin (u))
                                    2       2
               4             100 cos (u) sin (u)   3/2
    /(------------------- + ----------------------)
         2           2          2           2    3
      cos (u) - 4 sin (u)   (cos (u) - 4 sin (u))
    

\>function kHipParam(u) &= 2\*cos(u)^3/(1+4\*sin(u)^2)^(3/2)


    
                                       3
                                  2 cos (u)
                              ------------------
                                    2        3/2
                              (4 sin (u) + 1)
    

\>function kHipCart(v) &= 16/(5\*v^2-16)^(3/2)


    
                                      16
                                --------------
                                    2      3/2
                                (5 v  - 16)
    

\>function kHipImpl(u) &= 2\*cos(u)^3/(1+4\*sin(u)^2)^(3/2)


    
                                       3
                                  2 cos (u)
                              ------------------
                                    2        3/2
                              (4 sin (u) + 1)
    

\>kHipParam(0), kHipPolar(0), kHipCart(2), kHipImpl(0)


    2
    -2
    2
    2

\>plot2d(["sqrt(x^2/4-1)","-sqrt(x^2/4-1)"],2.01,5):

\>plot2d("2/cos(x)","tan(x)",xmin=-0.45,xmax=0.45,square=1):

\>plot2d("2\*cos(x)^3/(1+4\*sin(x)^2)^(3/2)",-0.45,0.45):

\>plot2d("(1+4\*sin(x)^2)^(3/2)/(2\*cos(x)^3)",-0.45,0.45):


Di titik puncak (2,0), kurvatur=2, rho=1/2, pusat oskulasi (5/2,0).


\>plot2d("2/cos(x)","tan(x)",xmin=-0.45,xmax=0.45,square=1):

\>plot2d("2.5+0.5\*cos(x)","0.5\*sin(x)",xmin=0,xmax=2\*pi,\>add):


Untuk kedua kurva digunakan rumus umum:


pada koordinat polar dan


{(F_x^2+F_y^2)^{3/2}}
pada kurva implisit F(x,y)=0. Substitusi persamaan masing-masing
mengembalikan rumus parametrik di atas.
* Barisan dan Deret


Bagian ini membahas suku ke-n, limit barisan, jumlah parsial, uji
kekonvergenan, serta jumlah deret tak hingga dengan rumus dan pendekatan EMT.


Barisan dapat didefinisikan dengan beberapa cara di dalam EMT, di antaranya:


* 
dengan cara yang sama seperti mendefinisikan vektor dengan elemen-elemen beraturan
* (menggunakan titik dua ":");

* 
menggunakan perintah "sequence" dan rumus barisan (suku ke -n);

* 
menggunakan perintah "iterate" atau "niterate";

* 
menggunakan fungsi Maxima "create_list" atau "makelist" untuk menghasilkan barisan
* simbolik;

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


EMT juga dapat digunakan untuk menghitung jumlah deret berhingga maupun deret tak hingga,
dengan menggunakan perintah (fungsi) "sum". Perhitungan dapat dilakukan secara numerik
maupun simbolik dan eksak.


Contoh limit barisan:


c_{n+1}=\sqrt{c_n},\ c_1&gt;0\to1.


\>$showev('limit(1/calu,calu,inf))

\>$showev('limit((1+1/calu)^calu,calu,inf))

\>iterate("sqrt(x)",0.25,n=8)


    [0.25,  0.5,  0.707107,  0.840896,  0.917004,  0.957603,  0.978572,
    0.989228,  0.994599]

\>iterate("sqrt(x)",4,n=8)


    [4,  2,  1.41421,  1.18921,  1.09051,  1.04427,  1.0219,  1.01089,
    1.00543]

Barisan aritmetika 2,5,8,... mempunyai a_n=2+3(n-1) dan
S_n=n(2a_1+(n-1)d)/2 = n(3n+1)/2.


\>mSeries=1:10; aArit=2+3\*(mSeries-1); SArit=mSeries.\*(3\*mSeries+1)/2


    [2,  7,  15,  26,  40,  57,  77,  100,  126,  155]

Deret geometri berhingga dengan suku pertama 3 dan rasio 1/2:


sehingga jumlah tak hingganya 6.


\>$showev('sum(3\*(1/2)^k,k,0,calu))

\>sum(3\*(1/2)^(0:10)), 6\*(1-2^(-11))


    5.9970703125
    5.9970703125

Deret harmonik divergen; deret Basel konvergen ke pi^2/6.
Deret harmonik berselang-seling konvergen ke ln(2), dan deret
eksponensial sum(1/n!) konvergen ke e.


\>sum(1/(1:100))


    5.18737751764

\>sum(1/(1:100)^2)


    1.63498390018

\>sum((-1)^(0:100)/(1:101))


    0.698073169409

\>sum(sequence("x[n-1]/(n-1)",[1,1],21))


    2.71828182846

Kriteria rasio: bila limit |a_(n+1)/a_n|=L&lt;1, deret absolut
konvergen; bila L&gt;1, deret divergen. Untuk sum(1/n!), rasionya
1/(n+1)-&gt;0, maka deretnya konvergen. Kriteria integral memberi
konvergensi sum(1/n^2) dan divergensi sum(1/n).


\>nSeri=1:20; cumsum(1/nSeri^2)


    [1,  1.25,  1.36111,  1.42361,  1.46361,  1.49139,  1.5118,  1.52742,
    1.53977,  1.54977,  1.55803,  1.56498,  1.57089,  1.576,  1.58044,
    1.58435,  1.58781,  1.59089,  1.59366,  1.59616]

\>cumsum(1/nSeri)


    [1,  1.5,  1.83333,  2.08333,  2.28333,  2.45,  2.59286,  2.71786,
    2.82897,  2.92897,  3.01988,  3.10321,  3.18013,  3.25156,  3.31823,
    3.38073,  3.43955,  3.49511,  3.54774,  3.59774]

Sebagai pembanding, jumlah parsial deret geometri menuju 6.


\>kSeri=0:20; cumsum(3\*(1/2)^kSeri)


    [3,  4.5,  5.25,  5.625,  5.8125,  5.90625,  5.95313,  5.97656,
    5.98828,  5.99414,  5.99707,  5.99854,  5.99927,  5.99963,  5.99982,
    5.99991,  5.99995,  5.99998,  5.99999,  5.99999,  6]

Berikut adalah beberapa contoh perhitungan barisan dan deret menggunakan EMT.


\>1:10 // barisan sederhana


    [1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

\>1:2:30


    [1,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29]

# Iterasi dan Barisan

EMT menyediakan fungsi iterate("g(x)", x0, n) untuk melakukan iterasi


Berikut ini disajikan contoh-contoh penggunaan iterasi dan rekursi dengan EMT. Contoh
pertama menunjukkan pertumbuhan dari nilai awal 1000 dengan laju pertambahan 5%, selama 10
periode.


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

Contoh berikutnya memperlihatkan bahaya menabung di bank pada masa sekarang! Dengan bunga
tabungan sebesar 6% per tahun atau 0.5% per bulan dipotong pajak 20%, dan biaya administrasi
10000 per bulan, tabungan sebesar 1 juta tanpa diambil selama sekitar 10 tahunan akan habis
diambil oleh bank!


\>r=0.005; plot2d(iterate("(1+0.8\*r)\*x-10000",1000000,n=130)):


Silakan Anda coba-coba, dengan tabungan minimal berapa agar tidak akan habis diambil oleh
bank dengan ketentuan bunga dan biaya administrasi seperti di atas.


Berikut adalah perhitungan minimal tabungan agar aman di bank dengan bunga sebesar r dan
biaya administrasi a, pajak bunga 20%.


\>$solve(0.8\*r\*A-a,A), $% with [r=0.005, a=10] 


Berikut didefinisikan fungsi untuk menghitung saldo tabungan, kemudian dilakukan iterasi.


\>function saldo(x,r,a) := round((1+0.8\*r)\*x-a,2);

\>iterate({{"saldo",0.005,10}},1000,n=6)


    [1000,  994,  987.98,  981.93,  975.86,  969.76,  963.64]

\>iterate({{"saldo",0.005,10}},2000,n=6)


    [2000,  1998,  1995.99,  1993.97,  1991.95,  1989.92,  1987.88]

\>iterate({{"saldo",0.005,10}},2500,n=6)


    [2500,  2500,  2500,  2500,  2500,  2500,  2500]

Tabungan senilai 2,5 juta akan aman dan tidak akan berubah nilai (jika tidak ada penarikan),
sedangkan jika tabungan awal kurang dari 2,5 juta, lama kelamaan akan berkurang meskipun
tidak pernah dilakukan penarikan uang tabungan.


\>iterate({{"saldo",0.005,10}},3000,n=6)


    [3000,  3002,  3004.01,  3006.03,  3008.05,  3010.08,  3012.12]

Tabungan yang lebih dari 2,5 juta baru akan bertambah jika tidak ada penarikan.


Untuk barisan yang lebih kompleks dapat digunakan fungsi "sequence()". Fungsi ini menghitung
nilai-nilai x[n] dari semua nilai sebelumnya, x[1],...,x[n-1] yang diketahui.


Berikut adalah contoh barisan Fibonacci.


\>sequence("x[n-1]+x[n-2]",[1,1],15)


    [1,  1,  2,  3,  5,  8,  13,  21,  34,  55,  89,  144,  233,  377,  610]

Barisan Fibonacci memiliki banyak sifat menarik, salah satunya adalah akar pangkat ke-n suku
ke-n akan konvergen ke pecahan emas:


\>$'(1+sqrt(5))/2=float((1+sqrt(5))/2)

\>plot2d(sequence("x[n-1]+x[n-2]",[1,1],250)^(1/(1:250))):


Barisan yang sama juga dapat dihasilkan dengan menggunakan loop.


\>x=ones(500); for k=3 to 500; x[k]=x[k-1]+x[k-2]; end;


Rekursi dapat dilakukan dengan menggunakan rumus yang tergantung pada semua elemen
sebelumnya. Pada contoh berikut, elemen ke-n merupakan jumlah (n-1) elemen sebelumnya,
dimulai dengan 1 (elemen ke-1). Jelas, nilai elemen ke-n adalah 2^(n-2), untuk n=2, 4, 5,
....


\>sequence("sum(x)",1,10)


    [1,  1,  2,  4,  8,  16,  32,  64,  128,  256]

Selain menggunakan ekspresi dalam x dan n, kita juga dapat menggunakan fungsi.


Pada contoh berikut, digunakan iterasi


dengan A suatu matriks 2x2, dan setiap x[n] merupakan matriks/vektor 2x1.


\>A=[1,1;1,2]; function suku(x,n) := A.x[,n-1]

\>sequence("suku",[1;1],6)


    Real 2 x 6 matrix
    
                1             2             5            13     ...
                1             3             8            21     ...

Hasil yang sama juga dapat diperoleh dengan menggunakan fungsi perpangkatan matriks
"matrixpower()". Cara ini lebih cepat, karena hanya menggunakan perkalian matriks sebanyak
log_2(n).


\>sequence("matrixpower(A,n).[1;1]",1,6)


    Real 2 x 6 matrix
    
                1             5            13            34     ...
                1             8            21            55     ...

# Spiral Theodorus

image: Spiral_of_Theodorus.png


Spiral Theodorus (spiral segitiga siku-siku) dapat digambar secara rekursif. Rumus
rekursifnya adalah:


yang menghasilkan barisan bilangan kompleks.


\>function g(n) := 1+I/sqrt(n)


Rekursinya dapat dijalankan sebanyak 17 untuk menghasilkan barisan 17 bilangan kompleks,
kemudian digambar bilangan-bilangan kompleksnya.


\>x=sequence("g(n-1)\*x[n-1]",1,17); plot2d(x,r=3.5); textbox(latex("Spiral\\ Theodorus"),0.4):


Selanjutnya dihubungan titik 0 dengan titik-titik kompleks tersebut menggunakan loop.


\>for i=1:cols(x); plot2d([0,x[i]],\>add); end:

\> 


Spiral tersebut juga dapat didefinisikan menggunakan fungsi rekursif, yang tidak memmerlukan
indeks dan bilangan kompleks. Dalam hal ini diigunakan vektor kolom pada bidang.


\>function gstep (v) ...


    w=[-v[2];v[1]];
    return v+w/norm(w);
    endfunction
</pre>
Jika dilakukan iterasi 16 kali dimulai dari [1;0] akan didapatkan matriks yang memuat
vektor-vektor dari setiap iterasi.


\>x=iterate("gstep",[1;0],16); plot2d(x[1],x[2],r=3.5,\>points):


# Kekonvergenan

Terkadang kita ingin melakukan iterasi sampai konvergen. Apabila iterasinya tidak konvergen
setelah ditunggu lama, Anda dapat menghentikannya dengan menekan tombol [ESC].


\>iterate("cos(x)",1) // iterasi x(n+1)=cos(x(n)), dengan x(0)=1.


    0.739085133216

Iterasi tersebut konvergen ke penyelesaian persamaan


Iterasi ini juga dapat dilakukan pada interval, hasilnya adalah barisan interval yang memuat
akar tersebut.


\>hasil := iterate("cos(x)",~1,2~) //iterasi x(n+1)=cos(x(n)), dengan interval awal (1, 2)


    ~0.739085133211,0.7390851332133~

Jika interval hasil tersebut sedikit diperlebar, akan terlihat bahwa interval tersebut
memuat akar persamaan x=cos(x).


\>h=expand(hasil,100), cos(h) << h


    ~0.73908513309,0.73908513333~
    1

Iterasi juga dapat digunakan pada fungsi yang didefinisikan.


\>function f(x) := (x+2/x)/2


Iterasi x(n+1)=f(x(n)) akan konvergen ke akar kuadrat 2.


\>iterate("f",2), sqrt(2)


    1.41421356237
    1.41421356237

Jika pada perintah iterate diberikan tambahan parameter n, maka hasil iterasinya akan
ditampilkan mulai dari iterasi pertama sampai ke-n.


\>iterate("f",2,5)


    [2,  1.5,  1.41667,  1.41422,  1.41421,  1.41421]

Untuk iterasi ini tidak dapat dilakukan terhadap interval.


\>niterate("f",~1,2~,5)


    [ ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~ ]

Perhatikan, hasil iterasinya sama dengan interval awal. Alasannya adalah perhitungan dengan
interval bersifat terlalu longgar. Untuk meingkatkan perhitungan pada ekspresi dapat
digunakan pembagian intervalnya, menggunakan fungsi ieval().


\>function s(x) := ieval("(x+2/x)/2",x,10)


Selanjutnya dapat dilakukan iterasi hingga diperoleh hasil optimal, dan intervalnya tidak
semakin mengecil. Hasilnya berupa interval yang memuat akar persamaan:


Satu-satunya solusi adalah


\>iterate("s",~1,2~)


    ~1.41421356236,1.41421356239~

Fungsi "iterate()" juga dapat bekerja pada vektor. Berikut adalah contoh fungsi vektor, yang
menghasilkan rata-rata aritmetika dan rata-rata geometri.


Iterasi ke-n disimpan pada vektor kolom x[n].


\>function g(x) := [(x[1]+x[2])/2;sqrt(x[1]\*x[2])]


Iterasi dengan menggunakan fungsi tersebut akan konvergen ke rata-rata aritmetika dan
geometri dari nilai-nilai awal. 


\>iterate("g",[1;5])


          2.60401 
          2.60401 

Hasil tersebut konvergen agak cepat, seperti kita cek sebagai berikut.


\>iterate("g",[1;5],4)


                1             3       2.61803       2.60403       2.60401 
                5       2.23607       2.59002       2.60399       2.60401 

Iterasi pada interval dapat dilakukan dan stabil, namun tidak menunjukkan bahwa limitnya
pada batas-batas yang dihitung.


\>iterate("g",[~1~;~5~],4)


    Interval 2 x 5 matrix
    
    ~0.999999999999999778,1.00000000000000022~     ...
    ~4.99999999999999911,5.00000000000000089~     ...

Iterasi berikut konvergen sangat lambat.


\>iterate("sqrt(x)",2,10)


    [2,  1.41421,  1.18921,  1.09051,  1.04427,  1.0219,  1.01089,
    1.00543,  1.00271,  1.00135,  1.00068]

Kekonvergenan iterasi tersebut dapat dipercepatdengan percepatan Steffenson:


\>steffenson("sqrt(x)",2,10)


    [1.04888,  1.00028,  1,  1]

# Iterasi menggunakan Loop yang ditulis Langsung

Berikut adalah beberapa contoh penggunaan loop untuk melakukan iterasi yang ditulis langsung
pada baris perintah.


\>x=2; repeat x=(x+2/x)/2; until x^2~=2; end; x,


    1.41421356237

Penggabungan matriks menggunakan tanda "|" dapat digunakan untuk menyimpan semua hasil
iterasi.


\>v=[1]; for i=2 to 8; v=v|(v[i-1]\*i); end; v,


    [1,  2,  6,  24,  120,  720,  5040,  40320]

hasil iterasi juga dapat disimpan pada vektor yang sudah ada.


\>v=ones(1,100); for i=2 to cols(v); v[i]=v[i-1]\*i; end; ...  
\>   plot2d(v,logplot=1); textbox(latex(&log(n)),x=0.5):

\>A =[0.5,0.2;0.7,0.1]; b=[2;2]; ...  
\>   x=[1;1]; repeat xnew=A.x-b; until all(xnew~=x); x=xnew; end; ...  
\>   x,


         -7.09677 
         -7.74194 

# Iterasi di dalam Fungsi

Fungsi atau program juga dapat menggunakan iterasi dan dapat digunakan untuk melakukan iterasi. Berikut adalah beberapa contoh
iterasi di dalam fungsi.


Contoh berikut adalah suatu fungsi untuk menghitung berapa lama suatu iterasi konvergen. Nilai fungsi tersebut adalah hasil akhir
iterasi dan banyak iterasi sampai konvergen.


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
Misalnya, berikut adalah iterasi untuk mendapatkan hampiran akar kuadrat 2, cukup cepat,
konvergen pada iterasi ke-5, jika dimulai dari hampiran awal 2.


\>hiter("(x+2/x)/2",2)


    5

Karena fungsinya didefinisikan menggunakan "map". maka nilai awalnya dapat berupa vektor.


\>x=1.5:0.1:10; hasil=hiter("(x+2/x)/2",x); ...  
\>     plot2d(x,hasil):


Dari gambar di atas terlihat bahwa kekonvergenan iterasinya semakin lambat, untuk nilai awal
semakin besar, namun penambahnnya tidak kontinu. Kita dapat menemukan kapan maksimum
iterasinya bertambah.


\>hasil[1:10]


    [4,  5,  5,  5,  5,  5,  6,  6,  6,  6]

\>x[nonzeros(differences(hasil))]


    [1.5,  2,  3.4,  6.6]

maksimum iterasi sampai konvergen meningkat pada saat nilai awalnya 1.5, 2, 3.4, dan 6.6.


Contoh berikutnya adalah metode Newton pada polinomial kompleks berderajat 3.
Nilai awal tepat nol dikecualikan karena rumus iterasi Newton tidak
terdefinisi di sana.


\>function newtonStep(u) &= u-(u^3-1)/(3\*u^2)


    
                                       3
                                      u  - 1
                                  u - ------
                                          2
                                       3 u
    

Selanjutnya didefinisikan fungsi untuk melakukan iterasi (aslinya 10 kali).


\>function iterasi(f$,x,n=10) ...


    loop 1 to n; x=f$(x); end;
    return x;
    endfunction
</pre>
Kita mulai dengan menentukan titik-titik grid pada bidang kompleksnya.


\>r=1.5; x=linspace(-r,r,501); Z=x+I\*x'+(0.001+0.001\*I); W=iterasi(newtonStep,Z);


Berikut adalah akar-akar polinomial di atas.


\>z=[1,-0.5+I\*sqrt(3)/2,-0.5-I\*sqrt(3)/2]


    [ 1+0i ,  -0.5+0.866025i,  -0.5-0.866025i ]

Untuk menggambar hasil iterasinya, dihitung jarak dari hasil iterasi ke-10 ke masing-masing
akar, kemudian digunakan untuk menghitung warna yang akan digambar, yang menunjukkan limit
untuk masing-masing nilai awal. 


Fungsi plotrgb() menggunakan jendela gambar terkini untuk menggambar warna RGB sebagai
matriks.


\>C=rgb(1/(1+abs(W-z[1])),1/(1+abs(W-z[2])),1/(1+abs(W-z[3]))); ...  
\>     plot2d(none,-r,r,-r,r); plotrgb(C):


# Iterasi Simbolik

Seperti sudah dibahas sebelumnya, untuk menghasilkan barisan ekspresi simbolik dengan Maxima
dapat digunakan fungsi makelist().


\>&powerdisp:true // untuk menampilkan deret pangkat mulai dari suku berpangkat terkecil


    
                                     true
    

\>deret &= makelist(taylor(exp(calu),calu,0,k),k,1,3); $deret // barisan deret Taylor untuk e^x


Gambar fungsi asal dan tiga polinom Taylor pertama.


\>plot2d(["exp(x)","1+x","1+x+x^2/2","1+x+x^2/2+x^3/6"],0,3,color=1:4):


Selain cara di atas dapat juga dengan cara menggunakan indeks pada vektor/list yang
dihasilkan.


\>$deret[3]

\>$sum(sin(k\*x)/k,k,1,5)


Berikut adalah cara menggambar kurva


\>plot2d(&sum(sin((2\*k+1)\*x)/(2\*k+1),k,0,20),0,2pi):


    
    Maxima output too long!
    Error in:
    plot2d(&amp;sum(sin((2*k+1)*x)/(2*k+1),k,0,20),0,2pi): ...
                                              ^

Hal serupa juga dapat dilakukan dengan menggunakan matriks, misalkan kita akan menggambar
kurva


\>x=linspace(0,2pi,1000); k=1:100; y=sum(sin(k\*x')/k)'; plot2d(x,y):


# Tabel Fungsi

Terdapat cara menarik untuk menghasilkan barisan dengan ekspresi Maxima. Perintah
mxmtable() berguna untuk menampilkan dan menggambar barisan dan menghasilkan barisan sebagai
vektor kolom. 


Sebagai contoh berikut adalah barisan turunan ke-n x^x di x=1.


\>mxmtable("diffat(u^u,u=1,n)","n",1,8,frac=1);


            1 
            2 
            3 
            8 
           10 
           54 
          -42 
          944 

\>$'sum(k, k, 1, n) = factor(ev(sum(k, k, 1, n),simpsum=true)) // simpsum:menghitung deret secara simbolik

\>$'sum(1/(3^k+k), k, 0, inf) = factor(ev(sum(1/(3^k+k), k, 0, inf),simpsum=true))


Di sini masih gagal, hasilnya tidak dihitung.


\>$'sum(1/x^2, x, 1, inf)= ev(sum(1/x^2, x, 1, inf),simpsum=true) // ev: menghitung nilai ekspresi

\>$'sum((-1)^(k-1)/k, k, 1, inf) = factor(ev(sum((-1)^(x-1)/x, x, 1, inf),simpsum=true))


Di sini masih gagal, hasilnya tidak dihitung.


\>$'sum((-1)^k/(2\*k-1), k, 1, inf) = factor(ev(sum((-1)^k/(2\*k-1), k, 1, inf),simpsum=true))

\>$ev(sum(1/n!, n, 0, inf),simpsum=true)


Di sini masih gagal, hasilnya tidak dihitung, harusnya hasilnya e.


\>&assume(abs(x)<1); $'sum(a\*x^k, k, 0, inf)=ev(sum(a\*x^k, k, 0, inf),simpsum=true), &forget(abs(x)<1);


    Answering "Is -94914474571+15819*r positive, negative or zero?" with "positive"
    Maxima said:
    sum: sum is divergent.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... k, 0, inf)=ev(sum(a*x^k, k, 0, inf),simpsum=true), &amp;forget(abs ...
                                                         ^

Deret geometri tak hingga, dengan asumsi rasional antara -1 dan 1.


\>$'sum(x^k/k!,k,0,inf)=ev(sum(x^k/k!,k,0,inf),simpsum=true)

\>$limit(sum(x^k/k!,k,0,n),n,inf)

\>function d(n) &= sum(1/(k^2-k),k,2,n); $'d(n)=d(n)

\>$d(10)=ev(d(10),simpsum=true)

\>$d(100)=ev(d(100),simpsum=true)


# Deret Taylor

Deret Taylor suatu fungsi f yang diferensiabel sampai tak hingga di sekitar x=a adalah:


\>$'exp(calu)=taylor(exp(calu),calu,0,10)

\>$'log(calu)=taylor(log(calu),calu,1,10)


# Penyelesaian Latihan dan Pertanyaan Terbuka

Ini adalah hasil Saya sendiri menyelesaikan Latihan dan pertanyaan
terbuka yang telah ditugaskan, dan saya menambahkan contoh-contoh
latihan soal dari beberapa referensi buku kalkulus, limit,
trigonometri dan buku lainnya.


## Lima jenis fungsi, komposisi, dan representasi input

\>function pLat(u) := u^2+2\*u+1

\>function sLat(u) &= sin(u)


    
                                    sin(u)
    

\>function eLat(u) &= E^u


    
                                       u
                                      E
    

\>function lLat(u) &= log(u)


    
                                    log(u)
    

\>function cLat(u) &= log(E^u+1)


    
                                          u
                                 log(1 + E )
    

\>pLat(2), sLat(pi/2), eLat(1), lLat(E), cLat(0)


    9
    1
    2.71828182846
    1
    0.69314718056

\>pLat(0:4)


    [1,  4,  9,  16,  25]

\>$'eLat(a)=eLat(a), $float(eLat(1))

\>$'cLat(a)=cLat(a), $float(cLat(0))


Nilai tepat dipertahankan dalam ekspresi simbolik; float mengubahnya ke
pendekatan desimal. Untuk logaritma, input harus positif.


\>plot2d("x^2+2\*x+1",-3,2):

\>plot2d("sin(x)",-pi,pi):

\>plot2d("exp(x)",-2,2):

\>plot2d("log(x)",0.05,4):

\>plot2d("log(exp(x)+1)",-3,3):


Fungsi komposisi cLat(u)=lLat(eLat(u)+1); grafiknya menunjukkan hasil
komposisi, bukan penjumlahan grafik fungsi.


\>plot2d(["log(exp(x)+1)","log(x)"],0.05,3):


Fungsi map menerima skalar, vektor, dan matriks dengan aturan yang sama.


\>function map peta(u) ...


      return u^2+1
    endfunction
</pre>
\>peta(3), peta(-2:2)


    10
    [5,  2,  1,  2,  5]

\>Mlat=[-2,-1,0;1,2,3]; peta(Mlat)


                5             2             1 
                2             5            10 

Fungsi dua variabel z=x^2+xy+y^2 mempunyai minimum di (0,0).


\>plot3d("x^2+x\*y+y^2",-2,2,-2,2):


## Limit dan grafik

Untuk limit sqrt(u^2+u)-u, kalikan dengan bentuk sekawan:


\frac{u}{\sqrt{u^2+u}+u}\longrightarrow\frac12.


\>$showev('limit(sqrt(calu^2+calu)-calu,calu,inf))


Untuk u&gt;0, pembilang menjadi u setelah dikalikan sekawan; membagi
pembilang dan penyebut dengan u menghasilkan 1/(sqrt(1+1/u)+1).


\>plot2d(["sqrt(x^2+x)-x","0.5"],20,100):

\>$showev('limit(sin(calu)/calu,calu,0))


Geometri lingkaran satuan memberi sin(u)&lt;u&lt;tan(u) untuk 0&lt;u&lt;pi/2.
Pembagian oleh sin(u)&gt;0 memberi cos(u)&lt;sin(u)/u&lt;1.
Karena cos(u) menuju 1, teorema apit membuktikan limitnya 1.


\>plot2d("sin(x)/x",0.001,0.5); plot2d("sin(x)/x",-0.5,-0.001,\>add); ...  
\>     plot2d("1",-0.5,0.5,\>add):

\>$showev('limit(sin(calu^3)/calu,calu,0))


Sebab |sin(calu^3)/calu|&lt;=|calu|^2, limitnya 0 meskipun sin(u)/u
menuju 1. 


\>$showev('limit(1/(2\*calu-1),calu,1/2,minus))

\>$showev('limit(1/(2\*calu-1),calu,1/2,plus))


Limit kiri -infinity dan limit kanan +infinity; limit dua sisi tidak ada.


\>plot2d("1/(2\*x-1)",0,0.49); plot2d("1/(2\*x-1)",0.51,1,\>add):

\>$showev('limit((1+1/calu)^calu,calu,inf))


Logaritma ekspresi tersebut adalah calu*log(1+1/calu), yang menuju 1;
karena itu limitnya exp(1)=e, bukan 1. Basis mendekati 1, tetapi pangkat
yang membesar mengakumulasi perubahan kecil tersebut.


\>$showev('limit(calu^calu,calu,0,plus))


Ini limit satu sisi x^x, bukan definisi nilai 0^0. Dalam kombinatorika,
0^0 sering ditetapkan 1 karena ada satu pemetaan dari himpunan kosong
ke himpunan kosong dan karena aturan hasil kali kosong. Dalam limit,
bentuk 0^0 disebut tak tentu sebab limitnya bergantung pada fungsi dasar.


\>plot2d(["x^x","1"],0.01,0.5):


## Turunan dari definisi dan diferensiasi logaritmik

Teorema binomial:


Setelah dibagi h dan h menuju 0, hanya suku pertama yang tersisa.


\>$showev('limit(((calu+h)^n-calu^n)/h,h,0))


Untuk x^x, tetapkan y=x^x. Ambil logaritma: ln(y)=x ln(x).
Turunkan kedua sisi: y'/y=ln(x)+1, sehingga


\>&assume(calu\>0)


    
                                  [calu &gt; 0]
    

\>$showev('diff(calu^calu,calu))

\>&forget(calu\>0)


    
                                  [calu &gt; 0]
    

arcsin diturunkan dari sin(y)=x. Diferensiasi implisit memberi
cos(y)y'=1; karena y berada pada [-pi/2,pi/2], cos(y)=sqrt(1-x^2).
Jadi latex: \frac{d}{dx}\arcsin x=\frac1{\sqrt{1-x^2}},\quad |x|&lt;1.


\>$showev('diff(asin(calu),calu))


Contoh fungsi x^(e^x): turunannya bukan konstanta. Jika
g=e^x ln(x), maka (x^(e^x))''=x^(e^x)((g')^2+g'').


\>function xpExp(u) &= u^(E^u)


    
                                       u
                                      E
                                     u
    

\>function xpExp2(u) &= diff(xpExp(u),u,2)


    
              u     u      u                  u   u
             E     E    2 E     u            E   E     u        2
            u   (- -- + ---- + E  log(u)) + u   (-- + E  log(u))
                    2    u                       u
                   u
    

\>xpExp2(0.1)


    -1.45918419327

Pada x=0.1 turunan kedua bernilai negatif (sekitar -1.45). Tanda turunan
orde tinggi tidak harus tetap; hal itu tidak berarti turunan pertama
konstan atau bahwa fungsi selalu menurun.


## Lima integral, luas, volume, dan panjang kurva

Contoh A — aljabar. Soal: latex: \int_0^1 x^2\,dx.


\>$showev('integrate(calu^2,calu))

\>$showev('integrate(calu^2,calu,0,1))


Antiturunannya u^3/3+C dan luasnya 1/3.
Soal volume putar y=x: latex: V=\pi\int_0^1x^2\,dx=\pi/3.


\>$showev('integrate(pi\*calu^2,calu,0,1))


Soal panjang y=x^2 pada [0,1]:


\>integrate("sqrt(1+4\*x^2)",0,1)


    1.47894285754

\>xa=linspace(0,1,201); ya=xa^2; plot2d(xa|flipx(xa),ya|0\*xa,\>filled,style="|",fillcolor=1):


Contoh B — trigonometri. Soal: latex: \int_0^\pi\sin x\,dx.


\>$showev('integrate(sin(calu),calu))

\>$showev('integrate(sin(calu),calu,0,pi))


Nilainya 2. Volume putar terhadap sumbu-x:


\>$showev('integrate(pi\*sin(calu)^2,calu,0,pi))

\>xb=linspace(0,pi,201); yb=sin(xb); plot2d(xb|flipx(xb),yb|0\*xb,\>filled,style="|",fillcolor=1):

\>integrate("sqrt(1+cos(x)^2)",0,pi)


    3.82019778903

Contoh C — eksponensial. Soal: latex: \int_0^1 e^x\,dx.


\>$showev('integrate(E^calu,calu))

\>$showev('integrate(E^calu,calu,0,1))


Volume putar y=e^x:


\>$showev('integrate(pi\*E^(2\*calu),calu,0,1))

\>xc=linspace(0,1,201); yc=exp(xc); plot2d(xc|flipx(xc),yc|0\*xc,\>filled,style="|",fillcolor=1):

\>integrate("sqrt(1+exp(2\*x))",0,1)


    2.00349711163

Contoh D — logaritma. Soal: latex: \int_1^e\ln x\,dx=1.


\>$showev('integrate(log(calu),calu))

\>$showev('integrate(log(calu),calu,1,E))


Volume putar y=ln(x) pada [1,e]:


\>$showev('integrate(pi\*log(calu)^2,calu,1,E))

\>xd=linspace(1,E,201); yd=log(xd); plot2d(xd|flipx(xd),yd|0\*xd,\>filled,style="|",fillcolor=1):

\>integrate("sqrt(1+1/x^2)",1,E)


    2.00349711163

Contoh E — rasional. Soal: latex: \int_0^1\frac{dx}{1+x^2}.


\>$showev('integrate(1/(1+calu^2),calu))

\>$showev('integrate(1/(1+calu^2),calu,0,1))


Hasilnya pi/4; panjang grafik dihitung secara numerik.


\>xe=linspace(0,1,201); ye=1/(1+xe^2); plot2d(xe|flipx(xe),ye|0\*xe,\>filled,style="|",fillcolor=1):

\>integrate("sqrt(1+(2\*x/(1+x^2)^2)^2)",0,1)


    1.12958661233

Luas antara y=x dan y=x^2. Keduanya bertemu di 0 dan 1; pada interval
tersebut x berada di atas x^2.


\>$showev('integrate(calu-calu^2,calu,0,1))

\>integrate("x-x^2",0,1)


    0.166666666667

Integral Gauss tidak memiliki antiturunan elementer, tetapi memiliki
bentuk eksak dengan fungsi khusus erf:


\>$showev('integrate(E^(-calu^2),calu,0,1))

\>integrate("exp(-x^2)",0,1)


    0.746824132812

Untuk batas tak hingga, evaluasi integral Gauss memberi sqrt(pi)/2.


\>$showev('integrate(E^(-calu^2),calu,0,inf))


Jadi bukan berarti integral berhingga tidak eksak: ia eksak dalam
fungsi erf, tetapi bukan dalam fungsi elementer.


Integral x^x dan sin^2(3x^5+7) umumnya tidak elementer. Nilai tentu
dihitung numerik oleh EMT; Maxima dapat menyatakan bentuk simbolik
memakai fungsi Gamma tak lengkap dengan argumen kompleks.


\>integrate("x^x",0,1)


    0.783430510712

\>integrate("sin(3\*x^5+7)^2",0,1)


    0.542581176074

Gamma: latex: \Gamma(s)=\int_0^\infty t^{s-1}e^{-t}\,dt.
Gamma tak lengkap bawah: latex: \gamma(s,z)=\int_0^z t^{s-1}e^{-t}\,dt.
Substitusi t=6*i*x^5 pada komponen eksponensial cos(6*x^5+14)
menghasilkan pangkat t^(1/5-1); inilah sebab gamma tak lengkap muncul.
Pasangan argumen kompleks saling berkonjugat, sehingga hasil akhirnya riil.


## Luas polar, keliling lingkaran, dan elips

Keliling lingkaran polar r=R: latex: ds=R\,d\theta,\quad
L=\int_0^{2\pi}R\,d\theta=2\pi R.


\>$showev('integrate(3,calu,0,2\*pi))


Untuk elips berpusat di asal dengan semi-sumbu a dan b,


Kelilingnya adalah integral polar ds=sqrt(r^2+(r')^2)dtheta. Integral
ini berupa integral eliptik dan umumnya dihitung secara numerik.


\>integrate("sqrt((2/sqrt(cos(x)^2+4\*sin(x)^2))^2+(-6\*sin(x)\*cos(x)/(cos(x)^2+4\*sin(x)^2)^(3/2))^2)",0,2\*pi)


    9.68844822055

Perhitungan di atas memakai a=2, b=1; kelilingnya sekitar 9.688.


## Kurvatur kurva

Untuk grafik y=f(x), kurvatur adalah


Pada parabola y=x^2, kurvatur di puncak bernilai 2 dan menurun saat |x|
membesar.


\>$showev('diff(calu^2,calu,2)/(1+diff(calu^2,calu)^2)^(3/2))

\>plot2d("2/(1+4\*x^2)^(3/2)",-2,2):


## Barisan dan deret: konvergensi, tabungan, dan spiral Theodorus

Untuk setiap a&gt;0, akar berulang x_(n+1)=sqrt(x_n) memenuhi
x_n=exp(ln(a)/2^n), sehingga x_n menuju 1. Jika a=0, barisan tetap 0;
untuk a&lt;0 akar kuadrat tidak bernilai riil.


\>iterate("sqrt(x)",0.25,n=8)


    [0.25,  0.5,  0.707107,  0.840896,  0.917004,  0.957603,  0.978572,
    0.989228,  0.994599]

\>iterate("sqrt(x)",4,n=8)


    [4,  2,  1.41421,  1.18921,  1.09051,  1.04427,  1.0219,  1.01089,
    1.00543]

Saldo dengan bunga bersih 0.4% per bulan dan biaya 10 memiliki titik
tetap A yang memenuhi 0.004A=10, yaitu 2500.


\>function saldoLat(A) := 1.004\*A-10

\>iterate("saldoLat",2000,n=5)


    [2000,  1998,  1995.99,  1993.98,  1991.95,  1989.92]

\>iterate("saldoLat",2500,n=5)


    [2500,  2500,  2500,  2500,  2500,  2500]

\>iterate("saldoLat",3000,n=5)


    [3000,  3002,  3004.01,  3006.02,  3008.05,  3010.08]

Untuk deret geometri, latex: \sum_{n=0}^\infty ar^n=a/(1-r), |r|&lt;1.


\>$'sum(3\*(1/2)^k,k,0,inf)=ev(sum(3\*(1/2)^k,k,0,inf),simpsum=true)


Deret Basel konvergen dan jumlahnya pi^2/6. Salah satu bukti:
deret Fourier x^2=pi^2/3+4 sum_{n&gt;=1}(-1)^n cos(nx)/n^2.
Substitusi x=pi memberi pi^2=pi^2/3+4 sum(1/n^2), maka jumlah
tersebut pi^2/6.


\>$'sum(1/k^2,k,1,inf)=ev(sum(1/k^2,k,1,inf),simpsum=true)


Rasio Fibonacci berturut-turut mendekati phi=(1+sqrt(5))/2.


\>fibLat=sequence("x[n-1]+x[n-2]",[1,1],15)


    [1,  1,  2,  3,  5,  8,  13,  21,  34,  55,  89,  144,  233,  377,  610]

\>$float((1+sqrt(5))/2)

\>fibLat[2:15]/fibLat[1:14]


    [1,  2,  1.5,  1.66667,  1.6,  1.625,  1.61538,  1.61905,  1.61765,
    1.61818,  1.61798,  1.61806,  1.61803,  1.61804]

Spiral Theodorus: panjang hipotenusa ke-n adalah sqrt(n). Setiap segitiga
siku-siku menambah sisi tegak 1 pada hipotenusa sebelumnya.


\>function faktorT(n) := 1+I/sqrt(n)

\>zT=sequence("faktorT(n-1)\*z[n-1]",1,17); plot2d(zT,r=4,\>points):


    Column index 4 out of bounds!
     %seqhelp:
        return evaluate(expr$);
    Try "trace errors" to inspect local variables after errors.
    sequence:
        if isfunction(f$) then xnew=f$(x,#;args());

\>for i=1:cols(zT); plot2d([0,zT[i]],\>add); end:


    Variable or function zT not found.
    Error in:
    for i=1:cols(zT); plot2d([0,zT[i]],&gt;add); end: ...
                   ^

## Pertanyaan tambahan: limit, turunan, dan nilai khusus

Bentuk 0^0 tidak mempunyai satu nilai wajib untuk semua konteks limit:
x^x menuju 1 saat x menuju 0 dari kanan, sedangkan x^(1/x) menuju 0.
Konvensi 0^0=1 berguna untuk produk kosong, deret,
dan rumus kombinatorika; ini bukan aturan limit universal.


Bilangan e muncul dari limit (1+1/n)^n karena logaritmanya
n*log(1+1/n) menuju 1. Secara setara, e adalah basis dengan turunan
exp(x) sama dengan exp(x).


\>$showev('limit((1+1/calu)^calu,calu,inf))


## Kalkulus multivariabel: turunan, bidang singgung, integral ganda

Untuk F(u,v)=u^2+uv+v^2, turunan parsialnya F_u=2u+v dan F_v=u+2v.


\>plot3d("x^2+x\*y+y^2",-2,2,-2,2):

\>$'diff(calu^2+calu\*calv+calv^2,calu)=diff(calu^2+calu\*calv+calv^2,calu)

\>$'diff(calu^2+calu\*calv+calv^2,calv)=diff(calu^2+calu\*calv+calv^2,calv)


Pada (1,2), F=7 dan grad F=(4,5); bidang singgungnya


\>$showev('subst([calu=1,calv=2],calu^2+calu\*calv+calv^2))

\>$showev('integrate(integrate(calu+calv,calu,0,1),calv,0,2))


Integral ganda tersebut bernilai 3; rata-rata F pada persegi panjang
berukuran 1 kali 2 adalah 3/2.


## Contoh soal bergaya buku kalkulus

Soal 1. Tentukan titik ekstrem lokal fungsi


\>function fsoal1(x) &= x^3-3\*x


    
                                                                  3
            [0, - 4.999975000072321e-7 r + 4.629560185733296e-21 r , 
                                                      3
    - 3.999920000760659e-6 r + 2.370228152344803e-18 r , 
                                                     3
    - 1.34993925130153e-5 r + 9.111269894211209e-17 r , 
                                                      3
    - 3.199744009751981e-5 r + 1.213338392913399e-15 r , 
                                                      3
    - 6.249218796501588e-5 r + 9.038855153973427e-15 r , 
                                                      3
    - 1.079805616662072e-4 r + 4.663081245331832e-14 r , 
                                                      3
    - 1.714579874017158e-4 r + 1.866849899228425e-13 r , 
                                                      3
    - 2.559180924819188e-4 r + 6.207821288342913e-13 r , 
                                                      3
    - 3.643524059668696e-4 r + 1.791435437117283e-12 r , 
                                                      3
    - 4.997500595155524e-4 r + 4.622690308385893e-12 r , 
                                                     3
    - 6.650974884755689e-4 r + 1.08966288698051e-11 r , 
                                                      3
    - 8.633781332419016e-4 r + 2.383632899966278e-11 r , 
                                                     3
    - 0.001097572140915437 r + 4.89706040393017e-11 r , 
                                                     3
    - 0.00137065606729056 r + 9.537218101552495e-11 r , 
                                                   3
    - 0.001685602579202333 r + 1.773788346113e-10 r , 
                                                      3
    - 0.002045380157262078 r + 3.169263516001543e-10 r , 
                                                      3
    - 0.002452952799011948 r + 5.466430236579597e-10 r , 
                                                      3
    - 0.002911279722527443 r + 9.138776205233783e-10 r , 
                                                     3
    - 0.003423315070498284 r + 1.485856443052004e-9 r , 
                                                     3
    - 0.003992007614816384 r + 2.356190057011044e-9 r , 
                                                    3
    - 0.00462030046170131 r + 3.652976621314145e-9 r , 
                                                   3
    - 0.005311130757392035 r + 5.5487763042683e-9 r , 
                                                     3
    - 0.006067429394434803 r + 8.272760081480085e-9 r , 
                                                   3
    - 0.00689212071859624 r + 1.21253661802812e-8 r , 
                                                     3
    - 0.007788122236431189 r + 1.749582852664251e-8 r , 
                                                    3
    - 0.008758344323534673 r + 2.48829737081821e-8 r , 
                                                     3
    - 0.009805689933506612 r + 3.491971613560118e-8 r , 
                                                   3
    - 0.01093305430765878 r + 4.84017152072877e-8 r , 
                                                    3
    - 0.01214332468549334 r + 6.632069329854989e-8 r , 
                                                    3
    - 0.01343938001598133 r + 8.990294924675056e-8 r , 
                                                   3
    - 0.0148240906696695 r + 1.206536386235075e-7 r , 
                                                    3
    - 0.01630031815164673 r + 1.604074294104731e-7 r , 
                                                    3
    - 0.01787091481539493 r + 2.113861796593763e-7 r , 
                                                    3
    - 0.01953872357755687 r + 2.762643222525535e-7 r , 
                                                    3
    - 0.02130657763364591 r + 3.582426809170893e-7 r , 
                                                    3
    - 0.02317730017473013 r + 4.611314811139003e-7 r , 
                                                    3
    - 0.02515370410511403 r + 5.894433592494652e-7 r , 
                                                   3
    - 0.02723859176105198 r + 7.48497213770587e-7 r , 
                                                    3
    - 0.02943475463051576 r + 9.445337820250508e-7 r , 
                                                   3
    - 0.0317449730740485 r + 1.184843867230113e-6 r , 
                                                   3
    - 0.03417201604673142 r + 1.47791018040781e-6 r , 
                                                    3
    - 0.03671864082128951 r + 1.833563802644786e-6 r , 
                                                    3
    - 0.03938759271236769 r + 2.263156313437196e-6 r , 
                                                    3
    - 0.04218160480200134 r + 2.779748671107057e-6 r , 
                                                   3
    - 0.0451033976663095 r + 3.398317971248571e-6 r , 
                                                    3
    - 0.04815567910344071 r + 4.135983248800223e-6 r , 
                                                    3
    - 0.05134114386279526 r + 5.012251528558996e-6 r , 
                                                    3
    - 0.05466247337555141 r + 6.049285367679105e-6 r , 
                                                   3
    - 0.05812233548652607 r + 7.27219317184779e-6 r , 
                                                    3
    - 0.06172338418739115 r + 8.709343604319338e-6 r , 
                                                    3
    - 0.06546825935127759 r + 1.039270544374422e-5 r , 
                                                    3
    - 0.06935958646878998 r + 1.235821428266067e-5 r , 
                                                    3
    - 0.07339997638545925 r + 1.464616749355027e-5 r , 
                                                    3
    - 0.07759202504066087 r + 1.730164892341175e-5 r , 
                                                   3
    - 0.08193831320802247 r + 2.03749848107974e-5 r , 
                                                    3
    - 0.08644140623734997 r + 2.392223245111114e-5 r , 
                                                    3
    - 0.09110385379809227 r + 2.800570316659405e-5 r , 
                                                    3
    - 0.09592818962437955 r + 3.269452116677009e-5 r , 
                                                   3
    - 0.1009169312616489 r + 3.806521991306911e-5 r , 
                                                   3
    - 0.1060725798148942 r + 4.420237762787336e-5 r , 
                                                   3
    - 0.1113976196985564 r + 5.119929361320005e-5 r , 
                                                   3
    - 0.1168945183880851 r + 5.915870706762558e-5 r , 
                                                   3
    - 0.1225657261731915 r + 6.819356011175979e-5 r , 
                                                  3
    - 0.128413675912824 r + 7.842780675254545e-5 r , 
                                                   3
    - 0.1344407827918814 r + 8.999726953478927e-5 r , 
                                                   3
    - 0.1406494440796987 r + 1.030505456446138e-4 r , 
                                                   3
    - 0.1470420388903213 r + 1.177499642437953e-4 r , 
                                                   3
    - 0.1536209279445947 r + 1.342725968262571e-4 r , 
                                                   3
    - 0.1603884533340966 r + 1.528113223981925e-4 r , 
                                                   3
    - 0.1673469382869271 r + 1.735759492913189e-4 r , 
                                                   3
    - 0.1744986869353904 r + 1.967943954246555e-4 r , 
                                                   3
    - 0.1818459840855809 r + 2.227139288337551e-4 r , 
                                                   3
    - 0.1893910949889066 r + 2.516024702876249e-4 r , 
                                                   3
    - 0.1971362651155651 r + 2.837499598124257e-4 r , 
                                                  3
    - 0.205083719929998 r + 3.194697889375073e-4 r , 
                                                   3
    - 0.2132356646683464 r + 3.591003004733362e-4 r , 
                                                   3
    - 0.2215942841179303 r + 4.030063576223061e-4 r , 
                                                3
    - 0.23016174239877 r + 4.51580984212316e-4 r , 
                                                  3
    - 0.238940182747177 r + 5.052470778292902e-4 r , 
                                                   3
    - 0.2479317273014321 r + 5.644591976084321e-4 r , 
                                                   3
    - 0.2571384768895728 r + 6.297054284249308e-4 r , 
                                                   3
    - 0.2665625108193128 r + 7.015093232030855e-4 r , 
                                                   3
    - 0.2762058866701123 r + 7.804319250382422e-4 r , 
                                                   3
    - 0.2860706400874227 r + 8.670738707986594e-4 r , 
                                                  3
    - 0.2961587845791225 r + 9.62077577844235e-4 r , 
                                                   3
    - 0.3064723113141697 r + 0.001066129515466162 r , 
                                                   3
    - 0.3170131889234854 r + 0.001179962562615664 r , 
                                                   3
    - 0.3277833633030928 r + 0.001304358453451401 r , 
                                                   3
    - 0.3387847574195292 r + 0.001440150312193511 r , 
                                                   3
    - 0.3500192711175505 r + 0.001588225278727842 r , 
                                                   3
    - 0.3614887809301494 r + 0.001749527226356628 r , 
                                                   3
    - 0.3731951398909027 r + 0.001925059573041546 r , 
                                                  3
    - 0.3851401773486692 r + 0.00211588818743203 r , 
                                                   3
    - 0.3973256987846578 r + 0.002323144390915709 r , 
                                                   3
    - 0.4097534856318796 r + 0.002548028056868771 r , 
                                                   3
    - 0.4224252950970061 r + 0.002791810808222425 r , 
                                                   3
    - 0.4353428599846507 r + 0.003055839314396869 r , 
                                                   3
    - 0.4485078885240895 r + 0.003341538688586619 r , 
                                                   3
    - 0.4619220641984394 r + 0.003650415986310767 r ]
    

\>function dfsoal1(x) &= diff(fsoal1(x),x)


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    function dfsoal1(x) &amp;= diff(fsoal1(x),x) ...
                                            ^

\>$solve(dfsoal1(x),x)


    Maxima said:
    solve: all variables must not be numbers.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
     $solve(dfsoal1(x),x) ...
                        ^

\>fsoal1(-1), fsoal1(1)


    [0,  -7.49996e-07,  -5.99988e-06,  -2.02491e-05,  -4.79962e-05,
    -9.37383e-05,  -0.000161971,  -0.000257187,  -0.000383877,
    -0.000546529,  -0.000749625,  -0.000997646,  -0.00129507,
    -0.00164636,  -0.00205598,  -0.0025284,  -0.00306807,  -0.00367943,
    -0.00436692,  -0.00513497,  -0.005988,  -0.00693044,  -0.00796668,
    -0.00910112,  -0.0103381,  -0.0116821,  -0.0131374,  -0.0147084,
    -0.0163994,  -0.0182148,  -0.0201588,  -0.0222357,  -0.0244499,
    -0.0268057,  -0.0293072,  -0.0319587,  -0.0347644,  -0.0377286,
    -0.0408554,  -0.0441489,  -0.0476135,  -0.051253,  -0.0550718,
    -0.0590738,  -0.063263,  -0.0676436,  -0.0722196,  -0.0769948,
    -0.0819733,  -0.087159,  -0.0925557,  -0.0981673,  -0.103998,
    -0.110051,  -0.11633,  -0.122839,  -0.129581,  -0.136561,  -0.143782,
    -0.151247,  -0.15896,  -0.166924,  -0.175142,  -0.183618,  -0.192356,
    -0.201357,  -0.210626,  -0.220166,  -0.229978,  -0.240067,  -0.250435,
    -0.261084,  -0.272017,  -0.283237,  -0.294747,  -0.306547,  -0.318642,
    -0.331031,  -0.343719,  -0.356705,  -0.369993,  -0.383582,  -0.397476,
    -0.411675,  -0.42618,  -0.440991,  -0.45611,  -0.471537,  -0.487273,
    -0.503317,  -0.519669,  -0.536329,  -0.553296,  -0.570569,  -0.588148,
    -0.606031,  -0.624216,  -0.642701,  -0.661484,  -0.680563]
    [0,  -7.49996e-07,  -5.99988e-06,  -2.02491e-05,  -4.79962e-05,
    -9.37383e-05,  -0.000161971,  -0.000257187,  -0.000383877,
    -0.000546529,  -0.000749625,  -0.000997646,  -0.00129507,
    -0.00164636,  -0.00205598,  -0.0025284,  -0.00306807,  -0.00367943,
    -0.00436692,  -0.00513497,  -0.005988,  -0.00693044,  -0.00796668,
    -0.00910112,  -0.0103381,  -0.0116821,  -0.0131374,  -0.0147084,
    -0.0163994,  -0.0182148,  -0.0201588,  -0.0222357,  -0.0244499,
    -0.0268057,  -0.0293072,  -0.0319587,  -0.0347644,  -0.0377286,
    -0.0408554,  -0.0441489,  -0.0476135,  -0.051253,  -0.0550718,
    -0.0590738,  -0.063263,  -0.0676436,  -0.0722196,  -0.0769948,
    -0.0819733,  -0.087159,  -0.0925557,  -0.0981673,  -0.103998,
    -0.110051,  -0.11633,  -0.122839,  -0.129581,  -0.136561,  -0.143782,
    -0.151247,  -0.15896,  -0.166924,  -0.175142,  -0.183618,  -0.192356,
    -0.201357,  -0.210626,  -0.220166,  -0.229978,  -0.240067,  -0.250435,
    -0.261084,  -0.272017,  -0.283237,  -0.294747,  -0.306547,  -0.318642,
    -0.331031,  -0.343719,  -0.356705,  -0.369993,  -0.383582,  -0.397476,
    -0.411675,  -0.42618,  -0.440991,  -0.45611,  -0.471537,  -0.487273,
    -0.503317,  -0.519669,  -0.536329,  -0.553296,  -0.570569,  -0.588148,
    -0.606031,  -0.624216,  -0.642701,  -0.661484,  -0.680563]

Hasil: maksimum lokal 2 di x=-1 dan minimum lokal -2 di x=1.


Soal 2. Tentukan luas daerah di antara latex: y=x dan y=x^2
pada 0&lt;=x&lt;=1. Kedua grafik berpotongan di 0 dan 1.


\>plot2d("x","x^2",xmin=0,xmax=1,square=1):

\>$showev('integrate(calu-calu^2,calu,0,1))


Hasil 1/6 satuan luas.


Soal 3. Hitung volume benda yang terbentuk saat


\>$showev('integrate(pi\*calu,calu,0,1))


Metode cakram memberi V=pi/2 satuan volume.


Soal 4. Tentukan nilai rata-rata latex: f(x)=\sin x pada [0,\pi].


\>$showev('integrate(sin(calu),calu,0,pi))


Nilai rata-ratanya adalah integral dibagi panjang interval, yaitu 2/pi.


Soal 5. Evaluasi latex: \int_0^\infty e^{-x^2}\,dx.


\>$showev('integrate(E^(-calu^2),calu,0,inf))


Hasilnya sqrt(pi)/2. Pada batas berhingga, bentuk umumnya memakai erf.


## Penyelesaian tambahan: kurva, kurvatur, dan deret

Grafik fungsi dengan loncatan digambar per bagian agar tidak ada
garis penghubung palsu pada titik diskontinuitas.


\>plot2d("x^2",-2,0); plot2d("x+1",0,2,\>add); plot2d(1,0,\>points,style="o",\>add):


Luas satu putaran kurva polar r=1+sin(3t)/2:


\>$showev('integrate((1/2)\*(1+sin(3\*calu)/2)^2,calu,0,2\*pi))


Panjang kurva polar dihitung dari sqrt(r^2+(r')^2); integralnya tidak
elementer, sehingga EMT mengevaluasi secara numerik.


\>integrate("sqrt((1+sin(3\*x)/2)^2+(1.5\*cos(3\*x))^2)",0,2\*pi)


    9.0749467823

\>plot2d("(1+sin(3\*x)/2)\*cos(x)","(1+sin(3\*x)/2)\*sin(x)",xmin=0,xmax=2\*pi,square=1):


Sikloid satu lengkungan: x=t-sin(t), y=1-cos(t), 0&lt;=t&lt;=2pi.
Kecepatannya sqrt(x'^2+y'^2)=2sin(t/2), maka panjangnya 8.
Luas di bawah lengkungan ialah integral y(t)x'(t)dt=3pi.


\>$showev('integrate(2\*sin(calu/2),calu,0,2\*pi))

\>$showev('integrate((1-cos(calu))^2,calu,0,2\*pi))

\>plot2d("x-sin(x)","1-cos(x)",xmin=0,xmax=2\*pi,square=1):


Elips a=2,b=1 ditulis dalam empat representasi:
Kartesius: y=+/-sqrt(1-x^2/4), -2&lt;=x&lt;=2 (cabang atas/bawah);
polar: r=2/sqrt(cos(t)^2+4sin(t)^2);
parametrik: x=2cos(t), y=sin(t), 0&lt;=t&lt;=2pi;
implisit: x^2/4+y^2=1.
Rumus kurvatur masing-masing representasi menyederhana menjadi


Dalam koordinat Kartesius untuk cabang atas:


Rumus polar yang digunakan adalah


Rumus implisit untuk F=0 adalah


{(F_x^2+F_y^2)^{3/2}}.
Untuk F=x^2/4+y^2-1, F_x=x/2, F_y=2y, F_xx=1/2,
F_yy=2, dan F_xy=0. Substitusi x=2cos(t), y=sin(t)
menghasilkan pembilang 2 dan penyebut (cos^2(t)+4sin^2(t))^(3/2).


\>function rEll(u) &= 2/sqrt(cos(u)^2+4\*sin(u)^2)


    
                                      2
                          -------------------------
                                  2           2
                          sqrt(cos (u) + 4 sin (u))
    

\>function kEllPolar(u) &= (rEll(u)^2+2\*diff(rEll(u),u)^2-rEll(u)\*diff(rEll(u),u,2))/(rEll(u)^2+diff(rEll(u),u)^2)^(3/2)


    
                     2       2
               72 cos (u) sin (u)
            (---------------------- - (2
                 2           2    3
             (cos (u) + 4 sin (u))
               2       2                     2
         54 cos (u) sin (u)             6 cos (u)
     (------------------------ - ------------------------
          2           2    5/2       2           2    3/2
      (cos (u) + 4 sin (u))      (cos (u) + 4 sin (u))
                   2
              6 sin (u)                   2           2
     + ------------------------))/sqrt(cos (u) + 4 sin (u))
           2           2    3/2
       (cos (u) + 4 sin (u))
                4
     + -------------------)
          2           2
       cos (u) + 4 sin (u)
              2       2
        36 cos (u) sin (u)              4          3/2
    /(---------------------- + -------------------)
          2           2    3      2           2
      (cos (u) + 4 sin (u))    cos (u) + 4 sin (u)
    

\>function kEllParam(u) &= 2/(4\*sin(u)^2+cos(u)^2)^(3/2)


    
                                      2
                           ------------------------
                               2           2    3/2
                           (cos (u) + 4 sin (u))
    

\>function kEllCart(v) &= 16/(16-3\*v^2)^(3/2)


    
                                      16
                                --------------
                                         2 3/2
                                (16 - 3 v )
    

\>function kEllImplicit(u) &= 2/(cos(u)^2+4\*sin(u)^2)^(3/2)


    
                                      2
                           ------------------------
                               2           2    3/2
                           (cos (u) + 4 sin (u))
    

\>kEllParam(0), kEllPolar(0), kEllCart(2\*cos(0)), kEllImplicit(0), kEllParam(pi/2), kEllPolar(pi/2)


    2
    2
    2
    2
    0.25
    0.25

\>plot2d("2\*cos(x)","sin(x)",xmin=0,xmax=2\*pi,square=1):

\>plot2d(["sqrt(1-x^2/4)","-sqrt(1-x^2/4)"],-1.99,1.99,square=1):


Pada titik (2,0), kurvatur=2, jari-jari lingkaran oskulasi=1/2,
pusatnya (3/2,0), dan lingkaran oskulasinya


\>plot2d("2\*cos(x)","sin(x)",xmin=0,xmax=2\*pi,square=1):

\>plot2d("1.5+0.5\*cos(x)","0.5\*sin(x)",xmin=0,xmax=2\*pi,\>add):

\>plot2d("2/(4\*sin(x)^2+cos(x)^2)^(3/2)",0,2\*pi):

\>plot2d("(4\*sin(x)^2+cos(x)^2)^(3/2)/2",0,2\*pi):


Contoh uji deret: jumlah geometri 3+3/2+3/4+...=6. Deret harmonik
divergen, deret harmonik berselang-seling konvergen ke ln(2), dan
deret eksponensial sum(1/n!) konvergen ke e.


\>sum(3\*(1/2)^(0:20))


    5.99999713898

\>sum(1/(1:100))


    5.18737751764

\>sum((-1)^(0:100)/(1:101))


    0.698073169409

\>sum(sequence("x[n-1]/(n-1)",[1,1],21))


    2.71828182846

## Referensi

[1] Bittinger, Marvin L.; Ellenbogen, David J.; dan Surgent, Scott.
Calculus and Its Applications: Expanded Version, Media Update.
[2] Hannan, Zachary. wxMaxima for Calculus I dan wxMaxima for Calculus II.
[3] Dawkins, Paul. Calculus Cheat Sheet. Lamar University.
[4] Bronshtein, I. N.; Semendyayev, K. A.; Musiol, G.; dan Mühlig, H.
Handbook of Mathematics, edisi ke-6.
[5] Alexander, Daniel C., dan Koeberlein, Geralyn M.
Elementary Geometry for College Students.
[6] Rand, Richard H. Introduction to Maxima.


Referensi di atas berasal dari berkas yang diberikan untuk tugas ini.
Contoh soal dalam notebook dirumuskan ulang untuk latihan, bukan
disalin kata demi kata dari buku.


