# Stateless and Statefull Widget

**StatelessWidget** adalah class widget yang propertinya immutable, artinya nilainya tidak bisa diubah, sedangkan **StatefullWidget** nilainya dapat berubah-ubah.

Contoh **Stateless Widget**
```
class myApp extends StatelessWidget {
  const myApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(
          title: Text("My First App"),
        ),
        body: Center(child: Text("Hello World")),
      ),
    );
  }
}
```
Contoh **Statefull Widget**

```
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
```
Pada stateful widget terdapat method setState(){} yang memungkinkan melakukan perubahan saat aplikasi sedang berjalan. Dengan fungsi ini Stateful widget dapat digunakan untuk pembuatan aplikasi yang dinamis.

# Form
Selanjutnya kita akan belajar membuat form pada flutter, agar lebih rapi untuk tampilan halaman akan kita kelompokkan dalam sebuah folder tersendiri, dalam hal ini kita membuat folder dengan nama ui didalam folder lib.
```
import 'package:flutter/material.dart';

class ProdukForm extends StatefulWidget {
  const ProdukForm({Key? key}) : super(key: key);
  @override
  _ProdukFormState createState() => _ProdukFormState();
}

class _ProdukFormState extends State<ProdukForm> {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: SingleChildScrollView(
        child: Column(
          children: [
            TextField(
                decoration: const InputDecoration(labelText: "Kode Produk")),
            TextField(
                decoration: const InputDecoration(labelText: "Nama Produk")),
            TextField(decoration: const InputDecoration(labelText: "Harga")),
            ElevatedButton(onPressed: () {}, child: const Text('Simpan'))
          ],
        ),
      ),
    );
  }
}
```
# Extract Widget
Agar kode mudah dibaca dan dikembangkan, akan lebih baik jika widget-widget yang digunakan dipisahkan kedalam method/function tertentu, misalnya pada produk_form.dart terdapat widget seperti TextField dan Button, pada widget tersebut akan kita pisahkan kedalam method tersendiri didalam class, sehingga menjadi seperti berikut

```
class ProdukForm extends StatefulWidget {
  const ProdukForm({Key? key}) : super(key: key);
  @override
  _ProdukFormState createState() => _ProdukFormState();
}

class _ProdukFormState extends State<ProdukForm> {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: SingleChildScrollView(
        child: Column(
          children: [
            textBox(text: "Kode Produk"),
            textBox(text: "Nama Produk"),
            textBox(text: "Harga"),
            ElevatedButton(onPressed: () {}, child: const Text('Simpan'))
          ],
        ),
      ),
    );
  }
}

class textBox extends StatelessWidget {
  const textBox({super.key, required this.text});

  final String text;

  @override
  Widget build(BuildContext context) {
    return TextField(decoration: InputDecoration(labelText: text));
  }
}
```

# Save Value
Pertama, kita bisa menambahkan Controller agar kita dapat mengedit value text yang dimiliki.
```
// Tambahkan TextEditingController untuk setiap TextField
  final TextEditingController kodeController = TextEditingController();
  final TextEditingController namaController = TextEditingController();
  final TextEditingController hargaController = TextEditingController();
// Buat variabel untuk menyimpan hasil input
  String hasilInput = '';
```
Tambahkan 1 lagi parameter di textBox yang kita punya untuk controller
```
class textBox extends StatelessWidget {
  const textBox({super.key, required this.text, required this.controller});

  final String text;
  final TextEditingController controller;

  @override
  Widget build(BuildContext context) {
    return TextField(decoration: InputDecoration(labelText: text), controller: controller,);
  }
}
```
Untuk isi onPressed pada button yang kita punya dapat mengisikan :
```
onPressed: () {
                  // Perbarui hasilInput dengan nilai yang dimasukkan ke dalam TextField
                  setState(() {
                    hasilInput = 'Kode Produk: ${kodeController.text}\n' +
                        'Nama Produk: ${namaController.text}\n' +
                        'Harga: ${hargaController.text}';
                  });
                }
```

Kode lengkap nya : 
```
import 'package:flutter/material.dart';

class ProdukForm extends StatefulWidget {
  const ProdukForm({Key? key}) : super(key: key);
  @override
  _ProdukFormState createState() => _ProdukFormState();
}

class _ProdukFormState extends State<ProdukForm> {
  // Tambahkan TextEditingController untuk setiap TextField
  final TextEditingController kodeController = TextEditingController();
  final TextEditingController namaController = TextEditingController();
  final TextEditingController hargaController = TextEditingController();

  // Buat variabel untuk menyimpan hasil input
  String hasilInput = '';
  
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: SingleChildScrollView(
        child: Column(
          children: [
            textBox(text: "Kode Produk", controller: kodeController),
            textBox(text: "Nama Produk", controller: namaController),
            textBox(text: "Harga", controller: hargaController),
            ElevatedButton(
                onPressed: () {
                  // Perbarui hasilInput dengan nilai yang dimasukkan ke dalam TextField
                  setState(() {
                    hasilInput = 'Kode Produk: ${kodeController.text}\n' +
                        'Nama Produk: ${namaController.text}\n' +
                        'Harga: ${hargaController.text}';
                  });
                },
                child: const Text('Simpan')),
                Text(hasilInput)
          ],
        ),
      ),
    );
  }
}

class textBox extends StatelessWidget {
  const textBox({super.key, required this.text, required this.controller});

  final String text;
  final TextEditingController controller;

  @override
  Widget build(BuildContext context) {
    return TextField(decoration: InputDecoration(labelText: text), controller: controller,);
  }
}
```

# Tugas
Buatlah Aplikasi To-Do List Sederhana dengan fungsi bisa menyimpan list tugas dan bisa menghapus nya.

![Screenshot 2023-09-29 at 22 29 31](https://github.com/azzaaass/IT-PemrogramanMobile/assets/43565892/c0b7fc2f-790f-4482-83be-c1e0fbb56663)

