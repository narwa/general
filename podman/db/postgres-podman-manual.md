# Menjalankan Postgres Alpine dengan Podman CLI (Tanpa Compose)

Berikut langkah-langkah menjalankan Postgres Alpine sesuai konfigurasi di `podman-compose.yaml`, tanpa menggunakan podman-compose:

---

## 1. Buat Volume untuk Data Postgres
```sh
podman volume create pg_data
```

## 2. Jalankan Container Postgres Alpine
```sh
podman run -d \
  --name postgres_alpine \
  -e POSTGRES_USER=gantenglebah \
  -e POSTGRES_PASSWORD=B3JJMVTww94Kywu \
  -e POSTGRES_DB=postgres \
  -p 5432:5432 \
  --restart unless-stopped \
  --health-cmd='pg_isready -U postgres' \
  --health-interval=30s \
  --health-timeout=5s \
  --health-retries=5 \
  --shm-size=128m \
  --volume pg_data:/var/lib/postgresql/data \
  --memory=256m \
  postgres:alpine
```

## 3. Cek Status Container
```sh
podman ps
```

## 4. Melihat Log Container
```sh
podman logs postgres_alpine
```

## 5. Stop dan Remove Container (opsional)
```sh
podman stop postgres_alpine
podman rm postgres_alpine
```

## 6. Remove Volume (opsional)
```sh
podman volume rm pg_data
```

---

**Catatan:**
- Konfigurasi sudah disesuaikan dengan limit CPU/memori dan healthcheck.
- Untuk environment variable, gunakan username/password sesuai kebutuhan Anda.



## certbot

`sudo certbot --nginx -d pg.obahnow.com`