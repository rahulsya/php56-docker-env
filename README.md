# PHP 5.6 Docker Template

## Struktur
```
php56-template/
├── docker-compose.yml
├── php/
│   ├── Dockerfile
│   └── php.ini
├── project/        ← taruh semua file PHP di sini
└── logs/
    └── php_error.log
```

---

## Cara Pakai

### 1. Taruh file project
```bash
cp -r /path/to/project/* ./project/
```

### 2. Edit docker-compose.yml
- Ganti `NAMA_PROJECT` dengan nama container yang diinginkan
- Ganti port jika `8080` sudah dipakai

### 3. Jalankan
```bash
# Pastikan network sudah ada (hanya sekali)
docker network create medco_network
docker network connect medco_network mysql57

# Build dan jalankan
docker-compose up -d --build
```

### 4. Akses
```
http://localhost:8080
```

---

## Koneksi MySQL di PHP
```php
// mysql_connect (legacy)
$conn = @mysql_connect('mysql57:3306', 'root', 'password');
mysql_select_db('nama_database', $conn);

// mysqli
$conn = new mysqli('mysql57', 'root', 'password', 'nama_database', 3306);

// PDO
$pdo = new PDO('mysql:host=mysql57;port=3306;dbname=nama_database', 'root', 'password');
```

---

## Monitor Error Log
```bash
tail -f logs/php_error.log
```

## Perintah Berguna
```bash
docker-compose up -d --build   # build dan jalankan
docker-compose down            # stop
docker-compose restart         # restart
docker logs NAMA_PROJECT       # lihat log container
```
