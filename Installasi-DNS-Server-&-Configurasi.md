Oke teman - teman, terimakasih telah datang di GITHUB saya. Hari ini saya akan memberikan informasi tentang DNS Server pada sebuah Linux. Ikuti terus selengkapnya di GITHUB saya.


Apa itu DNS ? ...
    DNS adalah sebuah sistem yang menghubungkan uniform URL dengan IP address. Normalnya, untuk mengakses internet, anda perlu menuliskan alamat IP sebuah website. Tapi, dengan adanya DNS ini, kita bisa meringkas dengan menggantikan IP menjadi nama domain saja.

Apa fungsi DNS ? ...
* Meminta informasi IP sebuah website berdasarkan nama domain.
* Meminta informasi URL sebuah website berdasarkan IP Address yang dimasukkan.

ada beberapa hal yang perlu diperhatikan seblum melakukan configurasi, yaitu :

* Update repository terlebih dulu.
* Gunakan 2 adapter yaitu, Bridge dan internal network.

OKe mari kita ke Configurasinya :

1. Langkah awal, Install bind9 terlebih dulu, dengan perintah "apt-get install bind9".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-6phDEtPyMM0/YAxhCMNi5oI/AAAAAAAABCk/OrStatcTZawF86waiy7-SXMAXglGAKr9QCLcBGAsYHQ/s0/1.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="430" data-original-width="1107" src="https://1.bp.blogspot.com/-6phDEtPyMM0/YAxhCMNi5oI/AAAAAAAABCk/OrStatcTZawF86waiy7-SXMAXglGAKr9QCLcBGAsYHQ/s0/1.png"/></a></div>

2. Kalian install juga net-tools, dengan perintah "apt-get install net-tools".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-wWF5Y40TVTI/YAxhCYfNNxI/AAAAAAAABCo/Wcb-sBzkRVIr2OpAA3bxKKciBmf_tDREgCLcBGAsYHQ/s0/2.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="248" data-original-width="1109" src="https://1.bp.blogspot.com/-wWF5Y40TVTI/YAxhCYfNNxI/AAAAAAAABCo/Wcb-sBzkRVIr2OpAA3bxKKciBmf_tDREgCLcBGAsYHQ/s0/2.png"/></a></div>

   Disini kita menggunakan 2 adapter yaitu, bridge adapter dan internal network. 
Bridge adapter itu sudah otomatis akan mendapatkan IP DHCP dari laptop kalian, sedangkan
untuk internal network itu harus di configurasi secara manual. Karena, disini kita akan menggunakan 
IP dari internal network untuk client. 

3. Kalian tambahkan IP enp0s8 untuk internal network, dengan perintah "nano /etc/network/interfaces".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-Dnj2mSUAYR0/YAxhCRl4oUI/AAAAAAAABCs/Q2Kb9Mr-oGYiXl_o9c48HsZAtAc8IBBNQCLcBGAsYHQ/s0/4.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="439" data-original-width="1348" src="https://1.bp.blogspot.com/-Dnj2mSUAYR0/YAxhCRl4oUI/AAAAAAAABCs/Q2Kb9Mr-oGYiXl_o9c48HsZAtAc8IBBNQCLcBGAsYHQ/s0/4.png"/></a></div>

4. Kalian restart network terlebih dulu, dengan perintah "/etc/init.d/networking restart".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-r1aT7eYnfME/YAxhC1RfpqI/AAAAAAAABCw/lw6byqjoOcQMBargQgFQqtvD7dW50HJ1gCLcBGAsYHQ/s0/5.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="68" data-original-width="1096" src="https://1.bp.blogspot.com/-r1aT7eYnfME/YAxhC1RfpqI/AAAAAAAABCw/lw6byqjoOcQMBargQgFQqtvD7dW50HJ1gCLcBGAsYHQ/s0/5.png"/></a></div>

