Oke teman - teman, terimakasih telah datang di GITHUB saya. Hari ini saya akan memberikan informasi bagaimana cara membuat Apache web server. Ikuti terus selengkapnya di GITHUB saya.

Sebelum kita mulai, ada beberapa hal yang perlu diperhatikan sebelum membuat web server yaitu, 

* Pastikan kalian sudah membuat debian linux.
* Pastikan linux kalian sudah terhubung ke dalam internet

Jika sudah, mari kita mulai :

1. Jika kalian belum mengubah repositroy, maka kalian ubah dulu repository kalian. Perintah "nano /etc/apt/sources.list".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-a5zXMUC4rYE/X_lEZjoKmjI/AAAAAAAAA6c/7yDDiNZD_ZM04s1FJHFXQGz9zhxaVLtnQCLcBGAsYHQ/s0/2.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="211" data-original-width="720" src="https://1.bp.blogspot.com/-a5zXMUC4rYE/X_lEZjoKmjI/AAAAAAAAA6c/7yDDiNZD_ZM04s1FJHFXQGz9zhxaVLtnQCLcBGAsYHQ/s0/2.png"/></a></div>

2. Setelah itu kalian update repository kalian. Perintah "apt-get update".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-Tg8uak6FMUo/X_lEZlLfo_I/AAAAAAAAA6g/Nr9G_eCq4mIEjob4t-W-Kk4pzbckC1NVgCLcBGAsYHQ/s0/3.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="384" data-original-width="789" src="https://1.bp.blogspot.com/-Tg8uak6FMUo/X_lEZlLfo_I/AAAAAAAAA6g/Nr9G_eCq4mIEjob4t-W-Kk4pzbckC1NVgCLcBGAsYHQ/s0/3.png"/></a></div>

3. Langkah awal, cek apakah debian kalian sudah terhubung ke internet apa belum. Perintah "ping google.com".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-vnRtMaBp080/X_lEZrnFItI/AAAAAAAAA6k/bzBgfW381roKLVCma7U9si17zmA-DerdACLcBGAsYHQ/s0/1.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="211" data-original-width="776" src="https://1.bp.blogspot.com/-vnRtMaBp080/X_lEZrnFItI/AAAAAAAAA6k/bzBgfW381roKLVCma7U9si17zmA-DerdACLcBGAsYHQ/s0/1.png"/></a></div>

4. Kalian install terlebih dulu apache2. perintah "apt-get install apache2 -y".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-ts4HEeHk520/X_lEahpDG3I/AAAAAAAAA6o/nrerL2mG94MWBJezz3Ak7IV7eMTDTHG8QCLcBGAsYHQ/s0/4.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="473" data-original-width="778" src="https://1.bp.blogspot.com/-ts4HEeHk520/X_lEahpDG3I/AAAAAAAAA6o/nrerL2mG94MWBJezz3Ak7IV7eMTDTHG8QCLcBGAsYHQ/s0/4.png"/></a></div>

5. Cek status apache kalian, apakah sudah berjalan apa tidak. perintah "systemctl status apache2".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-_TzsJRicZH4/X_lEbO8XjjI/AAAAAAAAA6w/iSUHm_cF5M0Z4egKFzJkxQPJd3eifFGCwCLcBGAsYHQ/s0/5.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="227" data-original-width="1350" src="https://1.bp.blogspot.com/-_TzsJRicZH4/X_lEbO8XjjI/AAAAAAAAA6w/iSUHm_cF5M0Z4egKFzJkxQPJd3eifFGCwCLcBGAsYHQ/s0/5.png"/></a></div>

6. Jika sudah berjalan, silahkan kalian buka browser dan ketikkan alamat ip server yang berada pada debian kalian.
( kalian bisa lihat ip kalian dengan perintah "ip a atau ifconfig" )

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-FxNv7HGgNDU/X_lEa1y2IiI/AAAAAAAAA6s/eREaxa6YAkERIzVpjNCSVoi8nwGzIkDxwCLcBGAsYHQ/s0/6.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="699" data-original-width="991" src="https://1.bp.blogspot.com/-FxNv7HGgNDU/X_lEa1y2IiI/AAAAAAAAA6s/eREaxa6YAkERIzVpjNCSVoi8nwGzIkDxwCLcBGAsYHQ/s0/6.png"/></a></div>

