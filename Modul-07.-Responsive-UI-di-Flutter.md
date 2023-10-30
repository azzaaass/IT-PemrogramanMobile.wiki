# Apa yang dimaksud dengan Desain Responsif?
Desain Responsif adalah pendekatan yang menyarankan bahwa desain dan pengembangan harus beradaptasi atau "merespons" terhadap ukuran layar pengguna, orientasi perangkat, dan platform, dengan harapan dapat mencapai antarmuka pengguna yang lancar yang memenuhi kebutuhan pengguna dan memberikan pengalaman yang mulus.

Ketika aplikasi Flutter responsif, widget menyesuaikan berdasarkan ukuran layar yang ditampilkan, dan secara terprogram berubah berdasarkan seperangkat aturan yang diberikan ke platform rendering.

Flutter menyediakan seperangkat widget dan konstruksi untuk mencapai responsivitas dalam aplikasi Anda, dimulai dari widget **MediaQuery**.

# Using the MediaQuery Widget
Widget MediaQuery tersedia ketika Anda ingin menanyakan ukuran layar aplikasi Anda pada tingkat tinggi, dan dapat memberikan informasi yang lebih rinci tentang preferensi tata letak pengguna.

Jika Anda ingin mendapatkan ukuran media saat ini (misalnya, jendela yang berisi aplikasi Anda), Anda dapat membaca properti ukuran dari MediaQueryData yang dikembalikan oleh MediaQuery.of.

Meminta media saat ini menggunakan MediaQuery.of akan menyebabkan widget Anda membangun ulang secara otomatis kapan pun MediaQueryData berubah (misalnya, jika pengguna memutar perangkat mereka, atau meregangkan jendela yang berisi).

# Contoh penggunaan MediaQuery untuk mengubah tampilan elemen UI lainnya, misalnya, mengubah ukuran teks berdasarkan lebar layar perangkat:
```
import 'package:flutter/material.dart';

void main() => runApp(MyApp());

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: MyHomePage(),
    );
  }
}

class MyHomePage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    final mediaQuery = MediaQuery.of(context);
    final screenWidth = mediaQuery.size.width;

    double fontSize = screenWidth < 600 ? 20.0 : 30.0;

    return Scaffold(
      appBar: AppBar(
        title: Text('Text Size Responsive Example'),
      ),
      body: Center(
        child: Text(
          'Ukuran teks berubah berdasarkan lebar layar',
          style: TextStyle(fontSize: fontSize),
        ),
      ),
    );
  }
}
Dalam contoh di atas, kami menggunakan MediaQuery untuk mendapatkan lebar layar perangkat saat ini (screenWidth). Kemudian, kami menentukan ukuran teks berdasarkan lebar layar. Jika lebar layar kurang dari 600 piksel, ukuran teks adalah 20.0, dan jika lebih besar, ukuran teks adalah 30.0. Ini adalah salah satu contoh responsif yang sederhana di mana ukuran teks diubah berdasarkan lebar layar perangkat. Anda dapat mengganti nilai-nilai ini sesuai dengan kebutuhan desain UI Anda.

```
# Extracting MediaQueryData
```
// ignore_for_file: prefer_const_constructors
// ignore_for_file: prefer_const_literals_to_create_immutables

import 'package:flutter/material.dart';

void main() => runApp(SampleApp());

class SampleApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      home: Scaffold(
        body: TestMediaQueryWidget()
      ),
    );
  }
}

class TestMediaQueryWidget extends StatelessWidget {
  
  @override
  Widget build(BuildContext context) {

    // TODO: Step #1: Extract the MediaQueryData from MediaQuery.of

    return Stack(
      children: [
        HorizontalSizeIndicator(/* TODO: Step #2: populate the mediaQueryData param */),
        VerticalSizeIndicator(/* TODO: Step #2: populate the mediaQueryData param */)
      ]
    );
  }
}

class HorizontalSizeIndicator extends StatelessWidget {
  
  final MediaQueryData mediaQueryData;

  const HorizontalSizeIndicator({ Key? key, required this.mediaQueryData }): super(key: key);

  @override
  Widget build(BuildContext context) {
    
    // TODO: Step #3 - get the height and width out of the mediaQueryData.size
    var height = 0;
    var width = 0;

    return Stack(
      children: [
        Positioned(
          top: height / 2,
          left: -6,
          child: const Icon(
            Icons.west,
            color: Colors.green,
            size: 80
          )
        ),
        Positioned(
          top: height / 2,
          right: -6,
          child: const Icon(
            Icons.east,
            color: Colors.green,
            size: 80
          )
        ),
        Positioned(
          top: (height / 2) + 36,
          left: 0,
          right: 0,
          child: Container(
            height: 8,
            color: Colors.green,
            margin: const EdgeInsets.only(left: 12, right: 12)
          )
        ),
        Align(
          alignment: Alignment.centerLeft,
          child: Container(
            margin: const EdgeInsets.only(left: 50, bottom: 30),
            child: Text('$width',
                        style: const TextStyle(fontSize: 60, color: Colors.green))
          )
        )
      ]
    );
  }
}

class VerticalSizeIndicator extends StatelessWidget {
  
  final MediaQueryData mediaQueryData;

  const VerticalSizeIndicator({ Key? key, required this.mediaQueryData }): super(key: key);

  @override
  Widget build(BuildContext context) {

    // TODO: Step #4 - get the height only out of the mediaQueryData.size
    var height = 0;
    
    return Stack(
      children: [
        const Positioned(
          top: -6,
          right: 24,
          child: Icon(
            Icons.north,
            color: Colors.red,
            size: 80
          ) 
        ),
        const Positioned(
          bottom: -6,
          right: 24,
          child: Icon(
            Icons.south,
            color: Colors.red,
            size: 80
          ) 
        ),
        Align(
          alignment: Alignment.centerRight,
          child: Container(
            width: 8,
            color: Colors.red,
            margin: const EdgeInsets.only(top: 12, bottom: 12, right: 60)
          ),
        ),
        Align(
          alignment: Alignment.topRight,
          child: Transform.rotate(
            angle: -1.55,
            child: Container(
              margin: const EdgeInsets.only(bottom: 30, right: 100),
              child: Text('$height', 
                          style: const TextStyle(fontSize: 60, color: Colors.red))
            )
          )
        )
      ]
    );
  }
}
```
Pada kode di atas cari TODO di widget khusus **TestMediaQueryWidget** yang dibuat untuk Anda, dan masukkan yang berikut ini:
```// Step #1: Put this code in the build() method
// of the TestMediaQueryWidget

MediaQueryData data = MediaQuery.of(context);
```

