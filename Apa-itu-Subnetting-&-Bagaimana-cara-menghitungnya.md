Oke teman - teman, terimakasih telah datang di GITHUB saya. Hari ini saya akan memberikan informasi tentang seputar subnetting dan bagaimana cara menghitungnya. Ikuti terus selengkapnya di GITHUB saya. 

1. Apa itu SUBNETTING ? ...
   merupakan salah satu perhitungan yang dilakukan oleh seseorang yang menekuni dalam bidang IT. Subnetting tentunya sangat penting untuk membangun sebuah jaringan, contohnya jaringan yang ada di sekolah, perusahaan, tempat umum, dan lain-lain. Namun tidak hanya subnetting saja yang penting dalam pembangunan sebuah jaringan. Terdapat dua hal yang tentu sangat berperan penting dalam suatu network jaringan komputer yaitu subnetting dan subnet mask. Subnetting dirancang dengan menerima bit dari bagian host alamat IP dan menggunakan bit-bit ini untuk menetapkan sejumlah sub-jaringan yang lebih kecil di dalam jaringan asli. Teknik subnetting membuat skala jaringan lebih luas dan tidak dibatasi oleh kelas-kelas IP (IP Classes) A, B dan C yang sudah di atur.

2. Rumus dalam Menghitung SUBNETTING
   * Rumus menghitung Host seluruh yang dipakai => 2^(32-n) ( n => prefix subnet )
   * Rumus menghitung Host aktif                            => ( Host seluruh - 2 )
   * Rumus menghitung Subnetmask                            => ( 256 - host seluruh )

