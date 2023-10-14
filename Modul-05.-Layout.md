# Apa itu layout
Adalah tata letak yang digunakan untuk mengatur seluruh element pada aplikasi. Layout merupakan bagian yang penting dalam perancangan UI yang baik.

## Layout dalam flutter
Inti dalam flutter adalah widget. Semua layout yang digunakan pada flutter juga merupakan widget. Lihatlah contoh layout 1 berikut :

![image](https://github.com/azzaaass/IT-PemrogramanMobile/assets/114791455/f3372d54-b9b7-47ad-994b-9c03694288b9)

Pada contoh layout diatas terdapat 3 buah icon yang memiliki text dibawahnya. Icon ini berjajar secara horizontal dan memiliki gap (_jarak_) antar icon. Sekarang lihatlah visualisasi dalam widget penyusunya dalam bentuk tree.

![image](https://github.com/azzaaass/IT-PemrogramanMobile/assets/114791455/a7c49450-d088-4d53-aebb-aa9664cc259e)

* **Container** = adalah widget yang dapat membungkus widget lain didalamnya. Container biasanya digunakan untuk mengatur warna, tinggi dan element styling dasar lainya.
* **Column** = Widget layout yang dapat membungkus banyak widget secara vertikal (kebawah)
* **Row** = Widget layout yang dapat membungkus banyak widget secara horizontal (kesamping)
* **Text** = Widget untuk menampilkan string
* **Icon** = Widget yang digunakan untuk menampilkan icon

Contoh lain layout (2) :
![image](https://github.com/azzaaass/IT-PemrogramanMobile/assets/114791455/22a97343-a52e-4a65-bffe-7f7e926673ca)

## Percobaan membuat layout dengan bottom navbar
Copy kode berikut untuk membuat bottom navbar secara otomatis
`````dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: BottomNavigationBarExample(),
    );
  }
} 

class BottomNavigationBarExample extends StatefulWidget {
  const BottomNavigationBarExample({super.key});

  @override
  State<BottomNavigationBarExample> createState() =>
      _BottomNavigationBarExampleState();
}

class _BottomNavigationBarExampleState
    extends State<BottomNavigationBarExample> {
      
  int _selectedIndex = 0;
  static const TextStyle optionStyle =
      TextStyle(fontSize: 30, fontWeight: FontWeight.bold);
  static const List<Widget> _widgetOptions = <Widget>[
    Text(
      'Index 0: Home',
      style: optionStyle,
    ),
    Text(
      'Index 1: Business',
      style: optionStyle,
    ),
    Text(
      'Index 2: School',
      style: optionStyle,
    ),
    Text(
      'Index 3: None',
      style: optionStyle,
    ),
  ];

  void _onItemTapped(int index) {
    setState(() {
      _selectedIndex = index;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('BottomNavigationBar Sample'),
      ),
      body: Center(
        child: _widgetOptions.elementAt(_selectedIndex),
      ),
      bottomNavigationBar: BottomNavigationBar(
        items: const <BottomNavigationBarItem>[
          BottomNavigationBarItem(
            icon: Icon(Icons.home),
            label: 'Home',
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.business),
            label: 'Business',
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.school),
            label: 'School',
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.no_encryption),
            label: 'none',
          ),
        ],
        currentIndex: _selectedIndex,
        selectedItemColor: Colors.amber[800],
        unselectedItemColor: Colors.grey,
        onTap: _onItemTapped,
      ),
    );
  }
}
`````

Lakukan percobaan contoh layout 2 dengan asprak


# Tugas Rumah
* Buatlah aplikasi yang memiliki 3 halaman dan wajib berisi Listview, Card, Column, Row.
* Setiap halaman minimal berisi 20 widget non-layout *(Text, Image, Icon ...)
* Boleh menyertakan link design figma (menjadi nilai plus)

Contoh :

<img src="https://github.com/azzaaass/IT-PemrogramanMobile/assets/114791455/64a9ace6-e82b-46f1-bf5c-8ce12761a828" width="70px" </img>

![WhatsApp Image 2023-10-14 at 10 23 01_c1fbb843](https://github.com/azzaaass/IT-PemrogramanMobile/assets/114791455/439d3bc3-389a-406d-83eb-b23a6251b0de)

![WhatsApp Image 2023-10-14 at 10 23 01_ce7c04ea](https://github.com/azzaaass/IT-PemrogramanMobile/assets/114791455/7eb06a5f-caff-4ad7-a6cd-7e4a2edb8b25)

Refrensi : https://docs.flutter.dev/ui/layout/tutorial