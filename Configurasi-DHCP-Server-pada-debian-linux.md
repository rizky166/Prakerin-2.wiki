Oke teman - teman, terimakasih telah datang di GITHUB saya. Hari ini saya akan memberikan informasi tentang bagaimana membuat DHCP Server pada sebuah client. Ikuti terus selengkapnya di GITHUB saya.

Sebelum kita mulai, ada beberapa hal yang perlu diperhatikan :

* kalian sudah membuat debian tersebut
* kalian juga sudah menginstall windows server versi berapa saja ( sebagai client )
* remote menggunakan software putty ( dalam debiannya sendiri juga bisa )

Jika sudah semua, mari kita lanjut ke pembahasannya.

1. Topology Jaringan.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-5CRu-BOMaMc/X4EV66TdDJI/AAAAAAAAAs0/-O2NTQ4ykBcTJ25wX-fnXiTMr6tdss21gCPcBGAYYCw/s0/28.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="194" data-original-width="616" src="https://1.bp.blogspot.com/-5CRu-BOMaMc/X4EV66TdDJI/AAAAAAAAAs0/-O2NTQ4ykBcTJ25wX-fnXiTMr6tdss21gCPcBGAYYCw/s0/28.png"/></a>

2. langkah awal, Kalian buat debian dengan network "bridge adapter" agar mendapat IP secara langsung dari laptop kalian.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-NV0N3UWKknk/X_HOihFi0_I/AAAAAAAAA5o/ZiGSsd80Lgc38y5GhVDTF1qKOo6GgtlEACPcBGAYYCw/s0/14.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="716" data-original-width="1082" src="https://1.bp.blogspot.com/-NV0N3UWKknk/X_HOihFi0_I/AAAAAAAAA5o/ZiGSsd80Lgc38y5GhVDTF1qKOo6GgtlEACPcBGAYYCw/s0/14.png"/></a></div>

3. Cek IP kalian apakah sudah ada atau belum, dengan perintah "ip a" atau "ifconfig".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-B_FRwoKQnus/X_HOj4U4OHI/AAAAAAAAA54/25NnfHl8Rcs0aLok2Gwla3N7nmspMGzWgCPcBGAYYCw/s0/6.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="396" data-original-width="643" src="https://1.bp.blogspot.com/-B_FRwoKQnus/X_HOj4U4OHI/AAAAAAAAA54/25NnfHl8Rcs0aLok2Gwla3N7nmspMGzWgCPcBGAYYCw/s0/6.png"/></a></div>

4. Ubahlah repository debian dengan yang baru, dengan perintah "nano /etc/apt/sources.list".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-SRHyK9xTvQo/X_HOh1HopCI/AAAAAAAAA6A/AsSBzgQTELgTN2BL_lWGUN58EYzQ8FGfQCPcBGAYYCw/s0/1.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="28" data-original-width="567" src="https://1.bp.blogspot.com/-SRHyK9xTvQo/X_HOh1HopCI/AAAAAAAAA6A/AsSBzgQTELgTN2BL_lWGUN58EYzQ8FGfQCPcBGAYYCw/s0/1.png"/></a></div>

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-My0BTmFLD2A/X_HOjGsafZI/AAAAAAAAA58/LfkpqKEGDWYnLTZpA0DuBRRWi_GqbFK8ACPcBGAYYCw/s0/2.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="342" data-original-width="801" src="https://1.bp.blogspot.com/-My0BTmFLD2A/X_HOjGsafZI/AAAAAAAAA58/LfkpqKEGDWYnLTZpA0DuBRRWi_GqbFK8ACPcBGAYYCw/s0/2.png"/></a></div>

5. Update repository kalian agar mengalami perubahan, dengan perintah "apt-get update".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-NLqGRHuCyac/X_HOjZUjtNI/AAAAAAAAA5w/QSsjTcl7-9oZ9mzJkp_OaN3GVXZxmVlcQCPcBGAYYCw/s0/3.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="411" data-original-width="801" src="https://1.bp.blogspot.com/-NLqGRHuCyac/X_HOjZUjtNI/AAAAAAAAA5w/QSsjTcl7-9oZ9mzJkp_OaN3GVXZxmVlcQCPcBGAYYCw/s0/3.png"/></a></div>

