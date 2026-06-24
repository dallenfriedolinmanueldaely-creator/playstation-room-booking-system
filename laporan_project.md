# Teknologi yang Digunakan

- **Core Framework**: Laravel 12.x (PHP 8.2+)
- **Admin Panel Suite**: Filament PHP 5.x (Livewire 3 + Alpine.js + Tailwind CSS)
- **Database Engine**: MySQL / MariaDB (Mendukung Views, Stored Procedures, dan Triggers)
- **Authorization Library**: Spatie Laravel Permission v6
- **Frontend UI Styling**: Vanilla CSS Modern + Glassmorphism Theme

---

# Struktur Database

* **Nama Database**: `db_room_playstation`
* **Nama File SQL**: Terkelola secara dinamis dan *version-controlled* melalui Laravel Migrations di dalam direktori `database/migrations/`.
* **Daftar Tabel dan Fungsinya**:

| Nama Tabel | Fungsi |
| :--- | :--- |
| `users` | Menyimpan data otentikasi akun pengguna (Admin, Operator, Pelanggan) |
| `roles` | Menyimpan data tingkatan peran sistem dari Spatie Permission |
| `permissions` | Menyimpan data izin spesifik fungsi sistem |
| `pelanggan` | Menyimpan data master pelanggan (nama, email, telepon, alamat) |
| `detail_pelanggan` | Menyimpan informasi tambahan pelanggan (NIK, Tanggal Lahir) |
| `kategori_room` | Menyimpan master kategori room (VIP, Deluxe, Regular) beserta biaya tambahan |
| `jenis_playstation` | Menyimpan spesifikasi tipe konsol PlayStation (PS4 Slim, PS4 Pro, PS5) |
| `room` | Menyimpan daftar room PlayStation beserta status dan tarif per jam |
| `room_fasilitas` | Tabel pivot penghubung relasi Many-to-Many antara tabel `room` dan `fasilitas` |
| `fasilitas` | Menyimpan data fasilitas room (AC, Sofa Premium, TV 4K, Snack gratis) |
| `pemesanan` | Menyimpan data transaksi penyewaan PlayStation |

---

# Relasi Database

### 1. One-to-One (Satu-ke-Satu)
Terjalin antara tabel `pelanggan` dan `detail_pelanggan` dihubungkan oleh foreign key `id_pelanggan`. Relasi ini memastikan setiap pelanggan hanya memiliki tepat satu detail informasi pribadi tambahan (NIK dan tanggal lahir).
* **Model Pelanggan**:
  ```php
  public function detail(): HasOne {
      return $this->hasOne(DetailPelanggan::class, 'id_pelanggan', 'id_pelanggan');
  }
  ```

### 2. One-to-Many (Satu-ke-Banyak)
Terjalin pada beberapa tabel berikut:
* `kategori_room` ───＜ `room` (Satu kategori memiliki banyak room PlayStation)
* `jenis_playstation` ───＜ `room` (Satu tipe konsol PlayStation digunakan di banyak room)
* `room` ───＜ `pemesanan` (Satu room PlayStation dapat disewa di banyak transaksi berbeda)
* `pelanggan` ───＜ `pemesanan` (Satu pelanggan dapat melakukan pemesanan berkali-kali)
* **Model Room**:
  ```php
  public function kategori(): BelongsTo {
      return $this->belongsTo(KategoriRoom::class, 'id_kategori_room', 'id_kategori_room');
  }
  ```

### 3. Many-to-Many (Banyak-ke-Banyak)
Terjalin antara tabel `room` dan `fasilitas` melalui tabel pivot `room_fasilitas`. Relasi ini membolehkan satu room memiliki berbagai macam fasilitas, dan satu jenis fasilitas terpasang di berbagai room.
* **Model Room**:
  ```php
  public function fasilitas(): BelongsToMany {
      return $this->belongsToMany(Fasilitas::class, 'room_fasilitas', 'id_room', 'id_fasilitas')->withTimestamps();
  }
  ```