7. Masuk ke dalam configurasi apache, dengan perintah "cd /etc/apache2/". 
Untuk melihat file apa saja yang terdapat dalam folder apache2, kalian bisa ketikkan perintah "ls -lah".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-4jCcsQFOvKU/X_lIOLcu5nI/AAAAAAAAA7Q/_OaAzgVLNRMFxxwaKmZeSzMbrZUeO8E-ACLcBGAsYHQ/s0/7.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="259" data-original-width="562" src="https://1.bp.blogspot.com/-4jCcsQFOvKU/X_lIOLcu5nI/AAAAAAAAA7Q/_OaAzgVLNRMFxxwaKmZeSzMbrZUeO8E-ACLcBGAsYHQ/s0/7.png"/></a></div>

8. Masuk ke dalam configurasi sites-available, dengan perintah "cd sites-available"
Untuk melihat file apa saja yang terdapat dalam folder sites-available, ketikkan "ls -lah"

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-8KKDGxMgnFI/X_lIOpb_AwI/AAAAAAAAA7c/1FuqWe5v1Q0RzEzcwsZMxLwKw8ZJOiI2QCLcBGAsYHQ/s0/8.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="132" data-original-width="565" src="https://1.bp.blogspot.com/-8KKDGxMgnFI/X_lIOpb_AwI/AAAAAAAAA7c/1FuqWe5v1Q0RzEzcwsZMxLwKw8ZJOiI2QCLcBGAsYHQ/s0/8.png"/></a></div>

9. Untuk melihat file apa saja yang terdapat dalam folder 000-default.conf, kalian bisa ketikkan "less 000-default.conf".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-79LkC2BZdo0/X_lIOupw-JI/AAAAAAAAA7g/PdIbDKh0e5AHRU8wfVQlt0Ao77NInLA4QCLcBGAsYHQ/s0/9.1.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="25" data-original-width="614" src="https://1.bp.blogspot.com/-79LkC2BZdo0/X_lIOupw-JI/AAAAAAAAA7g/PdIbDKh0e5AHRU8wfVQlt0Ao77NInLA4QCLcBGAsYHQ/s0/9.1.png"/></a>

10. Maka hasilnya akan seperti ini. Bisa kalian lihat, disitu terdapat port 80 ( port default ). Nantinya kalian bisa menambahkan port lainnya di dalam configurasi selanjutnya. Disitu juga terdapat "/var/www/html", "html" disitu adalah folder default dan bisa kalian ubah di configurasi selanjutnya.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-SIKMARNUL6U/X_lIOmxmDII/AAAAAAAAA7k/hKX4RQelCaQTT8nYXcOSRQWlL6sV_yt9QCLcBGAsYHQ/s0/9.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="523" data-original-width="764" src="https://1.bp.blogspot.com/-SIKMARNUL6U/X_lIOmxmDII/AAAAAAAAA7k/hKX4RQelCaQTT8nYXcOSRQWlL6sV_yt9QCLcBGAsYHQ/s0/9.png"/></a></div>

11. Untuk melihat file apa saja yang terdapat dalam folder default-ssl.conf, ketikkan "less default-ssl.conf".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-TPJXCLik97w/X_lIOIKSxAI/AAAAAAAAA7U/PEyDgtfuPwMV0Ru7W0jP3EA0gmhsHHBVQCLcBGAsYHQ/s0/10.1.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="19" data-original-width="639" src="https://1.bp.blogspot.com/-TPJXCLik97w/X_lIOIKSxAI/AAAAAAAAA7U/PEyDgtfuPwMV0Ru7W0jP3EA0gmhsHHBVQCLcBGAsYHQ/s0/10.1.png"/></a></div>

tampilannya akan seperti ini.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-rnsjGzSkKao/X_lIOL9-45I/AAAAAAAAA7Y/rdhgOfP2J1gLuqV2yNlqQ0CvmL_v9Oj2QCLcBGAsYHQ/s0/10.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="729" data-original-width="841" src="https://1.bp.blogspot.com/-rnsjGzSkKao/X_lIOL9-45I/AAAAAAAAA7Y/rdhgOfP2J1gLuqV2yNlqQ0CvmL_v9Oj2QCLcBGAsYHQ/s0/10.png"/></a></div>

