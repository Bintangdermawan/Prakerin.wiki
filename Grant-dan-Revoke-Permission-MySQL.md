**Assalamualaikum Warahmatullahi Wabarakatuh**

Pada kesempatan kali ini saya akan membahas tentang Grant dam Revoke Permission pada MySQL. Apa itu Grant permission? Itu merupakan command/perintah yang digunakan untuk memberi/menambahkan hak akses pada user untuk melakukan konfigurasi pada database di MySQL. Sedangkan Revoke permission kebalikan dari Grant permission, command ini digunakan untuk menghapus/mencabut hak akses yang dimiliki user.

Dalam permission MySQL ada beberapa jenis tipe permission, yaitu :

ALL PRIVILEGES = memberi pengguna MySQL suatu akses penuh (create,select,delete,dll)

CREATE = memberi pengguna MySQL hak akses untuk membuat database ataupun table.

DROP = memberi pengguna MySQL hak akses untuk menghapus database ataupun table.

DELETE = memberi pengguna MySQL hak akses untuk menghapus baris/data pada table.

INSERT = memberi pengguna MySQL hak akses untuk menyisipkan/menginput data pada table.

SELECT = memberi pengguna MySQL hak akses untuk menampilkan seluruh isi dari database dan table.

UPDATE = memberi pengguna MySQL hak akses untuk memperbarui data pada table.

GRANT OPTION = memberi pengguna MySQL hak akses untuk memberikan izin atau menghapus privilese pengguna lainnya.

**PENGUJIAN**

1. Login ke MySQL menggunakan user root.

Command : mysql -u root -p

![](https://1.bp.blogspot.com/-6Fw634_Wk5U/YD9_lNZ9k_I/AAAAAAAAA6k/nkapNluI68oWVuC7W0XKYGQyJss7EdJZQCLcBGAsYHQ/s320/Screenshot_1.png)

2. Masuk ke Database MySQL.

Command : use mysql

![](https://1.bp.blogspot.com/-ZrvEC9MYUl4/YD9_oNej1zI/AAAAAAAAA6o/beAPpQtHspIpEtyOL1vnZ93BiMgdeVRrwCLcBGAsYHQ/s0/Screenshot_2.png)

3. Buat user baru pada MySQL.

Command : create user 'newuser'@'localhost' identified by 'password';

![](https://1.bp.blogspot.com/-HtPmc2Si9_I/YD9_rCmggDI/AAAAAAAAA6s/Pt1DnR0tw_AMNSXPcPSqohaSaqyEvvalACLcBGAsYHQ/s320/Screenshot_3.png)

4. Beri hak akses pada user yang telah dibuat.

Command : grant tipe_permission on * . * to 'newuser'@'localhost';

![](https://1.bp.blogspot.com/-piIKvTvAIJ8/YD9_tTaNLYI/AAAAAAAAA6w/lhKPJfNotP0hapW-_7tOgVzIkYGCryoAwCLcBGAsYHQ/s320/Screenshot_4.png)

5. Setelah memberi hak akses untuk user baru, selalu pastikan untuk memuat ulang semua privilese.

Command : flush privileges;

![](https://1.bp.blogspot.com/-nr6ASZ1CGew/YD-ArxqJ4GI/AAAAAAAAA7E/7eJ76cXSqmIw1c2WsNqnL34oj9eoInIbQCLcBGAsYHQ/s0/Screenshot_5.png)

6. Keluar dari user root dan Login menggunakan user yang telah dibuat.

![](https://1.bp.blogspot.com/-wdFRryWtE6s/YD-At0ipq2I/AAAAAAAAA7I/xIvAginb22UhXWDh_kkxYKJ5dAFJx3ntwCLcBGAsYHQ/s320/Screenshot_6.png)

7. Buat Database .

Command : Create database nama;

![](https://1.bp.blogspot.com/-xu4uY0Pxy2E/YD-AwQ-_GnI/AAAAAAAAA7M/koHnyOCVxB8Os3UA4hX0_PVLYDEF9n-WwCLcBGAsYHQ/s320/Screenshot_7.png)

8. Masuk ke Database yang dibuat.

Command : use database

![](https://1.bp.blogspot.com/-ZMgPTjcX6l4/YD-AzcAw8hI/AAAAAAAAA7Q/Th-gacmfOw8buJbvDtckEXSMHZ8Ry73uACLcBGAsYHQ/s0/Screenshot_8.png)

9. Buat table dan field yang sudah di rancang.

![](https://1.bp.blogspot.com/-yZkBMPg-um4/YD-Blw1wK6I/AAAAAAAAA7k/pvy8fbLOMlM7V9NdoYYRbEC3dOxLs_-BACLcBGAsYHQ/s320/Screenshot_9.png)

10. nput data ke field pada table.

![](https://1.bp.blogspot.com/-JsAPYKhrkkg/YD-BntxerNI/AAAAAAAAA7o/SdeTX7QMOrUEjNe9CXJPz1KuLG05a7hHgCLcBGAsYHQ/s320/Screenshot_10.png)

11. Tampilkan isi table tersebut

![](https://1.bp.blogspot.com/-fG8SbNdBqYo/YD-BsvFjjFI/AAAAAAAAA7s/nzSkiuapF1koSVl7gMaE7eXWH4LKdR4ZwCLcBGAsYHQ/s320/Screenshot_11.png)

12. Hapus baris/data pada table.

![](https://1.bp.blogspot.com/-N1t0BlE1gKc/YD-Bv4vq1RI/AAAAAAAAA7w/ScPla9F4M7gr-e2Gu75fdv6PQpHkhM2mgCLcBGAsYHQ/s320/Screenshot_12.png)

13. Menambahkan field pada table.

![](https://1.bp.blogspot.com/-oAQcu3jN1QM/YD-CfLZaaEI/AAAAAAAAA8E/8qTU9TiI1RQboJ6dj8a4t_XPTIEB4SQSgCLcBGAsYHQ/s320/Screenshot_13.png)

14. Memperbarui data pada field.

![](https://1.bp.blogspot.com/-HtDUXk8s_VA/YD-ChDbOXCI/AAAAAAAAA8I/gUzXz5dE0rYUgnLFTLNRTx4J94s0AgmAgCLcBGAsYHQ/s320/Screenshot_14.png)


**Selamat Mencoba**

