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

Perlu diketahui bahwa **flutter tersesun atas widget**, sehingga seluruh komponen yang ada dalam flutter seperti button, text maupun image adalah suatu `widget`.
<!--
## Widget
Didalam flutter, widget dapat dikelompokan menjadi dua, yaitu *stateful* dan *stateles*.

**Contoh *stateless widget***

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
Stateless widget adalah widget yang tidak mengalami perubahan kondisi (*tidak ada yang berubah*). Contohnya suatu title atau button yang memiliki bentuk yang sama ketika program berjalan.

**Contoh *stateful widget***
````dart
class CounterWidget extends StatefulWidget {
  @override
  _CounterWidgetState createState() => _CounterWidgetState();
}

class _CounterWidgetState extends State<CounterWidget> {
  int _counter = 0;

  void _incrementCounter() {
    setState(() {
      _counter++;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      children: <Widget>[
        Text('Counter: $_counter'),
        RaisedButton(
          onPressed: _incrementCounter,
          child: Text('Increment'),
        ),
      ],
    );
  }
}
````
Pada stateful widget terdapat method `setState(){}` yang memungkinkan melakukan perubahan saat aplikasi sedang berjalan. Dengan fungsi ini Stateful widget dapat digunakan untuk pembuatan aplikasi yang dinamis.

-->

## Hello world
````dart
void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Flutter Demo',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.deepPurple),
        useMaterial3: true,
      ),
      home: const MyHomePage(),
    );
  }
}

class MyHomePage extends StatelessWidget {
  const MyHomePage({super.key});
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("Aplikasi Hello World"),),
      body: Center(child: Text("Hello world")),
    );
  }
}
````
*Link penjelasan [scaffold](https://chat.openai.com/share/6f641310-b6ef-4323-a2b0-dcb795c2b0e9)

<img src="https://github.com/azzaaass/IT-PemrogramanMobile/assets/114791455/c9e82c66-3eab-494a-99bc-2bc310574acb" width="200">

## Column
Pada umumnya setiap widget yang ada pada flutter hanya dapat memiliki **satu child**. lantas bagaimana jika ingin membuat banyak komponen dalam baris vertikal atau horizontal? diperlukan **Column** atau **Row**

Namun sebelum belajar cara menggunakan **column** diperlukan pemahaman tentang `child` dan `childern`.

#### Child
```` dart
Container(
  child: Text('Hello, Flutter!'),
)
````
**Child** (tunggal) adalah cara menambahkan sebuah **widget** kedalam **widget lainya (parent)**. Beberapa contoh widget yang memiliki child adalah Container dan center.

#### Children
```` dart
Row(
  children: <Widget>[
    Text('Item 1'),
    Text('Item 2'),
    Text('Item 3'),
  ],
)
````
**Children (jamak)** adalah cara menambahkan banyak **widget** kedalam **widget lainya (parent)**.

Setelah memahami konsep `child` dan `children` seharusnya dapat diketahui bahwa **Column/Row** termasuk widget yang memiliki `children`. Karena dalam sebuah kolom pasti memiliki banyak komponen.

Percobaan membuat Column
```` dart
Column(
  children: <Widget>[
    Text('Item 1'),
    Text('Item 2'),
    Text('Item 3'),
  ],
)
````
<img src="https://github.com/azzaaass/IT-PemrogramanMobile/assets/114791455/c15414b5-8087-4882-8717-09fddfeb8855" width="200">

*Link penjelasan [column](https://youtu.be/jckqXR5CrPI)

## Row
Sama halnya seperti **column** untuk membuat **row** cukup mengganti syntaxnya sebagai berikut :
```` dart
Row(
  children: <Widget>[
    Text('Item 1'),
    Text('Item 2'),
    Text('Item 3'),
  ],
)
````

<img src="https://github.com/azzaaass/IT-PemrogramanMobile/assets/114791455/c1f69667-507e-4eb0-8cde-c63138062f4b" width="200">

*Link penjelasan [row](https://api.flutter.dev/flutter/widgets/Row-class.html)

## Tugas
Buatlah biografi singkat tentang diri sendiri yang setidaknya berisi 6 column dan 2 row.

Contoh
```` plain text
1. Nama : Alexander Yanto
2. Kelas : IT 0102
3. NIM : 1202210000
4. Alamat : Bojonegoro
5. Jenis kelamin : Non biner
6. Alasan keluar telkom : Gaada
````

**Petunjuk Pengumpulan !**
1. Screenshots bagian kode penting berserta penjelasanya.
1. Screenshots tampilan aplikasi boleh menggunakan browser/emulator.
1. Pengumpulan di elearning dengan format PDF