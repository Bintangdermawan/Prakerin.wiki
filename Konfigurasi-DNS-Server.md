Assalamualaikum Warahmatullahi Wabarakatuh

Pada Materi kali ini saya akan membahas DNS server pada sebuah linux. DNS adalah sebuah sistem yang menghubungkan uniform URL dengan IP address. Normalnya, untuk mengakses internet, kalian perlu menuliskan alamat IP sebuah website. Tapi, dengan adanya DNS ini, kita bisa meringkas dengan menggantikan IP menjadi nama domain saja. 

Fungsi DNS
1. Meminta informasi IP sebuah website berdasarkan nama domain.
2. Meminta informasi URL sebuah website berdasarkan IP Address yang dimasukkan.

Berikut langkah-langkah konfigurasi DNS server pada linux:

1. Login terlebih dahulu

![](https://1.bp.blogspot.com/-LVXyyXOC0-w/YBOG7SaNfLI/AAAAAAAAAwQ/MlPUVh1tAk8fmONxXlM8EOKA-VZ6sr7OgCLcBGAsYHQ/s320/Screenshot_1.png)

2. Update repository

![](https://1.bp.blogspot.com/-PqX89itnL-8/YBOG-kbKbUI/AAAAAAAAAwU/AEbrwBMzpQYEMadm8Ra_mZcmuWnyVEmNgCLcBGAsYHQ/s320/Screenshot_2.png)

3. Install bind9 terlebih dulu, dengan perintah "apt-get install bind9"

![](https://1.bp.blogspot.com/-5r47cxLg1Mw/YBOHA0VHkDI/AAAAAAAAAwY/sLspqpzcaLQoFpRnJwnafaapcWeJTfvJQCLcBGAsYHQ/s320/Screenshot_3.png)

4. Kalian install juga net-tools, dengan perintah "apt-get install net-tools"

![](https://1.bp.blogspot.com/-UcwwNLnpr8c/YBOHPrQng5I/AAAAAAAAAwg/GEAuGjX9NwowC0YgUnC9jaxvlVcaQTJjQCLcBGAsYHQ/s320/Screenshot_4.png)

5. Kalian tambahkan IP enp0s8 untuk internal network, dengan perintah "nano /etc/network/interfaces"

![](https://1.bp.blogspot.com/-1NG0e6drG1c/YBOHY-Zc_cI/AAAAAAAAAwk/KGvP-u1MXcoGhK5s0UMk-esspGZ8bMMSQCLcBGAsYHQ/s320/Screenshot_5.png)

6. Kalian restart network terlebih dulu, dengan perintah "/etc/init.d/networking restart"

![](https://1.bp.blogspot.com/-kFZC946U6NY/YBOHjPGkDaI/AAAAAAAAAws/XyW7B_BRljg2gCmdhEVVFhLq2X-4jvuuACLcBGAsYHQ/s320/Screenshot_6.png)

7. Kalian masuk ke dalam konfigurasi bind, dengan perintah "cd /etc/bind" lalu "ls"

![](https://1.bp.blogspot.com/-y0pSgPew7zw/YBOHqW12xfI/AAAAAAAAAw0/izjv4CoIQBcfGjZi_PndnvIVchApi6aogCLcBGAsYHQ/s320/Screenshot_7.png)

8. Kalian copy dari db lokal ke db kalian, dengan perintah "cp db.local db.bintang.com"

![](https://1.bp.blogspot.com/-raW8vPJdego/YBOHuxR1SwI/AAAAAAAAAw4/XAod3JlyknklPwyLRY5A0iVxJ-kNrBYmQCLcBGAsYHQ/s320/Screenshot_8.png)

9. Kalian copy lagi dari db 127 ke dalam db 192, dengan perintahh "cp db.127 db.192"

![](https://1.bp.blogspot.com/-Up_zYsjpukk/YBOH_WXMo5I/AAAAAAAAAxE/ybL4MULhjmwsqnynOgQb49XD4gN_dHLSgCLcBGAsYHQ/s320/Screenshot_9.png)

10. Kalian masuk ke dalam default-zones, dengan perintah " nano named.conf.default-zones" dam di sini kalian membuat 2 zone baru

![](https://1.bp.blogspot.com/-MvX-J9Vfihc/YBOIB0dUw5I/AAAAAAAAAxI/u0qEQ9sfP1UVApioq7KIuQ_SKukm2asVwCLcBGAsYHQ/s320/Screenshot_10.png)

11. Kalian ubah host beserta IP ( IP yang digunakan di dalam enp0s8 ), dengan perintah "nano /etc/hosts"

![](https://1.bp.blogspot.com/-X9v794E6z9Q/YBOIFJFqSvI/AAAAAAAAAxM/rfp_jx9DT2YF2W2ff6Ef2UDxZ-DcDcaWgCLcBGAsYHQ/s320/Screenshot_11.png)

12. Kalian ubah menjadi nama domain kalian, dengan perintah "nano db.192"

![](https://1.bp.blogspot.com/-Ky76j1j1b5w/YBOIHLHHPpI/AAAAAAAAAxQ/EK4U7tNFNdQyOqSyOtucjFK6KA7ZXgY7wCLcBGAsYHQ/s320/Screenshot_12.png)

13. Kalian ubah menjadi nama domain kalian, dengan perintah "nano db.bintang.com"

![](https://1.bp.blogspot.com/-X8CzAUwy_2g/YBOIOw5QGaI/AAAAAAAAAxU/4yMYqZ7mlSUNKr97yMSgWLHIvlqtETY7ACLcBGAsYHQ/s320/Screenshot_13.png)

14. Tambah nama domain kalian, dengan perintah "nano /etc/resolv.conf"

![](https://1.bp.blogspot.com/-wTtO3cPmzrU/YBOIQv_-ooI/AAAAAAAAAxY/EQMx_bzifBkbq1K8EkWRpsHycjpl_dx8wCLcBGAsYHQ/s320/Screenshot_14.png)

15. Setelah itu kalian restart bind9 kalian, dengan perintah "/etc/init/d/bind9 restart"

![](https://1.bp.blogspot.com/-JP9ANrzvXhQ/YBOITWjroTI/AAAAAAAAAxg/3DuAoTS9k4QxLFf0FeVFjguIEb5JnIVugCLcBGAsYHQ/s320/Screenshot_15.png)

16. Kemudian kalian lihat apakah DNS sudah aktif apa belum, dengan perintah "netstat -tulpen"

![](https://1.bp.blogspot.com/-S3IcDpvZFrc/YBOIY1ULGpI/AAAAAAAAAxs/U8g9fkMiDV4-yWoLkCkZmZ10lSLFb6CUQCLcBGAsYHQ/s320/Screenshot_16.png)

17. Kalian lihat, apakah nama domain tersebut sudah terhubung ke dalam IP apa tidak, dengan perintah "nslookup (domain)"

![](https://1.bp.blogspot.com/-5-4h77bnw6s/YBOIlyag0dI/AAAAAAAAAx4/JyyszfMzwSkOMQWdZ_raYF8oJ1ajkakXgCLcBGAsYHQ/s320/Screenshot_17.png)

18. Kalian lihat juga, apakah di dalam IP address terdapat domain name atau tidak. kalian bisa ketikkan dengan perintah "nslookup (IP)"

![](https://1.bp.blogspot.com/-rCWKTOA6itI/YBOIoQ6O9JI/AAAAAAAAAx8/kj1aVIn8WEY9ocgungbZ5Q2JBxbbQ1BzACLcBGAsYHQ/s320/Screenshot_18.png)



**Selamat Mencoba**