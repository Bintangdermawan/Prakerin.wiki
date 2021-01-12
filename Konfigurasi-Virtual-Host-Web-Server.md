Assalamualaikum Warahmatullahi Wabarakatuh

Materi ini merupakan materi lanjutan dari installasi apache yang sebelumnya.

1. Login terlebih dahulu

![](https://1.bp.blogspot.com/-Mc4xMqrPTWk/X_2QtQ4qJUI/AAAAAAAAAuQ/3dGi__GvsekxSLbGeNfFXjkwT4e4luKbQCLcBGAsYHQ/s320/Screenshot_1%2B%25282%2529.png)

2. Lalu masukkan perintah cd /var/www untuk masuk ke direktori /var/www dan perintah ls -lah untuk melihat file yang ada pada di rektori

![](https://1.bp.blogspot.com/-100IaMmWPG8/X_2N-mXGJnI/AAAAAAAAAr8/-r3HHAhdb_Q4bfvrISsoXpH4rmj0RHJkQCLcBGAsYHQ/s320/Screenshot_1.png)

3. Lalu masukkan perintah mkdir -p (nama file) untuk membuat file pada di rektori, disini saya membuat file seperti contoh di bawah ini

![](https://1.bp.blogspot.com/-Cy37GqWlJv8/X_2OQZYc7BI/AAAAAAAAAsE/TwjPLnjg3Yo1pgbbY1xQhqLtZKQqOiuPgCLcBGAsYHQ/s320/Screenshot_2.png)

![](https://1.bp.blogspot.com/-4aquPy4mJT0/X_2OS9cv0lI/AAAAAAAAAsI/1sOCTtmD5MMJ9W5ogIF3-hBZEAlATwFGACLcBGAsYHQ/s320/Screenshot_3.png)

4. Lalu masukkan perintah cd /etc/apache2 untuk masuk ke direktori /etc/apache2

![](https://1.bp.blogspot.com/-QYMBIwiwp-4/X_2OV1WSaVI/AAAAAAAAAsM/A2oIOcEqNioY7SJxJDswYhoMgGqaNhyKACLcBGAsYHQ/s320/Screenshot_4.png)

5. Lalu masukkan perintah cd sites-available untuk masuk ke direktori sites-available dan perintah ls -lah untuk melihat file yang ada pada di rektori

![](https://1.bp.blogspot.com/-7g1hM34e7g8/X_2OZJRiKsI/AAAAAAAAAsQ/Y4Ksa5nI3GYemTNetaFXkID7tcSvQPsowCLcBGAsYHQ/s320/Screenshot_5.png)

6. Lalu masukkan perintah cp 000-default.conf (namafile).conf seperti contoh di bawah

![](https://1.bp.blogspot.com/-lIwgP5v4gDc/X_2ObTLEfsI/AAAAAAAAAsU/3OMSg8nHcCcITPQ-obc2YwUHqDRX_Fq5gCLcBGAsYHQ/s320/Screenshot_6.png)

7. Lalu masukkan perintah nano (nama file).conf untuk mengedit file yang ada di rektori

![](https://1.bp.blogspot.com/-J0XsYId3vpY/X_2OhpEVIfI/AAAAAAAAAsY/CDBA8NIMOEMPwNBmf3qY2FGRTilvwWdsACLcBGAsYHQ/s320/Screenshot_7.png)

8. Kita ubah hak akses di rektori /var/www menjadi 655 dengan menggunakan perintah chmod -R 655 /var/www

![](https://1.bp.blogspot.com/-PQYYIKi9_ZE/X_2OjxDsN8I/AAAAAAAAAsg/XObq8nVqPJQjFKcb1Bfd3NYSEzmQnbGtgCLcBGAsYHQ/s320/Screenshot_8.png)

9. Lalu masukkan perintah cd (nama file) untuk masuk ke di rektori 

![](https://1.bp.blogspot.com/-8FBDzCCxjmM/X_2OsCpyaZI/AAAAAAAAAso/_3onphcjBqMYn79ghyt5nMe804J0ptFpQCLcBGAsYHQ/s320/Screenshot_9.png)

10. Lalu masukkan perintah touch (nama file).txt untuk membuat file kosong

![](https://1.bp.blogspot.com/-ftvZZQdwIQ0/X_2OupB4DGI/AAAAAAAAAss/q5kC_RsZx8Ek2qG2ZIr22XNuKc-O405eQCLcBGAsYHQ/s320/Screenshot_10.png)

11. Lalu masukkan perintah cd (nama file) untuk masuk ke di rektori 

![](https://1.bp.blogspot.com/-gAiBeMDDh9I/X_2OxzcRlqI/AAAAAAAAAs0/j44VMKVE7oIkFBmtgaX0Y_FN0n0tDhEEACLcBGAsYHQ/s320/Screenshot_11.png)

12. Lalu masukkan perintah nano (nama file).txt untuk mengedit teks

![](https://1.bp.blogspot.com/-agiON64hMho/X_2O0eY3xkI/AAAAAAAAAs8/kleO13xawNQAspTg1g2F8IEDR7Aq1RwKACLcBGAsYHQ/s320/Screenshot_12.png)

13. Lalu masuk ke perintah nano ports.conf untuk menambahkan virtual hostnya menjadi Listen 9001

![](https://1.bp.blogspot.com/-ufGG6ma4wOc/X_2O2iDP1LI/AAAAAAAAAtA/mAviTIyVb9go_FZBtmOPY1g9jymR_35_gCLcBGAsYHQ/s320/Screenshot_13.png)

14. Lalu masukkan perintah cd /var/www untuk masuk ke direktori /var/www

![](https://1.bp.blogspot.com/-AuobdVt779A/X_2O49-SzeI/AAAAAAAAAtE/WPlV4E6bws0aHA_Fh40TcOiwMdgLWJe1wCLcBGAsYHQ/s320/Screenshot_14.png)

15. Lalu masukkan perintah nano (nama file).conf untuk mengedit file yang ada di rektori

![](https://1.bp.blogspot.com/-96beSuIUhgY/X_2PAADlrpI/AAAAAAAAAtM/XsboTKtyXFQMhI7jOeCGmbePdRF8QTJCQCLcBGAsYHQ/s320/Screenshot_15.png)

16. Lalu masukkan perintah a2ensite (nama file).conf untuk mengaktifkan virtual host

![](https://1.bp.blogspot.com/-urZOSLV4b1Y/X_2PCouizhI/AAAAAAAAAtQ/EtEMCYj2hV4-Ut3OnbLFJvppCvJ8IPbHQCLcBGAsYHQ/s320/Screenshot_16.png)

17. Kemudian ketik systemctl restart apache2 untuk merestart 

![](https://1.bp.blogspot.com/-aQUZBNfhRCU/X_2PHo-PCyI/AAAAAAAAAtY/VpSU3vueQI8DZGYVXL5_PBupNCAnJLkSwCLcBGAsYHQ/s320/Screenshot_17.png)

18. Kemudian bukalah browser dan masukkan ip nya, lalu masuk ke file yang sudah dibuat

![](https://1.bp.blogspot.com/-uJanDZNk7-s/X_2PXbOxl-I/AAAAAAAAAto/SALdRx787F8TlPNxkw8fKihwrSZX7TolwCLcBGAsYHQ/s320/Screenshot_18.png)

Maka tampilannya akan seperti ini

![](https://1.bp.blogspot.com/-BNDhmcua6zQ/X_2PeCTKVKI/AAAAAAAAAtw/rFOo-GFr-GYFYG_QXHY1DMAhyaUg4s9GACLcBGAsYHQ/s320/Screenshot_20.png)

19. Lalu tambahkan tab pada browser dan masukkan kembali ipnya dan tambahkan host 9001, lalu masuk ke file yang sudah dibuat

![](https://1.bp.blogspot.com/-dV29b_-OP3c/X_2PbMEvQOI/AAAAAAAAAts/R13jdQT4x_UOovffu6MtuVAa-4_wWKQPACLcBGAsYHQ/s320/Screenshot_19.png)

Maka tampilannya akan seperti ini

![](https://1.bp.blogspot.com/-URnIhjvfxRI/X_2PrqEBiCI/AAAAAAAAAt8/_Z4P0sGvJZswsPEmG3xfffvN5brKFDCEwCLcBGAsYHQ/s320/Screenshot_21.png)