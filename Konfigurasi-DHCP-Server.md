Assalamualaikum warahmatullahi wabarakatuh

Pada kesempatan kali ini saya akan menjelaskan konfigurasi dhcp server debian 9.5. DHCP (Dynamic Host Configuration Protokol) adalah protokol yang berbasis arsitektur client atau server yang di pakai untuk mempermudah pengalokasian ip address pada suatu jaringan. Jaringan lokal yang tidak mempunyai ip address secara manual hal ini sungguh merepotkan. Berikut langkah-langkah konfigurasi DHCP server.

1. Login terlebih dahulu ke debian masing-masing

![](https://1.bp.blogspot.com/-AObqyeaLBZ8/X_HO3aJW2zI/AAAAAAAAApw/HQ5tJlVxqggeBChDf5NcDzxkW8ofPHFSwCLcBGAsYHQ/s320/Screenshot_1%2B%25282%2529.png)

2. Masuk ke nano /etc/apt/sources.list untuk memasukkan repository lokal

![](https://1.bp.blogspot.com/-elrGweLD27s/X_HR3Wm__bI/AAAAAAAAAp8/VeVTSaZh-ys1qPqZk5-lO2dVXiYiL_amQCLcBGAsYHQ/s320/Screenshot_7.png)

3. Ketik apt-get update untuk mengupdate paket

![](https://1.bp.blogspot.com/-14RQF1Dss-4/X4BLgBFEbrI/AAAAAAAAAjs/nU2DLf1PJAQy36_kz1lkMPYTrHukNA4-wCLcBGAsYHQ/s320/Screenshot_4.png)

4. Ketik cd /etc/dhcp untuk memindahkan direktori dan untuk edit file dhcpd.conf

![](https://1.bp.blogspot.com/-ZpAeMD8c5kU/X4BMlCekedI/AAAAAAAAAj8/xUCvxrkh1KMAsLndfwqr8T-PvHBMvKS0ACLcBGAsYHQ/s320/Screenshot_6.png)

5. Ketik nano dhcpd.conf, kemudian scroll ke bawah pada bagian slightly hilangkan tanda # dari bagian subnet sampai }. Lalu edit netmask dan lainnya

![](https://1.bp.blogspot.com/-_srcm9TQA2M/X4BNmOPL1zI/AAAAAAAAAkE/sFg0rdODFeQdPVXwTgdT4ZMOfHuXDIsmQCLcBGAsYHQ/s320/Screenshot_17.png)

6. Ketik perintah nano /etc/default/isc-dhcp-server untuk mengedit file tambahkan enp0s8 pada bagian kutip di interfaceIPv4

![](https://1.bp.blogspot.com/-atKt4YMJFCk/X4BOh613IYI/AAAAAAAAAkQ/GxlOO0TRX10CKVOYNYRuG5P3Pkwpx98-ACLcBGAsYHQ/s320/Screenshot_18.png)

7. Ketik nano /etc/network/interfaces kemudian ubah IP address dan lainya

![](https://1.bp.blogspot.com/-4IsUgHSpEQ0/X4BPRv465gI/AAAAAAAAAkc/9yleGCiDI-gF1lxPkhvkBLXLnb34dhjYACLcBGAsYHQ/s320/Screenshot_19.png)

8. Ketik /etc/init.d/networking restart untuk merestart network, jika sudah restart maka lakukan reboot

![](https://1.bp.blogspot.com/-DmGR0N-6Cck/X4BQF0R5FzI/AAAAAAAAAks/NXqQlWf-HagYJoCTAJI8svq0Ijww7RVWgCLcBGAsYHQ/s320/Screenshot_21.png)

9. Ketik nano /etc/resolv.conf, lalu edit nameserver dan tambahkan search

![](https://1.bp.blogspot.com/-tSPKmlFjnUs/X4BQ9o9PRLI/AAAAAAAAAk0/baaa7TFRY90nHfwnOCt9gJWuViUOP_s2QCLcBGAsYHQ/s0/Screenshot_22.png)

10. Ketik systemctl restart isc-dhcp-server

![](https://1.bp.blogspot.com/-nQkxcgD8JtE/X4BSHhuUJiI/AAAAAAAAAlE/7v6e5aaMd7Aih9qbVkpVWo3ord81GErMwCLcBGAsYHQ/s320/Screenshot_13.png)

11. Sebelum pengujain setting adapternya terlebih dahulu

![](https://1.bp.blogspot.com/-wdSKz3TwlE8/X4BSpoQTwhI/AAAAAAAAAlQ/WjYzkkZFX6IVeqAiNg1q1P4kXlergtoDQCLcBGAsYHQ/s320/Screenshot_15.png)

12. Bisa di lihat hasilnya IP DHCP telah di terima client

![](https://1.bp.blogspot.com/-k_Szm0Lg5pc/X4BTa7J4tfI/AAAAAAAAAlk/ZiWQ3WGujxY9zdXiYMntZcCmp9wr2vU0QCLcBGAsYHQ/s320/Screenshot_23.png)

Seperti itulah langkah-langkah konfigurasi DHCP server. Sampai jumpa di materi berikutnya!!
