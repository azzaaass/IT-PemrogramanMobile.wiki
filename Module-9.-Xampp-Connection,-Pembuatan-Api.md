# Apa itu API?
API (Antarmuka Pemrograman Aplikasi) adalah kumpulan aturan dan alat yang memungkinkan aplikasi perangkat lunak untuk berkomunikasi satu sama lain. API menyediakan cara bagi pengembang perangkat lunak untuk mengintegrasikan atau berinteraksi dengan fungsionalitas atau data dari aplikasi atau layanan lain.

## Berikut Cara dan alur pembuatan Api : 

1. Import file [MySQL](https://drive.google.com/file/d/18GlGMaCfNbhw1r6TKyceWvQP0wPZfMFE/view?usp=sharing) berikut pada database

2. Masukan folder [php](https://drive.google.com/drive/folders/1cK8-qDwU9IfUg1U0aHyYdAIN67bmkYhH?usp=sharing) berikut kedalam local host

3. Download [Postman](https://dl.pstmn.io/download/latest/win64)

4. Buka url folder php pada browser

![image](https://github.com/azzaaass/IT-PemrogramanMobile/assets/114791455/19fe6395-0f3b-4010-a405-56471a86447b)

5. Lakukan manipulasi API menggunakan aplikasi postman

## Tugas
Buatlah API CRUD dengan isi database sebagai berikut, tambahkan validasi simple sesuai keterangan pada contoh.

![WhatsApp Image 2023-11-13 at 13 34 45_d77666e4](https://github.com/azzaaass/IT-PemrogramanMobile/assets/114791455/ec7d4d92-2254-42e2-92fa-de117a3e3d08)


<!--
# Creating flutter
buatlah project baru
``` flutter create <nama_project> ```

# Import dependency pada project kalian
``` dependencies:
  http: ^0.13.3
 
```

### setelah itu jalankan
``` 
flutter pub get
 ```

# Buat kelas untuk CRUD
Kelas CRUD disini berfungsi untuk menyimpan beberapa kelas Create, Read, Update, Delete.

berikut isi dari fungsi class crud
```
import 'dart:convert';
import 'package:http/http.dart' as http;

class CrudService {
  static final String baseUrl = "http://localhost/api_flutter/users.php";

  static Future<List<Map<String, dynamic>>> fetchData() async {
    final response = await http.get(Uri.parse(baseUrl));
    if (response.statusCode == 200) {
      return List<Map<String, dynamic>>.from(json.decode(response.body));
    } else {
      throw Exception('Failed to load data');
    }
  }

  static Future<void> addData(String name, String email, String phone) async {
    final response = await http.post(
      Uri.parse(baseUrl),
      body: {'name': name, 'email': email, 'phone': phone},
    );
    if (response.statusCode != 200) {
      throw Exception('Failed to add data');
    }
  }

  static Future<void> updateData(
      String id, String nama, String email, String phone) async {
    print('ini data :' + id);
    try {
      final response = await http.put(
        Uri.parse(baseUrl),
        headers: <String, String>{
          'Content-Type': 'application/x-www-form-urlencoded; charset=UTF-8',
        },
        body: {
          'id': '655154e4f2cc7',
          'name': nama,
          'email': email,
          'phone': phone
        },
      );

      if (response.statusCode == 200) {
        // Pembaruan berhasil
        print('Update successful');
      } else {
        // Pembaruan gagal
        print('Failed to update data. Status Code: ${response.statusCode}');
      }
    } catch (e) {
      // Tangkap dan kelola kesalahan
      print('Error updating data: $e');
      throw Exception('Failed to update data');
    }
  }

  static Future<void> deleteData(String id) async {
    final response = await http.delete(
      Uri.parse(baseUrl),
      body: {'id': id},
    );
    if (response.statusCode != 200) {
      throw Exception('Failed to delete data');
    }
  }
}
```

# Buatlah tampilan untuk melakukan aksi dari class CRUD

berikut isi tampilan Create :

``` import 'package:flutter/material.dart';
import 'package:mysql_connection/crud.dart';

class AddView extends StatelessWidget {
  final TextEditingController nameController = TextEditingController();
  final TextEditingController emailController = TextEditingController();
  final TextEditingController phoneController = TextEditingController();

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Add New Data'),
      ),
      body: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            TextField(
              controller: nameController,
              decoration: InputDecoration(labelText: 'Name'),
            ),
            TextField(
              controller: emailController,
              decoration: InputDecoration(labelText: 'Email'),
            ),
            TextField(
              controller: phoneController,
              decoration: InputDecoration(labelText: 'phone'),
            ),
            SizedBox(height: 16),
            ElevatedButton(
              onPressed: () async {
                // Add data and go back to the main screen
                await CrudService.addData(nameController.text,
                    emailController.text, phoneController.text);
                Navigator.pop(context);
              },
              child: Text('Add Data'),
            ),
          ],
        ),
      ),
    );
  }
}
```

Berikut tampilan update : 
```
import 'package:flutter/material.dart';
import 'package:mysql_connection/crud.dart';

class UpdateView extends StatefulWidget {
  final Map<String, dynamic>? data;

  UpdateView(this.data);

  @override
  _UpdateViewState createState() => _UpdateViewState();
}

class _UpdateViewState extends State<UpdateView> {
  late TextEditingController nameController;
  late TextEditingController emailController;
  late TextEditingController phoneController;

  @override
  void initState() {
    super.initState();
    nameController = TextEditingController(text: widget.data?['name']);
    emailController = TextEditingController(text: widget.data?['email']);
    phoneController = TextEditingController(text: widget.data?['phone']);
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Update Data'),
      ),
      body: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            TextField(
              controller: nameController,
              decoration: InputDecoration(labelText: 'Name'),
            ),
            TextField(
              controller: emailController,
              decoration: InputDecoration(labelText: 'Email'),
            ),
            TextField(
              controller: phoneController,
              decoration: InputDecoration(labelText: 'phone'),
            ),
            SizedBox(height: 16),
            ElevatedButton(
              onPressed: () async {
                print('Updating data...');
                print('id: ${widget.data?['id']}');
                print('Name: ${nameController.text}');
                print('Email: ${emailController.text}');
                print('Phone: ${phoneController.text}');
                // Update data and go back to the main screen
                await CrudService.updateData(
                    widget.data?['id'],
                    nameController.text,
                    emailController.text,
                    phoneController.text);
                Navigator.pop(context);
                ;
              },
              child: Text('Update Data'),
            ),
          ],
        ),
      ),
    );
  }
}
```
Berikut Merupakan Tampilan delete : 
```trailing: IconButton(
                    icon: Icon(Icons.delete),
                    onPressed: () async {
                      // Show confirmation dialog
                      bool confirmDelete = await showDialog(
                        context: context,
                        builder: (context) => AlertDialog(
                          title: Text('Konfirmasi Hapus'),
                          content: Text(
                              'Apakah Anda yakin ingin menghapus data ini?'),
                          actions: [
                            TextButton(
                              onPressed: () => Navigator.pop(context, false),
                              child: Text('Batal'),
                            ),
                            TextButton(
                              onPressed: () => Navigator.pop(context, true),
                              child: Text('Hapus'),
                            ),
                          ],
                        ),
                      );

                      // Perform delete operation if confirmed
                      if (confirmDelete == true) {
                        await CrudService.deleteData(item?['id']);
                        // Refresh data after deletion
                        setState(() {
                          dataFuture = CrudService.fetchData();
                        });
                      }
                    },
                  ),
```

-->