# Laravel / AdminLTE 3 Boilerplate

[![Packagist](https://img.shields.io/packagist/v/sebastienheyd/boilerplate.svg?style=flat-square)](https://packagist.org/packages/sebastienheyd/boilerplate)
[![tests](https://github.com/sebastienheyd/boilerplate/actions/workflows/tests.yml/badge.svg)](https://github.com/sebastienheyd/boilerplate/actions/workflows/tests.yml)
[![StyleCI](https://github.styleci.io/repos/86598046/shield?branch=master&style=flat-square)](https://github.styleci.io/repos/86598046)
[![Laravel](https://img.shields.io/badge/Laravel-6.x%20→%2012.x-green?logo=Laravel&style=flat-square)](https://laravel.com/)
[![Nb downloads](https://img.shields.io/packagist/dt/sebastienheyd/boilerplate.svg?style=flat-square)](https://packagist.org/packages/sebastienheyd/boilerplate)
[![MIT License](https://img.shields.io/github/license/sebastienheyd/boilerplate.svg?style=flat-square)](LICENSE)

This package serves as a basis for quickly creating a back-office. 
It includes profile creation and his management, user management, roles, permissions, log viewing and ready to use [components](https://sebastienheyd.github.io/boilerplate/docs/8.x/components/card.html).

It also makes it easy to add other packages to extend the features, have a look to
[sebastienheyd/boilerplate-packager](https://github.com/sebastienheyd/boilerplate-packager) to quickly build your own
package for boilerplate.

Other packages to extend the features :
* [sebastienheyd/boilerplate-media-manager](https://github.com/sebastienheyd/boilerplate-media-manager)
* [sebastienheyd/boilerplate-email-editor](https://github.com/sebastienheyd/boilerplate-email-editor)

---

<a href="https://sebastienheyd.github.io/boilerplate/assets/img/login.png" class="img-link"><img src="https://sebastienheyd.github.io/boilerplate/assets/img/login.png" style="max-width:100%;height:90px;margin-right:.5rem"/></a>
<a href="https://sebastienheyd.github.io/boilerplate/assets/img/add_user.png" class="img-link"><img src="https://sebastienheyd.github.io/boilerplate/assets/img/add_user.png" style="max-width:100%;height:90px;margin-right:.5rem" /></a>
<a href="https://sebastienheyd.github.io/boilerplate/assets/img/role.png" class="img-link"><img src="https://sebastienheyd.github.io/boilerplate/assets/img/role.png" style="max-width:100%;height:90px;margin-right:.5rem" /></a>
<a href="https://sebastienheyd.github.io/boilerplate/assets/img/logs.png" class="img-link"><img src="https://sebastienheyd.github.io/boilerplate/assets/img/logs.png" style="max-width:100%;height:90px;margin-right:.5rem" /></a>
<a href="https://sebastienheyd.github.io/boilerplate/assets/img/dashboard.png" class="img-link"><img src="https://sebastienheyd.github.io/boilerplate/assets/img/dashboard.png" style="max-width:100%;height:90px;margin-right:.5rem" /></a>

## Version Compatibility

| Laravel          | Boilerplate                                                  |
|:-----------------|:-------------------------------------------------------------|
| 11.x &rarr; 12.x | [8.x](https://sebastienheyd.github.io/boilerplate/docs/8.x/) |
| 6.x &rarr; 10.x  | [7.x](https://sebastienheyd.github.io/boilerplate/docs/7.x/) |

## Documentation

The documentation is readable on [Github pages](https://sebastienheyd.github.io/boilerplate/)

## Features

* Configurable [backend theme](https://sebastienheyd.github.io/boilerplate/docs/8.x/howto/change_theme.html) and [components](https://sebastienheyd.github.io/boilerplate/docs/8.x/components/card.html) for [AdminLTE 3](https://adminlte.io/docs/3.0/)
* [Text generation with GPT in TinyMCE](https://sebastienheyd.github.io/boilerplate/docs/8.x/howto/generate_text_gpt.html) with the OpenAI API
* [Customizable dashboard](https://sebastienheyd.github.io/boilerplate/docs/8.x/dashboard/generate_widget.html) with widgets
* Css framework [Bootstrap 4](https://getbootstrap.com/)
* Icons by [Font Awesome 5](https://fontawesome.com/)
* Role-based permissions support by [santigarcor/laratrust](https://github.com/santigarcor/laratrust)
* Forms & Html helpers by [spatie/laravel-html](https://github.com/spatie/laravel-html)
* Menu dynamically builded by [lavary/laravel-menu](https://github.com/lavary/laravel-menu)
* Menu items activated by [sebastienheyd/active](https://github.com/sebastienheyd/active)
* Server-side datatables methods provided by [yajra/laravel-datatables](https://yajrabox.com/docs/laravel-datatables)
* Image manipulation by [intervention/image](https://github.com/intervention/image)
* Gravatar import by [creativeorange/gravatar](https://github.com/creativeorange/gravatar)
* Default languages from [Laravel-Lang/lang](https://github.com/Laravel-Lang/lang)
* Javascript session keep-alive
* Dark mode
* [Localized](https://github.com/sebastienheyd/boilerplate/tree/master/src/resources/lang)

## Installation

1. In order to install Laravel/AdminLTE Boilerplate run :

```
composer require sebastienheyd/boilerplate
```

2. Run the command below to publish assets and configuration files

```
php artisan vendor:publish --tag=boilerplate
```

3. After you set your database parameters run :

```
php artisan migrate
```

**Optional**

If you want to quickly test your Laravel application.

```
php artisan serve
```

Now you can point your browser to [http://localhost:8000/admin](http://localhost:8000/admin)

---

## Quick Start (untuk Tim / Developer)

Bagian ini adalah langkah tambahan supaya anggota tim bisa langsung menjalankan project yang memakai **sebastienheyd/boilerplate** tanpa perlu menebak-nebak setup.

### 0) Prasyarat
Pastikan sudah terpasang:
- **PHP** (sesuai versi Laravel project) + ekstensi umum (mbstring, openssl, pdo, fileinfo, tokenizer, xml, ctype)
- **Composer**
- **Database** (MySQL/MariaDB/PostgreSQL sesuai konfigurasi project)
- (Opsional tapi umum) **Node.js + npm** jika project memakai Vite/Mix untuk asset front-end

### 1) Clone & masuk ke folder project
```bash
git clone <repo-url>
cd <nama-folder-project>
```

### 2) Install dependency backend
```bash
composer install
```

### 3) Siapkan file environment
```bash
cp .env.example .env
```

Lalu set minimal ini di `.env`:
- `APP_NAME`, `APP_URL`
- `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`

### 4) Generate key aplikasi
```bash
php artisan key:generate
```

### 5) Jalankan migrasi (dan seed bila ada)
```bash
php artisan migrate
```

Jika project menyediakan seeder (opsional):
```bash
php artisan db:seed
# atau:
php artisan migrate --seed
```

### 6) Boilerplate sudah discaffold (di repo ini)
Project ini sudah pernah menjalankan:
```bash
php artisan boilerplate:scaffold
```

Jadi untuk tim yang hanya **clone repo**, biasanya **tidak perlu** menjalankan `vendor:publish` lagi.

Jika suatu saat butuh **republish aset/config** (misalnya setelah update versi package), baru jalankan:
```bash
php artisan vendor:publish --tag=boilerplate --force
```

> Hati-hati: `--force` bisa menimpa file yang sudah ada.

### 7) (Opsional) Install & build asset front-end
Kalau project menggunakan Vite/Mix atau ada file `package.json`:
```bash
npm install
npm run dev
# atau untuk build produksi:
npm run build
```

### 8) Jalankan aplikasi
```bash
php artisan serve
```

Akses:
- Admin panel: `http://localhost:8000/admin`

### 9) Membuat user admin pertama (karena /admin akan redirect ke Register)
Saat mengakses `http://127.0.0.1:8000/admin`, aplikasi akan otomatis redirect ke halaman **Register** jika belum ada akun (atau belum login).

1) Pastikan database sudah siap dan migrasi sudah dijalankan:
```bash
php artisan migrate
```

2) Buka:
- `http://127.0.0.1:8000/admin`
- Daftarkan akun pertama lewat **Register**
- **Login** dengan akun yang sudah di daftarkan

### 10) Troubleshooting cepat
- **"Could not open input file: artisan"** → pastikan terminal berada di folder root Laravel (yang ada file `artisan`).
- Error DB (migrate gagal) → cek `.env` dan pastikan service database aktif.
- Permission/storage error → coba:
  ```bash
  php artisan storage:link
  php artisan config:clear
  php artisan cache:clear
  ```

---

## Quick Start Docker (untuk Tim / Developer)
Bagian ini adalah langkah tambahan supaya anggota tim bisa langsung menjalankan project yang memakai **Docker** tanpa perlu menebak-nebak setup.

### 1) Letakkan folder docker dan file ._docker setara dengan folder public

### 2) Ubah volumes path pada file docker-compose.yml
Ubah path folder nya saja, untuk :/var/www/html biarkan
```bash
D:\CodeCamp\project-bipa:/var/www/html # Mount source code di host ke dalam container
```

### 3) Tambahkan db di file docker-compose.yml
tambahkan kode di bawah ini dan tempatkan di dalam services
```bash
db:
    image: mysql:8.0
    container_name: bipa-mysql
    restart: always
    environment:
      MYSQL_DATABASE: test_bipa_db
      MYSQL_ROOT_PASSWORD: rootpassword
    ports:
      - "3307:3306" # Port 3307 di laptop kamu, 3306 di dalam container
    volumes:
      - ./mysql_data:/var/lib/mysql # Agar data database tidak hilang saat container mati
```

### 4) Sesuaikan di file .env
sesuaikan file .env dengan db di file docker compose.yml sehingga : 
```bash
DB_CONNECTION=mysql
DB_HOST=db
DB_PORT=3306
DB_DATABASE=test_bipa_db
DB_USERNAME=root
DB_PASSWORD=rootpassword
```

### 5) Ubah volumes path
Ubah path folder nya saja, untuk :/var/www/html biarkan
```bash
D:\CodeCamp\project-bipa:/var/www/html # Mount source code di host ke dalam container
```

### 6) Menjalankan Container
```bash
docker-compose up -d --build
```

### 7) Masuk ke Container
```bash
docker exec -it sistem-bipa bash
```
### 8) Jika sudah di root@ jalankan
```bash
php artisan migrate
```


## Package update (Laravel < 8.6.9)

Boilerplate comes with assets such as Javascript, CSS, and images. Since you typically will need to overwrite the assets
every time the package is updated, you may use the ```--force``` flag :

```
php artisan vendor:publish --tag=boilerplate-public --force
```

To auto update assets each time package is updated, you can add this command to `post-update-cmd` into the
file `composer.json` at the root of your project.

```json
{
    "scripts": {
        "post-update-cmd": [
            "@php artisan vendor:publish --tag=boilerplate-public --force --ansi"
        ]
    }
}
```

## Tests / Coding standards

This package is delivered with a `Makefile` used to launch checks for the respect of coding standards and the unit tests

Just call `make` to see the list of commands.

## Contributing

Please see [CONTRIBUTING.md](CONTRIBUTING.md) for details and a todolist.

## Credits

- [Sébastien HEYD](https://github.com/sebastienheyd)
- [All Contributors](https://github.com/sebastienheyd/boilerplate/contributors)

## License

This package is free software distributed under the terms of the [MIT license](license.md).

## Special thanks

This project is made with [PhpStorm](https://www.jetbrains.com/phpstorm/) and supported by [JetBrains](https://www.jetbrains.com/?from=LaravelBoilerplate)

[![JetBrains Logo](jetbrains.svg)](https://www.jetbrains.com/?from=LaravelBoilerplate)