6. Install paket dhcp server dengan perintah "apt-get install isc-dhcp-server-ldap"

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-CA9qa3c92vw/X_HOjVH-PFI/AAAAAAAAA54/9N8Bo0ds1zMU6JxWkYroMg1VxEw3YzZjACPcBGAYYCw/s0/4.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="268" data-original-width="801" src="https://1.bp.blogspot.com/-CA9qa3c92vw/X_HOjVH-PFI/AAAAAAAAA54/9N8Bo0ds1zMU6JxWkYroMg1VxEw3YzZjACPcBGAYYCw/s0/4.png"/></a></div>

7. Install juga paket net-tools dengan perintah "apt-get install net-tools"

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-BPSbuv81ijM/X_HOjur1voI/AAAAAAAAA50/OZWqnfONEJIHqXV8JPQKXrSPwt7FhflWQCPcBGAYYCw/s0/5.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="311" data-original-width="800" src="https://1.bp.blogspot.com/-BPSbuv81ijM/X_HOjur1voI/AAAAAAAAA50/OZWqnfONEJIHqXV8JPQKXrSPwt7FhflWQCPcBGAYYCw/s0/5.png"/></a></div>

8. Setelah itu, kalian keluar dari debian dan setting debian kalian dengan 2 network adapter

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-EU4a5_7uc9E/X_HOjEgnn3I/AAAAAAAAA6A/Rsi-0IkHLEw2HZC6eCrhzMDZ5Z3Fa9KigCPcBGAYYCw/s0/17.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="479" data-original-width="821" src="https://1.bp.blogspot.com/-EU4a5_7uc9E/X_HOjEgnn3I/AAAAAAAAA6A/Rsi-0IkHLEw2HZC6eCrhzMDZ5Z3Fa9KigCPcBGAYYCw/s0/17.png"/></a></div>

9. Kalian mulai lagi, lalu cek ip kalian dengan perintah yang sama "ip a".
* Dalam enp0s3 itu sudah otomatis mendapatkan IP.
* Sementara dalam enp0s8 itu masi kosong, maka kita akan membuat ip di dalam enp0s8 itu.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-ylvV_rsrrAI/X_HOi0OjJnI/AAAAAAAAA58/9XmS0T2LyRcOPwQYghkAwaFNu9tpVvyvwCPcBGAYYCw/s0/16.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="245" data-original-width="801" src="https://1.bp.blogspot.com/-ylvV_rsrrAI/X_HOi0OjJnI/AAAAAAAAA58/9XmS0T2LyRcOPwQYghkAwaFNu9tpVvyvwCPcBGAYYCw/s0/16.png"/></a></div>

10. Kalian config ip dengan perintah "nano dhcpd.conf".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-fDZWScIzhI0/X_HOjxV4UnI/AAAAAAAAA58/jGEbOFSpYB45lWKLwIJf_BH_aE2YHrgbQCPcBGAYYCw/s0/7.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="27" data-original-width="449" src="https://1.bp.blogspot.com/-fDZWScIzhI0/X_HOjxV4UnI/AAAAAAAAA58/jGEbOFSpYB45lWKLwIJf_BH_aE2YHrgbQCPcBGAYYCw/s0/7.png"/></a></div>

11. Nah, pada bagian ini kalian bisa isi IP seperti dibawah ini untuk uji coba atau kalian bisa membuat sendiri.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-tcGF_iaWBQI/X_HOkLD0mHI/AAAAAAAAA58/exx42osAtPEJjRqcwvtqFCJleW17TauzQCPcBGAYYCw/s0/8.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="427" data-original-width="799" src="https://1.bp.blogspot.com/-tcGF_iaWBQI/X_HOkLD0mHI/AAAAAAAAA58/exx42osAtPEJjRqcwvtqFCJleW17TauzQCPcBGAYYCw/s0/8.png"/></a></div>

