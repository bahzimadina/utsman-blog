---
title: "Bagian 8: Memeriksa Hasil Kerja Agen — Verifikasi Tanpa Percaya Buta"
date: 2026-12-24
slug: memeriksa-hasil-kerja-agen
lang: id
pair: memeriksa-hasil-kerja-agen
excerpt: "Agen sudah bisa jalan sendiri dan tahu batasnya. Sekarang soal yang lebih sepi: siapa yang memeriksa hasil kerjanya, dan bagaimana caranya tanpa jadi pekerjaan baru."
tags: [tutorial, agen-ai, verifikasi, produktivitas]
draft: false
series: setup-ai-agent
series_title: Menyiapkan Asisten AI Sendiri, Langkah demi Langkah
part: 8
---

Bagian tujuh ditutup dengan ancang-ancang ke sini: agen sudah bisa jalan sendiri dan tahu batasnya — tapi hasil kerjanya siapa yang periksa?

Ini soal yang suka dilompatin orang pas pertama kali pakai asisten AI. Mereka lihat ringkasan rapih, bahasa bagus, langsung percaya. Padahal agen bisa bikin kesalahan yang sama rapihnya dengan hasil benarnya. Dan makin sering dipakai, makin jarang kita cek.

## Kenapa harus periksa

Ada tiga alasan yang bikin verifikasi bukan pilihan, tapi wajib.

Model bahasa tidak mengerti isi. Dia menyusun kata yang paling mungkin, bukan yang paling benar. Kalau ditanya jumlah donatur bulan lalu, dia bisa menjawab dengan angka yang kedengaran masuk akal — padahal karangan.

Konteks bisa bergeser. Hari ini agen ngerti maksud Anda. Besok, setelah sepuluh perintah lain numpuk di riwayat, "ringkasan rapat" bisa berubah jadi "ringkasan rapat bulan lalu". Perubahan kecil itu sering tidak kentara di kalimat pertama.

Lalu soal alat. Semenjak bagian kelima agen bisa menyentuh aplikasi kerja — kalender, catatan, arsip — kesalahan kecil di perintah bisa jadi aksi besar di dunia nyata. Satu baris salah tik, satu kiriman ke grup yang tidak seharusnya.

Pertanyaannya bukan lagi "apa agen bisa salah", tapi "kapan kita sadar".

## Tiga jenis kesalahan yang sering lepas

Tidak semua kesalahan sama bobotnya. Tiga ini yang paling sering melenggang tanpa ketahuan.

Kesalahan fakta: tanggal meleset, nama keliru, jumlah tidak cocok. Paling gampang ketahuan — asal ada sumber aslinya terbuka di dekat Anda. Kalau tidak, dia lolos begitu saja.

Kesalahan format: agen mengisi kolom yang salah, pakai tanda baca berbeda, atau menulis angka dalam format yang dibaca salah oleh aplikasi lain. Ini yang bikin unggahan gagal tanpa bunyi.

Kesalahan konteks: isi benar, tapi untuk orang yang salah. Atau untuk waktu yang salah. Ini yang paling susah dideteksi otomatis, karena kalimatnya sendiri tidak ada yang aneh.

## Cara verifikasi yang masuk di rutinitas

Satu kebiasaan sederhana, tapi perlu dilatih: jangan lihat hasil agen langsung. Buka sumbernya dulu. Mau itu berkas, kalender, atau catatan — lihat sebentar, baru bandingkan.

Kalau hasilnya berupa pesan yang akan dikirim ke grup, baca seolah Anda penerimanya. Kalimat pertama sering kedengaran wajar. Kalimat ketiga biasanya mulai terasa tidak pas. Itu alarm paling murah yang bisa Anda pasang.

Buat hasil yang berupa angka atau data terstruktur, suruh agen kasih dua hal: hasilnya, dan dari mana dia dapat. Kalau dia tidak bisa menyebut sumber, jangan pakai hasil itu. Sederhana, tapi menyaring banyak sampah.

Untuk agen yang sudah jalan otomatis sejak bagian keenam — tugas pagi, laporan mingguan — percaya hasilnya tanpa cek rutin sama dengan menaruh kunci di bawah keset. Pasang satu langkah verifikasi di ujung setiap tugas otomatis.

Bisa sesederhana ini: agen mengecek sendiri apakah jumlahnya masuk akal. Kalau tidak, dia diam, tidak mengirim apa pun.

Polanya: "sebelum kirim, pastikan A, B, dan C terpenuhi." Agen yang diberi aturan ini akan menahan hasil yang melenceng. Itu jauh lebih baik daripada kiriman salah yang sudah sampai ke banyak orang.

## Menutup dengan pandangan ke depan

Verifikasi bukan soal tidak percaya. Soal menghargai kerja agen dengan memastikan hasilnya pantas dikirim. Bedanya kecil, dampaknya besar.

Bagian ini melengkapi bagian tujuh: di sana soal membatasi akses, di sini soal memastikan yang keluar benar. Dua sisi koin yang sama — keamanan dan mutu.

Dengan agen yang sudah bisa jalan sendiri, tahu batas, dan hasilnya terverifikasi, bagian sembilan akan membahas hal yang paling sering diminta tapi jarang disetel: ingatan jangka panjang. Cara menyimpan hal penting dari obrolan, supaya agen tidak mulai dari nol tiap kali diajak bicara.