Assalamualaikum warahmatullahi wabarakatuh

Pada kesempatan kali ini saya akan menjelaskan cara menginstall apache webserver. Server HTTP Apache atau Server Web/WWW Apache adalah server web yang dapat dijalankan di banyak sistem operasi yang berguna untuk melayani dan memfungsikan situs web. Protokol yang digunakan untuk melayani fasilitas web/www ini menggunakan HTTP. Berikut langkah-langkah menginstall apache web server.

1. Login debian terlebih dahulu

![](https://1.bp.blogspot.com/-0MuGogyuAAQ/X_WpK9srZcI/AAAAAAAAArc/vOH0alMwEl0li_dY2T6wFotTpucOCu6BgCLcBGAsYHQ/s320/Screenshot_12.png)

2. Dan masukkan perintah : ping google.com untuk memastikan apakah jaringan telah tersambung atau belum

![](https://1.bp.blogspot.com/-tR6u3bWU30M/X_WlzO6bdNI/AAAAAAAAAqM/qQk7VtS9b_csXvg4A4yQSQJvngtJUVLQgCLcBGAsYHQ/s320/Screenshot_1.png)

3. Kemudian masukkan perintah : apt install apache2 -y untuk menginstall packet apache-nya dan tunggu sampai installasi selesai

![](https://1.bp.blogspot.com/-jMQC5X8U3n4/X_Ws2lnX4aI/AAAAAAAAAro/NUhTNuS8ZIko0Xw-9btYYV9wL1vhYLPwgCLcBGAsYHQ/s320/IMG-20210106-WA0000.jpg)

4. Setelah installasi selesai kita masukkan perintah systemctl status apache2 untuk mengecek status apakah sudah siap atau belum untuk melakukan koneksi

![](https://1.bp.blogspot.com/-Zpy5ZORqCUQ/X_Wl35EQ34I/AAAAAAAAAqQ/Mbjh6QcATE8TAtvLjtuy6eFXvP_osfqwgCLcBGAsYHQ/s320/Screenshot_2.png)

5. Kemudian bukalah browser lalu ketik alamat IP Server kalian, untuk memverifikasi bahwa semuanya berfungsi dengan benar. Dan lihat hasilnya jika seperti pada gambar di bawah maka kita akan dibawa ke halaman awal default apache

![](https://1.bp.blogspot.com/-WwSh1qn1IFw/X_Wl6upY99I/AAAAAAAAAqU/h1_pEqurZu4LJaCdB3gDmjcPKnWcFkViwCLcBGAsYHQ/s320/Screenshot_3.png)

6. Setelah itu masuk ke dalam folder apache dengan perintah : cd /etc/apache2, dan masukkan perintah : ls -lah untuk menampilkan seluruh file yang berada pada folder tersebut

![](https://1.bp.blogspot.com/-vzO7Mv_g5mc/X_WmB-XnL2I/AAAAAAAAAqY/VDN8YiLl-5MYTI1aiovIgkTQg9WKSVXeQCLcBGAsYHQ/s320/Screenshot_4.png)

7. Masuk juga ke dalam folder yang lainnya dengan perintah : cd sites-available dan gunakan perintah : ls -lah untuk menampilkan seluruh file yang ada di dalamnya

![](https://1.bp.blogspot.com/-bk_WlNrn3k4/X_WmD9u2mDI/AAAAAAAAAqg/IvFxNJTB20kf_F9-ASI-Wv6ev7j4x4BygCLcBGAsYHQ/s320/Screenshot_5.png)

8. Lalu masukkan perintah : less 000-default.conf untuk menampilkan file dari suatu perintah dalam halaman 000-default.conf

![](https://1.bp.blogspot.com/-xFXmbUg91Po/X_WmGJlVZOI/AAAAAAAAAqk/23VI5i-kaDY-3Gpi-gWPsyWyGtmc9dsDACLcBGAsYHQ/s320/Screenshot_6.png)

9. Dan masukkan perintah : less default-ssl.conf untuk menampilkan file dari suatu perintah dalam halaman default-ssl.conf

![](https://1.bp.blogspot.com/-qvMbR4JOeoc/X_WmI6evy3I/AAAAAAAAAqo/CFx7Wic9_70US1FyDmnTiyDreRzfDLIcACLcBGAsYHQ/s320/Screenshot_7.png)

10. Dan seperti ini tampilannya

![](https://1.bp.blogspot.com/-EMPQ-tzvwNQ/X_WmLihjSbI/AAAAAAAAAqw/NpUjdrvE9scohJpoOJyeGK_NhdlszC6fwCLcBGAsYHQ/s320/Screenshot_8.png)

11. Kita keluar dari folder sites-available dengan perintah : cd .. dan masukkan perintah : ls -lah untuk menampilkan seluruh file

![](https://1.bp.blogspot.com/-RE-m_OqVnG0/X_WmTJw6jDI/AAAAAAAAAq4/U8NmHSGsPHszwyvb4RpNMUCXwXQjKm40ACLcBGAsYHQ/s320/Screenshot_9.png)

12. Masuklah ke dalam folder sites-enbaled dengan menggunakan perintah : cd sites-enabled dan gunakan perintah : ls -lah untuk menampilkan seluruh file yang terdapat dalam folder tersebut

![](https://1.bp.blogspot.com/-uwzv0Gjqkts/X_WmWZOuhnI/AAAAAAAAArE/jSuhLNqNXT81yO4aL1RGH_KFAakcobZ9wCLcBGAsYHQ/s320/Screenshot_10.png)

13. Lihat isi file 000-default.conf dengan menggunakan perintah : cat 000-default.conf

![](https://1.bp.blogspot.com/-boOP9dFUK2I/X_Wmd0eDGPI/AAAAAAAAArI/_MJUkRH9gtEVwb0JuDGH1ZXhA4r3Q2hrQCLcBGAsYHQ/s320/Screenshot_11.png)


