# Tugas Pekan 13 dan 14 Aplikasi Komputer 


NIM            : 25030630104


Program Studi  : Matematika F


Dosen Pengampu : Drs. Sahid M.Sc.


Saya sudah mengerjakan tugas dibagian bawah secara lengkap sesuai
perintah yang tertera di besmart.


# EMT untuk Statistika

Notebook ini menyajikan plot statistik utama, uji statistik, dan
distribusi dalam Euler.


Mulai dengan statistika deskriptif. Bagian ini bukan pengantar
statistika secara umum; oleh karena itu latar belakang teori
diperlukan untuk memahami detail perintah.


Misalkan diberikan hasil pengukuran berikut. Kita akan menghitung
rata-ratanya dan simpangan baku sampelnya.


\>M=[1000,1004,998,997,1002,1001,998,1004,998,997]; ...  
\>   median(M), mean(M), dev(M),


    999
    999.9
    2.72641400622

Gambarkan diagram kotak dan kumis untuk data berikut. Pada contoh ini
tidak tampak pencilan.


\>aspect(1.75); boxplot(M):


Hitung peluang nilai lebih besar dari 1005 dengan asumsi data berdistribusi normal.


Fungsi distribusi EMT umumnya berakhiran ...dis dan menghitung fungsi distribusi kumulatif.


Cetak hasil dalam persen dengan ketelitian dua angka desimal.


\>print((1-normaldis(1005,mean(M),dev(M)))\*100,2,unit=" %")


          3.07 %

Pada contoh berikut, diberikan frekuensi laki-laki menurut rentang tinggi badan.


\>r=155.5:4:187.5; v=[22,71,136,169,139,71,32,8];


Berikut adalah plot distribusi frekuensinya.


\>plot2d(r,v,a=150,b=200,c=0,d=190,bar=1,style="\\/"):


Data mentah tersebut dapat disimpan dalam bentuk tabel.


Tabel merupakan cara menyimpan data statistik. Tabel berikut memuat
tiga kolom: batas bawah interval, batas atas interval, dan jumlah laki-laki dalam
interval.


Tabel dapat dicetak beserta judul kolom. Vektor string digunakan untuk menetapkan
judul kolom.


\>T:=r[1:8]' | r[2:9]' | v'; writetable(T,labc=["BB","BA","Frek"])


            BB        BA      Frek
         155.5     159.5        22
         159.5     163.5        71
         163.5     167.5       136
         167.5     171.5       169
         171.5     175.5       139
         175.5     179.5        71
         179.5     183.5        32
         183.5     187.5         8

Untuk menghitung rata-rata dan statistik lainnya, kita perlu menentukan titik tengah
setiap interval dari dua kolom pertama tabel.


Simbol "|" digunakan untuk memisahkan kolom. Fungsi writetable() digunakan untuk menampilkan
tabel; opsi labc menetapkan judul kolom.


\>(T[,1]+T[,2])/2 // titik tengah setiap interval


            157.5 
            161.5 
            165.5 
            169.5 
            173.5 
            177.5 
            181.5 
            185.5 

Lebih mudah, titik tengah dapat diperoleh memakai vektor [1/2,1/2].


\>M=fold(r,[0.5,0.5])


    [157.5,  161.5,  165.5,  169.5,  173.5,  177.5,  181.5,  185.5]

Selanjutnya, hitung rata-rata dan simpangan baku sampel dengan frekuensi tersebut.


\>{m,d}=meandev(M,v); m, d,


    169.901234568
    5.98912964449

Tambahkan kurva distribusi normal ke diagram batang di atas. Rumus distribusi normal
dengan rata-rata m dan simpangan baku d adalah:


Karena nilainya berada antara 0 dan 1, agar sebanding dengan diagram frekuensi, nilainya perlu dikalikan
4 kali jumlah seluruh data.


\>plot2d("qnormal(x,m,d)\*sum(v)\*4", ...  
\>     xmin=min(r),xmax=max(r),thickness=3,add=1):


# Tabel

Contoh ini menggunakan tabel data survei. Data tersebut merupakan hasil
Data ini berasal dari contoh survei dalam buku daring berbahasa Jerman
"Einführung in die Statistik mit R" karya A. Handl.
Data contoh ditulis langsung agar notebook dapat dijalankan tanpa berkas pendamping.


\>open("table.dat","w"); ...  
\>   writeln("Person Sex Age Titanic Evaluation Tip Problem"); ...  
\>   writeln("1 m 30 n . 1.80 n"); ...  
\>   writeln("2 f 23 y g 1.80 n"); ...  
\>   writeln("3 f 26 y g 1.80 y"); ...  
\>   writeln("4 m 33 n . 2.80 n"); ...  
\>   writeln("5 m 37 n . 1.80 n"); ...  
\>   writeln("6 m 28 y g 2.80 y"); ...  
\>   writeln("7 f 31 y vg 2.80 n"); ...  
\>   writeln("8 m 23 n . 0.80 n"); ...  
\>   writeln("9 f 24 y vg 1.80 y"); ...  
\>   writeln("10 m 26 n . 1.80 n"); ...  
\>   writeln("11 f 23 y vg 1.80 y"); ...  
\>   writeln("12 m 32 y g 1.80 n"); ...  
\>   writeln("13 m 29 y vg 1.80 y"); ...  
\>   writeln("14 f 25 y g 1.80 y"); ...  
\>   writeln("15 f 31 y g 0.80 n"); ...  
\>   writeln("16 m 26 y g 2.80 n"); ...  
\>   writeln("17 m 37 n . 3.80 n"); ...  
\>   writeln("18 m 38 y g . n"); ...  
\>   writeln("19 f 29 n . 3.80 n"); ...  
\>   writeln("20 f 28 y vg 1.80 n"); ...  
\>   writeln("21 f 28 y m 2.80 y"); ...  
\>   writeln("22 f 28 y vg 1.80 y"); ...  
\>   writeln("23 f 38 y g 2.80 n"); ...  
\>   writeln("24 f 27 y m 1.80 y"); ...  
\>   writeln("25 m 27 n . 2.80 y"); ...  
\>   close();

\>printfile("table.dat",4);


Tabel ini memiliki tujuh kolom berisi angka atau token teks. Kita akan membaca tabel dari
berkas dengan menentukan padanan token terlebih dahulu.


Untuk itu, tentukan himpunan token. Fungsi strtokens() membentuk vektor token
dari sebuah string.


\>mf:=["m","f"]; yn:=["y","n"]; ev:=strtokens("g vg m b vb");


Baca tabel menggunakan padanan token tersebut.


Argumen tok2, tok4, dan seterusnya menetapkan token pada kolom tabel. Argumen tersebut
Parameter tersebut bukan parameter posisi readtable(), sehingga harus diberikan dengan operator :=.


\>{MT,hd}=readtable("table.dat",tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);

\>load over statistics;


Saat menampilkan tabel, gunakan kembali himpunan token yang sama. Tampilkan beberapa baris pertama.


\>writetable(MT[1:10],labc=hd,wc=5,tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);


Tanda titik "." menunjukkan nilai yang tidak tersedia.


Jika token tidak ingin dipetakan terlebih dahulu,
cukup tentukan kolom mana yang berisi token teks, bukan
angka.


\>ctok=[2,4,5,7]; {MT,hd,tok}=readtable("table.dat",ctok=ctok);


readtable() kini mengembalikan himpunan token.


\>tok


Tabel berisi data dengan token yang telah diterjemahkan menjadi angka.


String khusus NA="." ditafsirkan sebagai data tidak tersedia dan menjadi NAN
dalam tabel. Padanan ini dapat diubah menggunakan parameter NA dan NAval.


\>MT[1]


Berikut isi tabel setelah token diterjemahkan menjadi angka.


\>writetable(MT,wc=5)


Agar praktis, hasil readtable() dapat disimpan dalam sebuah list.


\>Table={{readtable("table.dat",ctok=ctok)}};


Gunakan kolom dan token yang sama untuk menampilkan tabel. Kita dapat
menentukan ctok, tok, dan sebagainya atau menggunakan list Table.


\>writetable(Table,ctok=ctok,wc=5);


Fungsi tablecol() mengambil nilai dari kolom tabel, dengan melewati baris yang mengandung NAN
(tanda "." di dalam berkas), serta indeks kolom, yang berisi nilai tersebut.


\>{c,i}=tablecol(MT,[5,6]);


Gunakan hasil ini untuk mengambil kolom tertentu dan membuat tabel baru.


\>j=[1,5,6]; writetable(MT[i,j],labc=hd[j],ctok=[2],tok=tok)


Ambil dahulu tabel dari list Table.


\>MT=Table[1];


Fungsi ini juga dapat menentukan rata-rata kolom atau statistik lainnya.
harapan.


\>mean(tablecol(MT,6))


getstatistics() mengembalikan nilai unik dalam vektor beserta frekuensinya.
Terapkan pada token "m" dan "f" di kolom kedua tabel.


\>{xu,count}=getstatistics(tablecol(MT,2)); xu, count,


Tampilkan hasilnya dalam tabel baru.


\>writetable(count',labr=tok[xu])


Fungsi selecttable() membentuk tabel baru berdasarkan nilai kolom yang dipilih dari
sebuah vektor indeks. Pertama, cari indeks dua nilai pada tabel token.


\>v:=indexof(tok,["g","vg"])


Pilih baris tabel yang kolom kelimanya memiliki salah satu nilai pada v.


\>MT1:=MT[selectrows(MT,5,v)]; i:=sortedrows(MT1,5);


Tampilkan tabel dengan nilai kolom kelima yang telah diambil dan diurutkan.


\>writetable(MT1[i],labc=hd,ctok=ctok,tok=tok,wc=7);


Untuk analisis berikutnya, kita akan mengaitkan dua kolom tabel. Ambil kolom kedua dan
keempat, kemudian urutkan tabel.


\>i=sortedrows(MT,[2,4]);  ...  
\>     writetable(tablecol(MT[i],[2,4])',ctok=[1,2],tok=tok)


getstatistics() juga dapat membandingkan frekuensi gabungan dari dua kolom.


\>MT24=tablecol(MT,[2,4]); ...  
\>   {xu1,xu2,count}=getstatistics(MT24[1],MT24[2]); ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2])


Tabel dapat disimpan ke dalam berkas.


\>filename="test.dat"; ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2],file=filename);


Selanjutnya, baca kembali tabel dari berkas.


\>{MT2,hd,tok2,hdr}=readtable(filename,\>clabs,\>rlabs); ...  
\>   writetable(MT2,labr=hdr,labc=hd)


Setelah itu, hapus berkas tersebut.


\>fileremove(filename);


# Distribusi

Fungsi plot2d menyediakan cara mudah untuk menggambarkan distribusi data eksperimen.


\>p=normal(1,1000); //1000 random normal-distributed sample p

