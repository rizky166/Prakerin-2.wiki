Oke teman - teman, terimakasih telah datang di GITHUB saya. Hari ini saya akan memberikan informasi tentang Permission Linux. Ikuti terus selengkapnya di GITHUB saya.

Ada beberapa Permission di dalam Linux, diantaranya :

1. CHMOD
2. CHGRP
3. CHOWN

Ada beberapa kelas juga di dalam Permission, diantaranya :

1. Owner : User yang memiliki suatu file atau direktori.
2. Group : Seperti hal group pada umumnya, yaitu untuk beberapa adanya user di dalamnya.
3. Other : User baru

Sebelum kita mengimplementasikan, ada perlunya untuk memahami hal dibawah ini : 


* --x ( execute ), dalam hal ini user lain hanya bisa melakukan eksekusi atau menjalankan suatu file.
* -w- ( write ), dalam hal ini user lain hanya bisa membuat dan mengubah file maupun isi file di dalam suatu folder.
* r-- ( read ), dalam hal ini user lain hanya bisa membaca suatu file.

Ada 2 metode dalam mengimplementasikan permission ini, diantaranya : 

1. Metode Numberin ( angka ), metode ini bisa digunakan apabila kalian ingin mengubah owner, group, dan other secara bersamaan.
   contoh : kalian gunakan chmod 755, maka bisa d artikan owner itu 7, group itu 5 dan other itu 5. 
            7 ( rwx ), 5 ( r-x ).
2. Metode symbol ( huruf ), metode ini digunakan apabila kalian hanya menginginkan mengubah salah satunya saja.
   contoh : kalian gunakan chmod o+w, maka bisa diartikan "o" adalah other dan "w" adalah write, maka kalian menambahkan "w" di dalam other saja.

Baik kita langsung saja untuk uji coba dengan menggunakan debian/linux.

1. Kalian buat user baru, dengan perintah "adduser (user)".

2. Buatlah folder baru, dengan perintah "mkdir (nama folder)".

3. Ketikkan "ls -lah".
   Kalian lihat, di dalam other itu terdapat ( r-x ) yang artinya, user lain tidak akan bisa membuat file di dalam folder itu, karena belum ada 
   permission.

4. Kalian masuk ke dalam folder, dengan perintah "cd (nama folder)".

5. Buatlah file di dalam folder training, dengan perintah "touch namafile.txt".

6. Ketikkan "ls -lah".
   Bisa dilihat disini, bahwa other itu hanya ada r-- yang artinya user lain hanya dapat membaca saja.

7. Masuk ke dalam user yang kalian bikin, dengan perintah "su (user)".

8. Buatlah file lagi di dalam folder training, dengan perintah "touch namafile.txt". 
   Nahhh, disini user baru tidak bisa membuat file di dalam folder training. Karena belum diberikan akses oleh owner yang membuat pertama kali folder itu.

9. Kalian keluar dari folder training, dengan perintah "cd training" dan kalian chmod folder prakerin di user baru ini, dengan perintah "chmod 753 training". 
Dan hasilnya tidak bisa, karena user baru ini bukanlah owner dari folder training itu sendiri.

10. Kalian masuk lagi ke user kalian sendiri, dengan perintah "su (user)".

11. Kalian chmod, dengan perintah "chmod 757 training".

12. Kalian bisa lihat sendiri perbedaannya.

Sebelum, Disini bisa dilihat bahwa di dalam other training itu r-x, yang artinya user lain tidak
bisa membuat file baru di dalam folder training ini.

Setelah, disini bisa dilihat bahwa di dalam other training itu rwx, yang artinya kita sudah memberikan
akses kepada user lain untuk bisa membuat file baru di dalam folder training.



13. Kalian bisa buktikan dengan masuk ke dalam user lain.

14. Masuk ke dalam folder training, dengan perintah "cd training".

15. Buatlah file, dengan perintah "touch namafile.txt", Sudah bisa membuat fie bukan.

16. Kalian coba masuk ke dalam file prakerin dengan user lain dan ketikkan apa saja, dengan perintah "nano prakerin.txt".
    Disini terdapat error, karena user lain  belum diberikan akses untuk bisa membuat isi dalam file tersebut.

17. Kalian ketikkan "ls -lah", Disini bisa dilihat, bahwa other di dalam file prakerin ini hanya r--, yang artinya hanya dapat membaca, tidak bisa 
    untuk membuat ataupun mengeksekusi.

18. Agar bisa diakses oleh user lain, kalian perlu untuk menambahkan other di file prakerin. Kalian masuk ke dalam user sendiri dan chmod, dengan 
    perintah "chmod o+w prakerin.txt".

19. Ketikkan "ls -lah", disini bisa dilihat bahwa other di dalam file prakerin ini menjadi rw-, yang artinya bisa user lain dapat membaca dan membuat isi 
    file.

20. Buktikkan dengan masuk ke dalam file prakerin, dengan perintah "nano prakerin.txt", bisa di save bukan. 

21. Kalian bisa ketikkan perintah "cat prakerin.txt" untuk bisa melihat isi file.



 