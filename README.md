<div align="center">

# Kiyopon Mini Game

**Mainkan game Kiyopon, kumpulin skor, tuker jadi yen dan exp**

[HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
[CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
[JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
[Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
[Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

</div>

---

## 🕹️ Daftar Game

| Game | Route | Cara Main |
| --- | --- | --- |
| ✊✌️✋ **RPS** | `/rps` | Batu, gunting, kertas lawan Kiyopon. Menang +100, seri +25, kalah game selesai |
| 🧩 **SDX** | `/sdx` | Satukan angka yang sama sampai papan penuh. Geser tanpa gabungan kena minus 5% skor |
| ♟️ **Chess** | `/chess` | Catur lawan Kiyopon. Makan bidak dapat skor, skakmat +1000 |

## ✨ Fitur

- 🎨 **Tema gelap gradasi** ungu, pink, dan emas di semua halaman
- 📱 **Responsif** menyesuaikan ukuran HP, tablet, dan PC
- 🎞️ **Animasi halus**: bidak catur meluncur, ubin SDX bergeser, tangan RPS bergoyang
- 🔐 **Token sekali pakai** dari Kiyopon, link berlaku 20 menit
- 🏆 **Claim skor** terkirim ke Firebase dan ditukar Kiyopon jadi yen dan exp
- 🚫 **Anti copy** teks dan klik kanan dinonaktifkan

## 🔄 Alur Main

```text
Player minta game di Kiyopon
        ↓
Kiyopon membuat token di Firebase
        ↓
Player membuka link /rps?token=xxxx
        ↓
Web memeriksa token, lalu menandainya terpakai
        ↓
Player main sampai selesai
        ↓
Skor dikirim ke Firebase sebagai claim
        ↓
Kiyopon menukar skor jadi yen + exp
```
<div align="center">

© **Hady Zen'in** • Nebula Dynamics Team

*Link game hanya didapat dari Kiyopon*

</div>