---

# Fitur Utama Sistem

* **Authentication (Otentikasi)**: Sistem login & registrasi terpisah untuk pelanggan di frontend menggunakan controller kustom dengan pengamanan CSRF yang ketat, dan panel admin terproteksi Filament Auth.
* **Dashboard Stats**: Dashboard admin yang menyajikan statistik pendapatan bulanan berjalan, jumlah transaksi harian, ketersediaan room real-time, dan grafik pendapatan bulanan berbasis ChartJS.
* **CRUD Filament Resource**: Operasi pembuatan, pembacaan, pembaruan, dan penghapusan data master (Room, Fasilitas, Kategori, Playstation, User) menggunakan GUI Filament yang dinamis.
* **Upload Gambar**: Fitur unggah foto room PlayStation menggunakan Filament FileUpload yang disimpan secara aman di disk public lokal dan di-render di frontend secara responsif.
* **Pemesanan Room**: Formulir reservasi interaktif yang menghitung durasi jam dan estimasi harga sewa secara instan melalui Javascript (frontend) dan divalidasi ulang di backend demi keamanan data.
* **RBAC (Role Based Access Control)**: Pembatasan menu navigasi dan aksi manipulasi data (create/edit/delete) berdasarkan tingkat kewenangan peran pengguna yang diatur lewat Policies.

---

# Hak Akses Pengguna

### 1. Admin
* Memiliki hak akses penuh (*Full Access*) terhadap seluruh sistem.
* Dapat mengelola user (staf admin, operator, pelanggan).
* Dapat menambah, mengubah, dan menghapus seluruh master data (Room, Kategori, Jenis PS, Fasilitas).
* Dapat memantau laporan transaksi bulanan (view-only).

### 2. Operator (Staf Kasir)
* Dapat masuk ke Admin Panel dengan akses terbatas.
* Dapat mengelola transaksi Pemesanan Room (tambah, edit status, memicu stored procedure penyelesaian sewa).
* Hanya diperbolehkan melihat (*View Only*) data Room, Fasilitas, Pelanggan, dan Laporan Transaksi.
* Dilarang keras mengelola User, Kategori Room, Jenis PlayStation, atau menghapus data master (Delete Action diblokir).

### 3. Customer (Pelanggan)
* Hanya memiliki akses ke halaman web frontend.
* Dapat melakukan registrasi akun secara mandiri dan login.
* Dapat memesan room PlayStation yang berstatus tersedia (*available*).
* Dapat memantau riwayat transaksi penyewaannya masing-masing.
* Diblokir sepenuhnya dari akses ke URL Admin Panel `/admin`.

---

# Alur Kerja Sistem

```mermaid
sequenceDiagram
    autonumber
    actor Customer as Pelanggan (Frontend)
    actor Operator as Operator (Admin Panel)
    participant DB as MySQL Database
    participant Dash as Dashboard Stats

    Customer->>Customer: Login & Pilih Room Tersedia
    Customer->>Customer: Isi jam mulai & jam selesai sewa
    Note over Customer: Kalkulasi durasi sewa & total biaya otomatis
    Customer->>DB: Kirim Form Reservasi (POST /pesan/{id})
    DB-->>DB: Pemicu Trigger tr_after_insert_pemesanan
    Note over DB: Status room otomatis berubah menjadi 'dipakai'
    DB-->>Customer: Redirect ke Halaman Riwayat Sewa (Status Aktif)
    
    Note over Operator: Pelanggan selesai bermain
    Operator->>DB: Klik "Selesaikan" di Tabel Pemesanan
    Note over DB: SP sp_selesaikan_pemesanan dipicu
    DB-->>DB: Status sewa diubah ke 'selesai', status bayar 'sudah_bayar'
    DB-->>DB: Status room otomatis kembali ke 'tersedia'
    
    DB-->>Dash: Statistik Dashboard langsung ter-update (Real-Time)
    Note over Dash: Pendapatan bulan ini naik & Status room terupdate
```

