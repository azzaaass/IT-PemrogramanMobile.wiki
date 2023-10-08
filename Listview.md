# List View
**List View** adalah salah satu widget dalam Flutter yang digunakan untuk membuat daftar atau tampilan gulir (scrollable) dalam satu arah (vertikal atau horizontal). Widget ini memungkinkan Anda menampilkan daftar item dalam sebuah area yang dapat digulir sehingga pengguna dapat melihat lebih banyak item daripada yang dapat ditampilkan pada layar dalam satu waktu. terdapat 4 maca list view pada flutter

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
ListView.builder(
  itemCount: myData.length,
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


