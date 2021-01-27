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

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-3W0tNQQeM7Y/YBGpH7Tr5WI/AAAAAAAABE4/XsfyizMVx-cdjFso4fP2cy_aS3nm9S_PgCLcBGAsYHQ/s0/20.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="409" data-original-width="1074" src="https://1.bp.blogspot.com/-3W0tNQQeM7Y/YBGpH7Tr5WI/AAAAAAAABE4/XsfyizMVx-cdjFso4fP2cy_aS3nm9S_PgCLcBGAsYHQ/s0/20.png"/></a></div>

* --x ( execute ), dalam hal ini user lain hanya bisa melakukan eksekusi atau menjalankan suatu file.
* -w- ( write ), dalam hal ini user lain hanya bisa membuat dan mengubah file maupun isi file di dalam suatu folder.
* r-- ( read ), dalam hal ini user lain hanya bisa membaca suatu file.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-LyuGdEJBoLM/YBGpH4it2FI/AAAAAAAABE0/YQXP6F_z1jEcxIC0hmBUS2zbJW486c_iwCLcBGAsYHQ/s0/19.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="568" data-original-width="718" src="https://1.bp.blogspot.com/-LyuGdEJBoLM/YBGpH4it2FI/AAAAAAAABE0/YQXP6F_z1jEcxIC0hmBUS2zbJW486c_iwCLcBGAsYHQ/s0/19.png"/></a></div>

Ada 2 metode dalam mengimplementasikan permission ini, diantaranya : 

1. Metode Numberin ( angka ), metode ini bisa digunakan apabila kalian ingin mengubah owner, group, dan other secara bersamaan.
   contoh : kalian gunakan chmod 755, maka bisa d artikan owner itu 7, group itu 5 dan other itu 5. 
            7 ( rwx ), 5 ( r-x ).
2. Metode symbol ( huruf ), metode ini digunakan apabila kalian hanya menginginkan mengubah salah satunya saja.
   contoh : kalian gunakan chmod o+w, maka bisa diartikan "o" adalah other dan "w" adalah write, maka kalian menambahkan "w" di dalam other saja.

Baik kita langsung saja untuk uji coba CHMOD Permission dengan menggunakan debian/linux.

1. Kalian buat user baru, dengan perintah "adduser (user)".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-9P0J0qLn9T0/YBGqS7MAp1I/AAAAAAAABFQ/mvMP8zMFapAFR5kj2YuNKEzYEZKuWO35QCLcBGAsYHQ/s0/3.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="484" data-original-width="951" src="https://1.bp.blogspot.com/-9P0J0qLn9T0/YBGqS7MAp1I/AAAAAAAABFQ/mvMP8zMFapAFR5kj2YuNKEzYEZKuWO35QCLcBGAsYHQ/s0/3.png"/></a></div>

2. Buatlah folder baru, dengan perintah "mkdir (nama folder)".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-H127ZSSY50Q/YBGqSrfK0dI/AAAAAAAABFM/G-iKTvabmmIZhq-HsM6wTo4ti8qT_GKKwCLcBGAsYHQ/s0/1.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="52" data-original-width="661" src="https://1.bp.blogspot.com/-H127ZSSY50Q/YBGqSrfK0dI/AAAAAAAABFM/G-iKTvabmmIZhq-HsM6wTo4ti8qT_GKKwCLcBGAsYHQ/s0/1.png"/></a></div>

3. Ketikkan "ls -lah".
   Kalian lihat, di dalam other itu terdapat ( r-x ) yang artinya, user lain tidak akan bisa membuat file di dalam folder itu, karena belum ada 
   permission.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-dh6BqiaikpU/YBGqSlvglkI/AAAAAAAABFI/HHLrPxtstBcmJFGRxQ4vkD4t6VM1Hd37gCLcBGAsYHQ/s0/2.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="247" data-original-width="982" src="https://1.bp.blogspot.com/-dh6BqiaikpU/YBGqSlvglkI/AAAAAAAABFI/HHLrPxtstBcmJFGRxQ4vkD4t6VM1Hd37gCLcBGAsYHQ/s0/2.png"/></a></div>