12. Kembali ke configurasi apache2, dengan perintah "cd .."
Untuk melihat file apa saja yang terdapat dalam folder apache2, kalian bisa ketikkan perintah "ls -lah"

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-mRVkacUXQDw/X_lKndacJEI/AAAAAAAAA8I/BDa_Vst3ZMEpY1--Ag752CjlzbSfzI8lQCLcBGAsYHQ/s0/11.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="256" data-original-width="501" src="https://1.bp.blogspot.com/-mRVkacUXQDw/X_lKndacJEI/AAAAAAAAA8I/BDa_Vst3ZMEpY1--Ag752CjlzbSfzI8lQCLcBGAsYHQ/s0/11.png"/></a></div>

13. Masuk kedalam configurasi sites-enabled, dengan perintah "cd sites-enabled"
Untuk melihat file apa saja yang terdapat dalam folder sites-enabled, kalian bisa ketikkan perintah "ls -lah"

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-JVdJkL_lRr0/X_lKnci002I/AAAAAAAAA8M/sCsw8ndqHJQm_Hjm5UKz_vwKA91X7FYUwCLcBGAsYHQ/s0/12.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="115" data-original-width="834" src="https://1.bp.blogspot.com/-JVdJkL_lRr0/X_lKnci002I/AAAAAAAAA8M/sCsw8ndqHJQm_Hjm5UKz_vwKA91X7FYUwCLcBGAsYHQ/s0/12.png"/></a></div>

14. Masuk ke dalam folder 000-default.conf, dengan perintah "cat 000-default.conf".
Disini belum ada yang diubah atau masih bawaan ( default ).

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-R2ZSocvtAv4/X_lKnovyCuI/AAAAAAAAA8Q/4JT86y5EWjwgKaJfVTt-O6knM5x7z2DBwCLcBGAsYHQ/s0/13.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="533" data-original-width="799" src="https://1.bp.blogspot.com/-R2ZSocvtAv4/X_lKnovyCuI/AAAAAAAAA8Q/4JT86y5EWjwgKaJfVTt-O6knM5x7z2DBwCLcBGAsYHQ/s0/13.png"/></a></div>

Selanjutnya, kita akan mulai melakukan configurasi lebih dalam apache web servernya.

15. Langkah awal, kalian masuk ke dalam configurasi var/www, dengan perintah "cd /var/www".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-d7AgOZ1vU58/X_lKoCti6gI/AAAAAAAAA8U/69xW7_TYXec6-eqiMF6SF7SCvSl-5BoSgCLcBGAsYHQ/s0/14.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="238" data-original-width="956" src="https://1.bp.blogspot.com/-d7AgOZ1vU58/X_lKoCti6gI/AAAAAAAAA8U/69xW7_TYXec6-eqiMF6SF7SCvSl-5BoSgCLcBGAsYHQ/s0/14.png"/></a></div>

16. BUatlah folder di dalam web server, dengan perintah "mkdir -p namafile".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-1n8coYZwPVs/X_lKoaz4qbI/AAAAAAAAA8Y/-oMkC1-Z2lMfVuSHDcOk7Kv_eUEumDpsACLcBGAsYHQ/s0/15.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="66" data-original-width="864" src="https://1.bp.blogspot.com/-1n8coYZwPVs/X_lKoaz4qbI/AAAAAAAAA8Y/-oMkC1-Z2lMfVuSHDcOk7Kv_eUEumDpsACLcBGAsYHQ/s0/15.png"/></a></div>

17. Masuk ke dalam configurasi apache sites-available, denga perintah "cd /etc/apache2/sites-available".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-Hfz5RE6Eb1c/X_lMYrxH0MI/AAAAAAAAA84/OH93vjxuA0M60smk2cI0EoPpJi6mAHWZACLcBGAsYHQ/s0/17.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="96" data-original-width="971" src="https://1.bp.blogspot.com/-Hfz5RE6Eb1c/X_lMYrxH0MI/AAAAAAAAA84/OH93vjxuA0M60smk2cI0EoPpJi6mAHWZACLcBGAsYHQ/s0/17.png"/></a></div>

