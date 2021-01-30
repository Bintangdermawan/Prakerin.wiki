Assalamualaikum Warahmatullahi Wabarakatuh

Pada kesempatan kali ini saya akan memberikan penjelasan tentang permission yang ada pada debian,permission bertujuan untuk memberikan access pada user hal apa saja yang boleh di lakukan pada suatu directory atau file sehingga user lain tidak dapat berbuat sesukanya pada suatu file atau directory.

pada sebuah file terdapat tiga kelas yaitu sebagai berikut

* owner = user yang memiliki suatu file atau directory
* grup = subuah tempat dari beberapa user untuk menjadi satu
* other = merupakan user yang bukan owner dan bukan user yang tergabung pada grup

Terdapat dua tipe file yaitu

-(d) : menandakan jenis file adalah directory -(-) : menandakan bukan jenis file directory

jenis jenis permission terdapat tiga jenis permission berikut

-(r) : read merupakan permision agar user daoar membaca file -(w) : write merupakan permision agar user dapat mengubah/memodifikasi file -(x) : execute merupakan permission agar user dapat menjalakan file -(-) : berarti file tidak memiliki permission

lihatlah gambar di bawah ini untuk lebih memahami

![](https://github.com/Muhammadgandy/prakerin/raw/main/unnamed.jpg)

metode untuk menentukan permission

Terdapat dua metode untuk menentukan permission

* Metode numbering
* Metode symbol

**METODE NUMBERING**

Metode angka digunakan untuk mnenentukan permission dengan angka

-(0) : melambangkan tanpa permission -(1) : melambangkan permission read -(2) : melambangkan permission write -(4) : melambangkan permission execute

Jika ingin menuliskan permission tinggal ditambahkan contoh

* Jika kalian ingin memberikan permission read berarti 1+0+0=1 jika diterjemahkan r--
* Jika kalian ingin memberikan permission write berarti 0+2+0=2 jika diterjemahkan -w-
* Jika kalian ingin memberikan permission execute berarti 0+0+4=4 jika diterjemahkan --x
* Jika kalian ingin memberikan permission read dan write berarti 1+2+0=3 jika diterjemahkan rw-
* Jika kalian ingin memberikan permission read dan excute berarti 1+0+4=5 jika diterjemahkan r-x
* Jika kalian ingin memberikan permission write dan excute berarti 0+2+4=6 jika diterjemahkan -wx
* Jika kalian ingin memberikan permission read,write dan excute berarti 1+2+4=7jika diterjemahkan rwx

lihatlah gambar di bawah

![](https://github.com/Muhammadgandy/prakerin/raw/main/46%20acc.jpg)

Contoh chmod 764 berarti: -digit pertama 7 : permission read,write dan excute untuk owner -digit kedua 6 : permission write dan excute untuk grup -digit ketiga 4 : permission excute untuk other

lihatlah gambar di bawah ini untuk memahaminya

![](https://github.com/Muhammadgandy/prakerin/raw/main/unnamed2.png)

**METODE SYMBOL**

Symbol untuk operation -(+) : symbol untuk menambahkan permission -(-) : symbol untuk mengurangi permission -(=) : symbol untuk menambah permission dan menimpa permission yang sebelumnya

symbol untuk tingkatan -(u) : symbol untuk owner -(g) : symbol untuk grup -(o) : symbol untuk other -(a) : symbol untuk semua (owner,grup dan other)

Contoh chmodnya

* Chmod u+w untuk menambahkan permission write pada owner
* Chmod g-w untuk mengurangi permission write pada grup
* Chmod o+r untuk menabahkan permission raed pada other
* Chmod a=rwx untuk menabahkan permission read,write dan excute pada semua dan menimpa permission sebelumnya

Pengujian pada debian CHMOD

1.Buatlah sebuah directory dan lihatlah permissionnya. Permision nya adalah drwxr-xr-x jika di artikan menjadi

(d) : file type nya adalah dirctory
(rwx) : perizinan untuk owner read,write dan execute
(r-x) : perizinan untuk grup read dan execute
(r-x) : perizinan untuk other read dan execute

![](https://1.bp.blogspot.com/-HQSlhl0yvSI/YBUQOm6E3tI/AAAAAAAAA1A/jUS7x64GcPMFPNJCtshheYGatgol6OIlwCLcBGAsYHQ/s320/Screenshot_2.png)

2. Masuk ke direktori yang sudah dibuat tadi dan buatlah file baru

![](https://1.bp.blogspot.com/-8-SVcqreLpw/YBUQSXenFKI/AAAAAAAAA1E/E8d86sSL5pEyxeeemeEeuhI2gp_4tr00QCLcBGAsYHQ/s320/Screenshot_3.png)

3. Gunakan user kedua dan masuk ke direktori yang sudah di buat tadi

![](https://1.bp.blogspot.com/-DaIs5qd6xCM/YBUQVBj-WiI/AAAAAAAAA1I/ZWQ8xvJZoboEKWO-NzkGM3VD37vG9JOnQCLcBGAsYHQ/s320/Screenshot_4.png)

4. Buatlah sebuah file baru, bisa di lihat permission denied karena permission untuk other hanya read dan excute

![](https://1.bp.blogspot.com/-sP4EwYb5h9M/YBUQbSnJMpI/AAAAAAAAA1Q/FgyqPoIYDbU2QxjfMky1WlaKSOtRwexRQCLcBGAsYHQ/s320/Screenshot_5.png)

5. Gunakan lagi user pertama yang tadi membuat ke directory lalu berikan permission write untuk other

![](https://1.bp.blogspot.com/-5wS61wHtElo/YBUQdizDALI/AAAAAAAAA1U/7rtAirXCQgAOkgNl6yibhULzHxZ849LqACLcBGAsYHQ/s320/Screenshot_6.png)

6. Lalu gunakan chmod -R 757 nama file

![](https://1.bp.blogspot.com/-9nMHa0t5a5w/YBUQjuweisI/AAAAAAAAA1k/UlwL_pBx_ecVk_JkAos_fJvFE7FSM9MVgCLcBGAsYHQ/s320/Screenshot_8.png)

7. Gunakan user kedua lagi, masuk ke directory yang sudah di chmod lalu buatlah file baru

![](https://1.bp.blogspot.com/-p1P_HNCG1fQ/YBUQq61-2wI/AAAAAAAAA1o/YeALVv281r4MfrlM8oOsdgpkuCSvhC-SgCLcBGAsYHQ/s320/Screenshot_9.png)

8. Bisa dilihat file sudah bisa dibuat itu dikarenakan tadi kita sudah memberikan permission write untuk other

![](https://1.bp.blogspot.com/--XrJmE1KVqI/YBUQtGmQfxI/AAAAAAAAA1s/AC4bAh_sDeUjFa_JQiioTBKKXTQ9t5psQCLcBGAsYHQ/s320/Screenshot_10.png)

9. Selanjutnya coba ubah file yang di buat oleh user pertama, lalu masuk ke nano training.txt

![](https://1.bp.blogspot.com/-1nVAa-ac3H0/YBUQv5eeC7I/AAAAAAAAA10/f8k9Gxfl8ekFYD18w1DUUNXYp7jmzpIYgCLcBGAsYHQ/s320/Screenshot_11.png)

10. Gunakan lagi user pertama yang membuat filenya dan berikan permission pada file tersebut

![](https://1.bp.blogspot.com/-9cMgaO_EEeo/YBUQzQ6cjtI/AAAAAAAAA18/ZlWaXi00k7E82WZtOwVHwnDgHC88riWDgCLcBGAsYHQ/s320/Screenshot_12.png)

11. Cobalah berikan permission menggunakan metode symbol

![](https://1.bp.blogspot.com/-Bb1yVBfSeOk/YBUQ-QzjdvI/AAAAAAAAA2E/cVtWe8dr0kI90ishwEWlo_X9zYB1gsmWwCLcBGAsYHQ/s320/Screenshot_13.png)

12. Masuk ke user kedua lalu cobalah ubah lah file nya

![](https://1.bp.blogspot.com/--z_dSOJ8I_8/YBURDZR1ObI/AAAAAAAAA2Q/WMCde9wwIAgBZVusFQ2Ka2ShXxFuZX4IACLcBGAsYHQ/s320/Screenshot_14.png)

13. Lalu masuk ke nano training.txt lagi

![](https://1.bp.blogspot.com/-ZgIt5zHCDcE/YBURGbLXvNI/AAAAAAAAA2U/MqFCbpZzMh4mU_oqqIvfoNR1Wy3uwcq1QCLcBGAsYHQ/s320/Screenshot_15.png)

14. Setelah itu lakukan pengecekan menggunakan perintah cat nama file

![](https://1.bp.blogspot.com/-M2LYzmW2QEM/YBURKXXc3-I/AAAAAAAAA2Y/28I9WiHL78It3yDtGgPzUSc-jPSWM9sewCLcBGAsYHQ/s320/Screenshot_16.png)

**CHGRP PERMISSION**

CHGRP merupakan perintah untuk mengubah kepemilikan grup file

1.Buat lah suatu directory, bisa di lihat gambar di bawah permission nya adalah drwxr-xr-x root root jika di artikan menjadi

-d : menandakan file directory -rwx : permission untuk owner read,write dan execute -r-x : permission untuk grup read dan execute -r-x : permission untuk other read dan execute root pertama : menandakan pemilik file adalah root, root kedua : menandakan pemilik grup file adalah root

![](https://1.bp.blogspot.com/-uvwZEWedMLo/YBUbPH1pc6I/AAAAAAAAA2s/HO_7W6NhlQ8VOr3aTzQF0pF_8yV3V632wCLcBGAsYHQ/s320/Screenshot_1.png)

2. Buat sebuah grup

![](https://1.bp.blogspot.com/-S7HDNo8Hv-k/YBUbS9Zs25I/AAAAAAAAA2w/9I37QnJZIBgMBAiqUBJMZA6Q4Swj-pU3QCLcBGAsYHQ/s320/Screenshot_2.png)

3. Buat 2 user untuk di masukkan ke dalam grup

![](https://1.bp.blogspot.com/-E-bMRYcN7ZE/YBUbUqxlVbI/AAAAAAAAA20/lZLu8hWrP_covKSU6DA3mliAAe7-mF1CACLcBGAsYHQ/s320/Screenshot_3.png)

![](https://1.bp.blogspot.com/-05BMjPxa_Ik/YBUbWzb3P6I/AAAAAAAAA24/xveSbNt1qPYq2tRGU_t8nY3sG-mLNDzTgCLcBGAsYHQ/s320/Screenshot_4.png)

4. Masukkan ke dalam grup 

![](https://1.bp.blogspot.com/-Q15-hWn19_w/YBUcEMW2hjI/AAAAAAAAA3M/_sy0gcHleU4ah7lqh5k6Wwc42fXnthVwwCLcBGAsYHQ/s320/Screenshot_5.png)

5. Kemudian cek apakah usernya sudah masuk ke dalam grup atau belum

![](https://1.bp.blogspot.com/-iGECR9Znwic/YBUcGO9H26I/AAAAAAAAA3Q/dBwIwilNrNUxAx5CBNCinh27EmavsJh6gCLcBGAsYHQ/s320/Screenshot_6.png)

6. Ubahlah kepemilikan grup directori dengan perintah chgrp

![](https://1.bp.blogspot.com/-1hvduHuzaP0/YBUcI1gwRvI/AAAAAAAAA3U/k67gYJZqTN8jsRxQen7T_ISjveNgeWThwCLcBGAsYHQ/s320/Screenshot_7.png)

8. Pindahlah ke user yang sudah di buat tadi setelah itu masuk ke directory yang sudah di buat dan coba lah untuk membuat file di sana

![](https://1.bp.blogspot.com/-0nvJBay0gJg/YBUcK-mP-ZI/AAAAAAAAA3Y/vYMcOFshYX8CjoUI5_6h48uZowgwOH9jACLcBGAsYHQ/s320/Screenshot_8.png)

9. Ganti lagi user nya menjadi user pemilik directory untuk memberikan permission

![](https://1.bp.blogspot.com/-KHDCpoYkaoA/YBUdnMUxrDI/AAAAAAAAA3o/86JY9hbVpNUfEt-Vt16FZg23G8dWEBc9gCLcBGAsYHQ/s320/Screenshot_9.png)

10. Kembali lagi ke user yang ada di grup lalu cobalah untuk membuat file

![](https://1.bp.blogspot.com/-o9ifLUTXUXQ/YBUdp16gDuI/AAAAAAAAA3s/Eod3skIb5SMIBt1nVwmmE8YSO5iCk0UvwCLcBGAsYHQ/s320/Screenshot_10.png)

![](https://1.bp.blogspot.com/-NNFagIsDMN4/YBUdsuR_aBI/AAAAAAAAA3w/Gr9nL-8LOVkpNdB9bJjyw3D6ch86RW88wCLcBGAsYHQ/s320/Screenshot_11.png)

11. Coba buat file dengan user lain yang tidak termasuk ke dalam grup bisa di lihat permission denied itu di karena permission tidak di izinkan

![](https://1.bp.blogspot.com/-mIYMArH_P8I/YBUdwPr714I/AAAAAAAAA30/pEYVf0EnOokLJdRrio0gRY4GFA-MJhbZwCLcBGAsYHQ/s320/Screenshot_12.png)

**CHOWN PERMISSION**

Chown merupakan perintah untuk mengubah kepemilikan dari directory

1. Gunakan user yang bukan pemilik dari suatu folder, bisa di lihat kepemilikannya root

![](https://1.bp.blogspot.com/-NDN1XKZXcY0/YBUfoG800qI/AAAAAAAAA4I/7LJs6jlz0P4EPYlQ_QDxEpo-OX0w1OWGQCLcBGAsYHQ/s320/Screenshot_13.png)

2. Coba ubah kepemilikan nya dengan chown bisa dilihat permission chown tidak bisa dilakukan itu dikarena kan user yang saya gunakan bukan user pemilik dari directory tersebut

![](https://1.bp.blogspot.com/-7eWSXMFKqNw/YBUfqWRpk6I/AAAAAAAAA4M/jM-KOWRJ7ToJxG3dZT-bkPdgYn0Nq0jogCLcBGAsYHQ/s320/Screenshot_14.png)

3. Gunakan user yang memiliki kepemilikan directory lalu ubah kepemilikan nya menjadi user yang di inginkan, bisa dilihat kepemilikan nya sudah di ubah

![](https://1.bp.blogspot.com/-HkNxLKHtqqw/YBUfsiOOadI/AAAAAAAAA4Q/6DZuhQRPT8s5WZ6pk9BPkeV0eQfCkcW5gCLcBGAsYHQ/s320/Screenshot_15.png)

4. Selanjutnya tes menggunakan user yang tadi kepimilikannya di ubah lalu lakukan perintah chmod lagi

![](https://1.bp.blogspot.com/-UAXk1AxZX8U/YBUfu-_ru3I/AAAAAAAAA4U/0HcPNt5frCEEQxrvd-IqdakZRurLySd8gCLcBGAsYHQ/s320/Screenshot_16.png)

**SELAMAT MENCOBA**