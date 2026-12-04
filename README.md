# Ustad Letoy: Pemburu Hantu Desa

Game aksi co-op 3D low-poly gratis. Kamu dan temanmu adalah ustad dari sebuah masjid di desa. Tugas kalian: mengejar dan membunuh monster/hantu yang muncul di malam hari. Siang hari dipakai untuk bersiap — ambil misi warga, beli senjata absurd di Warung Pak RT — lalu bertahan sampai adzan Subuh.

## Unduh dan Main

Unduh versi terbaru di halaman [Releases](https://github.com/Virgioarwa/ustad-letoy-pemburu-hantu-desa/releases):

- **Windows** — `Ustad Letoy 0.0.0.exe` (portable, langsung jalan) atau `Ustad Letoy Setup 0.0.0.exe` (installer)
- **Android** — `ustad-letoy.apk`

Game memuat Three.js dan PeerJS dari CDN, jadi butuh internet saat main. Setiap push ke `main` otomatis membuat Release baru lewat GitHub Actions.

## Cara Main

- **Siang:** ambil misi di Papan Misi, beli senjata di Warung Pak RT, atur perlengkapan.
- **Malam:** hantu bermunculan dari gelap. Bertahan dan selesaikan misi sampai Subuh.
- **Subuh:** selamat satu malam, lanjut ke hari berikutnya. Kalau semua pemain tumbang sebelum Subuh, desa dikuasai hantu.

## Kontrol

- **WASD** — bergerak
- **Mouse (drag)** — putar kamera
- **Klik / F** — serang
- **Spasi** — lompat
- **E** — interaksi (belanja, papan misi, menolong teman)
- **1–6** — ganti senjata
- **P** — jeda
- **B** — Bestiary

## Senjata

| Senjata | Harga |
| --- | --- |
| Panci | Rp0 |
| Sekop | Rp150 |
| Pedang | Rp400 |
| Pistol | Rp900 |
| AK47 | Rp2.000 |
| Bazooka | Rp5.000 |

Senjata dibeli dengan uang dari misi warga.

## Monster

- **Pocong** — melompat-lompat, mata merah
- **Tuyul** — kecil, hijau, cepat, suka mencuri
- **Kuntilanak** — bergaun putih, terbang melayang, tertawa "Hihihihi...!"
- **Genderuwo** — raksasa berbulu hitam 2x tinggi pemain, pukulan kuat, muncul Malam ke-2
- **Kuyang** — kepala terbang tinggi, menukik menyerang; tembak saat menukik atau pakai senjata jarak jauh
- **Alien** — makhluk hijau kecil berkepala besar, datang dengan UFO, bergerak cepat dan bisa teleport

## Multiplayer

Gratis, peer-to-peer (PeerJS), tanpa server berbayar:

1. Pemain 1 buka game, klik **Buat Room**, salin kode room-nya.
2. Pemain 2 buka game di perangkat lain, masukkan kode room, klik **Gabung Room**.
3. Kalau sudah "Terhubung! (2 pemain di room)", berdua klik **Mulai Main Sekarang**.

Multiplayer jalan lintas platform: web, Windows (.exe), dan Android (.apk) bisa main bareng.

## Teknologi

React 19 + Vite 8 + TypeScript + Tailwind CSS, game 3D Three.js di `index.html`. Build Windows pakai Electron, build Android pakai Capacitor 7 — keduanya lewat GitHub Actions (`.github/workflows/build-windows.yml` dan `.github/workflows/build-apk.yml`).

---

Dibuat dengan senang hati di desa, sambil menunggu Subuh.