4. Kalian masuk ke dalam folder, dengan perintah "cd (nama folder)".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-3EFbhhK-9sY/YBGrEJb3d0I/AAAAAAAABFg/MjF9mCECVAA3-nnmhhJXWIprYUNDQHnJACLcBGAsYHQ/s0/4.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="56" data-original-width="722" src="https://1.bp.blogspot.com/-3EFbhhK-9sY/YBGrEJb3d0I/AAAAAAAABFg/MjF9mCECVAA3-nnmhhJXWIprYUNDQHnJACLcBGAsYHQ/s0/4.png"/></a></div>

5. Buatlah file di dalam folder training, dengan perintah "touch namafile.txt".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-YEcO7cin2eU/YBGrEakrBzI/AAAAAAAABFk/Q0THwoSpjXw7YBG2n9uF7TBVlUT2FehTACLcBGAsYHQ/s0/5.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="57" data-original-width="812" src="https://1.bp.blogspot.com/-YEcO7cin2eU/YBGrEakrBzI/AAAAAAAABFk/Q0THwoSpjXw7YBG2n9uF7TBVlUT2FehTACLcBGAsYHQ/s0/5.png"/></a></div>

6. Ketikkan "ls -lah".
   Bisa dilihat disini, bahwa other itu hanya ada r-- yang artinya user lain hanya dapat membaca saja.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-7EKaOAjHl18/YBGrE37tzeI/AAAAAAAABFs/ZXOJZPq4Ad8o6NWGpVSgq8BCUC8tMq8lACLcBGAsYHQ/s0/6.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="167" data-original-width="913" src="https://1.bp.blogspot.com/-7EKaOAjHl18/YBGrE37tzeI/AAAAAAAABFs/ZXOJZPq4Ad8o6NWGpVSgq8BCUC8tMq8lACLcBGAsYHQ/s0/6.png"/></a></div>

7. Masuk ke dalam user yang kalian bikin, dengan perintah "su (user)".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-MWp6oXRH3_I/YBGrFcXrlWI/AAAAAAAABF4/yO7-oV9kq2Q2AzM9srLKvUvH19ULvS1XACLcBGAsYHQ/s0/7.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="86" data-original-width="564" src="https://1.bp.blogspot.com/-MWp6oXRH3_I/YBGrFcXrlWI/AAAAAAAABF4/yO7-oV9kq2Q2AzM9srLKvUvH19ULvS1XACLcBGAsYHQ/s0/7.png"/></a></div>

8. Buatlah file lagi di dalam folder training, dengan perintah "touch namafile.txt". 
   Nahhh, disini user baru tidak bisa membuat file di dalam folder training. Karena belum diberikan akses oleh owner yang membuat pertama kali folder itu.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-IKSKT5KG7x8/YBGrFamrCAI/AAAAAAAABF8/YHVRlvh79NM3EYlMXJmv8UJDo1YqgLAkQCLcBGAsYHQ/s0/8.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="78" data-original-width="901" src="https://1.bp.blogspot.com/-IKSKT5KG7x8/YBGrFamrCAI/AAAAAAAABF8/YHVRlvh79NM3EYlMXJmv8UJDo1YqgLAkQCLcBGAsYHQ/s0/8.png"/></a></div>

9. Kalian keluar dari folder training, dengan perintah "cd training" dan kalian chmod folder prakerin di user baru ini, dengan perintah "chmod 753 training". 
Dan hasilnya tidak bisa, karena user baru ini bukanlah owner dari folder training itu sendiri.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-PAM5Upffc7M/YBGrFvfOB_I/AAAAAAAABGA/qhz14LjchMQYTo5KUTT3pLM65yoMN_a8ACLcBGAsYHQ/s0/9.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="106" data-original-width="957" src="https://1.bp.blogspot.com/-PAM5Upffc7M/YBGrFvfOB_I/AAAAAAAABGA/qhz14LjchMQYTo5KUTT3pLM65yoMN_a8ACLcBGAsYHQ/s0/9.png"/></a></div>

