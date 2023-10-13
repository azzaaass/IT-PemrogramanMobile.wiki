# Apa itu layout
Adalah tata letak yang digunakan untuk mengatur seluruh element pada aplikasi. Layout merupakan bagian yang penting dalam perancangan UI yang baik.

## Layout dalam flutter
Inti dalam flutter adalah widget. Semua layout yang digunakan pada flutter juga merupakan widget. Lihatlah contoh layout berikut :

![image](https://github.com/azzaaass/IT-PemrogramanMobile/assets/114791455/f3372d54-b9b7-47ad-994b-9c03694288b9)

Pada contoh layout diatas terdapat 3 buah icon yang memiliki text dibawahnya. Icon ini berjajar secara horizontal dan memiliki gap (_jarak_) antar icon. Sekarang lihatlah visualisasi dalam widget penyusunya dalam bentuk tree.

![image](https://github.com/azzaaass/IT-PemrogramanMobile/assets/114791455/a7c49450-d088-4d53-aebb-aa9664cc259e)

* **Container** = adalah widget yang dapat membungkus widget lain didalamnya. Container biasanya digunakan untuk mengatur warna, tinggi dan element styling dasar lainya.
* **Column** = Widget layout yang dapat membungkus banyak widget secara vertikal (kebawah)
* **Row** = Widget layout yang dapat membungkus banyak widget secara horizontal (kesamping)
* **Text** = Widget untuk menampilkan string
* **Icon** = Widget yang digunakan untuk menampilkan icon
