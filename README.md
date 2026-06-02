# Panduan Setup Manual Docker - 4 Website Portofolio (Ujian)

Repositori ini berisi 4 website portofolio mandiri yang dikonfigurasi untuk berjalan secara terpisah menggunakan kontainer Docker mandiri (tanpa Docker Compose), sesuai dengan ketentuan pengujian web server Anda.

---

## Ringkasan Konfigurasi Web

| Nama Folder | Web Server (Base Image) | Port Host | Nama Image | Nama Kontainer |
| :--- | :--- | :--- | :--- | :--- |
| **Web1_httpd_taufiq** | Apache (`httpd:alpine`) | **8081** | `web1_httpd` | `container_web1` |
| **Web2_httpd_taufiq** | Apache (`httpd:alpine`) | **8082** | `web2_httpd` | `container_web2` |
| **Web3_nginx_taufiq** | Nginx (`nginx:alpine`)  | **8083** | `web3_nginx` | `container_web3` |
| **Web4_nginx_taufiq** | Nginx (`nginx:alpine`)  | **8084** | `web4_nginx` | `container_web4` |

---

## Langkah-Langkah Build & Running Manual (CLI)

Pastikan terminal Anda berada di direktori `portofolio-sys/` sebelum menjalankan perintah di bawah ini.

### 1. Build Docker Images
Jalankan perintah ini satu per satu untuk membangun image dari masing-masing folder:

```bash
# Build Web 1 (Apache)
docker build -t web1_httpd ./Web1_httpd_taufiq

# Build Web 2 (Apache)
docker build -t web2_httpd ./Web2_httpd_taufiq

# Build Web 3 (Nginx)
docker build -t web3_nginx ./Web3_nginx_taufiq

# Build Web 4 (Nginx)
docker build -t web4_nginx ./Web4_nginx_taufiq
```

*Untuk memastikan semua image telah terbuat, ketik:* `docker images`

---

### 2. Jalankan Kontainer Docker (Running)
Jalankan kontainer dengan mapping port sesuai ketentuan:

```bash
# Jalankan Web 1 (Port 8081)
docker run -d -p 8081:80 --name container_web1 web1_httpd

# Jalankan Web 2 (Port 8082)
docker run -d -p 8082:80 --name container_web2 web2_httpd

# Jalankan Web 3 (Port 8083)
docker run -d -p 8083:80 --name container_web3 web3_nginx

# Jalankan Web 4 (Port 8084)
docker run -d -p 8084:80 --name container_web4 web4_nginx
```

---

### 3. Cara Pengujian Akses Web
Buka browser Anda dan akses tautan berikut:
- **Web 1 (Apache):** [http://localhost:8081](http://localhost:8081)
- **Web 2 (Apache):** [http://localhost:8082](http://localhost:8082)
- **Web 3 (Nginx):** [http://localhost:8083](http://localhost:8083)
- **Web 4 (Nginx):** [http://localhost:8084](http://localhost:8084)

---

### 4. Perintah Manajemen Kontainer Lainnya

* **Melihat Kontainer yang Sedang Berjalan:**
  ```bash
  docker ps
  ```

* **Menghentikan Jalannya Kontainer:**
  ```bash
  docker stop container_web1 container_web2 container_web3 container_web4
  ```

* **Menjalankan Kembali Kontainer yang Berhenti:**
  ```bash
  docker start container_web1 container_web2 container_web3 container_web4
  ```

* **Menghapus Kontainer (Untuk reset):**
  ```bash
  docker rm container_web1 container_web2 container_web3 container_web4
  ```

* **Menghapus Image (Untuk rebuild total):**
  ```bash
  docker rmi web1_httpd web2_httpd web3_nginx web4_nginx
  ```