12. File resolv juga diganti, dengan perintah "nano /etc/resolv.conf".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-7IudH4tn4lQ/X_HOkIVTLJI/AAAAAAAAA6A/i1nBrhL2IAoP1a_E3WH2WmyQWDJ3e821QCPcBGAYYCw/s0/9.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="159" data-original-width="790" src="https://1.bp.blogspot.com/-7IudH4tn4lQ/X_HOkIVTLJI/AAAAAAAAA6A/i1nBrhL2IAoP1a_E3WH2WmyQWDJ3e821QCPcBGAYYCw/s0/9.png"/></a></div>

13. Masukkan nama interfaces yang akan kalian gunakan sebagai dhcpnya, dengan perintah "nano /etc/default/isc-dhcp-server".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-igRFKmEDz60/X_HOh8jLLXI/AAAAAAAAA58/QADxHvFpPqQBbnVaaS5xtn08bPwTSc4SwCPcBGAYYCw/s0/11.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="417" data-original-width="806" src="https://1.bp.blogspot.com/-igRFKmEDz60/X_HOh8jLLXI/AAAAAAAAA58/QADxHvFpPqQBbnVaaS5xtn08bPwTSc4SwCPcBGAYYCw/s0/11.png"/></a></div>

14. Kemudian kalian restart networking, dengan perintah "/etc/init.d/networking restart".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-JWPWVVgoz_8/X_HOh-6iiPI/AAAAAAAAA54/vb7pJuNOgaA6qUolOcHnumMa--8kzKHngCPcBGAYYCw/s0/10.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="62" data-original-width="804" src="https://1.bp.blogspot.com/-JWPWVVgoz_8/X_HOh-6iiPI/AAAAAAAAA54/vb7pJuNOgaA6qUolOcHnumMa--8kzKHngCPcBGAYYCw/s0/10.png"/></a></div>

15. Terakhir kalian restart juga paket dhcp server, dengan perintah "systemctl restart isc-dhcp-server"

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-t-BYvbl3c50/X_HOimo2IsI/AAAAAAAAA54/G2tAyzFKSbUP-1iNBITz4SECSUS8Ly3zgCPcBGAYYCw/s0/13.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="33" data-original-width="613" src="https://1.bp.blogspot.com/-t-BYvbl3c50/X_HOimo2IsI/AAAAAAAAA54/G2tAyzFKSbUP-1iNBITz4SECSUS8Ly3zgCPcBGAYYCw/s0/13.png"/></a></div>

16. Untuk Uji coba, kalian membutuhkan client. Disini saya menggunakan windows server 2019 sebagai client. Sedikit informasi, kalian harus mengaktifkan debiannya yang bertindak sebagai dhcp server agar si client ini bisa mendapatkan IP dari debian tersebut.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-lTq8GT9lIvU/X_HOi-nryQI/AAAAAAAAA5s/PMMMJL64rkghf99BEmADN00njmVZ11j1wCPcBGAYYCw/s0/15.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="587" data-original-width="1042" src="https://1.bp.blogspot.com/-lTq8GT9lIvU/X_HOi-nryQI/AAAAAAAAA5s/PMMMJL64rkghf99BEmADN00njmVZ11j1wCPcBGAYYCw/s0/15.png"/></a></div>

17. Buka windows server tadi sebagai client yang difungsikan untuk menerima dhcp tadi. Silahkan perhatikan domain dan ip dari dhcp server. 

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-qSFBG6l04V8/X_HOiVvnRCI/AAAAAAAAA54/oRK4Zx0qP28aVMvyUMCY8N13_tR__cJXgCPcBGAYYCw/s0/12.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="466" data-original-width="373" src="https://1.bp.blogspot.com/-qSFBG6l04V8/X_HOiVvnRCI/AAAAAAAAA54/oRK4Zx0qP28aVMvyUMCY8N13_tR__cJXgCPcBGAYYCw/s0/12.png"/></a></div>

-

-

-

-


NAHH MUDAH BUKANN...
SELAMAT MENCOBA.....