18. Setelah itu, kalian lihat folder apa saja yang terdapat di dalamnya, dengan perintah "ls -lah".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-uytJeTmeZx8/X_lMYu5bS4I/AAAAAAAAA88/-nQIXYLCu9UMxMggIiIaF7OMGPf3Mj3pQCLcBGAsYHQ/s0/18.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="184" data-original-width="1099" src="https://1.bp.blogspot.com/-uytJeTmeZx8/X_lMYu5bS4I/AAAAAAAAA88/-nQIXYLCu9UMxMggIiIaF7OMGPf3Mj3pQCLcBGAsYHQ/s0/18.png"/></a></div>

19. Kalian copy folder 000-default tersebut ke dalam folder baru yang telah kalian buat sebelumnya, dengan perintah "cp 000-default.conf namafile1".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-vW-tyL6nmwo/X_lMYiG4hnI/AAAAAAAAA80/07nruZwJPpIuJ6r-cVdgLH77hN-bWfOTwCLcBGAsYHQ/s0/19.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="93" data-original-width="1347" src="https://1.bp.blogspot.com/-vW-tyL6nmwo/X_lMYiG4hnI/AAAAAAAAA80/07nruZwJPpIuJ6r-cVdgLH77hN-bWfOTwCLcBGAsYHQ/s0/19.png"/></a></div>

20. Kalian copy lagi ke dalam folder yang berbeda lagi, dengan perintah "cp 000-default.conf namafile2".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-6NMiqMcL3oc/X_lMZIkyCBI/AAAAAAAAA9A/BDoSwSnlDUM05g_Gd-vSEvU69ic4NxW6wCLcBGAsYHQ/s0/20.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="54" data-original-width="1349" src="https://1.bp.blogspot.com/-6NMiqMcL3oc/X_lMZIkyCBI/AAAAAAAAA9A/BDoSwSnlDUM05g_Gd-vSEvU69ic4NxW6wCLcBGAsYHQ/s0/20.png"/></a></div>

21. Kalian masuk ke dalam folder yang kalian buat sebelumnya, dengan perintah "nano namafile.conf".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-3tQJe2XWVGw/X_lMZoQC-uI/AAAAAAAAA9I/1vXiKydxtSo9n2sctYonadGThJl6k3lnwCLcBGAsYHQ/s0/21.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="549" data-original-width="1347" src="https://1.bp.blogspot.com/-3tQJe2XWVGw/X_lMZoQC-uI/AAAAAAAAA9I/1vXiKydxtSo9n2sctYonadGThJl6k3lnwCLcBGAsYHQ/s0/21.png"/></a></div>

22. Setelah itu, kalian masuk ke configurasi /var/www dan ketikkan perintah "chmod -R 755 namafile1 namafile2".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-Pf0ZNrTHsZQ/X_lMZksJ3II/AAAAAAAAA9E/29AMWUzoZ_kH-jafjgSuojgtyxCccTt7ACLcBGAsYHQ/s0/22.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="65" data-original-width="1088" src="https://1.bp.blogspot.com/-Pf0ZNrTHsZQ/X_lMZksJ3II/AAAAAAAAA9E/29AMWUzoZ_kH-jafjgSuojgtyxCccTt7ACLcBGAsYHQ/s0/22.png"/></a></div>

23. Kalian buat file.txt di dalam folder yang sudah kalian bikin, dengan perintah "cd namafile" dan "touch namafile1.txt"

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-08qqJ_9ygYg/X_lPaR2aY5I/AAAAAAAAA9s/yC-Qb_eitDso1t9QPE8gj0CysvB1c3LTQCLcBGAsYHQ/s0/23.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="61" data-original-width="1045" src="https://1.bp.blogspot.com/-08qqJ_9ygYg/X_lPaR2aY5I/AAAAAAAAA9s/yC-Qb_eitDso1t9QPE8gj0CysvB1c3LTQCLcBGAsYHQ/s0/23.png"/></a></div>

