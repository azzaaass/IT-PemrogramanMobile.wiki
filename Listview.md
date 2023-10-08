# List View
**List View** adalah salah satu widget dalam Flutter yang digunakan untuk membuat daftar atau tampilan gulir (scrollable) dalam satu arah (vertikal atau horizontal). Widget ini memungkinkan Anda menampilkan daftar item dalam sebuah area yang dapat digulir sehingga pengguna dapat melihat lebih banyak item daripada yang dapat ditampilkan pada layar dalam satu waktu. terdapat 4 maca list view pada flutter

* `List view builder` adalah ni adalah salah satu jenis "ListView" yang paling umum digunakan. Anda memberikan jumlah item dalam daftar dan fungsi itemBuilder yang digunakan untuk membangun setiap item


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