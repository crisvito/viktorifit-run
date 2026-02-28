# 🏋️ Viktorifit — Full Stack Health & Machine Learning App

Viktorifit adalah platform kesehatan cerdas yang mengintegrasikan analisis data kebugaran dengan Machine Learning. Proyek ini dibangun dengan arsitektur **microservices** menggunakan **Docker** untuk memudahkan proses pengembangan dan deployment.

---

## 🚀 Tech Stack

| Layer       | Teknologi                   |
| ----------- | --------------------------- |
| Frontend    | Angular (Served via Nginx)  |
| Backend API | Spring Boot 3.5.8 (Java 25) |
| ML Service  | Python (FastAPI & Pandas)   |
| Database    | MySQL 8                     |

---

## 🛠️ Persiapan Instalasi

### 1. Prasyarat

Pastikan sudah menginstall aplikasi berikut:

- **Docker Desktop** (pastikan statusnya **Running**)
- **Git**

### 2. Setup Environment Variables

Aplikasi membutuhkan file `.env` agar setiap layanan dapat saling berkomunikasi.

**Salin file `.env.example` dan rename menjadi `.env`:**

```bash
cp .env.example .env
```

Buka file `.env` dan lengkapi variabel berikut:

| Variabel        | Keterangan                                                  |
| --------------- | ----------------------------------------------------------- |
| `JWT_SECRET`    | Kunci rahasia minimal **32 karakter**                       |
| `BREVO_API_KEY` | API Key dari dashboard Brevo (untuk fitur email)            |
| `ML_API_URL`    | Biarkan default: `http://ml-service:8000` (internal Docker) |
| `MYSQLPASSWORD` | Password database (default: `viktoria03`)                   |

---

## 🏃 Cara Menjalankan Aplikasi

> ⚠️ **PENTING:** Database harus siap sepenuhnya sebelum Backend dijalankan.

### Langkah 1 — Jalankan Database

```bash
docker-compose up -d db
```

Tunggu **15–20 detik** hingga MySQL selesai booting.

### Langkah 2 — Jalankan Semua Service

```bash
docker-compose up --build
```

Flag `--build` memastikan Docker merakit ulang aplikasi jika ada perubahan kode terbaru.

---

## 🌐 Akses Layanan

Setelah terminal menampilkan status **"Started"**, akses layanan melalui URL berikut:

| Layanan            | URL                            | Port (Host) |
| ------------------ | ------------------------------ | ----------- |
| Frontend (Web App) | http://localhost:5173          | 5173        |
| Backend API        | http://localhost:8080/api/v1.0 | 8080        |
| ML Service         | http://localhost:8000          | 8000        |
| Database (MySQL)   | localhost                      | 3307        |

---

## ⚠️ Troubleshooting

**`Communications link failure` / `Connection Refused`**

> Spring Boot mencoba konek ke MySQL sebelum database siap.
> **Solusi:** Jalankan `docker-compose down`, ulangi Langkah 1 (tunggu lebih lama), lalu jalankan Langkah 2.

**`Docker API Not Found`**

> Pastikan Docker Desktop sudah terbuka di system tray (pojok kanan bawah layar).

**Perubahan kode tidak muncul di browser**

> Setelah mengubah kode Java, Python, atau Angular, jalankan kembali:
>
> ```bash
> docker-compose up --build
> ```

---

## 👨‍💻 Author

**Viktorifit** — Computer Science Student at Binus University