Ini mengekstrak MediaQueryData yang berisi informasi tentang lebar dan tinggi jendela saat ini, serta informasi lain yang berguna seperti orientasi.

Sekarang, masukkan objek MediaQueryData ke dalam masing-masing widget indikator HorizontalSizeIndicator dan VerticalSizeIndicator dengan mengisi properti MediaQueryData:

```
// Step #2: populate the mediaQueryData property for the indicator widgets,

// first, to the HorizontalSizeIndicator widget:
HorizontalSizeIndicator(mediaQueryData: data),

// then to the VerticalSizeIndicator widget:
VerticalSizeIndicator(mediaQueryData: data)
```
Setelah MediaQueryData dimasukkan ke dalam widget ini, tarik informasi ukuran darinya.

Buka widget HorizontalSizeIndicator, dan di dalam metode pembuatannya, tarik lebar dan tinggi dari MediaQueryData yang disediakan yang tersimpan di properti MediaQueryData, dan simpan di variabel lokal lebar dan tinggi:
```
// Step #3: extract both width and height from the 
// MediaQueryData.size property, and assign them
// to these local variables

var height = 0; // extract the height
var width = 0; // extract the width
```

Lakukan hal yang sama pada widget VerticalSizeIndicator di dalam metode pembuatannya, tetapi yang satu ini hanya membutuhkan ketinggian:
```
// Step #4: extract the height on from the 
// MediaQueryData.size property, and assign it
// to this local variable
var height = 0; // extract the height;
```

Silakan tekan Run pada DartPad untuk menjalankan kode, lalu ubah ukuran jendela UI Output ke kanan dari kedua sisi dengan menyeret dari kontrol pembagi, sehingga Anda dapat melihat bahwa, segera setelah Anda mengubah ukuran jendela yang berisi, widget Anda dijadwalkan untuk dibuat ulang, sehingga menyebabkan MediaQuery.of untuk ditanyakan, mengambil nilai lebar dan tinggi jendela yang berisi saat mengubah dimensi dan menjaga agar widget Anda tetap mutakhir.

Anda akan melihat beberapa widget keren yang mewakili panah yang menunjukkan ukuran jendela yang berisi Output UI, dan secara real-time, saat Anda mengubah ukurannya, Anda akan melihat nilainya berubah. Cukup rapi!

![s1-1](https://github.com/azzaaass/IT-PemrogramanMobile/assets/43565892/b5c8f11e-3a4c-4902-8dd0-d13267c68f76)

# Tugas
Bukalah projek kemarin, lakukan debug di browser (chrome). Buatlah tampilan aplikasi tersebut menjadi responsive.
* Lakukan pengetesan dengan menarik ukuran browser ± 20 cm secara horizontal.
* Kemudian ulangi langkat tersebut namun dengan arah vertikal.
* Pastikan tampilan tetap rapi.
