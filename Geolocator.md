# Geolocator
Merupakan cara untuk mendapatkan suatu titik koordinat. berikut merupakan proses awal untuk menjalankan geolocator
1. Buat project baru pada flutter
2. Jalankan perintah berikut pada terminal 'flutter pub add geolocator'
3. buat class baru dengan statefulWidget
4. Tambahkan permisson untuk mengakses GPS
## Code untuk menambahkan permission
```` dart
Future<void> checkLocationPermission() async {
    LocationPermission permission;
    permission = await Geolocator.requestPermission();
    Position position = await Geolocator.getCurrentPosition(
        desiredAccuracy: LocationAccuracy.high);
    print(position);
  }
````

5. Membuat fungsi untuk mendapatkan lokasi sekarang
```` dart

  Future<void> getLocation() async {
    setState(() {
      isLoading = true;
    });

    try {
      Position position = await Geolocator.getCurrentPosition(
        desiredAccuracy: LocationAccuracy.high,
      );

      setState(() {
        isLoading = false;
      });

      latitude = position.latitude;
      longitude = position.longitude;
    } catch (e) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(
          content: Text("Error: $e"),
        ),
      );
    }
  }
````

# Berikut kode secara lengkap

```` dart
import 'package:flutter/material.dart';
import 'package:geolocator/geolocator.dart';

void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Geolocator Example',
      home: MyHomePage(),
    );
  }
}

class MyHomePage extends StatefulWidget {
  @override
  _MyHomePageState createState() => _MyHomePageState();
}

class _MyHomePageState extends State<MyHomePage> {
  bool isLoading = false;
  double? latitude;
  double? longitude;

  @override
  void initState() {
    super.initState();
    checkLocationPermission();
  }

  Future<void> checkLocationPermission() async {
    LocationPermission permission;
    permission = await Geolocator.requestPermission();
    Position position = await Geolocator.getCurrentPosition(
        desiredAccuracy: LocationAccuracy.high);
    print(position);
  }

  Future<void> getLocation() async {
    setState(() {
      isLoading = true;
    });

    try {
      Position position = await Geolocator.getCurrentPosition(
        desiredAccuracy: LocationAccuracy.high,
      );

      setState(() {
        isLoading = false;
      });

      latitude = position.latitude;
      longitude = position.longitude;
    } catch (e) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(
          content: Text("Error: $e"),
        ),
      );
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Geolocator Example'),
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            if (isLoading)
              CircularProgressIndicator()
            else
              ElevatedButton(
                onPressed: getLocation,
                child: Text('Get Location'),
              ),
            Text("Latitude : $latitude, Longtitude : $longitude"),
          ],
        ),
      ),
    );
  }
}

````

# Tugas
Geolocator : Dokumentasikan kegiatan praktikum geolocator

Github : Dokumentasikan proses push dua branch dan melakukan solve conflic merge dari kedua branch tersebut

Output yang diharapkan :

![image](https://github.com/azzaaass/IT-PemrogramanMobile/assets/114791455/78487196-90f7-46fb-b528-e77085e28beb)