10. Kalian masuk lagi ke user kalian sendiri, dengan perintah "su (user)".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-r3Z_c1lnWrA/YBGrESH0ToI/AAAAAAAABFo/MF6ZtGYrkeMBt-x0mwjy9QCs7S2CQnhVACLcBGAsYHQ/s0/10.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="80" data-original-width="642" src="https://1.bp.blogspot.com/-r3Z_c1lnWrA/YBGrESH0ToI/AAAAAAAABFo/MF6ZtGYrkeMBt-x0mwjy9QCs7S2CQnhVACLcBGAsYHQ/s0/10.png"/></a></div>

11. Kalian chmod, dengan perintah "chmod 757 training".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-w4MD7V9U6Ls/YBGt_a15NnI/AAAAAAAABH4/oOVvMWK1qcgUyLcQGypcZQjtqileqDTXACLcBGAsYHQ/s0/12.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="56" data-original-width="651" src="https://1.bp.blogspot.com/-w4MD7V9U6Ls/YBGt_a15NnI/AAAAAAAABH4/oOVvMWK1qcgUyLcQGypcZQjtqileqDTXACLcBGAsYHQ/s0/12.png"/></a></div>

12. Kalian bisa lihat sendiri perbedaannya.

Sebelum, Disini bisa dilihat bahwa di dalam other training itu r-x, yang artinya user lain tidak
bisa membuat file baru di dalam folder training ini.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-UiTcZez5hdE/YBGrx-kKrhI/AAAAAAAABGY/Vhk5CRIxieIixKKwbU_B8yuM5OwTPaI2QCLcBGAsYHQ/s0/11.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="249" data-original-width="963" src="https://1.bp.blogspot.com/-UiTcZez5hdE/YBGrx-kKrhI/AAAAAAAABGY/Vhk5CRIxieIixKKwbU_B8yuM5OwTPaI2QCLcBGAsYHQ/s0/11.png"/></a></div>

Setelah, disini bisa dilihat bahwa di dalam other training itu rwx, yang artinya kita sudah memberikan
akses kepada user lain untuk bisa membuat file baru di dalam folder training.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-SpLE15Y7x6A/YBGrzAdfDHI/AAAAAAAABGc/rOTTvX448kExA5zHmDB4_ZQED_Tmgo0bwCLcBGAsYHQ/s0/13.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="251" data-original-width="907" src="https://1.bp.blogspot.com/-SpLE15Y7x6A/YBGrzAdfDHI/AAAAAAAABGc/rOTTvX448kExA5zHmDB4_ZQED_Tmgo0bwCLcBGAsYHQ/s0/13.png"/></a></div>

13. Kalian bisa buktikan dengan masuk ke dalam user lain.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-vclXvyTIjqU/YBGsm2IQPbI/AAAAAAAABGw/jrzmDfzBkigOkLUkDwuOfLApNJ5CYWEVgCLcBGAsYHQ/s0/14.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="78" data-original-width="512" src="https://1.bp.blogspot.com/-vclXvyTIjqU/YBGsm2IQPbI/AAAAAAAABGw/jrzmDfzBkigOkLUkDwuOfLApNJ5CYWEVgCLcBGAsYHQ/s0/14.png"/></a></div>

14. Masuk ke dalam folder training, dengan perintah "cd training".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-DUkJNHvCSL4/YBGsm9S7RFI/AAAAAAAABG0/xJ5-p9PPIdIf0KIMprTEVXZSe0u-5OO7wCLcBGAsYHQ/s0/15.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="57" data-original-width="707" src="https://1.bp.blogspot.com/-DUkJNHvCSL4/YBGsm9S7RFI/AAAAAAAABG0/xJ5-p9PPIdIf0KIMprTEVXZSe0u-5OO7wCLcBGAsYHQ/s0/15.png"/></a></div>