---

# Kode Penting Project

### 1. Model Hubungan Relasi
* **[User.php](file:///c:/laragon/www/room-playstation/app/Models/User.php)** (Menghubungkan akun login dengan profil pelanggan via email):
  ```php
  public function pelanggan(): \Illuminate\Database\Eloquent\Relations\HasOne {
      return $this->hasOne(Pelanggan::class, 'email', 'email');
  }
  ```

### 2. Migration Pembatasan Schema
* **[2026_06_16_133817_create_pemesanan_table.php](file:///c:/laragon/www/room-playstation/database/migrations/2026_06_16_133817_create_pemesanan_table.php)** (Mendefinisikan tipe data foreign key dan pembatasan data enum):
  ```php
  Schema::create('pemesanan', function (Blueprint $table) {
      $table->id('id_pemesanan');
      $table->foreignId('id_pelanggan')->constrained('pelanggan', 'id_pelanggan')->cascadeOnDelete();
      $table->foreignId('id_room')->constrained('room', 'id_room')->cascadeOnDelete();
      $table->string('kode_pemesanan', 50)->unique();
      $table->date('tanggal_pemesanan');
      $table->time('jam_mulai');
      $table->time('jam_selesai');
      $table->integer('durasi_jam');
      $table->decimal('total_harga', 10, 2);
      $table->enum('metode_pembayaran', ['cash', 'transfer', 'qris']);
      $table->enum('status_pembayaran', ['belum_bayar', 'sudah_bayar'])->default('belum_bayar');
      $table->enum('status_pemesanan', ['aktif', 'selesai', 'dibatalkan'])->default('aktif');
      $table->timestamps();
  });
  ```

### 3. Filament Resource Form & Table
* **[UserResource.php](file:///c:/laragon/www/room-playstation/app/Filament/Resources/Users/UserResource.php)** (Integrasi model User dan Spatie Roles):
  ```php
  class UserResource extends Resource {
      protected static ?string $model = User::class;
      protected static ?string $navigationGroup = 'Master Data';
      protected static string|BackedEnum|null $navigationIcon = Heroicon::OutlinedUsers;
      
      public static function form(Schema $schema): Schema {
          return UserForm::configure($schema);
      }
      public static function table(Table $table): Table {
          return UsersTable::configure($table);
      }
  }
  ```

### 4. Upload Gambar Room
* **[RoomForm.php](file:///c:/laragon/www/room-playstation/app/Filament/Resources/Rooms/Schemas/RoomForm.php)** (Penggunaan disk public dan direktori rooms):
  ```php
  FileUpload::make('foto_room')
      ->label('Foto Room')
      ->image()
      ->disk('public')
      ->directory('rooms')
      ->columnSpanFull()
  ```

### 5. Spatie Permission Policy Check
* **[UserPolicy.php](file:///c:/laragon/www/room-playstation/app/Policies/UserPolicy.php)** (Membatasi manajemen user hanya untuk peran Admin):
  ```php
  class UserPolicy {
      public function viewAny(User $user): bool {
          return $user->hasRole('Admin');
      }
      public function delete(User $user, User $model): bool {
          return $user->hasRole('Admin') && $user->id !== $model->id; // Cegah self-delete
      }
  }
  ```

### 6. Dashboard Widget (Statistik Pendapatan Real-Time)
* **[StatsOverview.php](file:///c:/laragon/www/room-playstation/app/Filament/Widgets/StatsOverview.php)** (Mengambil summary transaksi bulanan secara langsung):
  ```php
  $revenueMonth = \App\Models\Pemesanan::where('status_pembayaran', 'sudah_bayar')
      ->whereMonth('tanggal_pemesanan', now()->month)
      ->whereYear('tanggal_pemesanan', now()->year)
      ->sum('total_harga');
  ```

---

# Database View

Sistem memanfaatkan database view `view_laporan_pemesanan` untuk menggabungkan data pemesanan, pelanggan, room, kategori, dan jenis playstation menjadi satu kesatuan data tabular yang siap dibaca (Read-Only) oleh admin panel tanpa perlu melakukan query join berulang kali di sisi aplikasi.

**Query Pembuatan View**:
```sql
CREATE OR REPLACE VIEW view_laporan_pemesanan AS
SELECT 
    p.id_pemesanan,
    p.kode_pemesanan,
    p.tanggal_pemesanan,
    p.jam_mulai,
    p.jam_selesai,
    p.durasi_jam,
    p.total_harga,
    p.metode_pembayaran,
    p.status_pembayaran,
    p.status_pemesanan,
    p.created_at,
    pel.nama_pelanggan,
    pel.nomor_telepon,
    r.kode_room,
    r.nama_room,
    kat.nama_kategori,
    jp.nama_playstation
FROM pemesanan p
JOIN pelanggan pel ON p.id_pelanggan = pel.id_pelanggan
JOIN room r ON p.id_room = r.id_room
JOIN kategori_room kat ON r.id_kategori_room = kat.id_kategori_room
JOIN jenis_playstation jp ON r.id_jenis_playstation = jp.id_jenis_playstation
```

---

# Stored Procedure

Sistem menggunakan stored procedure `sp_selesaikan_pemesanan` untuk menangani logika penyelesaian sewa PlayStation di tingkat database. Prosedur ini otomatis memperbarui status transaksi menjadi 'selesai', pembayaran menjadi 'sudah_bayar', dan mengembalikan status room menjadi 'tersedia'.

**Query Pembuatan Procedure**:
```sql
CREATE PROCEDURE sp_selesaikan_pemesanan(IN in_id_pemesanan INT)
BEGIN
    DECLARE v_id_room INT;
    
    SELECT id_room INTO v_id_room 
    FROM pemesanan 
    WHERE id_pemesanan = in_id_pemesanan;
    
    IF v_id_room IS NOT NULL THEN
        -- Update status pemesanan & pembayaran
        UPDATE pemesanan 
        SET status_pemesanan = 'selesai', 
            status_pembayaran = 'sudah_bayar' 
        WHERE id_pemesanan = in_id_pemesanan;
        
        -- Update status room terkait
        UPDATE room 
        SET status_room = 'tersedia' 
        WHERE id_room = v_id_room;
    END IF;
END
```

---

# Trigger

Database memiliki dua trigger yang berfungsi melakukan otomatisasi pengelolaan status ketersediaan room berdasarkan perubahan siklus data pemesanan secara langsung di MySQL engine.

### 1. Trigger `tr_after_insert_pemesanan`
Berfungsi mengubah status room menjadi `dipakai` sesaat setelah pemesanan baru berstatus `aktif` masuk ke database.
```sql
CREATE TRIGGER tr_after_insert_pemesanan
AFTER INSERT ON pemesanan
FOR EACH ROW
BEGIN
    IF NEW.status_pemesanan = 'aktif' THEN
        UPDATE room SET status_room = 'dipakai' WHERE id_room = NEW.id_room;
    END IF;
END
```

### 2. Trigger `tr_after_update_pemesanan`
Berfungsi mensinkronisasi status room berdasarkan update status pemesanan. Jika pemesanan selesai/dibatalkan, status room dikembalikan ke `tersedia`. Jika diaktifkan kembali, status room otomatis diset ke `dipakai`.
```sql
CREATE TRIGGER tr_after_update_pemesanan
AFTER UPDATE ON pemesanan
FOR EACH ROW
BEGIN
    IF NEW.status_pemesanan = 'selesai' OR NEW.status_pemesanan = 'dibatalkan' THEN
        UPDATE room SET status_room = 'tersedia' WHERE id_room = NEW.id_room;
    ELSEIF NEW.status_pemesanan = 'aktif' THEN
        UPDATE room SET status_room = 'dipakai' WHERE id_room = NEW.id_room;
    END IF;
END
```
