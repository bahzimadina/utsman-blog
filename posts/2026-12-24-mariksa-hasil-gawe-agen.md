---
title: "Bagian 8: Mariksa Hasil Gawé Agén — Ulah Percaya, Kudu Dicekel"
date: 2026-12-24
slug: mariksa-hasil-gawe-agen
lang: su
pair: memeriksa-hasil-kerja-agen
excerpt: "Agén geus bisa jalan sorangan jeung nyaho watesna. Ayeuna soal nu leuwih tiiseun: saha nu mariksa hasil gawéna, jeung kumaha carana sangkan teu jadi pagawéan anyar."
tags: [tutorial, agén-ai, vérifikasi, produktivitas]
draft: false
series: setup-ai-agent
series_title: Nyiapkeun Asisten AI Sorangan, Léngkah demi Léngkah
part: 8
---

Bagian tujuh ditutup ku anclong ka dieu: agén geus bisa jalan sorangan, geus nyaho watesna — tapi hasil gawéna saha nu mariksa?

Ieu soal nu sok kaliwat ku jalma pas mimiti maké asisten AI. Maranéhna ningali ringkesan rapih, basa alus, terus percaya baé. Padahal agén bisa nyieun kasalahan sarua rapihna jeung hasil nu bener. Beuki mindeng dipaké, beuki arang urang mariksa.

## Naha kudu dipariksa

Aya tilu alesan nu ngajadikeun vérifikasi téh lain pilihan, tapi kawajiban.

Modél basa teu ngarti eusi. Manéhna nyusun kecap nu pangmindengna bijil, lain nu pangbenerna. Lamun ditanya jumlah donatur bulan kamari, manéhna bisa ngajawab ku angka nu kadéngé asup akal — padahal ukur ngarang.

Kontéks bisa ngageser. Poe ieu agén ngarti maksud anjeun. Isukan, sanggeus sapuluh paréntah séjén numpuk dina riwayat, "ringkesan rapat" bisa robah jadi "ringkesan rapat bulan kamari". Parobahan leutik kitu mindeng teu katangkep dina kalimah kahiji.

Tuluy soal alat. Ti bagian kalima agén bisa nyabak aplikasi gawé — kalénder, catetan, arsip — kasalahan leutik dina paréntah bisa jadi polah gedé di alam nyata. Salarik salah ngetik, sakali ngirim ka grup nu teu sakuduna.

Pananya lain "naha agén bisa salah", tapi "iraha urang sadar".

## Tilu rupa kasalahan nu mindeng luput

Teu kabéh kasalahan sarua beuratna. Tilu ieu nu pangmindengna ngalolos tanpa kanyahoan.

Kasalahan fakta: tanggal nyéblok, ngaran kaliru, jumlah teu cocog. Pangbabarina kanyahoan — asal aya sumber aslina ngabrulay di gigireun anjeun. Lamun henteu, manéhna lolos kitu baé.

Kasalahan format: agén ngeusian kolom nu salah, maké tanda baca béda, atawa nulis angka dina format nu dibaca salah ku aplikasi séjén. Ieu nu ngajadikeun unggahan gagal tanpa sora.

Kasalahan kontéks: eusina bener, tapi keur jalma nu salah. Atawa keur waktu nu salah. Ieu nu panghéséna didétéksi otomatis, lantaran kalimahna sorangan taya nu anéh.

## Cara vérifikasi nu asup kana rutinitas

Hiji kabiasaan nu perlu dilatih: ulah maca hasil agén langsung. Buka sumberna heula. Rék éta berkas, kalénder, atawa catetan — teang sakedapan, kakara bandingkeun.

Lamun hasilna mangrupa pesen nu rék dikirim ka grup, baca sakumaha anjeun nu narimana. Kalimah kahiji mindeng kadéngé wajar. Kalimah katilu biasana mimiti karasa teu merenah. Éta alarm pangmurahna nu bisa dipasang ku anjeun.

Pikeun hasil nu mangrupa angka atawa data terstruktur, paréntahkeun agén mikeun dua hal: hasilna, jeung ti mana manéhna meunangkeunana. Lamun manéhna teu bisa nyebut sumber, ulah dipaké éta hasil. Basajan, tapi nyaring loba runtah.

Pikeun agén nu geus jalan otomatis ti bagian kagenep — tugas isuk, laporan minggonan — percaya kana hasil tanpa cék rutin sarua jeung neundeun konci di handapeun keset. Pasang hiji léngkah vérifikasi di tungtung unggal tugas otomatis.

Bisa sasederhana kieu: agén mariksa sorangan naha jumlahna asup akal. Lamun henteu, manéhna cicing, teu ngirim nanaon.

Polana: "saméméh ngirim, pastikeun A, B, jeung C kacumponan." Agén nu dibéré aturan kieu bakal nahan hasil nu nyimpang. Éta jauh leuwih hadé tibatan kiriman salah nu geus nepi ka balaréa.

## Nutup ku tetempoan ka hareup

Vérifikasi lain soal teu percaya. Ieu soal ngajénan gawé agén ku mastikeun hasilna pantes dikirim. Bédana leutik, pangaruhna gedé.

Bagian ieu ngalengkepan bagian tujuh: di dinya soal ngawatesan aksés, di dieu soal mastikeun nu kaluar bener. Dua sisi duit nu sarua — kaamanan jeung mutu.

Sanggeus agén bisa jalan sorangan, nyaho wates, jeung hasilna kavérifikasi, bagian salapan bakal ngabahas hal nu pangmindengna dipénta tapi arang disetél: ingetan jangka panjang. Cara nyimpen hal penting tina obrolan, supaya agén teu ngamimitian ti enol unggal diajak nyarita.