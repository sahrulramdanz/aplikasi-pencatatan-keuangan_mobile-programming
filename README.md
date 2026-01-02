# Keuangan Pribadi - Flutter App

Aplikasi pencatatan keuangan pribadi sederhana dengan offline storage menggunakan SQLite.

## Fitur

- ✅ Dashboard dengan ringkasan keuangan (saldo, pemasukan, pengeluaran)
- ✅ Pencatatan transaksi (pemasukan & pengeluaran)
- ✅ Edit dan hapus transaksi
- ✅ Filter transaksi berdasarkan bulan
- ✅ Kategori default (Makan, Transport, Hiburan, Tagihan, Gaji, Lainnya)
- ✅ Data tersimpan offline dengan SQLite
- ✅ UI modern dan clean (Material Design)

## Teknologi

- Flutter SDK (Dart)
- sqflite - Database lokal SQLite
- path_provider - Akses path di device
- intl - Format tanggal dan currency (Rupiah)

## Struktur Folder

```
lib/
├── main.dart                           # Entry point aplikasi
├── database/
│   └── database_helper.dart            # SQLite helper & CRUD operations
├── models/
│   ├── transaction_model.dart          # Model transaksi
│   └── category_model.dart             # Model kategori
├── screens/
│   ├── home_screen.dart                # Dashboard utama
│   ├── transaction_list_screen.dart    # List semua transaksi
│   └── add_transaction_screen.dart     # Form tambah/edit transaksi
└── widgets/
    ├── summary_card.dart               # Widget card ringkasan
    └── transaction_item.dart           # Widget item transaksi
```

## Database Schema

### Tabel: categories
```sql
CREATE TABLE categories (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  name TEXT NOT NULL
);
```

### Tabel: transactions
```sql
CREATE TABLE transactions (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  type TEXT NOT NULL,           -- 'income' atau 'expense'
  amount REAL NOT NULL,
  category TEXT NOT NULL,
  description TEXT,
  date TEXT NOT NULL            -- ISO 8601 format
);
```

## Cara Menjalankan

### 1. Install Dependencies
```bash
flutter pub get
```

### 2. Run Aplikasi
```bash
# Di emulator/device Android
flutter run

# Atau pilih device tertentu
flutter devices
flutter run -d <device-id>
```

### 3. Build APK (Opsional)
```bash
# Debug APK
flutter build apk

# Release APK
flutter build apk --release

# APK akan tersimpan di: build/app/outputs/flutter-apk/
```

## Implementasi CRUD

### Create (Tambah Transaksi)
```dart
final transaction = TransactionModel(
  type: 'expense',
  amount: 50000,
  category: 'Makan',
  description: 'Lunch di restoran',
  date: DateTime.now(),
);
await DatabaseHelper.instance.insertTransaction(transaction);
```

### Read (Ambil Transaksi)
```dart
// Semua transaksi
final transactions = await DatabaseHelper.instance.getTransactions();

// Filter berdasarkan tanggal
final transactions = await DatabaseHelper.instance.getTransactions(
  startDate: DateTime(2024, 1, 1),
  endDate: DateTime(2024, 12, 31),
);

// Transaksi spesifik
final transaction = await DatabaseHelper.instance.getTransaction(id);
```

### Update (Edit Transaksi)
```dart
final transaction = TransactionModel(
  id: 1,
  type: 'income',
  amount: 100000,
  category: 'Gaji',
  description: 'Gaji bulan ini',
  date: DateTime.now(),
);
await DatabaseHelper.instance.updateTransaction(transaction);
```

### Delete (Hapus Transaksi)
```dart
await DatabaseHelper.instance.deleteTransaction(id);
```

### Get Summary
```dart
final summary = await DatabaseHelper.instance.getSummary(
  startDate: startOfMonth,
  endDate: endOfMonth,
);
// Returns: {'income': 1000000, 'expense': 500000, 'balance': 500000}
```

## Navigasi Aplikasi

1. **Home Screen** - Dashboard dengan ringkasan dan 5 transaksi terbaru
   - Filter bulan dengan tombol ← →
   - Tap "Lihat Semua" untuk ke Transaction List
   - Tap FAB (+) untuk tambah transaksi baru

2. **Transaction List Screen** - Daftar semua transaksi
   - Filter by bulan
   - Filter by tipe (Semua/Pemasukan/Pengeluaran)
   - Swipe kiri untuk hapus transaksi
   - Tap untuk edit transaksi

3. **Add/Edit Transaction Screen** - Form transaksi
   - Pilih tipe (Pemasukan/Pengeluaran)
   - Input nominal (hanya angka)
   - Pilih kategori dari dropdown
   - Pilih tanggal dengan date picker
   - Opsional: tambah deskripsi

## Catatan Pengembangan

- Data disimpan secara lokal menggunakan SQLite (sqflite package)
- Lokasi database: `await getDatabasesPath()`biasanya di `/data/data/<package_name>/databases/`
- Format currency: Rupiah (Rp) dengan separator ribuan
- Date format: Indonesia (dd MMMM yyyy)
- Theme: Soft purple (#9C7FCE) sebagai primary color

## Testing

1. Tambah transaksi pemasukan dan pengeluaran
2. Edit transaksi yang sudah ada
3. Hapus transaksi dengan swipe
4. Filter bulan dengan tombol ← →
5. Restart aplikasi dan pastikan data masih ada (offline persistence)
6. Verify perhitungan saldo otomatis

## Known Issues

Tidak ada issue saat ini. Aplikasi sudah siap digunakan!