5. Kalian masuk ke dalam configurasi bind, dengan perintah "cd /etc/bind" lalu "ls".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-geK6D8bV8oA/YAxiUiv031I/AAAAAAAABDI/mjLpmsy5P2UlOKqdBapE_LyKQ5UP8WITACLcBGAsYHQ/s0/8.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="242" data-original-width="1309" src="https://1.bp.blogspot.com/-geK6D8bV8oA/YAxiUiv031I/AAAAAAAABDI/mjLpmsy5P2UlOKqdBapE_LyKQ5UP8WITACLcBGAsYHQ/s0/8.png"/></a></div>

6. Kalian copy dari db lokal ke db kalian, dengan perintah "cp db.local db.rizkytri.com".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-Glz-8GujGzE/YAxiUa72Q2I/AAAAAAAABDE/0dYc9-Si1tkWkBn9aEAMCrbVR79pBTO6gCLcBGAsYHQ/s0/9.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="61" data-original-width="979" src="https://1.bp.blogspot.com/-Glz-8GujGzE/YAxiUa72Q2I/AAAAAAAABDE/0dYc9-Si1tkWkBn9aEAMCrbVR79pBTO6gCLcBGAsYHQ/s0/9.png"/></a></div>

7. Kalian copy lagi dari db 127 ke dalam db 192, dengan perintahh "cp db.127 db.192".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-O6BoxWBe8RA/YAxidJDLPWI/AAAAAAAABDM/wDNMGMKOdV8134fpNcqRA9UoxOjAQ0WsACLcBGAsYHQ/s0/22.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="28" data-original-width="406" src="https://1.bp.blogspot.com/-O6BoxWBe8RA/YAxidJDLPWI/AAAAAAAABDM/wDNMGMKOdV8134fpNcqRA9UoxOjAQ0WsACLcBGAsYHQ/s0/22.png"/></a></div>

8. Kalian masuk ke dalam default-zones, dengan perintah " nano named.conf.default-zones".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-oDXRS5B6yxw/YAxi8cjZLlI/AAAAAAAABDk/dOTyXQeojUI9LWHAbxzEtu4o7FY5vkLbQCLcBGAsYHQ/s0/10.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="65" data-original-width="971" src="https://1.bp.blogspot.com/-oDXRS5B6yxw/YAxi8cjZLlI/AAAAAAAABDk/dOTyXQeojUI9LWHAbxzEtu4o7FY5vkLbQCLcBGAsYHQ/s0/10.png"/></a></div>

9. Kalian buat 2 zone baru yaitu, 1 untuk domain dan 1 untuk IP.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-nmCoGn3zAVk/YAxi8Blf9MI/AAAAAAAABDc/S-fr_b-herYf9ozvoDD6nL2VLRUNgKMIQCLcBGAsYHQ/s0/11.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="287" data-original-width="886" src="https://1.bp.blogspot.com/-nmCoGn3zAVk/YAxi8Blf9MI/AAAAAAAABDc/S-fr_b-herYf9ozvoDD6nL2VLRUNgKMIQCLcBGAsYHQ/s0/11.png"/></a></div>

10. Kalian ubah host beserta IP ( IP yang digunakan di dalam enp0s8 ), dengan perintah "nano /etc/hosts".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-90Dd7W84-Sc/YAxi8MCuPvI/AAAAAAAABDg/4PLp-yLmKHwlecvN58Ss_Lt6SyAPX_w8wCLcBGAsYHQ/s0/12.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="329" data-original-width="1365" src="https://1.bp.blogspot.com/-90Dd7W84-Sc/YAxi8MCuPvI/AAAAAAAABDg/4PLp-yLmKHwlecvN58Ss_Lt6SyAPX_w8wCLcBGAsYHQ/s0/12.png"/></a></div>

11. Kalian ubah menjadi nama domain kalian, dengan perintah "nano db.192".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-X4K3NxTzf38/YAxi8Vl1LiI/AAAAAAAABDo/rEK3PyWBRrgG7UtXvYXPdh5JNn8Jvt6BQCLcBGAsYHQ/s0/13.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="505" data-original-width="1365" src="https://1.bp.blogspot.com/-X4K3NxTzf38/YAxi8Vl1LiI/AAAAAAAABDo/rEK3PyWBRrgG7UtXvYXPdh5JNn8Jvt6BQCLcBGAsYHQ/s0/13.png"/></a></div>