\>plot2d(p,distribution=20,style="\\/"); // plot the random sample p

\>plot2d("qnormal(x,0,1)",add=1): // add the standard normal distribution plot


Perhatikan perbedaan antara diagram batang (sampel) dan kurva normal (distribusi teoretis).
Jalankan kembali tiga perintah tersebut untuk melihat hasil pengambilan sampel yang berbeda.


Berikut perbandingan sepuluh simulasi, masing-masing berisi 1.000 nilai berdistribusi normal, menggunakan diagram
kotak. Diagram ini menunjukkan median, kuartil 25% dan 75%, nilai minimum dan maksimum,
serta pencilan.


\>p=normal(10,1000); boxplot(p):


Euler menyediakan intrandom untuk menghasilkan bilangan bulat acak. Mari simulasikan pelemparan dadu dan gambarkan
distribusinya.


Fungsi getmultiplicities(v,x) menghitung banyaknya kemunculan setiap elemen v di dalam
x. Selanjutnya, gambarkan hasilnya dengan columnsplot().


\>k=intrandom(1,6000,6);  ...  
\>   columnsplot(getmultiplicities(1:6,k));  ...  
\>   ygrid(1000,color=red):


intrandom(n,m,k) menghasilkan bilangan bulat seragam dari 1 sampai k. Kita juga dapat
menggunakan distribusi bilangan bulat lain melalui randpint().


Pada contoh berikut, peluang memperoleh 1, 2, dan 3 berturut-turut adalah 0,4; 0,1; dan 0,5.


\>randpint(1,1000,[0.4,0.1,0.5]); getmultiplicities(1:3,%)


    [378,  102,  520]

Euler dapat menghasilkan nilai acak dari berbagai distribusi lain. Lihat dokumentasi di EMT.


Sebagai contoh, kita gunakan distribusi eksponensial. Variabel acak kontinu X dikatakan berdistribusi
eksponensial jika fungsi kerapatan peluang (PDF)-nya diberikan oleh




dengan parameter


\>plot2d(randexponential(1,1000,2),\>distribution):


Untuk banyak distribusi, Euler dapat menghitung fungsi distribusi dan fungsi inversnya.


\>plot2d("normaldis",-4,4): 


Berikut salah satu cara untuk menggambarkan kuantil.


\>plot2d("qnormal(x,1,1.5)",-4,6);  ...  
\>   plot2d("qnormal(x,1,1.5)",a=2,b=5,\>add,\>filled):




Peluang berada di daerah berwarna hijau adalah sebagai berikut.


\>normaldis(5,1,1.5)-normaldis(2,1,1.5)


    0.248662156979

Nilai ini dapat dihitung secara numerik dengan perintah berikut dan dibandingkan dengan hasil integral.


\>gauss("qnormal(x,1,1.5)",2,5)


    0.248662156979

Mari bandingkan distribusi binomial dengan distribusi normal yang memiliki rata-rata dan
simpangan baku yang sama. Fungsi invbindis() menggunakan interpolasi linier di antara nilai bulat.


\>invbindis(0.95,1000,0.5), invnormaldis(0.95,500,0.5\*sqrt(1000))


    525.516721219
    526.007419394

Fungsi qchidis() adalah fungsi kerapatan distribusi khi-kuadrat. Euler memetakan
vektor ke fungsi ini. Dengan demikian, kita dapat menggambarkan distribusi khi-kuadrat dengan derajat bebas 5
hingga 50 dengan perintah berikut.


\>plot2d("qchidis(x,(5:5:50)')",0,50):


Euler menyediakan fungsi akurat untuk menghitung distribusi. Mari periksa chidis() dengan
membandingkannya dengan hasil integral.


Penamaan fungsi dibuat konsisten. Contohnya:


* 
distribusi khi-kuadrat menggunakan chidis(),

* 
fungsi inversnya adalah invchidis(),

* 
fungsi kerapatannya adalah qchidis().


Peluang komplemen distribusi (ekor atas) dihitung dengan chicdis().


\>chidis(1.5,2), integrate("qchidis(x,2)",0,1.5)


    0.527633447259
    0.527633447259

# Distribusi Diskret

Distribusi diskret buatan sendiri dapat ditentukan dengan cara berikut.


Pertama, tetapkan fungsi distribusinya.


\>wd = 0|((1:6)+[-0.01,0.01,0,0,0,0])/6


    [0,  0.165,  0.335,  0.5,  0.666667,  0.833333,  1]

Artinya, nilai acak i dihasilkan dengan peluang wd[i+1]-wd[i].


Distribusi ini hampir seragam. Mari definisikan pembangkit bilangan acaknya. Fungsi
find(v,x) mencari nilai x di dalam vektor v dan juga dapat menerima vektor x.


\>function wrongdice (n,m) := find(wd,random(n,m))


Kesalahan ini sangat kecil sehingga baru tampak setelah banyak pengulangan.


\>columnsplot(getmultiplicities(1:6,wrongdice(1,1000000))):


Berikut fungsi sederhana untuk memeriksa keseragaman nilai 1 hingga K dalam v. Kita
menerima hasil jika setiap frekuensi memenuhi syarat


\>function checkrandom (v, delta=1) ...


      K=max(v); n=cols(v);
      fr=getfrequencies(v,1:K);
      return max(fr/n-1/K)<delta/sqrt(n);
      endfunction
</pre>
Fungsi tersebut memang menolak distribusi yang tidak seragam.


\>checkrandom(wrongdice(1,1000000))


    0

Sebaliknya, fungsi tersebut menerima pembangkit acak bawaan di EMT.


\>checkrandom(intrandom(1,1000000,6))


    1

Kita dapat menghitung distribusi binomial. Fungsi binomialsum() mengembalikan
peluang memperoleh paling banyak i keberhasilan dalam n percobaan.


\>bindis(410,1000,0.4)


    0.751401349654

Fungsi Beta invers digunakan untuk menghitung selang kepercayaan Clopper-Pearson bagi
parameter p. Tingkat signifikansi bawaan adalah alpha.


Jika p berada di luar selang ini, hasil pengamatan berupa 410 keberhasilan
dari 1.000 percobaan tergolong jarang.


\>clopperpearson(410,1000)


    [0.37932,  0.441212]

Perintah berikut menghitung hasil di atas secara langsung. Namun, untuk n besar, penjumlahan
langsung kurang akurat dan lambat.


\>p=0.4; i=0:410; n=1000; sum(bin(n,i)\*p^i\*(1-p)^(n-i))


    0.751401349655

Fungsi invbinsum() menghitung invers dari binomialsum().


\>invbindis(0.75,1000,0.4)


    409.932733047

Dalam permainan Bridge, anggap ada 5 kartu tertentu (dari 52) pada dua tangan yang berisi 26 kartu. Mari hitung
peluang pembagian yang lebih tidak seimbang daripada 3:2 (misalnya 0:5, 1:4, 4:1, atau 5:0).


\>2\*hypergeomsum(1,5,13,26)


    0.321739130435

EMT juga menyediakan simulasi distribusi multinomial.


\>randmultinomial(10,1000,[0.4,0.1,0.5])


              381           100           519 
              376            91           533 
              417            80           503 
              440            94           466 
              406           112           482 
              408            94           498 
              395           107           498 
              399            96           505 
              428            87           485 
              400            99           501 

# Menggambar Data

Untuk contoh visualisasi, kita gunakan jumlah kursi pada hasil pemilu Jerman sejak 1990.


\>BW := [ ...  
\>   1990,662,319,239,79,8,17; ...  
\>   1994,672,294,252,47,49,30; ...  
\>   1998,669,245,298,43,47,36; ...  
\>   2002,603,248,251,47,55,2; ...  
\>   2005,614,226,222,61,51,54; ...  
\>   2009,622,239,146,93,68,76; ...  
\>   2013,631,311,193,0,63,64];


Nama partai disimpan sebagai vektor string.


\>P:=["CDU/CSU","SPD","FDP","Gr","Li"];


Mari tampilkan persentase dengan rapi.


Pertama, kita ambil kolom yang diperlukan. Kolom 3 sampai 7 memuat jumlah kursi tiap partai, sedangkan kolom
2 memuat jumlah seluruh kursi. Kolom pertama berisi tahun pemilu.


\>BT:=BW[,3:7]; BT:=BT/sum(BT); YT:=BW[,1]';


Selanjutnya, hasil ditampilkan sebagai tabel. Nama partai menjadi judul kolom dan tahun pemilu
menjadi judul baris. Lebar kolom bawaan adalah wc=10, tetapi di sini dipilih tampilan lebih rapat.
Lebar kolom diperbesar bila diperlukan agar judul tetap muat.


\>writetable(BT\*100,wc=6,dc=0,\>fixed,labc=P,labr=YT)


           CDU/CSU   SPD   FDP    Gr    Li
      1990      48    36    12     1     3
      1994      44    38     7     7     4
      1998      37    45     6     7     5
      2002      41    42     8     9     0
      2005      37    36    10     8     9
      2009      38    23    15    11    12
      2013      49    31     0    10    10

Perkalian matriks berikut menghitung jumlah persentase dua partai besar
dan menunjukkan bahwa pangsa partai kecil di parlemen meningkat hingga 2009.


\>BT1:=(BT.[1;1;0;0;0])'\*100


    [84.29,  81.25,  81.1659,  82.7529,  72.9642,  61.8971,  79.8732]

Plot statistik sederhana ini menampilkan garis dan titik secara bersamaan.
Cara lain adalah memanggil plot2d dua kali dengan opsi &gt;add.


\>statplot(YT,BT1,"b"):


Tentukan warna untuk setiap partai.


\>CP:=[rgb(0.5,0.5,0.5),red,yellow,green,rgb(0.8,0,0)];


Hasil pemilu 2009 dan perubahannya dapat ditampilkan dalam satu gambar menggunakan figure.
Setiap plot dapat menambahkan satu vektor kolom.


\>figure(2,1);  ...  
\>   figure(1); columnsplot(BW[6,3:7],P,color=CP); ...  
\>   figure(2); columnsplot(BW[6,3:7]-BW[5,3:7],P,color=CP);  ...  
\>   figure(0):


Plot data menggabungkan beberapa baris data statistik dalam satu gambar.


