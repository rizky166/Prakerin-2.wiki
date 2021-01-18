Oke teman - teman, terimakasih telah datang di GITHUB saya. Hari ini saya akan memberikan informasi tentang bagaimana cara menerapkan FTP di dalam linux. Ikuti terus selengkapnya di GITHUB saya.

Sebelum kita mulai, ada beberapa hal yang perlu diperhatikan :

* Gunakan debian linux sebagai medianya.
* perhatikan repository kalian, dengan perintah "nano /etc/sources.list".
* repository sudah di update apa belum, dengan perintah "apt-get update".

Jika sudah semua, mari kita lanjut ke pembahasannya.

1. langkah awal, install FTP di dalam debian kalian dengan perintah "apt-get install proftpd"

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-ZHko3_LSiLQ/YAVG306ExRI/AAAAAAAABA4/BEgqt077eHIUeOUbZVvRnfb0gVUkR8aUQCLcBGAsYHQ/s0/1.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="370" data-original-width="1327" src="https://1.bp.blogspot.com/-ZHko3_LSiLQ/YAVG306ExRI/AAAAAAAABA4/BEgqt077eHIUeOUbZVvRnfb0gVUkR8aUQCLcBGAsYHQ/s0/1.png"/></a></div>

2. Kalian cek FTP kalian versi berapa, dengan perintah "proftpd -v".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-if_mqRMFfFg/YAVG3gIhlsI/AAAAAAAABA0/jkYVUxHeceswt5NMxXoLC2eIL-n23umqwCLcBGAsYHQ/s0/2.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="71" data-original-width="685" src="https://1.bp.blogspot.com/-if_mqRMFfFg/YAVG3gIhlsI/AAAAAAAABA0/jkYVUxHeceswt5NMxXoLC2eIL-n23umqwCLcBGAsYHQ/s0/2.png"/></a></div>

3. Buatlah user yang akan kalian gunakan.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-zqs4anOXiiI/YAVG3kPiCNI/AAAAAAAABAw/LN7B8SKXaPoUjDeerp6bdoJui-FwfUKrQCLcBGAsYHQ/s0/3.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="393" data-original-width="849" src="https://1.bp.blogspot.com/-zqs4anOXiiI/YAVG3kPiCNI/AAAAAAAABAw/LN7B8SKXaPoUjDeerp6bdoJui-FwfUKrQCLcBGAsYHQ/s0/3.png"/></a></div>

4. Buatlah group, dengan perintah "addgroup (namagrup)".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-TeNg7F4ssVI/YAVG4R1VpbI/AAAAAAAABA8/c70gJy-sgCAPjiKxWsXWwoeSmJ2oJFkrgCLcBGAsYHQ/s0/4.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="94" data-original-width="680" src="https://1.bp.blogspot.com/-TeNg7F4ssVI/YAVG4R1VpbI/AAAAAAAABA8/c70gJy-sgCAPjiKxWsXWwoeSmJ2oJFkrgCLcBGAsYHQ/s0/4.png"/></a></div>

5. Buatlah direktori baru dengan perintah "mkdir -p (namafile)".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-tm25uGiBm0U/YAVIJUqEKMI/AAAAAAAABBs/5j0-7FzwvUE1cU2_7WNqcUFbUTNYeNCQgCLcBGAsYHQ/s0/3.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="36" data-original-width="503" src="https://1.bp.blogspot.com/-tm25uGiBm0U/YAVIJUqEKMI/AAAAAAAABBs/5j0-7FzwvUE1cU2_7WNqcUFbUTNYeNCQgCLcBGAsYHQ/s0/3.png"/></a></div>

6. Lakukan uji coba dengan menggunakan software WINSCP. Kalian masukkan Ip dan user yang telah kalian buat.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-6V2_J147474/YAVHle9ljjI/AAAAAAAABBQ/V1GSrN5ed7cOydHfVf1hX-GzdMcdPWXRACLcBGAsYHQ/s0/10.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="428" data-original-width="630" src="https://1.bp.blogspot.com/-6V2_J147474/YAVHle9ljjI/AAAAAAAABBQ/V1GSrN5ed7cOydHfVf1hX-GzdMcdPWXRACLcBGAsYHQ/s0/10.png"/></a></div>

7. Dalam tahap ini, saya menggunakan user "khsya" dan disini saya bisa meletakkan file saya di dalam folder "khsya".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-EDJ6iNRZeJA/YAVHl7OhJiI/AAAAAAAABBU/gVrke3IYwo0qYUtFuyxuDTzQXLEEvxhyACLcBGAsYHQ/s0/7.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="558" data-original-width="1078" src="https://1.bp.blogspot.com/-EDJ6iNRZeJA/YAVHl7OhJiI/AAAAAAAABBU/gVrke3IYwo0qYUtFuyxuDTzQXLEEvxhyACLcBGAsYHQ/s0/7.png"/></a></div>

8. Disini saya menggunakan user lain dan ternyata saya tidak bisa meletakkan file yang baru. karena folder "khsya" itu ditujukan hanya untuk user "khsya". 

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-EW34ebbCn6I/YAVHl7oXS4I/AAAAAAAABBY/kpvlpkfB8HE1zmOA3d5qgRr7UHYr2-loQCLcBGAsYHQ/s0/8.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="551" data-original-width="1083" src="https://1.bp.blogspot.com/-EW34ebbCn6I/YAVHl7oXS4I/AAAAAAAABBY/kpvlpkfB8HE1zmOA3d5qgRr7UHYr2-loQCLcBGAsYHQ/s0/8.png"/></a></div>

9. Tampilannya akan seperti ini.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-xm6pNxlDoNY/YAVHmkmzEHI/AAAAAAAABBc/j3tzB4S2zw0NUbJqA_M-nET1PXVY79sFQCLcBGAsYHQ/s0/9.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="230" data-original-width="471" src="https://1.bp.blogspot.com/-xm6pNxlDoNY/YAVHmkmzEHI/AAAAAAAABBc/j3tzB4S2zw0NUbJqA_M-nET1PXVY79sFQCLcBGAsYHQ/s0/9.png"/></a></div>

10. Kita juga akan uji coba download file yang ada di dalam folder "khsya". Dengan cara, ketikkan pada browser kalian "ftp://(ip)".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-eDaB99bVwEI/YAXNW7Q6ngI/AAAAAAAABCA/EXnSO7Z8JR8ZXHGCgcDUQnJVhmTIwkT2ACLcBGAsYHQ/s0/11.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="182" data-original-width="926" src="https://1.bp.blogspot.com/-eDaB99bVwEI/YAXNW7Q6ngI/AAAAAAAABCA/EXnSO7Z8JR8ZXHGCgcDUQnJVhmTIwkT2ACLcBGAsYHQ/s0/11.png"/></a></div>

11. kemudian kalian download file tersebut.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-Q7X_tkimLbA/YAXNWxVDvDI/AAAAAAAABCE/hfAaP-VLI9UL8lolHJIle_nTpvE48ifoACLcBGAsYHQ/s0/12.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="660" data-original-width="438" src="https://1.bp.blogspot.com/-Q7X_tkimLbA/YAXNWxVDvDI/AAAAAAAABCE/hfAaP-VLI9UL8lolHJIle_nTpvE48ifoACLcBGAsYHQ/s0/12.png"/></a></div>

* 
* 
* 
* 

NAHH MUDAH BUKANN... 
SELAMAT MENCOBA.....