15. Buatlah file, dengan perintah "touch namafile.txt", Sudah bisa membuat fie bukan.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-vIwCcPfbTh8/YBGsmx-V2jI/AAAAAAAABGs/jWpdkZ2HwHYFzmv2018lz64vqaYH8WYigCLcBGAsYHQ/s0/16.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="52" data-original-width="802" src="https://1.bp.blogspot.com/-vIwCcPfbTh8/YBGsmx-V2jI/AAAAAAAABGs/jWpdkZ2HwHYFzmv2018lz64vqaYH8WYigCLcBGAsYHQ/s0/16.png"/></a></div>

16. Kalian coba masuk ke dalam file prakerin dengan user lain dan ketikkan apa saja, dengan perintah "nano prakerin.txt".
    Disini terdapat error, karena user lain  belum diberikan akses untuk bisa membuat isi dalam file tersebut.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-vO_Mel1k_0U/YBGsphUq0-I/AAAAAAAABG4/X2e6g6MbeWofn4PaPM7gg7zhvz_z292vwCLcBGAsYHQ/s0/18.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="728" data-original-width="1083" src="https://1.bp.blogspot.com/-vO_Mel1k_0U/YBGsphUq0-I/AAAAAAAABG4/X2e6g6MbeWofn4PaPM7gg7zhvz_z292vwCLcBGAsYHQ/s0/18.png"/></a></div>

17. Kalian ketikkan "ls -lah", Disini bisa dilihat, bahwa other di dalam file prakerin ini hanya r--, yang artinya hanya dapat membaca, tidak bisa 
    untuk membuat ataupun mengeksekusi.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-yx-k91890S8/YBGsptYMT5I/AAAAAAAABG8/eC8A9HesrRAAABWNeOLD7p3VAvMx1N9xgCLcBGAsYHQ/s0/19.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="189" data-original-width="913" src="https://1.bp.blogspot.com/-yx-k91890S8/YBGsptYMT5I/AAAAAAAABG8/eC8A9HesrRAAABWNeOLD7p3VAvMx1N9xgCLcBGAsYHQ/s0/19.png"/></a></div>

18. Agar bisa diakses oleh user lain, kalian perlu untuk menambahkan other di file prakerin. Kalian masuk ke dalam user sendiri dan chmod, dengan 
    perintah "chmod o+w prakerin.txt".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-EgyMEGIL12s/YBGsp6u9JXI/AAAAAAAABHA/2fgaQ8nkJUAzrCBX5UVJ8DZyXmH7BD7kQCLcBGAsYHQ/s0/20.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="56" data-original-width="829" src="https://1.bp.blogspot.com/-EgyMEGIL12s/YBGsp6u9JXI/AAAAAAAABHA/2fgaQ8nkJUAzrCBX5UVJ8DZyXmH7BD7kQCLcBGAsYHQ/s0/20.png"/></a></div>

19. Ketikkan "ls -lah", disini bisa dilihat bahwa other di dalam file prakerin ini menjadi rw-, yang artinya bisa user lain dapat membaca dan membuat isi 
    file.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-xG6I0jMYSw0/YBGsp7YL6tI/AAAAAAAABHE/wa4wmHLNnkQmsyoYjkjH7Ri6P_p5uVh4gCLcBGAsYHQ/s0/21.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="187" data-original-width="921" src="https://1.bp.blogspot.com/-xG6I0jMYSw0/YBGsp7YL6tI/AAAAAAAABHE/wa4wmHLNnkQmsyoYjkjH7Ri6P_p5uVh4gCLcBGAsYHQ/s0/21.png"/></a></div>

