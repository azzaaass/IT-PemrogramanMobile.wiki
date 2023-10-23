# Apa itu list
Dalam kerangka kerja Flutter, "list" biasanya merujuk pada "List" dalam bahasa pemrograman Dart, yang merupakan bahasa yang digunakan oleh Flutter. Dart memiliki tipe data "List" yang digunakan untuk menyimpan kumpulan elemen atau nilai dalam urutan tertentu, mirip dengan konsep list dalam pemrograman pada umumnya.

## Latihan membuat List View dan Grid View
![image](https://github.com/azzaaass/IT-PemrogramanMobile/assets/114791455/052f5f35-cf40-43cf-8650-121e7d077fc9)
![image](https://github.com/azzaaass/IT-PemrogramanMobile/assets/114791455/c1f29cb5-5d63-4eb5-a8f5-c2c39e7bf721)

### List view
`````dart
class ListViewCustom extends StatelessWidget {
  const ListViewCustom({super.key});

  @override
  Widget build(BuildContext context) {
    return ListView.builder(
      itemCount: listProduct.length,
      itemBuilder: (context, index) => ListTile(
        leading: Image.asset(listProduct[index].picture.toString()),
        title: Text("test"),
        onTap: () {
          Navigator.push(
              context,
              MaterialPageRoute(
                builder: (context) => DetailPertemuan5(
                  product: listProduct.elementAt(index),
                ),
              ));
        },
      ),
    );
  }
}
`````
### Grid view
`````dart
class GridViewCustom extends StatelessWidget {
  const GridViewCustom({super.key});

  @override
  Widget build(BuildContext context) {
    return GridView.builder(
      itemCount: listProduct.length,
      gridDelegate:
          SliverGridDelegateWithFixedCrossAxisCount(crossAxisCount: 2),
      itemBuilder: (context, index) => GridTile(
          child: InkWell(
        child: Container(
          child: Image.asset(listProduct[index].picture.toString()),
        ),
        onTap: () {
          Navigator.push(
              context,
              MaterialPageRoute(
                builder: (context) => DetailPertemuan5(
                  product: listProduct.elementAt(index),
                ),
              ));
        },
      )),
    );
  }
}
`````

Code diatas merupakan kode mentah yang tidak bisa langsung dicopy. Cobalah untuk melakukan solve agar kode tersebut dapat digunakan.

# Tugas
Buatlah sebuah aplikasi dengan data yang berbentuk list.
minimal 6 list (data)
data ini harus dapat ditampilkan dalam bentuk list maupun grid.

Buat juga event onTap, sehingga ketika data tersebut di klik halaman akan berpindah ke detail data

Data harus memuat:
* Foto
* Nama
* Harga
* diskon
* Harga setelah diskon (ketika tidak ada diskon berarti tiak muncuk harga setelah diskon)
* rating
* Bayak penjualan

Pada halaman detail harus memuat semua data di halaman utama, dengan tambahan data:
* Deskripsi
* tombol beli barang

Contoh:
![WhatsApp Image 2023-10-23 at 11 30 02_c3043c32](https://github.com/azzaaass/IT-PemrogramanMobile/assets/114791455/d278c280-fb87-4126-b789-858a49094f45)

![WhatsApp Image 2023-10-23 at 11 30 02_3c6fe1ef](https://github.com/azzaaass/IT-PemrogramanMobile/assets/114791455/8928e0ff-4d0e-46ce-bd1e-19ef64a5ac34)



Refrensi: [Basic list](https://docs.flutter.dev/cookbook/lists/basic-list)