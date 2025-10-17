# Analisis Data Airbnb di Bangkok

## Overview
Proyek ini melakukan analisis data listing Airbnb di Bangkok. Tujuannya untuk memahami tren harga, jenis kamar yang diminati, lokasi favorit, dan bagaimana ulasan berpengaruh terhadap popularitas listing. Hasilnya diharapkan bisa membantu tim marketing untuk membuat strategi promosi yang lebih tepat sasaran dan meningkatkan performa listing.

## Latar Belakang
Airbnb menghubungkan pemilik properti dengan penyewa jangka pendek. Bangkok jadi salah satu pasar besar Airbnb di Asia Tenggara dengan banyak pilihan akomodasi yang bervariasi dari segi harga, lokasi, dan tipe kamar.

## Masalah Bisnis
Meski banyak listing tersedia, belum ada pemahaman yang jelas tentang apa yang sebenarnya mempengaruhi preferensi pelanggan, seperti:
- Jenis kamar (entire home, private room, shared room, hotel room)
- Rentang harga per malam
- Lokasi listing di distrik-distrik Bangkok
- Aktivitas pelanggan lewat ulasan dan ketersediaan listing

Analisis ini mencoba meng-upayakan pemahaman hal-hal tersebut supaya strategi marketing bisa lebih tepat.

## Dataset
Data berisi sekitar 15.700 listing dengan kolom utama seperti:
- id
- roomtype
- price
- neighbourhood
- latitude, longitude
- jumlah ulasan
- rata-rata ulasan per bulan
- ketersediaan dalam setahun
- tanggal ulasan terakhir

Data sudah dibersihkan dari outlier harga dan data yang nggak sesuai lokasi.

## Tools
- Python (pandas, numpy) untuk olah data
- Matplotlib, Seaborn untuk visualisasi
- Jupyter Notebook sebagai tempat kerja

## Fokus Analisis
Fokus kajian ada di:
1. Hubungan tipe kamar dan harga
2. Pola harga dan aktivitas review
3. Sebar listing di berbagai distrik Bangkok
4. Hubungan antara ulasan, ketersediaan, dan harga

## Temuan Utama
- Harga berbeda signifikan antar tipe kamar, khususnya "Entire home/apt" yang paling populer dan rata-rata harganya paling tinggi.
- Listing tersebar di berbagai distrik, dengan harga rata-rata yang bervariasi.
- Review membantu memahami segmentasi pelanggan dan strategi harga yang optimal.
- Data sudah cukup bersih dan valid untuk dianalisis.

## Kesimpulan
Tipe kamar, lokasi, dan aktivitas ulasan jadi faktor penting dalam menentukan pilihan pelanggan di Airbnb Bangkok. Tipe "Entire home/apt" paling diminati dan punya harga tertinggi. Harga dan ketersediaan turut mempengaruhi popularitas dan strategi pemasaran. Informasi ini bisa dimanfaatkan untuk mengoptimalkan strategi marketing dan pengelolaan listing.

## Rekomendasi
- Fokus pada listing tipe "Entire home/apt" karena permintaan dan harga yang lebih tinggi.
- Sesuaikan harga dengan lokasi dan karakteristik pelanggan.
- Tingkatkan layanan agar lebih banyak review positif.
- Kelola agar listing tetap tersedia secara optimal tapi tidak berlebihan.
- Update data dan analisis secara berkala supaya mengikuti tren terbaru.
- Gunakan segmentasi hasil analisis untuk target promosi yang lebih pas.

## Struktur File
- `Airbnb-Bangkok.ipynb` : Notebook analisis dari mulai data sampai insight.
- `airbnbbangkokanalysis.csv` : Dataset yang sudah dibersihkan.
- `airbnbbangkokbackup.csv` : Dataset lengkap sebagai cadangan.
