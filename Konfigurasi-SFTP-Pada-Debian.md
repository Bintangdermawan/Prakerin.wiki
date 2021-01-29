Assalamualaikum Warahmatullahi Wabarakatuh

Pada kesempatan kali ini saya akan membahas tentang konfigurasi SFTP pada debian. SFTP adalah subsistem SSH, yang berarti mendukung semua metode autentikasi SSH. Selain pembuatan dan penggunaan autentikasi password yang jadi lebih mudah, pembuatan SSH key untuk login SFTP tanpa password juga jauh lebih aman.SFTP merupakan kombinasi dari FTP dan SCP. SCP yang merupakan singkatan dari Secure Copy berfungsi untuk proses transfer data dengan menggunakan protokol SSH. Sehingga, proses upload dan download file website antara FTP server dan FTP client menjadi lebih aman karena koneksi yang terenkripsi. Berikut langkah-langkah konfigurasi SFTP pada debian:

1. Login terlebih dahulu

![](https://1.bp.blogspot.com/-mbTwolBoLJI/YBPNR4gARVI/AAAAAAAAAy4/8bfno6ZROak4reUpF_m--AW2iflEcvJEACLcBGAsYHQ/s320/Screenshot_1.png) 

2. Buat grup untuk sftp

![](https://1.bp.blogspot.com/-IaT1Ag04mF8/YBPNWKc_EzI/AAAAAAAAAzA/ujBTTvYEH9kMK64SbZL4zstWSMfssDPAgCLcBGAsYHQ/s320/Screenshot_15.png)

3. Buat dua user baru untuk di masukkan ke dalam grup

![](https://1.bp.blogspot.com/-hvvTYGvUT_0/YBPNYPTA6-I/AAAAAAAAAzE/ic5HuGaioSwBfckUDCOVsnsAYTJMtTU0ACLcBGAsYHQ/s320/Screenshot_16.png)

![](https://1.bp.blogspot.com/-s-ZSA5_kDr8/YBPNfohUUaI/AAAAAAAAAzI/-tMDUrnoodIPc_3S8QKuqHE6d38K7463ACLcBGAsYHQ/s320/Screenshot_17.png)

4. Masukkan user tadi ke dalam grup yang sudah di buat dengan perintah usermod -a -G namagrup nama user

![](https://1.bp.blogspot.com/-ZB2Q1Gb360I/YBPNhQKNvfI/AAAAAAAAAzM/ZKEintgWkhcCsvKerrg-IZSZTzy1QNV9wCLcBGAsYHQ/s320/Screenshot_18.png)

5. Kemudian cek apakah user sudah masuk kedalam grup atau belum dengan perintah cat /etc/group

![](https://1.bp.blogspot.com/-MNAYfY7_y5Y/YBPNjdolOkI/AAAAAAAAAzQ/qCWgv8-v4-Eq28bf287Xz9ANKPaVwf8lQCLcBGAsYHQ/s0/Screenshot_19.png)

6. Buat file directory untuk root file grup sftp,buat directory pada user directory yang kalian buat tadi

![](https://1.bp.blogspot.com/-4JbLduCkXQ8/YBPNmAWhd7I/AAAAAAAAAzY/ltgxRucpCVolZyGKfGd86jxXjIWqhWy-ACLcBGAsYHQ/s320/Screenshot_20.png)

7. Masuk ke directory yang tadi telah di buat file dan lihat apakah file berhasil di buat atau tidak

![](https://1.bp.blogspot.com/-Fn8pvxLza-c/YBPNuPOCcDI/AAAAAAAAAzg/OgYmM6tmY2w5yxHFEezHBkAjysuZwlPfQCLcBGAsYHQ/s320/Screenshot_21.png)

8. Ubah kepemilikan dari directory yang tadi dibuat dengan perintah chown namauser.namagrup nama filedirectory

![](https://1.bp.blogspot.com/-0s7vmDNyv8w/YBPNwZ9EcHI/AAAAAAAAAzo/Pxz-mPGXaF0SQqJQ_AFvNJkQzDi1qlvAACLcBGAsYHQ/s320/Screenshot_22.png)

9. Berikan permission pada direcotry tersebut agar hanya anggota dari group itu saja yang dapat merubah dan mengoprasikan directory tersebut,berikan permission denganperintah "chmod 775 namafile"

chmod 775 berarti -7 pada digit pertama mengartikan bahwa owner debirikan permission read,write dan excute -7 pada digit ke dua mengartikan bahwa suatu grup dan anggota nya deberikan permission read,write dan execute -5 pada digit ke tiga mengartikan bahwa suatu other atau user lain hanya mendapatkan permission read dan excute

![](https://1.bp.blogspot.com/-b7D_CF0QN5E/YBPN3I4uriI/AAAAAAAAAz4/ty8T4fEQz00ZeZGqeXMmjzCBy04bNR3aACLcBGAsYHQ/s320/Screenshot_23.png)

10. Copy lah file sshd_config menjadi sshd_config.backup dengan perintah cp /etc/ssh/sshd_config /etc/ssh/sshd_config.backup

![](https://1.bp.blogspot.com/-uvLuwrac8qE/YBPN92S7d2I/AAAAAAAAA0A/WDCE4YWVkIAffXeSpS-Snn6bY_dT-SBwgCLcBGAsYHQ/s320/Screenshot_24.png)

11. Buka file dari sshd_config tadi lalu tambahkan konfigurasi sebagai berikut: perintah nano /etc/ssh/sshd_config

![](https://1.bp.blogspot.com/-cwArR9ADtgw/YBPORf_mytI/AAAAAAAAA0Q/hxhaqmUvEJkPI9xXgcDhq-yshEtz2wOzQCLcBGAsYHQ/s320/Screenshot_25.png)

12. Restart sshd dengan perintah systemctl restart sshd

![](https://1.bp.blogspot.com/-hFiShVTFfH0/YBPOUVbGWQI/AAAAAAAAA0U/g29SE2kd2N4jXYAr62QgUf8sMeskqha9wCLcBGAsYHQ/s320/Screenshot_26.png)

13. Pilih file protocol SFTP lalu masukan ip server kalian login menggunakan user yang telah tadi dibuat dan yang telah di masukan ke dalam grup dan masuk ke direcotriy yang telah di buat tadi dan coba lah upload file disana

![](https://1.bp.blogspot.com/-dXhiQ5f5wp0/YBPOXa637gI/AAAAAAAAA0Y/sXYNYhzN1XQX8_jup198He16g9ZstV4rACLcBGAsYHQ/s320/Screenshot_27.png)

14. Cobalah login menggunakan user yang berbeda tetapi satu grup dengan yang tadi dibuat, lalu lakukan trasfer file dan berhasil

![](https://1.bp.blogspot.com/-HQD6e784Ix0/YBPOdA2tZCI/AAAAAAAAA0c/FxojoZhM12w7GZfvoI4pTk52Npj-OwHWgCLcBGAsYHQ/s320/Screenshot_28.png)

15. Untuk lebih memastikan lagi cek di server apakah file sudah terupload atau belum

![](https://1.bp.blogspot.com/--WWwU3g0hwo/YBPOlhfUdPI/AAAAAAAAA0o/DcqtuAS03FI8OVF-IY5GpE1A1Eqvcl3twCLcBGAsYHQ/s320/Screenshot_29.png)

16. Lalu kita uji coba dengan user yang tidak memasuki grup

![](https://1.bp.blogspot.com/-ZlF-O5ityBQ/YBPNT2ixdWI/AAAAAAAAAy8/Curkk2Fax9Uki6cNRRDmRmP7DBSv62i5gCLcBGAsYHQ/s320/Screenshot_12.png)



**Selamat Mencoba**