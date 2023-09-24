## Folder Flutter
![image](https://github.com/azzaaass/IT-PemrogramanMobile/assets/114791455/a1b0f010-57a0-4cb7-b1b7-a7edaaaf0c57)

Saat pertama kali melakukan create project flutter, secara default file dan folder yang ada akan tampak seperti gambar diatas.
* `android` berisi source code untuk aplikasi android
* `ios` berisi source code untuk aplikasi IOS
* `lib` berisi source code dart, **Disini nantinya akan dilakukan penulisan code**
* `test` berisi source code dart untuk testing aplikasi
* `.gitignore` adalah file `Git`
* `.metadata` file yang berisi metadata project yang akan digenerate otomatis
* `.packages` file yang berisi alamat path package yang dibuat oleh pub
* `pubspac.yaml` file yang berisi informasi tentang project dan library yang dibutuhkan

Saat dijalankan tampilan awal akan berbentuk seperti ini

<img src="https://github.com/azzaaass/IT-PemrogramanMobile/assets/114791455/8c643dee-0f61-42e3-b62b-411b1f7f3723" width="200">

Bagian atas yang memiliki tampilan **Flutter Demo Home Page** disebut _Appbar_. Sedangkan bagian bawahnya yang berwarna putih disebut _Body_.
Kadua Komponen ini masuk kedalam Widget [Material App](https://api.flutter.dev/flutter/material/MaterialApp-class.html).

Perlu diketahui bahwa flutter tersesun atas widget, sehingga seluruh komponen yang ada dalam flutter seperti button, text maupun image adalah suatu widget.

## Widget
Didalam flutter, widget dapat dikelompokan menjadi dua, yaitu stateful dan stateles.
Contoh stateless widget

```` dart
class MyTextWidget extends StatelessWidget {
  final String text;

  MyTextWidget(this.text);

  @override
  Widget build(BuildContext context) {
    return Text(text);
  }
}
````

## Row

## Column