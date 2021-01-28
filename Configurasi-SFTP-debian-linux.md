Oke teman - teman, terimakasih telah datang di GITHUB saya. Hari ini saya akan memberikan informasi tentang configurasi SFTP pada debian/linux. Ikuti terus selengkapnya di GITHUB saya.

SFTP itu apa si ? ...
     SFTP ( Ssh File Transfer Protocol ) adalah sistem yang terpisah dari FTP, namun bekerja menggunakan cara yang sama. Bedanya, transfer file menggunakan SFTP lebih aman karena dilakukan melalui command line ssh.

Baik, mari kita langsung implementasikan ke dalam linux :

1. Buatlah group di dalam user root, dengan perintah "groupadd sftp_rizkytri".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-D93b3-jXRWQ/YBL4pwFpbZI/AAAAAAAABL8/MDKf9pkvAQw23KjuDEf7uMmaxLq4goxGwCLcBGAsYHQ/s0/1.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="53" data-original-width="796" src="https://1.bp.blogspot.com/-D93b3-jXRWQ/YBL4pwFpbZI/AAAAAAAABL8/MDKf9pkvAQw23KjuDEf7uMmaxLq4goxGwCLcBGAsYHQ/s0/1.png"/></a></div>

2. Buatlah user lain untuk melakukan ujicoba, dengan perintah "adduser adin".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-irJcht_H1as/YBL4nfSz5MI/AAAAAAAABL4/EyFo-unX6Ig9NOpP8Wctn5Eo5gW5ZyiYACLcBGAsYHQ/s0/2.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="483" data-original-width="820" src="https://1.bp.blogspot.com/-irJcht_H1as/YBL4nfSz5MI/AAAAAAAABL4/EyFo-unX6Ig9NOpP8Wctn5Eo5gW5ZyiYACLcBGAsYHQ/s0/2.png"/></a></div>

3. Buatlah juga folder di dalam user root, dengan perintah "mkdir -p /home/adin/upload".
   /home/adin/ ini adalah direktory sedangkan "upload" adalah nama foldernya.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-RhxxsuOXc5w/YBL5LQ5qp7I/AAAAAAAABMU/7aEFCsTQGtU858tmv8FMIClIteHFS854wCPcBGAYYCw/s0/2.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="51" data-original-width="912" src="https://1.bp.blogspot.com/-RhxxsuOXc5w/YBL5LQ5qp7I/AAAAAAAABMU/7aEFCsTQGtU858tmv8FMIClIteHFS854wCPcBGAYYCw/s0/2.png"/></a></div>

4. Lalu masukkan user yang baru dibuat ke dalam group, dengan perintah "usermod -a -G adin sftp_rizkytri". 

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-vokvfpCMMkg/YBL5MLNmq3I/AAAAAAAABMM/410uzfed4MIlAnlMtoJ1jNLCPfOUwlr9wCLcBGAsYHQ/s0/8.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="54" data-original-width="806" src="https://1.bp.blogspot.com/-vokvfpCMMkg/YBL5MLNmq3I/AAAAAAAABMM/410uzfed4MIlAnlMtoJ1jNLCPfOUwlr9wCLcBGAsYHQ/s0/8.png"/></a></div>

5. Lakukan chown user ke dalam group dan folder, dengan perintah "chown adin.sftp_rizkytri /home/adin/upload". 

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-vgZuSOF9u6I/YBL5NAyJx0I/AAAAAAAABMQ/r9o-BdoQjPEAh-Slt03uPzd2oBgpx39IACLcBGAsYHQ/s0/10.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="53" data-original-width="892" src="https://1.bp.blogspot.com/-vgZuSOF9u6I/YBL5NAyJx0I/AAAAAAAABMQ/r9o-BdoQjPEAh-Slt03uPzd2oBgpx39IACLcBGAsYHQ/s0/10.png"/></a></div>

