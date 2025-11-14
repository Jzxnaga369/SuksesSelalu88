# SuksesSelalu88

Scheme V1.0
---
## 1. users

Menyimpan data pengguna.

| Field         | Type         | Description          |
| ------------- | ------------ | -------------------- |
| id            | BIGINT PK    | ID user              |
| username      | VARCHAR(50)  | Nama login unik      |
| email         | VARCHAR(100) | Email unik           |
| password_hash | TEXT         | Hash password        |
| created_at    | TIMESTAMP    | Waktu pembuatan akun |
| updated_at    | TIMESTAMP    | Waktu update         |

---

## 2. user_balances

Menyimpan saldo internal pengguna.

| Field      | Type         | Description           |
| ---------- | ------------ | --------------------- |
| user_id    | BIGINT PK/FK | Referensi ke users.id |
| balance    | BIGINT       | Total saldo saat ini  |
| updated_at | TIMESTAMP    | Terakhir diubah       |

---

## 3. topup_transactions

Mencatat semua transaksi top up.

| Field        | Type        | Description                |
| ------------ | ----------- | -------------------------- |
| id           | BIGINT PK   | ID transaksi               |
| user_id      | BIGINT FK   | Referensi ke users.id      |
| amount       | BIGINT      | Nominal top up             |
| status       | VARCHAR(20) | pending / success / failed |
| created_at   | TIMESTAMP   | Waktu transaksi dibuat     |
| completed_at | TIMESTAMP   | Waktu transaksi selesai    |

---

## 4. games

Daftar game yang terhubung ke platform.

| Field      | Type         | Description       |
| ---------- | ------------ | ----------------- |
| id         | BIGINT PK    | ID game           |
| name       | VARCHAR(100) | Nama game         |
| provider   | VARCHAR(50)  | Provider game     |
| api        | VARCHAR(20)  | active / inactive |
| status     | VARCHAR(20)  | active / inactive |
| created_at | TIMESTAMP    | Waktu registrasi  |

---

## 5. game_sessions

Mencatat sesi bermain user dan lokasi via IP.

| Field       | Type        | Description           |
| ----------- | ----------- | --------------------- |
| id          | BIGINT PK   | ID sesi               |
| user_id     | BIGINT FK   | Referensi ke users.id |
| game_id     | BIGINT FK   | Referensi ke games.id |
| start_time  | TIMESTAMP   | Mulai bermain         |
| end_time    | TIMESTAMP   | Selesai bermain       |
| ip_address  | VARCHAR(50) | IP lokasi user        |
| device_info | TEXT        | Data device / browser |

---

## 6. game_actions

Mencatat aktivitas dalam game (opsional, tergantung kebutuhan).
Ini penting ya

| Field       | Type        | Description                       |
| ----------- | ----------- | --------------------------------- |
| id          | BIGINT PK   | ID aksi                           |
| session_id  | BIGINT FK   | Referensi ke game_sessions.id     |
| action_type | VARCHAR(50) | Jenis aksi (win, lose, spin, dll) |
| ip_adress   | BIGINT      | IP Required ini penting           |
| created_at  | TIMESTAMP   | Waktu aksi terjadi                |

---

## 7. transaction_logs

Log universal semua transaksi keuangan dalam platform.

| Field        | Type        | Description                              |
| ------------ | ----------- | ---------------------------------------- |
| id           | BIGINT PK   | ID log                                   |
| user_id      | BIGINT FK   | Referensi ke users.id                    |
| type         | VARCHAR(20) | topup / spend                            |
| amount       | BIGINT      | Nominal transaksi                        |
| reference_id | BIGINT      | ID referensi (ex: topup_transactions.id) |
| created_at   | TIMESTAMP   | Waktu log dibuat                         |

---

### Overview Tabel

* users – menyimpan profil pengguna
* user_balances – menyimpan saldo pengguna
* topup_transactions – mencatat transaksi top up
* games – daftar game yang tersedia
* game_sessions – data sesi bermain dan IP address
* game_actions – log aktivitas dalam game
* transaction_logs – riwayat transaksi platform