20. Buktikkan dengan masuk ke dalam file prakerin, dengan perintah "nano prakerin.txt", bisa di save bukan. 

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-mBYnzCTOR8g/YBGsqBxwadI/AAAAAAAABHI/GYxqjibN9_8pVwbgfwh1b2hWO-hglMTHQCLcBGAsYHQ/s0/22.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="728" data-original-width="1005" src="https://1.bp.blogspot.com/-mBYnzCTOR8g/YBGsqBxwadI/AAAAAAAABHI/GYxqjibN9_8pVwbgfwh1b2hWO-hglMTHQCLcBGAsYHQ/s0/22.png"/></a></div>

21. Kalian bisa ketikkan perintah "cat prakerin.txt" untuk bisa melihat isi file.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-KI2TViRuE2U/YBGsqNh_ufI/AAAAAAAABHM/LM7nsR8CdKIPGIgHcDv-KK03on_JZN96wCLcBGAsYHQ/s0/23.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="57" data-original-width="821" src="https://1.bp.blogspot.com/-KI2TViRuE2U/YBGsqNh_ufI/AAAAAAAABHM/LM7nsR8CdKIPGIgHcDv-KK03on_JZN96wCLcBGAsYHQ/s0/23.png"/></a></div>

* 
* 
* 

Baik sebelumnya, kita sudah mempraktikkan bagaimana chmod itu diimplementasikan. Sekarang kita lanjutkan memperaktikkan CHGRP Permission itu sendiri.

1. Buatlah 2 user untuk uji coba, dengan perintah "adduser (user)".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-k1xO20hWTBg/YBGxJu_Mc7I/AAAAAAAABIU/kZyxAfRlWSMjw7V0UMWa2cEJormR6zOJwCPcBGAYYCw/s0/2.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="483" data-original-width="820" src="https://1.bp.blogspot.com/-k1xO20hWTBg/YBGxJu_Mc7I/AAAAAAAABIU/kZyxAfRlWSMjw7V0UMWa2cEJormR6zOJwCPcBGAYYCw/s0/2.png"/></a></div>

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-pnmKScvJH1Q/YBGxGkRFT3I/AAAAAAAABIM/45ThEHIOYp0bUjiaZC7tkmKRyjd2XbvrgCPcBGAYYCw/s0/3.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="484" data-original-width="951" src="https://1.bp.blogspot.com/-pnmKScvJH1Q/YBGxGkRFT3I/AAAAAAAABIM/45ThEHIOYp0bUjiaZC7tkmKRyjd2XbvrgCPcBGAYYCw/s0/3.png"/></a></div>

2. Masuk ke dalam user root dan buatlah group di dalamnya, dengan perintah "addgroup pelatihan".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-565mcnjLhdU/YBGxJjdvDOI/AAAAAAAABIQ/DhBtBoJ0NUQwDdkZu3dLWrMGptKNML46wCPcBGAYYCw/s0/1.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="107" data-original-width="713" src="https://1.bp.blogspot.com/-565mcnjLhdU/YBGxJjdvDOI/AAAAAAAABIQ/DhBtBoJ0NUQwDdkZu3dLWrMGptKNML46wCPcBGAYYCw/s0/1.png"/></a></div>

3. Buatlah folder juga di dalam user root, dengan perintah "mkdir pkl"(nama folder bebas).

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-uJrck7xS8nA/YBGyO21bqnI/AAAAAAAABIo/DVv6CoBcKiYoQB5zRCiE8E_svhXx_S-NQCLcBGAsYHQ/s0/3.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="53" data-original-width="581" src="https://1.bp.blogspot.com/-uJrck7xS8nA/YBGyO21bqnI/AAAAAAAABIo/DVv6CoBcKiYoQB5zRCiE8E_svhXx_S-NQCLcBGAsYHQ/s0/3.png"/></a></div>

