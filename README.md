# mJourni — 30 Liquid Glass Widgets

## Cara pakai
1. Ekstrak ZIP. Buka index.html melalui browser untuk melihat galeri. Setiap .html dapat dibuka sendiri.
2. Untuk Medium, buka https://codepen.io/pen/ dan buat Pen baru. Salin seluruh isi file .txt widget ke panel HTML (panel CSS dan JS kosong). Simpan Pen.
3. Salin URL halaman Pen, bukan kode iframe. Tempel pada baris kosong di editor Medium, tekan Enter dan uji setelah publikasi. Medium menentukan bentuk embed; bisa menjadi kartu link atau tampilan kode/preview, dan ukuran, transparansi wrapper serta interaksi tidak dijamin. Jika tidak tampil, gunakan link Pen sebagai fallback.
4. Untuk carousel, buka Atur gambar, masukkan URL HTTPS langsung ke gambar, satu per baris, lalu Terapkan. Untuk menetapkan gambar bawaan bagi semua pengunjung, edit DEFAULT_IMAGES dalam kode menjadi ["https://.../a.jpg", "https://.../b.jpg"].

## Privasi dan batasan
Tidak ada backend, analitik, atau sinkronisasi. Data input disimpan per widget dan tanggal lokal menggunakan localStorage bila tersedia; bila diblokir hanya bertahan selama halaman terbuka. Data tidak ikut tersimpan ke artikel atau perangkat lain. Jangan menaruh jurnal pribadi, URL foto sensitif, atau rahasia dalam kode Pen publik. URL gambar eksternal menghubungi host gambar. Penyimpanan pada file lokal berbeda antar browser; untuk penggunaan lokal stabil jalankan `python -m http.server 8000` dari folder ini lalu buka http://localhost:8000. Jika menggunakan beberapa jurnal pada satu origin, ubah WIDGET untuk tiap instance agar tidak berbagi data. Banyak widget harian membaca tanggal ketika dibuka; muat ulang saat berganti hari. Desain terinspirasi iOS, bukan komponen native Apple.

## Daftar widget
- 01-progress.html: Daily progress — Geser untuk mencatat progres hari ini.
- 02-calendar.html: Today calendar — Tanggal hari ini ditandai otomatis. Pilih tanggal untuk menulis catatan.
- 03-image-swipe.html: Memory carousel — Masukkan URL gambar, satu per baris. Swipe atau gunakan tombol.
- 04-mood.html: Mood check-in — Apa yang kamu rasakan hari ini?
- 05-energy.html: Energy level — Seberapa besar energimu?
- 06-focus.html: Focus level — Nilai fokusmu hari ini.
- 07-stress.html: Stress check — Catat tingkat stres tanpa menghakimi diri.
- 08-water.html: Water tracker — Catat jumlah gelas air yang kamu minum.
- 09-reading.html: Reading tracker — Catat halaman yang dibaca.
- 10-steps.html: Movement tracker — Tambah langkah secara manual, bukan sensor.
- 11-gratitude.html: Gratitude notes — Tiga hal kecil yang patut disyukuri.
- 12-reflection.html: Evening reflection — Tutup hari dengan refleksi.
- 13-morning.html: Morning intention — Mulai hari dengan arah.
- 14-brain-dump.html: Brain dump — Tuangkan semua yang memenuhi pikiran.
- 15-wins.html: Small wins — Rayakan kemajuan sekecil apa pun.
- 16-lessons.html: Lessons learned — Simpan pelajaran berharga.
- 17-dream.html: Dream journal — Catat mimpi setelah bangun.
- 18-habits.html: Habit checklist — Rutinitas harian yang bisa dicentang.
- 19-self-care.html: Self-care checklist — Luangkan waktu merawat diri.
- 20-shutdown.html: Evening shutdown — Persiapkan diri untuk besok.
- 21-priorities.html: Top 3 priorities — Tentukan tiga prioritas dan centang setelah selesai.
- 22-sleep.html: Sleep journal — Catat durasi tidur secara manual.
- 23-pomodoro.html: Focus timer — Sesi fokus 25 menit, atau atur sendiri.
- 24-breathing.html: Breathing space — Ikuti ritme ringan: tarik 4 detik, hembus 6 detik. Berhenti jika tidak nyaman.
- 25-countdown.html: Event countdown — Hitung mundur menuju tanggal penting.
- 26-habit-streak.html: Habit streak — Tandai hari ini dan lihat jumlah hari berturut-turut.
- 27-quote.html: Daily reminder — Satu pengingat sederhana untuk setiap hari.
- 28-expense.html: Daily spending — Catat pengeluaran harian dalam satu mata uang pilihanmu.
- 29-life-balance.html: Life balance — Nilai empat bidang hidup secara pribadi.
- 30-weekly-review.html: Weekly review — Review mingguan dengan catatan yang disimpan per pekan (Senin).