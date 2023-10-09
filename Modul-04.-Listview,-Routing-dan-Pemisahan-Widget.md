# List View
**List View** adalah salah satu widget dalam Flutter yang digunakan untuk membuat daftar atau tampilan gulir (scrollable) dalam satu arah (vertikal atau horizontal). Widget ini memungkinkan Anda menampilkan daftar item dalam sebuah area yang dapat digulir sehingga pengguna dapat melihat lebih banyak item daripada yang dapat ditampilkan pada layar dalam satu waktu. terdapat 4 macam list view pada flutter

* `List view builder` adalah salah satu jenis "ListView" yang paling umum digunakan. Anda memberikan jumlah item dalam daftar dan fungsi itemBuilder yang digunakan untuk membangun setiap item.
Berikut merupakan contoh dari **List Veiw Builder**
``` 
ListView.builder(
  itemCount: myData.length,
  itemBuilder: (context, index) {
    return ListTile(
      title: Text(myData[index]),
    );
  },
)

```

* `List view Separated` adalah Sama seperti "ListView.builder", tetapi dengan item pemisah antara item daftar. Ini digunakan ketika Anda ingin menambahkan pemisah antara item-item dalam daftar.

Berikut merupakan contoh dari **List Veiw Separated**
``` 
ListView.separated(
  itemCount: myData.length,
  separatorBuilder: (context, index) => Divider(),
  itemBuilder: (context, index) {
    return ListTile(
      title: Text(myData[index]),
    );
  },
)

```

* `List view Custom` adalah list view yang dapat memberi Anda lebih banyak kontrol atas tampilan daftar. Anda dapat mengontrol pembaruan item dan perilaku gulir dengan lebih baik.
Berikut merupakan contoh dari **List Veiw Custom**
``` 
ListView.custom(
  childrenDelegate: SliverChildBuilderDelegate(
    (context, index) {
      return ListTile(
        title: Text(myData[index]),
      );
    },
    childCount: myData.length,
  ),
)

```

# Routing 

Untuk membuat tampilan pindah ke halaman lain (routing) dalam Flutter, Anda dapat menggunakan `Navigator` untuk mengelola tumpukan tampilan dan `MaterialPageRoute` untuk membungkus tampilan baru. Berikut adalah contoh penempatannya:
```body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: <Widget>[
            ElevatedButton(
              onPressed: () {
                // Navigasi ke halaman kedua ketika tombol ditekan
                Navigator.push(
                  context,
                  MaterialPageRoute(builder: (context) => SecondScreen()),
                );
              },
              child: Text('Pindah ke Halaman Kedua'),
            ),
          ],
        ),
      ),
```

# Pemisahan Widget 
Dalam Flutter, Anda dapat memisahkan widget menjadi StatelessWidget agar kode lebih terorganisir dan mudah dimengerti. Pemisahan widget ini dapat membantu meningkatkan pemeliharaan dan pengembangan aplikasi Anda.Memisahkan widget menjadi StatelessWidget atau bahkan StatefulWidget yang terpisah memiliki beberapa manfaat penting dalam pengembangan aplikasi Flutter:
* `Reusable Components ` Saat Anda memisahkan widget, Anda membuat komponen yang dapat digunakan kembali di seluruh aplikasi Anda. Ini mengurangi duplikasi kode dan memungkinkan Anda mengganti tampilan atau perilaku widget dengan mudah di seluruh aplikasi Anda jika perlu.
* `Kolaborasi Tim yang Lebih Mudah ` Ketika Anda bekerja dalam tim pengembangan, memisahkan widget membuat pekerjaan bersama lebih mudah. Anda dapat memiliki pengembang yang berfokus pada tampilan widget (UI) sementara yang lain bekerja pada logika (business logic) di belakangnya tanpa mengganggu satu sama lain.
Berikut Contoh cara
* ` Peningkatan Kinerja ` Dengan memisahkan widget, Flutter dapat meminimalkan pembaruan yang diperlukan saat ada perubahan dalam tampilan widget. Ini dapat menghasilkan kinerja yang lebih baik karena Flutter hanya memperbarui bagian yang benar-benar perlu diperbarui.

Pada kali ini ada beberapa hal yang harus dilakukan dan berikut contoh pemisahan widget pada widget button : 
* Pembuatan widget pada bagian terpisah dari MainApp
``` class CustomButton extends StatelessWidget {
  final String text;
  final Function onPressed;

  CustomButton({required this.text, required this.onPressed});

  @override
  Widget build(BuildContext context) {
    return ElevatedButton(
      onPressed: onPressed,
      child: Text(text),
    );
  }
}
 ```
* Proses pemanggilan pada Class Utama
``` class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(
          title: Text('Contoh StatelessWidget'),
        ),
        body: Center(
          child: CustomButton(
            text: 'Tombol Kustom',
            onPressed: () {
              // Logika yang akan dijalankan saat tombol ditekan
              print('Tombol Kustom Ditekan');
            },
          ),
        ),
      ),
    );
  }
```

# Penugasan
Lanjutkan project kemarin dengan menambahkan inputan sebanyak 3 jenis data (misal nama,  nim, umur), kemudian buatlah action ketika container pada data di klik maka akan memindah halaman dan menampilkan detail dari data.