4. Masukkan 2 user yang sudah kalian bikin ke dalam satu group, dengan perintah "usermod -a -G user".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-wIWdsXwTFrk/YBGyO6v1E1I/AAAAAAAABIs/GxiRZ7GSA-8DRQDeErzlxx8SqZiRE0OIwCLcBGAsYHQ/s0/4.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="106" data-original-width="963" src="https://1.bp.blogspot.com/-wIWdsXwTFrk/YBGyO6v1E1I/AAAAAAAABIs/GxiRZ7GSA-8DRQDeErzlxx8SqZiRE0OIwCLcBGAsYHQ/s0/4.png"/></a></div>

5. Kalian bisa melihat apakah user itu sudah masuk ke dalam group apa belum, dengan perintah "id -G -n user".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-3T8nzMBzBdA/YBGyO0zlmGI/AAAAAAAABIw/Es8aJRU1ebcKzQbwhpFDkUhR7ffrew5vgCLcBGAsYHQ/s0/5.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="163" data-original-width="762" src="https://1.bp.blogspot.com/-3T8nzMBzBdA/YBGyO0zlmGI/AAAAAAAABIw/Es8aJRU1ebcKzQbwhpFDkUhR7ffrew5vgCLcBGAsYHQ/s0/5.png"/></a></div>

6. Ketikkan "ls -lah", disini groupnya masih dalam kategori root.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-14FBYwpY5jY/YBGyPZS71RI/AAAAAAAABI4/mF7WmuNzoxIxrl4_RtVQkazayzbJg-d4wCLcBGAsYHQ/s0/6.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="291" data-original-width="893" src="https://1.bp.blogspot.com/-14FBYwpY5jY/YBGyPZS71RI/AAAAAAAABI4/mF7WmuNzoxIxrl4_RtVQkazayzbJg-d4wCLcBGAsYHQ/s0/6.png"/></a></div>

7. Kalian chgrp, dengan perintah "chgrp pelatihan /home/rizkytri/pkl". /home/rizkytri ini adalah direktori yang menghubungkan dengan folder pkl.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-XSbOyC2OLik/YBGyPbZLDTI/AAAAAAAABI0/233KycUXCbcYt-zUW4jO-Pbs-hX-N-01wCLcBGAsYHQ/s0/7.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="53" data-original-width="918" src="https://1.bp.blogspot.com/-XSbOyC2OLik/YBGyPbZLDTI/AAAAAAAABI0/233KycUXCbcYt-zUW4jO-Pbs-hX-N-01wCLcBGAsYHQ/s0/7.png"/></a></div>

8. Ketikkan "ls -lah", disini group sudah berubah menjadi pelatihan.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-bx2975Dt0hE/YBGyPVWK6wI/AAAAAAAABI8/n9rtu_0dF6wU0S61qvYeAnRp70_cdPhTACLcBGAsYHQ/s0/8.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="298" data-original-width="889" src="https://1.bp.blogspot.com/-bx2975Dt0hE/YBGyPVWK6wI/AAAAAAAABI8/n9rtu_0dF6wU0S61qvYeAnRp70_cdPhTACLcBGAsYHQ/s0/8.png"/></a></div>

9. Masuk ke dalam user lain dan buatlah file di dalam folder pkl, dengan perintah "touch gamer.txt".
   Disini terdapat error, karena user lain belum diberikan akses untuk membuat file di dalam folder pkl tersebut.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-KLauLflrl_4/YBG25y7HZqI/AAAAAAAABJg/m9I2N2zLRvgv3kTCWej6zHkGQU-Rwl1AwCLcBGAsYHQ/s0/10.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="58" data-original-width="810" src="https://1.bp.blogspot.com/-KLauLflrl_4/YBG25y7HZqI/AAAAAAAABJg/m9I2N2zLRvgv3kTCWej6zHkGQU-Rwl1AwCLcBGAsYHQ/s0/10.png"/></a></div>

