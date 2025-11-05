# 🎙️ Voice Chat App - Bareng Temen

Aplikasi voice chat sederhana untuk ngobrol bareng temen-temen, mirip Discord!

## 📋 Fitur

- ✅ Voice chat real-time
- ✅ Buat atau join room dengan kode
- ✅ Lihat siapa yang lagi ngomong
- ✅ Mute/unmute microphone
- ✅ Bisa dipakai multiple devices
- ✅ Deteksi siapa yang lagi speaking

## 🚀 Cara Install & Jalankan

### Opsi 1: Pakai Versi Simple (Lokal Only)

File: `voice-chat.html`

1. Buka file `voice-chat.html` langsung di browser
2. Tapi ini cuma bisa testing sendiri, belum bisa connect ke temen

### Opsi 2: Pakai Versi Full (Bisa Bareng Temen)

File: `server.js` + `voice-chat-full.html`

**Step 1: Install Node.js**
- Download dari https://nodejs.org
- Install versi LTS (yang disarankan)

**Step 2: Install Dependencies**
```bash
npm install
```

**Step 3: Jalankan Server**
```bash
npm start
```

Server akan jalan di `http://localhost:3000`

**Step 4: Bagikan ke Temen**
Ada 2 cara:

**A. Kalau temen-temen di jaringan yang sama (WiFi sama):**
1. Cek IP address kamu:
   - Windows: `ipconfig` di CMD, cari IPv4 Address
   - Mac/Linux: `ifconfig` atau `ip addr`
2. Kasih tau temen IP kamu, misal: `http://192.168.1.100:3000`

**B. Kalau temen-temen di tempat berbeda (Internet):**
Kamu perlu deploy ke hosting, pilih salah satu:

1. **Heroku** (Gratis)
   - Daftar di heroku.com
   - Install Heroku CLI
   - Deploy:
   ```bash
   heroku login
   heroku create nama-app-kamu
   git init
   git add .
   git commit -m "Initial commit"
   git push heroku main
   ```

2. **Glitch** (Paling Mudah)
   - Buka glitch.com
   - Upload semua file
   - Otomatis jalan!

3. **Railway** / **Render** (Gratis juga)
   - Daftar dan connect GitHub repo
   - Deploy otomatis

## 📖 Cara Pakai

1. **Buka aplikasi** di browser
2. **Masukkan nama** kamu
3. **Buat room baru** (kosongkan kode) atau **join room temen** (masukkan kode)
4. **Izinkan akses microphone** saat browser minta
5. **Bagikan kode room** ke temen-temen
6. **Mulai ngobrol!** 🎉

## 💡 Tips

- Pastikan temen-temen juga allow microphone
- Gunakan headphone untuk menghindari echo
- Kalau suara putus-putus, cek koneksi internet
- Untuk hasil terbaik, deploy ke hosting dengan HTTPS

## 🔧 Troubleshooting

**Microphone tidak terdeteksi:**
- Cek permission browser (klik ikon gembok di address bar)
- Pastikan microphone tidak dipakai aplikasi lain

**Tidak bisa connect ke temen:**
- Pastikan sama-sama buka URL yang sama
- Cek firewall/antivirus
- Kalau pakai localhost, pastikan di jaringan WiFi yang sama

**Suara tidak keluar:**
- Cek volume device
- Pastikan tidak di-mute
- Refresh browser

## 🛠️ Tech Stack

- HTML/CSS/JavaScript
- WebRTC (untuk peer-to-peer voice)
- Socket.IO (untuk signaling)
- Node.js + Express (server)

## 📝 Catatan

- Aplikasi ini menggunakan WebRTC untuk koneksi peer-to-peer
- STUN server: Google STUN (gratis)
- Untuk production, sebaiknya tambahkan TURN server untuk koneksi yang lebih stabil
- Butuh HTTPS untuk production (microphone access requirement)

## 🎯 Next Steps (Kalau Mau Develop Lebih Lanjut)

- [ ] Tambah chat text
- [ ] Screen sharing
- [ ] Multiple rooms
- [ ] User authentication
- [ ] Recording feature
- [ ] Custom TURN server untuk koneksi lebih stabil

## 📄 License

MIT License - Bebas dipakai dan dimodifikasi!

---

Dibuat dengan ❤️ untuk ngobrol bareng temen-temen
