# Tugas 3 dan 4 Aplikasi Komputer
Nama  : Sri Wahyuni 


NIM   : 25030630104


Kelas : Matematika F


# EMT untuk Perhitungan Aljabar

Pada notebook ini Anda belajar menggunakan EMT untuk melakukan
berbagai perhitungan terkait dengan materi atau topik dalam Aljabar.
Kegiatan yang harus Anda lakukan adalah sebagai berikut:


* 
Membaca secara cermat dan teliti notebook ini;

* 
Menerjemahkan teks bahasa Inggris ke bahasa Indonesia;

* 
Mencoba contoh-contoh perhitungan (perintah EMT) dengan cara
* meng-ENTER setiap perintah EMT yang ada (pindahkan kursor ke baris
* perintah)

* 
Jika perlu Anda dapat memodifikasi perintah yang ada dan memberikan
* keterangan/penjelasan tambahan terkait hasilnya.

* 
Menyisipkan baris-baris perintah baru untuk mengerjakan soal-soal
* Aljabar dari file PDF yang saya berikan;

* 
Memberi catatan hasilnya.

* 
Jika perlu tuliskan soalnya pada teks notebook (menggunakan format
* LaTeX).

* 
Gunakan tampilan hasil semua perhitungan yang eksak atau simbolik
* dengan format LaTeX. (Seperti contoh-contoh pada notebook ini.)


## Contoh pertama

Menyederhanakan bentuk aljabar:


\>$&6\*x^(-3)\*y^5\*-7\*x^2\*y^(-9)


Menjabarkan:


\>$&showev('expand((6\*x^(-3)+y^5)\*(-7\*x^2-y^(-9))))


## Baris Perintah

Satu baris perintah Euler terdiri atas satu atau beberapa perintah Euler
yang diakhiri titik koma ";" atau koma ",". Titik koma mencegah hasil
ditampilkan. Koma setelah perintah terakhir boleh dihilangkan.


Baris perintah berikut hanya menampilkan hasil ekspresi, bukan
penetapan variabel atau perintah pengaturan format.


\>r:=2; h:=4; pi\*r^2\*h/3


    16.7551608191

Antarperintah harus dipisahkan dengan spasi. Baris
perintah berikut menampilkan dua hasil.


\>pi\*2\*r\*h, %+2\*pi\*r\*h // Ingat tanda % menyatakan hasil perhitungan terakhir sebelumnya


    50.2654824574
    100.530964915

Baris perintah dijalankan sesuai urutan saat pengguna menekan Enter. Karena
itu, setiap kali baris kedua dijalankan, nilainya akan berubah.


\>x := 1;

\>x := cos(x) // nilai cosinus (x dalam radian)


    0.540302305868

\>x := cos(x)


    0.857553215846

Jika dua baris dihubungkan dengan "...", keduanya
akan selalu dijalankan secara bersamaan.


\>x := 1.5; ...  
\>   x := (x+2/x)/2, x := (x+2/x)/2, x := (x+2/x)/2, 


    1.41666666667
    1.41421568627
    1.41421356237

Cara ini juga berguna untuk membagi perintah panjang menjadi dua
baris atau lebih. Tekan Ctrl+Enter untuk memisahkan baris pada
posisi kursor, atau Ctrl+Back untuk menggabungkan baris.


Untuk melipat semua perintah multibaris, tekan Ctrl+L. Baris-baris berikutnya
hanya akan terlihat ketika salah satunya aktif. Untuk melipat satu
perintah multibaris, awali baris pertamanya dengan "%+ ".


\>%+ x=4+5; ...  
\>    // Baris ini tidak akan terlihat setelah kursor berpindah dari baris ini


Baris yang diawali %% akan sepenuhnya tidak terlihat.


    81

Euler mendukung perulangan dalam baris perintah selama seluruhnya berada
pada satu baris atau satu perintah multibaris. Dalam program, batasan ini
tidak berlaku. Untuk informasi lebih lanjut, baca pengantar berikut.


\>x=1; for i=1 to 5; x := (x+2/x)/2, end; // menghitung akar 2


    1.5
    1.41666666667
    1.41421568627
    1.41421356237
    1.41421356237

Perintah boleh ditulis dalam beberapa baris. Pastikan baris diakhiri dengan " ...".


\>x := 1.5; // Komentar ditulis di sini sebelum tanda ...  
\>   repeat xnew:=(x+2/x)/2; until xnew~=x; ...  
\>      x := xnew; ...  
\>   end; ...  
\>   x,


    1.41421356237

Struktur percabangan juga dapat digunakan.


\>if E^pi\>pi^E; then "Thought so!", endif;


    Thought so!

Saat menjalankan perintah, kursor boleh berada di posisi mana pun dalam
baris tersebut. Gunakan tombol panah untuk kembali ke perintah sebelumnya
atau berpindah ke perintah berikutnya. Anda juga dapat mengeklik
bagian komentar di atas perintah untuk menuju perintah tersebut.


Ketika kursor digerakkan di sepanjang baris, pasangan kurung buka
dan kurung tutup akan disorot. Perhatikan juga baris status. Setelah
kurung buka pada fungsi sqrt(), baris status menampilkan petunjuk
penggunaan fungsi. Jalankan perintah dengan menekan Enter.


\>sqrt(sin(10°)/cos(20°))


    0.429875017772

Untuk melihat bantuan bagi perintah terakhir, buka jendela bantuan
dengan F1. Di sana, Anda dapat memasukkan teks pencarian. Pada baris
kosong, bantuan untuk jendela bantuan akan ditampilkan. Tekan
Esc untuk mengosongkan baris atau menutup jendela bantuan.


Anda dapat mengeklik dua kali perintah apa pun untuk membuka bantuannya.
Cobalah klik dua kali perintah exp pada baris perintah di bawah ini.


\>exp(log(2.5))


    2.5

Anda juga dapat menyalin dan menempel di Euler. Gunakan Ctrl+C dan Ctrl+V.
Untuk memilih teks, seret tetikus atau gunakan Shift bersama tombol panah.
Bagian yang diapit kurung dan sedang disorot juga dapat disalin.


## Sintaks Dasar

Euler mengenali fungsi matematika yang umum. Seperti terlihat sebelumnya, fungsi
trigonometri bekerja dalam radian atau derajat. Untuk menyatakan derajat, tambahkan
simbol derajat (dengan tombol F7) pada nilai, atau gunakan fungsi rad(x). Fungsi
akar kuadrat di Euler disebut sqrt. Bentuk x^(1/2) juga dapat digunakan.


Untuk memberikan nilai pada variabel, gunakan "=" atau ":=". Demi kejelasan, pengantar ini menggunakan
bentuk kedua. Spasi dalam ekspresi tidak berpengaruh, tetapi antarperintah harus dipisahkan spasi.


Beberapa perintah pada satu baris dipisahkan dengan "," atau ";".
Titik koma meniadakan tampilan hasil perintah. Pada akhir baris
perintah, koma dianggap ada apabila tidak diakhiri titik koma.


\>g:=9.81; t:=2.5; 1/2\*g\*t^2


    30.65625

EMT menggunakan sintaks pemrograman untuk menuliskan ekspresi. Untuk memasukkan


Anda harus menempatkan kurung dengan benar dan menggunakan / untuk pecahan. Gunakan sorotan
kurung sebagai bantuan. Perhatikan bahwa konstanta Euler e dinamai E dalam EMT.


\>E^2\*(1/(3+4\*log(0.6))+1/7)


    8.77908249441

Untuk menghitung ekspresi rumit seperti


Anda perlu menuliskannya dalam bentuk satu baris perintah.


\>((1/7 + 1/8 + 2) / (1/3 + 1/2))^2 \* pi


    23.2671801626

Tempatkan tanda kurung dengan cermat pada subekspresi yang harus dihitung terlebih
dahulu. EMT membantu dengan menyorot ekspresi yang diakhiri oleh kurung
tutup. Anda juga harus mengetikkan nama "pi" untuk lambang Yunani pi.


Hasil perhitungan ini berupa bilangan titik mengambang (floating
point). Secara bawaan, hasil dicetak dengan ketelitian sekitar
12 digit. Pada baris perintah berikut, kita juga mempelajari
cara merujuk hasil sebelumnya dalam baris yang sama.


\>1/3+1/7, fraction %


    0.47619047619
    10/21

Perintah Euler dapat berupa ekspresi atau perintah dasar. Ekspresi
tersusun dari operator dan fungsi. Jika diperlukan, gunakan tanda
kurung agar urutan perhitungan benar. Jika ragu, sebaiknya
gunakan kurung. Perhatikan bahwa EMT menyorot pasangan kurung
buka dan tutup ketika Anda menyunting baris perintah.


\>(cos(pi/4)+1)^3\*(sin(pi/4)+1)^2


    14.4978445072

Operator numerik Euler meliputi


+ sebagai operator plus satu operand atau operator penjumlahan


- sebagai operator minus satu operand atau operator pengurangan


 *, /


. untuk perkalian matriks


a^b untuk perpangkatan dengan a positif atau b bilangan bulat (a**b juga berlaku)


n! sebagai operator faktorial


dan masih banyak lagi.


Berikut beberapa fungsi yang mungkin Anda perlukan. Masih banyak fungsi lainnya.


 sin,cos,tan,atan,asin,acos,rad,deg  
 log,exp,log10,sqrt,logbase  
 bin,logbin,logfac,mod,floor,ceil,round,abs,sign  
 conj,re,im,arg,conj,real,complex  
 beta,betai,gamma,complexgamma,ellrf,ellf,ellrd,elle  
 bitand,bitor,bitxor,bitnot  

Sebagian perintah memiliki nama alternatif, misalnya ln untuk log.


\>ln(E^2), arctan(tan(0.5))


    2
    0.5

\>sin(30°)


    0.5

Pastikan menggunakan tanda kurung biasa jika urutan perhitungan meragukan!
Bentuk berikut tidak sama dengan (2^3)^4, yang merupakan urutan bawaan untuk
2^3^4 dalam EMT (beberapa sistem numerik menggunakan urutan sebaliknya).


\>2^3^4, (2^3)^4, 2^(3^4)


    2.41785163923e+24
    4096
    2.41785163923e+24

## Bilangan Real

Jenis data utama dalam Euler adalah bilangan real. Bilangan real direpresentasikan
dengan format IEEE dengan ketelitian sekitar 16 digit desimal.


\>longest 1/3


         0.3333333333333333 

Representasi internalnya menggunakan 8 byte.


\>printdual(1/3)


    1.0101010101010101010101010101010101010101010101010101*2^-2

\>printhex(1/3)


    5.5555555555554*16^-1

## String (Teks)

Sebuah string dalam Euler ditulis menggunakan tanda kutip "...".


\>"A string can contain anything."


    A string can contain anything.

String dapat digabungkan dengan | atau +. Cara ini juga berlaku untuk
bilangan, yang dalam proses tersebut diubah menjadi string.


\>"The area of the circle with radius " + 2 + " cm is " + pi\*4 + " cm^2."


    The area of the circle with radius 2 cm is 12.5663706144 cm^2.

Fungsi print juga mengubah bilangan menjadi string. Fungsi
ini dapat menerima jumlah digit, jumlah tempat (0 untuk
keluaran rapat), serta satuan jika diperlukan.


\>"Golden Ratio : " + print((1+sqrt(5))/2,5,0)


    Golden Ratio : 1.61803

Ada string khusus bernama none yang tidak ditampilkan. Nilai ini dikembalikan
oleh sejumlah fungsi ketika hasilnya tidak diperlukan. (Nilai tersebut dikembalikan
secara otomatis jika fungsi tidak memiliki pernyataan return.)


\>none


Untuk mengubah string menjadi bilangan, cukup evaluasi string tersebut.
Cara ini juga berlaku untuk ekspresi (lihat di bawah).


\>"1234.5"()


    1234.5

Untuk mendefinisikan vektor string, gunakan notasi vektor [...].


\>v:=["affe","charlie","bravo"]


    affe
    charlie
    bravo

Vektor string kosong dituliskan sebagai [none].
Vektor-vektor string dapat digabungkan.


\>w:=[none]; w|v|v


    affe
    charlie
    bravo
    affe
    charlie
    bravo

String dapat memuat karakter Unicode. Secara internal,
string ini berisi kode UTF-8. Untuk membuat string semacam
itu, gunakan u"..." dan salah satu entitas HTML.


String Unicode dapat digabungkan seperti string lainnya.


\>u"&alpha; = " + 45 + u"&deg;" // pdfLaTeX mungkin gagal menampilkan secara benar


    α = 45°

Dalam komentar, entitas seperti α, β, dan sebagainya juga dapat digunakan. Ini bisa menjadi
alternatif cepat untuk LaTeX. (Penjelasan lebih lanjut tentang komentar tersedia di bawah.)


Tersedia sejumlah fungsi untuk membuat atau menganalisis string Unicode. Fungsi
strtochar() mengenali string Unicode dan mengonversinya dengan benar.


\>v=strtochar(u"&Auml; is a German letter")


    [196,  32,  105,  115,  32,  97,  32,  71,  101,  114,  109,  97,  110,
    32,  108,  101,  116,  116,  101,  114]

Hasilnya adalah vektor bilangan Unicode.
Fungsi kebalikannya adalah chartoutf().


\>v[1]=strtochar(u"&Uuml;")[1]; chartoutf(v)


    Ü is a German letter

Fungsi utf() dapat mengubah string dalam variabel
yang berisi entitas menjadi string Unicode.


\>s="We have &alpha;=&beta;."; utf(s) // pdfLaTeX mungkin gagal menampilkan secara benar


    We have α=β.

Entitas numerik juga dapat digunakan.


\>u"&#196;hnliches"


    Ähnliches

## Nilai Boolean

Nilai Boolean dalam Euler direpresentasikan dengan 1=true (benar) atau
0=false (salah). String dapat dibandingkan sebagaimana bilangan.


\>2<1, "apel"<"banana"


    0
    1

Operator "dan" menggunakan "&amp;&amp;" dan operator "atau" menggunakan "||", seperti dalam
bahasa C. (Kata "and" dan "or" hanya dapat digunakan dalam kondisi "if".)


\>2<E && E<3


    1

Operator Boolean mengikuti aturan bahasa matriks.


\>(1:10)\>5, nonzeros(%)


    [0,  0,  0,  0,  0,  1,  1,  1,  1,  1]
    [6,  7,  8,  9,  10]

Anda dapat menggunakan fungsi nonzeros() untuk mengambil elemen tertentu
dari vektor. Pada contoh ini, kita menggunakan kondisi isprime(n).


\>N=2|3:2:99 // N berisi elemen 2 dan bilangan2 ganjil dari 3 s.d. 99


    [2,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29,
    31,  33,  35,  37,  39,  41,  43,  45,  47,  49,  51,  53,  55,  57,
    59,  61,  63,  65,  67,  69,  71,  73,  75,  77,  79,  81,  83,  85,
    87,  89,  91,  93,  95,  97,  99]

\>N[nonzeros(isprime(N))] //pilih anggota2 N yang prima


    [2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47,
    53,  59,  61,  67,  71,  73,  79,  83,  89,  97]

## Format Keluaran

Format keluaran bawaan EMT menampilkan 12 digit. Untuk memastikan
bahwa format bawaan digunakan, kita mengatur ulang formatnya.


\>defformat; pi


    3.14159265359

Secara internal, EMT menggunakan standar IEEE untuk bilangan
presisi ganda dengan sekitar 16 digit desimal. Untuk melihat
seluruh digit, gunakan perintah "longestformat" atau operator
"longest" untuk menampilkan hasil dalam format terpanjang.


\>longest pi


          3.141592653589793 

Berikut representasi heksadesimal internal dari bilangan presisi ganda.


\>printhex(pi)


    3.243F6A8885A30*16^0

Format keluaran dapat diubah secara permanen dengan perintah format.


\>format(12,5); 1/3, pi, sin(1)


        0.33333 
        3.14159 
        0.84147 

Format bawaannya adalah format(12).


\>format(12); 1/3


    0.333333333333

Fungsi seperti "shortestformat", "shortformat", dan "longformat"
berlaku untuk vektor dengan cara berikut.


\>shortestformat; random(3,8)


      0.66    0.2   0.89   0.28   0.53   0.31   0.44    0.3 
      0.28   0.88   0.27    0.7   0.22   0.45   0.31   0.91 
      0.19   0.46  0.095    0.6   0.43   0.73   0.47   0.32 

Format bawaan untuk skalar adalah format(12), tetapi dapat diubah.


\>setscalarformat(5); pi


    3.1416

Fungsi "longestformat" juga mengatur format skalar.


\>longestformat; pi


    3.141592653589793

Sebagai referensi, berikut daftar format keluaran yang paling penting.


 shortestformat shortformat longformat, longestformat  
 format(length,digits) goodformat(length)  
 fracformat(length)  
 defformat  

Ketelitian internal EMT sekitar 16 tempat desimal, sesuai standar
IEEE. Bilangan disimpan dalam format internal ini.


Namun, format keluaran EMT dapat diatur dengan fleksibel.


\>longestformat; pi,


    3.141592653589793

\>format(10,5); pi


      3.14159 

Format bawaannya adalah defformat().


\>defformat; // format bawaan


Ada operator singkat untuk menampilkan satu nilai saja. Operator
"longest" menampilkan semua digit bilangan yang valid.


\>longest pi^2/2


          4.934802200544679 

Ada pula operator singkat untuk mencetak hasil dalam format
pecahan. Kita sudah menggunakannya sebelumnya.


\>fraction 1+1/2+1/3+1/4


    25/12

Karena format internal menggunakan sistem biner untuk menyimpan bilangan,
nilai 0.1 tidak direpresentasikan secara eksak. Galatnya sedikit
terakumulasi, seperti terlihat dalam perhitungan berikut.


\>longest 0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


     -1.110223024625157e-16 

Namun, dengan "longformat" bawaan, perbedaan ini tidak terlihat. Untuk
kemudahan, bilangan yang sangat kecil ditampilkan sebagai 0.


\>0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


    0

# Ekspresi

String atau nama variabel dapat digunakan untuk menyimpan ekspresi matematika
yang bisa dievaluasi oleh EMT. Untuk mengevaluasinya, gunakan tanda kurung setelah
ekspresi. Jika string dimaksudkan sebagai ekspresi, sebaiknya beri nama "fx",
"fxy", dan sebagainya. Ekspresi memiliki prioritas terhadap fungsi.


Variabel global dapat digunakan dalam evaluasi.


\>r:=2; fx:="pi\*r^2"; longest fx()


          12.56637061435917 

Parameter diberikan ke x, y, dan z secara berurutan. Parameter
tambahan dapat diberikan dengan parameter bernama.


\>fx:="a\*sin(x)^2"; fx(5,a=-1)


    -0.919535764538

Perhatikan bahwa ekspresi selalu menggunakan variabel global meskipun
ada variabel lokal dengan nama sama di dalam fungsi. (Jika
tidak, evaluasi ekspresi di dalam fungsi dapat menghasilkan
nilai yang sangat membingungkan bagi pemanggil fungsi.)


\>at:=4; function f(expr,x,at) := expr(x); ...  
\>   f("at\*x^2",3,5) // menghitung 4\*3^2, bukan 5\*3^2


    36

Jika ingin menggunakan nilai "at" yang berbeda dari
nilai global, Anda harus menambahkan "at=value".


\>at:=4; function f(expr,x,a) := expr(x,at=a); ...  
\>   f("at\*x^2",3,5)


    45

Sebagai referensi, perlu diketahui bahwa kumpulan pemanggilan fungsi (dibahas di bagian
lain) dapat memuat ekspresi. Jadi, contoh di atas dapat ditulis sebagai berikut.


\>at:=4; function f(expr,x) := expr(x); ...  
\>   f({{"at\*x^2",at=5}},3)


    45

Ekspresi dalam x sering digunakan seperti fungsi. Perhatikan bahwa mendefinisikan


fungsi dengan nama sama seperti ekspresi simbolik global akan menghapus variabel
tersebut agar tidak terjadi kebingungan antara ekspresi simbolik dan fungsi.


\>f &= 5\*x;

\>function f(x) := 6\*x;

\>f(2)


    12

Sesuai konvensi, ekspresi simbolik atau numerik sebaiknya diberi nama fx, fxy,
dan sebagainya. Pola penamaan ini sebaiknya tidak digunakan untuk fungsi.


\>fx &= diff(x^x,x); $&fx


Bentuk khusus ekspresi memungkinkan variabel apa saja menjadi parameter
tanpa nama saat ekspresi dievaluasi, tidak terbatas pada "x", "y", dan
seterusnya. Untuk itu, awali ekspresi dengan "@(variables) ...".


\>"@(a,b) a^2+b^2", %(4,5)


    @(a,b) a^2+b^2
    41

Dengan cara ini, ekspresi dalam variabel lain dapat dimanipulasi
untuk fungsi EMT yang memerlukan ekspresi dalam "x".


Cara paling sederhana mendefinisikan fungsi adalah menyimpan rumusnya
dalam ekspresi simbolik atau numerik. Jika variabel utamanya
x, ekspresi tersebut dapat dievaluasi seperti fungsi.


Seperti terlihat pada contoh berikut, variabel
global dapat diakses selama evaluasi.


\>fx &= x^3-a\*x;  ...  
\>   a=1.2; fx(0.5)


    -0.475

Semua variabel lain dalam ekspresi dapat ditentukan
saat evaluasi menggunakan parameter bernama.


\>fx(0.5,a=1.1)


    -0.425

Sebuah ekspresi tidak harus bersifat simbolik. Ini
diperlukan jika ekspresi memuat fungsi yang hanya
dikenal oleh mesin numerik, bukan oleh Maxima.


# Matematika Simbolik

EMT melakukan perhitungan matematika simbolik dengan bantuan Maxima. Untuk
rinciannya, mulailah dari tutorial berikut atau baca referensi Maxima.
Pengguna yang mahir Maxima perlu memperhatikan adanya perbedaan sintaks
antara Maxima asli dan sintaks bawaan ekspresi simbolik di EMT.


Perhitungan simbolik terintegrasi dalam Euler melalui tanda
&amp;. Setiap ekspresi yang diawali &amp; adalah ekspresi simbolik,
yang dievaluasi dan ditampilkan oleh Maxima.


Pertama, Maxima memiliki aritmetika dengan ketelitian tak
terbatas yang mampu menangani bilangan sangat besar.


\>$&44!


Dengan demikian, hasil perhitungan yang besar dapat diperoleh secara eksak. Mari kita hitung


\>$& 44!/(34!\*10!) // nilai C(44,10)


Tentu saja, Maxima memiliki fungsi yang lebih efisien
untuk ini (begitu pula bagian numerik EMT).


\>$binomial(44,10) //menghitung C(44,10) menggunakan fungsi binomial()


Untuk mempelajari fungsi tertentu, klik dua kali nama fungsi tersebut.
Misalnya, klik dua kali "&amp;binomial" pada baris perintah sebelumnya.
Dokumentasi Maxima yang disediakan pengembang program akan terbuka.


Anda akan mengetahui bahwa bentuk berikut juga berlaku.


\>$binomial(x,3) // C(x,3)


Jika ingin mengganti x dengan nilai tertentu, gunakan "with".


\>$&binomial(x,3) with x=10 // substitusi x=10 ke C(x,3)


Dengan cara ini, penyelesaian suatu persamaan dapat digunakan dalam persamaan lain.


Ekspresi simbolik ditampilkan Maxima dalam bentuk dua dimensi (2D).
Hal ini disebabkan oleh penanda simbolik khusus pada string.


Seperti terlihat pada contoh sebelumnya dan berikutnya, jika LaTeX terpasang,
Anda dapat menampilkan ekspresi simbolik dengan LaTeX. Jika tidak
terpasang, perintah berikut akan menampilkan pesan kesalahan.


Untuk menampilkan ekspresi simbolik menggunakan LaTeX, letakkan $
di depan &amp; (atau tanda &amp; boleh dihilangkan) sebelum perintah. Jangan
jalankan perintah Maxima dengan $ jika LaTeX tidak terpasang.


\>$(3+x)/(x^2+1)


Ekspresi simbolik diuraikan oleh Euler. Jika memerlukan sintaks yang rumit dalam sebuah
ekspresi, Anda dapat mengapit ekspresi tersebut dengan "...". Penggunaan lebih dari
sekadar ekspresi sederhana memang dimungkinkan, tetapi sangat tidak dianjurkan.


\>&"v := 5; v^2"


    
                                      25
    

Sebagai pelengkap, ekspresi simbolik juga dapat digunakan dalam program,
tetapi harus diapit tanda kutip. Selain itu, jika memungkinkan,
memanggil Maxima pada waktu kompilasi jauh lebih efisien.


\>$&expand((1+x)^4), $&factor(diff(%,x)) // diff: turunan, factor: faktor


Sekali lagi, % merujuk pada hasil sebelumnya.


Untuk mempermudah, kita menyimpan penyelesaian ke dalam variabel
simbolik. Variabel simbolik didefinisikan dengan "&amp;=".


\>fx &= (x+1)/(x^4+1); $&fx


Ekspresi simbolik dapat digunakan di dalam ekspresi simbolik lain.


\>$&factor(diff(fx,x))


Perintah Maxima juga dapat dimasukkan secara langsung. Awali
baris perintah dengan "::". Sintaks Maxima disesuaikan
dengan sintaks EMT (disebut "mode kompatibilitas").


\>&factor(20!)


    
                             2432902008176640000
    

\>::: factor(10!)


    
                                   8  4  2
                                  2  3  5  7
    

\>:: factor(20!)


    
                            18  8  4  2
                           2   3  5  7  11 13 17 19
    

Jika sudah mahir menggunakan Maxima, Anda mungkin ingin menggunakan
sintaks asli Maxima. Anda dapat melakukannya dengan ":::".


\>::: av:g$ av^2;


    
                                       2
                                      g
    

\>fx &= x^3\*exp(x), $fx


    
                                     3  x
                                    x  E
    

Variabel semacam itu dapat digunakan dalam ekspresi simbolik
lain. Perhatikan bahwa pada perintah berikut, ruas kanan
&amp;= dievaluasi sebelum nilainya ditetapkan ke Fx.


\>&(fx with x=5), $%, &float(%)


    
                                         5
                                    125 E
    
    
                              18551.64488782208
    

\>fx(5)


    18551.6448878

Untuk mengevaluasi ekspresi dengan nilai variabel
tertentu, gunakan operator "with".


Baris perintah berikut juga menunjukkan bahwa Maxima dapat
mengevaluasi ekspresi secara numerik dengan float().


\>&(fx with x=10)-(fx with x=5), &float(%)


    
                                    10        5
                              1000 E   - 125 E
    
    
                             2.20079141499189e+7
    

\>$factor(diff(fx,x,2))


Untuk memperoleh kode LaTeX dari suatu ekspresi, gunakan perintah tex.


\>tex(fx)


    x^3\,e^{x}

Ekspresi simbolik dapat dievaluasi seperti ekspresi numerik.


\>fx(0.5)


    0.206090158838

Pada ekspresi simbolik, cara tersebut tidak berlaku karena Maxima
tidak mendukungnya. Sebagai gantinya, gunakan sintaks "with"
(bentuk yang lebih mudah dari perintah at(...) pada Maxima).


\>$&fx with x=1/2


Penetapan nilai juga dapat dilakukan secara simbolik.


\>$&fx with x=1+t


Perintah solve menyelesaikan ekspresi simbolik terhadap suatu
variabel dalam Maxima. Hasilnya berupa vektor penyelesaian.


\>$&solve(x^2+x=4,x)


Bandingkan dengan perintah numerik "solve" pada Euler, yang
memerlukan nilai awal dan, jika perlu, nilai target.


\>solve("x^2+x",1,y=4)


    1.56155281281

Nilai numerik dari penyelesaian simbolik dapat dihitung dengan mengevaluasi
hasil simboliknya. Euler akan melewati bagian penetapan seperti x=.
Jika nilai numerik tidak diperlukan untuk perhitungan berikutnya,
Anda juga dapat meminta Maxima menentukan nilai numeriknya.


\>sol &= solve(x^2+2\*x=4,x); $&sol, sol(), $&float(sol)


    [-3.23607,  1.23607]

Untuk mengambil satu penyelesaian simbolik tertentu, gunakan "with" dan suatu indeks.


\>$&solve(x^2+x=1,x), x2 &= x with %[2]; $&x2


Untuk menyelesaikan sistem persamaan, gunakan vektor
persamaan. Hasilnya berupa vektor penyelesaian.


\>sol &= solve([x+y=3,x^2+y^2=5],[x,y]); $&sol, $&x\*y with sol[1]


Ekspresi simbolik dapat memiliki penanda yang menentukan perlakuan khusus dalam Maxima.
Sebagian penanda dapat digunakan sebagai perintah, sedangkan sebagian lainnya tidak.
Penanda ditambahkan dengan "|" (bentuk yang lebih mudah dari "ev(...,flags)").


\>$& diff((x^3-1)/(x+1),x) //turunan bentuk pecahan

\>$& diff((x^3-1)/(x+1),x) | ratsimp //menyederhanakan pecahan

\>$&factor(%)


# Fungsi

Dalam EMT, fungsi adalah program yang didefinisikan menggunakan perintah
"function". Fungsi dapat ditulis dalam satu baris atau beberapa


baris. Fungsi satu baris dapat berupa fungsi numerik maupun simbolik.
Fungsi numerik satu baris didefinisikan dengan ":=".


\>function f(x) := x\*sqrt(x^2+1)


Sebagai gambaran, berikut semua cara mendefinisikan fungsi satu baris.
Fungsi tersebut dapat dievaluasi seperti fungsi bawaan Euler lainnya.


\>f(2)


    4.472135955

Fungsi ini juga bekerja untuk vektor sesuai aturan bahasa matriks Euler, karena
ekspresi yang digunakan dalam fungsi tersebut telah divektorisasi.


\>f(0:0.1:1)


    [0,  0.100499,  0.203961,  0.313209,  0.430813,  0.559017,  0.699714,
    0.854459,  1.0245,  1.21083,  1.41421]

Fungsi dapat digambarkan dalam grafik. Sebagai pengganti
ekspresi, cukup berikan nama fungsinya.


Berbeda dengan ekspresi simbolik atau numerik,
nama fungsi harus dituliskan sebagai string.


\>solve("f",1,y=1)


    0.786151377757

Secara bawaan, jika ingin menimpa fungsi bawaan, Anda harus menambahkan
kata kunci "overwrite". Menimpa fungsi bawaan berisiko menimbulkan
masalah pada fungsi lain yang bergantung padanya.


Anda tetap dapat memanggil fungsi bawaan dengan awalan
"_..." jika fungsi tersebut berada dalam inti Euler.


\>function overwrite sin (x) := \_sin(x°) // mendefinisikan ulang sinus dalam satuan derajat

\>sin(45)


    0.707106781187

Sebaiknya kita menghapus pendefinisian ulang fungsi sin ini.


\>forget sin; sin(pi/4)


    0.707106781187

## Parameter Bawaan

Fungsi numerik dapat memiliki parameter bawaan.


\>function f(x,a=1) := a\*x^2


Jika parameter ini dihilangkan, nilai bawaannya akan digunakan.


\>f(4)


    16

Menetapkan nilai parameter akan menggantikan nilai bawaannya.


\>f(4,5)


    80

Parameter bernama juga akan menggantikan nilai bawaan. Fitur ini
digunakan oleh banyak fungsi Euler, seperti plot2d dan plot3d.


\>f(4,a=1)


    16

Jika suatu variabel bukan parameter, variabel tersebut harus bersifat
global. Fungsi satu baris dapat mengakses variabel global.


\>function f(x) := a\*x^2

\>a=6; f(2)


    24

Namun, parameter bernama akan menggantikan nilai global.


Jika argumen tidak tercantum dalam daftar parameter yang telah
ditetapkan, argumen tersebut harus dideklarasikan dengan ":="!


\>f(2,a:=5)


    20

Fungsi simbolik didefinisikan dengan "&amp;=". Fungsi tersebut didefinisikan
di Euler dan Maxima, serta dapat digunakan pada keduanya. Ekspresi
pendefinisi diproses oleh Maxima sebelum fungsi ditetapkan.


\>function g(x) &= x^3-x\*exp(-x); $&g(x)


Fungsi simbolik dapat digunakan dalam ekspresi simbolik.


\>$&diff(g(x),x), $&% with x=4/3


Fungsi simbolik juga dapat digunakan dalam ekspresi numerik. Tentu saja,
hal ini hanya berlaku jika EMT dapat menafsirkan seluruh isi fungsinya.


\>g(5+g(1))


    178.635099908

Fungsi simbolik dapat digunakan untuk mendefinisikan fungsi atau ekspresi simbolik lain.


\>function G(x) &= factor(integrate(g(x),x)); $&G(c) // integrate: mengintegralkan


\>solve(&g(x),0.5)


    0.703467422498

Bentuk berikut juga berlaku karena Euler menggunakan ekspresi
simbolik di dalam fungsi g apabila tidak menemukan variabel
simbolik g, tetapi menemukan fungsi simbolik g.


\>solve(&g,0.5)


    0.703467422498

\>function P(x,n) &= (2\*x-1)^n; $&P(x,n)

\>function Q(x,n) &= (x+2)^n; $&Q(x,n)

\>$&P(x,4), $&expand(%)

\>P(3,4)


    625

\>$&P(x,4)+ Q(x,3), $&expand(%)

\>$&P(x,4)-Q(x,3), $&expand(%), $&factor(%)

\>$&P(x,4)\*Q(x,3), $&expand(%), $&factor(%)

\>$&P(x,4)/Q(x,1), $&expand(%), $&factor(%)

\>function f(x) &= x^3-x; $&f(x)


Dengan &amp;=, fungsi menjadi simbolik dan dapat
digunakan dalam ekspresi simbolik lain.


\>$&integrate(f(x),x)


Dengan :=, fungsi menjadi numerik. Contoh
yang baik adalah integral tentu seperti


yang tidak dapat dievaluasi secara simbolik.


Jika fungsi didefinisikan ulang dengan kata kunci "map", fungsi tersebut
dapat digunakan untuk vektor x. Secara internal, fungsi dipanggil
sekali untuk setiap nilai x, dan hasilnya disimpan dalam vektor.


\>function map f(x) := integrate("x^x",1,x)

\>f(0:0.5:2)


    [-0.783431,  -0.410816,  0,  0.676863,  2.05045]

Fungsi dapat memiliki nilai bawaan untuk parameternya.


\>function mylog (x,base=10) := ln(x)/ln(base);


Kini fungsi dapat dipanggil dengan atau tanpa parameter "base".


\>mylog(100), mylog(2^6.7,2)


    2
    6.7

Selain itu, parameter bernama juga dapat digunakan.


\>mylog(E^2,base=E)


    2

Sering kali kita ingin menerapkan fungsi pada vektor di suatu bagian, tetapi pada
elemen tunggal di bagian lain. Hal ini dimungkinkan dengan parameter vektor.


\>function f([a,b]) &= a^2+b^2-a\*b+b; $&f(a,b), $&f(x,y)


Fungsi simbolik semacam ini dapat digunakan untuk variabel simbolik.


Namun, fungsi tersebut juga dapat digunakan untuk vektor numerik.


\>v=[3,4]; f(v)


    17

Ada pula fungsi yang sepenuhnya simbolik dan tidak dapat digunakan secara numerik.


\>function lapl(expr,x,y) &&= diff(expr,x,2)+diff(expr,y,2)//turunan parsial kedua


    
                     diff(expr, y, 2) + diff(expr, x, 2)
    

\>$&realpart((x+I\*y)^4), $&lapl(%,x,y)


Namun, tentu saja fungsi tersebut dapat digunakan dalam ekspresi
simbolik atau untuk mendefinisikan fungsi simbolik.


\>function f(x,y) &= factor(lapl((x+y^2)^5,x,y)); $&f(x,y)


Sebagai rangkuman:


* 
&amp;= mendefinisikan fungsi simbolik,

* 
:= mendefinisikan fungsi numerik,

* 
&amp;&amp;= mendefinisikan fungsi yang sepenuhnya simbolik.


# Menyelesaikan Ekspresi

Ekspresi dapat diselesaikan secara numerik maupun simbolik.


Untuk menyelesaikan ekspresi sederhana dengan satu variabel, gunakan
fungsi solve(). Fungsi ini membutuhkan nilai awal untuk memulai
pencarian. Secara internal, solve() menggunakan metode secant.


\>solve("x^2-2",1)


    1.41421356237

Cara ini juga berlaku untuk ekspresi simbolik. Perhatikan fungsi berikut.


\>$&solve(x^2=2,x)

\>$&solve(x^2-2,x)

\>$&solve(a\*x^2+b\*x+c=0,x)

\>$&solve([a\*x+b\*y=c,d\*x+e\*y=f],[x,y])


\>px &= 4\*x^8+x^7-x^4-x; $&px


Sekarang kita mencari titik ketika nilai polinomial sama dengan 2. Pada solve(),
nilai target bawaan y=0 dapat diganti dengan variabel bernama. Kita menggunakan


y=2 dan memeriksanya dengan mengevaluasi polinomial pada hasil sebelumnya.


\>solve(px,1,y=2), px(%)


    0.966715594851
    2

Menyelesaikan ekspresi secara simbolik menghasilkan daftar penyelesaian.
Kita menggunakan penyelesai simbolik solve() yang disediakan Maxima.


\>sol &= solve(x^2-x-1,x); $&sol


Cara termudah mendapatkan nilai numeriknya adalah dengan mengevaluasi
penyelesaian secara numerik seperti sebuah ekspresi.


\>longest sol()


        -0.6180339887498949       1.618033988749895 

Untuk menggunakan penyelesaian secara simbolik dalam
ekspresi lain, cara termudah adalah memakai "with".


\>$&x^2 with sol[1], $&expand(x^2-x-1 with sol[2])


Penyelesaian sistem persamaan secara simbolik dapat dilakukan
dengan vektor persamaan dan fungsi solve() simbolik. Jawabannya
berupa daftar yang berisi daftar persamaan.


\>$&solve([x+y=2,x^3+2\*y+x=4],[x,y])


Fungsi f() dapat mengakses variabel global. Namun, sering
kali kita ingin menggunakan parameter lokal.


dengan a=3.


\>function f(x,a) := x^a-a^x;


Salah satu cara memberikan parameter tambahan ke f() adalah memakai daftar berisi
nama fungsi dan parameternya (cara lain adalah parameter titik koma).


\>solve({{"f",3}},2,y=0.1)


    2.54116291558

Cara ini juga berlaku untuk ekspresi, tetapi harus menggunakan elemen daftar bernama.
(Penjelasan lebih lanjut mengenai daftar ada dalam tutorial sintaks EMT.)


\>solve({{"x^a-a^x",a=3}},2,y=0.1)


    2.54116291558

# Menyelesaikan Pertidaksamaan

Untuk menyelesaikan pertidaksamaan, EMT tidak akan dapat melakukannya,
melainkan dengan bantuan Maxima, artinya secara eksak (simbolik).
Perintah Maxima yang digunakan adalah fourier_elim(), yang harus
dipanggil dengan perintah "load(fourier_elim)" terlebih dahulu.


\>&load(fourier\_elim)


    
            C:/Program Files/Euler x64/maxima/share/maxima/5.35.1/share/f\
    ourier_elim/fourier_elim.lisp
    

\>$&fourier\_elim([x^2 - 1\>0],[x]) // x^2-1 \> 0

\>$&fourier\_elim([x^2 - 1<0],[x]) // x^2-1 < 0

\>$&fourier\_elim([x^2 - 1 # 0],[x]) // x^-1 <\> 0

\>$&fourier\_elim([x # 6],[x])

\>$&fourier\_elim([x < 1, x \> 1],[x]) // tidak memiliki penyelesaian

\>$&fourier\_elim([minf < x, x < inf],[x]) // solusinya R

\>$&fourier\_elim([x^3 - 1 \> 0],[x])

\>$&fourier\_elim([cos(x) < 1/2],[x]) // ??? gagal


\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[x,y]) // sistem pertidaksamaan

\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[y,x])

\>$&fourier\_elim((x + y < 5) and (x - y \>8),[x,y])

\>$&fourier\_elim(((x + y < 5) and x < 1) or  (x - y \>8),[x,y])

\>&fourier\_elim([max(x,y) \> 6, x # 8, abs(y-1) \> 12],[x,y])


    
            [6 &lt; x, x &lt; 8, y &lt; - 11] or [8 &lt; x, y &lt; - 11]
     or [x &lt; 8, 13 &lt; y] or [x = y, 13 &lt; y] or [8 &lt; x, x &lt; y, 13 &lt; y]
     or [y &lt; x, 13 &lt; y]
    

\>$&fourier\_elim([(x+6)/(x-9) <= 6],[x])


# Bahasa Matriks

Dokumentasi inti EMT memuat pembahasan terperinci
tentang bahasa matriks Euler.


Vektor dan matriks dituliskan dengan tanda kurung siku. Antarelemen dipisahkan
dengan koma, sedangkan antarbaris dipisahkan dengan titik koma.


\>A=[1,2;3,4]


                1             2 
                3             4 

Perkalian matriks ditandai dengan titik.


\>b=[3;4]


                3 
                4 

\>b' // transpos b


    [3,  4]

\>inv(A) // invers A


               -2             1 
              1.5          -0.5 

\>A.b //perkalian matriks


               11 
               25 

\>A.inv(A)


                1             0 
                0             1 

Prinsip utama bahasa matriks adalah semua fungsi dan operator
bekerja pada setiap elemen secara bersesuaian.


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

\>A\*A //perkalin elemen-elemen matriks seletak


                1             4 
                9            16 

Ini bukan perkalian matriks, melainkan perkalian elemen
demi elemen. Hal yang sama berlaku untuk vektor.


\>b^2 // perpangkatan elemen-elemen matriks/vektor


                9 
               16 

Jika salah satu operand berupa vektor atau skalar,
nilainya akan diperluas secara alami.


\>2\*A


                2             4 
                6             8 

Misalnya, jika operand berupa vektor kolom,
elemennya diterapkan pada seluruh baris A.


\>[1,2]\*A


                1             4 
                3             8 

Jika berupa vektor baris, elemennya diterapkan pada seluruh kolom A.


\>A\*[2,3]


                2             6 
                6            12 

Perkalian ini dapat dibayangkan seolah-olah vektor baris
v digandakan menjadi matriks berukuran sama dengan A.


\>dup([1,2],2) // dup: menduplikasi/menggandakan vektor [1,2] sebanyak 2 kali (baris)


                1             2 
                1             2 

\>A\*dup([1,2],2) 


                1             4 
                3             8 

Aturan ini juga berlaku untuk dua vektor jika salah satunya berupa vektor
baris dan yang lain vektor kolom. Kita menghitung i*j untuk i,j dari
1 sampai 5. Caranya adalah mengalikan 1:5 dengan transposenya.
Bahasa matriks Euler secara otomatis menghasilkan tabel nilai.


\>(1:5)\*(1:5)' // hasilkali elemen-elemen vektor baris dan vektor kolom


                1             2             3             4             5 
                2             4             6             8            10 
                3             6             9            12            15 
                4             8            12            16            20 
                5            10            15            20            25 

Sekali lagi, ingat bahwa ini bukan perkalian matriks!


\>(1:5).(1:5)' // hasilkali vektor baris dan vektor kolom


    55

\>sum((1:5)\*(1:5)) // sama hasilnya


    55

Bahkan operator seperti &lt; atau == bekerja dengan cara yang sama.


\>(1:10)<6 // menguji elemen-elemen yang kurang dari 6


    [1,  1,  1,  1,  1,  0,  0,  0,  0,  0]

Misalnya, kita dapat menghitung banyaknya elemen yang
memenuhi kondisi tertentu dengan fungsi sum().


\>sum((1:10)<6) // banyak elemen yang kurang dari 6


    5

Euler memiliki operator perbandingan, seperti "==", untuk menguji kesamaan.


Kita memperoleh vektor berisi 0 dan 1, dengan 1 menyatakan benar.


\>t=(1:10)^2; t==25 //menguji elemen2 t yang sama dengan 25 (hanya ada 1)


    [0,  0,  0,  0,  1,  0,  0,  0,  0,  0]

Dari vektor tersebut, "nonzeros" memilih elemen yang tidak nol.


Dalam kasus ini, kita memperoleh indeks semua elemen yang lebih besar dari 50.


\>nonzeros(t\>50) //indeks elemen2 t yang lebih besar daripada 50


    [8,  9,  10]

Tentu saja, vektor indeks ini dapat digunakan untuk
mengambil nilai yang bersesuaian pada t.


\>t[nonzeros(t\>50)] //elemen2 t yang lebih besar daripada 50


    [64,  81,  100]

Sebagai contoh, mari cari semua kuadrat bilangan 1 sampai 1000
yang memiliki sisa 5 jika dibagi 11 dan sisa 3 jika dibagi 13.


\>t=1:1000; nonzeros(mod(t^2,11)==5 && mod(t^2,13)==3)


    [4,  48,  95,  139,  147,  191,  238,  282,  290,  334,  381,  425,
    433,  477,  524,  568,  576,  620,  667,  711,  719,  763,  810,  854,
    862,  906,  953,  997]

EMT tidak sepenuhnya optimal untuk perhitungan bilangan bulat
karena secara internal menggunakan bilangan titik mengambang
presisi ganda. Walaupun demikian, EMT sering sangat berguna.


Kita dapat menguji keprimaan. Mari tentukan berapa banyak bilangan
berupa kuadrat ditambah 1 yang merupakan bilangan prima.


\>t=1:1000; length(nonzeros(isprime(t^2+1)))


    112

Fungsi nonzeros() hanya berlaku untuk vektor.
Untuk matriks, gunakan mnonzeros().


\>seed(2); A=random(3,4)


         0.765761      0.401188      0.406347      0.267829 
          0.13673      0.390567      0.495975      0.952814 
         0.548138      0.006085      0.444255      0.539246 

Fungsi tersebut mengembalikan indeks elemen yang tidak bernilai nol.


\>k=mnonzeros(A<0.4) //indeks elemen2 A yang kurang dari 0,4


                1             4 
                2             1 
                2             2 
                3             2 

Indeks-indeks ini dapat digunakan untuk memberikan nilai tertentu pada elemen terkait.


\>mset(A,k,0) //mengganti elemen2 suatu matriks pada indeks tertentu


         0.765761      0.401188      0.406347             0 
                0             0      0.495975      0.952814 
         0.548138             0      0.444255      0.539246 

Fungsi mset() juga dapat mengatur elemen pada indeks
tertentu menggunakan entri dari matriks lain.


\>mset(A,k,-random(size(A)))


         0.765761      0.401188      0.406347     -0.126917 
        -0.122404     -0.691673      0.495975      0.952814 
         0.548138     -0.483902      0.444255      0.539246 

Elemen-elemen tersebut juga dapat diambil menjadi sebuah vektor.


\>mget(A,k)


    [0.267829,  0.13673,  0.390567,  0.006085]

Fungsi berguna lainnya adalah extrema, yang mengembalikan nilai minimum
dan maksimum pada setiap baris matriks beserta posisinya.


\>ex=extrema(A)


         0.267829             4      0.765761             1 
          0.13673             1      0.952814             4 
         0.006085             2      0.548138             1 

Informasi ini dapat digunakan untuk mengambil nilai maksimum pada setiap baris.


\>ex[,3]'


    [0.765761,  0.952814,  0.548138]

Tentu saja, hasilnya sama dengan fungsi max().


\>max(A)'


    [0.765761,  0.952814,  0.548138]

Namun, dengan mget(), kita dapat mengambil indeks dan memanfaatkan informasi
itu untuk mengambil elemen pada posisi yang sama dari matriks lain.


\>j=(1:rows(A))'|ex[,4], mget(-A,j)


                1             1 
                2             4 
                3             1 
    [-0.765761,  -0.952814,  -0.548138]

# Fungsi Matriks Lainnya (Menyusun Matriks)

Untuk menyusun matriks, kita dapat menumpuk sebuah matriks
di atas matriks lain. Jika jumlah kolomnya berbeda,
matriks yang lebih pendek akan diisi dengan 0.


\>v=1:3; v\_v


                1             2             3 
                1             2             3 

Demikian pula, kita dapat menggabungkan matriks secara
berdampingan apabila jumlah baris keduanya sama.


\>A=random(3,4); A|v'


         0.032444     0.0534171      0.595713      0.564454             1 
          0.83916      0.175552      0.396988       0.83514             2 
        0.0257573      0.658585      0.629832      0.770895             3 

Jika jumlah baris berbeda, matriks yang
lebih pendek akan dilengkapi dengan 0.


Ada pengecualian terhadap aturan ini. Bilangan real yang digabungkan dengan
matriks akan diperlakukan sebagai kolom berisi bilangan real tersebut.


\>A|1


         0.032444     0.0534171      0.595713      0.564454             1 
          0.83916      0.175552      0.396988       0.83514             1 
        0.0257573      0.658585      0.629832      0.770895             1 

Matriks dapat dibuat dari vektor baris dan vektor kolom.


\>[v;v]


                1             2             3 
                1             2             3 

\>[v',v']


                1             1 
                2             2 
                3             3 

Tujuan utama cara ini adalah menafsirkan
vektor ekspresi sebagai vektor kolom.


\>"[x,x^2]"(v')


                1             1 
                2             4 
                3             9 

Untuk mengetahui ukuran A, kita dapat menggunakan fungsi berikut.


\>C=zeros(2,4); rows(C), cols(C), size(C), length(C)


    2
    4
    [2,  4]
    4

Untuk vektor, tersedia fungsi length().


\>length(2:10)


    9

Ada banyak fungsi lain yang dapat membentuk matriks.


\>ones(2,2)


                1             1 
                1             1 

Fungsi ini juga dapat digunakan dengan satu parameter. Untuk mendapatkan
vektor dengan nilai selain 1, gunakan bentuk berikut.


\>ones(5)\*6


    [6,  6,  6,  6,  6]

Matriks bilangan acak juga dapat dibuat menggunakan random
(distribusi seragam) atau normal (distribusi Gaussian).


\>random(2,2)


          0.66566      0.831835 
            0.977      0.544258 

Berikut fungsi berguna lainnya untuk menyusun ulang
elemen-elemen suatu matriks menjadi matriks baru.


\>redim(1:9,3,3) // menyusun elemen2 1, 2, 3, ..., 9 ke bentuk matriks 3x3


                1             2             3 
                4             5             6 
                7             8             9 

Dengan fungsi berikut, kita dapat menggunakan fungsi tersebut bersama dup
untuk menuliskan rep(), yang mengulang sebuah vektor sebanyak n kali.


\>function rep(v,n) := redim(dup(v,n),1,n\*cols(v))


Mari kita uji.


\>rep(1:3,5)


    [1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3]

Fungsi multdup() menggandakan elemen-elemen vektor.


\>multdup(1:3,5), multdup(1:3,[2,3,2])


    [1,  1,  1,  1,  1,  2,  2,  2,  2,  2,  3,  3,  3,  3,  3]
    [1,  1,  2,  2,  2,  3,  3]

Fungsi flipx() dan flipy() membalik urutan baris atau kolom matriks.
Secara khusus, flipx() membalik matriks secara horizontal.


\>flipx(1:5) //membalik elemen2 vektor baris


    [5,  4,  3,  2,  1]

Untuk rotasi, Euler menyediakan rotleft() dan rotright().


\>rotleft(1:5) // memutar elemen2 vektor baris


    [2,  3,  4,  5,  1]

Fungsi khusus drop(v,i) menghapus elemen vektor
v pada indeks yang tercantum dalam i.


\>drop(10:20,3)


    [10,  11,  13,  14,  15,  16,  17,  18,  19,  20]

Perhatikan bahwa vektor i pada drop(v,i) mengacu pada indeks elemen dalam v,
bukan nilai elemennya. Jika ingin menghapus elemen tertentu berdasarkan nilainya,
Anda harus mencari elemen tersebut terlebih dahulu. Fungsi indexof(v,x) dapat
digunakan untuk mencari elemen x dalam vektor v yang telah diurutkan.


\>v=primes(50), i=indexof(v,10:20), drop(v,i)


    [2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47]
    [0,  5,  0,  6,  0,  0,  0,  7,  0,  8,  0]
    [2,  3,  5,  7,  23,  29,  31,  37,  41,  43,  47]

Seperti terlihat, indeks di luar jangkauan (misalnya 0), indeks
ganda, atau indeks yang tidak terurut tidak menjadi masalah.


\>drop(1:10,shuffle([0,0,5,5,7,12,12]))


    [1,  2,  3,  4,  6,  8,  9,  10]

Tersedia fungsi khusus untuk mengatur diagonal
atau membentuk matriks diagonal.


Kita mulai dengan matriks identitas.


\>A=id(5) // matriks identitas 5x5


                1             0             0             0             0 
                0             1             0             0             0 
                0             0             1             0             0 
                0             0             0             1             0 
                0             0             0             0             1 

Selanjutnya, kita mengatur diagonal bawah (-1) menjadi 1:4.


\>setdiag(A,-1,1:4) //mengganti diagonal di bawah diagonal utama


                1             0             0             0             0 
                1             1             0             0             0 
                0             2             1             0             0 
                0             0             3             1             0 
                0             0             0             4             1 

Perhatikan bahwa matriks A tidak berubah. Kita memperoleh
matriks baru sebagai hasil setdiag().


Berikut fungsi yang menghasilkan matriks tridiagonal.


\>function tridiag (n,a,b,c) := setdiag(setdiag(b\*id(n),1,c),-1,a); ...  
\>   tridiag(5,1,2,3)


                2             3             0             0             0 
                1             2             3             0             0 
                0             1             2             3             0 
                0             0             1             2             3 
                0             0             0             1             2 

Diagonal suatu matriks juga dapat diambil dari matriks tersebut. Untuk
menunjukkan caranya, kita bentuk ulang vektor 1:9 menjadi matriks 3x3.


\>A=redim(1:9,3,3)


                1             2             3 
                4             5             6 
                7             8             9 

Sekarang kita dapat mengambil diagonalnya.


\>d=getdiag(A,0)


    [1,  5,  9]

Sebagai contoh, kita dapat membagi matriks dengan
diagonalnya. Bahasa matriks memastikan bahwa vektor
kolom d diterapkan ke matriks baris demi baris.


\>fraction A/d'


            1         2         3 
          4/5         1       6/5 
          7/9       8/9         1 

# Vektorisasi

Hampir semua fungsi dalam Euler juga bekerja untuk masukan
matriks dan vektor, selama penggunaannya masuk akal.


Sebagai contoh, fungsi sqrt() menghitung akar
kuadrat setiap elemen vektor atau matriks.


\>sqrt(1:3)


    [1,  1.41421,  1.73205]

Dengan demikian, Anda dapat membuat tabel nilai dengan mudah. Ini merupakan salah
satu cara untuk menggambar grafik fungsi (cara lain menggunakan ekspresi).


\>x=1:0.01:5; y=log(x)/x^2; // terlalu panjang untuk ditampikan


Dengan cara ini dan operator titik dua a:delta:b, vektor
berisi nilai-nilai fungsi dapat dibuat dengan mudah.


Pada contoh berikut, kita membentuk vektor nilai
t[i] dengan selang 0.1 dari -1 sampai 1.
Lalu, kita membentuk vektor nilai fungsi


\>t=-1:0.1:1; s=t^3-t


    [0,  0.171,  0.288,  0.357,  0.384,  0.375,  0.336,  0.273,  0.192,
    0.099,  0,  -0.099,  -0.192,  -0.273,  -0.336,  -0.375,  -0.384,
    -0.357,  -0.288,  -0.171,  0]

EMT memperluas operator untuk skalar, vektor, dan matriks dengan cara yang wajar.


Sebagai contoh, vektor kolom dikalikan vektor baris diperluas menjadi matriks ketika sebuah
operator diterapkan. Berikut ini, v' adalah vektor yang ditranspos (vektor kolom).


\>shortest (1:5)\*(1:5)'


         1      2      3      4      5 
         2      4      6      8     10 
         3      6      9     12     15 
         4      8     12     16     20 
         5     10     15     20     25 

Perhatikan bahwa ini sangat berbeda dengan perkalian matriks.
Perkalian matriks dalam EMT ditandai dengan titik ".".


\>(1:5).(1:5)'


    55

Secara bawaan, vektor baris ditampilkan dalam format ringkas.


\>[1,2,3,4]


    [1,  2,  3,  4]

Pada matriks, operator khusus . menyatakan perkalian matriks dan A' menyatakan
transpos. Matriks 1x1 dapat digunakan seperti bilangan real.


\>v:=[1,2]; v.v', %^2


    5
    25

Untuk mentranspos matriks, kita menggunakan tanda apostrof.


\>v=1:4; v'


                1 
                2 
                3 
                4 

Jadi, kita dapat mengalikan matriks A dengan vektor b.


\>A=[1,2,3,4;5,6,7,8]; A.v'


               30 
               70 

Perhatikan bahwa v tetap berupa vektor baris. Oleh karena itu, v'.v berbeda dari v.v'.


\>v'.v


                1             2             3             4 
                2             4             6             8 
                3             6             9            12 
                4             8            12            16 

v.v' menghitung kuadrat norma v untuk vektor baris v. Hasilnya
berupa vektor 1x1 yang berlaku seperti bilangan real.


\>v.v'


    30

Ada pula fungsi norm (bersama banyak
fungsi Aljabar Linear lainnya).


\>norm(v)^2


    30

Operator dan fungsi mengikuti aturan bahasa matriks Euler.


Berikut rangkuman aturannya.


* 
Fungsi yang diterapkan pada vektor atau matriks akan diterapkan pada setiap elemennya.


* 
Operator yang bekerja pada dua matriks berukuran sama
* akan diterapkan pada pasangan elemen yang bersesuaian.


* 
Jika kedua matriks memiliki dimensi berbeda, keduanya
* diperluas secara wajar hingga berukuran sama.


Sebagai contoh, mengalikan skalar dengan vektor berarti mengalikan skalar tersebut dengan
setiap elemen vektor. Mengalikan matriks dengan vektor (menggunakan *, bukan .) memperluas
vektor hingga berukuran sama dengan matriks dengan cara menggandakannya.


Berikut contoh sederhana dengan operator ^.


\>[1,2,3]^2


    [1,  4,  9]

Berikut contoh yang lebih rumit. Perkalian vektor baris dengan
vektor kolom memperluas keduanya melalui penggandaan.


\>v:=[1,2,3]; v\*v'


                1             2             3 
                2             4             6 
                3             6             9 

Perhatikan bahwa hasil kali skalar menggunakan perkalian matriks, bukan *!


\>v.v'


    14

Tersedia banyak fungsi untuk matriks. Berikut daftar singkatnya. Bacalah dokumentasi
untuk informasi lebih lanjut tentang perintah-perintah tersebut.


sum,prod menghitung jumlah dan hasil kali elemen pada setiap baris


cumsum,cumprod melakukan hal yang sama secara kumulatif


menghitung nilai ekstrem pada setiap baris


extrema mengembalikan vektor berisi informasi nilai ekstrem


diag(A,i) mengembalikan diagonal ke-i


setdiag(A,i,v) menetapkan diagonal ke-i


id(n) menghasilkan matriks identitas


det(A) menghitung determinan


charpoly(A) menghitung polinomial karakteristik


eigenvalues(A) menghitung nilai eigen


\>v\*v, sum(v\*v), cumsum(v\*v)


    [1,  4,  9]
    14
    [1,  5,  14]

Operator : membentuk vektor baris dengan jarak antarelemen
yang seragam dan dapat diberi ukuran langkah.


\>1:4, 1:2:10


    [1,  2,  3,  4]
    [1,  3,  5,  7,  9]

Untuk menggabungkan matriks dan vektor, tersedia operator "|" dan "_".


\>[1,2,3]|[4,5], [1,2,3]\_1


    [1,  2,  3,  4,  5]
                1             2             3 
                1             1             1 

Elemen matriks dirujuk menggunakan "A[i,j]".


\>A:=[1,2,3;4,5,6;7,8,9]; A[2,3]


    6

Untuk vektor baris atau kolom, v[i] menyatakan elemen ke-i.
Untuk matriks, bentuk ini mengembalikan seluruh baris ke-i.


\>v:=[2,4,6,8]; v[3], A[3]


    6
    [7,  8,  9]

Indeks juga dapat berupa vektor baris berisi indeks. Tanda : menyatakan semua indeks.


\>v[1:2], A[:,2]


    [2,  4]
                2 
                5 
                8 

Bentuk singkat untuk : adalah dengan mengosongkan indeks.


\>A[,2:3]


                2             3 
                5             6 
                8             9 

Untuk keperluan vektorisasi, elemen matriks dapat
diakses seolah-olah membentuk sebuah vektor.


\>A{4}


    4

Matriks juga dapat diratakan menjadi vektor dengan fungsi
redim(). Cara ini diterapkan dalam fungsi flatten().


\>redim(A,1,prod(size(A))), flatten(A)


    [1,  2,  3,  4,  5,  6,  7,  8,  9]
    [1,  2,  3,  4,  5,  6,  7,  8,  9]

Untuk menggunakan matriks sebagai tabel, mari kembali ke format
bawaan dan menghitung tabel nilai sinus dan kosinus. Perhatikan
bahwa sudut dinyatakan dalam radian secara bawaan.


\>defformat; w=0°:45°:360°; w=w'; deg(w)


                0 
               45 
               90 
              135 
              180 
              225 
              270 
              315 
              360 

Sekarang kita menambahkan kolom ke sebuah matriks.


\>M = deg(w)|w|cos(w)|sin(w)


                0             0             1             0 
               45      0.785398      0.707107      0.707107 
               90        1.5708             0             1 
              135       2.35619     -0.707107      0.707107 
              180       3.14159            -1             0 
              225       3.92699     -0.707107     -0.707107 
              270       4.71239             0            -1 
              315       5.49779      0.707107     -0.707107 
              360       6.28319             1             0 

Dengan bahasa matriks, kita dapat menghasilkan beberapa
tabel untuk beberapa fungsi sekaligus.


Pada contoh berikut, kita menghitung t[j]^i untuk i dari 1 sampai
n. Hasilnya adalah matriks yang setiap barisnya memuat tabel t^i
untuk suatu i. Dengan kata lain, elemen matriksnya adalah


Fungsi yang tidak mendukung masukan vektor perlu "divektorisasi". Caranya
adalah menambahkan kata kunci "map" pada definisi fungsi. Setelah
itu, fungsi akan dievaluasi untuk setiap elemen parameter vektor.


Integrasi numerik integrate() hanya bekerja untuk batas interval
berbentuk skalar. Karena itu, kita perlu memvektorisasikannya.


\>function map f(x) := integrate("x^x",1,x)


Kata kunci "map" memvektorisasi fungsi. Kini


fungsi dapat bekerja pada vektor bilangan.


\>f([1:5])


    [0,  2.05045,  13.7251,  113.336,  1241.03]

# Submatriks dan Elemen Matriks

Untuk mengakses sebuah elemen matriks, gunakan notasi kurung siku.


\>A=[1,2,3;4,5,6;7,8,9], A[2,2]


                1             2             3 
                4             5             6 
                7             8             9 
    5

Kita dapat mengakses seluruh baris suatu matriks.


\>A[2]


    [4,  5,  6]

Untuk vektor baris atau kolom, cara ini
mengembalikan satu elemen vektor.


\>v=1:3; v[2]


    2

Untuk memastikan Anda memperoleh baris pertama dari matriks 1xn maupun
mxn, tentukan semua kolom dengan membiarkan indeks kedua kosong.


\>A[2,]


    [4,  5,  6]

Jika indeks berupa vektor indeks, Euler akan mengembalikan
baris-baris matriks yang bersesuaian.


Di sini kita mengambil baris pertama dan kedua matriks A.


\>A[[1,2]]


                1             2             3 
                4             5             6 

Kita bahkan dapat mengurutkan ulang A menggunakan vektor indeks. Tepatnya, kita
tidak mengubah A, melainkan menghitung versi A dengan urutan yang berbeda.


\>A[[3,2,1]]


                7             8             9 
                4             5             6 
                1             2             3 

Teknik pengindeksan ini juga berlaku untuk kolom.


Contoh ini memilih semua baris A serta kolom kedua dan ketiga.


\>A[1:3,2:3]


                2             3 
                5             6 
                8             9 

Sebagai singkatan, ":" menyatakan semua indeks baris atau kolom.


\>A[:,3]


                3 
                6 
                9 

Sebagai alternatif, biarkan indeks pertama kosong.


\>A[,2:3]


                2             3 
                5             6 
                8             9 

Kita juga dapat mengambil baris terakhir A.


\>A[-1]


    [7,  8,  9]

Sekarang mari ubah elemen A dengan menetapkan suatu nilai pada submatriks
A. Tindakan ini benar-benar mengubah matriks A yang tersimpan.


\>A[1,1]=4


                4             2             3 
                4             5             6 
                7             8             9 

Kita juga dapat memberikan nilai pada satu baris A.


\>A[1]=[-1,-1,-1]


               -1            -1            -1 
                4             5             6 
                7             8             9 

Kita bahkan dapat memberikan nilai ke submatriks jika ukurannya sesuai.


\>A[1:2,1:2]=[5,6;7,8]


                5             6            -1 
                7             8             6 
                7             8             9 

Selain itu, beberapa penulisan singkat juga diperbolehkan.


\>A[1:2,1:2]=0


                0             0            -1 
                0             0             6 
                7             8             9 

Peringatan: indeks di luar batas dapat mengembalikan matriks kosong atau
pesan kesalahan, tergantung pengaturan sistem. Secara bawaan, hasilnya
berupa pesan kesalahan. Namun, ingat bahwa indeks negatif dapat digunakan
untuk mengakses elemen matriks dari urutan paling akhir.


\>A[4]


    Row index 4 out of bounds!
    Error in:
    A[4] ...
        ^

# Pengurutan dan Pengacakan

Fungsi sort() mengurutkan vektor baris.


\>sort([5,6,4,8,1,9])


    [1,  4,  5,  6,  8,  9]

Sering kali kita perlu mengetahui indeks elemen vektor yang telah
diurutkan pada vektor asal. Informasi ini dapat digunakan untuk
mengurutkan ulang vektor lain dengan cara yang sama.


Mari kita acak urutan vektor.


\>v=shuffle(1:10)


    [4,  5,  10,  6,  8,  9,  1,  7,  2,  3]

Indeks-indeks tersebut memuat urutan yang tepat untuk v.


\>{vs,ind}=sort(v); v[ind]


    [1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

Cara ini juga berlaku untuk vektor string.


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

Seperti terlihat, posisi entri yang berulang tidak selalu dapat dipastikan.


\>ind


    [4,  1,  5,  2,  6,  3]

Fungsi unique mengembalikan daftar terurut
berisi elemen unik dari sebuah vektor.


\>intrandom(1,10,10), unique(%)


    [4,  4,  9,  2,  6,  5,  10,  6,  5,  1]
    [1,  2,  4,  5,  6,  9,  10]

Cara ini juga berlaku untuk vektor string.


\>unique(s)


    a
    aa
    d
    e

# Aljabar Linear

EMT memiliki banyak fungsi untuk menyelesaikan sistem linear,
sistem jarang (sparse), atau persoalan regresi.


Untuk sistem linear Ax=b, Anda dapat menggunakan algoritma Gauss, matriks invers, atau
pencocokan linear. Operator A\b menggunakan salah satu bentuk algoritma Gauss.


\>A=[1,2;3,4]; b=[5;6]; A\\b


               -4 
              4.5 

Sebagai contoh lain, kita membuat matriks 200x200 dan menghitung jumlah
setiap barisnya. Lalu kita menyelesaikan Ax=b menggunakan matriks
invers. Kita mengukur galat sebagai penyimpangan terbesar semua
elemen dari 1, yang tentu merupakan penyelesaian sebenarnya.


\>A=normal(200,200); b=sum(A); longest totalmax(abs(inv(A).b-1))


      8.790745908981989e-13 

Jika sistem tidak memiliki penyelesaian eksak, pencocokan
linear meminimalkan norma galat Ax-b.


\>A=[1,2,3;4,5,6;7,8,9]


                1             2             3 
                4             5             6 
                7             8             9 

Determinan matriks ini adalah 0.


\>det(A)


    0

# Matriks Simbolik

Maxima memiliki matriks simbolik dan tentu dapat digunakan untuk persoalan
aljabar linear sederhana seperti ini. Kita dapat mendefinisikan matriks untuk
Euler dan Maxima dengan "&amp;:=", lalu menggunakannya
dalam ekspresi simbolik. Notasi [...] yang biasa digunakan untuk mendefinisikan
matriks juga dapat dipakai untuk matriks simbolik di Euler.


\>A &= [a,1,1;1,a,1;1,1,a]; $A

\>$&det(A), $&factor(%)

\>$&invert(A) with a=0

\>A &= [1,a;b,2]; $A


Seperti semua variabel simbolik, matriks ini dapat
digunakan dalam ekspresi simbolik lain.


\>$&det(A-x\*ident(2)), $&solve(%,x)


Nilai eigen juga dapat dihitung secara otomatis. Hasilnya berupa
vektor yang berisi dua vektor: nilai eigen dan multiplisitasnya.


\>$&eigenvalues([a,1;1,a])


Untuk mengambil vektor eigen tertentu, diperlukan pengindeksan yang cermat.


\>$&eigenvectors([a,1;1,a]), &%[2][1][1]


    
                                   [1, - 1]
    

Matriks simbolik dapat dievaluasi secara numerik
di Euler seperti ekspresi simbolik lainnya.


\>A(a=4,b=5)


                1             4 
                5             2 

Dalam ekspresi simbolik, gunakan with.


\>$&A with [a=4,b=5]


Akses ke baris matriks simbolik bekerja
seperti pada matriks numerik.


\>$&A[1]


Ekspresi simbolik dapat memuat penetapan
nilai, dan hal ini mengubah matriks A.


\>&A[1,1]:=t+1; $&A


Maxima memiliki fungsi simbolik untuk membentuk
vektor dan matriks. Untuk itu, bacalah dokumentasi
Maxima atau tutorial Maxima di EMT.


\>v &= makelist(1/(i+j),i,1,3); $v


\>B &:= [1,2;3,4]; $B, $&invert(B)


Hasilnya dapat dievaluasi secara numerik di Euler. Untuk informasi
lebih lanjut tentang Maxima, lihat pengantar Maxima.


\>$&invert(B)()


               -2             1 
              1.5          -0.5 

Euler juga memiliki fungsi canggih xinv(), yang melakukan perhitungan
lebih mendalam untuk memperoleh hasil yang lebih eksak.


Perhatikan bahwa dengan "&amp;:=", matriks B didefinisikan
sebagai matriks simbolik dalam ekspresi simbolik dan sebagai matriks numerik
dalam ekspresi numerik. Karena itu, kita dapat menggunakannya di sini.


\>longest B.xinv(B)


                          1                       0 
                          0                       1 

Sebagai contoh, nilai eigen A dapat dihitung secara numerik.


\>A=[1,2,3;4,5,6;7,8,9]; real(eigenvalues(A))


    [16.1168,  -1.11684,  0]

Atau secara simbolik. Lihat tutorial Maxima untuk rinciannya.


\>$&eigenvalues(@A)


# Nilai Numerik dalam Ekspresi Simbolik

Ekspresi simbolik hanyalah string yang berisi suatu ekspresi.
Jika ingin mendefinisikan suatu nilai agar berlaku pada ekspresi
simbolik sekaligus numerik, kita harus menggunakan "&amp;:=".


\>A &:= [1,pi;4,5]


                1       3.14159 
                4             5 

Masih ada perbedaan antara bentuk numerik dan simbolik.
Saat matriks diubah menjadi bentuk simbolik, bilangan
real akan didekati dengan bentuk pecahan.


\>$&A


Untuk menghindari hal ini, gunakan fungsi "mxmset(variable)".


\>mxmset(A); $&A


Maxima juga dapat menghitung menggunakan bilangan titik mengambang,
bahkan bilangan titik mengambang berpresisi tinggi hingga
32 digit. Namun, evaluasinya jauh lebih lambat.


\>$&bfloat(sqrt(2)), $&float(sqrt(2))


Ketelitian bilangan titik mengambang berpresisi tinggi dapat diubah.


\>&fpprec:=100; &bfloat(pi)


    
            3.14159265358979323846264338327950288419716939937510582097494\
    4592307816406286208998628034825342117068b0
    

Variabel numerik dapat digunakan dalam ekspresi
simbolik apa pun dengan "@var".


Perhatikan bahwa ini hanya diperlukan jika variabel telah didefinisikan
dengan ":=" atau "=" sebagai variabel numerik.


\>B:=[1,pi;3,4]; $&det(@B)


# Demonstrasi - Suku Bunga

Di bawah ini, kita menggunakan Euler Math Toolbox (EMT) untuk menghitung
suku bunga. Perhitungannya dilakukan secara numerik dan simbolik untuk menunjukkan
bagaimana Euler dapat menyelesaikan persoalan kehidupan nyata.


Misalkan Anda memiliki modal awal sebesar 5000 (misalnya dalam dolar).


\>K=5000


    5000

Sekarang kita mengasumsikan suku bunga 3% per tahun. Mari
tambahkan bunga sederhana satu kali dan hitung hasilnya.


\>K\*1.03


    5150

Euler juga dapat memahami sintaks berikut.


\>K+K\*3%


    5150

Namun, lebih mudah menggunakan faktor pengali


\>q=1+3%, K\*q


    1.03
    5150

Untuk jangka waktu 10 tahun, kita cukup mengalikan faktor-faktor
tersebut untuk memperoleh nilai akhir dengan bunga majemuk.


\>K\*q^10


    6719.58189672

Untuk keperluan ini, kita dapat mengatur format menjadi 2 digit setelah tanda desimal.


\>format(12,2); K\*q^10


        6719.58 

Mari tampilkan nilai pembulatan dua digit tersebut dalam kalimat lengkap.


\>"Starting from " + K + "$ you get " + round(K\*q^10,2) + "$."


    Starting from 5000$ you get 6719.58$.

Bagaimana jika kita ingin mengetahui hasil antara dari tahun
ke-1 hingga ke-9? Bahasa matriks Euler sangat membantu.
Kita tidak perlu menulis perulangan, cukup memasukkan


\>K\*q^(0:10)


    Real 1 x 11 matrix
    
        5000.00     5150.00     5304.50     5463.64     ...

Bagaimana cara kerja yang tampak menakjubkan ini? Pertama,
ekspresi 0:10 menghasilkan vektor bilangan bulat.


\>short 0:10


    [0,  1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

Selanjutnya, semua operator dan fungsi Euler dapat
diterapkan pada vektor elemen demi elemen. Jadi,


\>short q^(0:10)


    [1,  1.03,  1.0609,  1.0927,  1.1255,  1.1593,  1.1941,  1.2299,
    1.2668,  1.3048,  1.3439]

adalah vektor faktor q^0 sampai q^10. Vektor ini dikalikan
dengan K sehingga diperoleh vektor nilai modal.


\>VK=K\*q^(0:10);


Tentu saja, cara yang lebih realistis menghitung bunga tersebut adalah membulatkan
nilainya ke satuan sen terdekat setiap tahun. Mari buat fungsi untuk ini.


\>function oneyear (K) := round(K\*q,2)


Mari kita bandingkan kedua hasil, dengan dan tanpa pembulatan.


\>longest oneyear(1234.57), longest 1234.57\*q


                    1271.61 
                  1271.6071 

Sekarang tidak ada rumus sederhana untuk tahun ke-n, sehingga kita harus melakukan
perulangan berdasarkan tahun. Euler menyediakan banyak cara untuk melakukannya.


Cara termudah adalah menggunakan fungsi iterate, yang mengulang
fungsi tertentu sebanyak jumlah yang ditentukan.


\>VKr=iterate("oneyear",5000,10)


    Real 1 x 11 matrix
    
        5000.00     5150.00     5304.50     5463.64     ...

Kita dapat menampilkannya dengan lebih mudah dibaca, menggunakan
format dengan jumlah tempat desimal tetap.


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

Untuk mengambil elemen tertentu dari vektor, kita menggunakan indeks dalam tanda kurung siku.


\>VKr[2], VKr[1:3]


        5150.00 
        5000.00     5150.00     5304.50 

Menariknya, kita juga dapat menggunakan vektor indeks.
Ingat bahwa 1:3 menghasilkan vektor [1,2,3].


Mari bandingkan elemen terakhir dari nilai yang dibulatkan dengan nilai penuh.


\>VKr[-1], VK[-1]


        6719.60 
        6719.58 

Perbedaannya sangat kecil.


# Menyelesaikan Persamaan

Sekarang kita menggunakan fungsi yang lebih lanjut, yang
menambahkan sejumlah uang tertentu setiap tahun.


\>function onepay (K) := K\*q+R


Kita tidak harus menentukan q atau R saat mendefinisikan fungsi. Nilai-nilai tersebut
baru perlu ditetapkan ketika perintah dijalankan. Kita memilih R=200.


\>R=200; iterate("onepay",5000,10)


    Real 1 x 11 matrix
    
        5000.00     5350.00     5710.50     6081.82     ...

Bagaimana jika jumlah uang yang sama justru diambil setiap tahun?


\>R=-200; iterate("onepay",5000,10)


    Real 1 x 11 matrix
    
        5000.00     4950.00     4898.50     4845.45     ...

Kita melihat bahwa uang semakin berkurang. Jelas bahwa jika pada tahun pertama kita
hanya memperoleh bunga 150 tetapi mengambil 200, uang kita berkurang setiap tahun.


Bagaimana menentukan berapa tahun uang dapat bertahan? Kita perlu menulis perulangan
untuk itu. Cara termudah adalah melakukan iterasi cukup panjang.


\>VKR=iterate("onepay",5000,50)


    Real 1 x 51 matrix
    
        5000.00     4950.00     4898.50     4845.45     ...

Dengan bahasa matriks, kita dapat menentukan
nilai negatif pertama melalui cara berikut.


\>min(nonzeros(VKR<0))


          48.00 

Alasannya, nonzeros(VKR&lt;0) menghasilkan vektor indeks i yang
memenuhi VKR[i]&lt;0, sedangkan min mengambil indeks terkecil.


Karena indeks vektor selalu dimulai dari 1, jawabannya adalah 47 tahun.


Fungsi iterate() memiliki kemampuan lain. Fungsi ini dapat menerima kondisi
akhir sebagai argumen, lalu mengembalikan nilai dan jumlah iterasi.


\>{x,n}=iterate("onepay",5000,till="x<0"); x, n,


         -19.83 
          47.00 

Mari coba menjawab pertanyaan yang lebih rumit. Misalkan kita tahu bahwa
nilai modal menjadi 0 setelah 50 tahun. Berapakah suku bunganya?


Pertanyaan ini hanya dapat dijawab secara numerik. Di bawah ini, kita akan menurunkan
rumus yang diperlukan. Anda akan melihat bahwa tidak ada rumus sederhana untuk
suku bunga. Namun, untuk saat ini, kita mencari penyelesaian numerik.


Langkah pertama adalah mendefinisikan fungsi yang melakukan iterasi
sebanyak n kali. Kita menyertakan semua parameter pada fungsi ini.


\>function f(K,R,P,n) := iterate("x\*(1+P/100)+R",K,n;P,R)[-1]


Iterasinya sama seperti di atas


Namun, kita tidak lagi menggunakan nilai global R dalam ekspresi. Fungsi seperti
iterate() memiliki fitur khusus dalam Euler: Anda dapat memberikan nilai variabel
dalam ekspresi melalui parameter titik koma, dalam hal ini P dan R.


Selain itu, kita hanya memerlukan nilai terakhir.
Karena itu, kita mengambil indeks [-1].


Mari kita coba pengujian.


\>f(5000,-200,3,47)


         -19.83 

Sekarang kita dapat menyelesaikan persoalan tersebut.


\>solve("f(5000,-200,x,50)",3)


           3.15 

Rutin solve menyelesaikan expression=0 terhadap variabel x. Jawabannya
adalah 3,15% per tahun. Kita menggunakan nilai awal 3% untuk algoritma
tersebut. Fungsi solve() selalu memerlukan nilai awal.


Kita dapat menggunakan fungsi yang sama untuk menjawab pertanyaan berikut:
Berapa banyak uang yang dapat diambil setiap tahun agar modal awal
habis setelah 20 tahun dengan asumsi suku bunga 3% per tahun?


\>solve("f(5000,x,3,20)",-200)


        -336.08 

Perhatikan bahwa kita tidak dapat mencari jumlah tahun dengan
fungsi ini, karena n diasumsikan sebagai bilangan bulat.


## Penyelesaian Simbolik untuk Persoalan Suku Bunga

Kita dapat menggunakan kemampuan simbolik Euler untuk mengkaji persoalan
ini. Pertama, kita mendefinisikan fungsi onepay() secara simbolik.


\>function op(K) &= K\*q+R; $&op(K)


Sekarang kita dapat melakukan iterasi terhadap fungsi ini.


\>$&op(op(op(op(K)))), $&expand(%)


Terlihat sebuah pola. Setelah n periode, kita memperoleh


Rumus tersebut merupakan rumus jumlah deret geometri yang dikenal oleh Maxima.


\>&sum(q^k,k,0,n-1); $& % = ev(%,simpsum)


Bagian ini agak rumit. Jumlah deret dievaluasi dengan penanda
"simpsum" agar disederhanakan menjadi bentuk hasil bagi.


Mari kita buat fungsi untuk perhitungan tersebut.


\>function fs(K,R,P,n) &= (1+P/100)^n\*K + ((1+P/100)^n-1)/(P/100)\*R; $&fs(K,R,P,n)


Fungsi ini melakukan hal yang sama dengan fungsi
f sebelumnya, tetapi lebih efisien.


\>longest f(5000,-200,3,47), longest fs(5000,-200,3,47)


         -19.82504734650985 
         -19.82504734652684 

Sekarang kita dapat menggunakannya untuk mencari waktu n. Kapan
modal kita habis? Perkiraan awal kita adalah 30 tahun.


\>solve("fs(5000,-330,3,x)",30)


          20.51 

Jawaban ini menunjukkan bahwa modal akan bernilai negatif setelah 21 tahun.


Kita juga dapat menggunakan kemampuan simbolik
Euler untuk menghitung rumus pembayaran.


Misalkan kita menerima pinjaman sebesar K dan melakukan n kali
pembayaran sebesar R (dimulai setelah tahun pertama), dengan
sisa utang Kn pada saat pembayaran terakhir. Rumusnya adalah


\>equ &= fs(K,R,P,n)=Kn; $&equ


Biasanya rumus ini dinyatakan dalam bentuk


\>equ &= (equ with P=100\*i); $&equ


Kita dapat menyelesaikan rumus tersebut secara simbolik untuk mencari tingkat pembayaran R.


\>$&solve(equ,R)


Seperti terlihat dari rumus, fungsi ini menghasilkan galat titik mengambang
untuk i=0. Meskipun demikian, Euler tetap dapat menggambar grafiknya.


Tentu saja, kita mempunyai limit berikut.


\>$&limit(R(5000,0,x,10),x,0)


Jelas bahwa tanpa bunga, kita harus membayar kembali 10 kali angsuran sebesar 500.


Persamaan ini juga dapat diselesaikan untuk mencari n. Bentuknya
akan lebih sederhana setelah dilakukan penyederhanaan.


\>fn &= solve(equ,n) | ratsimp; $&fn


# Hasil perhitungan saya yang telah ditambahkan

Saya menambahkan perhitungan ini dari file AlgebraExcercises yang
didalamnya banyak perhitungan aljabar.


# 1. Pertidaksamaan &amp; Polinomial (Poin 4.1 – 4.6)

Soal 1 (Hal. 306, No. 1):


Evaluasi nilai fungsi g(x) = 1/2 x^3 - 10x + 8 untuk x = 4.


\>function g(x) := 1/2\*x^3 - 10\*x + 8

\>g(4)


    0

Soal 2 (Hal. 326, No. 11): 


Tentukan hasil bagi dan sisa pembagian (2x^4 + 7x^3 + x - 12)÷(x + 3)
dengan polydiv


\>p := [-12,1,0,7,2]


    [-12,  1,  0,  7,  2]

\>d := [3,1]


    [3,  1]

\>{q,r} = polydiv(p,d)


    [10,  -3,  1,  2]

\>q, r


    [10,  -3,  1,  2]
    [-42,  0]

Soal 3 (Hal. 338, No. 55): 


Cari seluruh penyelesaian real dari persamaan x^3 + 3x^2 - 2x - 6 = 0.


\>&solve(x^3+3\*x^2-2\*x-6=0,x)


    
                    [x = - sqrt(2), x = sqrt(2), x = - 3]
    

Soal 4 (Hal. 369, No. 25):


Selesaikan pertidaksamaan (x - 1)(x + 4) &lt; 0.


\>&solve((x-1)\*(x+4)=0,x)


    
                               [x = - 4, x = 1]
    

Soal 5 (Hal. 369, No. 53): 


Tentukan himpunan penyelesaian dari 1 / (x + 4) &gt; 0. 


\>&solve(x+4=0,x)


    
                                  [x = - 4]
    

\>1/(-5+4), 1/(0+4)


    -1
    0.25

# 2. Eksponensial &amp; Logaritma (Poin 5.1 – 5.6)

Soal 6 (Hal. 397, No. 45): 


Tentukan fungsi invers dari f(x) = x + 4.


\>&solve(y=x+4,x)


    
                                 [x = y - 4]
    

Soal 7 (Hal. 437, No. 1): 


Hitung nilai eksak dari log3(81 · 27).


\>log(81\*27)/log(3)


    7

Soal 8 (Hal. 448, No. 1): 


Selesaikan persamaan eksponensial 3^x = 81.


\>&solve(3^x=81,x)


    
                                     log(81)
                                [x = -------]
                                     log(3)
    

Soal 9 (Hal. 449, No. 31): 


Selesaikan persamaan logaritma log5(x) = 4.


\>&solve(log(x)/log(5)=4,x)


    
                                  [x = 625]
    

Soal 10 (Hal. 450, No. 1): 


populasi awal P0 = 111.2 juta, k = 1.13% per tahun. Hitung populasi
saat t = 10.


\>P0 := 111.2, k := 0.0113, t := 10, P0\*exp(k\*t)


    111.2
    0.0113
    10
    124.503070944

# 3. Trigonometri Sudut &amp; Lingkaran Satuan (Poin 6.1 – 6.4)

Soal 11 (Hal. 488, No. 17):


Hitung nilai eksak dari cos(45°).


\>cos(45°)


    0.707106781187

Soal 12 (Hal. 488, No. 31): 


Ubah sudut 9° 43' ke bentuk derajat desimal.


\>9+43/60


    9.71666666667

Soal 13 (Hal. 520, No. 19): 


Hitung nilai eksak dari tan(210°).


\>tan(7\*pi/6)


    0.57735026919

Soal 14 (Hal. 532, No. 21): 


Ubah sudut 75° ke dalam satuan radian.


\>75\*pi/180


    1.308996939

Soal 15 (Hal. 533, No. 45):


Ubah sudut -3hi / 4 radian ke derajat.


\>(-3\*pi/4)\*180/pi


    -135

# 4. Identitas &amp; Persamaan Trigonometri (Poin 7.1 – 7.5)

Soal 16 (Hal. 594, No. 1): 


Sederhanakan ekspresi (sin x - cos x)(sin x + cos x).


\>x := 1


    1

\>a := (sin(x)-cos(x))\*(sin(x)+cos(x))


    0.416146836547

\>b := -cos(2\*x)


    0.416146836547

\>a-b


    0

Soal 17 (Hal. 595, No. 55): 


Hitung nilai cos(15°) dari cos(45° - 30°. 


\>a := pi/4


    0.785398163397

\>b := pi/6


    0.523598775598

\>cos(a-b)


    0.965925826289

Soal 18 (Hal. 603, No. 17):


Hitung cos(15°) menggunakan rumus setengah sudut akar[(1 + cos
30°)/2].


\>a := pi/6


    0.523598775598

\>sqrt((1+cos(a))/2)


    0.965925826289

Soal 19 (Hal. 623, No. 3): 


Tentukan nilai dari arctan(1) dalam derajat.


\>atan(1)\*180/pi


    45

Soal 20 (Hal. 636, No. 1): 


Cari himpunan penyelesaian cos x = akar 3 / 2 untuk x ? [0, 2pi).


\>a := acos(sqrt(3)/2)


    0.523598775598

\>a, 2\*pi-a


    0.523598775598
    5.75958653158

# Bentuk Kutub &amp; Bilangan Kompleks (Poin 8)

Soal 21 (Hal. 683, No. 23): 


Ubah 3(cos 30° + i sin 30°) ke bentuk a + bi.


\>3\*(cos(pi/6)+I\*sin(pi/6))


    2.59808+1.5i

Soal 22 (Hal. 683, No. 33): 


Hitung [12(cos 48° + i sin 48°)] / [3(cos 6° + i sin 6°)].


\>4\*(cos(42\*pi/180)+I\*sin(42\*pi/180))


    2.97258+2.67652i

Soal 23 (Hal. 683, No. 47): 


Hitung nilai dari (1 + i)^6.


\>(1+I)^6


    0-8i

Soal 24 (Hal. 683, No. 55): 


Hitung nilai utama dari akar(-i).


\>sqrt(0.5)-I\*sqrt(0.5)


    0.707107-0.707107i

Soal 25 (Hal. 683, No. 71): 


Tentukan seluruh penyelesaian kompleks dari x^3 = 1.


\>r1 := 1


    1

\>r2 := -0.5+I\*sqrt(3)/2


    -0.5+0.866025i

\>r3 := -0.5-I\*sqrt(3)/2


    -0.5-0.866025i

\>r1, r2, r3


    1
    -0.5+0.866025i
    -0.5-0.866025i

# 6. Matriks &amp; Deret (Poin 9 &amp; 11)

Soal 26 (Hal. 759, No. 1): 


Selesaikan SPLTV 5x + 2y + 2z = 13, 6x - 4y + 5z = 31, x + y + z = 2.


\>A := [5,2,2;6,-4,5;1,1,1]


                5             2             2 
                6            -4             5 
                1             1             1 

\>b := [13;31;2]


               13 
               31 
                2 

\>A\\b


                3 
               -2 
                1 

Soal 27 (Hal. 759, No. 13): 


Selesaikan sistem x - 2y = -9, 3y - 2z = 6, 2x + z = 1.


\>A := [1,-2,0;0,3,-2;2,0,1]


                1            -2             0 
                0             3            -2 
                2             0             1 

\>b := [-9;6;1]


               -9 
                6 
                1 

\>A\\b


               -1 
                4 
                3 

Soal 28 (Hal. 918, No. 1): 


Generasi 4 suku pertama dan suku ke-15 (a15) untuk an = 4n - 1.


\>4\*[1,2,3,4]-1


    [3,  7,  11,  15]

\>4\*15-1


    59

Soal 29 (Hal. 918, No. 11): 


Hitung suku ke-8 (a8) jika an = 5n - 6.


\>5\*8-6


    34

Soal 30 (Hal. 918, No. 33): 


Hitung jumlah deret Sigma k=15 1 / (2k).


\>1/2+1/4+1/6+1/8+1/10


    1.14166666667

\>$&sum(1/(2\*k), k, 1, 5)