3. Contoh soal menghitung IP kelas C
   * 192.168.3.5/25 tentukan,

     Host seluruhnya  => 2^(32-25)
                      => 2^7 
                      => 128

     Network          => 192.168.3.0 ( IP network ini biasanya didalam oktet terakhirnya adalah 0 )

     Broadcast        => 192.168.3.127 ( Host seluruh - 1, kemudian diletakkan di oktet terakhir )

     Host minimal     => 192.168.3.1 ( diawali dengan angka 1, kemudian diletakkan di oktet terakhir )

     Host maximal     => 192.168.3.126 ( host seluruh - 2, kemudian diletakkan di oktet terakhir )

     Host aktif       => 126 ( host seluruh - 2 )

     Subnetmask       => 255.255.255.128 ( 256-128, kemudian diletakkan di oktet terakhir )

   * 192.168.5.2/26 tentukan, 
       
     Host seluruhnya  => 2^(32-26)
                        => 2^6
                        => 64

     Network          => 192.168.5.0 ( IP network ini biasanya didalam oktet terakhirnya adalah 0 )

     Broadcast        => 192.168.5.63 ( Host seluruh - 1, kemudian diletakkan di oktet terakhir )

     Host minimal     => 192.168.5.1 ( diawali dengan angka 1, kemudian diletakkan di oktet terakhir )

     Host maximal     => 192.168.5.62 ( host seluruh - 2, kemudian diletakkan di oktet terakhir )

     Host aktif       => 62 ( host seluruh - 2 )

     Subnetmask       => 255.255.255.192 ( 256-host seluruh, kemudian diletakkan di oktet terakhir )

   * 192.168.50.2/27 tentukan,

     Host seluruhnya  => 2^(32-27)
                        => 2^5
                        => 32

     Network          => 192.168.50.0 ( IP network ini biasanya didalam oktet terakhirnya adalah 0 )

     Broadcast        => 192.168.50.31 ( Host seluruh - 1, kemudian diletakkan di oktet terakhir )

     Host minimal     => 192.168.50.1 ( diawali dengan angka 1, kemudian diletakkan di oktet terakhir )

     Host maximal     => 192.168.50.30 ( host seluruh - 2, kemudian diletakkan di oktet terakhir )

     Host aktif       => 30 ( host seluruh - 2 )

     Subnetmask       => 255.255.255.224 ( 256-host seluruh, kemudian diletakkan di oktet terakhir )

   * 192.168.4.1/25 tentukan, 

     Host seluruhnya  => 2^(32-25)
                        => 2^7
                        => 128

     Network          => 192.168.4.0 ( IP network ini biasanya didalam oktet terakhirnya adalah 0 )

     Broadcast        => 192.168.4.127 ( Host seluruh - 1, kemudian diletakkan di oktet terakhir )

     Host minimal     => 192.168.4.1 ( diawali dengan angka 1, kemudian diletakkan di oktet terakhir )

     Host maximal     => 192.168.4.126 ( host seluruh - 2, kemudian diletakkan di oktet terakhir )

     Host aktif       => 126 ( host seluruh - 2 )

     Subnetmask       => 255.255.255.128 ( 256-host seluruh, kemudian diletakkan di oktet terakhir )

   * 192.168.6.2/30 tentukan,

     Host seluruhnya  => 2^(32-30)
                        => 2^2
                        => 4

     Network          => 192.168.6.0 ( IP network ini biasanya didalam oktet terakhirnya adalah 0 )

     Broadcast        => 192.168.6.3 ( Host seluruh - 1, kemudian diletakkan di oktet terakhir )

     Host minimal     => 192.168.6.1 ( diawali dengan angka 1, kemudian diletakkan di oktet terakhir )

     Host maximal     => 192.168.6.2 ( host seluruh - 2, kemudian diletakkan di oktet terakhir )

     Host aktif       => 2 ( host seluruh - 2 )

     Subnetmask       => 255.255.255.252 ( 256-host seluruh, kemudian diletakkan di oktet terakhir )

   * 192.168.10.1/26 tentukan,

     Host seluruhnya  => 2^(32-26)
                        => 2^6
                        => 64

     Network          => 192.168.10.0 ( IP network ini biasanya didalam oktet terakhirnya adalah 0 )

     Broadcast        => 192.168.10.63 ( Host seluruh - 1, kemudian diletakkan di oktet terakhir )

     Host minimal     => 192.168.10.1 ( diawali dengan angka 1, kemudian diletakkan di oktet terakhir )

     Host maximal     => 192.168.10.62 ( host seluruh - 2, kemudian diletakkan di oktet terakhir )

     Host aktif       => 62 ( host seluruh - 2 )

     Subnetmask       => 255.255.255.192 ( 256-host seluruh, kemudian diletakkan di oktet terakhir )

   * 192.168.20.1/28 tentukan,

     Host seluruhnya  => 2^(32-28)
                        => 2^4
                        => 16

     Network          => 192.168.20.0 ( IP network ini biasanya didalam oktet terakhirnya adalah 0 )

     Broadcast        => 192.168.20.15 ( Host seluruh - 1, kemudian diletakkan di oktet terakhir )

     Host minimal     => 192.168.20.1 ( diawali dengan angka 1, kemudian diletakkan di oktet terakhir )

     Host maximal     => 192.168.20.14 ( host seluruh - 2, kemudian diletakkan di oktet terakhir )

     Host aktif       => 14 ( host seluruh - 2 )

     Subnetmask       => 255.255.255.240 ( 256-host seluruh, kemudian diletakkan di oktet terakhir )

   * 192.168.10.1/29 tentukan,

     Host seluruhnya  => 2^(32-29)
                        => 2^3
                        => 8

     Network          => 192.168.10.0 ( IP network ini biasanya didalam oktet terakhirnya adalah 0 )

     Broadcast        => 192.168.10.7 ( Host seluruh - 1, kemudian diletakkan di oktet terakhir )

     Host minimal     => 192.168.10.1 ( diawali dengan angka 1, kemudian diletakkan di oktet terakhir )

     Host maximal     => 192.168.10.6 ( host seluruh - 2, kemudian diletakkan di oktet terakhir )

     Host aktif       => 6 ( host seluruh - 2 )

     Subnetmask       => 255.255.255.248 ( 256-host seluruh, kemudian diletakkan di oktet terakhir )


   * 192.168.4.1/25 tentukan,

     Host seluruhnya  => 2^(32-25)
                        => 2^7
                        => 128

     Network          => 192.168.4.0 ( IP network ini biasanya didalam oktet terakhirnya adalah 0 )

     Broadcast        => 192.168.4.127 ( Host seluruh - 1, kemudian diletakkan di oktet terakhir )

     Host minimal     => 192.168.4.1 ( diawali dengan angka 1, kemudian diletakkan di oktet terakhir )

     Host maximal     => 192.168.4.126 ( host seluruh - 2, kemudian diletakkan di oktet terakhir )

     Host aktif       => 126 ( host seluruh - 2 )

     Subnetmask       => 255.255.255.128 ( 256-host seluruh, kemudian diletakkan di oktet terakhir )

   * 192.168.15.1/29 tentukan, 

     Host seluruhnya  => 2^(32-29)
                        => 2^3
                        => 8

     Network          => 192.168.15.0 ( IP network ini biasanya didalam oktet terakhirnya adalah 0 )

     Broadcast        => 192.168.15.7 ( Host seluruh - 1, kemudian diletakkan di oktet terakhir )

     Host minimal     => 192.168.15.1 ( diawali dengan angka 1, kemudian diletakkan di oktet terakhir )

     Host maximal     => 192.168.15.6 ( host seluruh - 2, kemudian diletakkan di oktet terakhir )

     Host aktif       => 6 ( host seluruh - 2 )

     Subnetmask       => 255.255.255.248 ( 256-host seluruh, kemudian diletakkan di oktet terakhir )

4. Kesimpulan 
   Pada Subnetting ini kalian nantinya akan mempelajari yang namanya " perhitungan ". Kalian akan mengetahui mengetahui bagian - bagian dasar dalam subnetting, seperti : 

* Menentukan jumlah subnet yang dihasilkan oleh subnet mask.

* Menentukan alamat broadcast untuk tiap subnet.

* Menentukan subnet yang valid.

* Menentukan jumlah host per subnet.