6. copy file dalam sshd config ke dalam backup, dengan perintah "cp /etc/ssh/sshd_config /etc/ssh/sshd_config.backup".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-Dpl308bdm1Y/YBL59ZcMJAI/AAAAAAAABMo/oSK6nHL2shYRZnFNEObC2mD8AN4owZ39QCLcBGAsYHQ/s0/3.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="51" data-original-width="1046" src="https://1.bp.blogspot.com/-Dpl308bdm1Y/YBL59ZcMJAI/AAAAAAAABMo/oSK6nHL2shYRZnFNEObC2mD8AN4owZ39QCLcBGAsYHQ/s0/3.png"/></a></div>


7. Tambahkan isi file seperti di bawah ini, dengan perintah "nano /etc/ssh/sshd_config".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-O1n2c2KAVck/YBL59ZXmQqI/AAAAAAAABMk/qoCkQ7KhcTsguYSe2SnCOgM4kytbgPZmwCLcBGAsYHQ/s0/4.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="616" data-original-width="934" src="https://1.bp.blogspot.com/-O1n2c2KAVck/YBL59ZXmQqI/AAAAAAAABMk/qoCkQ7KhcTsguYSe2SnCOgM4kytbgPZmwCLcBGAsYHQ/s0/4.png"/></a></div>


8. Setelah itu lakukan restart pada ssh, dengan perintah "systemctl restart sshd".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-lvCsVs5sLiM/YBL59e55HLI/AAAAAAAABMg/wS87KQ5kyKAUgEpG-qVKdsi9w_VLPJ74ACLcBGAsYHQ/s0/5.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="54" data-original-width="735" src="https://1.bp.blogspot.com/-lvCsVs5sLiM/YBL59e55HLI/AAAAAAAABMg/wS87KQ5kyKAUgEpG-qVKdsi9w_VLPJ74ACLcBGAsYHQ/s0/5.png"/></a></div>

9. Lihat apakah sudah aktif sshd atau belum, dengan perintah "netstat -tulpen".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-190EDB_HHuo/YBL59rtmT3I/AAAAAAAABMs/eNfxyozz85M9pJ3g9v4W3xVxUjOxO3lwACLcBGAsYHQ/s0/6.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="538" data-original-width="1348" src="https://1.bp.blogspot.com/-190EDB_HHuo/YBL59rtmT3I/AAAAAAAABMs/eNfxyozz85M9pJ3g9v4W3xVxUjOxO3lwACLcBGAsYHQ/s0/6.png"/></a></div>

10. Lakukan pengujian melalui software WINSCP dengan user yang telah tergabung ke dalam group tersebut.
    Disini user tersebut dapat mengupload file ke dalam folder yang telah dibuat.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-0gcC4oBEw4w/YBL6aPC9Z3I/AAAAAAAABNI/j_9U5b6mivk8heztHDIWvk0E6J47xrd7wCLcBGAsYHQ/s0/28.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="560" data-original-width="1080" src="https://1.bp.blogspot.com/-0gcC4oBEw4w/YBL6aPC9Z3I/AAAAAAAABNI/j_9U5b6mivk8heztHDIWvk0E6J47xrd7wCLcBGAsYHQ/s0/28.png"/></a></div>

11. Lakukan pengujian lagi, tapi memakai user yang belum terdaftar di dalam group "sftp_rizkytri".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-nJrwFAemfY0/YBL6aLJgXbI/AAAAAAAABNE/qIjNP0d6g_MxUh8OzZAUPgOMUodemNNYACLcBGAsYHQ/s0/29.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="548" data-original-width="1080" src="https://1.bp.blogspot.com/-nJrwFAemfY0/YBL6aLJgXbI/AAAAAAAABNE/qIjNP0d6g_MxUh8OzZAUPgOMUodemNNYACLcBGAsYHQ/s0/29.png"/></a></div>

