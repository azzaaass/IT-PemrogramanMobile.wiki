# Creating Api
buatlah project baru
``` flutter create <nama_project> ```

# Import dependency pada project kalian
``` dependencies:
  flutter:
    sdk: flutter
  sqflite: ^2.0.0
  path: ^1.8.0 
```

### setelah itu jalankan
``` 
flutter pub get
 ```

# Buat kelas untuk Database Helper
Database Helper merupakan penghubung untuk ke database pada mysql
``` import 'dart:async';
import 'package:path/path.dart';
import 'package:sqflite/sqflite.dart';

class DatabaseHelper {
  static final DatabaseHelper _instance = DatabaseHelper.internal();
  factory DatabaseHelper() => _instance;

  static Database? _db;

  DatabaseHelper.internal();

  Future<Database> get db async {
    if (_db != null) {
      return _db!;
    }
    _db = await initDb();
    return _db!;
  }

  Future<Database> initDb() async {
    String databasesPath = await getDatabasesPath();
    String path = join(databasesPath, 'crud_flutter.db');
    var db = await openDatabase(path, version: 1, onCreate: _onCreate);
    return db;
  }

  void _onCreate(Database db, int newVersion) async {
    await db.execute(
      'CREATE TABLE mahasiswa(id INTEGER PRIMARY KEY, nama TEXT, nim TEXT)',
    );
  }
}
```