12. Kalian ubah menjadi nama domain kalian, dengan perintah "nano db.rizkytri.com".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-4bvcg9YM7Nc/YAxi8q278KI/AAAAAAAABDs/31F-COAymVA_7CsCzu33KGj5-8VeSh83gCLcBGAsYHQ/s0/14.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="497" data-original-width="1351" src="https://1.bp.blogspot.com/-4bvcg9YM7Nc/YAxi8q278KI/AAAAAAAABDs/31F-COAymVA_7CsCzu33KGj5-8VeSh83gCLcBGAsYHQ/s0/14.png"/></a></div>

13. Tambah nama domain kalian, dengan perintah "nano /etc/resolv.conf".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-G55rdf0n5C4/YAxi8k0YdMI/AAAAAAAABDw/-Q2F09kKlqYkk7sXUSNklBKsDwKPDDzOwCLcBGAsYHQ/s0/15.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="182" data-original-width="1068" src="https://1.bp.blogspot.com/-G55rdf0n5C4/YAxi8k0YdMI/AAAAAAAABDw/-Q2F09kKlqYkk7sXUSNklBKsDwKPDDzOwCLcBGAsYHQ/s0/15.png"/></a></div>

14. Setelah itu kalian restart bind9 kalian, dengan perintah "/etc/init/d/bind9 restart".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-NTMwseBLyZU/YAxi8wnGnPI/AAAAAAAABD0/KeTubTybg5UInzadA7I_N5r8YyfEE8h7gCLcBGAsYHQ/s0/16.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="90" data-original-width="1001" src="https://1.bp.blogspot.com/-NTMwseBLyZU/YAxi8wnGnPI/AAAAAAAABD0/KeTubTybg5UInzadA7I_N5r8YyfEE8h7gCLcBGAsYHQ/s0/16.png"/></a></div>

15. Kemudian kalian lihat apakah DNS sudah aktif apa belum, dengan perintah "netstat -tulpen".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-EDo1xQpIqdM/YAxkFLcEM8I/AAAAAAAABEc/ANCBA5aY_OwsXROs1sR-rIgA-jTWxjhJACLcBGAsYHQ/s0/17.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="569" data-original-width="1349" src="https://1.bp.blogspot.com/-EDo1xQpIqdM/YAxkFLcEM8I/AAAAAAAABEc/ANCBA5aY_OwsXROs1sR-rIgA-jTWxjhJACLcBGAsYHQ/s0/17.png"/></a></div>

16. Kalian lihat, apakah nama domain tersebut sudah terhubung ke dalam IP apa tidak, dengan perintah "nslookup (domain)".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-V749DVIg-Oc/YAxkFBzHi2I/AAAAAAAABEY/y8xMDAxSxFIXSmfYM3wHqxN2P_H8uGuSACLcBGAsYHQ/s0/18.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="197" data-original-width="839" src="https://1.bp.blogspot.com/-V749DVIg-Oc/YAxkFBzHi2I/AAAAAAAABEY/y8xMDAxSxFIXSmfYM3wHqxN2P_H8uGuSACLcBGAsYHQ/s0/18.png"/></a></div>

17. Kalian lihat juga, apakah di dalam IP address terdapat domain name atau tidak. kalian bisa ketikkan dengan perintah "nslookup (IP)".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-DETydBANim0/YAxkFClWuaI/AAAAAAAABEU/_svtIbWAQ34_xX_3C8RtV63JcQ6JGURdACLcBGAsYHQ/s0/19.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="171" data-original-width="937" src="https://1.bp.blogspot.com/-DETydBANim0/YAxkFClWuaI/AAAAAAAABEU/_svtIbWAQ34_xX_3C8RtV63JcQ6JGURdACLcBGAsYHQ/s0/19.png"/></a></div>

* 
* 
* 
* 

NAHH MUDAH BUKANN... 
SELAMAT MENCOBA.....

  