\>J:=BW[,1]'; DP:=BW[,3:7]'; ...  
\>   dataplot(YT,BT',color=CP);  ...  
\>   labelbox(P,colors=CP,styles="[]",\>points,w=0.2,x=0.3,y=0.4):


Plot kolom 3D menampilkan data statistik sebagai kolom. Kita memberikan label untuk baris
dan kolom. Parameter angle menentukan sudut pandang.


\>columnsplot3d(BT,scols=P,srows=YT, ...  
\>     angle=30°,ccols=CP):


Diagram mosaik merupakan representasi lain. Kolom-kolom pada diagram mewakili
kolom matriks. Karena label CDU/CSU panjang, kita gunakan jendela yang lebih kecil
dari biasanya.


\>shrinkwindow(\>smaller);  ...  
\>   mosaicplot(BT',srows=YT,scols=P,color=CP,style="#"); ...  
\>   shrinkwindow():


Kita juga dapat membuat diagram lingkaran. Karena hitam dan kuning membentuk koalisi, urutan elemen disesuaikan.


\>i=[1,3,5,4,2]; piechart(BW[6,3:7][i],color=CP[i],lab=P[i]):


Berikut jenis plot lainnya.


\>starplot(normal(1,10)+4,lab=1:10,\>rays):


Beberapa plot plot2d berguna untuk statistika. Berikut diagram impuls data acak yang tersebar seragam
pada interval [0,1].


\>plot2d(makeimpulse(1:10,random(1,10)),\>bar):


Untuk data berdistribusi eksponensial, plot logaritmik mungkin lebih sesuai.


\>logimpulseplot(1:10,-log(random(1,10))\*10):


Fungsi columnsplot() lebih mudah digunakan karena hanya memerlukan vektor nilai. Fungsi ini juga
memungkinkan label ditentukan sesuai kebutuhan, seperti yang telah ditunjukkan.


Berikut penerapan lain: menghitung frekuensi huruf dalam kalimat dan menggambarkannya.


\>v=strtochar("the quick brown fox jumps over the lazy dog"); ...  
\>   w=ascii("a"):ascii("z"); x=getmultiplicities(w,v); ...  
\>   cw=[]; for k=w; cw=cw|char(k); end; ...  
\>   columnsplot(x,lab=cw,width=0.05):


Sumbu grafik juga dapat diatur secara manual.


\>n=10; p=0.4; i=0:n; x=bin(n,i)\*p^i\*(1-p)^(n-i); ...  
\>   columnsplot(x,lab=i,width=0.05,<frame,<grid); ...  
\>   yaxis(0,0:0.1:1,style="-\>",\>left); xaxis(0,style="."); ...  
\>   label("p",0,0.25), label("i",11,0); ...  
\>   textbox(["Binomial distribution","with p=0.4"]):


Berikut cara menggambarkan frekuensi nilai-nilai dalam vektor.


Kita membuat vektor bilangan bulat acak dari 1 sampai 6.


\>v:=intrandom(1,10,10)


    [8,  5,  8,  8,  6,  8,  8,  3,  5,  5]

Kemudian, ambil nilai-nilai unik dalam v.


\>vu:=unique(v)


    [3,  5,  6,  8]

Frekuensinya lalu digambarkan dengan diagram kolom.


\>columnsplot(getmultiplicities(vu,v),lab=vu,style="/"):


Kita akan menunjukkan fungsi untuk distribusi empiris data.


\>x=normal(1,20);


Fungsi empdist(x,vs) memerlukan data yang telah diurutkan. Karena itu, urutkan x sebelum
menggunakannya.


\>xs=sort(x);


Selanjutnya, distribusi empiris dan batang kerapatan digambarkan bersama. Alih-alih memakai
diagram batang, kali ini kita menggunakan grafik berbentuk gigi gergaji.


\>figure(2,1); ...  
\>   figure(1); plot2d("empdist",-4,4;xs); ...  
\>   figure(2); plot2d(histo(x,v=-4:0.2:4,<bar));  ...  
\>   figure(0):


Diagram pencar mudah dibuat di Euler menggunakan plot titik. Grafik
berikut menunjukkan bahwa X dan X+Y memiliki korelasi positif yang
jelas.


\>x=normal(1,100); plot2d(x,x+rotright(x),\>points,style=".."):


Kita sering membandingkan dua sampel dari distribusi berbeda. Hal ini dapat dilakukan dengan
diagram kuantil-kuantil (Q-Q plot).


Sebagai uji, bandingkan distribusi-t Student dengan distribusi eksponensial.


\>x=randt(1,1000,5); y=randnormal(1,1000,mean(x),dev(x)); ...  
\>   plot2d("x",r=6,style="--",yl="normal",xl="student-t",\>vertical); ...  
\>   plot2d(sort(x),sort(y),\>points,color=red,style="x",\>add):


Plot menunjukkan bahwa nilai distribusi normal cenderung lebih kecil pada bagian ekor distribusi.
dibandingkan nilai distribusi t.


Jika dua distribusi memiliki ukuran sampel berbeda, sampel yang lebih kecil dapat diperluas atau sampel yang lebih besar
dapat diperkecil. Fungsi berikut dapat melakukan keduanya dengan menggunakan median pada
persentase antara 0 dan 1.


\>function medianexpand (x,n) := median(x,p=linspace(0,1,n-1));


Mari bandingkan dua distribusi berukuran sama.


\>x=random(1000); y=random(400); ...  
\>   plot2d("x",0,1,style="--"); ...  
\>   plot2d(sort(medianexpand(x,400)),sort(y),\>points,color=red,style="x",\>add):


# Regresi dan Korelasi

Regresi linier dapat dilakukan dengan polyfit() atau fungsi pencocokan lainnya.


Sebagai awal, cari garis regresi data satu variabel menggunakan polyfit(x,y,1).


\>x=1:10; y=[2,3,1,5,6,3,7,8,9,8]; writetable(x'|y',labc=["x","y"])


             x         y
             1         2
             2         3
             3         1
             4         5
             5         6
             6         3
             7         7
             8         8
             9         9
            10         8

Kita bandingkan pencocokan tanpa bobot dan berbobot. Pertama, hitung koefisien regresi tanpa bobot.


\>p=polyfit(x,y,1)


    [0.733333,  0.812121]

Selanjutnya, hitung koefisien dengan bobot yang lebih menekankan nilai-nilai terakhir.


\>w &= "exp(-(x-10)^2/10)"; pw=polyfit(x,y,1,w=w(x))


    [4.71566,  0.38319]

Titik, garis regresi, dan bobot ditampilkan dalam satu gambar.


\>figure(2,1);  ...  
\>   figure(1); statplot(x,y,"b",xl="Regression"); ...  
\>     plot2d("evalpoly(x,p)",\>add,color=blue,style="--"); ...  
\>     plot2d("evalpoly(x,pw)",5,10,\>add,color=red,style="--"); ...  
\>   figure(2); plot2d(w,1,10,\>filled,style="/",fillcolor=red,xl=w); ...  
\>   figure(0):


Contoh lain menggunakan survei mahasiswa yang mencatat usia mahasiswa, usia orang tua,
dan jumlah saudara kandung.


Kolom kedua tabel berisi "m" dan "f". Variabel tok2 digunakan untuk menetapkan
padanan token secara langsung, bukan membiarkan readtable() mengumpulkannya otomatis.
Data survei mahasiswa ditulis langsung di notebook.


\>open("table1.dat","w"); ...  
\>   writeln("Person Sex Age Mother Father Siblings"); ...  
\>   writeln("1 m 29 58 61 1"); ...  
\>   writeln("2 f 26 53 54 2"); ...  
\>   writeln("3 m 24 49 55 1"); ...  
\>   writeln("4 f 25 56 63 3"); ...  
\>   writeln("5 f 25 49 53 0"); ...  
\>   writeln("6 f 23 55 55 2"); ...  
\>   writeln("7 m 23 48 54 2"); ...  
\>   writeln("8 m 27 56 58 1"); ...  
\>   writeln("9 m 25 57 59 1"); ...  
\>   writeln("10 m 24 50 54 1"); ...  
\>   writeln("11 f 26 61 65 1"); ...  
\>   writeln("12 m 24 50 52 1"); ...  
\>   writeln("13 m 29 54 56 1"); ...  
\>   writeln("14 m 28 48 51 2"); ...  
\>   writeln("15 f 23 52 52 1"); ...  
\>   writeln("16 m 24 45 57 1"); ...  
\>   writeln("17 f 24 59 63 0"); ...  
\>   writeln("18 f 23 52 55 1"); ...  
\>   writeln("19 m 24 54 61 2"); ...  
\>   writeln("20 f 23 54 55 1"); ...  
\>   close();

\>{MS,hd}:=readtable("table1.dat",tok2:=["m","f"]);  ...  
\>   writetable(MS,labc=hd,tok2:=["m","f"]);


Bagaimana hubungan antarusia tersebut? Gambaran awal dapat diperoleh dari diagram pencar berpasangan.


\>scatterplots(tablecol(MS,3:5),hd[3:5]):


Terlihat bahwa usia ayah dan ibu saling berkaitan. Mari tentukan dan
gambarkan garis regresinya.


\>cs:=MS[,4:5]'; ps:=polyfit(cs[1],cs[2],1)


Model tersebut kurang tepat. Garis regresinya s=17+0,74t, dengan t sebagai usia
ibu dan s sebagai usia ayah. Selisih usia mungkin sedikit bergantung pada
usia, tetapi tidak sebesar yang ditunjukkan model tersebut.


Model yang lebih masuk akal adalah s=a+t. Nilai a merupakan rata-rata s-t, yaitu selisih usia rata-rata
antara ayah dan ibu.


\>da:=mean(cs[2]-cs[1])


Mari gambarkan kedua model bersama titik-titik pada satu diagram pencar.


\>plot2d(cs[1],cs[2],\>points);  ...  
\>   plot2d("evalpoly(x,ps)",color=red,style=".",\>add);  ...  
\>   plot2d("x+da",color=blue,\>add):


Berikut diagram kotak untuk kedua kelompok usia. Diagram ini menunjukkan bahwa sebaran usianya berbeda.


\>boxplot(cs,["mothers","fathers"]):


Selisih median lebih kecil daripada selisih rata-ratanya.


\>median(cs[2])-median(cs[1])


Koefisien korelasi menunjukkan hubungan positif.


\>correl(cs[1],cs[2])


Korelasi peringkat mengukur kesamaan urutan pada kedua vektor. Nilainya juga cukup
positif.


\>rankcorrel(cs[1],cs[2])


# Membuat Fungsi Baru

Bahasa EMT dapat digunakan untuk memprogram fungsi baru. Sebagai contoh, kita definisikan fungsi
kemencengan (skewness).


dengan m sebagai rata-rata x.


\>function skew (x:vector) ...


    m=mean(x);
    return sqrt(cols(x))*sum((x-m)^3)/(sum((x-m)^2))^(3/2);
    endfunction
</pre>
Bahasa matriks memungkinkan implementasi yang ringkas dan
efisien. Mari uji fungsi ini.


\>data=normal(20); skew(normal(10))


    -0.198710316203

Berikut fungsi lain yang disebut koefisien kemencengan Pearson.


\>function skew1 (x) := 3\*(mean(x)-median(x))/dev(x)

\>skew1(data)


    -0.0801873249135

# Simulasi Monte Carlo

Euler dapat menyimulasikan kejadian acak. Beberapa contoh sederhana telah ditampilkan di atas. Berikut
simulasi 1.000 kali pelemparan tiga dadu dan penghitungan distribusi
jumlah mata dadunya.


\>ds:=sum(intrandom(1000,3,6))';  fs=getmultiplicities(3:18,ds)


    [5,  17,  35,  44,  75,  97,  114,  116,  143,  116,  104,  53,  40,
    22,  13,  6]

Sekarang hasilnya dapat digambarkan.


\>columnsplot(fs,lab=3:18):


Distribusi teoretisnya lebih sulit ditentukan. Untuk itu, kita gunakan rekursi.


Fungsi berikut menghitung banyaknya cara menyatakan k sebagai jumlah
n bilangan antara 1 dan m. Perhitungannya dilakukan secara rekursif.


\>function map countways (k; n, m) ...


      if n==1 then return k>=1 && k<=m
      else
        sum=0; 
        loop 1 to m; sum=sum+countways(k-#,n-1,m); end;
        return sum;
      end;
    endfunction
</pre>
Berikut hasil untuk tiga kali pelemparan dadu.


\>countways(5:25,5,5)


    [1,  5,  15,  35,  70,  121,  185,  255,  320,  365,  381,  365,  320,
    255,  185,  121,  70,  35,  15,  5,  1]

\>cw=countways(3:18,3,6)


    [1,  3,  6,  10,  15,  21,  25,  27,  27,  25,  21,  15,  10,  6,  3,
    1]

Nilai teoretis ditambahkan ke grafik.


\>plot2d(cw/6^3\*1000,\>add); plot2d(cw/6^3\*1000,\>points,\>add):


Dalam simulasi berikut, simpangan rata-rata dari n variabel acak normal dengan rata-rata 0 dan
simpangan baku 1 adalah 1/sqrt(n).


\>longformat; 1/sqrt(10)


    0.316227766017

Mari periksa melalui simulasi. Kita bangkitkan 10.000 vektor acak, masing-masing berisi 10 nilai.


\>M=normal(10000,10); dev(mean(M)')


    0.319493614817

\>plot2d(mean(M)',\>distribution):


Median dari 10 nilai normal tersebut memiliki simpangan lebih besar.


\>dev(median(M)')


    0.374460271535

Karena lintasan acak mudah dibangkitkan, kita dapat menyimulasikan proses Wiener. Kita mengambil 1.000
langkah untuk masing-masing dari 1.000 proses. Kemudian, gambarkan simpangan baku dan rata-rata langkah ke-n
proses tersebut beserta nilai teoretis berwarna merah.


\>n=1000; m=1000; M=cumsum(normal(n,m)/sqrt(m)); ...  
\>   t=(1:n)/n; figure(2,1); ...  
\>   figure(1); plot2d(t,mean(M')'); plot2d(t,0,color=red,\>add); ...  
\>   figure(2); plot2d(t,dev(M')'); plot2d(t,sqrt(t),color=red,\>add); ...  
\>   figure(0):


# Uji Statistik

Uji merupakan alat penting dalam statistika. Euler menyediakan beragam uji. Fungsi-fungsi ini mengembalikan
peluang signifikansi (p-value) untuk menguji hipotesis nol.


Sebagai contoh, kita menguji lemparan dadu dengan distribusi seragam. Dari 600 lemparan, diperoleh
frekuensi berikut untuk diuji menggunakan uji khi-kuadrat.


\>chitest([90,103,114,101,103,89],dup(100,6)')


    0.498830517952

Uji khi-kuadrat juga memiliki mode yang menggunakan simulasi Monte Carlo untuk menguji
statistik. Hasilnya seharusnya hampir sama. Parameter &gt;p menafsirkan vektor y sebagai
vektor peluang.


\>chitest([90,103,114,101,103,89],dup(1/6,6)',\>p,\>montecarlo)


    0.526

Galat ini cukup besar sehingga hipotesis distribusi seragam tidak dapat ditolak. Ini tidak membuktikan
bahwa dadu pasti adil; data ini hanya belum memberi alasan untuk menolak hipotesis tersebut.


Selanjutnya, bangkitkan 1.000 hasil lemparan dadu secara acak dan lakukan uji yang sama.


\>n=1000; t=random([1,n\*6]); chitest(count(t\*6,6),dup(n,6)')


    0.528028118442

Mari uji hipotesis bahwa rata-rata populasi adalah 100 menggunakan uji-t.


\>s=200+normal([1,100])\*10; ...  
\>   ttest(mean(s),dev(s),100,200)


    0.0218365848476

Fungsi ttest() memerlukan rata-rata sampel, simpangan baku, jumlah data, dan rata-rata
populasi yang diuji.


Sekarang uji apakah dua pengukuran memiliki rata-rata yang sama. Hipotesis kesamaan rata-rata ditolak
jika nilai p &lt; 0,05.


\>tcomparedata(normal(1,10),normal(1,10))


    0.38722000942

Jika salah satu distribusi digeser, hipotesis lebih sering ditolak. Ulangi simulasi ini beberapa
kali untuk mengamati pengaruhnya.


\>tcomparedata(normal(1,10),normal(1,10)+2)


    5.60009101758e-07

Pada contoh berikut, simulasikan 100 percobaan yang masing-masing terdiri dari 20 lemparan dadu, lalu hitung kemunculan angka satu.
Rata-rata teoretis banyaknya angka satu adalah 20/6 ˜ 3,3.


\>R=random(100,20); R=sum(R\*6<=1)'; mean(R)


    3.28

Selanjutnya, bandingkan banyaknya kemunculan angka satu dengan distribusi binomial. Gambarkan dahulu
distribusi jumlah kemunculan angka satu.


\>plot2d(R,distribution=max(R)+1,even=1,style="\\/"):

\>t=count(R,21);


Selanjutnya, hitung frekuensi harapan.


\>n=0:20; b=bin(20,n)\*(1/6)^n\*(5/6)^(20-n)\*100;


Beberapa kategori perlu digabung agar frekuensi harapannya cukup besar.


\>t1=sum(t[1:2])|t[3:7]|sum(t[8:21]); ...  
\>   b1=sum(b[1:2])|b[3:7]|sum(b[8:21]);


Uji khi-kuadrat menolak hipotesis bahwa data mengikuti distribusi binomial pada taraf uji yang digunakan.
jika nilai p &lt; 0,05.


\>chitest(t1,b1)


    0.53921579764

Contoh berikut memuat hasil pemungutan suara dari dua kelompok (misalnya laki-laki dan perempuan) yang memilih
satu dari enam partai.


\>A=[23,37,43,52,64,74;27,39,41,49,63,76];  ...  
\>     writetable(A,wc=6,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m    23    37    43    52    64    74
         f    27    39    41    49    63    76

Kita menguji apakah pilihan partai independen dari jenis kelamin menggunakan uji tabel khi-kuadrat.
Nilai-p cukup besar sehingga independensi tidak dapat ditolak. Berdasarkan data ini, kita belum dapat menyimpulkan apakah pilihan
partai bergantung pada jenis kelamin.


\>tabletest(A)


    0.990701632326

Berikut tabel frekuensi harapan berdasarkan asumsi independensi pilihan suara.


\>writetable(expectedtable(A),wc=6,dc=1,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m  24.9  37.9  41.9  50.3  63.3  74.7
         f  25.1  38.1  42.1  50.7  63.7  75.3

Koefisien kontingensi terkoreksi dapat dihitung. Karena nilainya mendekati 0, hubungan antara
pilihan suara dan jenis kelamin pada data ini memiliki hubungan yang lemah.


\>contingency(A)


    0.0427225484717

# Uji Statistik Lanjutan

Selanjutnya, gunakan analisis varians (uji-F) untuk menguji apakah tiga sampel normal
memiliki rata-rata yang sama. Metode ini disebut ANOVA. Di Euler, fungsi
Fungsi varanalysis() 


\>x1=[109,111,98,119,91,118,109,99,115,109,94]; mean(x1),


    106.545454545

\>x2=[120,124,115,139,114,110,113,120,117]; mean(x2),


    119.111111111

\>x3=[120,112,115,110,105,134,105,130,121,111]; mean(x3)


    116.3

\>varanalysis(x1,x2,x3)


    0.0138048221371

Hasil ini berarti hipotesis kesamaan rata-rata ditolak pada tingkat kesalahan
1,38%.


Uji median juga tersedia untuk menguji apakah dua sampel berasal dari distribusi yang sama dengan membandingkan median
terhadap median gabungan.


\>a=[56,66,68,49,61,53,45,58,54];

\>b=[72,81,51,73,69,78,59,67,65,71,68,71];

\>mediantest(a,b)


    0.0241724220052

Uji peringkat juga menguji kesamaan distribusi dan umumnya lebih peka daripada uji median.


\>ranktest(a,b)


    0.00199969612469

Pada contoh berikut, kedua distribusi memiliki rata-rata yang sama.


\>ranktest(random(1,100),random(1,50)\*3-1)


    0.129608141484

Sekarang simulasikan dua perlakuan a dan b yang diterapkan pada
kelompok orang yang sama.


\>a=[8.0,7.4,5.9,9.4,8.6,8.2,7.6,8.1,6.2,8.9];

\>b=[6.8,7.1,6.8,8.3,7.9,7.2,7.4,6.8,6.8,8.1];


Uji tanda menilai apakah perlakuan a cenderung lebih baik daripada b.


\>signtest(a,b)


    0.0546875

Nilai p masih terlalu besar untuk menolak hipotesis bahwa a dan b sama baiknya.


Uji Wilcoxon lebih peka daripada uji tanda, tetapi menggunakan besar kuantitatif
selisih berpasangan.


\>wilcoxon(a,b)


    0.0296680599405

Mari coba dua uji tambahan menggunakan data yang dibangkitkan.


\>wilcoxon(normal(1,20),normal(1,20)-1)


    0.0068706451766

\>wilcoxon(normal(1,20),normal(1,20))


    0.275145971064

# Bilangan Acak

Berikut pengujian pembangkit bilangan acak. Euler menggunakan pembangkit yang baik, sehingga
kita tidak memperkirakan adanya masalah.


Pertama, bangkitkan sepuluh juta bilangan acak pada interval [0,1].


\>n:=10000000; r:=random(1,n);


Kemudian, hitung jarak antarindeks yang nilai acaknya kurang dari 0,05.


\>a:=0.05; d:=differences(nonzeros(r<a));


Terakhir, gambarkan frekuensi setiap jarak dan bandingkan dengan nilai
harapan.


\>m=getmultiplicities(1:100,d); plot2d(m); ...  
\>     plot2d("n\*(1-a)^(x-1)\*a^2",color=red,\>add):


Hapus data dari memori.


\>remvalue n;


# Pengenalan bagi Pengguna R

EMT tidak dimaksudkan untuk menyaingi R sebagai paket statistika. Namun, EMT menyediakan banyak
prosedur dan fungsi statistika yang dapat memenuhi kebutuhan dasar.
EMT juga dilengkapi paket numerik dan sistem aljabar komputer.


Bagian ini ditujukan bagi pengguna yang mengenal R dan ingin memahami perbedaan
sintaks EMT dan R. Kita membahas beberapa perbedaan sintaks yang penting untuk
diketahui.


Kita juga melihat cara bertukar data antara kedua sistem.


Catatan: bagian ini masih dapat dikembangkan.


# Sintaks Dasar

Salah satu hal pertama yang dipelajari di R adalah membuat vektor. Perbedaan utama di EMT ialah operator :
dapat menerima ukuran langkah dan memiliki prioritas operasi yang rendah.


\>n=10; 0:n/20:n-1


    [0,  0.5,  1,  1.5,  2,  2.5,  3,  3.5,  4,  4.5,  5,  5.5,  6,  6.5,
    7,  7.5,  8,  8.5,  9]

Fungsi c() tidak tersedia. Elemen dapat digabungkan menggunakan sintaks vektor.


Contoh berikut diadaptasi dari "Introduction to R" yang disertakan dalam
proyek R. Urutan tutorial ini mengikuti pembahasan yang serupa.


\>x=[10.4, 5.6, 3.1, 6.4, 21.7]; [x,0,x]


    [10.4,  5.6,  3.1,  6.4,  21.7,  0,  10.4,  5.6,  3.1,  6.4,  21.7]

Operator titik dua dengan ukuran langkah di EMT digantikan oleh fungsi seq() di R. Kita dapat menulis
fungsi ini di EMT.


\>function seq(a,b,c) := a:b:c; ...  
\>   seq(0,-0.1,-1)


    [0,  -0.1,  -0.2,  -0.3,  -0.4,  -0.5,  -0.6,  -0.7,  -0.8,  -0.9,  -1]

Fungsi rep() dari R tidak tersedia di di EMT. Untuk masukan berupa vektor, fungsi tersebut dapat ditulis
sebagai berikut.


\>function rep(x:vector,n:index) := flatten(dup(x,n)); ...  
\>   rep(x,2)


    [10.4,  5.6,  3.1,  6.4,  21.7,  10.4,  5.6,  3.1,  6.4,  21.7]

Simbol "=" atau ":=" digunakan untuk penugasan. Operator "-&gt;" menyatakan satuan di EMT.


\>125km -\> " miles"


    77.6713990297 miles

Operator penugasan "&lt;-" dapat membingungkan. Perintah berikut
membandingkan a dengan -4 di di EMT.


\>a=2; a<-4


    0

Di R, "a&lt;-4&lt;3" dapat dijalankan, tetapi "a&lt;-4&lt;-3" tidak. Ambiguitas serupa pernah ada di EMT, tetapi telah
dihilangkan secara bertahap.


EMT dan R memiliki vektor logika. Di EMT, angka 0 dan 1 masing-masing mewakili nilai
salah dan benar. Di R, nilai true dan false juga dapat digunakan dalam operasi aritmetika biasa
seperti di di EMT.


\>x<5, %\*x


    [0,  0,  1,  0,  0]
    [0,  0,  3.1,  0,  0]

EMT menampilkan galat atau menghasilkan NAN bergantung pada pengaturan "errors".


\>errors off; 0/0, isNAN(sqrt(-1)), errors on;


    NAN
    1

String di R dan EMT mengikuti lokal sistem dan tidak selalu menggunakan Unicode.


R menyediakan paket untuk Unicode. EMT juga dapat menggunakan string Unicode. String Unicode
dapat diterjemahkan ke dan dari enkode lokal. Selain itu, u"..." dapat memuat entitas
HTML.


\>u"&#169; Ren&eacut; Grothmann"


    Â© RenÃ© Grothmann

Karakter berikut mungkin tidak tampil dengan benar di sistem Anda, bergantung pada dukungan font.
Tampilannya bergantung pada font yang digunakan.


\>chartoutf([480])


    Ç 

String digabungkan menggunakan "+" atau "|". Penggabungan dapat menyertakan
angka yang dicetak mengikuti format aktif.


\>"pi = "+pi


    pi = 3.14159265359

# Pengindeksan

Pada umumnya, pengindeksan bekerja seperti di R.


Namun, indeks negatif di EMT dihitung dari akhir vektor, sedangkan R menafsirkan x[n]
sebagai vektor x tanpa elemen ke-n.


\>x, x[1:3], x[-2]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [10.4,  5.6,  3.1]
    6.4

Perilaku seperti di R dapat diperoleh menggunakan drop() di di EMT.


\>drop(x,2)


    [10.4,  3.1,  6.4,  21.7]

Berbeda dari R, vektor logika tidak dapat langsung digunakan sebagai indeks di EMT. Kita perlu
ambil terlebih dahulu elemen yang tidak nol di EMT.


\>x, x\>5, x[nonzeros(x\>5)]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [1,  1,  0,  1,  1]
    [10.4,  5.6,  6.4,  21.7]

Seperti di R, vektor indeks dapat memuat indeks berulang.


\>x[[1,2,2,1]]


    [10.4,  5.6,  5.6,  10.4]

Namun, EMT tidak mendukung nama sebagai indeks. Dalam paket statistika, hal ini kadang
diperlukan agar elemen vektor lebih mudah diakses.


Untuk meniru perilaku tersebut, kita dapat mendefinisikan fungsi berikut.


\>function select\_named (v,i,s) := v[indexof(s,i)]; ...  
\>   s=["first","second","third","fourth"]; select\_named(x,["first","third"],s)


    

# Tipe Data

EMT memiliki tipe data yang lebih tetap daripada R. R mendukung vektor yang dapat bertambah. Kita dapat membuat
vektor numerik kosong v lalu mengisi elemen v[17]. Hal ini tidak dapat dilakukan dengan cara yang sama
di EMT.


Cara berikut kurang efisien.


\>v=[]; for i=1 to 10000; v=v|i; end;


EMT membentuk vektor baru dari v dan i, lalu menyalinnya kembali
ke variabel global v.


Cara yang lebih efisien ialah menentukan ukuran vektor terlebih dahulu.


\>v=zeros(10000); for i=1 to 10000; v[i]=i; end;


Untuk mengubah tipe data di EMT, gunakan fungsi seperti complex().


\>complex(1:4)


    [ 1+0i ,  2+0i ,  3+0i ,  4+0i  ]

Konversi ke string hanya tersedia untuk tipe data dasar. Format aktif digunakan
saat menggabungkan string sederhana. Fungsi print() atau frac() juga dapat digunakan.


Untuk vektor, kita dapat menulis fungsi sendiri.


\>function tostr (v) ...


    s="[";
    loop 1 to length(v);
       s=s+print(v[#],2,0);
       if #<length(v) then s=s+","; endif;
    end;
    return s+"]";
    endfunction
</pre>
\>tostr(linspace(0,1,10))


    [0.00,0.10,0.20,0.30,0.40,0.50,0.60,0.70,0.80,0.90,1.00]

Untuk pertukaran data dengan Maxima, tersedia fungsi convertmxm(), yang juga dapat digunakan untuk
memformat vektor sebagai keluaran.


\>convertmxm(1:10)


    [1,2,3,4,5,6,7,8,9,10]

Untuk memperoleh kode LaTeX, gunakan perintah tex.


\>tex(&[1,2,3])


    \left[ 1 , 2 , 3 \right] 

# Faktor dan Tabel

Pengantar R memuat contoh mengenai faktor.


Berikut daftar wilayah untuk 30 pengamatan.


\>austates = ["tas", "sa", "qld", "nsw", "nsw", "nt", "wa", "wa", ...  
\>   "qld", "vic", "nsw", "vic", "qld", "qld", "sa", "tas", ...  
\>   "sa", "nt", "wa", "vic", "qld", "nsw", "nsw", "wa", ...  
\>   "sa", "act", "nsw", "vic", "vic", "act"];


Anggap kita juga memiliki data pendapatan yang bersesuaian untuk setiap wilayah.


\>incomes = [60, 49, 40, 61, 64, 60, 59, 54, 62, 69, 70, 42, 56, ...  
\>   61, 61, 61, 58, 51, 48, 65, 49, 49, 41, 48, 52, 46, ...  
\>   59, 46, 58, 43];


Sekarang kita akan menghitung rata-rata pendapatan untuk setiap wilayah. Sebagai program statistika, R
menyediakan factor() dan tapply() untuk keperluan tersebut.


Di EMT, hal ini dilakukan dengan mencari indeks wilayah dalam daftar wilayah unik.


\>auterr=sort(unique(austates)); f=indexofsorted(auterr,austates)


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

Kita juga dapat menulis fungsi perulangan sendiri untuk mengolah satu faktor.


Atau, kita dapat meniru fungsi tapply() seperti berikut.


\>function map tappl (i; f$:call, cat, x) ...


    u=sort(unique(cat));
    f=indexof(u,cat);
    return f$(x[nonzeros(f==indexof(u,i))]);
    endfunction
</pre>
Cara ini kurang efisien karena menghitung ulang daftar wilayah unik untuk setiap i, tetapi tetap dapat digunakan.


\>tappl(auterr,"mean",austates,incomes)


    [44.5,  57.3333333333,  55.5,  53.6,  55,  60.5,  56,  52.25]

Fungsi ini juga dapat menerima vektor wilayah.


\>tappl(["act","nsw"],"mean",austates,incomes)


    [44.5,  57.3333333333]

Paket statistika EMT menyediakan tabel seperti di R. Fungsi readtable() dan
writetable() digunakan untuk membaca dan menampilkan data tabel.


Dengan demikian, rata-rata pendapatan setiap wilayah dapat ditampilkan dengan rapi.


\>writetable(tappl(auterr,"mean",austates,incomes),labc=auterr,wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

Kita juga dapat meniru perilaku fungsi R dengan lebih lengkap.


Faktor sebaiknya disimpan dalam collection bersama jenis data dan kategorinya (wilayah
pada contoh ini). Di EMT, kita turut menyimpan indeks yang telah dihitung.


\>function makef (t) ...


    ## Factor data
    ## Returns a collection with data t, unique data, indices.
    ## See: tapply
    u=sort(unique(t));
    return {{t,u,indexofsorted(u,t)}};
    endfunction
</pre>
\>statef=makef(austates);


Elemen ketiga collection kini memuat indeks.


\>statef[3]


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

Sekarang kita dapat meniru tapply() dengan cara berikut. Fungsi ini mengembalikan collection berisi
data tabel dan judul kolom.


\>function tapply (t:vector,tf,f$:call) ...


    ## Makes a table of data and factors
    ## tf : output of makef()
    ## See: makef
    uf=tf[2]; f=tf[3]; x=zeros(length(uf));
    for i=1 to length(uf);
       ind=nonzeros(f==i);
       if length(ind)==0 then x[i]=NAN;
       else x[i]=f$(t[ind]);
       endif;
    end;
    return {{x,uf}};
    endfunction
</pre>
Pemeriksaan tipe data pada contoh ini masih terbatas. Penanganan khusus diberikan untuk kategori (faktor)
tanpa data. Panjang t dan validitas collection tf tetap perlu diperiksa.


Tabel ini dapat ditampilkan menggunakan writetable().


\>writetable(tapply(incomes,statef,"mean"),wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

# Matriks dan Larik

Array EMT hanya memiliki dua dimensi dan tipe datanya disebut matriks. Kita dapat membuat fungsi
untuk dimensi lebih tinggi atau menggunakan pustaka C.


R mendukung lebih dari dua dimensi. Array di R merupakan vektor dengan atribut dimensi.


Di EMT, vektor merupakan matriks satu baris. Fungsi redim() dapat mengubah dimensinya.


\>shortformat; X=redim(1:20,4,5)


            1         2         3         4         5 
            6         7         8         9        10 
           11        12        13        14        15 
           16        17        18        19        20 

Pengambilan baris, kolom, dan submatriks di EMT serupa dengan cara di R.


\>X[,2:3]


            2         3 
            7         8 
           12        13 
           17        18 

Di R, beberapa indeks vektor dapat langsung diberi nilai tertentu. Di EMT, hal yang sama
hanya dapat dilakukan menggunakan perulangan.


\>function setmatrixvalue (M, i, j, v) ...


    loop 1 to max(length(i),length(j),length(v))
       M[i{#},j{#}] = v{#};
    end;
    endfunction
</pre>
Contoh ini menunjukkan bahwa matriks EMT diteruskan sebagai referensi. Jika tidak ingin
mengubah matriks M asli, salin matriks tersebut di dalam fungsi.


\>setmatrixvalue(X,1:3,3:-1:1,0); X,


            1         2         0         4         5 
            6         0         8         9        10 
            0        12        13        14        15 
           16        17        18        19        20 

Di EMT, hasil kali luar hanya dapat dilakukan antara vektor melalui operasi matriks.
Satu vektor harus berbentuk kolom dan vektor lainnya berbentuk baris.


\>(1:5)\*(1:5)'


            1         2         3         4         5 
            2         4         6         8        10 
            3         6         9        12        15 
            4         8        12        16        20 
            5        10        15        20        25 

PDF pengantar R memuat contoh distribusi ab-cd
dengan a, b, c, d dipilih acak dari 0 sampai n. Solusi R membentuk array 4 dimensi lalu
menerapkan table() padanya.


Perhitungan dapat dilakukan dengan perulangan, tetapi cara ini kurang efisien di EMT maupun R.
Implementasi perulangan dalam C akan menjadi solusi tercepat.


Untuk meniru cara R, ratakan hasil perkalian ab
lalu bentuk matriks dari selisih ab-cd.


\>a=0:6; b=a'; p=flatten(a\*b); q=flatten(p-p'); ...  
\>   u=sort(unique(q)); f=getmultiplicities(u,q); ...  
\>   statplot(u,f,"h"):


Selain frekuensi tepat untuk setiap nilai, EMT dapat menghitung frekuensi pada
vektor rentang.


\>getfrequencies(q,-50:10:50)


    [0,  23,  132,  316,  602,  801,  333,  141,  53,  0]

Cara termudah untuk menggambarkan distribusi ini adalah sebagai berikut.


\>plot2d(q,distribution=11):


Frekuensi pada interval terpilih juga dapat dihitung terlebih dahulu. Pada contoh berikut,
perhitungan menggunakan getfrequencies() secara internal.


Karena histo() mengembalikan frekuensi, nilainya perlu diskalakan agar luas
di bawah histogram sama dengan 1.


\>{x,y}=histo(q,v=-55:10:55); y=y/sum(y)/differences(x); ...  
\>   plot2d(x,y,\>bar,style="/"):


# Daftar dan Koleksi

EMT memiliki dua jenis list. Jenis pertama adalah list global yang dapat diubah, sedangkan jenis lainnya
adalah list yang tidak dapat diubah. Di sini kita tidak membahas list global.


Jenis list yang tidak dapat diubah disebut collection di EMT. Collection mirip struktur di C, tetapi
elemennya hanya memiliki nomor, bukan nama.


\>L={{"Fred","Flintstone",40,[1990,1992]}}


    Fred
    Flintstone
    40
    [1990,  1992]

Elemen collection tidak memiliki nama, walaupun nama dapat ditetapkan untuk tujuan khusus. Elemen
diakses menggunakan nomor indeks.


\>(L[4])[2]


    1992

# Membaca dan Menulis Berkas Data

Bagian ini menjelaskan cara mengimpor matriks data dari sumber lain ke EMT.
Fungsi dasarnya adalah writematrix() dan readmatrix().


Berikut contoh membaca dan menulis vektor bilangan riil ke dalam berkas.


\>a=random(1,100); mean(a), dev(a),


    0.49815
    0.28037

Untuk menulis data ke berkas, gunakan writematrix().


Karena folder tutorial mungkin tidak memiliki izin tulis, contoh ini menyimpan data
di folder home pengguna. Untuk notebook pribadi, hal ini tidak diperlukan karena
berkas data dapat ditulis ke folder yang sama.


\>filename="test.dat";


Sekarang tulis vektor kolom a' ke berkas. Setiap baris berkas memuat satu angka.


\>writematrix(a',filename);


Untuk membaca data, gunakan readmatrix().


\>a=readmatrix(filename)';


Kemudian, hapus berkas tersebut.


\>fileremove(filename);

\>mean(a), dev(a),


    0.49815
    0.28037

writematrix() dan writetable() dapat dikonfigurasi untuk pengaturan lokal yang berbeda.


Sebagai contoh, sistem Indonesia menggunakan koma desimal; Excel biasanya menyimpan nilai
dengan koma desimal dan pemisah titik koma pada CSV (format bawaan menggunakan koma sebagai pemisah kolom)
Berkas "test.csv" akan muncul di folder kerja.


\>filename="test.csv"; ...  
\>   writematrix(random(5,3),file=filename,separator=",");


Berkas ini dapat langsung dibuka menggunakan Excel berpengaturan Indonesia.


\>fileremove(filename);


Data teks terkadang berisi token seperti berikut.


\>s1:="f m m f m m m f f f m m f";  ...  
\>   s2:="f f f m m f f";


Untuk memisahkan string menjadi token, definisikan vektor token.


\>tok:=["f","m"]


    f
    m

Hitung kemunculan setiap token di dalam string dan simpan hasilnya
ke dalam tabel.


\>M:=getmultiplicities(tok,strtokens(s1))\_ ...  
\>     getmultiplicities(tok,strtokens(s2));


Tampilkan tabel menggunakan token sebagai judul kolom.


\>writetable(M,labc=tok,labr=1:2,wc=8)


                   f       m
           1       6       7
           2       5       2

Untuk statistika, EMT dapat membaca dan menulis tabel.


\>file="test.dat"; open(file,"w"); ...  
\>   writeln("A,B,C"); writematrix(random(3,3)); ...  
\>   close();


Isi berkas tampak seperti berikut.


\>printfile(file)


    A,B,C
    0.7003664386138074,0.1875530821001213,0.3262339279660414
    0.5926249243193858,0.1522927283984059,0.368140583062521
    0.8065535209872989,0.7265910840408142,0.7332619844597152
    

readtable() dapat membaca data ini lalu mengembalikan kumpulan nilai
beserta judul kolom.


\>L=readtable(file,\>list);


writetable() dapat menampilkan kumpulan ini di notebook atau menyimpannya ke berkas.


\>writetable(L,wc=10,dc=5)


             A         B         C
       0.70037   0.18755   0.32623
       0.59262   0.15229   0.36814
       0.80655   0.72659   0.73326

Matriks nilai merupakan elemen pertama L. Perhatikan bahwa mean() di EMT menghitung rata-rata
setiap baris matriks.


\>mean(L[1])


      0.40472 
      0.37102 
      0.75547 

# Berkas CSV

Pertama, tulis matriks ke dalam berkas di folder kerja.
folder kerja. 


\>file="test.csv";  ...  
\>   M=random(3,3); writematrix(M,file);


Berikut isi berkas tersebut.


\>printfile(file)


    0.8221197733097619,0.821531098722547,0.7771240608094004
    0.8482947121863489,0.3237767724883862,0.6501422353377985
    0.1482301827518109,0.3297459716109594,0.6261901074210923
    

CSV ini dapat dibuka langsung di Excel pada sistem berbahasa Inggris. Jika membuka berkas
pada sistem yang menggunakan koma desimal, perhatikan tanda desimal saat mengimpor.


EMT juga menggunakan titik sebagai tanda desimal. Matriks dapat dibaca dari berkas menggunakan
readmatrix().


\>readmatrix(file)


      0.82212   0.82153   0.77712 
      0.84829   0.32378   0.65014 
      0.14823   0.32975   0.62619 

Beberapa matriks dapat ditulis ke satu berkas. Perintah open() membuka berkas untuk
penulisan dengan parameter "w". Parameter bawaan "r" digunakan untuk membaca.


\>open(file,"w"); writematrix(M); writematrix(M'); close();


Setiap matriks dipisahkan oleh baris kosong. Untuk membacanya, buka berkas dan panggil
readmatrix() several times.


\>open(file); A=readmatrix(); B=readmatrix(); A==B, close();


            1         0         0 
            0         1         0 
            0         0         1 

Di Excel atau aplikasi sejenis, ekspor matriks sebagai CSV (nilai dipisahkan koma). In
Excel 2007: pilih "Simpan sebagai", "Format lainnya", lalu "CSV". Pastikan tabel aktif
hanya memuat data yang ingin diekspor.


Berikut contohnya.


\>printfile("excel-data.csv")


    0;1000;1000,,
    1;1051,271096;1072,508181
    2;1105,170918;1150,273799
    3;1161,834243;1233,67806
    4;1221,402758;1323,129812
    5;1284,025417;1419,67549
    6;1349,858808;1521,961556
    7;1419,067549;1632,31622
    8;1491,824698;1750,6725
    9;1568,312185;1877,610579
    10;1648,721271;2013,752707

Contoh ini memakai titik koma sebagai pemisah kolom dan koma sebagai desimal. Pengaturan
dapat diubah di pengaturan sistem atau Excel, tetapi tidak diperlukan untuk membaca
matriks yang ditulis langsung di EMT.


Cara mudah membaca data ini di Euler adalah readmatrix(). Opsi comma mengganti koma dengan titik.
parameter &gt;comma. Untuk CSV bertitik desimal, hilangkan opsi tersebut.


\>M=readmatrix("excel-data.csv",\>comma)


    Error in line 2
    Error : Matrix rows do not agree
    
    

Gambarkan data berikut.


\>plot2d(M'[1],M'[2:3],\>points,color=[red,green]'):


Ada cara lain yang lebih dasar untuk membaca data dari berkas: buka berkas dan baca
angka baris demi baris. Fungsi getvectorline() membaca angka dalam satu baris.
Secara bawaan, tanda desimal yang digunakan adalah titik. Fungsi ini juga dapat memakai koma desimal
dengan memanggil setdecimaldot(",") sebelum fungsi digunakan.


Fungsi berikut merupakan contohnya. Pembacaan berhenti pada akhir berkas atau
baris kosong.


\>function myload (file) ...


    open(file);
    M=[];
    repeat
       until eof();
       v=getvectorline(3);
       if length(v)>0 then M=M_v; else break; endif;
    end;
    return M;
    close(file);
    endfunction
</pre>
\>myload(file)


      0.82212   0.82153   0.77712 
      0.84829   0.32378   0.65014 
      0.14823   0.32975   0.62619 

Semua angka dalam berkas tersebut juga dapat dibaca menggunakan getvector().


\>open(file); v=getvector(10000); close(); redim(v[1:9],3,3)


      0.82212   0.82153   0.77712 
      0.84829   0.32378   0.65014 
      0.14823   0.32975   0.62619 

Dengan demikian, vektor nilai dapat disimpan dengan satu nilai per baris dan dibaca kembali
dengan mudah.


\>v=random(1000); mean(v)


    0.50303

\>writematrix(v',file); mean(readmatrix(file)')


    0.50303

# Menggunakan Tabel

Tabel dapat digunakan untuk membaca atau menulis data numerik. Contoh berikut menulis tabel
dengan judul baris dan kolom ke dalam berkas.


\>file="test.tab"; M=random(3,3);  ...  
\>   open(file,"w");  ...  
\>   writetable(M,separator=",",labc=["one","two","three"]);  ...  
\>   close(); ...  
\>   printfile(file)


    one,two,three
          0.66,       0.2,      0.89
          0.28,      0.53,      0.31
          0.44,       0.3,      0.28

Berkas ini dapat diimpor ke Excel.


Untuk membaca berkas di EMT, gunakan readtable().


\>{M,headings}=readtable(file,\>clabs); ...  
\>   writetable(M,labc=headings)


           one       two     three
          0.66       0.2      0.89
          0.28      0.53      0.31
          0.44       0.3      0.28

# Menganalisis Satu Baris Data

Setiap baris juga dapat dievaluasi secara manual. Misalkan tersedia baris dengan format berikut.


\>line="2020-11-03,Tue,1'114.05"


    2020-11-03,Tue,1'114.05

Pertama, pecah baris tersebut menjadi token.


\>vt=strtokens(line)


    2020-11-03
    Tue
    1'114.05

Kemudian, evaluasi setiap elemen baris dengan fungsi yang sesuai.


\>day(vt[1]),  ...  
\>   indexof(["mon","tue","wed","thu","fri","sat","sun"],tolower(vt[2])),  ...  
\>   strrepl(vt[3],"'","")()


    738162
    2
    1114.05

Ekspresi reguler dapat digunakan untuk mengambil berbagai informasi dari sebuah baris
data.


Misalkan terdapat baris berikut dalam dokumen HTML.


\>line="<tr\><td\>1145.45</td\><td\>5.6</td\><td\>-4.5</td\><tr\>"


    &lt;tr&gt;&lt;td&gt;1145.45&lt;/td&gt;&lt;td&gt;5.6&lt;/td&gt;&lt;td&gt;-4.5&lt;/td&gt;&lt;tr&gt;

Untuk mengambil data ini, gunakan ekspresi reguler yang mencari


 - tanda kurung sudut tutup &gt;,  
 - string apa pun tanpa tanda kurung yang memiliki subpola "(...)",  
 - tanda kurung buka dan tutup dengan pencocokan terpendek,  
 - string lain apa pun yang tidak mengandung tanda kurung,  
 - serta tanda kurung sudut buka &lt;.  

Ekspresi reguler agak sulit dipelajari, tetapi sangat bermanfaat.


\>{pos,s,vt}=strxfind(line,"\>([^<\>]+)<.+?\>([^<\>]+)<");


Hasilnya berisi posisi dan teks yang cocok, serta vektor string untuk
subpola.


\>for k=1:length(vt); vt[k](), end;


    1145.45
    5.6

Fungsi berikut membaca semua nilai di antara tag &lt;td&gt; dan
&lt;/td&gt;.


\>function readtd (line) ...


    v=[]; cp=0;
    repeat
       {pos,s,vt}=strxfind(line,"<td.*?>(.+?)</td>",cp);
       until pos==0;
       if length(vt)>0 then v=v|vt[1]; endif;
       cp=pos+strlen(s);
    end;
    return v;
    endfunction
</pre>
\>readtd(line+"<td\>non-numerical</td\>")


    1145.45
    5.6
    -4.5
    non-numerical

# Membaca Data dari Web

Situs web atau berkas dengan URL dapat dibuka dan dibaca di EMT
baris demi baris.


Contoh ini membaca versi EMT terkini dari situs resminya. Gunakan
ekspresi reguler untuk mencari teks "Version ..." pada judul halaman.


\>function readversion () ...


    urlopen("http://www.euler-math-toolbox.de/Programs/Changes.html");
    repeat
      until urleof();
      s=urlgetline();
      k=strfind(s,"Version ",1);
      if k>0 then substring(s,k,strfind(s,"<",k)-1), break; endif;
    end;
    urlclose();
    endfunction
</pre>
\>readversion


    Version 2024-01-12

# Masukan dan Keluaran Variabel

Variabel dapat ditulis sebagai definisi Euler ke dalam berkas atau ke baris perintah.


\>writevar(pi,"mypi");


    mypi = 3.141592653589793;

Sebagai contoh, buat berkas Euler di folder kerja EMT.


\>file="test.e"; ...  
\>   writevar(random(2,2),"M",file); ...  
\>   printfile(file,3)


    M = [ ..
    0.5991820585590205, 0.7960280262224293;
    0.5167243983231363, 0.2996684599070898];

Berkas tersebut dapat dimuat untuk mendefinisikan matriks M.


\>load(file); show M,


    M = 
      0.59918   0.79603 
      0.51672   0.29967 

Jika writevar() dipanggil pada sebuah variabel, definisi variabel akan dicetak beserta
namanya.


\>writevar(M); writevar(inch$)


    M = [ ..
    0.5991820585590205, 0.7960280262224293;
    0.5167243983231363, 0.2996684599070898];
    inch$ = 0.0254;

Berkas dapat dibuka untuk ditulis ulang atau ditambahi. Contoh ini menambahkan data ke
berkas yang sudah dibuat.


\>open(file,"a"); ...  
\>   writevar(random(2,2),"M1"); ...  
\>   writevar(random(3,1),"M2"); ...  
\>   close();

\>load(file); show M1; show M2;


    M1 = 
      0.30287   0.15372 
       0.7504   0.75401 
    M2 = 
      0.27213 
     0.053211 
      0.70249 

Gunakan fileremove() untuk menghapus berkas.


\>fileremove(file);


Vektor baris dalam berkas tidak memerlukan koma jika setiap angka ditulis pada baris baru. Buatlah
berkas contoh dengan menulis tiap baris menggunakan writeln().


\>open(file,"w"); writeln("M = ["); ...  
\>   for i=1 to 5; writeln(""+random()); end; ...  
\>   writeln("];"); close(); ...  
\>   printfile(file)


    M = [
    0.344851384551
    0.0807510017715
    0.876519562911
    0.754157709472
    0.688392638934
    ];

\>load(file); M


    [0.34485,  0.080751,  0.87652,  0.75416,  0.68839]

# Proses dan Hasil Tugas yang telah saya kerjakan

# Analisis berkas Excel yang dibesmart

Data yang tersedia di Besmart telah saya olah dan masukkan ke dalam notebook EMT
beserta uraian materi yang tersusun.


\>Mexcel=[ ...  
\>   0,1000,1000; ...  
\>   1,1051.271096,1072.508181; ...  
\>   2,1105.170918,1150.273799; ...  
\>   3,1161.834243,1233.67806; ...  
\>   4,1221.402758,1323.129812; ...  
\>   5,1284.025417,1419.067549; ...  
\>   6,1349.858808,1521.961556; ...  
\>   7,1419.067549,1632.31622; ...  
\>   8,1491.824698,1750.6725; ...  
\>   9,1568.312185,1877.610579; ...  
\>   10,1648.721271,2013.752707];


Lihat ukuran matriks: seharusnya 11 baris dan 3 kolom.


\>rows(Mexcel), cols(Mexcel)


    11
    3

Perintah berikut menampilkan tabel dengan judul kolom x, y1, dan y2.


\>writetable(Mexcel,labc=["x","y1","y2"],wc=12)


               x          y1          y2
               0        1000        1000
               1     1051.27     1072.51
               2     1105.17     1150.27
               3     1161.83     1233.68
               4      1221.4     1323.13
               5     1284.03     1419.07
               6     1349.86     1521.96
               7     1419.07     1632.32
               8     1491.82     1750.67
               9     1568.31     1877.61
              10     1648.72     2013.75

Kolom pertama menyimpan x, kolom kedua y1, dan kolom ketiga y2.


\>xEx=Mexcel'[1]


    [0,  1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

\>y1Ex=Mexcel'[2]


    [1000,  1051.3,  1105.2,  1161.8,  1221.4,  1284,  1349.9,  1419.1,
    1491.8,  1568.3,  1648.7]

\>y2Ex=Mexcel'[3]


    [1000,  1072.5,  1150.3,  1233.7,  1323.1,  1419.1,  1522,  1632.3,
    1750.7,  1877.6,  2013.8]

Statistik deskriptif untuk dua deret hasil Excel.


\>mean(y1Ex), median(y1Ex), dev(y1Ex)


    1300.1
    1284
    215.04

\>mean(y2Ex), median(y2Ex), dev(y2Ex)


    1454.1
    1419.1
    335.86

\>min(y1Ex), max(y1Ex)


    1000
    1648.7

\>min(y2Ex), max(y2Ex)


    1000
    2013.8

Kuartil menunjukkan batas 25%, 50% (median), dan 75% data.


\>quantile(y1Ex,0.25), quantile(y1Ex,0.5), quantile(y1Ex,0.75)

\>quantile(y2Ex,0.25), quantile(y2Ex,0.5), quantile(y2Ex,0.75)


Diagram titik menampilkan hubungan antara x dan kedua deret y1 serta y2.


\>plot2d(xEx,y1Ex,\>points,color=red,style="o",xl="x",yl="Nilai"):

\>plot2d(xEx,y2Ex,\>points,color=blue,style="o",xl="x",yl="Nilai",\>add):


Diagram garis memudahkan melihat pola pertumbuhan kedua deret.


\>plot2d(xEx,y1Ex,color=red,style="-",xl="x",yl="Nilai"):

\>plot2d(xEx,y2Ex,color=blue,style="-",xl="x",yl="Nilai",\>add):


Regresi linier dilakukan terhadap y1 dan y2 sebagai fungsi x.


\>p1Ex=polyfit(xEx,y1Ex,1)


    [976.74,  64.679]

\>p2Ex=polyfit(xEx,y2Ex,1)


    [950.16,  100.79]

\>p1Ex, p2Ex


    [976.74,  64.679]
    [950.16,  100.79]

\>plot2d(xEx,y1Ex,\>points,color=red,style="o",xl="x",yl="Nilai"):

\>plot2d("evalpoly(x,p1Ex)",\>add,color=red,style="--"):


\>plot2d(xEx,y2Ex,\>points,color=blue,style="o",xl="x",yl="Nilai"):

\>plot2d("evalpoly(x,p2Ex)",\>add,color=blue,style="--"):


Koefisien korelasi mengukur kekuatan hubungan linier antara x dan masing-masing deret.


\>correl(xEx,y1Ex)


    0.99758

\>correl(xEx,y2Ex)


    0.99528

Hasil disimpan dalam bentuk tabel dan matriks untuk digunakan kembali.


\>writetable(Mexcel,labc=["x","y1","y2"],file="hasil\_excel.dat",wc=12)

\>writematrix(Mexcel,"hasil\_excel.csv")


Ringkasan dan interpretasi data Excel
Rata-rata y1 sekitar 1300,1 dengan simpangan baku 215,04; rata-rata y2 sekitar 1454,1
dengan simpangan baku 335,86. Seri y2 memiliki rata-rata dan variasi yang lebih besar.
Garis regresi memperkirakan kenaikan 64,68 unit per langkah untuk y1 dan 100,79 unit
per langkah untuk y2. Korelasi mendekati 1 menunjukkan hubungan linier positif yang kuat,
tetapi tidak membuktikan hubungan sebab-akibat.
Rata-rata merangkum pusat data, simpangan baku mengukur sebaran, korelasi mengukur arah
dan kekuatan hubungan linier, sedangkan regresi memodelkan respons terhadap x.
Kesimpulan bersifat deskriptif karena data berasal dari lembar kerja, bukan sampel acak.
* Materi Tambahan: Interval Kepercayaan dan Pemeriksaan Model
Interval kepercayaan 95% untuk rata-rata populasi
Contoh ini mengasumsikan populasi normal dan simpangan baku populasi diketahui, sigma=1,5.
Rumus intervalnya adalah rata-rata sampel +/- 1,96 kali sigma dibagi akar n.


\>xCI=[12,14,13,15,11,14,13,12,16,14]; nCI=cols(xCI);

\>meanCI=mean(xCI); sigmaCI=1.5; zCI=1.96;

\>marginCI=zCI\*sigmaCI/sqrt(nCI);

\>meanCI-marginCI, meanCI+marginCI


    12.4702903679
    14.3297096321

Interval hasilnya sekitar [12,47; 14,33]. Dengan asumsi model yang digunakan benar,
metode ini mencakup rata-rata populasi pada sekitar 95% pengambilan sampel berulang.
Interval ini bukan berarti ada peluang 95% bahwa parameter tetap berada pada satu interval tertentu.


Uji-t berpasangan
Gunakan pasangan pengukuran sebelum dan sesudah pada delapan orang yang sama.
Selisih positif berarti nilai sesudah lebih kecil daripada nilai sebelum.


\>sebelum=[72,70,68,75,71,69,74,73];

\>sesudah=[70,69,68,72,70,67,71,70];

\>selisih=sebelum-sesudah; nPasangan=cols(selisih);

\>mean(selisih), dev(selisih)


    1.875
    1.12599162646

H0: rata-rata selisih sama dengan nol; H1: rata-rata selisih tidak sama dengan nol.
Fungsi ttest() mengembalikan nilai-p. Jika p&lt;0,05, tolak H0.


\>ttest(mean(selisih),dev(selisih),nPasangan,0)


    0.00109157056253

Selisih rata-rata positif; jika hasil uji signifikan, data mendukung adanya perubahan
rata-rata antara pengukuran sebelum dan sesudah. Uji ini tepat untuk data yang berpasangan.


Pemeriksaan residu regresi
Residu adalah selisih antara nilai observasi dan nilai prediksi model.


\>xRes=[1,2,3,4,5,6]; yRes=[3,5,4,7,8,9];

\>pRes=polyfit(xRes,yRes,1);

\>predRes=evalpoly(xRes,pRes); residu=yRes-predRes;

\>mean(residu), dev(residu)


    0
    0.748331477355

\>plot2d(xRes,residu,\>points,style="o",xl="x",yl="Residu"):


Residu yang tersebar acak di sekitar nol mendukung kecocokan bentuk linier.
Pola melengkung atau sebaran yang makin lebar dapat mengindikasikan asumsi model yang tidak sesuai.
* Materi Tambahan: Proporsi, Bootstrap, dan Dua Kelompok
Interval kepercayaan untuk proporsi
Misalkan 64 dari 100 responden memilih suatu jawaban. Penduga proporsi adalah x/n.
Rumus pendekatan interval 95% adalah p-hat +/- 1,96 akar(p-hat(1-p-hat)/n).


\>xBerhasil=64; nProporsi=100; pHat=xBerhasil/nProporsi;

\>marginProporsi=1.96\*sqrt(pHat\*(1-pHat)/nProporsi);

\>pHat-marginProporsi, pHat+marginProporsi


    0.54592
    0.73408

Hasilnya sekitar 0,546 sampai 0,734. Ini pendekatan normal, sesuai bila jumlah
keberhasilan dan kegagalan cukup besar; untuk sampel kecil gunakan metode eksak.


Bootstrap untuk interval kepercayaan median
Bootstrap membentuk sampel ulang dengan pengembalian dari data yang tersedia.
Batas persentil dari median sampel bootstrap memberi interval kepercayaan pendekatan.


\>xBoot=[8,10,9,12,11,10,7,13,9,10];

\>nBoot=cols(xBoot); jumlahBoot=1000; medianBoot=[];

\>for kBoot=1 to jumlahBoot; ...  
\>     indeksBoot=intrandom(1,nBoot,nBoot); ...  
\>     medianBoot=medianBoot|median(xBoot[indeksBoot]); ...  
\>   end;

\>median(xBoot), median(medianBoot,p=[0.025,0.975])


    10
    [8.5,  11]

Batas interval akan sedikit berubah setiap kali simulasi diulang. Tambahkan jumlah
replikasi untuk memperoleh hasil yang lebih stabil; bootstrap tidak menggantikan rancangan sampel yang baik.


Perbandingan dua kelompok independen
Bandingkan skor dua kelompok siswa yang berbeda. Asumsikan pengamatan independen dan
distribusi tiap kelompok cukup mendekati normal untuk uji-t.


\>kontrol=[70,72,68,75,71,69,74,73];

\>perlakuan=[74,76,71,79,77,73,78,75];

\>mean(kontrol), mean(perlakuan), dev(kontrol), dev(perlakuan)


    71.5
    75.375
    2.44948974278
    2.66926956301

\>pDuaKelompok=tcomparedata(kontrol,perlakuan); pDuaKelompok


    0.00402175419081

H0: rata-rata kedua kelompok sama. Jika nilai-p &lt; 0,05, terdapat bukti perbedaan
rata-rata. Perbedaan yang teramati tidak otomatis membuktikan bahwa perlakuan menjadi penyebabnya.
* Latihan Grafik Tambahan
1. Diagram batang dan lingkaran: preferensi transportasi 30 mahasiswa.
Tentukan kategori terbanyak dan jelaskan perbandingan proporsinya.


\>kategoriTransportasi=["Jalan kaki","Sepeda","Bus","Motor"];

\>jumlahTransportasi=[6,4,8,12]; warnaTransportasi=[green,blue,red,yellow];

\>columnsplot(jumlahTransportasi,lab=kategoriTransportasi,color=warnaTransportasi):

\>piechart(jumlahTransportasi,color=warnaTransportasi,lab=kategoriTransportasi):


Diagram batang memudahkan membandingkan jumlah, sedangkan diagram lingkaran menunjukkan bagian
setiap kategori dari keseluruhan. Periksa bahwa jumlah frekuensi adalah 30.


\>sum(jumlahTransportasi)


    30

2. Histogram dan diagram kotak: bandingkan nilai dua kelas.


\>nilaiA=[65,70,72,74,75,78,80,82,85,90];

\>nilaiB=[58,62,68,70,71,72,74,76,78,80];

\>plot2d(nilaiA,distribution=8,style="/"):

\>nilaiKelas=[nilaiA;nilaiB]; boxplot(nilaiKelas,["Kelas A","Kelas B"]):


Histogram memperlihatkan bentuk distribusi nilai kelas A; diagram kotak membandingkan median,
rentang antarkuartil, dan kemungkinan pencilan kedua kelas.


3. Grafik garis: perubahan rata-rata nilai selama enam semester.


\>semester=[1,2,3,4,5,6]; rataSemester=[68,70,69,74,77,80];

\>plot2d(semester,rataSemester,style="-",xl="Semester",yl="Rata-rata nilai"):

\>plot2d(semester,rataSemester,\>points,style="o",\>add):


Titik menunjukkan nilai pada setiap semester; garis membantu melihat kecenderungan perubahan.


4. Diagram pencar dan garis regresi: hubungan jam belajar dengan nilai ujian.


\>jamBelajar=[1,2,2,3,4,4,5,6]; nilaiUjian=[55,60,63,65,72,75,78,88];

\>regGrafik=polyfit(jamBelajar,nilaiUjian,1);

\>plot2d(jamBelajar,nilaiUjian,\>points,style="o",xl="Jam belajar",yl="Nilai ujian"):

\>plot2d("evalpoly(x,regGrafik)",\>add,color=red,style="--"):

\>correl(jamBelajar,nilaiUjian)


    0.986683702238

Garis yang menanjak dan korelasi positif menunjukkan asosiasi positif pada data contoh,
tetapi tidak dengan sendirinya membuktikan bahwa jam belajar menyebabkan nilai meningkat.
* Referensi


[1] Walpole, Myers, Myers, dan Ye, Probability and Statistics for Engineers and Scientists.
[2] Montgomery dan Runger, Applied Statistics and Probability for Engineers.
[3] Lind, Marchal, dan Wathen, Statistical Techniques in Business and Economics.
[4] Berkas excel-data.csv terlampir digunakan sebagai contoh data Excel/CSV.


