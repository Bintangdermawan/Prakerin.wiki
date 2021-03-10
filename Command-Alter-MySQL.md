**Assalamualaikum Warahmatullahi Wabarakatuh**

Kali ini saya akan menjelaskan command ALTER pada MySQL. Command ALTER digunakan untuk merubah atau memodifikasi tabel yang sudah ada atau sebelumnya pernah kita buat, baik itu menambahkan kolom baru, modifikasi kolom ataupun menghapus kolom. Singkatnya, ALTER TABLE ini digunakan untuk merubah struktur sebuah table.

1. Menambahkan field pada table

Command : alter table nama_table add nama_field tipedata(value range) NOT NULL/NULL;

![](https://1.bp.blogspot.com/-MpcmBQgxnO4/YElVVv660AI/AAAAAAAAA9w/A0dVdh4FLPgX-Ny34XnxQ1Pbx_NwjJZIACLcBGAsYHQ/s320/Screenshot_10.png)

2. Mengubah nama field pada table

Command : alter table nama_table change nama_field nama_field_baru tipedata(value);

![](https://1.bp.blogspot.com/-buHnVSQ379U/YElVYNaS5wI/AAAAAAAAA90/NwtK5ssmOUMdk4UCWovDwtCDcH8P4IDeQCLcBGAsYHQ/s320/Screenshot_11.png)

3. Memodifikasi tipe data pada field

Command : alter table nama_table nama_field tipedata_baru(value);

![](https://1.bp.blogspot.com/-7ebzOs7M1vM/YElVfe-OjZI/AAAAAAAAA98/TaGLR8ID2-s7l_J3vE_eQyrjPIkZv-SewCLcBGAsYHQ/s320/Screenshot_13.png)

4. Menghapus field pada table

Command : alter table nama_table drop nama_field;

![](https://1.bp.blogspot.com/-G_CoEqesxEc/YElVamh6KLI/AAAAAAAAA94/7wu4tFeYxvk9mDwu0ibjwmak-qtMSFUPwCLcBGAsYHQ/s320/Screenshot_12.png)

5. Menambahkan field pada table sesuai fengan penempatan

Command : alter table nama_table add nama_field tipedata(value) NOT NULL/NULL after nama_table;

![](https://1.bp.blogspot.com/-PwJrwpmU1lk/YElVpoTXRgI/AAAAAAAAA-E/ZAhNr2TLmJcrl5wJk4rdONd_enh1-xtfgCLcBGAsYHQ/s320/Screenshot_14.png)

**Selamat Mencoba**