10. Ketikkan "ls -lah", disini bisa dilihat bahwa group nya masih r-x, yang artinya hanya bisa melihat dan mengeksekusi.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-t03vTcT0Ocg/YBG25zbP-PI/AAAAAAAABJk/8Vbgx3mLLGo9rXAHc3FM4z1cJUoRZ0ZsACLcBGAsYHQ/s0/11.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="380" data-original-width="918" src="https://1.bp.blogspot.com/-t03vTcT0Ocg/YBG25zbP-PI/AAAAAAAABJk/8Vbgx3mLLGo9rXAHc3FM4z1cJUoRZ0ZsACLcBGAsYHQ/s0/11.png"/></a></div>

11. Masuk lagi ke dalam user root, dengan perintah "su" dan chmod folder dengan perintah "chmod g+w pkl".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-KmKE3tShads/YBG25z2OuTI/AAAAAAAABJc/-nYPYTaQTRYvQkArEz-leyWtQEtBxTH4wCLcBGAsYHQ/s0/12.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="53" data-original-width="621" src="https://1.bp.blogspot.com/-KmKE3tShads/YBG25z2OuTI/AAAAAAAABJc/-nYPYTaQTRYvQkArEz-leyWtQEtBxTH4wCLcBGAsYHQ/s0/12.png"/></a></div>

12. Ketikkan "ls -lah", disini bisa dilihat bahwa group nya berubah menjadi rwx, yang artinya bisa melihat, membuat, mengeksekusi.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-DLEXBMgZRFc/YBG26NM5bUI/AAAAAAAABJo/yCjek4nDUFMI1ayTEDE2OFJcTQfk7jZdwCLcBGAsYHQ/s0/13.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="324" data-original-width="1002" src="https://1.bp.blogspot.com/-DLEXBMgZRFc/YBG26NM5bUI/AAAAAAAABJo/yCjek4nDUFMI1ayTEDE2OFJcTQfk7jZdwCLcBGAsYHQ/s0/13.png"/></a></div>

13. Uji coba dengan masuk ke user lain, lalu buatlah file di dalam folder pkl, dengan perintah "touch vlog.txt".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-jqYuDrSSdo8/YBG26BHKuaI/AAAAAAAABJs/F-Ma0HGFqlIMdn-nRUPvG39v4EtT2MHUQCLcBGAsYHQ/s0/14.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="53" data-original-width="598" src="https://1.bp.blogspot.com/-jqYuDrSSdo8/YBG26BHKuaI/AAAAAAAABJs/F-Ma0HGFqlIMdn-nRUPvG39v4EtT2MHUQCLcBGAsYHQ/s0/14.png"/></a></div>

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-nF7-RxPrDUY/YBG26QbR2nI/AAAAAAAABJw/CQ4yhkK-LdEwbn1vzIbcI_jFGj_2UDDTACLcBGAsYHQ/s0/15.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="86" data-original-width="785" src="https://1.bp.blogspot.com/-nF7-RxPrDUY/YBG26QbR2nI/AAAAAAAABJw/CQ4yhkK-LdEwbn1vzIbcI_jFGj_2UDDTACLcBGAsYHQ/s0/15.png"/></a></div>

14. Kalian lakukan uji coba dengan menggunakan user lain yang belum tergabung dalam group dan buatlah file.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-CABhyzYx1f8/YBG5kesRaRI/AAAAAAAABKY/M9_CScozD7Y_QN9YHg3-N2u-cnEM94hkgCLcBGAsYHQ/s0/17.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="139" data-original-width="818" src="https://1.bp.blogspot.com/-CABhyzYx1f8/YBG5kesRaRI/AAAAAAAABKY/M9_CScozD7Y_QN9YHg3-N2u-cnEM94hkgCLcBGAsYHQ/s0/17.png"/></a></div>

* 
* 
* 

Baik sebelumnya, kita sudah mempraktikkan bagaimana CHFRP itu diimplementasikan. Sekarang kita lanjutkan memperaktikkan CHOWN Permission itu sendiri.