Disini user baru tidak dapat mengupload file, dikarenakan user baru ini belum terdaftar di dalam group.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-HEAQFKcI0dY/YBL72FST0EI/AAAAAAAABOM/KWeJbbKyanAcEKvIM9cLz48f5tEF-uSSgCLcBGAsYHQ/s0/30.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="238" data-original-width="475" src="https://1.bp.blogspot.com/-HEAQFKcI0dY/YBL72FST0EI/AAAAAAAABOM/KWeJbbKyanAcEKvIM9cLz48f5tEF-uSSgCLcBGAsYHQ/s0/30.png"/></a></div>

12. Jika kita menginginkan user baru dapat mengupload file, maka kita harus daftarkan user baru ini ke dalam satu group yang sama.
    Jika sudah membuat user baru, maka hanya mengetikkan perintah "cd sarah".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-yj9gdFlCkiw/YBL61TAWFcI/AAAAAAAABNY/v8UJ9DpCzDojvJUiHe7EgdPvlA3o-qL2gCLcBGAsYHQ/s0/11.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="55" data-original-width="517" src="https://1.bp.blogspot.com/-yj9gdFlCkiw/YBL61TAWFcI/AAAAAAAABNY/v8UJ9DpCzDojvJUiHe7EgdPvlA3o-qL2gCLcBGAsYHQ/s0/11.png"/></a></div>

13. Lalu masukkan user yang baru dibuat ke dalam group, dengan perintah "usermod -a -G sarah sftp_rizkytri".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-14TF7RKA4BE/YBL61sbI5dI/AAAAAAAABNg/5-Z5bDmtakIqZs9LwHvpXP7EzpeEttvTQCLcBGAsYHQ/s0/12.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="55" data-original-width="965" src="https://1.bp.blogspot.com/-14TF7RKA4BE/YBL61sbI5dI/AAAAAAAABNg/5-Z5bDmtakIqZs9LwHvpXP7EzpeEttvTQCLcBGAsYHQ/s0/12.png"/></a></div>

14.Lihat apakah user baru tersebut sudah terdaftar ke dalam group "sftp_rizkytri" apa belum, dengan perintah "cat /home/group".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-lSIlCGAUmt8/YBL61i4MI_I/AAAAAAAABNc/By-wU9QbdWMRnLuvcJDOJi1ZOFpEfkvtACLcBGAsYHQ/s0/13.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="226" data-original-width="648" src="https://1.bp.blogspot.com/-lSIlCGAUmt8/YBL61i4MI_I/AAAAAAAABNc/By-wU9QbdWMRnLuvcJDOJi1ZOFpEfkvtACLcBGAsYHQ/s0/13.png"/></a></div>

15. Lalu chmod folder, dengan perintah "chmod -R 775 /home/adin/upload".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-xWCFQfW8t_0/YBL7SgWxxtI/AAAAAAAABN4/cGGmpEcfpyQdeDJMtUprIObWcOtF3oV6wCLcBGAsYHQ/s0/7.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="52" data-original-width="797" src="https://1.bp.blogspot.com/-xWCFQfW8t_0/YBL7SgWxxtI/AAAAAAAABN4/cGGmpEcfpyQdeDJMtUprIObWcOtF3oV6wCLcBGAsYHQ/s0/7.png"/></a></div>

16. Lakukan pengujian lagi dengan user yang sebelumnya tidak bisa.
    Dapat dilihat user baru ini sudah bisa mengupload file ke dalam folder, karena sudah terdaftar di dalam satu group yang sama.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-ikbI6q1iLig/YBL7TycbcMI/AAAAAAAABN8/Z38RlqOajjEHLaOr_-M4SA3SxYCppsmeQCLcBGAsYHQ/s0/31.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="550" data-original-width="1080" src="https://1.bp.blogspot.com/-ikbI6q1iLig/YBL7TycbcMI/AAAAAAAABN8/Z38RlqOajjEHLaOr_-M4SA3SxYCppsmeQCLcBGAsYHQ/s0/31.png"/></a></div>

* 
* 
* 
* 

Nahhh Mudah Bukan ...
Selamat Mencoba .....




