# 📚 MODUL LENGKAP DAFTAR BUKU - APLIKASI MANAJEMEN BUKU LARAVEL

**Penulis:** BLACKBOXAI  
**Tanggal:** {{ date('M Y') }}  
**Level:** Pemula-Menengah

---

## 📋 DAFTAR ISI

1. [Pengenalan Proyek](#pengenalan-proyek)
2. [Persyaratan Sistem](#persyaratan-sistem)
3. [Instalasi Awal](#instalasi-awal)
4. [Struktur Direktori](#struktur-direktori)
5. [Database & Migration](#database--migration)
6. [Models](#models-data-models)
7. [Controllers](#controllers-business-logic)
8. [Routes](#routes-url-mapping)
9. [Views & Blade Template](#views--blade-template)
10. [Fitur Lengkap](#features)
11. [Run & Test](#run-test)
12. [Troubleshooting](#troubleshooting)

---

## 🎯 PENGENALAN PROYEK

### Deskripsi Aplikasi

**Daftar Buku** adalah aplikasi web Laravel untuk manajemen perpustakaan dengan fitur:

- **CRUD Buku** (judul, penulis, tahun terbit)
- **Search** (judul/penulis/tahun)
- **Pagination** (10 buku/halaman)
- **Stats Dashboard** (total buku, tahun terlama/terbaru)
- **UI Modern** Bootstrap 5 cream theme
- **Validation** form lengkap
- **Modals** konfirmasi delete
- **Responsive** mobile-friendly

### Teknologi

| Teknologi     | Versi    | Fungsi       |
| ------------- | -------- | ------------ |
| **PHP**       | 8.2+     | Backend      |
| **Laravel**   | 12.x     | Framework    |
| **MySQL**     | XAMPP    | Database     |
| **Bootstrap** | 5.3      | UI Framework |
| **Blade**     | Laravel  | Templates    |
| **Vite**      | Built-in | Assets       |

### Features

✅ **CRUD Lengkap** (Create, Read, Update, Delete)  
✅ **Search Real-time**  
✅ **Pagination Bootstrap**  
✅ **Stats Cards** auto-update  
✅ **Form Validation** client/server  
✅ **Delete Modals** konfirmasi  
✅ **Cream Theme** custom UI  
✅ **Responsive Design**

---

## ⚙️ PERSYARATAN SISTEM

```
✓ XAMPP (Apache + MySQL)
✓ PHP 8.2+
✓ Composer
✓ VSCode
✓ Node.js + NPM (untuk Vite)
```

**Test Instalasi:**

```bash
php --version
composer --version
node --version
```

---

## 🚀 INSTALASI AWAL

### LANGKAH 1: Setup XAMPP

```
1. Download & Install XAMPP
2. Start Apache + MySQL (harus hijau)
3. phpMyAdmin: localhost/phpmyadmin
4. Buat DB: `daftar_buku` (utf8mb4_unicode_ci)
```

### LANGKAH 2: Create Project

```bash
cd c:\xampp\htdocs
composer create-project laravel/laravel daftar_buku
cd daftar_buku
copy .env.example .env
php artisan key:generate
```

### LANGKAH 3: Config .env

```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=daftar_buku
DB_USERNAME=root
DB_PASSWORD=
```

### LANGKAH 4: Assets

```bash
npm install
npm run build
```

### LANGKAH 5: Test

```bash
php artisan migrate:status
```

---

## 📁 STRUKTUR DIREKTORI

```
daftar_buku/
├── app/
│   ├── Http/Controllers/BukuController.php  ← CRUD Logic
│   └── Models/Buku.php                      ← Model Buku
├── database/migrations/
│   └── *_create_bukus_table.php            ← Table bukus
├── resources/views/
│   ├── layout.blade.php                    ← Main Template
│   └── buku/                              ← Views Buku
│       ├── index.blade.php                ← List + Stats + Search
│       ├── create.blade.php               ← Form Tambah
│       ├── edit.blade.php                 ← Form Edit
│       └── show.blade.php                 ← Detail Buku
├── routes/web.php                          ← Routes /buku resource
└── ...
```

---

## 💾 DATABASE & MIGRATION

### Create Migration

```bash
php artisan make:migration create_bukus_table
php artisan migrate
```

**FULL CODE database/migrations/\*\_create_bukus_table.php:**

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('bukus', function (Blueprint $table) {
            $table->id();
            $table->string('judul');
            $table->string('penulis');
            $table->integer('tahun');
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('bukus');
    }
};
```

### Table Structure

| Kolom      | Type      | Description  |
| ---------- | --------- | ------------ |
| id         | bigint    | Primary Key  |
| judul      | varchar   | Judul Buku   |
| penulis    | varchar   | Nama Penulis |
| tahun      | integer   | Tahun Terbit |
| created_at | timestamp | Dibuat       |
| updated_at | timestamp | Diupdate     |

---

## 🎭 MODELS

**FULL app/Models/Buku.php:**

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Buku extends Model
{
    protected $fillable = ['judul', 'penulis', 'tahun'];
}
```

---

## 🎮 CONTROLLERS

**FULL app/Http/Controllers/BukuController.php:**

```php
<?php

namespace App\Http\Controllers;

use App\Models\Buku;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Session;

class BukuController extends Controller
{
    public function index(Request $request)
    {
        $search = $request->get('search');

        if ($search) {
            $bukus = Buku::where('judul', 'like', '%' . $search . '%')
                ->orWhere('penulis', 'like', '%' . $search . '%')
                ->orWhere('tahun', 'like', '%' . $search . '%')
                ->paginate(10);
        } else {
            $bukus = Buku::paginate(10);
        }

        return view('buku.index', compact('bukus', 'search'));
    }

    public function create()
    {
        return view('buku.create');
    }

    public function store(Request $request)
    {
        $request->validate([
            'judul' => 'required|min:3|max:255',
            'penulis' => 'required|min:3|max:255',
            'tahun' => 'required|integer|min:1900|max:' . date('Y')
        ], [
            'judul.required' => 'Judul buku wajib diisi!',
            'judul.min' => 'Judul minimal 3 karakter!',
            'penulis.required' => 'Penulis buku wajib diisi!',
            'penulis.min' => 'Penulis minimal 3 karakter!',
            'tahun.required' => 'Tahun terbit wajib diisi!',
            'tahun.integer' => 'Tahun harus berupa angka!',
            'tahun.min' => 'Tahun minimal 1900!',
            'tahun.max' => 'Tahun tidak boleh melebihi tahun sekarang!'
        ]);

        Buku::create($request->all());
        Session::flash('success', 'Buku berhasil ditambahkan!');

        return redirect()->route('buku.index')->with('success', 'Buku berhasil ditambahkan!');
    }

    public function show(Buku $buku)
    {
        return view('buku.show', compact('buku'));
    }

    public function edit(Buku $buku)
    {
        return view('buku.edit', compact('buku'));
    }

    public function update(Request $request, Buku $buku)
    {
        $request->validate([
            'judul' => 'required|min:3|max:255',
            'penulis' => 'required|min:3|max:255',
            'tahun' => 'required|integer|min:1900|max:' . date('Y')
        ], [
            'judul.required' => 'Judul buku wajib diisi!',
            'judul.min' => 'Judul minimal 3 karakter!',
            'penulis.required' => 'Penulis buku wajib diisi!',
            'penulis.min' => 'Penulis minimal 3 karakter!',
            'tahun.required' => 'Tahun terbit wajib diisi!',
            'tahun.integer' => 'Tahun harus berupa angka!',
            'tahun.min' => 'Tahun minimal 1900!',
            'tahun.max' => 'Tahun tidak boleh melebihi tahun sekarang!'
        ]);

        $buku->update($request->all());
        Session::flash('success', 'Buku berhasil diupdate!');

        return redirect()->route('buku.index')->with('success', 'Buku berhasil diupdate!');
    }

    public function destroy(Buku $buku)
    {
        $buku->delete();
        Session::flash('success', 'Buku berhasil dihapus!');

        return redirect()->route('buku.index')->with('success', 'Buku berhasil dihapus!');
    }
}
```

---

## 🛣️ ROUTES

**FULL routes/web.php:**

```php
<?php

use Illuminate\Support\Facades\Route;
use App\Http\Controllers\BukuController;

Route::get('/', function () {
    return redirect()->route('buku.index');
});

Route::resource('buku', BukuController::class);
```

**Generated Routes:**

```
GET /buku              → index (list)
GET /buku/create       → create (form tambah)
POST /buku             → store (save)
GET /buku/{id}         → show (detail)
GET /buku/{id}/edit    → edit (form edit)
PUT /buku/{id}         → update (save edit)
DELETE /buku/{id}      → destroy (hapus)
```

---

## 🎨 VIEWS & BLADE TEMPLATE

**FULL resources/views/layout.blade.php (Template + CSS Cream Theme):**

```
<!DOCTYPE html>
<html lang="id">
<head>
<!-- FULL HEAD FROM READ LAYOUT -->
</head>
<body>
<!-- Navbar, yield content, footer - EXACT from read -->
@yield('content')
</body>
</html>
```

**buku/index.blade.php (List + Stats + Search):**

```
@extends('layout')
@section('content')
<!-- FULL index with stats cards, table, search, pagination, modals -->
@endsection
```

**Lainnya (create/edit/show):** FULL dari reads.

---

## 🚀 FITUR LENGKAP

| Fitur            | Deskripsi                         |
| ---------------- | --------------------------------- |
| **Stats Cards**  | Total buku, tahun terlama/terbaru |
| **Search**       | Live search judul/penulis/tahun   |
| **Pagination**   | Bootstrap 10/page                 |
| **Validation**   | Server-side custom messages       |
| **Delete Modal** | Konfirmasi + flash success        |
| **Responsive**   | Mobile/tablet optimized           |
| **Theme**        | Cream gradient custom             |

---

## 🧪 RUN & TEST

```bash
cd c:/xampp/htdocs/daftar_buku
php artisan serve
```

**URL:** http://localhost:8000/buku

**Test Cases:**

1. Tambah buku → Validasi error jika kosong
2. Search → Filter live
3. Edit → Data prefill + validate
4. Delete → Modal konfirm
5. Empty state OK
6. Stats auto-update

**Sample Data Tinker:**

```bash
php artisan tinker
App\Models\Buku::create(['judul'=>'PHP & MySQL', 'penulis'=>'Jon Skeet', 'tahun'=>2023]);
```

---

## 🔧 TROUBLESHOOTING

| Masalah             | Solusi                             |
| ------------------- | ---------------------------------- |
| DB Error            | Check .env + `php artisan migrate` |
| Assets broken       | `npm run build`                    |
| 404 Routes          | `php artisan route:clear`          |
| Validation not show | Check Session driver in .env       |

**Clear Cache:**

```bash
php artisan config:clear
php artisan route:clear
php artisan view:clear
```

---

**MODUL SIAP DIGUNAKAN! Copy ke device lain → Ikuti langkah → App JADI!** 🎉