24. Pada bagian ini, kalian bisa ketikkan apa saja untuk folder kalian, dengan perintah "nano namafile1.txt".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-joygbg4Dg_M/X_lRUrZM9TI/AAAAAAAAA-M/pEeICtnmv8U4qVu2FKCfm5LyYsCJL79tACLcBGAsYHQ/s0/37.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="119" data-original-width="846" src="https://1.bp.blogspot.com/-joygbg4Dg_M/X_lRUrZM9TI/AAAAAAAAA-M/pEeICtnmv8U4qVu2FKCfm5LyYsCJL79tACLcBGAsYHQ/s0/37.png"/></a></div>

25. Kalian buat file.txt lagi di dalam folder yang sudah kalian bikin, dengan perintah "cd namafile" dan "touch namafile2.txt".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-opp6wcN1VD4/X_lPafMQz3I/AAAAAAAAA90/rojqcVNbZ3gHZiNsTkp6lWTkhfJe4b86QCLcBGAsYHQ/s0/24.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="91" data-original-width="1006" src="https://1.bp.blogspot.com/-opp6wcN1VD4/X_lPafMQz3I/AAAAAAAAA90/rojqcVNbZ3gHZiNsTkp6lWTkhfJe4b86QCLcBGAsYHQ/s0/24.png"/></a></div>

26. Bagian ini juga sama, kalian isi apa saja untuk folder2, dengan perintah "nano namafile2.txt"

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-IFUQfNdH36U/X_lRVKubM5I/AAAAAAAAA-Q/RZyrNp0AvBs8DkTzkDtf096vRvVv6LzqQCLcBGAsYHQ/s0/38.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="116" data-original-width="854" src="https://1.bp.blogspot.com/-IFUQfNdH36U/X_lRVKubM5I/AAAAAAAAA-Q/RZyrNp0AvBs8DkTzkDtf096vRvVv6LzqQCLcBGAsYHQ/s0/38.png"/></a></div>

27. Masuk ke dalam configurasi apache2, dengan perintah "cd /var/www/apache2/" dan ketikkan "nano ports.conf".
Dalam bagian ini, kalian bisa tambahkan port yang baru untuk folder2 yang sudah kalian buat.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-grAUbvti4Po/X_lPaxapPVI/AAAAAAAAA94/OB90699YsIwhEituSm-RvmSceZMgcIZFwCLcBGAsYHQ/s0/25.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="547" data-original-width="1344" src="https://1.bp.blogspot.com/-grAUbvti4Po/X_lPaxapPVI/AAAAAAAAA94/OB90699YsIwhEituSm-RvmSceZMgcIZFwCLcBGAsYHQ/s0/25.png"/></a></div>

28. Kalian masuk ke dalam configurasi sites-available, dengan perintah "cd /etc/apache2/sites-available" dan ketikkan "nano namafile1.conf".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-w73RTe0MHO8/X_lV820DY-I/AAAAAAAAA_g/3hTfR2uXH7ck-X4PzQUDjlj5Cpa4tFPkQCLcBGAsYHQ/s0/29.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="30" data-original-width="1207" src="https://1.bp.blogspot.com/-w73RTe0MHO8/X_lV820DY-I/AAAAAAAAA_g/3hTfR2uXH7ck-X4PzQUDjlj5Cpa4tFPkQCLcBGAsYHQ/s0/29.png"/></a></div>

29. Pada bagian ini, kalian masukkan ip server dan ganti document root dengan namafile yang kalian bikin.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-_tWAjMgO3AY/X_lVK8I8z5I/AAAAAAAAA_U/Z-7TfEeHfLEhXvlaExtA6qxhMVCMW9bBQCLcBGAsYHQ/s0/21.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="549" data-original-width="1347" src="https://1.bp.blogspot.com/-_tWAjMgO3AY/X_lVK8I8z5I/AAAAAAAAA_U/Z-7TfEeHfLEhXvlaExtA6qxhMVCMW9bBQCLcBGAsYHQ/s0/21.png"/></a></div>

30. Kalian masuk ke dalam configurasi sites-available, dengan perintah "cd /etc/apache2/sites-available" dan ketikkan "nano namafile2.conf".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-HRCQGyWfjks/X_lUfy1qcOI/AAAAAAAAA_E/RXHy7dJWflolNFpwQjKu1x328Ej6-1yYQCLcBGAsYHQ/s0/30.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="37" data-original-width="1235" src="https://1.bp.blogspot.com/-HRCQGyWfjks/X_lUfy1qcOI/AAAAAAAAA_E/RXHy7dJWflolNFpwQjKu1x328Ej6-1yYQCLcBGAsYHQ/s0/30.png"/></a></div>

