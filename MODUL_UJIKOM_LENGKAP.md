# 📚 MODUL LENGKAP UJIKOM - APLIKASI MANAJEMEN PRODUK LARAVEL

**Penulis:** Abielll  
**Tanggal:** Februari 2026  
**Level:** Menengah-Atas  

---

## 📋 DAFTAR ISI

1. [Pengenalan Proyek](#pengenalan-proyek)
2. [Persyaratan Sistem](#persyaratan-sistem)
3. [Instalasi Awal](#instalasi-awal)
4. [Struktur Direktori](#struktur-direktori)
5. [Database & Migration](#database--migration)
6. [Models (Data Models)](#models-data-models)
7. [Controllers (Business Logic)](#controllers-business-logic)
8. [Routes (URL Mapping)](#routes-url-mapping)
9. [Services (Helper Classes)](#services-helper-classes)
10. [Authentication (Login & Register)](#authentication-login--register)
11. [Views & Blade Template](#views--blade-template)
12. [CRUD Operations](#crud-operations)
13. [Troubleshooting](#troubleshooting)

---

## 🎯 PENGENALAN PROYEK

### Deskripsi Aplikasi
Aplikasi **Manajemen Produk** adalah sistem berbasis web yang dibangun menggunakan Laravel 12 untuk mengelola:
- **Produk** (nama, harga, foto, kategori, deskripsi, stok)
- **Kategori** (pengkategorian produk)
- **User/Akun** (registrasi, login, role-based access)
- **Public Page** (halaman publik untuk customer)

### Teknologi yang Digunakan
| Teknologi | Versi | Fungsi |
|-----------|-------|--------|
| **PHP** | 8.2+ | Backend Language |
| **Laravel** | 12.0 | Framework Web |
| **MySQL/SQLite** | - | Database |
| **Node.js** | Latest | Front-end Build Tool |
| **Vite** | 7.0.7 | Module Bundler |
| **TailwindCSS** | 4.0.0 | Styling Utility |
| **Blade** | Laravel | Template Engine |

### Features Aplikasi
✅ Autentikasi User (Login/Register)  
✅ CRUD Produk (Create, Read, Update, Delete)  
✅ CRUD Kategori  
✅ Sistem Role (Admin)  
✅ Upload Foto Produk  
✅ Pencarian Produk  
✅ Dashboard Admin  
✅ Public Page untuk Melihat Produk  

---

## ⚙️ PERSYARATAN SISTEM

### Software yang Diperlukan
```
✓ PHP 8.2 atau lebih tinggi
✓ Composer (Package Manager PHP)
✓ Node.js & NPM (untuk front-end)
✓ Git (untuk version control)
✓ Database: MySQL atau SQLite
✓ Text Editor: VS Code, PHPStorm, atau sejenis
```

### Verifikasi Instalasi
```bash
# Cek PHP versi
php -v

# Cek Composer
composer -v

# Cek Node.js
node -v
npm -v

# Cek Git
git -v
```

---

## 🚀 INSTALASI AWAL

### LANGKAH 1: Buat Project Baru
```bash
# Navigasi ke bebas folder

# Create project Laravel baru
laravel new laravel

# Atau menggunakan composer
composer create-project laravel/laravel laravel
```

### LANGKAH 2: Masuk ke Folder Project
```bash
cd laravel
```

### LANGKAH 3: Install Dependencies
```bash
# Install PHP dependencies
composer install

# Install Node.js dependencies
npm install
```

### LANGKAH 4: Setup Environment
```bash
# Copy .env.example ke .env
cp .env.example .env

# Generate APP_KEY
php artisan key:generate

# Atau gunakan Setup Script
composer run-script setup
```

### LANGKAH 5: Konfigurasi Database

**Opsi A: Menggunakan SQLite (Mudah)**
```dotenv
# Di dalam file .env
DB_CONNECTION=sqlite
# Buat file database
touch database/database.sqlite
```

**Opsi B: Menggunakan MySQL**
```dotenv
# Di dalam file .env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=nama_database
DB_USERNAME=root
DB_PASSWORD=
```

### LANGKAH 6: Create Database & Run Migration
```bash
# Jalankan migration untuk buat tabel
php artisan migrate

# Atau dengan --force (untuk production)
php artisan migrate --force
```

### LANGKAH 7: Start Development Server
```bash
# Terminal 1: Start Laravel Server
php artisan serve

# Terminal 2: Start Vite (untuk CSS/JS)
npm run dev
```

**Akses Aplikasi:** `http://localhost:8000`

---

## 📁 STRUKTUR DIREKTORI

```
laravel/
├── app/                          ← Kode Aplikasi Anda
│   ├── Helpers/
│   │   └── FormatHelper.php      ← Helper Functions
│   ├── Http/
│   │   ├── Controllers/          ← Business Logic
│   │   │   ├── AuthController.php
│   │   │   ├── ProdukController.php
│   │   │   ├── CategoryController.php
│   │   │   ├── PublicController.php
│   │   │   └── ServiceController.php
│   │   └── Requests/             ← Form Validation
│   ├── Models/                   ← Data Models
│   │   ├── User.php
│   │   ├── Produk.php
│   │   └── Category.php
│   ├── Services/                 ← Business Logic (Service Pattern)
│   │   ├── ProdukService.php
│   │   └── CategoryService.php
│   └── Providers/                ← Service Providers
│       └── AppServiceProvider.php
│
├── bootstrap/                    ← Konfigurasi Bootstrap Laravel
├── config/                       ← File Konfigurasi
│   ├── app.php                   ← Konfigurasi Aplikasi
│   ├── database.php              ← Konfigurasi Database
│   ├── auth.php                  ← Konfigurasi Auth
│   └── ...
│
├── database/                     ← Database Related
│   ├── migrations/               ← Schema Database (Versi Control DB)
│   │   ├── 0001_01_01_000000_create_users_table.php
│   │   ├── 2026_02_02_062618_create_produks_table.php
│   │   ├── 2026_02_03_020105_create_categories_table.php
│   │   └── ...
│   ├── seeders/                  ← Dummy Data
│   │   └── DatabaseSeeder.php
│   └── factories/                ← Data Factory untuk Testing
│       └── UserFactory.php
│
├── public/                       ← Public Files (Akses dari Browser)
│   ├── index.php                 ← Entry Point Aplikasi
│   ├── robots.txt
│   ├── build/                    ← Hasil Vite Build (CSS/JS)
│   └── images/                   ← Folder Upload
│       ├── banner/
│       └── produk/
│
├── resources/                    ← Frontend Assets
│   ├── css/
│   │   └── app.css               ← TailwindCSS Main File
│   ├── js/
│   │   ├── app.js                ← Main JavaScript
│   │   └── bootstrap.js
│   ├── layout/                   ← Global Layouts
│   │   ├── app.blade.php         ← Main Layout
│   │   ├── header.blade.php
│   │   ├── footer.blade.php
│   │   └── sidebar.blade.php
│   └── views/                    ← Blade Views
│       ├── home.blade.php        ← Dashboard
│       ├── welcome.blade.php     ← Public Page
│       ├── auth/                 ← Auth Views
│       │   ├── login.blade.php
│       │   └── register.blade.php
│       ├── produk/               ← Produk Views
│       │   ├── index.blade.php
│       │   ├── create.blade.php
│       │   ├── edit.blade.php
│       │   └── show.blade.php
│       ├── category/             ← Category Views
│       ├── services/             ← Services Views
│       └── components/           ← Reusable Components
│
├── routes/                       ← URL Routes
│   ├── web.php                   ← Web Routes
│   ├── api.php                   ← API Routes
│   └── console.php               ← Console Commands
│
├── storage/                      ← Dynamic Storage
│   ├── app/                      ← File Storage
│   ├── framework/                ← Framework Cache
│   └── logs/                     ← Application Logs
│
├── tests/                        ← Unit & Feature Tests
│   ├── Feature/
│   └── Unit/
│
├── .env                          ← Environment Config (JANGAN PUSH KE GIT)
├── .env.example                  ← Template .env
├── artisan                       ← Laravel CLI Tool
├── composer.json                 ← PHP Dependencies
├── package.json                  ← Node Dependencies
├── vite.config.js                ← Vite Configuration
└── README.md                     ← Project Documentation
```

---

## 💾 DATABASE & MIGRATION

### Apa itu Migration?
Migration adalah file PHP yang mendefinisikan schema database. Berfungsi seperti "version control untuk database".

### Membuat Migration Baru
```bash
# Create Migration file
php artisan make:migration create_produks_table

# Migration akan dibuat di: database/migrations/
```

### Struktur Migration produk
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration {
    // Method untuk UP (menjalankan migration)
    <?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration {
    public function up(): void
    {
        Schema::create('produks', function (Blueprint $table) {
            $table->id();
            $table->string('nama');
            $table->integer('harga');
            $table->string('foto');
            $table->text('deskripsi')->nullable(); // tambah kolom deskripsi
            $table->unsignedBigInteger('category_id'); // tambah kolom category_id
            $table->foreign('category_id')->references('id')->on('categories')->onDelete('cascade'); // relasi ke categories
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('produks');
    }
};

"migration add role to user table"

php artisan make:migration add_role_to_users_table

<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::table('users', function (Blueprint $table) {
            $table->string('role')->default('user')->after('password');
        });
    }

    public function down(): void
    {
        Schema::table('users', function (Blueprint $table) {
            $table->dropColumn('role');
        });
    }
};


"migration create categories"

php artisan make:migration create_categories_table

<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::create('categories', function (Blueprint $table) {
            $table->id();
            $table->string('nama_kategori')->unique();
            $table->text('deskripsi')->nullable();
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('categories');
    }
};




"migration add stok to produk"
php artisan make:migration add_stok_to_produks_table

<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::table('produks', function (Blueprint $table) {
            $table->integer('stok')->default(0)->after('deskripsi');
        });
    }

    public function down(): void
    {
        Schema::table('produks', function (Blueprint $table) {
            $table->dropColumn('stok');
        });
    }
};


```

### Tipe Data dalam Migration

| Tipe | Syntax | Deskripsi |
|------|--------|-----------|
| **String** | `$table->string('nama')` | Teks (max 255 char) |
| **Text** | `$table->text('deskripsi')` | Teks panjang |
| **Integer** | `$table->integer('harga')` | Angka bulat |
| **BigInteger** | `$table->bigInteger('count')` | Angka besar |
| **Decimal** | `$table->decimal('price', 8, 2)` | Angka desimal |
| **Boolean** | `$table->boolean('is_active')` | True/False |
| **Timestamp** | `$table->timestamp('created_at')` | Tanggal & Jam |
| **Date** | `$table->date('birthdate')` | Hanya Tanggal |
| **JSON** | `$table->json('metadata')` | JSON Data |
| **Nullable** | `$table->string()->nullable()` | Boleh kosong |
| **Default** | `$table->integer()->default(0)` | Nilai default |
| **Unique** | `$table->string()->unique()` | Tidak boleh duplikat |
| **Foreign Key** | `$table->foreignId('user_id')` | Relasi ke tabel lain |

### Menjalankan Migration
```bash
# Run semua migration yang belum dijalankan
php artisan migrate

# Rollback migration terakhir
php artisan migrate:rollback

# Rollback semua migration
php artisan migrate:reset

# Rollback dan jalankan ulang
php artisan migrate:refresh

# Rollback dan refresh + seeding
php artisan migrate:refresh --seed
```
---

## 🎭 MODELS (DATA MODELS)

### Apa itu Model?
Model adalah representasi dari tabel database dalam bentuk class PHP. Digunakan untuk:
- ✅ Mengakses dan memanipulasi data
- ✅ Mendefinisikan relasi antar tabel
- ✅ Business logic berkaitan dengan data

### Membuat Model
```bash
# Create Model (otomatis membuat file di app/Models/)
php artisan make:model Produk
php artisan make:model Category

# Create Model dengan Migration sekaligus
php artisan make:model Produk -m

# Create Model dengan Factory & Seeder
php artisan make:model Produk -mfs
```

### User Model (Default)
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;

class User extends Authenticatable
{
    use HasFactory, Notifiable;

    /**
     * The attributes that are mass assignable.
     *
     * @var list<string>
     */
    protected $fillable = [
        'name',
        'email',
        'password',
        'role', 
    ];

    /**
     * The attributes that should be hidden for serialization.
     *
     * @var list<string>
     */
    protected $hidden = [
        'password',
        'remember_token',
    ];

    /**
     * The attributes that should be cast.
     *
     * @return array<string, string>
     */
    protected function casts(): array
    {
        return [
            'email_verified_at' => 'datetime',
            'password' => 'hashed',
        ];
    }

    /* ===============================
     | HELPER ROLE (BEST PRACTICE)
     |=============================== */

    public function isAdmin(): bool
    {
        return $this->role === 'admin';
    }

    public function isUser(): bool
    {
        return $this->role === 'user';
    }
}

```

### Produk Model
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Produk extends Model
{
    use HasFactory;

    protected $fillable = [
        'nama',
        'harga',
        'foto',
        'category_id',
        'deskripsi',
        'stok',
    ];

    public function category()
    {
        return $this->belongsTo(Category::class);
    }
}


```

### Category Model
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Category extends Model
{
    use HasFactory;

    protected $fillable = [
        'nama_kategori',
        'deskripsi',
    ];
}

``` 
---

## 🎮 CONTROLLERS (BUSINESS LOGIC)

### Apa itu Controller?
Controller adalah class yang menangani:
- 📥 Menerima input dari user (request)
- ⚙️ Memproses logika bisnis
- 📤 Mengirim respons kepada user

### Membuat Controller
```bash
# Create Controller biasa
php artisan make:controller ProdukController
php artisan make:controller AuthController
php artisan make:controller CategoryController
php artisan make:controller HomeController
php artisan make:controller PublicController
php artisan make:controller RegisterController
php artisan make:controller ServiceController
buat folder namain Api(didalemnya php artisan make:controller ProdukApiController)

### AuthController - Menangani Autentikasi
```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Hash;
use App\Models\User;

class AuthController extends Controller
{
    // ===== FORM LOGIN =====
    public function login()
    {
        return view('auth.login');
    }

    // ===== PROSES LOGIN =====
    public function authenticate(Request $request)
    {
        $credentials = $request->validate([
            'email' => 'required|email',
            'password' => 'required'
        ]);

        if (Auth::attempt($credentials)) {
            $request->session()->regenerate();
            return redirect()->route('home');
        }

        return back()->withErrors([
            'email' => 'Email atau password salah'
        ]);
    }

    // ===== FORM REGISTER =====
    public function register()
    {
        return view('auth.register');
    }

    // ===== PROSES REGISTER =====
    public function storeRegister(Request $request)
    {
        $request->validate([
            'name' => 'required|min:3',
            'email' => 'required|email|unique:users',
            'password' => 'required|min:6|confirmed'
        ]);

        $user = User::create([
            'name' => $request->name,
            'email' => $request->email,
            'password' => Hash::make($request->password)
        ]);

        // 🔥 AUTO LOGIN SETELAH REGISTER
        Auth::login($user);

        return redirect()->route('home');
    }

    // ===== LOGOUT =====
    public function logout(Request $request)
    {
        Auth::logout();

        $request->session()->invalidate();
        $request->session()->regenerateToken();

        return redirect()->route('login');
    }
}

```

### ProdukController - CRUD Produk
```php
<?php

namespace App\Http\Controllers;

use App\Services\ProdukService;
use App\Models\Category;
use Illuminate\Http\Request;

class ProdukController extends Controller
{
    protected $produkService;

    public function __construct(ProdukService $produkService)
    {
        $this->produkService = $produkService;
    }

    public function index()
    {
        $produk = $this->produkService->getAllProduk();
        $categories = Category::all();
        return view('produk.index', compact('produk', 'categories'));
    }

    public function store(Request $request)
    {
        $validated = $request->validate([
            'nama' => 'required|string|max:255',
            'harga' => 'required|numeric|min:0',
            'category_id' => 'required|exists:categories,id',
            'deskripsi' => 'nullable|string',
            'stok' => 'required|integer|min:0',
            'foto' => 'required|image|mimes:jpg,jpeg,png|max:2048',
        ]);

        $this->produkService->createProduk($validated);

        return redirect()->back()->with('success', '✅ Produk berhasil ditambahkan!');
    }

    public function update(Request $request, $id)
    {
        $validated = $request->validate([
            'nama' => 'required|string|max:255',
            'harga' => 'required|numeric|min:0',
            'category_id' => 'required|exists:categories,id',
            'deskripsi' => 'nullable|string',
            'stok' => 'required|integer|min:0',
            'foto' => 'nullable|image|mimes:jpg,jpeg,png|max:2048',
        ]);

        $this->produkService->updateProduk($id, $validated);

        return redirect()->back()->with('success', '✅ Produk berhasil diupdate!');
    }

    public function destroy($id)
    {
        $this->produkService->deleteProduk($id);
        return redirect()->back()->with('success', '✅ Produk berhasil dihapus!');
    }
}

### Category Controller

<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Services\CategoryService;

class CategoryController extends Controller
{
    protected $categoryService;

    public function __construct(CategoryService $categoryService)
    {
        $this->categoryService = $categoryService;
    }

    // Menampilkan daftar kategori
    public function index()
    {
        $categories = $this->categoryService->getAllCategory();
        return view('category.index', compact('categories'));
    }

    // Simpan kategori baru
    public function store(Request $request)
    {
        $request->validate([
            'nama_kategori' => 'required|string|max:255|unique:categories',
            'deskripsi' => 'nullable|string'
        ]);
        
        $this->categoryService->createCategory([
            'nama_kategori' => $request->nama_kategori,
            'deskripsi' => $request->deskripsi
        ]);

        return redirect()->back()->with('success', 'Kategori berhasil ditambahkan!');   
    }

    // Update kategori
    public function update(Request $request, $id)
    {
        $category = $this->categoryService->getCategoryById($id);

        $request->validate([
            'nama_kategori' => 'required|string|max:255|unique:categories,nama_kategori,' . $id,
            'deskripsi' => 'nullable|string'
        ]);

        $this->categoryService->updateCategory($id, [
            'nama_kategori' => $request->nama_kategori,
            'deskripsi' => $request->deskripsi
        ]);

        return redirect()->back()->with('success', 'Kategori berhasil diupdate!');
    }

    // Hapus kategori
    public function destroy($id)
    {
        $this->categoryService->deleteCategory($id);
        return redirect()->back()->with('success', 'Kategori berhasil dihapus!');
    }
}

### HomeController
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\Produk;
use App\Models\User;
use App\Models\Category;

class HomeController extends Controller
{
    public function index()
    {
        $totalProduk = Produk::count();
        $totalUser = User::count();
        $totalKategori = Category::count();
        $stokMenipis = Produk::where('stok', '<', 10)->count();

        return view('home', compact('totalProduk', 'totalUser', 'totalKategori', 'stokMenipis'));
    }
}

###Public Controller
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\Category;
use App\Services\ProdukService;

class PublicController extends Controller
{
    protected $produkService;

    public function __construct(ProdukService $produkService)
    {
        $this->produkService = $produkService;
    }

    // Homepage
    public function index()
    {
        $produk = $this->produkService->getAllProdukPublic();
        $categories = Category::all();
        return view('welcome', compact('produk', 'categories'));
    }

    // Detail produk
    public function show($id)
    {
        $produk = $this->produkService->getProdukById($id);
        return view('produk.show', compact('produk'));
    }

    // Search produk
    public function search(Request $request)
    {
        $query = $request->input('q');
        $produk = $this->produkService->searchProduk($query);
        $categories = Category::all();

        return view('welcome', compact('produk', 'categories'));
    }
}

### RegisteerController

<?php

namespace App\Http\Controllers;

use App\Models\User;
use Illuminate\Support\Facades\Hash;
use Illuminate\Http\Request;

class RegisterController extends Controller
{
    public function store(Request $request)
    {
        // validasi dulu
        $request->validate([
            'name' => 'required|string|max:255',
            'email' => 'required|email|unique:users,email',
            'password' => 'required|confirmed|min:6',
        ]);

        // buat user baru, selalu role = 'user'
        User::create([
            'name' => $request->name,
            'email' => $request->email,
            'password' => Hash::make($request->password),
            'role' => 'user', // penting! jangan kasih 'admin' di sini
        ]);

        return redirect('/login')->with('success', 'Akun berhasil dibuat. Silakan login.');
    }
}

###Service controller
<?php

namespace App\Http\Controllers;

use App\Services\ProdukService;
use App\Services\CategoryService;
use Illuminate\Http\Request;

class ServiceController extends Controller
{
    /**
     * Display list of available services
     */
    public function index()
    {
        $services = [
            [
                'id' => 1,
                'name' => 'Produk Service',
                'description' => 'Service untuk mengelola produk termasuk CRUD, search, dan filter',
                'methods' => [
                    'getAllProduk($category_id = null)' => 'Dapatkan semua produk dengan pagination',
                    'getAllProdukPublic($category_id = null)' => 'Dapatkan semua produk tanpa pagination (untuk publik)',
                    'getProdukById($id)' => 'Dapatkan detail produk berdasarkan ID',
                    'searchProduk($query)' => 'Search produk berdasarkan nama atau kategori',
                    'createProduk(array $data)' => 'Buat produk baru dengan upload foto',
                    'updateProduk($id, array $data)' => 'Update produk dengan penggantian foto',
                    'deleteProduk($id)' => 'Hapus produk dan file foto-nya',
                ],
                'icon' => 'bi-bag',
                'color' => '#ee4d2d',
                'file' => 'app/Services/ProdukService.php'
            ],
            [
                'id' => 2,
                'name' => 'Category Service',
                'description' => 'Service untuk mengelola kategori produk dengan operasi CRUD lengkap',
                'methods' => [
                    'getAllCategory()' => 'Dapatkan semua kategori',
                    'getCategoryById($id)' => 'Dapatkan detail kategori berdasarkan ID',
                    'createCategory(array $data)' => 'Buat kategori baru',
                    'updateCategory($id, array $data)' => 'Update kategori yang ada',
                    'deleteCategory($id)' => 'Hapus kategori',
                ],
                'icon' => 'bi-tags',
                'color' => '#25365f',
                'file' => 'app/Services/CategoryService.php'
            ],
        ];

        return view('services.index', compact('services'));
    }

    /**
     * Show service detail
     */
    public function show($id)
    {
        $services = [
            [
                'id' => 1,
                'name' => 'Produk Service',
                'description' => 'Service untuk mengelola produk termasuk CRUD, search, dan filter',
                'methods' => [
                    'getAllProduk($category_id = null)' => 'Dapatkan semua produk dengan pagination',
                    'getAllProdukPublic($category_id = null)' => 'Dapatkan semua produk tanpa pagination (untuk publik)',
                    'getProdukById($id)' => 'Dapatkan detail produk berdasarkan ID',
                    'searchProduk($query)' => 'Search produk berdasarkan nama atau kategori',
                    'createProduk(array $data)' => 'Buat produk baru dengan upload foto',
                    'updateProduk($id, array $data)' => 'Update produk dengan penggantian foto',
                    'deleteProduk($id)' => 'Hapus produk dan file foto-nya',
                ],
                'icon' => 'bi-bag',
                'color' => '#ee4d2d',
                'file' => 'app/Services/ProdukService.php'
            ],
            [
                'id' => 2,
                'name' => 'Category Service',
                'description' => 'Service untuk mengelola kategori produk dengan operasi CRUD lengkap',
                'methods' => [
                    'getAllCategory()' => 'Dapatkan semua kategori',
                    'getCategoryById($id)' => 'Dapatkan detail kategori berdasarkan ID',
                    'createCategory(array $data)' => 'Buat kategori baru',
                    'updateCategory($id, array $data)' => 'Update kategori yang ada',
                    'deleteCategory($id)' => 'Hapus kategori',
                ],
                'icon' => 'bi-tags',
                'color' => '#25365f',
                'file' => 'app/Services/CategoryService.php'
            ],
        ];

        $service = collect($services)->firstWhere('id', $id);

        if (!$service) {
            abort(404, 'Service tidak ditemukan');
        }

        return view('services.show', compact('service'));
    }
}


###ProdukApiController.php

<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Produk;
use Illuminate\Http\Response;

class ProdukApiController extends Controller
{
    public function index()
    {
        return response()->json([
            'success' => true,
            'data' => Produk::with('category')->get(),
            'message' => 'Semua produk berhasil diambil'
        ]);
    }

    public function show($id)
    {
        $produk = Produk::with('category')->find($id);
        
        if(!$produk) {
            return response()->json([
                'success' => false,
                'message' => 'Produk tidak ditemukan'
            ], Response::HTTP_NOT_FOUND);
        }

        return response()->json([
            'success' => true,
            'data' => $produk
        ]);
    }
}
```

---

## 🛣️ ROUTES (URL MAPPING)

### Apa itu Routes?
Routes menghubungkan URL dengan Controller/Method. Menentukan:
- ✅ URL yang diakses
- ✅ HTTP Method (GET, POST, PUT, DELETE)
- ✅ Controller & Method yang dijalankan

### Web.php
```php
// routes/web.php - Routes untuk web browser
// routes/api.php - Routes untuk API
// routes/console.php - Artisan Commands
```

### HTTP Methods
| Method | Fungsi | Contoh |
|--------|--------|--------|
| **GET** | Ambil data | Membuka halaman, search |
| **POST** | Kirim data baru | Form submit, create |
| **PUT** | Update seluruh data | Update form |
| **PATCH** | Update sebagian data | Partial update |
| **DELETE** | Hapus data | Delete record |

### Routes dalam Proyek Ini

```web.php
<?php

use Illuminate\Support\Facades\Route;
use App\Http\Controllers\AuthController;
use App\Http\Controllers\ProdukController;
use App\Http\Controllers\CategoryController;
use App\Http\Controllers\PublicController;
use App\Http\Controllers\ServiceController;

/*
|--------------------------------------------------------------------------
| PUBLIC (TANPA LOGIN)
|--------------------------------------------------------------------------
*/
Route::get('/', [PublicController::class, 'index'])->name('welcome');
Route::get('/produk/{id}', [PublicController::class, 'show'])->name('produk.show');
Route::get('/search', [PublicController::class, 'search'])->name('produk.search');

/*
|--------------------------------------------------------------------------
| AUTH (GUEST ONLY)
|--------------------------------------------------------------------------
*/
Route::middleware('guest')->group(function () {
    Route::get('/login', [AuthController::class, 'login'])->name('login');
    Route::post('/login', [AuthController::class, 'authenticate']);
    Route::get('/register', [AuthController::class, 'register'])->name('register');
    Route::post('/register', [AuthController::class, 'storeRegister']);
});

/*
|--------------------------------------------------------------------------
| ADMIN / DASHBOARD (WAJIB LOGIN)
|--------------------------------------------------------------------------
*/
Route::middleware('auth')->group(function () {
    Route::get('/home', function () {
        return view('home', [
            'totalProduk' => \App\Models\Produk::count(),
            'totalUser' => \App\Models\User::count(),
            'totalKategori' => \App\Models\Category::count(),
        ]);
    })->name('home');
    
    Route::post('/logout', [AuthController::class, 'logout'])->name('logout');
    
    Route::resource('produk', ProdukController::class);
    Route::resource('category', CategoryController::class);
    Route::resource('services', ServiceController::class)->only(['index', 'show']);
});
---

## 🔐 AUTHENTICATION (LOGIN & REGISTER)

### Sistem Autentikasi

Laravel memiliki built-in authentication system. Setup:

```bash
# Generate Auth scaffolding (kalau belum)
php artisan make:auth
```

### Login Flow
```
User Input Email + Password
           ↓
   Validate Input
           ↓
Find User by Email
           ↓
Check Password Hash
           ↓
Login Berhasil → Redirect ke Dashboard
Login Gagal → Kembali dengan Error Message
```

### Password Hashing
```php
use Illuminate\Support\Facades\Hash;

// Hash password (saat register)
$hashedPassword = Hash::make($password);  // bcrypt algorithm

// Verify password (saat login)
if (Hash::check($inputPassword, $user->password)) {
    // Password match
}
```

### Auth Facades

```php
use Illuminate\Support\Facades\Auth;

// Check jika user sudah login
if (Auth::check()) {
    // User sudah login
}

// Get user yang sedang login
$user = Auth::user();
echo $user->name;

// Login user secara manual
Auth::login($user);

// Logout user
Auth::logout();

// Get user ID
$userId = Auth::id();
```

### Protecting Routes

```php
// Middleware 'auth' = hanya user yang login
Route::middleware('auth')->group(function () {
    Route::get('/dashboard', [DashboardController::class, 'index']);
});

// Middleware 'guest' = hanya user yang belum login
Route::middleware('guest')->group(function () {
    Route::get('/login', [AuthController::class, 'login']);
});
```

### Accessing Authenticated User in View

```blade
@if (Auth::check())
    <p>Selamat datang, {{ Auth::user()->name }}!</p>
    <form action="{{ route('logout') }}" method="POST">
        @csrf
        <button>Logout</button>
    </form>
@else
    <a href="{{ route('login') }}">Login</a>
@endif
```

---

## 🎨 VIEWS & BLADE TEMPLATE

### Apa itu Blade?
Blade adalah template engine Laravel. Features:
- ✅ Syntax sederhana
- ✅ Control structure (@if, @foreach, dll)
- ✅ Model binding
- ✅ Component
- ✅ Slot untuk reusable code

### File Lokasi
- Views: `resources/views/`
- Layouts: `resources/views/layout/`
- Components: `resources/views/components/`

### Welcome.blade.php

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Shopee Clone | Premium Shopping Experience</title>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.1/font/bootstrap-icons.css" rel="stylesheet">
<style>
:root {
    --primary: #ee4d2d;
    --primary-light: #ff6b35;
    --primary-dark: #d63c1f;
    --secondary: #25365f;
    --gray-bg: #f8f9fa;
    --dark: #1a1a1a;
    --text-light: #6c757d;
    --success: #10b981;
    --warning: #f59e0b;
    --danger: #ef4444;
    --card-shadow: 0 8px 32px rgba(0,0,0,0.08);
    --card-shadow-hover: 0 16px 48px rgba(238,77,45,0.2);
    --transition: all 0.35s cubic-bezier(0.4, 0, 0.2, 1);
}

* { margin:0; padding:0; box-sizing:border-box; font-family: 'Poppins', sans-serif; }
html { scroll-behavior: smooth; }
body { background: linear-gradient(135deg, var(--gray-bg) 0%, #ffffff 100%); color: var(--dark); }
a { text-decoration: none; color: inherit; }

/* ======================== HEADER ======================== */
header {
    background: linear-gradient(135deg, var(--secondary) 0%, var(--primary) 100%);
    color: #fff;
    padding: 16px 40px;
    box-shadow: 0 4px 20px rgba(0,0,0,0.1);
    position: sticky;
    top: 0;
    z-index: 100;
}

.header-container {
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 20px;
    max-width: 1400px;
    margin: 0 auto;
}

.logo {
    font-size: 32px;
    font-weight: 700;
    letter-spacing: -1px;
    background: linear-gradient(135deg, #fff 0%, #f0f0f0 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    display: flex;
    align-items: center;
    gap: 8px;
}

.search-box {
    flex: 1;
    display: flex;
    max-width: 500px;
    gap: 0;
}

.search-box input {
    flex: 1;
    padding: 12px 18px;
    border: none;
    border-radius: 8px 0 0 8px;
    outline: none;
    font-size: 14px;
    background: rgba(255,255,255,0.95);
    transition: var(--transition);
}

.search-box input:focus {
    background: #fff;
    box-shadow: inset 0 0 0 2px var(--primary);
}

.search-box button {
    padding: 12px 24px;
    border: none;
    background: linear-gradient(135deg, var(--primary-light) 0%, var(--primary) 100%);
    color: #fff;
    cursor: pointer;
    border-radius: 0 8px 8px 0;
    transition: var(--transition);
    font-weight: 600;
    display: flex;
    align-items: center;
    gap: 8px;
}

.search-box button:hover {
    transform: translateX(2px);
    box-shadow: 0 8px 20px rgba(238,77,45,0.3);
}

.menu {
    display: flex;
    gap: 16px;
    align-items: center;
    flex-wrap: wrap;
}

.menu a, .menu span {
    font-weight: 500;
    font-size: 14px;
    padding: 6px 12px;
    border-radius: 6px;
    transition: var(--transition);
    display: flex;
    align-items: center;
    gap: 6px;
}

.menu a:hover {
    background: rgba(255,255,255,0.15);
    transform: translateY(-2px);
}

.menu button {
    background: rgba(255,255,255,0.2);
    border: 1px solid rgba(255,255,255,0.3);
    color: #fff;
    padding: 6px 14px;
    border-radius: 6px;
    cursor: pointer;
    font-weight: 500;
    transition: var(--transition);
}

.menu button:hover {
    background: rgba(255,255,255,0.3);
    transform: translateY(-2px);
}

.cart-badge {
    position: relative;
    display: inline-flex;
    align-items: center;
    gap: 6px;
}

.cart-count {
    position: absolute;
    top: -8px;
    right: -8px;
    background: var(--danger);
    color: #fff;
    width: 24px;
    height: 24px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 11px;
    font-weight: 700;
}

/* ======================== HERO SECTION ======================== */
.hero {
    margin: 30px auto;
    max-width: 1400px;
    border-radius: 16px;
    overflow: hidden;
    box-shadow: var(--card-shadow-hover);
    position: relative;
    height: 400px;
}

.hero-carousel {
    position: relative;
    width: 100%;
    height: 100%;
}

.hero-slide {
    width: 100%;
    height: 100%;
    position: absolute;
    inset: 0;
    opacity: 0;
    transition: opacity 0.8s cubic-bezier(0.4, 0, 0.2, 1);
}

.hero-slide.active {
    opacity: 1;
}

.hero-slide img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.6s cubic-bezier(0.4, 0, 0.2, 1);
    filter: brightness(0.95);
}

.hero-slide.active img {
    animation: heroZoom 8s ease-out;
}

.hero-overlay {
    position: absolute;
    inset: 0;
    background: linear-gradient(135deg, rgba(238,77,45,0.3) 0%, rgba(37,54,95,0.3) 100%);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 2;
}

.hero-content {
    text-align: center;
    color: #fff;
    animation: slideUp 0.6s ease-out;
}

.hero-content h1 {
    font-size: 48px;
    font-weight: 700;
    margin-bottom: 12px;
    text-shadow: 0 4px 12px rgba(0,0,0,0.3);
}

.hero-content p {
    font-size: 18px;
    margin-bottom: 24px;
    text-shadow: 0 2px 8px rgba(0,0,0,0.3);
    opacity: 0.95;
}

.hero-btn {
    display: inline-block;
    padding: 12px 30px;
    background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
    color: #fff;
    border-radius: 10px;
    font-weight: 700;
    text-decoration: none;
    transition: var(--transition);
    box-shadow: 0 8px 20px rgba(238,77,45,0.3);
}

.hero-btn:hover {
    transform: translateY(-3px);
    box-shadow: 0 12px 32px rgba(238,77,45,0.4);
}

.hero-nav {
    position: absolute;
    bottom: 20px;
    left: 50%;
    transform: translateX(-50%);
    display: flex;
    gap: 8px;
    z-index: 3;
}

.hero-dot {
    width: 12px;
    height: 12px;
    border-radius: 50%;
    background: rgba(255,255,255,0.5);
    cursor: pointer;
    transition: var(--transition);
    border: 2px solid rgba(255,255,255,0.3);
}

.hero-dot.active {
    background: #fff;
    transform: scale(1.2);
}

.hero-nav button {
    position: absolute;
    top: 50%;
    transform: translateY(-50%);
    background: rgba(0,0,0,0.3);
    color: #fff;
    border: none;
    padding: 12px 16px;
    font-size: 20px;
    cursor: pointer;
    border-radius: 50%;
    transition: var(--transition);
    z-index: 3;
    width: 50px;
    height: 50px;
    display: flex;
    align-items: center;
    justify-content: center;
}

.hero-nav button:hover {
    background: rgba(0,0,0,0.6);
    transform: translateY(-50%) scale(1.1);
}

.hero-prev {
    left: 20px;
}

.hero-next {
    right: 20px;
}

@keyframes heroZoom {
    from {
        transform: scale(1);
    }
    to {
        transform: scale(1.05);
    }
}

/* ======================== CATEGORY FILTER ======================== */
.category-filter-wrapper {
    margin: 40px auto;
    max-width: 1400px;
    padding: 0 20px;
}

.filter-header {
    display: flex;
    align-items: center;
    gap: 12px;
    margin-bottom: 20px;
    font-size: 18px;
    font-weight: 600;
    color: var(--dark);
}

.filter-header i {
    color: var(--primary);
    font-size: 24px;
}

.category-filter {
    display: flex;
    gap: 10px;
    flex-wrap: wrap;
    scroll-behavior: smooth;
}

.category-filter button {
    padding: 8px 16px;
    border: 2px solid #e5e7eb;
    border-radius: 12px;
    background: #fff;
    cursor: pointer;
    transition: var(--transition);
    font-size: 13px;
    font-weight: 500;
    color: var(--text-light);
    white-space: nowrap;
    position: relative;
    overflow: hidden;
}

.category-filter button::before {
    content: '';
    position: absolute;
    inset: 0;
    background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
    z-index: -1;
    transform: scaleX(0);
    transform-origin: left;
    transition: transform 0.4s cubic-bezier(0.4, 0, 0.2, 1);
}

.category-filter button:hover,
.category-filter button.active {
    border-color: var(--primary);
    color: #fff;
    box-shadow: 0 8px 20px rgba(238,77,45,0.2);
    transform: translateY(-2px);
}

.category-filter button.active::before,
.category-filter button:hover::before {
    transform: scaleX(1);
}

/* ======================== PRODUCT SECTION ======================== */
.container {
    max-width: 1400px;
    margin: 40px auto;
    padding: 0 20px;
}

.section-title {
    font-size: 28px;
    margin-bottom: 8px;
    font-weight: 700;
    color: var(--dark);
    display: flex;
    align-items: center;
    gap: 10px;
}

.section-title i {
    color: var(--primary);
    font-size: 32px;
}

.section-subtitle {
    font-size: 14px;
    color: var(--text-light);
    margin-bottom: 30px;
}

.products {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
    gap: 24px;
}

.product-card {
    background: #fff;
    border-radius: 16px;
    overflow: hidden;
    cursor: pointer;
    display: flex;
    flex-direction: column;
    opacity: 0;
    transform: translateY(30px);
    transition: var(--transition);
    position: relative;
    box-shadow: 0 4px 12px rgba(0,0,0,0.05);
    border: 1px solid rgba(0,0,0,0.02);
}

.product-card.visible {
    opacity: 1;
    transform: translateY(0);
}

.product-card:hover {
    transform: translateY(-12px);
    box-shadow: var(--card-shadow-hover);
}

.product-image-wrapper {
    position: relative;
    width: 100%;
    height: 200px;
    overflow: hidden;
    background: linear-gradient(135deg, #f3f4f6 0%, #e5e7eb 100%);
}

.product-card img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: var(--transition);
}

.product-card:hover img {
    transform: scale(1.1);
}

.product-badge {
    position: absolute;
    top: 12px;
    right: 12px;
    background: var(--primary);
    color: #fff;
    padding: 4px 10px;
    border-radius: 8px;
    font-size: 11px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    z-index: 2;
}

.product-body {
    padding: 16px;
    flex: 1;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    gap: 10px;
}

.product-title {
    font-size: 14px;
    font-weight: 600;
    line-height: 1.4;
    height: 42px;
    overflow: hidden;
    color: var(--dark);
}

.product-category {
    font-size: 11px;
    color: var(--primary);
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.5px;
}

.product-description {
    font-size: 12px;
    color: var(--text-light);
    height: 36px;
    overflow: hidden;
    line-height: 1.3;
}

.product-footer {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 8px;
    margin-top: 10px;
    padding-top: 10px;
    border-top: 1px solid #f3f4f6;
}

.product-price {
    color: var(--primary);
    font-weight: 700;
    font-size: 16px;
}

.product-stock {
    font-size: 11px;
    font-weight: 600;
    padding: 4px 8px;
    border-radius: 6px;
    background: #f3f4f6;
}

.product-stock.low {
    background: rgba(245, 158, 11, 0.15);
    color: var(--warning);
}

.product-stock.out {
    background: rgba(239, 68, 68, 0.15);
    color: var(--danger);
}

.add-to-cart {
    margin-top: 12px;
    padding: 10px 0;
    background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
    color: #fff;
    border: none;
    border-radius: 10px;
    font-size: 13px;
    font-weight: 600;
    cursor: pointer;
    transition: var(--transition);
    position: relative;
    overflow: hidden;
}

.add-to-cart::before {
    content: '';
    position: absolute;
    inset: 0;
    background: linear-gradient(135deg, var(--primary-dark) 0%, var(--primary) 100%);
    z-index: -1;
    transform: translateY(100%);
    transition: transform 0.3s ease;
}

.add-to-cart:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 20px rgba(238,77,45,0.3);
}

.add-to-cart:hover::before {
    transform: translateY(0);
}

.add-to-cart:disabled {
    opacity: 0.5;
    cursor: not-allowed;
}

/* ======================== QUICK VIEW MODAL ======================== */
.modal-bg {
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,0.6);
    display: none;
    justify-content: center;
    align-items: center;
    z-index: 1000;
    backdrop-filter: blur(4px);
}

.modal-bg.active {
    display: flex;
    animation: fadeIn 0.3s ease;
}

.modal-content {
    background: #fff;
    border-radius: 20px;
    max-width: 500px;
    width: 90%;
    padding: 30px;
    position: relative;
    animation: slideUp 0.4s cubic-bezier(0.4, 0, 0.2, 1);
    box-shadow: 0 24px 48px rgba(0,0,0,0.2);
}

.modal-content img {
    width: 100%;
    height: 280px;
    object-fit: cover;
    border-radius: 14px;
    margin-bottom: 20px;
}

.modal-content h3 {
    margin-bottom: 12px;
    font-size: 22px;
    color: var(--dark);
    font-weight: 700;
}

.modal-content p {
    font-size: 14px;
    color: var(--text-light);
    margin-bottom: 14px;
    line-height: 1.6;
}

.modal-content .price {
    color: var(--primary);
    font-weight: 700;
    margin-bottom: 12px;
    font-size: 20px;
}

.modal-close {
    position: absolute;
    top: 16px;
    right: 16px;
    cursor: pointer;
    font-size: 24px;
    font-weight: bold;
    color: var(--text-light);
    background: #f3f4f6;
    width: 40px;
    height: 40px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: var(--transition);
}

.modal-close:hover {
    background: var(--primary);
    color: #fff;
    transform: rotate(90deg);
}

/* ======================== CHECKOUT MODAL ======================== */
#checkoutModal .modal-content {
    max-width: 700px;
    max-height: 90vh;
    overflow-y: auto;
}

.checkout-container {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 30px;
}

.checkout-form-section h3,
.checkout-summary-section h3 {
    font-size: 18px;
    font-weight: 700;
    margin-bottom: 20px;
    color: var(--dark);
    display: flex;
    align-items: center;
    gap: 8px;
}

.checkout-form-section h3 i,
.checkout-summary-section h3 i {
    color: var(--primary);
    font-size: 22px;
}

.form-group {
    margin-bottom: 16px;
}

.form-group label {
    display: block;
    font-weight: 600;
    font-size: 13px;
    color: var(--dark);
    margin-bottom: 8px;
}

.form-group input,
.form-group select,
.form-group textarea {
    width: 100%;
    padding: 10px 14px;
    border: 2px solid #e5e7eb;
    border-radius: 8px;
    font-size: 13px;
    font-family: 'Poppins', sans-serif;
    transition: var(--transition);
    background: #fff;
}

.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
    border-color: var(--primary);
    outline: none;
    box-shadow: 0 0 0 3px rgba(238,77,45,0.1);
}

.form-group textarea {
    resize: vertical;
    min-height: 60px;
}

.form-group-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
}

.payment-methods {
    display: flex;
    flex-direction: column;
    gap: 10px;
}

.payment-option {
    padding: 12px;
    border: 2px solid #e5e7eb;
    border-radius: 8px;
    cursor: pointer;
    transition: var(--transition);
    display: flex;
    align-items: center;
    gap: 10px;
    background: #fff;
}

.payment-option input {
    width: auto;
    cursor: pointer;
}

.payment-option:hover {
    border-color: var(--primary);
    background: rgba(238,77,45,0.05);
}

.payment-option.selected {
    border-color: var(--primary);
    background: rgba(238,77,45,0.1);
}

.payment-label {
    flex: 1;
    font-weight: 600;
    color: var(--dark);
    font-size: 13px;
}

.checkout-summary-section {
    background: #f8f9fa;
    padding: 20px;
    border-radius: 12px;
    height: fit-content;
    position: sticky;
    top: 20px;
}

.summary-item {
    display: flex;
    gap: 12px;
    margin-bottom: 16px;
    padding-bottom: 16px;
    border-bottom: 1px solid #e5e7eb;
}

.summary-item:last-child {
    border-bottom: none;
    margin-bottom: 0;
    padding-bottom: 0;
}

.summary-item-img {
    width: 60px;
    height: 60px;
    object-fit: cover;
    border-radius: 8px;
    flex-shrink: 0;
}

.summary-item-info {
    flex: 1;
}

.summary-item-name {
    font-weight: 600;
    font-size: 13px;
    color: var(--dark);
    margin-bottom: 4px;
}

.summary-item-price {
    color: var(--primary);
    font-weight: 700;
    font-size: 13px;
}

.summary-item-qty {
    color: var(--text-light);
    font-size: 12px;
}

.summary-divider {
    height: 1px;
    background: #e5e7eb;
    margin: 16px 0;
}

.summary-row {
    display: flex;
    justify-content: space-between;
    margin-bottom: 12px;
    font-size: 13px;
}

.summary-row.total {
    font-weight: 700;
    font-size: 16px;
    color: var(--primary);
    border-top: 2px solid #e5e7eb;
    padding-top: 12px;
    margin-top: 12px;
}

.checkout-actions {
    display: flex;
    gap: 10px;
    margin-top: 20px;
}

.btn-place-order {
    flex: 1;
    padding: 12px;
    background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
    color: #fff;
    border: none;
    border-radius: 8px;
    font-weight: 700;
    cursor: pointer;
    transition: var(--transition);
    font-size: 14px;
}

.btn-place-order:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 20px rgba(238,77,45,0.3);
}

.btn-place-order:disabled {
    opacity: 0.5;
    cursor: not-allowed;
}

.btn-back-cart {
    flex: 1;
    padding: 12px;
    background: #f3f4f6;
    color: var(--dark);
    border: 2px solid #e5e7eb;
    border-radius: 8px;
    font-weight: 700;
    cursor: pointer;
    transition: var(--transition);
    font-size: 14px;
}

.btn-back-cart:hover {
    background: #e5e7eb;
}

.success-icon {
    width: 80px;
    height: 80px;
    background: rgba(16,185,129,0.15);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    margin: 0 auto 20px;
    font-size: 40px;
    color: var(--success);
}

.order-number {
    text-align: center;
    margin-bottom: 20px;
}

.order-number-label {
    color: var(--text-light);
    font-size: 13px;
    margin-bottom: 4px;
}

.order-number-value {
    font-size: 24px;
    font-weight: 700;
    color: var(--dark);
    font-family: 'Courier New', monospace;
    background: #f3f4f6;
    padding: 12px;
    border-radius: 8px;
}

@media(max-width: 768px) {
    .checkout-container {
        grid-template-columns: 1fr;
    }
    
    .checkout-summary-section {
        position: static;
    }
    
    #cartModal .modal-content {
        max-height: 90vh;
    }
}

#cartModal .modal-content {
    max-width: 600px;
    max-height: 85vh;
    overflow: hidden;
    display: flex;
    flex-direction: column;
    padding: 0;
}

#cartModal .modal-close {
    position: absolute;
    top: 16px;
    right: 16px;
    z-index: 10;
}

#cartContent {
    flex: 1;
    overflow-y: auto;
    display: flex;
    flex-direction: column;
}

.cart-header {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 20px;
    border-bottom: 2px solid #f3f4f6;
    font-size: 20px;
    font-weight: 700;
    color: var(--dark);
    flex-shrink: 0;
}

.cart-items {
    display: flex;
    flex-direction: column;
    gap: 12px;
    padding: 20px;
}

.cart-item {
    display: flex;
    gap: 12px;
    padding: 12px;
    background: #f8f9fa;
    border-radius: 12px;
    align-items: flex-start;
}

.cart-item-img {
    width: 80px;
    height: 80px;
    object-fit: cover;
    border-radius: 8px;
    flex-shrink: 0;
}

.cart-item-info {
    flex: 1;
}

.cart-item-name {
    font-weight: 600;
    color: var(--dark);
    margin-bottom: 4px;
    font-size: 14px;
}

.cart-item-price {
    color: var(--primary);
    font-weight: 700;
    font-size: 16px;
    margin-bottom: 8px;
}

.cart-item-qty {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 13px;
}

.qty-btn {
    background: #fff;
    border: 1px solid #e5e7eb;
    width: 24px;
    height: 24px;
    border-radius: 4px;
    cursor: pointer;
    transition: var(--transition);
    display: flex;
    align-items: center;
    justify-content: center;
}

.qty-btn:hover {
    background: var(--primary);
    color: #fff;
    border-color: var(--primary);
}

.cart-remove {
    background: rgba(239,68,68,0.1);
    color: var(--danger);
    border: none;
    padding: 4px 8px;
    border-radius: 4px;
    cursor: pointer;
    font-size: 12px;
    font-weight: 600;
    transition: var(--transition);
    margin-top: 8px;
}

.cart-remove:hover {
    background: rgba(239,68,68,0.2);
}

.cart-empty {
    text-align: center;
    padding: 40px 20px;
    color: var(--text-light);
}

.cart-empty i {
    font-size: 48px;
    display: block;
    margin-bottom: 12px;
    opacity: 0.3;
}

.cart-summary {
    border-top: 2px solid #f3f4f6;
    padding: 16px 20px;
    background: #f8f9fa;
    flex-shrink: 0;
}

.cart-total {
    display: flex;
    justify-content: space-between;
    margin-bottom: 12px;
    font-size: 16px;
}

.cart-total-amount {
    font-weight: 700;
    color: var(--primary);
    font-size: 20px;
}

.cart-actions {
    display: flex;
    gap: 10px;
    padding: 16px 20px;
    background: #fff;
    border-top: 2px solid #f3f4f6;
    flex-shrink: 0;
}

.btn-checkout {
    flex: 1;
    padding: 12px;
    background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
    color: #fff;
    border: none;
    border-radius: 10px;
    font-weight: 700;
    cursor: pointer;
    transition: var(--transition);
}

.btn-checkout:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 20px rgba(238,77,45,0.3);
}

.btn-continue-shopping {
    flex: 1;
    padding: 12px;
    background: #f3f4f6;
    color: var(--dark);
    border: 2px solid #e5e7eb;
    border-radius: 10px;
    font-weight: 700;
    cursor: pointer;
    transition: var(--transition);
}

.btn-continue-shopping:hover {
    background: #e5e7eb;
}

/* ======================== FOOTER ======================== */
footer {
    background: linear-gradient(135deg, var(--secondary) 0%, #1f2937 100%);
    margin-top: 60px;
    padding: 40px 20px;
    text-align: center;
    color: rgba(255,255,255,0.8);
    border-top: 2px solid rgba(238,77,45,0.2);
}

footer a {
    color: var(--primary-light);
    transition: var(--transition);
}

footer a:hover {
    color: #fff;
    text-decoration: underline;
}

/* ======================== ANIMATIONS ======================== */
@keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
}

@keyframes slideUp {
    from {
        opacity: 0;
        transform: translateY(30px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

@keyframes pulse {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.5; }
}

/* ======================== RESPONSIVE ======================== */
@media(max-width: 768px) {
    header { padding: 12px 20px; }
    .header-container { gap: 12px; }
    .logo { font-size: 24px; }
    .search-box { max-width: 100%; }
    .hero { height: 250px; margin: 20px auto; }
    .products { grid-template-columns: repeat(auto-fill, minmax(160px, 1fr)); gap: 16px; }
    .product-card img { height: 140px; }
    .section-title { font-size: 20px; }
    .modal-content { width: 95%; padding: 20px; }
    .modal-content img { height: 200px; }
}

@media(max-width: 480px) {
    .header-container { flex-direction: column; }
    .search-box { max-width: 100%; }
    .menu { width: 100%; justify-content: space-around; }
    .hero { height: 200px; }
    .category-filter { gap: 6px; }
    .category-filter button { padding: 6px 12px; font-size: 12px; }
    .products { grid-template-columns: repeat(auto-fill, minmax(140px, 1fr)); }
}
</style>
</head>
<body>

<!-- ========== HEADER ========== -->
<header>
<div class="header-container">
    <div class="logo">
        <i class="bi bi-shop"></i> Shopee
    </div>

    <form action="{{ route('produk.search') }}" method="GET" class="search-box">
        <input type="text" name="q" placeholder="🔍 Cari produk yang kamu inginkan..." value="{{ request('q') }}">
        <button type="submit"><i class="bi bi-search"></i> Cari</button>
    </form>

    <div class="menu">
        @guest
            <a href="{{ route('login') }}"><i class="bi bi-box-arrow-in-right"></i> Login</a>
            <a href="{{ route('register') }}"><i class="bi bi-person-plus"></i> Register</a>
        @endguest
        <a href="javascript:void(0)" onclick="openCart()" class="cart-badge">
            <i class="bi bi-bag"></i> Keranjang
            <span class="cart-count" id="cartCount">0</span>
        </a>
        @auth
            <span><i class="bi bi-person-circle"></i> {{ auth()->user()->name }}</span>
            <a href="{{ route('home') }}"><i class="bi bi-speedometer2"></i> Dashboard</a>
            <form action="{{ route('logout') }}" method="POST" style="display:inline;">
                @csrf
                <button><i class="bi bi-box-arrow-right"></i> Logout</button>
            </form>
        @endauth
    </div>
</div>
</header>

<!-- ========== HERO SECTION ========== -->
<section class="hero">
    <div class="hero-carousel" id="heroCarousel">
        <div class="hero-slide active">
            <img src="https://images.unsplash.com/photo-1607082348824-0a96f2a4b9da?w=1400&h=400&fit=crop" alt="Banner Promo">
            <div class="hero-overlay">
                <div class="hero-content">
                    <h1><i class="bi bi-lightning-fill"></i> Flash Sale Hari Ini!</h1>
                    <p>Diskon hingga 70% untuk produk pilihan</p>
                    <a href="https://shopee.co.id/flash_sale?promotionId=230054907101185" class="hero-btn"><i class="bi bi-bag-check"></i> Belanja Sekarang</a>
                </div>
            </div>
        </div>
        <div class="hero-slide">
            <img src="https://images.unsplash.com/photo-1556740738-b6a63e27c4df?w=1400&h=400&fit=crop" alt="Banner Promo">
            <div class="hero-overlay">
                <div class="hero-content">
                    <h1><i class="bi bi-gift"></i> Gratis Ongkos Kirim</h1>
                    <p>Untuk pembelian di atas Rp 100.000</p>
                    <a href="https://shopee.co.id/" class="hero-btn"><i class="bi bi-truck"></i> Lihat Penawaran</a>
                </div>
            </div>
        </div>
        <div class="hero-slide">
            <img src="https://images.unsplash.com/photo-1607082348824-0a96f2a4b9da?w=1400&h=400&fit=crop" alt="Banner Promo">
            <div class="hero-overlay">
                <div class="hero-content">
                    <h1><i class="bi bi-star-fill"></i> Produk Terpopuler</h1>
                    <p>Temukan koleksi terbaru kami minggu ini</p>
                    <a href="https://shopee.co.id/top_products?catId=ID_MPI_V2_c83ff9c5ed18ab66d8ae09a2b65d3c54%3Atop_sold" class="hero-btn"><i class="bi bi-search"></i> Jelajahi Koleksi</a>
                </div>
            </div>
        </div>
    </div>
    <div class="hero-nav">
        <button class="hero-prev" onclick="prevSlide()"><i class="bi bi-chevron-left"></i></button>
        <button class="hero-next" onclick="nextSlide()"><i class="bi bi-chevron-right"></i></button>
        <span class="hero-dot active" onclick="goToSlide(0)"></span>
        <span class="hero-dot" onclick="goToSlide(1)"></span>
        <span class="hero-dot" onclick="goToSlide(2)"></span>
    </div>
</section>

<!-- ========== CATEGORY FILTER ========== -->
<section class="category-filter-wrapper">
    <div class="filter-header">
        <i class="bi bi-tags"></i> Jelajahi Kategori
    </div>
    <div class="category-filter">
        <button class="active" data-filter="all">
            <i class="bi bi-grid-3x3-gap"></i> Semua Kategori
        </button>
        @foreach($categories as $cat)
            <button data-filter="{{ $cat->id }}">
                <i class="bi bi-bookmark"></i> {{ $cat->nama_kategori }}
            </button>
        @endforeach
    </div>
</section>

<!-- ========== PRODUCT LIST ========== -->
<section class="container">
<div style="margin-bottom: 30px;">
    <div class="section-title">
        <i class="bi bi-star"></i> Rekomendasi Hari Ini
    </div>
    <div class="section-subtitle">Produk pilihan eksklusif dengan harga terbaik untuk kamu</div>
</div>

<div class="products">
    @forelse ($produk as $item)
    <div class="product-card" data-category="{{ $item->category_id }}" data-nama="{{ $item->nama }}" data-harga="{{ $item->harga }}" data-deskripsi="{{ $item->deskripsi ?? 'Produk berkualitas dari Shopee' }}" data-foto="{{ $item->foto ? asset('images/produk/'.$item->foto) : asset('images/produk/default.png') }}">
        
        <div class="product-image-wrapper">
            @if($item->stok > 10)
                <div class="product-badge">⚡ POPULER</div>
            @elseif($item->stok <= 0)
                <div class="product-badge" style="background: #6c757d;">HABIS</div>
            @endif
            <img src="{{ $item->foto ? asset('images/produk/'.$item->foto) : asset('images/produk/default.png') }}" alt="{{ $item->nama }}">
        </div>

        <div class="product-body">
            <div>
                <div class="product-category">{{ $item->category->nama_kategori ?? 'Uncategorized' }}</div>
                <div class="product-title">{{ $item->nama }}</div>
                <div class="product-description">{{ $item->deskripsi ?? 'Produk berkualitas dengan harga terjangkau' }}</div>
            </div>

            <div class="product-footer">
                <div class="product-price">Rp {{ number_format($item->harga,0,',','.') }}</div>
                <div class="product-stock {{ $item->stok <= 0 ? 'out' : ($item->stok <= 5 ? 'low':'') }}">
                    {{ $item->stok <= 0 ? '❌ HABIS' : ($item->stok <= 5 ? '⚠️ '.$item->stok : '✅ '.$item->stok) }}
                </div>
            </div>

            <button class="add-to-cart" onclick="addToCart({{ $item->id }}, '{{ $item->nama }}', {{ $item->harga }}, '{{ $item->foto ? asset('images/produk/'.$item->foto) : asset('images/produk/default.png') }}')" {{ $item->stok <= 0 ? 'disabled' : '' }}>
                <i class="bi bi-cart-plus"></i> {{ $item->stok <= 0 ? 'Habis' : 'Beli Sekarang' }}
            </button>
        </div>
    </div>
    @empty
    <div style="grid-column: 1/-1; text-align: center; padding: 60px 20px;">
        <i class="bi bi-inbox" style="font-size: 48px; color: #ccc; display: block; margin-bottom: 20px;"></i>
        <p style="color: #999; font-size: 16px;">Belum ada produk tersedia. Silakan cek kembali nanti!</p>
    </div>
    @endforelse
</div>
</section>

<!-- ========== QUICK VIEW MODAL ========== -->
<div class="modal-bg" id="quickViewModal">
    <div class="modal-content">
        <span class="modal-close" onclick="document.getElementById('quickViewModal').classList.remove('active'); document.body.style.overflow='';">&times;</span>
        <img src="" id="modalFoto" alt="Produk">
        <h3 id="modalNama"></h3>
        <p id="modalDeskripsi"></p>
        <div class="price" id="modalHarga"></div>
        <button class="add-to-cart" id="modalAddBtn">
            <i class="bi bi-cart-check"></i> Tambah ke Keranjang
        </button>
    </div>
</div>

<!-- ========== CART MODAL ========== -->
<div class="modal-bg" id="cartModal">
    <div class="modal-content">
        <span class="modal-close" onclick="closeCart()">&times;</span>
        <div class="cart-header">
            <i class="bi bi-bag-check"></i> Keranjang Belanja
        </div>
        <div id="cartContent">
            <div class="cart-items" id="cartItems"></div>
            <div class="cart-summary" id="cartSummary" style="display:none;">
                <div class="cart-total">
                    <span>Subtotal:</span>
                    <span id="subtotal">Rp 0</span>
                </div>
                <div class="cart-total">
                    <span>Ongkir:</span>
                    <span id="shipping">Rp 0</span>
                </div>
                <div class="cart-total">
                    <span>Total:</span>
                    <span class="cart-total-amount" id="totalAmount">Rp 0</span>
                </div>
            </div>
        </div>
        <div class="cart-actions" id="cartActions" style="display:none;">
            <button class="btn-continue-shopping" onclick="closeCart()"><i class="bi bi-shop"></i> Lanjut Belanja</button>
            <button class="btn-checkout" onclick="checkout()"><i class="bi bi-credit-card"></i> Checkout</button>
        </div>
    </div>
</div>

<!-- ========== CHECKOUT MODAL ========== -->
<div class="modal-bg" id="checkoutModal">
    <div class="modal-content">
        <span class="modal-close" onclick="closeCheckout()">&times;</span>
        
        <!-- Checkout Form -->
        <div id="checkoutForm">
            <div class="checkout-container">
                <!-- Form Section -->
                <div class="checkout-form-section">
                    <h3><i class="bi bi-person-check"></i> Detail Pengiriman</h3>
                    
                    <div class="form-group">
                        <label>Nama Lengkap</label>
                        <input type="text" id="fullName" placeholder="Masukkan nama Anda" required>
                    </div>

                    <div class="form-group">
                        <label>Email</label>
                        <input type="email" id="email" placeholder="nama@example.com" required>
                    </div>

                    <div class="form-group">
                        <label>Nomor Telepon</label>
                        <input type="tel" id="phone" placeholder="08xx xxxx xxxx" required>
                    </div>

                    <div class="form-group">
                        <label>Alamat Lengkap</label>
                        <textarea id="address" placeholder="Jalan, nomor, RT/RW, kelurahan, kecamatan, kota, provinsi" required></textarea>
                    </div>

                    <div class="form-group-row">
                        <div class="form-group">
                            <label>Kota/Kabupaten</label>
                            <input type="text" id="city" placeholder="Jakarta" required>
                        </div>
                        <div class="form-group">
                            <label>Kode Pos</label>
                            <input type="text" id="zipcode" placeholder="12345" required>
                        </div>
                    </div>

                    <h3 style="margin-top: 24px;"><i class="bi bi-credit-card"></i> Metode Pembayaran</h3>
                    
                    <div class="payment-methods">
                        <label class="payment-option selected" onclick="selectPayment('transfer')">
                            <input type="radio" name="payment" value="transfer" checked>
                            <span class="payment-label"><i class="bi bi-bank"></i> Transfer Bank</span>
                        </label>
                        <label class="payment-option" onclick="selectPayment('emoney')">
                            <input type="radio" name="payment" value="emoney">
                            <span class="payment-label"><i class="bi bi-wallet2"></i> E-Wallet</span>
                        </label>
                        <label class="payment-option" onclick="selectPayment('cod')">
                            <input type="radio" name="payment" value="cod">
                            <span class="payment-label"><i class="bi bi-cash-coin"></i> Bayar di Tempat (COD)</span>
                        </label>
                    </div>
                </div>

                <!-- Summary Section -->
                <div class="checkout-summary-section">
                    <h3><i class="bi bi-receipt"></i> Ringkasan Pesanan</h3>
                    
                    <div id="summaryItems"></div>
                    
                    <div class="summary-divider"></div>
                    
                    <div class="summary-row">
                        <span>Subtotal:</span>
                        <span id="checkoutSubtotal">Rp 0</span>
                    </div>
                    <div class="summary-row">
                        <span>Ongkir:</span>
                        <span id="checkoutShipping">Rp 0</span>
                    </div>
                    <div class="summary-row total">
                        <span>Total Bayar:</span>
                        <span id="checkoutTotal">Rp 0</span>
                    </div>

                    <div class="checkout-actions">
                        <button class="btn-back-cart" onclick="backToCart()"><i class="bi bi-arrow-left"></i> Kembali</button>
                        <button class="btn-place-order" onclick="placeOrder()"><i class="bi bi-check-circle"></i> Pesan Sekarang</button>
                    </div>
                </div>
            </div>
        </div>

        <!-- Success Message -->
        <div id="checkoutSuccess" style="display:none; text-align: center;">
            <div class="success-icon"><i class="bi bi-check-circle-fill"></i></div>
            
            <h2 style="margin-bottom: 20px; color: var(--dark);">Pesanan Berhasil!</h2>
            
            <div class="order-number">
                <div class="order-number-label">Nomor Pesanan</div>
                <div class="order-number-value" id="orderNumber">#ORD-2026020300001</div>
            </div>

            <div style="background: #f8f9fa; padding: 16px; border-radius: 8px; margin-bottom: 20px; text-align: left;">
                <p style="margin-bottom: 12px; color: var(--dark); font-weight: 600;">Detail Pesanan:</p>
                <p style="margin-bottom: 8px; color: var(--text-light); font-size: 13px;">
                    <strong>Status:</strong> Menunggu pembayaran
                </p>
                <p style="color: var(--text-light); font-size: 13px;">
                    <strong>Estimasi Pengiriman:</strong> 3-5 hari kerja
                </p>
            </div>

            <div style="background: rgba(16,185,129,0.1); padding: 14px; border-radius: 8px; margin-bottom: 20px; text-align: left; border-left: 4px solid var(--success);">
                <p style="color: var(--success); font-size: 13px; margin: 0;">
                    <i class="bi bi-info-circle"></i> Kami akan mengirimkan detail pembayaran ke email Anda
                </p>
            </div>

            <button class="btn-checkout" onclick="finishCheckout()" style="width: 100%; margin-bottom: 10px;">
                <i class="bi bi-home"></i> Kembali ke Beranda
            </button>
        </div>
    </div>
</div>

<!-- ========== FOOTER ========== -->
<footer>
    <div style="margin-bottom: 15px;">
        <strong style="color: #fff; font-size: 16px;">© 2026 Shopee Clone</strong> - Belanja Online Terpercaya
    </div>
    <p style="font-size: 12px; opacity: 0.7;">
        Dibuat dengan ❤️ menggunakan <strong>Laravel</strong> & <strong>Bootstrap</strong>
    </p>
</footer>

<script>
// ========== CART MANAGEMENT ==========
let cart = JSON.parse(localStorage.getItem('shopeeCart')) || [];

function saveCart() {
    localStorage.setItem('shopeeCart', JSON.stringify(cart));
    updateCartCount();
}

function updateCartCount() {
    document.getElementById('cartCount').textContent = cart.length;
}

function addToCart(id, nama, harga, foto) {
    const existing = cart.find(item => item.id === id);
    
    if(existing) {
        existing.qty++;
    } else {
        cart.push({ id, nama, harga, foto, qty: 1 });
    }
    
    saveCart();
    showNotification(`${nama} ditambahkan ke keranjang!`, 'success');
}

function removeFromCart(id) {
    cart = cart.filter(item => item.id !== id);
    saveCart();
    renderCart();
}

function updateQty(id, qty) {
    const item = cart.find(item => item.id === id);
    if(item) {
        item.qty = Math.max(1, qty);
        saveCart();
        renderCart();
    }
}

function openCart() {
    renderCart();
    document.getElementById('cartModal').classList.add('active');
    document.body.style.overflow = 'hidden';
}

function closeCart() {
    document.getElementById('cartModal').classList.remove('active');
    document.body.style.overflow = '';
}

function renderCart() {
    const cartItems = document.getElementById('cartItems');
    const cartSummary = document.getElementById('cartSummary');
    const cartActions = document.getElementById('cartActions');
    
    if(cart.length === 0) {
        cartItems.innerHTML = '<div class="cart-empty"><i class="bi bi-bag-x"></i><p>Keranjang belanja kosong</p></div>';
        cartSummary.style.display = 'none';
        cartActions.style.display = 'none';
        return;
    }
    
    cartItems.innerHTML = cart.map(item => `
        <div class="cart-item">
            <img src="${item.foto}" class="cart-item-img" alt="${item.nama}">
            <div class="cart-item-info">
                <div class="cart-item-name">${item.nama}</div>
                <div class="cart-item-price">Rp ${Number(item.harga).toLocaleString('id-ID')}</div>
                <div class="cart-item-qty">
                    <button class="qty-btn" onclick="updateQty(${item.id}, ${item.qty - 1})">−</button>
                    <span>${item.qty}</span>
                    <button class="qty-btn" onclick="updateQty(${item.id}, ${item.qty + 1})">+</button>
                    <button class="cart-remove" onclick="removeFromCart(${item.id})">Hapus</button>
                </div>
            </div>
        </div>
    `).join('');
    
    const subtotal = cart.reduce((sum, item) => sum + (item.harga * item.qty), 0);
    const shipping = subtotal > 100000 ? 0 : 10000;
    const total = subtotal + shipping;
    
    document.getElementById('subtotal').textContent = 'Rp ' + subtotal.toLocaleString('id-ID');
    document.getElementById('shipping').textContent = shipping === 0 ? 'GRATIS' : 'Rp ' + shipping.toLocaleString('id-ID');
    document.getElementById('totalAmount').textContent = 'Rp ' + total.toLocaleString('id-ID');
    
    cartSummary.style.display = 'block';
    cartActions.style.display = 'flex';
}

function checkout() {
    if(cart.length === 0) {
        alert('Keranjang masih kosong!');
        return;
    }
    
    openCheckout();
}

function openCheckout() {
    document.getElementById('checkoutModal').classList.add('active');
    document.body.style.overflow = 'hidden';
    renderCheckoutSummary();
}

function closeCheckout() {
    document.getElementById('checkoutModal').classList.remove('active');
    document.body.style.overflow = '';
}

function backToCart() {
    closeCheckout();
}

function renderCheckoutSummary() {
    const summaryItems = document.getElementById('summaryItems');
    
    summaryItems.innerHTML = cart.map(item => `
        <div class="summary-item">
            <img src="${item.foto}" class="summary-item-img" alt="${item.nama}">
            <div class="summary-item-info">
                <div class="summary-item-name">${item.nama}</div>
                <div class="summary-item-qty">Qty: ${item.qty}</div>
                <div class="summary-item-price">Rp ${Number(item.harga * item.qty).toLocaleString('id-ID')}</div>
            </div>
        </div>
    `).join('');
    
    const subtotal = cart.reduce((sum, item) => sum + (item.harga * item.qty), 0);
    const shipping = subtotal > 100000 ? 0 : 10000;
    const total = subtotal + shipping;
    
    document.getElementById('checkoutSubtotal').textContent = 'Rp ' + subtotal.toLocaleString('id-ID');
    document.getElementById('checkoutShipping').textContent = shipping === 0 ? 'GRATIS' : 'Rp ' + shipping.toLocaleString('id-ID');
    document.getElementById('checkoutTotal').textContent = 'Rp ' + total.toLocaleString('id-ID');
}

function selectPayment(method) {
    const options = document.querySelectorAll('.payment-option');
    options.forEach(opt => opt.classList.remove('selected'));
    
    event.currentTarget.classList.add('selected');
    document.querySelector(`input[value="${method}"]`).checked = true;
}

function validateCheckoutForm() {
    const fullName = document.getElementById('fullName').value.trim();
    const email = document.getElementById('email').value.trim();
    const phone = document.getElementById('phone').value.trim();
    const address = document.getElementById('address').value.trim();
    const city = document.getElementById('city').value.trim();
    const zipcode = document.getElementById('zipcode').value.trim();
    
    if(!fullName || !email || !phone || !address || !city || !zipcode) {
        showNotification('Mohon isi semua field yang diperlukan', 'error');
        return false;
    }
    
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    if(!emailRegex.test(email)) {
        showNotification('Email tidak valid', 'error');
        return false;
    }
    
    if(phone.length < 10) {
        showNotification('Nomor telepon harus minimal 10 digit', 'error');
        return false;
    }
    
    return true;
}

function placeOrder() {
    if(!validateCheckoutForm()) return;
    
    const fullName = document.getElementById('fullName').value;
    const email = document.getElementById('email').value;
    const phone = document.getElementById('phone').value;
    const address = document.getElementById('address').value;
    const city = document.getElementById('city').value;
    const zipcode = document.getElementById('zipcode').value;
    const payment = document.querySelector('input[name="payment"]:checked').value;
    
    const subtotal = cart.reduce((sum, item) => sum + (item.harga * item.qty), 0);
    const shipping = subtotal > 100000 ? 0 : 10000;
    const total = subtotal + shipping;
    
    const orderNumber = '#ORD-' + Date.now();
    
    // Simpan order ke localStorage
    const order = {
        orderNumber,
        fullName,
        email,
        phone,
        address,
        city,
        zipcode,
        payment,
        items: cart,
        subtotal,
        shipping,
        total,
        date: new Date().toLocaleString('id-ID')
    };
    
    let orders = JSON.parse(localStorage.getItem('orders')) || [];
    orders.push(order);
    localStorage.setItem('orders', JSON.stringify(orders));
    
    // Tampilkan success message
    document.getElementById('checkoutForm').style.display = 'none';
    document.getElementById('checkoutSuccess').style.display = 'block';
    document.getElementById('orderNumber').textContent = orderNumber;
    
    showNotification('Pesanan berhasil dibuat!', 'success');
}

function finishCheckout() {
    // Reset cart
    cart = [];
    saveCart();
    
    // Close modal
    closeCheckout();
    
    // Reset form
    document.getElementById('checkoutForm').style.display = 'block';
    document.getElementById('checkoutSuccess').style.display = 'none';
    document.getElementById('fullName').value = '';
    document.getElementById('email').value = '';
    document.getElementById('phone').value = '';
    document.getElementById('address').value = '';
    document.getElementById('city').value = '';
    document.getElementById('zipcode').value = '';
    
    renderCart();
}

function showNotification(msg, type = 'info') {
    const notif = document.createElement('div');
    const bgColor = type === 'success' ? '#10b981' : (type === 'error' ? '#ef4444' : '#3b82f6');
    const icon = type === 'success' ? '✓' : (type === 'error' ? '✕' : 'ℹ');
    
    notif.style.cssText = `
        position: fixed;
        top: 80px;
        right: 20px;
        background: ${bgColor};
        color: white;
        padding: 14px 20px;
        border-radius: 10px;
        font-weight: 600;
        z-index: 2000;
        animation: slideUp 0.4s ease-out;
        box-shadow: 0 8px 20px rgba(0,0,0,0.2);
        display: flex;
        align-items: center;
        gap: 10px;
    `;
    notif.textContent = msg;
    document.body.appendChild(notif);
    
    setTimeout(() => notif.remove(), 3000);
}

// ========== CAROUSEL HERO ==========
let currentSlide = 0;
const slides = document.querySelectorAll('.hero-slide');
const dots = document.querySelectorAll('.hero-dot');

function showSlide(n) {
    slides.forEach(slide => slide.classList.remove('active'));
    dots.forEach(dot => dot.classList.remove('active'));
    
    slides[n].classList.add('active');
    dots[n].classList.add('active');
}

function nextSlide() {
    currentSlide = (currentSlide + 1) % slides.length;
    showSlide(currentSlide);
}

function prevSlide() {
    currentSlide = (currentSlide - 1 + slides.length) % slides.length;
    showSlide(currentSlide);
}

function goToSlide(n) {
    currentSlide = n;
    showSlide(currentSlide);
}

// Auto-slide every 6 seconds
setInterval(nextSlide, 6000);

// ========== FADE-IN ANIMATION ==========
document.addEventListener('DOMContentLoaded', () => {
    updateCartCount();
    
    const cards = document.querySelectorAll('.product-card');
    const observer = new IntersectionObserver((entries) => {
        entries.forEach(entry => {
            if(entry.isIntersecting) {
                entry.target.classList.add('visible');
                observer.unobserve(entry.target);
            }
        });
    }, { threshold: 0.15 });
    cards.forEach(card => observer.observe(card));

    // ========== CATEGORY FILTER ==========
    const filterBtns = document.querySelectorAll('.category-filter button');
    filterBtns.forEach(btn => {
        btn.addEventListener('click', () => {
            filterBtns.forEach(b => b.classList.remove('active'));
            btn.classList.add('active');
            const cat = btn.dataset.filter;
            cards.forEach(card => {
                if(cat === 'all' || card.dataset.category === cat) {
                    card.style.display = 'flex';
                    setTimeout(() => card.classList.add('visible'), 50);
                } else {
                    card.style.display = 'none';
                    card.classList.remove('visible');
                }
            });
        });
    });

    // ========== QUICK VIEW MODAL ==========
    const modal = document.getElementById('quickViewModal');
    const modalFoto = document.getElementById('modalFoto');
    const modalNama = document.getElementById('modalNama');
    const modalDeskripsi = document.getElementById('modalDeskripsi');
    const modalHarga = document.getElementById('modalHarga');
    const modalClose = modal.querySelector('.modal-close');
    const modalAddBtn = document.getElementById('modalAddBtn');

    cards.forEach(card => {
        const img = card.querySelector('img');
        if(img) {
            img.addEventListener('click', (e) => {
                e.stopPropagation();
                modal.classList.add('active');
                const cardId = card.dataset.category; // This is actually used for filtering only
                modalFoto.src = card.dataset.foto;
                modalNama.textContent = card.dataset.nama;
                modalDeskripsi.textContent = card.dataset.deskripsi;
                modalHarga.textContent = 'Rp ' + Number(card.dataset.harga).toLocaleString('id-ID');
                
                // Extract product ID from data attributes or create a simple one
                const prodId = Math.random(); // In real app, add data-id to card
                modalAddBtn.onclick = () => {
                    addToCart(prodId, card.dataset.nama, card.dataset.harga, card.dataset.foto);
                    modal.classList.remove('active');
                };
                
                document.body.style.overflow = 'hidden';
            });
        }
    });

    modalClose.addEventListener('click', () => {
        modal.classList.remove('active');
        document.body.style.overflow = '';
    });

    modal.addEventListener('click', e => {
        if(e.target === modal) {
            modal.classList.remove('active');
            document.body.style.overflow = '';
        }
    });
});
</script>

</body>
</html>

### home.blade.php

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Admin Dashboard | Shopee Clone</title>

<meta name="viewport" content="width=device-width, initial-scale=1">

<!-- Bootstrap CSS -->
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">

<!-- Bootstrap Icons -->
<link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.1/font/bootstrap-icons.css" rel="stylesheet">

<!-- Poppins Font -->
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">


<style>
    :root {
        --primary: #ee4d2d;
        --primary-light: #ff6b35;
        --primary-dark: #d63c1f;
        --secondary: #25365f;
        --success: #10b981;
        --warning: #f59e0b;
        --danger: #ef4444;
        --gray-bg: #f8f9fa;
        --dark: #1a1a1a;
        --text-light: #6c757d;
        --sidebar-bg: #25365f;
        --sidebar-text: #cfd3e0;
        --card-shadow: 0 8px 32px rgba(0,0,0,0.08);
        --card-shadow-hover: 0 16px 48px rgba(238,77,45,0.15);
        --transition: all 0.35s cubic-bezier(0.4, 0, 0.2, 1);
    }

    * { font-family: 'Poppins', sans-serif; margin: 0; padding: 0; box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body { background: linear-gradient(135deg, var(--gray-bg) 0%, #ffffff 100%); color: var(--dark); }

    /* ======================== SIDEBAR ======================== */
    .sidebar {
        width: 260px;
        min-height: 100vh;
        background: linear-gradient(180deg, var(--sidebar-bg) 0%, #1f2937 100%);
        color: var(--sidebar-text);
        display: flex;
        flex-direction: column;
        box-shadow: 4px 0 20px rgba(0,0,0,0.15);
        position: fixed;
        left: 0;
        top: 0;
        z-index: 1000;
        transition: var(--transition);
    }

    .sidebar-header {
        padding: 24px 20px;
        background: rgba(0,0,0,0.2);
        border-bottom: 2px solid rgba(238,77,45,0.2);
    }

    .sidebar-header h4 {
        margin: 0;
        font-weight: 700;
        font-size: 20px;
        letter-spacing: 0.5px;
        display: flex;
        align-items: center;
        gap: 10px;
        color: #fff;
    }

    .sidebar-header i {
        color: var(--primary-light);
        font-size: 24px;
    }

    .sidebar-menu {
        flex: 1;
        padding: 20px 0;
        overflow-y: auto;
    }

    .sidebar-menu a {
        display: flex;
        align-items: center;
        gap: 12px;
        padding: 14px 20px;
        color: var(--sidebar-text);
        text-decoration: none;
        transition: var(--transition);
        border-left: 3px solid transparent;
        position: relative;
        margin: 6px 10px;
        border-radius: 0 10px 10px 0;
    }

    .sidebar-menu a i {
        font-size: 18px;
        width: 20px;
        text-align: center;
    }

    .sidebar-menu a:hover,
    .sidebar-menu a.active {
        background: rgba(238,77,45,0.15);
        color: #fff;
        border-left-color: var(--primary-light);
        padding-left: 24px;
        box-shadow: inset -3px 0 0 var(--primary);
    }

    .sidebar-footer {
        padding: 20px;
        border-top: 1px solid rgba(255,255,255,0.1);
    }

    .sidebar-footer button {
        width: 100%;
        background: linear-gradient(135deg, var(--danger) 0%, #dc2626 100%);
        border: none;
        color: #fff;
        padding: 10px 16px;
        border-radius: 10px;
        font-weight: 600;
        transition: var(--transition);
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 8px;
    }

    .sidebar-footer button:hover {
        transform: translateY(-2px);
        box-shadow: 0 8px 20px rgba(239,68,68,0.3);
    }

    /* ======================== CONTENT ======================== */
    .content-wrapper {
        margin-left: 260px;
        padding: 30px;
        min-height: 100vh;
        transition: var(--transition);
    }

    /* ======================== TOPBAR ======================== */
    .topbar {
        background: linear-gradient(135deg, #fff 0%, #f9fafb 100%);
        padding: 20px 30px;
        border-bottom: 2px solid rgba(238,77,45,0.1);
        display: flex;
        justify-content: space-between;
        align-items: center;
        border-radius: 12px;
        margin-bottom: 30px;
        box-shadow: var(--card-shadow);
    }

    .topbar-left {
        display: flex;
        align-items: center;
        gap: 12px;
        font-size: 24px;
        font-weight: 700;
        color: var(--dark);
    }

    .topbar-left i {
        color: var(--primary);
    }

    .topbar-right {
        display: flex;
        align-items: center;
        gap: 8px;
        font-weight: 500;
        color: var(--text-light);
        background: rgba(238,77,45,0.08);
        padding: 8px 16px;
        border-radius: 10px;
    }

    /* ======================== STAT CARDS ======================== */
    .stat-card {
        background: #fff;
        border-radius: 16px;
        border: none;
        border-left: 5px solid var(--primary);
        overflow: hidden;
        transition: var(--transition);
        box-shadow: var(--card-shadow);
        position: relative;
    }

    .stat-card::before {
        content: '';
        position: absolute;
        top: 0;
        right: -50px;
        width: 100px;
        height: 100px;
        background: radial-gradient(circle, rgba(238,77,45,0.1) 0%, transparent 70%);
        border-radius: 50%;
    }

    .stat-card:hover {
        transform: translateY(-8px);
        box-shadow: var(--card-shadow-hover);
    }

    .stat-card.success {
        border-left-color: var(--success);
    }

    .stat-card.success .stat-icon {
        color: var(--success);
    }

    .stat-card.warning {
        border-left-color: var(--warning);
    }

    .stat-card.warning .stat-icon {
        color: var(--warning);
    }

    .stat-card.danger {
        border-left-color: var(--danger);
    }

    .stat-card.danger .stat-icon {
        color: var(--danger);
    }

    .card-body {
        padding: 24px;
        position: relative;
        z-index: 1;
    }

    .stat-label {
        font-size: 13px;
        font-weight: 600;
        color: var(--text-light);
        text-transform: uppercase;
        letter-spacing: 0.5px;
        margin-bottom: 8px;
        display: flex;
        align-items: center;
        gap: 8px;
    }

    .stat-icon {
        font-size: 18px;
    }

    .stat-number {
        font-size: 36px;
        font-weight: 700;
        color: var(--dark);
        margin: 8px 0;
    }

    .stat-description {
        font-size: 12px;
        color: var(--text-light);
    }

    /* ======================== WELCOME CARD ======================== */
    .welcome-card {
        background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
        color: #fff;
        border: none;
        border-radius: 16px;
        transition: var(--transition);
        box-shadow: var(--card-shadow-hover);
        position: relative;
        overflow: hidden;
    }

    .welcome-card::before {
        content: '';
        position: absolute;
        top: -50%;
        right: -10%;
        width: 400px;
        height: 400px;
        background: radial-gradient(circle, rgba(255,255,255,0.1) 0%, transparent 70%);
        border-radius: 50%;
    }

    .welcome-card:hover {
        transform: translateY(-4px);
        box-shadow: 0 20px 50px rgba(238,77,45,0.25);
    }

    .welcome-card .card-body {
        position: relative;
        z-index: 1;
    }

    .welcome-card h5 {
        font-weight: 700;
        font-size: 22px;
        margin-bottom: 12px;
        display: flex;
        align-items: center;
        gap: 10px;
    }

    .welcome-card p {
        font-size: 14px;
        margin-bottom: 0;
        line-height: 1.6;
        opacity: 0.95;
    }

    /* ======================== QUICK MENU ======================== */
    .quick-menu {
        margin-top: 30px;
    }

    .quick-menu-title {
        font-size: 16px;
        font-weight: 700;
        margin-bottom: 16px;
        color: var(--dark);
        display: flex;
        align-items: center;
        gap: 8px;
    }

    .quick-menu-title i {
        color: var(--primary);
        font-size: 20px;
    }

    .quick-links {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
        gap: 12px;
    }

    .quick-link {
        background: #fff;
        border: 2px solid #f3f4f6;
        border-radius: 12px;
        padding: 16px;
        text-align: center;
        text-decoration: none;
        color: var(--dark);
        transition: var(--transition);
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 8px;
    }

    .quick-link i {
        font-size: 24px;
        color: var(--primary);
    }

    .quick-link:hover {
        border-color: var(--primary);
        background: linear-gradient(135deg, rgba(238,77,45,0.05) 0%, rgba(255,107,53,0.05) 100%);
        transform: translateY(-4px);
        box-shadow: 0 8px 20px rgba(238,77,45,0.15);
    }

    .quick-link span {
        font-weight: 600;
        font-size: 13px;
    }

    /* ======================== ANIMATIONS ======================== */
    .fade-in {
        opacity: 0;
        transform: translateY(30px);
        transition: all 0.6s cubic-bezier(0.4, 0, 0.2, 1);
    }

    .fade-in.visible {
        opacity: 1;
        transform: translateY(0);
    }

    /* ======================== RESPONSIVE ======================== */
    @media (max-width: 992px) {
        .sidebar {
            width: 240px;
        }
        .content-wrapper {
            margin-left: 240px;
            padding: 20px;
        }
    }

    @media (max-width: 768px) {
        .sidebar {
            position: fixed;
            left: -260px;
            top: 0;
            height: 100vh;
            z-index: 2000;
        }
        .sidebar.show {
            left: 0;
        }
        .content-wrapper {
            margin-left: 0;
            padding: 16px;
        }
        .topbar {
            padding: 16px 20px;
            flex-direction: column;
            gap: 12px;
            text-align: center;
        }
        .quick-links {
            grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
        }
    }

    @media (max-width: 480px) {
        .sidebar {
            width: 100%;
        }
        .stat-number {
            font-size: 28px;
        }
        .welcome-card h5 {
            font-size: 18px;
        }
    }
</style>
</head>
<body>

<div class="d-flex">

    <!-- ========== SIDEBAR ========== -->
    <div class="sidebar">
        <div class="sidebar-header">
            <h4><i class="bi bi-shop"></i> Shopee Admin</h4>
        </div>

        <div class="sidebar-menu">
            <a href="{{ route('home') }}" class="{{ request()->routeIs('home') ? 'active' : '' }}">
                <i class="bi bi-speedometer2"></i> Dashboard
            </a>
            <a href="{{ route('produk.index') }}" class="{{ request()->routeIs('produk.*') ? 'active' : '' }}">
                <i class="bi bi-box-seam"></i> Produk
            </a>
            <a href="{{ route('category.index') }}" class="{{ request()->routeIs('category.*') ? 'active' : '' }}">
                <i class="bi bi-tag"></i> Kategori
            </a>
            <a href="{{ url('/') }}">
                <i class="bi bi-shop"></i> Public Page
            </a>
        </div>

        <div class="sidebar-footer">
            <form action="{{ route('logout') }}" method="POST">
                @csrf
                <button type="submit">
                    <i class="bi bi-box-arrow-right"></i> Logout
                </button>
            </form>
        </div>
    </div>

    <!-- ========== MAIN CONTENT ========== -->
    <div class="content-wrapper">

        <!-- TOPBAR -->
        <div class="topbar">
            <div class="topbar-left">
                <i class="bi bi-speedometer2"></i> Dashboard
            </div>
            <div class="topbar-right">
                <i class="bi bi-person-circle"></i> {{ auth()->user()->name }}
            </div>
        </div>

        <!-- STAT CARDS -->
        <div class="row g-4">
            <div class="col-md-6 col-lg-4 fade-in">
                <div class="card stat-card">
                    <div class="card-body">
                        <div class="stat-label">
                            <i class="bi bi-box-seam stat-icon"></i> Total Produk
                        </div>
                        <div class="stat-number">{{ $totalProduk ?? 0 }}</div>
                        <div class="stat-description">Produk terdaftar di sistem</div>
                    </div>
                </div>
            </div>

            <div class="col-md-6 col-lg-4 fade-in">
                <div class="card stat-card success">
                    <div class="card-body">
                        <div class="stat-label">
                            <i class="bi bi-people stat-icon"></i> Total User
                        </div>
                        <div class="stat-number">{{ $totalUser ?? 0 }}</div>
                        <div class="stat-description">User terdaftar di platform</div>
                    </div>
                </div>
            </div>

            <div class="col-md-6 col-lg-4 fade-in">
                <div class="card stat-card warning">
                    <div class="card-body">
                        <div class="stat-label">
                            <i class="bi bi-tags stat-icon"></i> Total Kategori
                        </div>
                        <div class="stat-number">{{ $totalKategori ?? 0 }}</div>
                        <div class="stat-description">Kategori produk tersedia</div>
                    </div>
                </div>
            </div>
        </div>

        <!-- WELCOME MESSAGE -->
        <div class="row mt-4">
            <div class="col-lg-8 fade-in">
                <div class="card welcome-card">
                    <div class="card-body">
                        <h5><i class="bi bi-hand-thumbs-up"></i> Selamat Datang di Admin Dashboard</h5>
                        <p>
                            👋 Halo <strong>{{ auth()->user()->name }}</strong>! Kamu sekarang masuk ke panel administrasi. 
                            Di sini kamu bisa mengelola produk, kategori, user, dan fitur-fitur lainnya. 
                            Gunakan menu di sebelah untuk menavigasi ke halaman yang diinginkan.
                        </p>
                    </div>
                </div>
            </div>

            <div class="col-lg-4 fade-in">
                <div class="card" style="background: linear-gradient(135deg, #f9fafb 0%, #f3f4f6 100%); border: 2px dashed #e5e7eb; border-radius: 16px;">
                    <div class="card-body text-center">
                        <i class="bi bi-lightbulb" style="font-size: 32px; color: var(--warning); margin-bottom: 10px; display: block;"></i>
                        <h6 style="font-weight: 700; margin-bottom: 8px;">Pro Tip</h6>
                        <small style="color: var(--text-light); line-height: 1.5;">
                            Gunakan fitur filter kategori di halaman produk untuk mengelola stok dengan lebih efisien.
                        </small>
                    </div>
                </div>
            </div>
        </div>

        <!-- QUICK MENU -->
        <div class="quick-menu fade-in">
            <div class="quick-menu-title">
                <i class="bi bi-lightning"></i> Menu Cepat
            </div>
            <div class="quick-links">
                <a href="{{ route('produk.index') }}" class="quick-link">
                    <i class="bi bi-plus-circle"></i>
                    <span>Tambah Produk</span>
                </a>
                <a href="{{ route('category.index') }}" class="quick-link">
                    <i class="bi bi-plus-square"></i>
                    <span>Tambah Kategori</span>
                </a>
                <a href="{{ route('produk.index') }}" class="quick-link">
                    <i class="bi bi-list"></i>
                    <span>Lihat Produk</span>
                </a>
                <a href="{{ url('/') }}" class="quick-link">
                    <i class="bi bi-globe"></i>
                    <span>Toko Online</span>
                </a>
            </div>
        </div>

    </div>
</div>

<!-- SCRIPT: Fade-in Animation -->
<script>
document.addEventListener('DOMContentLoaded', () => {
    const fadeElements = document.querySelectorAll('.fade-in');
    const observer = new IntersectionObserver(entries => {
        entries.forEach(entry => {
            if(entry.isIntersecting) {
                entry.target.classList.add('visible');
                observer.unobserve(entry.target);
            }
        });
    }, { threshold: 0.1 });
    fadeElements.forEach(el => observer.observe(el));
});
</script>

</body>
</html>

###dalem foldeer views (bikin folder auth ) login.blade.php

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Login | Shopee Clone</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">

    <!-- Bootstrap Icons -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.1/font/bootstrap-icons.css" rel="stylesheet">

    <!-- Poppins Font -->
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

    <style>
    :root {
        --primary: #ee4d2d;
        --primary-light: #ff6b35;
        --primary-dark: #d63c1f;
        --secondary: #25365f;
        --gray-bg: #f8f9fa;
        --dark: #1a1a1a;
        --text-light: #6c757d;
        --card-shadow: 0 8px 32px rgba(0,0,0,0.08);
        --card-shadow-hover: 0 16px 48px rgba(238,77,45,0.15);
        --transition: all 0.35s cubic-bezier(0.4, 0, 0.2, 1);
    }

    * { font-family: 'Poppins', sans-serif; margin: 0; padding: 0; box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body { 
        background: linear-gradient(135deg, var(--secondary) 0%, var(--primary) 100%);
        min-height: 100vh;
        display: flex;
        align-items: center;
        justify-content: center;
        padding: 20px;
    }

    .auth-container {
        width: 100%;
        max-width: 450px;
    }

    .auth-header {
        text-align: center;
        margin-bottom: 30px;
        color: #fff;
    }

    .auth-header h1 {
        font-size: 32px;
        font-weight: 700;
        margin-bottom: 8px;
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 10px;
    }

    .auth-header i {
        font-size: 36px;
    }

    .auth-header p {
        font-size: 14px;
        opacity: 0.9;
    }

    .auth-card {
        background: #fff;
        border-radius: 20px;
        border: none;
        overflow: hidden;
        box-shadow: var(--card-shadow-hover);
        animation: slideUp 0.6s ease-out;
    }

    .auth-card-header {
        background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
        padding: 30px 24px;
        text-align: center;
        color: #fff;
    }

    .auth-card-header h2 {
        font-size: 24px;
        font-weight: 700;
        margin-bottom: 8px;
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 8px;
    }

    .auth-card-header p {
        font-size: 13px;
        opacity: 0.95;
        margin-bottom: 0;
    }

    .auth-card-body {
        padding: 32px 28px;
    }

    .form-group {
        margin-bottom: 20px;
    }

    .form-group label {
        font-weight: 600;
        color: var(--dark);
        margin-bottom: 10px;
        display: block;
        font-size: 14px;
        letter-spacing: 0.3px;
    }

    .form-control {
        border: 2px solid #e5e7eb;
        border-radius: 12px;
        padding: 12px 16px;
        font-size: 14px;
        transition: var(--transition);
        background: #fff;
    }

    .form-control::placeholder {
        color: var(--text-light);
    }

    .form-control:focus {
        border-color: var(--primary);
        box-shadow: 0 0 0 4px rgba(238,77,45,0.1);
        background: #fff;
    }

    .btn-login {
        background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
        border: none;
        color: #fff;
        padding: 14px 20px;
        border-radius: 12px;
        font-weight: 700;
        font-size: 15px;
        transition: var(--transition);
        width: 100%;
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 8px;
        margin-top: 10px;
    }

    .btn-login:hover {
        transform: translateY(-3px);
        box-shadow: 0 12px 30px rgba(238,77,45,0.3);
        color: #fff;
    }

    .btn-login:active {
        transform: translateY(-1px);
    }

    .divider {
        display: flex;
        align-items: center;
        gap: 12px;
        margin: 24px 0;
        color: var(--text-light);
    }

    .divider::before,
    .divider::after {
        content: '';
        flex: 1;
        height: 1px;
        background: #e5e7eb;
    }

    .auth-footer {
        text-align: center;
        padding-top: 8px;
        color: var(--text-light);
        font-size: 14px;
    }

    .auth-footer a {
        color: var(--primary);
        font-weight: 700;
        text-decoration: none;
        transition: var(--transition);
    }

    .auth-footer a:hover {
        color: var(--primary-dark);
        text-decoration: underline;
    }

    .alert {
        border: none;
        border-radius: 12px;
        padding: 14px 16px;
        margin-bottom: 20px;
        display: flex;
        align-items: center;
        gap: 10px;
        font-size: 14px;
        animation: slideDown 0.4s ease-out;
    }

    .alert-danger {
        background: linear-gradient(135deg, rgba(239,68,68,0.1) 0%, rgba(239,68,68,0.05) 100%);
        color: #dc2626;
        border-left: 4px solid #dc2626;
    }

    .alert-success {
        background: linear-gradient(135deg, rgba(16,185,129,0.1) 0%, rgba(16,185,129,0.05) 100%);
        color: #059669;
        border-left: 4px solid #059669;
    }

    .alert i {
        font-size: 18px;
    }

    .remember-forgot {
        display: flex;
        justify-content: space-between;
        align-items: center;
        margin: 16px 0;
        font-size: 13px;
    }

    .remember-forgot a {
        color: var(--primary);
        text-decoration: none;
        font-weight: 600;
        transition: var(--transition);
    }

    .remember-forgot a:hover {
        color: var(--primary-dark);
    }

    .form-check-input {
        border-color: #e5e7eb;
        width: 18px;
        height: 18px;
        cursor: pointer;
    }

    .form-check-input:checked {
        background-color: var(--primary);
        border-color: var(--primary);
    }

    .form-check-label {
        cursor: pointer;
        margin-bottom: 0;
        color: var(--dark);
        font-weight: 500;
    }

    @keyframes slideUp {
        from {
            opacity: 0;
            transform: translateY(30px);
        }
        to {
            opacity: 1;
            transform: translateY(0);
        }
    }

    @keyframes slideDown {
        from {
            opacity: 0;
            transform: translateY(-10px);
        }
        to {
            opacity: 1;
            transform: translateY(0);
        }
    }

    @media (max-width: 480px) {
        .auth-card-body {
            padding: 24px 20px;
        }
        .auth-header h1 {
            font-size: 26px;
        }
        .remember-forgot {
            flex-direction: column;
            gap: 8px;
            align-items: flex-start;
        }
    }
    </style>
</head>
<body>

<div class="auth-container">
    <!-- HEADER -->
    <div class="auth-header">
        <h1><i class="bi bi-shop"></i> Shopee</h1>
        <p>Login untuk mengakses akun Anda</p>
    </div>

    <!-- LOGIN CARD -->
    <div class="auth-card">
        <div class="auth-card-header">
            <h2><i class="bi bi-box-arrow-in-right"></i> Masuk</h2>
            <p>Gunakan email dan password untuk login</p>
        </div>

        <div class="auth-card-body">
            {{-- ERROR MESSAGE --}}
            @if ($errors->any())
                <div class="alert alert-danger">
                    <i class="bi bi-exclamation-circle"></i>
                    <span>{{ $errors->first() }}</span>
                </div>
            @endif

            {{-- SUCCESS MESSAGE --}}
            @if (session('success'))
                <div class="alert alert-success">
                    <i class="bi bi-check-circle"></i>
                    <span>{{ session('success') }}</span>
                </div>
            @endif

            <form method="POST" action="/login">
                @csrf

                <div class="form-group">
                    <label><i class="bi bi-envelope"></i> Email</label>
                    <input
                        type="email"
                        name="email"
                        class="form-control"
                        placeholder="nama@example.com"
                        value="{{ old('email') }}"
                        required
                    >
                </div>

                <div class="form-group">
                    <label><i class="bi bi-lock"></i> Password</label>
                    <input
                        type="password"
                        name="password"
                        class="form-control"
                        placeholder="Masukkan password Anda"
                        required
                    >
                </div>

                <div class="remember-forgot">
                    <div class="form-check">
                        <input
                            class="form-check-input"
                            type="checkbox"
                            name="remember"
                            id="remember"
                        >
                        <label class="form-check-label" for="remember">
                            Ingat saya
                        </label>
                    </div>
                    <a href="#"><i class="bi bi-question-circle"></i> Lupa password?</a>
                </div>

                <button type="submit" class="btn-login">
                    <i class="bi bi-check-circle"></i> Login
                </button>
            </form>

            <div class="divider">atau</div>

            <div class="auth-footer">
                Belum punya akun?
                <a href="/register">
                    <i class="bi bi-person-plus"></i> Daftar sekarang
                </a>
            </div>
        </div>
    </div>
</div>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>

</body>
</html>


###register.blade.php

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Register | Shopee Clone</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">

    <!-- Bootstrap Icons -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.1/font/bootstrap-icons.css" rel="stylesheet">

    <!-- Poppins Font -->
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

    <style>
    :root {
        --primary: #ee4d2d;
        --primary-light: #ff6b35;
        --primary-dark: #d63c1f;
        --secondary: #25365f;
        --gray-bg: #f8f9fa;
        --dark: #1a1a1a;
        --text-light: #6c757d;
        --card-shadow: 0 8px 32px rgba(0,0,0,0.08);
        --card-shadow-hover: 0 16px 48px rgba(238,77,45,0.15);
        --transition: all 0.35s cubic-bezier(0.4, 0, 0.2, 1);
    }

    * { font-family: 'Poppins', sans-serif; margin: 0; padding: 0; box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body { 
        background: linear-gradient(135deg, var(--secondary) 0%, var(--primary) 100%);
        min-height: 100vh;
        display: flex;
        align-items: center;
        justify-content: center;
        padding: 20px;
    }

    .auth-container {
        width: 100%;
        max-width: 450px;
    }

    .auth-header {
        text-align: center;
        margin-bottom: 30px;
        color: #fff;
    }

    .auth-header h1 {
        font-size: 32px;
        font-weight: 700;
        margin-bottom: 8px;
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 10px;
    }

    .auth-header i {
        font-size: 36px;
    }

    .auth-header p {
        font-size: 14px;
        opacity: 0.9;
    }

    .auth-card {
        background: #fff;
        border-radius: 20px;
        border: none;
        overflow: hidden;
        box-shadow: var(--card-shadow-hover);
        animation: slideUp 0.6s ease-out;
    }

    .auth-card-header {
        background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
        padding: 30px 24px;
        text-align: center;
        color: #fff;
    }

    .auth-card-header h2 {
        font-size: 24px;
        font-weight: 700;
        margin-bottom: 8px;
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 8px;
    }

    .auth-card-header p {
        font-size: 13px;
        opacity: 0.95;
        margin-bottom: 0;
    }

    .auth-card-body {
        padding: 32px 28px;
    }

    .form-group {
        margin-bottom: 20px;
    }

    .form-group label {
        font-weight: 600;
        color: var(--dark);
        margin-bottom: 10px;
        display: block;
        font-size: 14px;
        letter-spacing: 0.3px;
    }

    .form-control {
        border: 2px solid #e5e7eb;
        border-radius: 12px;
        padding: 12px 16px;
        font-size: 14px;
        transition: var(--transition);
        background: #fff;
    }

    .form-control::placeholder {
        color: var(--text-light);
    }

    .form-control:focus {
        border-color: var(--primary);
        box-shadow: 0 0 0 4px rgba(238,77,45,0.1);
        background: #fff;
    }

    .btn-register {
        background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
        border: none;
        color: #fff;
        padding: 14px 20px;
        border-radius: 12px;
        font-weight: 700;
        font-size: 15px;
        transition: var(--transition);
        width: 100%;
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 8px;
        margin-top: 10px;
    }

    .btn-register:hover {
        transform: translateY(-3px);
        box-shadow: 0 12px 30px rgba(238,77,45,0.3);
        color: #fff;
    }

    .btn-register:active {
        transform: translateY(-1px);
    }

    .divider {
        display: flex;
        align-items: center;
        gap: 12px;
        margin: 24px 0;
        color: var(--text-light);
    }

    .divider::before,
    .divider::after {
        content: '';
        flex: 1;
        height: 1px;
        background: #e5e7eb;
    }

    .auth-footer {
        text-align: center;
        padding-top: 8px;
        color: var(--text-light);
        font-size: 14px;
    }

    .auth-footer a {
        color: var(--primary);
        font-weight: 700;
        text-decoration: none;
        transition: var(--transition);
    }

    .auth-footer a:hover {
        color: var(--primary-dark);
        text-decoration: underline;
    }

    .alert {
        border: none;
        border-radius: 12px;
        padding: 14px 16px;
        margin-bottom: 20px;
        display: flex;
        align-items: center;
        gap: 10px;
        font-size: 14px;
        animation: slideDown 0.4s ease-out;
    }

    .alert-danger {
        background: linear-gradient(135deg, rgba(239,68,68,0.1) 0%, rgba(239,68,68,0.05) 100%);
        color: #dc2626;
        border-left: 4px solid #dc2626;
    }

    .alert-success {
        background: linear-gradient(135deg, rgba(16,185,129,0.1) 0%, rgba(16,185,129,0.05) 100%);
        color: #059669;
        border-left: 4px solid #059669;
    }

    .alert i {
        font-size: 18px;
    }

    @keyframes slideUp {
        from {
            opacity: 0;
            transform: translateY(30px);
        }
        to {
            opacity: 1;
            transform: translateY(0);
        }
    }

    @keyframes slideDown {
        from {
            opacity: 0;
            transform: translateY(-10px);
        }
        to {
            opacity: 1;
            transform: translateY(0);
        }
    }

    @media (max-width: 480px) {
        .auth-card-body {
            padding: 24px 20px;
        }
        .auth-header h1 {
            font-size: 26px;
        }
    }
    </style>
</head>
<body>

<div class="auth-container">
    <!-- HEADER -->
    <div class="auth-header">
        <h1><i class="bi bi-shop"></i> Shopee</h1>
        <p>Daftar akun baru dan mulai berbelanja sekarang</p>
    </div>

    <!-- REGISTER CARD -->
    <div class="auth-card">
        <div class="auth-card-header">
            <h2><i class="bi bi-person-plus"></i> Daftar Akun</h2>
            <p>Buat akun baru untuk mengakses platform kami</p>
        </div>

        <div class="auth-card-body">
            {{-- ERROR MESSAGE --}}
            @if ($errors->any())
                <div class="alert alert-danger">
                    <i class="bi bi-exclamation-circle"></i>
                    <span>{{ $errors->first() }}</span>
                </div>
            @endif

            <form method="POST" action="/register">
                @csrf

                <div class="form-group">
                    <label><i class="bi bi-person"></i> Nama Lengkap</label>
                    <input
                        type="text"
                        name="name"
                        class="form-control"
                        placeholder="Masukkan nama lengkap Anda"
                        value="{{ old('name') }}"
                        required
                    >
                </div>

                <div class="form-group">
                    <label><i class="bi bi-envelope"></i> Email</label>
                    <input
                        type="email"
                        name="email"
                        class="form-control"
                        placeholder="nama@example.com"
                        value="{{ old('email') }}"
                        required
                    >
                </div>

                <div class="form-group">
                    <label><i class="bi bi-lock"></i> Password</label>
                    <input
                        type="password"
                        name="password"
                        class="form-control"
                        placeholder="Minimal 6 karakter"
                        required
                    >
                </div>

                <div class="form-group">
                    <label><i class="bi bi-shield-check"></i> Konfirmasi Password</label>
                    <input
                        type="password"
                        name="password_confirmation"
                        class="form-control"
                        placeholder="Ulangi password Anda"
                        required
                    >
                </div>

                <button type="submit" class="btn-register">
                    <i class="bi bi-check-circle"></i> Daftar Sekarang
                </button>
            </form>

            <div class="divider">atau</div>

            <div class="auth-footer">
                Sudah punya akun?
                <a href="/login">
                    <i class="bi bi-box-arrow-in-right"></i> Login di sini
                </a>
            </div>
        </div>
    </div>
</div>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>

</body>
</html>

</body>
</html>

### dalam views bikin folder namanya category(index.blade.php)

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Admin Dashboard | Manajemen Kategori</title>

<!-- Bootstrap CSS -->
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">

<!-- Bootstrap Icons -->
<link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.1/font/bootstrap-icons.css" rel="stylesheet">

<!-- Poppins Font -->
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

<style>
:root {
    --primary: #ee4d2d;
    --primary-light: #ff6b35;
    --primary-dark: #d63c1f;
    --secondary: #25365f;
    --success: #10b981;
    --warning: #f59e0b;
    --danger: #ef4444;
    --gray-bg: #f8f9fa;
    --dark: #1a1a1a;
    --text-light: #6c757d;
    --sidebar-bg: #25365f;
    --sidebar-text: #cfd3e0;
    --card-shadow: 0 8px 32px rgba(0,0,0,0.08);
    --card-shadow-hover: 0 16px 48px rgba(238,77,45,0.15);
    --transition: all 0.35s cubic-bezier(0.4, 0, 0.2, 1);
}

* { font-family: 'Poppins', sans-serif; margin: 0; padding: 0; box-sizing: border-box; }
html { scroll-behavior: smooth; }
body { background: linear-gradient(135deg, var(--gray-bg) 0%, #ffffff 100%); color: var(--dark); }

/* ======================== SIDEBAR ======================== */
.sidebar {
    width: 260px;
    min-height: 100vh;
    background: linear-gradient(180deg, var(--sidebar-bg) 0%, #1f2937 100%);
    color: var(--sidebar-text);
    display: flex;
    flex-direction: column;
    box-shadow: 4px 0 20px rgba(0,0,0,0.15);
    position: fixed;
    left: 0;
    top: 0;
    z-index: 1000;
    transition: var(--transition);
}

.sidebar-header {
    padding: 24px 20px;
    background: rgba(0,0,0,0.2);
    border-bottom: 2px solid rgba(238,77,45,0.2);
}

.sidebar-header h4 {
    margin: 0;
    font-weight: 700;
    font-size: 20px;
    letter-spacing: 0.5px;
    display: flex;
    align-items: center;
    gap: 10px;
    color: #fff;
}

.sidebar-header i {
    color: var(--primary-light);
    font-size: 24px;
}

.sidebar-menu {
    flex: 1;
    padding: 20px 0;
    overflow-y: auto;
}

.sidebar-menu a {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 14px 20px;
    color: var(--sidebar-text);
    text-decoration: none;
    transition: var(--transition);
    border-left: 3px solid transparent;
    position: relative;
    margin: 6px 10px;
    border-radius: 0 10px 10px 0;
}

.sidebar-menu a i {
    font-size: 18px;
    width: 20px;
    text-align: center;
}

.sidebar-menu a:hover,
.sidebar-menu a.active {
    background: rgba(238,77,45,0.15);
    color: #fff;
    border-left-color: var(--primary-light);
    padding-left: 24px;
    box-shadow: inset -3px 0 0 var(--primary);
}

.sidebar-footer {
    padding: 20px;
    border-top: 1px solid rgba(255,255,255,0.1);
}

.sidebar-footer button {
    width: 100%;
    background: linear-gradient(135deg, var(--danger) 0%, #dc2626 100%);
    border: none;
    color: #fff;
    padding: 10px 16px;
    border-radius: 10px;
    font-weight: 600;
    transition: var(--transition);
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
}

.sidebar-footer button:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 20px rgba(239,68,68,0.3);
}

/* ======================== CONTENT ======================== */
.content-wrapper {
    margin-left: 260px;
    padding: 30px;
    min-height: 100vh;
    transition: var(--transition);
}

/* ======================== TOPBAR ======================== */
.topbar {
    background: linear-gradient(135deg, #fff 0%, #f9fafb 100%);
    padding: 20px 30px;
    border-bottom: 2px solid rgba(238,77,45,0.1);
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-radius: 12px;
    margin-bottom: 30px;
    box-shadow: var(--card-shadow);
}

.topbar-left {
    display: flex;
    align-items: center;
    gap: 12px;
    font-size: 24px;
    font-weight: 700;
    color: var(--dark);
}

.topbar-left i {
    color: var(--primary);
}

.topbar-right {
    display: flex;
    gap: 12px;
}

.btn-add {
    background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
    border: none;
    color: #fff;
    padding: 10px 20px;
    border-radius: 10px;
    font-weight: 600;
    transition: var(--transition);
    display: flex;
    align-items: center;
    gap: 8px;
    cursor: pointer;
}

.btn-add:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 20px rgba(238,77,45,0.3);
    color: #fff;
}

/* ======================== TABLE CARD ======================== */
.table-card {
    background: #fff;
    border-radius: 16px;
    border: none;
    overflow: hidden;
    box-shadow: var(--card-shadow);
    transition: var(--transition);
}

.table-card:hover {
    transform: translateY(-4px);
    box-shadow: var(--card-shadow-hover);
}

.table-card-header {
    background: linear-gradient(135deg, var(--secondary) 0%, var(--primary) 100%);
    color: #fff;
    padding: 24px;
    font-size: 18px;
    font-weight: 700;
    display: flex;
    align-items: center;
    gap: 10px;
}

.table-card-header i {
    font-size: 24px;
}

.table-responsive {
    padding: 24px;
}

.table {
    margin-bottom: 0;
}

.table thead th {
    border: none;
    background: linear-gradient(135deg, #f9fafb 0%, #f3f4f6 100%);
    color: var(--dark);
    font-weight: 700;
    font-size: 13px;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    padding: 14px;
}

.table tbody tr {
    border-bottom: 1px solid #f3f4f6;
    transition: var(--transition);
}

.table tbody tr:hover {
    background: linear-gradient(135deg, rgba(238,77,45,0.03) 0%, rgba(255,107,53,0.03) 100%);
}

.table tbody td {
    padding: 14px;
    vertical-align: middle;
}

.category-name {
    font-weight: 700;
    color: var(--dark);
    display: flex;
    align-items: center;
    gap: 8px;
}

.category-name i {
    color: var(--primary);
    font-size: 18px;
}

.category-desc {
    color: var(--text-light);
    font-size: 13px;
    line-height: 1.4;
    max-width: 300px;
}

.category-date {
    font-size: 12px;
    color: var(--text-light);
    font-weight: 500;
    background: linear-gradient(135deg, rgba(238,77,45,0.1) 0%, rgba(255,107,53,0.1) 100%);
    padding: 4px 10px;
    border-radius: 6px;
}

.btn-action {
    padding: 6px 12px;
    border-radius: 8px;
    font-size: 12px;
    font-weight: 600;
    transition: var(--transition);
    border: none;
    cursor: pointer;
    display: inline-flex;
    align-items: center;
    gap: 4px;
}

.btn-edit {
    background: linear-gradient(135deg, var(--warning) 0%, #d97706 100%);
    color: #fff;
    margin-right: 6px;
}

.btn-edit:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 15px rgba(245,158,11,0.3);
    color: #fff;
}

.btn-delete {
    background: linear-gradient(135deg, var(--danger) 0%, #dc2626 100%);
    color: #fff;
}

.btn-delete:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 15px rgba(239,68,68,0.3);
    color: #fff;
}

/* ======================== MODAL ======================== */
.modal-header {
    background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
    color: #fff;
    border: none;
    padding: 20px 24px;
}

.modal-header .btn-close {
    filter: invert(1) brightness(1.2);
}

.modal-body {
    padding: 24px;
}

.modal-body .form-group label {
    font-weight: 600;
    color: var(--dark);
    margin-bottom: 8px;
    display: block;
    font-size: 14px;
}

.form-control, .form-select {
    border: 2px solid #e5e7eb;
    border-radius: 10px;
    padding: 10px 14px;
    transition: var(--transition);
    font-size: 14px;
}

.form-control:focus, .form-select:focus {
    border-color: var(--primary);
    box-shadow: 0 0 0 3px rgba(238,77,45,0.1);
}

.modal-footer {
    border-top: 1px solid #e5e7eb;
    padding: 16px 24px;
    display: flex;
    gap: 10px;
}

.modal-footer .btn {
    border-radius: 8px;
    font-weight: 600;
    transition: var(--transition);
    padding: 8px 20px;
}

.modal-footer .btn-secondary {
    background: #e5e7eb;
    color: var(--dark);
}

.modal-footer .btn-secondary:hover {
    background: #d1d5db;
    color: var(--dark);
}

.modal-footer .btn-primary {
    background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
    border: none;
    color: #fff;
}

.modal-footer .btn-primary:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 15px rgba(238,77,45,0.3);
    color: #fff;
}

/* ======================== ALERT ======================== */
.alert {
    border: none;
    border-radius: 12px;
    padding: 16px 20px;
    display: flex;
    align-items: center;
    gap: 12px;
    margin-bottom: 24px;
}

.alert-success {
    background: linear-gradient(135deg, rgba(16,185,129,0.1) 0%, rgba(16,185,129,0.05) 100%);
    color: var(--success);
    border-left: 4px solid var(--success);
}

.alert-danger {
    background: linear-gradient(135deg, rgba(239,68,68,0.1) 0%, rgba(239,68,68,0.05) 100%);
    color: var(--danger);
    border-left: 4px solid var(--danger);
}

.alert-success i, .alert-danger i {
    font-size: 20px;
}

/* ======================== ANIMATIONS ======================== */
.fade-in {
    opacity: 0;
    transform: translateY(30px);
    transition: all 0.6s cubic-bezier(0.4, 0, 0.2, 1);
}

.fade-in.visible {
    opacity: 1;
    transform: translateY(0);
}

/* ======================== RESPONSIVE ======================== */
@media (max-width: 992px) {
    .sidebar { width: 240px; }
    .content-wrapper { margin-left: 240px; padding: 20px; }
}

@media (max-width: 768px) {
    .sidebar {
        position: fixed;
        left: -260px;
        top: 0;
        height: 100vh;
        z-index: 2000;
    }
    .sidebar.show { left: 0; }
    .content-wrapper { margin-left: 0; padding: 16px; }
    .topbar { flex-direction: column; gap: 12px; text-align: center; }
    .table-responsive { overflow-x: auto; padding: 12px; }
}

@media (max-width: 480px) {
    .table-card { border-radius: 12px; }
    .table { font-size: 12px; }
    .btn-action { padding: 4px 8px; font-size: 11px; }
    .topbar-right { width: 100%; }
}
</style>
</head>
<body>

<div class="d-flex">

    <!-- ========== SIDEBAR ========== -->
    <div class="sidebar">
        <div class="sidebar-header">
            <h4><i class="bi bi-shop"></i> Shopee Admin</h4>
        </div>

        <div class="sidebar-menu">
            <a href="{{ route('home') }}">
                <i class="bi bi-speedometer2"></i> Dashboard
            </a>
            <a href="{{ route('produk.index') }}">
                <i class="bi bi-box-seam"></i> Produk
            </a>
            <a href="{{ route('category.index') }}" class="active">
                <i class="bi bi-tag"></i> Kategori
            </a>
            <a href="{{ url('/') }}">
                <i class="bi bi-shop"></i> Public Page
            </a>
        </div>

        <div class="sidebar-footer">
            <form action="{{ route('logout') }}" method="POST">
                @csrf
                <button type="submit">
                    <i class="bi bi-box-arrow-right"></i> Logout
                </button>
            </form>
        </div>
    </div>

    <!-- ========== MAIN CONTENT ========== -->
    <div class="content-wrapper">

        <!-- TOPBAR -->
        <div class="topbar">
            <div class="topbar-left">
                <i class="bi bi-tag"></i> Manajemen Kategori
            </div>
            <div class="topbar-right">
                <button class="btn-add" data-bs-toggle="modal" data-bs-target="#modalAdd">
                    <i class="bi bi-plus-circle"></i> Tambah Kategori
                </button>
            </div>
        </div>

        <!-- FLASH MESSAGES -->
        @if(session('success'))
            <div class="alert alert-success alert-dismissible fade show" role="alert">
                <i class="bi bi-check-circle"></i>
                <span>{{ session('success') }}</span>
                <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
            </div>
        @endif

        @if($errors->any())
            <div class="alert alert-danger alert-dismissible fade show" role="alert">
                <i class="bi bi-exclamation-circle"></i>
                <span>{{ $errors->first() }}</span>
                <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
            </div>
        @endif

        <!-- ========== TABLE CATEGORIES ========== -->
        <div class="table-card fade-in">
            <div class="table-card-header">
                <i class="bi bi-list-ul"></i> Daftar Kategori ({{ $categories->count() }} kategori)
            </div>
            <div class="table-responsive">
                <table class="table table-hover">
                    <thead>
                        <tr>
                            <th width="50">#</th>
                            <th><i class="bi bi-tag"></i> Nama Kategori</th>
                            <th><i class="bi bi-file-text"></i> Deskripsi</th>
                            <th><i class="bi bi-calendar"></i> Dibuat</th>
                            <th width="150"><i class="bi bi-gear"></i> Aksi</th>
                        </tr>
                    </thead>
                    <tbody>
                        @forelse($categories as $category)
                            <tr>
                                <td><strong>{{ $loop->iteration }}</strong></td>
                                <td>
                                    <div class="category-name">
                                        <i class="bi bi-bookmark-fill"></i>
                                        {{ $category->nama_kategori }}
                                    </div>
                                </td>
                                <td>
                                    <div class="category-desc">
                                        {{ $category->deskripsi ?? '✨ Tidak ada deskripsi' }}
                                    </div>
                                </td>
                                <td>
                                    <span class="category-date">
                                        {{ $category->created_at->format('d M Y') }}
                                    </span>
                                </td>
                                <td>
                                    <button class="btn-action btn-edit" data-bs-toggle="modal" 
                                            data-bs-target="#modalEdit{{ $category->id }}">
                                        <i class="bi bi-pencil"></i> Edit
                                    </button>
                                    <form action="{{ route('category.destroy', $category->id) }}" method="POST" 
                                          style="display:inline;" onsubmit="return confirm('⚠️ Yakin hapus kategori ini?')">
                                        @csrf
                                        @method('DELETE')
                                        <button type="submit" class="btn-action btn-delete">
                                            <i class="bi bi-trash"></i> Hapus
                                        </button>
                                    </form>
                                </td>
                            </tr>
                        @empty
                            <tr>
                                <td colspan="5" style="text-align: center; padding: 40px 20px; color: var(--text-light);">
                                    <i class="bi bi-inbox" style="font-size: 32px; display: block; margin-bottom: 10px;"></i>
                                    <strong>Belum ada kategori</strong><br>
                                    <small>Tambahkan kategori pertamamu sekarang!</small>
                                </td>
                            </tr>
                        @endforelse
                    </tbody>
                </table>
            </div>
        </div>

    </div>
</div>

<!-- ========== MODAL EDIT CATEGORIES ========== -->
@foreach($categories as $category)
<div class="modal fade" id="modalEdit{{ $category->id }}" tabindex="-1">
    <div class="modal-dialog modal-dialog-centered">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title"><i class="bi bi-pencil-square"></i> Edit Kategori</h5>
                <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
            </div>
            <form action="{{ route('category.update', $category->id) }}" method="POST">
                @csrf
                @method('PUT')
                <div class="modal-body">
                    <div class="form-group mb-3">
                        <label>Nama Kategori</label>
                        <input type="text" class="form-control" name="nama_kategori" 
                               value="{{ $category->nama_kategori }}" required>
                    </div>
                    <div class="form-group mb-3">
                        <label>Deskripsi</label>
                        <textarea class="form-control" name="deskripsi" rows="3" placeholder="Deskripsi kategori (opsional)">{{ $category->deskripsi }}</textarea>
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">
                        <i class="bi bi-x-circle"></i> Batal
                    </button>
                    <button type="submit" class="btn btn-primary">
                        <i class="bi bi-check-circle"></i> Simpan Perubahan
                    </button>
                </div>
            </form>
        </div>
    </div>
</div>
@endforeach

<!-- ========== MODAL ADD ========== -->
<div class="modal fade" id="modalAdd" tabindex="-1">
    <div class="modal-dialog modal-dialog-centered">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title"><i class="bi bi-plus-square"></i> Tambah Kategori Baru</h5>
                <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
            </div>
            <form action="{{ route('category.store') }}" method="POST">
                @csrf
                <div class="modal-body">
                    <div class="form-group mb-3">
                        <label>Nama Kategori</label>
                        <input type="text" class="form-control" name="nama_kategori" placeholder="Contoh: Elektronik, Fashion, dll" required>
                    </div>
                    <div class="form-group mb-3">
                        <label>Deskripsi</label>
                        <textarea class="form-control" name="deskripsi" placeholder="Deskripsi kategori (opsional)" rows="3"></textarea>
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">
                        <i class="bi bi-x-circle"></i> Batal
                    </button>
                    <button type="submit" class="btn btn-primary">
                        <i class="bi bi-cloud-upload"></i> Tambah Kategori
                    </button>
                </div>
            </form>
        </div>
    </div>
</div>

<!-- Bootstrap JS -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>

<script>
// Fade-in Animation
document.addEventListener('DOMContentLoaded', () => {
    const fadeElements = document.querySelectorAll('.fade-in');
    const observer = new IntersectionObserver(entries => {
        entries.forEach(entry => {
            if(entry.isIntersecting) {
                entry.target.classList.add('visible');
                observer.unobserve(entry.target);
            }
        });
    }, { threshold: 0.1 });
    fadeElements.forEach(el => observer.observe(el));
});
</script>

</body>
</html>
                        @forelse($categories as $category)
                            <tr>
                                <td><strong>{{ $loop->iteration }}</strong></td>
                                <td>{{ $category->nama_kategori }}</td>
                                <td>{{ $category->deskripsi ?? '-' }}</td>
                                <td><small class="text-muted">{{ $category->created_at->diffForHumans() }}</small></td>
                                <td>
                                    <button class="btn btn-sm btn-warning" data-bs-toggle="modal" 
                                            data-bs-target="#modalEdit{{ $category->id }}">
                                        <i class="bi bi-pencil"></i> Edit
                                    </button>
                                    <form action="{{ route('category.destroy', $category->id) }}" method="POST" 
                                          style="display:inline;" onsubmit="return confirm('Yakin hapus?')">
                                        @csrf
                                        @method('DELETE')
                                        <button type="submit" class="btn btn-sm btn-danger">
                                            <i class="bi bi-trash"></i> Hapus
                                        </button>
                                    </form>
                                </td>
                            </tr>
                        @empty
                            <tr>
                                <td colspan="5" class="text-center text-muted py-4">
                                    <i class="bi bi-inbox"></i> Belum ada kategori. Tambahkan yang baru!
                                </td>
                            </tr>
                        @endforelse
                    </tbody>
                </table>
            </div>
        </div>

        <!-- MODALS EDIT -->
        @foreach($categories as $category)
        <div class="modal fade" id="modalEdit{{ $category->id }}" tabindex="-1">
            <div class="modal-dialog">
                <div class="modal-content">
                    <div class="modal-header">
                        <h5 class="modal-title">Edit Kategori</h5>
                        <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
                    </div>
                    <form action="{{ route('category.update', $category->id) }}" method="POST">
                        @csrf
                        @method('PUT')
                        <div class="modal-body">
                            <div class="mb-3">
                                <label class="form-label">Nama Kategori</label>
                                <input type="text" class="form-control" name="nama_kategori" 
                                       value="{{ $category->nama_kategori }}" required>
                            </div>
                            <div class="mb-3">
                                <label class="form-label">Deskripsi</label>
                                <textarea class="form-control" name="deskripsi" 
                                          rows="3">{{ $category->deskripsi }}</textarea>
                            </div>
                        </div>
                        <div class="modal-footer">
                            <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Batal</button>
                            <button type="submit" class="btn btn-primary">Simpan Perubahan</button>
                        </div>
                    </form>
                </div>
            </div>
        </div>
        @endforeach

    </div>
</div>

<!-- MODAL ADD -->
<div class="modal fade" id="modalAdd" tabindex="-1">
    <div class="modal-dialog">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title">Tambah Kategori Baru</h5>
                <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
            </div>
            <form action="{{ route('category.store') }}" method="POST">
                @csrf
                <div class="modal-body">
                    <div class="mb-3">
                        <label class="form-label">Nama Kategori</label>
                        <input type="text" class="form-control" name="nama_kategori" placeholder="Misal: Elektronik" required>
                    </div>
                    <div class="mb-3">
                        <label class="form-label">Deskripsi</label>
                        <textarea class="form-control" name="deskripsi" placeholder="Deskripsi kategori (opsional)" rows="3"></textarea>
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">
                        <i class="bi bi-x-circle"></i> Batal
                    </button>
                    <button type="submit" class="btn btn-primary">
                        <i class="bi bi-cloud-upload"></i> Tambah Kategori
                    </button>
                </div>
            </form>
        </div>
    </div>
</div>

<!-- Bootstrap JS -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>

<script>
// Fade-in Animation
document.addEventListener('DOMContentLoaded', () => {
    const fadeElements = document.querySelectorAll('.fade-in');
    const observer = new IntersectionObserver(entries => {
        entries.forEach(entry => {
            if(entry.isIntersecting) {
                entry.target.classList.add('visible');
                observer.unobserve(entry.target);
            }
        });
    }, { threshold: 0.1 });
    fadeElements.forEach(el => observer.observe(el));
});
</script>

</body>
</html>


### Bikin folder di views namanya components(isi nya file sidebar.blade.php)
<!-- SIDEBAR COMPONENT -->
<style>
    :root {
        --primary: #ee4d2d;
        --primary-light: #ff6b35;
        --primary-dark: #d63c1f;
        --secondary: #25365f;
        --success: #10b981;
        --warning: #f59e0b;
        --danger: #ef4444;
        --gray-bg: #f8f9fa;
        --dark: #1a1a1a;
        --text-light: #6c757d;
        --sidebar-bg: #25365f;
        --sidebar-text: #cfd3e0;
        --card-shadow: 0 8px 32px rgba(0,0,0,0.08);
        --card-shadow-hover: 0 16px 48px rgba(238,77,45,0.15);
        --transition: all 0.35s cubic-bezier(0.4, 0, 0.2, 1);
    }

    .sidebar {
        width: 260px;
        min-height: 100vh;
        background: linear-gradient(180deg, var(--sidebar-bg) 0%, #1f2937 100%);
        color: var(--sidebar-text);
        display: flex;
        flex-direction: column;
        box-shadow: 4px 0 20px rgba(0,0,0,0.15);
        position: fixed;
        left: 0;
        top: 0;
        z-index: 1000;
        transition: var(--transition);
    }

    .sidebar-header {
        padding: 24px 20px;
        background: rgba(0,0,0,0.2);
        border-bottom: 2px solid rgba(238,77,45,0.2);
    }

    .sidebar-header h4 {
        margin: 0;
        font-weight: 700;
        font-size: 20px;
        letter-spacing: 0.5px;
        display: flex;
        align-items: center;
        gap: 10px;
        color: #fff;
    }

    .sidebar-header i {
        color: var(--primary-light);
        font-size: 24px;
    }

    .sidebar-menu {
        flex: 1;
        padding: 20px 0;
        overflow-y: auto;
    }

    .sidebar-menu .menu-title {
        padding: 12px 20px 6px 20px;
        font-size: 11px;
        font-weight: 700;
        text-transform: uppercase;
        color: rgba(255,255,255,0.4);
        letter-spacing: 1px;
    }

    .sidebar-menu a {
        display: flex;
        align-items: center;
        gap: 12px;
        padding: 14px 20px;
        color: var(--sidebar-text);
        text-decoration: none;
        transition: var(--transition);
        border-left: 3px solid transparent;
        position: relative;
        margin: 6px 10px;
        border-radius: 0 10px 10px 0;
    }

    .sidebar-menu a i {
        font-size: 18px;
        width: 20px;
        text-align: center;
    }

    .sidebar-menu a:hover,
    .sidebar-menu a.active {
        background: rgba(238,77,45,0.15);
        color: #fff;
        border-left-color: var(--primary-light);
        padding-left: 24px;
        box-shadow: inset -3px 0 0 var(--primary);
    }

    .sidebar-footer {
        padding: 20px;
        border-top: 1px solid rgba(255,255,255,0.1);
    }

    .sidebar-footer button {
        width: 100%;
        background: linear-gradient(135deg, var(--danger) 0%, #dc2626 100%);
        border: none;
        color: #fff;
        padding: 10px 16px;
        border-radius: 10px;
        font-weight: 600;
        transition: var(--transition);
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 8px;
    }

    .sidebar-footer button:hover {
        transform: translateY(-2px);
        box-shadow: 0 8px 20px rgba(239,68,68,0.3);
    }

    .sidebar-footer form {
        display: contents;
    }
</style>

<div class="sidebar">
    <!-- SIDEBAR HEADER -->
    <div class="sidebar-header">
        <h4>
            <i class="bi bi-shop"></i>
            <span>Shopee</span>
        </h4>
    </div>

    <!-- SIDEBAR MENU -->
    <div class="sidebar-menu">
        @if(auth()->check())
            <!-- ADMIN MENU -->
            <div class="menu-title">Admin Panel</div>
            <a href="{{ route('home') }}" class="@if(request()->routeIs('home')) active @endif">
                <i class="bi bi-speedometer2"></i>
                <span>Dashboard</span>
            </a>
            <a href="{{ route('produk.index') }}" class="@if(request()->routeIs('produk.*')) active @endif">
                <i class="bi bi-bag"></i>
                <span>Kelola Produk</span>
            </a>
            <a href="{{ route('category.index') }}" class="@if(request()->routeIs('category.*')) active @endif">
                <i class="bi bi-tags"></i>
                <span>Kelola Kategori</span>
            </a>
            <a href="{{ route('services.index') }}" class="@if(request()->routeIs('services.*')) active @endif">
                <i class="bi bi-gear"></i>
                <span>Services</span>
            </a>

            <div style="margin-top: 15px;" class="menu-title">Kamu</div>
            <a href="{{ route('logout') }}" onclick="event.preventDefault(); document.getElementById('logout-form').submit();">
                <i class="bi bi-box-arrow-right"></i>
                <span>Logout</span>
            </a>
        @else
            <!-- PUBLIC MENU -->
            <div class="menu-title">Kategori</div>
            
            @php
                $categories = isset($categories) ? $categories : collect([]);
            @endphp

            @forelse($categories as $category)
                <a href="{{ route('welcome') }}?category={{ $category->id }}" 
                   class="@if(request('category') == $category->id) active @endif">
                    <i class="bi bi-folder"></i>
                    <span>{{ $category->nama_kategori }}</span>
                </a>
            @empty
                <p style="padding: 0 20px; font-size: 13px; color: rgba(255,255,255,0.5);">
                    Belum ada kategori
                </p>
            @endforelse

            <div style="margin-top: 15px;" class="menu-title">Akun</div>
            <a href="{{ route('login') }}">
                <i class="bi bi-box-arrow-right"></i>
                <span>Login</span>
            </a>
            <a href="{{ route('register') }}">
                <i class="bi bi-person-plus"></i>
                <span>Register</span>
            </a>
        @endif
    </div>

    <!-- SIDEBAR FOOTER -->
    @if(auth()->check())
    <div class="sidebar-footer">
        <form id="logout-form" action="{{ route('logout') }}" method="POST" style="display: none;">
            @csrf
        </form>
    </div>
    @endif
</div>

###bikin folder di views namanya layouts (app.blade.php)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>@yield('title', 'Admin Dashboard') | Shopee Clone</title>

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">

    <!-- Bootstrap Icons -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.1/font/bootstrap-icons.css" rel="stylesheet">

    <!-- Poppins Font -->
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

    <style>
        :root {
            --primary: #ee4d2d;
            --primary-light: #ff6b35;
            --primary-dark: #d63c1f;
            --secondary: #25365f;
            --success: #10b981;
            --warning: #f59e0b;
            --danger: #ef4444;
            --gray-bg: #f8f9fa;
            --dark: #1a1a1a;
            --text-light: #6c757d;
            --card-shadow: 0 8px 32px rgba(0,0,0,0.08);
            --card-shadow-hover: 0 16px 48px rgba(238,77,45,0.15);
            --transition: all 0.35s cubic-bezier(0.4, 0, 0.2, 1);
        }

        * { font-family: 'Poppins', sans-serif; margin: 0; padding: 0; box-sizing: border-box; }
        html { scroll-behavior: smooth; }
        body { background: linear-gradient(135deg, var(--gray-bg) 0%, #ffffff 100%); color: var(--dark); }

        /* ======================== CONTENT WRAPPER ======================== */
        .content-wrapper {
            margin-left: 260px;
            padding: 30px;
            min-height: 100vh;
            transition: var(--transition);
        }

        /* ======================== TOPBAR ======================== */
        .topbar {
            background: linear-gradient(135deg, #fff 0%, #f9fafb 100%);
            padding: 20px 30px;
            margin-bottom: 30px;
            border-radius: 15px;
            box-shadow: var(--card-shadow);
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 20px;
        }

        .topbar h1 {
            font-size: 28px;
            font-weight: 700;
            color: var(--dark);
            margin: 0;
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .topbar h1 i {
            color: var(--primary);
            font-size: 32px;
        }

        .topbar-actions {
            display: flex;
            gap: 15px;
            align-items: center;
        }

        .btn-primary {
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
            border: none;
            color: #fff;
            padding: 10px 24px;
            border-radius: 10px;
            font-weight: 600;
            transition: var(--transition);
            display: inline-flex;
            align-items: center;
            gap: 8px;
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 20px rgba(238,77,45,0.3);
        }

        /* ======================== CARDS ======================== */
        .card {
            border: none;
            box-shadow: var(--card-shadow);
            border-radius: 15px;
            transition: var(--transition);
            background: linear-gradient(135deg, #fff 0%, #f9fafb 100%);
            margin-bottom: 20px;
        }

        .card:hover {
            box-shadow: var(--card-shadow-hover);
            transform: translateY(-4px);
        }

        .card-header {
            background: transparent;
            border-bottom: 2px solid rgba(238,77,45,0.1);
            padding: 20px;
        }

        .card-header h5 {
            margin: 0;
            font-weight: 700;
            color: var(--dark);
        }

        .card-body {
            padding: 20px;
        }

        /* ======================== ALERTS ======================== */
        .alert {
            border: none;
            border-radius: 10px;
            padding: 15px 20px;
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .alert i {
            font-size: 20px;
        }

        .alert-success {
            background: rgba(16,185,129,0.1);
            color: #059669;
        }

        .alert-danger {
            background: rgba(239,68,68,0.1);
            color: #dc2626;
        }

        /* ======================== RESPONSIVE ======================== */
        @media (max-width: 768px) {
            .content-wrapper {
                margin-left: 0;
                padding: 15px;
            }

            .topbar {
                flex-direction: column;
                align-items: flex-start;
            }

            .topbar h1 {
                font-size: 20px;
            }

            .topbar-actions {
                width: 100%;
                justify-content: space-between;
            }
        }
    </style>

    @stack('styles')
</head>
<body>
    <!-- Include Sidebar Component -->
    @include('components.sidebar')

    <!-- Content Wrapper -->
    <div class="content-wrapper">
        <!-- Alerts -->
        @if($errors->any())
            <div class="alert alert-danger alert-dismissible fade show" role="alert">
                <i class="bi bi-exclamation-triangle"></i>
                <div>
                    <strong>Terjadi Kesalahan!</strong>
                    <ul style="margin: 0; padding-left: 20px;">
                        @foreach($errors->all() as $error)
                            <li>{{ $error }}</li>
                        @endforeach
                    </ul>
                </div>
                <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
            </div>
        @endif

        @if(session('success'))
            <div class="alert alert-success alert-dismissible fade show" role="alert">
                <i class="bi bi-check-circle"></i>
                <span>{{ session('success') }}</span>
                <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
            </div>
        @endif

        <!-- Main Content -->
        @yield('content')
    </div>

    <!-- Bootstrap JS -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>

    @stack('scripts')
</body>
</html>

### bikin folder namanya layouts

app.blade.php
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>@yield('title', 'Admin Dashboard') | Shopee Clone</title>

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">

    <!-- Bootstrap Icons -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.1/font/bootstrap-icons.css" rel="stylesheet">

    <!-- Poppins Font -->
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

    <style>
        :root {
            --primary: #ee4d2d;
            --primary-light: #ff6b35;
            --primary-dark: #d63c1f;
            --secondary: #25365f;
            --success: #10b981;
            --warning: #f59e0b;
            --danger: #ef4444;
            --gray-bg: #f8f9fa;
            --dark: #1a1a1a;
            --text-light: #6c757d;
            --card-shadow: 0 8px 32px rgba(0,0,0,0.08);
            --card-shadow-hover: 0 16px 48px rgba(238,77,45,0.15);
            --transition: all 0.35s cubic-bezier(0.4, 0, 0.2, 1);
        }

        * { font-family: 'Poppins', sans-serif; margin: 0; padding: 0; box-sizing: border-box; }
        html { scroll-behavior: smooth; }
        body { background: linear-gradient(135deg, var(--gray-bg) 0%, #ffffff 100%); color: var(--dark); }

        /* ======================== CONTENT WRAPPER ======================== */
        .content-wrapper {
            margin-left: 260px;
            padding: 30px;
            min-height: 100vh;
            transition: var(--transition);
        }

        /* ======================== TOPBAR ======================== */
        .topbar {
            background: linear-gradient(135deg, #fff 0%, #f9fafb 100%);
            padding: 20px 30px;
            margin-bottom: 30px;
            border-radius: 15px;
            box-shadow: var(--card-shadow);
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 20px;
        }

        .topbar h1 {
            font-size: 28px;
            font-weight: 700;
            color: var(--dark);
            margin: 0;
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .topbar h1 i {
            color: var(--primary);
            font-size: 32px;
        }

        .topbar-actions {
            display: flex;
            gap: 15px;
            align-items: center;
        }

        .btn-primary {
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
            border: none;
            color: #fff;
            padding: 10px 24px;
            border-radius: 10px;
            font-weight: 600;
            transition: var(--transition);
            display: inline-flex;
            align-items: center;
            gap: 8px;
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 20px rgba(238,77,45,0.3);
        }

        /* ======================== CARDS ======================== */
        .card {
            border: none;
            box-shadow: var(--card-shadow);
            border-radius: 15px;
            transition: var(--transition);
            background: linear-gradient(135deg, #fff 0%, #f9fafb 100%);
            margin-bottom: 20px;
        }

        .card:hover {
            box-shadow: var(--card-shadow-hover);
            transform: translateY(-4px);
        }

        .card-header {
            background: transparent;
            border-bottom: 2px solid rgba(238,77,45,0.1);
            padding: 20px;
        }

        .card-header h5 {
            margin: 0;
            font-weight: 700;
            color: var(--dark);
        }

        .card-body {
            padding: 20px;
        }

        /* ======================== ALERTS ======================== */
        .alert {
            border: none;
            border-radius: 10px;
            padding: 15px 20px;
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .alert i {
            font-size: 20px;
        }

        .alert-success {
            background: rgba(16,185,129,0.1);
            color: #059669;
        }

        .alert-danger {
            background: rgba(239,68,68,0.1);
            color: #dc2626;
        }

        /* ======================== RESPONSIVE ======================== */
        @media (max-width: 768px) {
            .content-wrapper {
                margin-left: 0;
                padding: 15px;
            }

            .topbar {
                flex-direction: column;
                align-items: flex-start;
            }

            .topbar h1 {
                font-size: 20px;
            }

            .topbar-actions {
                width: 100%;
                justify-content: space-between;
            }
        }
    </style>

    @stack('styles')
</head>
<body>
    <!-- Include Sidebar Component -->
    @include('components.sidebar')

    <!-- Content Wrapper -->
    <div class="content-wrapper">
        <!-- Alerts -->
        @if($errors->any())
            <div class="alert alert-danger alert-dismissible fade show" role="alert">
                <i class="bi bi-exclamation-triangle"></i>
                <div>
                    <strong>Terjadi Kesalahan!</strong>
                    <ul style="margin: 0; padding-left: 20px;">
                        @foreach($errors->all() as $error)
                            <li>{{ $error }}</li>
                        @endforeach
                    </ul>
                </div>
                <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
            </div>
        @endif

        @if(session('success'))
            <div class="alert alert-success alert-dismissible fade show" role="alert">
                <i class="bi bi-check-circle"></i>
                <span>{{ session('success') }}</span>
                <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
            </div>
        @endif

        <!-- Main Content -->
        @yield('content')
    </div>

    <!-- Bootstrap JS -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>

    @stack('scripts')
</body>
</html>

###public.blade
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>@yield('title', 'Shopee Clone | Premium Shopping Experience')</title>
    
    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
    
    <!-- Bootstrap Icons -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.1/font/bootstrap-icons.css" rel="stylesheet">
    
    <!-- Poppins Font -->
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

    <style>
        :root {
            --primary: #ee4d2d;
            --primary-light: #ff6b35;
            --primary-dark: #d63c1f;
            --secondary: #25365f;
            --gray-bg: #f8f9fa;
            --dark: #1a1a1a;
            --text-light: #6c757d;
            --success: #10b981;
            --warning: #f59e0b;
            --danger: #ef4444;
            --card-shadow: 0 8px 32px rgba(0,0,0,0.08);
            --card-shadow-hover: 0 16px 48px rgba(238,77,45,0.2);
            --transition: all 0.35s cubic-bezier(0.4, 0, 0.2, 1);
        }

        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Poppins', sans-serif; }
        html { scroll-behavior: smooth; }
        body { background: linear-gradient(135deg, var(--gray-bg) 0%, #ffffff 100%); color: var(--dark); }
        a { text-decoration: none; color: inherit; }

        /* ======================== HEADER ======================== */
        header {
            background: linear-gradient(135deg, var(--secondary) 0%, var(--primary) 100%);
            color: #fff;
            padding: 16px 40px;
            box-shadow: 0 4px 20px rgba(0,0,0,0.1);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .header-container {
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 20px;
            max-width: 1400px;
            margin: 0 auto;
        }

        .logo {
            font-size: 32px;
            font-weight: 700;
            letter-spacing: -1px;
            background: linear-gradient(135deg, #fff 0%, #f0f0f0 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .search-box {
            flex: 1;
            display: flex;
            max-width: 500px;
            gap: 0;
        }

        .search-box input {
            flex: 1;
            padding: 12px 18px;
            border: none;
            border-radius: 8px 0 0 8px;
            outline: none;
            font-size: 14px;
            background: rgba(255,255,255,0.95);
            transition: var(--transition);
        }

        .search-box input:focus {
            background: #fff;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }

        .search-box button {
            padding: 12px 24px;
            background: var(--primary-light);
            border: none;
            border-radius: 0 8px 8px 0;
            color: #fff;
            font-weight: 600;
            cursor: pointer;
            transition: var(--transition);
        }

        .search-box button:hover {
            background: var(--primary-dark);
        }

        .header-actions {
            display: flex;
            gap: 20px;
            align-items: center;
        }

        .header-actions a {
            color: #fff;
            font-weight: 500;
            display: flex;
            align-items: center;
            gap: 6px;
            transition: var(--transition);
            padding: 8px 16px;
            border-radius: 8px;
        }

        .header-actions a:hover {
            background: rgba(255,255,255,0.15);
        }

        /* ======================== CONTENT WRAPPER ======================== */
        .content-wrapper {
            margin-left: 260px;
            padding: 30px;
            min-height: calc(100vh - 80px);
            transition: var(--transition);
        }

        /* ======================== NO SIDEBAR FOR PUBLIC ======================== */
        @media (max-width: 768px) {
            header { padding: 16px 20px; }
            .header-container { gap: 12px; }
            .logo { font-size: 24px; }
            .search-box { max-width: 100%; }
            .content-wrapper { margin-left: 0; padding: 15px; }
        }
    </style>

    @stack('styles')
</head>
<body>
    <!-- Sidebar Component -->
    @include('components.sidebar', ['categories' => $categories ?? collect()])

    <!-- Header -->
    <header>
        <div class="header-container">
            <a href="{{ route('welcome') }}" class="logo">
                <i class="bi bi-shop"></i> Shopee
            </a>
            
            <form action="{{ route('produk.search') }}" method="GET" class="search-box">
                <input type="text" name="q" placeholder="Cari produk..." value="{{ request('q') }}">
                <button type="submit"><i class="bi bi-search"></i></button>
            </form>

            <div class="header-actions">
                @if(auth()->check())
                    <a href="{{ route('home') }}">
                        <i class="bi bi-speedometer2"></i> Dashboard
                    </a>
                    <form action="{{ route('logout') }}" method="POST" style="display: inline;">
                        @csrf
                        <button type="submit" class="header-actions" style="border: none; background: none; padding: 8px 16px;">
                            <i class="bi bi-box-arrow-right"></i> Logout
                        </button>
                    </form>
                @else
                    <a href="{{ route('login') }}">
                        <i class="bi bi-box-arrow-in-right"></i> Login
                    </a>
                    <a href="{{ route('register') }}">
                        <i class="bi bi-person-plus"></i> Register
                    </a>
                @endif
            </div>
        </div>
    </header>

    <!-- Content Wrapper -->
    <div class="content-wrapper">
        @yield('content')
    </div>

    <!-- Bootstrap JS -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>

    @stack('scripts')
</body>
</html>

###bikin folder di views namnya produk (indeks.blade.php)

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Admin Dashboard | Kelola Produk</title>

<!-- Bootstrap CSS -->
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">

<!-- Bootstrap Icons -->
<link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.1/font/bootstrap-icons.css" rel="stylesheet">

<!-- Poppins Font -->
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

<style>
:root {
    --primary: #ee4d2d;
    --primary-light: #ff6b35;
    --primary-dark: #d63c1f;
    --secondary: #25365f;
    --success: #10b981;
    --warning: #f59e0b;
    --danger: #ef4444;
    --gray-bg: #f8f9fa;
    --dark: #1a1a1a;
    --text-light: #6c757d;
    --sidebar-bg: #25365f;
    --sidebar-text: #cfd3e0;
    --card-shadow: 0 8px 32px rgba(0,0,0,0.08);
    --card-shadow-hover: 0 16px 48px rgba(238,77,45,0.15);
    --transition: all 0.35s cubic-bezier(0.4, 0, 0.2, 1);
}

* { font-family: 'Poppins', sans-serif; margin: 0; padding: 0; box-sizing: border-box; }
html { scroll-behavior: smooth; }
body { background: linear-gradient(135deg, var(--gray-bg) 0%, #ffffff 100%); color: var(--dark); }

/* ======================== SIDEBAR ======================== */
.sidebar {
    width: 260px;
    min-height: 100vh;
    background: linear-gradient(180deg, var(--sidebar-bg) 0%, #1f2937 100%);
    color: var(--sidebar-text);
    display: flex;
    flex-direction: column;
    box-shadow: 4px 0 20px rgba(0,0,0,0.15);
    position: fixed;
    left: 0;
    top: 0;
    z-index: 1000;
    transition: var(--transition);
}

.sidebar-header {
    padding: 24px 20px;
    background: rgba(0,0,0,0.2);
    border-bottom: 2px solid rgba(238,77,45,0.2);
}

.sidebar-header h4 {
    margin: 0;
    font-weight: 700;
    font-size: 20px;
    letter-spacing: 0.5px;
    display: flex;
    align-items: center;
    gap: 10px;
    color: #fff;
}

.sidebar-header i {
    color: var(--primary-light);
    font-size: 24px;
}

.sidebar-menu {
    flex: 1;
    padding: 20px 0;
    overflow-y: auto;
}

.sidebar-menu a {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 14px 20px;
    color: var(--sidebar-text);
    text-decoration: none;
    transition: var(--transition);
    border-left: 3px solid transparent;
    position: relative;
    margin: 6px 10px;
    border-radius: 0 10px 10px 0;
}

.sidebar-menu a i {
    font-size: 18px;
    width: 20px;
    text-align: center;
}

.sidebar-menu a:hover,
.sidebar-menu a.active {
    background: rgba(238,77,45,0.15);
    color: #fff;
    border-left-color: var(--primary-light);
    padding-left: 24px;
    box-shadow: inset -3px 0 0 var(--primary);
}

.sidebar-footer {
    padding: 20px;
    border-top: 1px solid rgba(255,255,255,0.1);
}

.sidebar-footer button {
    width: 100%;
    background: linear-gradient(135deg, var(--danger) 0%, #dc2626 100%);
    border: none;
    color: #fff;
    padding: 10px 16px;
    border-radius: 10px;
    font-weight: 600;
    transition: var(--transition);
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
}

.sidebar-footer button:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 20px rgba(239,68,68,0.3);
}

/* ======================== CONTENT ======================== */
.content-wrapper {
    margin-left: 260px;
    padding: 30px;
    min-height: 100vh;
    transition: var(--transition);
}

/* ======================== TOPBAR ======================== */
.topbar {
    background: linear-gradient(135deg, #fff 0%, #f9fafb 100%);
    padding: 20px 30px;
    border-bottom: 2px solid rgba(238,77,45,0.1);
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-radius: 12px;
    margin-bottom: 30px;
    box-shadow: var(--card-shadow);
}

.topbar-left {
    display: flex;
    align-items: center;
    gap: 12px;
    font-size: 24px;
    font-weight: 700;
    color: var(--dark);
}

.topbar-left i {
    color: var(--primary);
}

.topbar-right {
    display: flex;
    align-items: center;
    gap: 8px;
    font-weight: 500;
    color: var(--text-light);
    background: rgba(238,77,45,0.08);
    padding: 8px 16px;
    border-radius: 10px;
}

/* ======================== FORM CARD ======================== */
.form-card {
    background: #fff;
    border-radius: 16px;
    border: none;
    overflow: hidden;
    box-shadow: var(--card-shadow);
    transition: var(--transition);
}

.form-card:hover {
    transform: translateY(-4px);
    box-shadow: var(--card-shadow-hover);
}

.form-card-header {
    background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
    color: #fff;
    padding: 24px;
    font-size: 18px;
    font-weight: 700;
    display: flex;
    align-items: center;
    gap: 10px;
}

.form-card-header i {
    font-size: 24px;
}

.form-card-body {
    padding: 24px;
}

.form-group label {
    font-weight: 600;
    color: var(--dark);
    margin-bottom: 8px;
    display: block;
    font-size: 14px;
}

.form-control, .form-select {
    border: 2px solid #e5e7eb;
    border-radius: 10px;
    padding: 10px 14px;
    transition: var(--transition);
    font-size: 14px;
}

.form-control:focus, .form-select:focus {
    border-color: var(--primary);
    box-shadow: 0 0 0 3px rgba(238,77,45,0.1);
}

.btn-submit {
    background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
    border: none;
    color: #fff;
    padding: 12px 20px;
    border-radius: 10px;
    font-weight: 600;
    transition: var(--transition);
    width: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
}

.btn-submit:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 20px rgba(238,77,45,0.3);
    color: #fff;
}

/* ======================== TABLE CARD ======================== */
.table-card {
    background: #fff;
    border-radius: 16px;
    border: none;
    overflow: hidden;
    box-shadow: var(--card-shadow);
    transition: var(--transition);
}

.table-card:hover {
    transform: translateY(-4px);
    box-shadow: var(--card-shadow-hover);
}

.table-card-header {
    background: linear-gradient(135deg, var(--secondary) 0%, var(--primary) 100%);
    color: #fff;
    padding: 24px;
    font-size: 18px;
    font-weight: 700;
    display: flex;
    align-items: center;
    gap: 10px;
}

.table-card-header i {
    font-size: 24px;
}

.table-responsive {
    padding: 24px;
}

.table {
    margin-bottom: 0;
}

.table thead th {
    border: none;
    background: linear-gradient(135deg, #f9fafb 0%, #f3f4f6 100%);
    color: var(--dark);
    font-weight: 700;
    font-size: 13px;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    padding: 14px;
}

.table tbody tr {
    border-bottom: 1px solid #f3f4f6;
    transition: var(--transition);
}

.table tbody tr:hover {
    background: linear-gradient(135deg, rgba(238,77,45,0.03) 0%, rgba(255,107,53,0.03) 100%);
}

.table tbody td {
    padding: 14px;
    vertical-align: middle;
}

.product-img {
    width: 70px;
    height: 70px;
    object-fit: cover;
    border-radius: 10px;
    transition: var(--transition);
    border: 2px solid #f3f4f6;
}

.product-img:hover {
    transform: scale(1.15);
    border-color: var(--primary);
    box-shadow: 0 8px 20px rgba(238,77,45,0.2);
}

.btn-action {
    padding: 6px 12px;
    border-radius: 8px;
    font-size: 12px;
    font-weight: 600;
    transition: var(--transition);
    border: none;
    cursor: pointer;
    display: inline-flex;
    align-items: center;
    gap: 4px;
}

.btn-edit {
    background: linear-gradient(135deg, var(--warning) 0%, #d97706 100%);
    color: #fff;
    margin-right: 6px;
}

.btn-edit:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 15px rgba(245,158,11,0.3);
    color: #fff;
}

.btn-delete {
    background: linear-gradient(135deg, var(--danger) 0%, #dc2626 100%);
    color: #fff;
}

.btn-delete:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 15px rgba(239,68,68,0.3);
    color: #fff;
}

/* ======================== MODAL ======================== */
.modal-header {
    background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
    color: #fff;
    border: none;
    padding: 20px 24px;
}

.modal-header .btn-close {
    filter: invert(1) brightness(1.2);
}

.modal-body {
    padding: 24px;
}

.modal-body .form-group label {
    font-weight: 600;
    color: var(--dark);
    margin-bottom: 8px;
    display: block;
}

.modal-footer {
    border-top: 1px solid #e5e7eb;
    padding: 16px 24px;
    display: flex;
    gap: 10px;
}

.modal-footer .btn {
    border-radius: 8px;
    font-weight: 600;
    transition: var(--transition);
    padding: 8px 20px;
}

.modal-footer .btn-secondary {
    background: #e5e7eb;
    color: var(--dark);
}

.modal-footer .btn-secondary:hover {
    background: #d1d5db;
    color: var(--dark);
}

.modal-footer .btn-primary {
    background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
    border: none;
    color: #fff;
}

.modal-footer .btn-primary:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 15px rgba(238,77,45,0.3);
    color: #fff;
}

/* ======================== ANIMATIONS ======================== */
.fade-in {
    opacity: 0;
    transform: translateY(30px);
    transition: all 0.6s cubic-bezier(0.4, 0, 0.2, 1);
}

.fade-in.visible {
    opacity: 1;
    transform: translateY(0);
}

/* ======================== ALERT ======================== */
.alert {
    border: none;
    border-radius: 12px;
    padding: 16px 20px;
    display: flex;
    align-items: center;
    gap: 12px;
    margin-bottom: 24px;
}

.alert-success {
    background: linear-gradient(135deg, rgba(16,185,129,0.1) 0%, rgba(16,185,129,0.05) 100%);
    color: var(--success);
    border-left: 4px solid var(--success);
}

.alert-success i {
    font-size: 20px;
}

/* ======================== RESPONSIVE ======================== */
@media (max-width: 992px) {
    .sidebar { width: 240px; }
    .content-wrapper { margin-left: 240px; padding: 20px; }
}

@media (max-width: 768px) {
    .sidebar {
        position: fixed;
        left: -260px;
        top: 0;
        height: 100vh;
        z-index: 2000;
    }
    .sidebar.show { left: 0; }
    .content-wrapper { margin-left: 0; padding: 16px; }
    .topbar { flex-direction: column; gap: 12px; text-align: center; }
    .table-responsive { overflow-x: auto; padding: 12px; }
}

@media (max-width: 480px) {
    .form-card, .table-card { border-radius: 12px; }
    .table { font-size: 12px; }
    .btn-action { padding: 4px 8px; font-size: 11px; }
}
</style>
</head>
<body>

<div class="d-flex">

    <!-- ========== SIDEBAR ========== -->
    <div class="sidebar">
        <div class="sidebar-header">
            <h4><i class="bi bi-shop"></i> Shopee Admin</h4>
        </div>

        <div class="sidebar-menu">
            <a href="{{ route('home') }}">
                <i class="bi bi-speedometer2"></i> Dashboard
            </a>
            <a href="{{ route('produk.index') }}" class="active">
                <i class="bi bi-box-seam"></i> Produk
            </a>
            <a href="{{ route('category.index') }}">
                <i class="bi bi-tag"></i> Kategori
            </a>
            <a href="{{ url('/') }}">
                <i class="bi bi-shop"></i> Public Page
            </a>
        </div>

        <div class="sidebar-footer">
            <form action="{{ route('logout') }}" method="POST">
                @csrf
                <button type="submit">
                    <i class="bi bi-box-arrow-right"></i> Logout
                </button>
            </form>
        </div>
    </div>

    <!-- ========== MAIN CONTENT ========== -->
    <div class="content-wrapper">

        <!-- TOPBAR -->
        <div class="topbar">
            <div class="topbar-left">
                <i class="bi bi-box-seam"></i> Kelola Produk
            </div>
            <div class="topbar-right">
                <i class="bi bi-person-circle"></i> {{ auth()->user()->name }}
            </div>
        </div>

        <!-- FLASH MESSAGE -->
        @if(session('success'))
            <div class="alert alert-success alert-dismissible fade show" role="alert">
                <i class="bi bi-check-circle"></i>
                <span>{{ session('success') }}</span>
                <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
            </div>
        @endif

        <div class="row g-4">

            <!-- ========== FORM TAMBAH PRODUK ========== -->
            <div class="col-lg-4 fade-in">
                <div class="form-card">
                    <div class="form-card-header">
                        <i class="bi bi-plus-circle"></i> Tambah Produk Baru
                    </div>
                    <div class="form-card-body">
                        <form method="POST" action="{{ route('produk.store') }}" enctype="multipart/form-data">
                            @csrf
                            <div class="form-group mb-3">
                                <label>Nama Produk</label>
                                <input type="text" name="nama" class="form-control" placeholder="Masukkan nama produk" required>
                            </div>

                            <div class="form-group mb-3">
                                <label>Kategori</label>
                                <select name="category_id" class="form-select" required>
                                    <option value="" selected disabled>-- Pilih Kategori --</option>
                                    @foreach($categories as $cat)
                                        <option value="{{ $cat->id }}">{{ $cat->nama_kategori }}</option>
                                    @endforeach
                                </select>
                            </div>

                            <div class="form-group mb-3">
                                <label>Deskripsi</label>
                                <textarea name="deskripsi" class="form-control" rows="3" placeholder="Deskripsi produk..."></textarea>
                            </div>

                            <div class="form-group mb-3">
                                <label>Harga (Rp)</label>
                                <input type="number" name="harga" class="form-control" placeholder="Contoh: 50000" required>
                            </div>

                            <div class="form-group mb-3">
                                <label>Stok</label>
                                <input type="number" name="stok" class="form-control" value="0" min="0" required>
                            </div>

                            <div class="form-group mb-4">
                                <label>Foto Produk</label>
                                <input type="file" name="foto" class="form-control" accept="image/*" required>
                            </div>

                            <button type="submit" class="btn-submit">
                                <i class="bi bi-cloud-upload"></i> Simpan Produk
                            </button>
                        </form>
                    </div>
                </div>
            </div>

            <!-- ========== TABEL PRODUK ========== -->
            <div class="col-lg-8 fade-in">
                <div class="table-card">
                    <div class="table-card-header">
                        <i class="bi bi-list-ul"></i> Daftar Produk ({{ $produk->count() }} produk)
                    </div>
                    <div class="table-responsive">
                        <table class="table table-hover">
                            <thead>
                                <tr>
                                    <th><i class="bi bi-image"></i> Foto</th>
                                    <th><i class="bi bi-box"></i> Nama</th>
                                    <th><i class="bi bi-tag"></i> Kategori</th>
                                    <th><i class="bi bi-currency-dollar"></i> Harga</th>
                                    <th><i class="bi bi-boxes"></i> Stok</th>
                                    <th><i class="bi bi-gear"></i> Aksi</th>
                                </tr>
                            </thead>
                            <tbody>
                                @forelse($produk as $item)
                                <tr>
                                    <td>
                                        <img src="{{ asset('images/produk/'.$item->foto) }}" alt="{{ $item->nama }}" class="product-img" onerror="this.src='https://via.placeholder.com/70?text=No+Image'">
                                    </td>
                                    <td><strong>{{ substr($item->nama, 0, 25) }}{{ strlen($item->nama) > 25 ? '...' : '' }}</strong></td>
                                    <td><span style="background: rgba(238,77,45,0.1); color: var(--primary); padding: 4px 10px; border-radius: 6px; font-weight: 600; font-size: 12px;">{{ $item->category->nama_kategori ?? '-' }}</span></td>
                                    <td><strong>Rp {{ number_format($item->harga,0,',','.') }}</strong></td>
                                    <td>
                                        @if($item->stok <= 0)
                                            <span style="background: rgba(239,68,68,0.15); color: var(--danger); padding: 4px 10px; border-radius: 6px; font-weight: 600; font-size: 12px;">❌ Habis</span>
                                        @elseif($item->stok <= 5)
                                            <span style="background: rgba(245,158,11,0.15); color: var(--warning); padding: 4px 10px; border-radius: 6px; font-weight: 600; font-size: 12px;">⚠️ {{ $item->stok }}</span>
                                        @else
                                            <span style="background: rgba(16,185,129,0.15); color: var(--success); padding: 4px 10px; border-radius: 6px; font-weight: 600; font-size: 12px;">✅ {{ $item->stok }}</span>
                                        @endif
                                    </td>
                                    <td>
                                        <button class="btn-action btn-edit" data-bs-toggle="modal" data-bs-target="#editModal{{ $item->id }}">
                                            <i class="bi bi-pencil"></i> Edit
                                        </button>
                                        <form action="{{ route('produk.destroy',$item->id) }}" method="POST" style="display:inline;" onsubmit="return confirm('⚠️ Yakin hapus produk ini?')">
                                            @csrf
                                            @method('DELETE')
                                            <button type="submit" class="btn-action btn-delete">
                                                <i class="bi bi-trash"></i> Hapus
                                            </button>
                                        </form>
                                    </td>
                                </tr>
                                @empty
                                <tr>
                                    <td colspan="6" style="text-align: center; padding: 40px 20px; color: var(--text-light);">
                                        <i class="bi bi-inbox" style="font-size: 32px; display: block; margin-bottom: 10px;"></i>
                                        <strong>Belum ada produk</strong><br>
                                        <small>Tambahkan produk pertamamu sekarang!</small>
                                    </td>
                                </tr>
                                @endforelse
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </div>

        <!-- ========== MODAL EDIT ========== -->
        @foreach($produk as $item)
        <div class="modal fade" id="editModal{{ $item->id }}" tabindex="-1">
            <div class="modal-dialog modal-dialog-centered">
                <div class="modal-content">
                    <form method="POST" action="{{ route('produk.update',$item->id) }}" enctype="multipart/form-data">
                        @csrf
                        @method('PUT')
                        <div class="modal-header">
                            <h5 class="modal-title"><i class="bi bi-pencil-square"></i> Edit Produk</h5>
                            <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
                        </div>
                        <div class="modal-body">
                            <div class="form-group mb-3">
                                <label>Nama Produk</label>
                                <input type="text" name="nama" value="{{ $item->nama }}" class="form-control" required>
                            </div>

                            <div class="form-group mb-3">
                                <label>Kategori</label>
                                <select name="category_id" class="form-select" required>
                                    @foreach($categories as $cat)
                                        <option value="{{ $cat->id }}" {{ $item->category_id == $cat->id ? 'selected':'' }}>
                                            {{ $cat->nama_kategori }}
                                        </option>
                                    @endforeach
                                </select>
                            </div>

                            <div class="form-group mb-3">
                                <label>Deskripsi</label>
                                <textarea name="deskripsi" class="form-control" rows="3">{{ $item->deskripsi }}</textarea>
                            </div>

                            <div class="form-group mb-3">
                                <label>Harga (Rp)</label>
                                <input type="number" name="harga" value="{{ $item->harga }}" class="form-control" required>
                            </div>

                            <div class="form-group mb-3">
                                <label>Stok</label>
                                <input type="number" name="stok" value="{{ $item->stok }}" class="form-control" min="0" required>
                            </div>

                            <div class="form-group mb-3">
                                <label>Foto (Opsional - Kosongkan jika tidak ingin mengubah)</label>
                                <input type="file" name="foto" class="form-control" accept="image/*">
                            </div>
                        </div>
                        <div class="modal-footer">
                            <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">
                                <i class="bi bi-x-circle"></i> Batal
                            </button>
                            <button type="submit" class="btn btn-primary">
                                <i class="bi bi-check-circle"></i> Update Produk
                            </button>
                        </div>
                    </form>
                </div>
            </div>
        </div>
        @endforeach

    </div>
</div>

<!-- Bootstrap JS -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>

<script>
// Fade-in Animation
document.addEventListener('DOMContentLoaded', () => {
    const fadeElements = document.querySelectorAll('.fade-in');
    const observer = new IntersectionObserver(entries => {
        entries.forEach(entry => {
            if(entry.isIntersecting) {
                entry.target.classList.add('visible');
                observer.unobserve(entry.target);
            }
        });
    }, { threshold: 0.1 });
    fadeElements.forEach(el => observer.observe(el));
});
</script>

</body>
</html>

###bikin folder di views namanya services (indeks.blade.php)
@extends('layouts.app')

@section('title', 'Services | Admin Dashboard')

@section('content')
<style>
    .topbar {
        background: linear-gradient(135deg, #fff 0%, #f9fafb 100%);
        padding: 20px;
        margin-bottom: 30px;
        border-radius: 15px;
        box-shadow: var(--card-shadow);
    }

    .topbar h1 {
        font-size: 24px;
        font-weight: 700;
        color: var(--dark);
        margin: 0;
        display: flex;
        align-items: center;
        gap: 12px;
    }

    .topbar h1 i {
        color: var(--primary);
        font-size: 28px;
    }

    .topbar p {
        margin: 8px 0 0 0;
        color: var(--text-light);
    }

    .services-grid {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
        gap: 24px;
        margin-bottom: 40px;
    }

    .service-card {
        background: linear-gradient(135deg, #fff 0%, #f9fafb 100%);
        border-radius: 12px;
        padding: 24px;
        box-shadow: var(--card-shadow);
        transition: var(--transition);
        border-left: 4px solid transparent;
        position: relative;
        overflow: hidden;
    }

    .service-card::before {
        content: '';
        position: absolute;
        top: 0;
        right: 0;
        width: 80px;
        height: 80px;
        background: radial-gradient(circle, rgba(238,77,45,0.1) 0%, rgba(238,77,45,0) 70%);
        border-radius: 50%;
        pointer-events: none;
    }

    .service-card:nth-child(1) {
        border-left-color: #ee4d2d;
    }

    .service-card:nth-child(2) {
        border-left-color: #25365f;
    }

    .service-card:hover {
        transform: translateY(-8px);
        box-shadow: var(--card-shadow-hover);
    }

    .service-header {
        display: flex;
        align-items: flex-start;
        gap: 16px;
        margin-bottom: 16px;
        position: relative;
        z-index: 1;
    }

    .service-icon {
        width: 56px;
        height: 56px;
        border-radius: 12px;
        display: flex;
        align-items: center;
        justify-content: center;
        font-size: 24px;
        flex-shrink: 0;
    }

    .service-card:nth-child(1) .service-icon {
        background: rgba(238, 77, 45, 0.1);
        color: #ee4d2d;
    }

    .service-card:nth-child(2) .service-icon {
        background: rgba(37, 54, 95, 0.1);
        color: #25365f;
    }

    .service-info h3 {
        margin: 0 0 6px 0;
        font-size: 18px;
        font-weight: 700;
        color: var(--dark);
    }

    .service-file {
        font-size: 11px;
        color: var(--text-light);
        font-family: 'Courier New', monospace;
        background: rgba(0,0,0,0.02);
        padding: 4px 8px;
        border-radius: 4px;
        display: inline-block;
    }

    .service-description {
        color: var(--text-light);
        font-size: 13px;
        line-height: 1.6;
        margin: 12px 0;
        position: relative;
        z-index: 1;
    }

    .service-methods {
        margin-top: 16px;
        padding-top: 16px;
        border-top: 1px solid #e5e7eb;
        position: relative;
        z-index: 1;
    }

    .methods-list {
        display: flex;
        flex-direction: column;
        gap: 8px;
    }

    .method-item {
        font-size: 12px;
        color: var(--text-light);
        padding-left: 16px;
        position: relative;
    }

    .method-item::before {
        content: '→';
        position: absolute;
        left: 0;
        color: var(--primary);
        font-weight: bold;
    }

    .method-name {
        font-family: 'Courier New', monospace;
        color: var(--dark);
        font-weight: 500;
        display: block;
        margin-bottom: 2px;
    }

    .method-description {
        color: var(--text-light);
        font-size: 11px;
    }

    .service-footer {
        display: flex;
        gap: 8px;
        margin-top: 16px;
        padding-top: 16px;
        border-top: 1px solid #e5e7eb;
        position: relative;
        z-index: 1;
    }

    .btn {
        flex: 1;
        padding: 8px 12px;
        border: none;
        border-radius: 6px;
        font-size: 12px;
        font-weight: 600;
        cursor: pointer;
        transition: var(--transition);
        text-align: center;
        display: inline-block;
        text-decoration: none;
    }

    .btn-view {
        background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
        color: #fff;
    }

    .btn-view:hover {
        transform: translateY(-2px);
        box-shadow: 0 6px 16px rgba(238,77,45,0.3);
    }

    .btn-copy {
        background: #f3f4f6;
        color: var(--text-light);
        border: 1px solid #e5e7eb;
    }

    .btn-copy:hover {
        background: #e5e7eb;
        color: var(--dark);
    }

    .badge {
        display: inline-block;
        background: rgba(238, 77, 45, 0.1);
        color: var(--primary);
        padding: 4px 8px;
        border-radius: 20px;
        font-size: 11px;
        font-weight: 600;
        text-transform: uppercase;
        letter-spacing: 0.5px;
        margin-top: 8px;
    }

    .section-title {
        font-size: 12px;
        color: var(--text-light);
        text-transform: uppercase;
        letter-spacing: 0.5px;
        font-weight: 700;
        margin-bottom: 10px;
        display: flex;
        align-items: center;
        gap: 8px;
    }

    .section-title i {
        color: var(--primary);
    }
</style>

<!-- Topbar -->
<div class="topbar">
    <h1>
        <i class="bi bi-gear"></i>
        System Services
    </h1>
    <p>Dokumentasi lengkap semua layanan yang tersedia di dalam aplikasi</p>
</div>

<!-- Services Grid -->
<div class="services-grid">
    @foreach($services as $service)
        <div class="service-card">
            <div class="service-header">
                <div class="service-icon">
                    <i class="bi {{ $service['icon'] }}"></i>
                </div>
                <div class="service-info">
                    <h3>{{ $service['name'] }}</h3>
                    <span class="service-file">{{ $service['file'] }}</span>
                </div>
            </div>

            <p class="service-description">
                {{ $service['description'] }}
            </p>

            <div class="service-methods">
                <div class="section-title">
                    <i class="bi bi-list-check"></i>
                    Methods
                </div>
                <div class="methods-list">
                    @foreach($service['methods'] as $methodName => $methodDesc)
                        <div class="method-item">
                            <span class="method-name">{{ $methodName }}</span>
                            <span class="method-description">{{ $methodDesc }}</span>
                        </div>
                    @endforeach
                </div>
            </div>

            <div class="badge">
                {{ count($service['methods']) }} methods
            </div>

            <div class="service-footer">
                <a href="{{ route('services.show', $service['id']) }}" class="btn btn-view">
                    <i class="bi bi-eye"></i> Lihat Detail
                </a>
            </div>
        </div>
    @endforeach
</div>

<!-- Info Section -->
<div style="background: linear-gradient(135deg, #fff 0%, #f9fafb 100%); border-radius: 12px; padding: 24px; box-shadow: var(--card-shadow); margin-top: 30px;">
    <h4 style="font-weight: 700; color: var(--dark); margin: 0 0 12px 0;">
        <i class="bi bi-info-circle" style="color: var(--primary); margin-right: 8px;"></i>
        Tentang Services
    </h4>
    <p style="color: var(--text-light); line-height: 1.8; margin: 0;">
        Services adalah lapisan bisnis logic yang memisahkan logika aplikasi dari controller. 
        Setiap service dirancang untuk menangani operasi spesifik dan dapat digunakan kembali (reusable) 
        di berbagai controller atau tempat lain dalam aplikasi. Hal ini membuat kode lebih terstruktur, 
        mudah dimaintain, dan testable.
    </p>
</div>
@endsection
 
buat folder namnya Services lalu buat ke file "app/Services/ProdukService.php"

isinya 

<?php

namespace App\Services;

use App\Models\Produk;
use App\Models\Category;

class ProdukService
{
    /**
     * Get semua produk dengan pagination (untuk admin/dashboard)
     */
    public function getAllProduk($category_id = null)
    {
        $query = Produk::with('category');
        
        if($category_id) {
            $query->where('category_id', $category_id);
        }
        
        return $query->latest()->paginate(15);
    }

    /**
     * Get semua produk tanpa pagination (untuk public)
     */
    public function getAllProdukPublic($category_id = null)
    {
        $query = Produk::with('category');
        
        if($category_id) {
            $query->where('category_id', $category_id);
        }
        
        return $query->latest()->get();
    }

    /**
     * Get produk by ID
     */
    public function getProdukById($id)
    {
        return Produk::with('category')->findOrFail($id);
    }

    /**
     * Search produk berdasarkan nama atau kategori
     */
    public function searchProduk($query)
    {
        return Produk::where('nama', 'like', "%{$query}%")
            ->orWhereHas('category', function($q) use ($query) {
                $q->where('nama_kategori', 'like', "%{$query}%");
            })
            ->with('category')
            ->get();
    }

    public function createProduk(array $data)
    {
        if(isset($data['foto']) && $data['foto']) {
            $data['foto'] = $this->uploadFoto($data['foto']);
        }
        
        return Produk::create($data);
    }

    public function updateProduk($id, array $data)
    {
        $produk = Produk::findOrFail($id);
        
        if(isset($data['foto']) && $data['foto']) {
            // Hapus foto lama
            if($produk->foto && file_exists(public_path('images/produk/' . $produk->foto))) {
                unlink(public_path('images/produk/' . $produk->foto));
            }
            $data['foto'] = $this->uploadFoto($data['foto']);
        }
        
        $produk->update($data);
        return $produk;
    }

    public function deleteProduk($id)
    {
        $produk = Produk::findOrFail($id);
        
        if($produk->foto && file_exists(public_path('images/produk/' . $produk->foto))) {
            unlink(public_path('images/produk/' . $produk->foto));
        }
        
        $produk->delete();
        return true;
    }

    private function uploadFoto($file)
    {
        $fotoName = time() . '_' . $file->getClientOriginalName();
        $file->move(public_path('images/produk'), $fotoName);
        return $fotoName;
    }
}

CategoryService.php

<?php

namespace App\Services;

use App\Models\Category;

class CategoryService
{
    /**
     * Get semua kategori
     */
    public function getAllCategory()
    {
        return Category::latest()->get();
    }

    /**
     * Get kategori by ID
     */
    public function getCategoryById($id)
    {
        return Category::findOrFail($id);
    }

    /**
     * Create kategori baru
     */
    public function createCategory(array $data)
    {
        return Category::create([
            'nama_kategori' => $data['nama_kategori'],
            'deskripsi' => $data['deskripsi'] ?? null
        ]);
    }

    /**
     * Update kategori
     */
    public function updateCategory($id, array $data)
    {
        $category = Category::findOrFail($id);
        
        $category->update([
            'nama_kategori' => $data['nama_kategori'],
            'deskripsi' => $data['deskripsi'] ?? null
        ]);
        
        return $category;
    }

    /**
     * Delete kategori
     */
    public function deleteCategory($id)
    {
        $category = Category::findOrFail($id);
        $category->delete();
        return true;
    }
}

---


## 🎓 RINGKASAN ALUR KERJA

### Membuat Feature Baru (e.g., Tambah Produk)

**1. CREATE MIGRATION**
```bash
php artisan make:migration create_produks_table
# Edit file, define schema
php artisan migrate
```

**2. CREATE MODEL**
```bash
php artisan make:model Produk
# Define relationships & attributes
```

**3. CREATE SERVICE**
```bash
# Buat file app/Services/ProdukService.php
# Implement business logic (create, update, delete, read)
```

**4. CREATE CONTROLLER**
```bash
php artisan make:controller ProdukController -r
# Implement CRUD methods
# Inject & gunakan service
```

**5. CREATE ROUTES**
```php
// routes/web.php
Route::resource('produk', ProdukController::class)
    ->middleware('auth');
```

**6. CREATE VIEWS**
```bash
# Create file:
# - resources/views/produk/index.blade.php (list)
# - resources/views/produk/create.blade.php (form)
# - resources/views/produk/edit.blade.php (form edit)
# - resources/views/produk/show.blade.php (detail)
```

**7. TEST**
```bash
php artisan serve
npm run dev
# Test di browser
```

---

## 📚 REFERENSI DOKUMEN RESMI

- [Laravel Official Docs](https://laravel.com/docs)
- [Eloquent ORM](https://laravel.com/docs/eloquent)
- [Blade Templates](https://laravel.com/docs/blade)
- [HTTP Requests](https://laravel.com/docs/requests)
- [HTTP Responses](https://laravel.com/docs/responses)
- [Migrations](https://laravel.com/docs/migrations)
- [Authentication](https://laravel.com/docs/authentication)

---

## 📞 COMMAND CHEAT SHEET

```bash
# === PROJECT SETUP ===
composer install               # Install dependencies
npm install                    # Install npm packages
php artisan key:generate      # Generate APP_KEY
php artisan migrate            # Run migrations
npm run dev                    # Start Vite dev server
php artisan serve              # Start Laravel server

# === GENERATE FILES ===
php artisan make:controller NameController    # Controller
php artisan make:model Name                   # Model
php artisan make:migration create_name_table  # Migration
php artisan make:resource NameResource        # Resource
php artisan make:seeder NameSeeder            # Seeder

# === DATABASE ===
php artisan migrate            # Run all migrations
php artisan migrate:rollback   # Undo last migration
php artisan migrate:refresh    # Undo all & run again
php artisan tinker             # Interactive shell
php artisan db:seed            # Run seeders

# === CACHE & OPTIMIZE ===
php artisan cache:clear       # Clear all cache
php artisan config:clear      # Clear config cache
php artisan view:clear        # Clear compiled views
php artisan storage:link      # Create storage symlink

# === TESTING ===
php artisan test              # Run all tests
php artisan test --filter=TestName

# === OTHERS ===
php artisan list              # Show all commands
php artisan tinker            # PHP interactive shell
php artisan route:list        # Show all routes

# === ADMIN VIA TINKER ===
php artisan tinker

$user = User::create([
    'name' => 'Admin',
    'email' => 'admin@gmail.com',
    'password' => Hash::make('password123'),
]);

cek hasil

$user->getRoleNames();
```

---

## 🏁 KESIMPULAN

Modul ini mencakup semua aspek fundamental pengembangan aplikasi Laravel:

✅ **Struktur Project** - Memahami folder dan file penting  
✅ **Database** - Migration, Schema, Relationships  
✅ **Models** - Entitas data dan relasi  
✅ **Controllers** - Business logic & request handling  
✅ **Routes** - URL mapping  
✅ **Services** - Reusable logic  
✅ **Authentication** - Login & security  
✅ **Views** - Frontend templates dengan Blade  
✅ **CRUD** - Create, Read, Update, Delete  
✅ **Best Practices** - Clean code patterns  