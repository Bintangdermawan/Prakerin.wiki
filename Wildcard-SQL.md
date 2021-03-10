**Assalamualaikum Warahmatullahi Wabarakatuh**

Kali ini saya akan menjelaskan tentang Wildcard SQL, karakter Wildcard digunakan untuk menggantikan satu atau lebih karakter. Karakter wildcard digunakan dengan operator SQL LIKE. Operator LIKE digunakan dalam klausa WHERE untuk mencari pola tertentu dalam field.

Karakter Wildcard ada 2 yaitu sebagai berikut :

% (Percent) = Digunakan untuk mencari/mencocokan 1 atau lebih karakter pada data di field.

_ (Underscore) = Digunakan untuk mencari/mencocokan 1 karakter pada data di field.

Agar lebih mudah dipahami, langsung dipraktekan langsung sebagai berikut :

1. Select * from nama_table where field LIKE 'XXX%';. -> Mencari isi data yang 3 karakter depan nya memiliki nilai XXX.

Contoh diatas, command akan menampilkan isi data pada field Gaji yang karakter pertama nya memiliki nilai 4.

![](https://1.bp.blogspot.com/-x0KzKa2_Qmc/YElSs-GzTqI/AAAAAAAAA9M/Uffs7yoYb5cokfzvADncZ36PDT-Df1CMwCLcBGAsYHQ/s320/Screenshot_5.png)

2. Select * from nama_table where field LIKE '%XXX'; -> Mencari isi data yang 3 karakter paling belakang nya memiliki nilai XXX

Contoh diatas, command akan menampilkan isi data pada field Gaji yang karakter paling belakangnya memiliki nilai 4.

![](https://1.bp.blogspot.com/-tvqtDMp3acM/YElSvbySnAI/AAAAAAAAA9Q/hTbCHnCOKbYyN2O9TPk98i0zhBBMZ_jIgCLcBGAsYHQ/s0/Screenshot_6.png)

3. Select * from nama_table where field LIKE '%XXX%'; -> Mencari isi data yang memiliki nilai XXX disemua posisi.

Contoh diatas, command akan menampilkan isi data pada field Gaji yang memiliki nilai 4 diposisi manapun.

Kesimpulan nya karakter % bisa digunakan untuk mencari isi data pada field tanpa harus memasukan isi data yang dicari secara spesifik, jika kalian mencari isi data namun lupa isi data tersebut secara spesifik kalian bisa menggunakan karakter % ini.

![](https://1.bp.blogspot.com/-8AUIob_J_BI/YElSyIfZeZI/AAAAAAAAA9U/xuepj3pdy5YhEbA4HnBK7mvQLmGM858OACLcBGAsYHQ/s320/Screenshot_7.png)

4. Select * from nama_table where field LIKE 'XXX____'; -> Mencari isi data yang memiliki total 7 karakter dimana karakter 1 - 3 memiliki nilai XXX.

Contoh diatas, command akan menampilkan isi data pada field Gaji yang memiliki total 7 karakter dimana karakter 1 - 4 memiliki nilai 3400.

![](https://1.bp.blogspot.com/-ZezorkrlRD0/YElS2nauIQI/AAAAAAAAA9Y/9f4FQflDKbIOIXnwGRwK9qDHZZG-Cm5HQCLcBGAsYHQ/s320/Screenshot_8.png)

5. Select * from nama_table where field LIKE '____XXX'; -> Mencari isi data yang memiliki total 7 karakter dimana karakter 5 - 7 memiliki nilai XXX.

Contoh diatas, command akan menampilkan isi data pada field Gaji yang memiliki total 7 karakter dimana karakter 2 - 7 memiliki nilai 100000.

![](https://1.bp.blogspot.com/-ie4FcEA2Dyk/YElUlok-jyI/AAAAAAAAA9o/Jip74Bu_QGAVfhA2FYgyGHYN6iKFNpVJgCLcBGAsYHQ/s320/Screenshot_9.png)

**Selamat Mencoba**