# OnDemand_Cloud_Computing

## Cara membuat simulator On Demand Self Service menggunakan firebase

1. Jalankan Perintah Init
Buka terminal di folder project kamu dan ketik: firebase init

2. Pilih Layanan (PENTING!)
Gunakan Spasi untuk memilih dan Enter untuk konfirmasi. Pilih hanya 4 ini:

- Functions: (Untuk mendemokan komputasi on-demand).
- Firestore: (Untuk database NoSQL).
- Realtime Database: (Untuk sinkronisasi data instan).
- Storage: (Untuk penyimpanan file/objek).
- Jangan pilih App Hosting, Hosting, atau Data Connect agar tidak bentrok port lagi.

3. Konfigurasi Default
Ikuti instruksi selanjutnya (pilih yang disarankan):

- Project: Pilih Use an existing project (pilih project yang sudah kamu buat).
- Language: Pilih JavaScript.
- ESLint: Pilih n (agar tidak ribet saat demo).
- Install dependencies: Pilih Y.
- File Rules: Tekan Enter saja untuk semua nama file rules yang ditawarkan (firestore.rules, database.rules.json, dll).

  4. Setup Emulator
Setelah selesai, jalankan perintah ini untuk mengatur simulatornya:

Bash: firebase init emulators

Pilih emulator berikut:

- Functions
- Firestore
- Database
- Storage
- Emulator UI (Sangat penting untuk demo visual!)
- Tips: Gunakan port default yang diberikan (5001, 8080, 9000, 9199, 4000).

5. Masukkan Kode Demo
Buka file functions/index.js ( berisi kode-kode request )

6. Jalankan : firebase emulators:start


