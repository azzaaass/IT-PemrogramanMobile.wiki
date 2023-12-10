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
bool isLoading = false;
  Location? location;
  double? latitude;
  double? longitude;

  @override
  void initState() {
    super.initState();
    checkLocationPermission();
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
      print("Latitude: ${position.latitude}, Longitude: ${position.longitude}");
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
````