31. Pada bagian ini, kalian masukkan ip server dan port yang baru kalian bikin, serta  kalian ganti document root dengan namafile yang kalian bikin.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-o0Kd_PHXbSI/X_lUjJMcIAI/AAAAAAAAA_I/970Tbk68WoogjZ7M5vamEtPYKjCEEgN7wCLcBGAsYHQ/s0/36.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="585" data-original-width="1034" src="https://1.bp.blogspot.com/-o0Kd_PHXbSI/X_lUjJMcIAI/AAAAAAAAA_I/970Tbk68WoogjZ7M5vamEtPYKjCEEgN7wCLcBGAsYHQ/s0/36.png"/></a></div>

32. Selanjutnya, kalian enable untuk masing - masing folder yang sudah kalian bikin, dengan perintah "a2ensite namafile1.conf" dan "a2ensite namafile2.conf".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-by7lO0B4MxE/X_lWjI-0xWI/AAAAAAAAA_s/bjtlZ4l49iYyxcUomCurh1hwQa6kk5uZgCLcBGAsYHQ/s0/31.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="147" data-original-width="1246" src="https://1.bp.blogspot.com/-by7lO0B4MxE/X_lWjI-0xWI/AAAAAAAAA_s/bjtlZ4l49iYyxcUomCurh1hwQa6kk5uZgCLcBGAsYHQ/s0/31.png"/></a></div>

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-f_CVw_18q4U/X_lWjLdZ8BI/AAAAAAAAA_o/8W8dUCdmFco_L-iHiuRpoW1G5gzKYnvHQCLcBGAsYHQ/s0/32.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="150" data-original-width="1219" src="https://1.bp.blogspot.com/-f_CVw_18q4U/X_lWjLdZ8BI/AAAAAAAAA_o/8W8dUCdmFco_L-iHiuRpoW1G5gzKYnvHQCLcBGAsYHQ/s0/32.png"/></a></div>

33. Setelah itu kalian reload, dengan perintah "systemctl reload apache2".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-pyutMH2X-_s/X_lWjKPESFI/AAAAAAAAA_w/xusO5VTAhcQPQgnyN-LT2xotwIQJkF7zQCLcBGAsYHQ/s0/33.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="62" data-original-width="1263" src="https://1.bp.blogspot.com/-pyutMH2X-_s/X_lWjKPESFI/AAAAAAAAA_w/xusO5VTAhcQPQgnyN-LT2xotwIQJkF7zQCLcBGAsYHQ/s0/33.png"/></a></div>

34. Setelah itu kalian bisa melihat hasil configurasi di dalam browser, dengan ketik alamat ip pada browser.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-0WMIY47Mm1k/X_lXVxkpnjI/AAAAAAAABAM/BYk5QolptnYrtQT87WsI5OEPg3yb5z8SwCLcBGAsYHQ/s0/34.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="436" data-original-width="1365" src="https://1.bp.blogspot.com/-0WMIY47Mm1k/X_lXVxkpnjI/AAAAAAAABAM/BYk5QolptnYrtQT87WsI5OEPg3yb5z8SwCLcBGAsYHQ/s0/34.png"/></a></div>

35. kemudian buka pada tab baru pada browser, dengan ketik alamat ip + port yang sudah dibikin.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-v4IvfSUXq8c/X_lXV19JD_I/AAAAAAAABAQ/b9G9QtMz96g0Z1JYkv4YvaATv3o_0BG1wCLcBGAsYHQ/s0/35.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="393" data-original-width="1365" src="https://1.bp.blogspot.com/-v4IvfSUXq8c/X_lXV19JD_I/AAAAAAAABAQ/b9G9QtMz96g0Z1JYkv4YvaATv3o_0BG1wCLcBGAsYHQ/s0/35.png"/></a></div>

* 
* 
* 
* 

Nahhh mudah bukan...
Selamat mencoba.....





