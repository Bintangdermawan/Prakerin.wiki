**Assalamualaikum Warahmatullahi Wabarakatuh**

Kali ini saya akan menjelaskan tentang LIMIT dan ORDEY BY clause. LIMIT clause digunakan untuk menampilkan isi data pada field berdasarkan urutan/posisi, sedangkan ORDER BY clause digunakan untuk mengurutkan isi data pada field dari kecil-besar ataupun sebaliknya. Agar lebih jelas kita akan melakukan praktek sebagai berikut :

1. LIMIT 2

Command = select * from nama_table LIMIT 2;

Command akan menampilkan isi data 2 teratas/pertama pada table.

![](https://1.bp.blogspot.com/-Kvd7H67Mhoo/YElPtUV-t2I/AAAAAAAAA8Y/pzRcbVNQaj492vQpaofQMy4nIAD1bB0xgCLcBGAsYHQ/s320/Screenshot_1.png)

2. LIMIT 4

Command = select * from nama_table LIMIT 4;

Command akan menampilkan isi data 4 teratas pada table.

![](https://1.bp.blogspot.com/-lEE68dLcKeM/YElQAeU_3LI/AAAAAAAAA8s/as6bLAA2gQwSdPZM3dlxNLEu6xMGibogACLcBGAsYHQ/s320/Screenshot_2.png)

3. Order By Clause

Command = select * from nama_table ORDER BY nama_field;

Command akan mengurutkan isi data pada field berdasarkan nama yang abjad awalnya dari A-Z. Untuk mengurutkan isi data dari yang besar-kecil 

![](https://1.bp.blogspot.com/-tOp-F1BVEIs/YElQC0jGm8I/AAAAAAAAA80/99l7HhUN450vE2VM7AIoglZFggIRX4D3QCLcBGAsYHQ/s320/Screenshot_3.png)


Command = select * from nama_table ORDER BY nama_field DESC;

Command akan mengurutkan isi data pada field berdasarkan nama yang abjad awalnya dari Z-A.

![](https://1.bp.blogspot.com/-WgeZZDasCVk/YElQFUQD40I/AAAAAAAAA88/p_nzhHVEt6EM0ktv_JHcbY6Ue2CKZSonQCLcBGAsYHQ/s320/Screenshot_4.png)

**Selamat Mencoba**