1. Masuk ke dalam user root, dengan perintah "su" dan ubah kepemilikan folder dari user root ke dalam user lain, dengan perintah "chown rizkytri pkl" 

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-NefrPEYjhD8/YBG69-N0s-I/AAAAAAAABKs/kmKtBiFUCacZmyysP3buPp5iBx0Z6ZkNQCLcBGAsYHQ/s0/18.1.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="108" data-original-width="769" src="https://1.bp.blogspot.com/-NefrPEYjhD8/YBG69-N0s-I/AAAAAAAABKs/kmKtBiFUCacZmyysP3buPp5iBx0Z6ZkNQCLcBGAsYHQ/s0/18.1.png"/></a></div>


2. Ketikkan "ls -lah".

Sebelum, disini user masi dalam kategori root.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-_Omjrej0mBA/YBG7DJ0xa5I/AAAAAAAABK4/tfny_PQqhmc4OL7UrXfNRJ05ZNq_XOHywCLcBGAsYHQ/s0/19.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="302" data-original-width="1011" src="https://1.bp.blogspot.com/-_Omjrej0mBA/YBG7DJ0xa5I/AAAAAAAABK4/tfny_PQqhmc4OL7UrXfNRJ05ZNq_XOHywCLcBGAsYHQ/s0/19.png"/></a></div>

Sesudah, disini dapat dilihat bahwa terjadi perubahan.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-AIrGKv5xpoM/YBG7C2pdKlI/AAAAAAAABK0/YomlyBQiTh0E5egBlXSJbv6MvvZpiKG2gCLcBGAsYHQ/s0/20.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="331" data-original-width="894" src="https://1.bp.blogspot.com/-AIrGKv5xpoM/YBG7C2pdKlI/AAAAAAAABK0/YomlyBQiTh0E5egBlXSJbv6MvvZpiKG2gCLcBGAsYHQ/s0/20.png"/></a></div>

3. Buktikkan, dengan kalian melakukan chmod pada folder pkl ini.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-aKLsNwfCKHg/YBHDrbdX1iI/AAAAAAAABLg/-OotbED6YI0cbOODBBQLXy6aNBHcuDABgCLcBGAsYHQ/s0/22.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="55" data-original-width="622" src="https://1.bp.blogspot.com/-aKLsNwfCKHg/YBHDrbdX1iI/AAAAAAAABLg/-OotbED6YI0cbOODBBQLXy6aNBHcuDABgCLcBGAsYHQ/s0/22.png"/></a></div>

Sebelum, disini bisa dilihat bahwa other itu belum terdapat 'w' hanya ada 'r-x'.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-AIrGKv5xpoM/YBG7C2pdKlI/AAAAAAAABK0/YomlyBQiTh0E5egBlXSJbv6MvvZpiKG2gCLcBGAsYHQ/s0/20.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="331" data-original-width="894" src="https://1.bp.blogspot.com/-AIrGKv5xpoM/YBG7C2pdKlI/AAAAAAAABK0/YomlyBQiTh0E5egBlXSJbv6MvvZpiKG2gCLcBGAsYHQ/s0/20.png"/></a></div>

Setelah, disini other berubah menjadi '-wx'.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-_rEYqV7B7ZM/YBHDjyCsw2I/AAAAAAAABLc/JAo4PqHSOkc6ZwQVhN7nxU_XlWZE-Z1swCLcBGAsYHQ/s0/23.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="328" data-original-width="930" src="https://1.bp.blogspot.com/-_rEYqV7B7ZM/YBHDjyCsw2I/AAAAAAAABLc/JAo4PqHSOkc6ZwQVhN7nxU_XlWZE-Z1swCLcBGAsYHQ/s0/23.png"/></a></div>

* 
* 
* 
* 
Nahhh Mudah bukan ...
Selamat Mencoba .....









