# 📊 Dashboard Monitoring Kualitas Kredit — Power BI
### Portofolio Monitoring & Evaluasi Kredit Perbankan | PostgreSQL → Power BI

---

## Ringkasan Proyek

Dashboard ini adalah **lapisan visualisasi** dari proyek [Loan Portfolio Monitoring (PostgreSQL)](https://github.com/mfauziromadhoni/loan_monitoring-PostgreSQL). Data kredit yang sudah dibersihkan dan dimodelkan di PostgreSQL diekspos lewat tiga view khusus, lalu dibangun menjadi dashboard 4 halaman yang menjawab pertanyaan yang lazim diajukan tim Monitoring & Evaluasi (M&E) kredit:

1. Seberapa sehat kualitas portofolio kredit saat ini?
2. Segmen, produk, dan wilayah mana yang menyumbang risiko terbesar?
3. Seberapa efektif penagihan angsuran dari waktu ke waktu?
4. Debitur mana yang perlu diprioritaskan untuk ditindaklanjuti?

> Seluruh data adalah **data simulasi (sintetis)** yang disusun mengikuti struktur dan istilah perbankan nyata. Tidak ada data nasabah sebenarnya.

---

## Posisi dalam Seri Portofolio

```
[PostgreSQL]  Staging → Cleaning → Production → View
      ↓
[Power BI]    Dashboard Monitoring Kualitas Kredit   ← proyek ini
```

📁 **Repository SQL:** [loan_monitoring-PostgreSQL](https://github.com/mfauziromadhoni/loan_monitoring-PostgreSQL)

---

## Temuan Utama

| Indikator | Hasil | Pembacaan |
|---|---|---|
| Total outstanding aktif | **Rp 81,28 miliar** | Skala portofolio yang dipantau |
| Rekening kredit aktif | **144 rekening** | |
| **NPL Ratio** | **6,6%** | 🔴 Di atas acuan sehat 5% |
| Coverage agunan | **216,8%** | Agunan secara total melebihi outstanding |
| Estimasi PPAP | **Rp 402.03 juta** | Cadangan kerugian (disederhanakan) |
| **Collection Rate** | **83,6%** | 🟡 Di bawah target 90% |
| Debitur dalam Watch List | **40 debitur** | |
| Kasus prioritas "Segera" | **15 kasus** | Perlu eskalasi ke komite kredit |

**Insight yang dihasilkan:**

- **NPL Ratio 6,6% melewati batas acuan 5%.** Bank pada posisi ini lazimnya masuk pengawasan lebih ketat dan menyusun rencana perbaikan.
- **Segmen Konsumer** memiliki NPL tertinggi, sehingga analisis kredit konsumer perlu diperketat.
- **Kota Madiun** memiliki NPL tertinggi, sehingga perlu ditelusuri apakah penyebabnya lokal (sektor usaha, kualitas analisis cabang).
- **Collection Rate 83,6%** berada di bawah target 90%. Penurunan Collection Rate biasanya menjadi sinyal awal sebelum kolektibilitas memburuk.
- **Coverage agunan agregat 216,8% tidak berarti aman.** Angka agregat bisa menutupi kredit tanpa agunan, jadi coverage harus dibaca per jenis agunan (Halaman 2).
- **15 kasus prioritas "Segera"** menjadi daftar kerja langsung bagi tim collection dan relationship manager.

---

## Struktur Dashboard

### Halaman 1 — Ringkasan Eksekutif
Gambaran satu halaman untuk pimpinan: total outstanding, jumlah rekening, NPL Ratio, coverage agunan, dan estimasi PPAP, ditambah gauge NPL terhadap batas 5%, komposisi kolektibilitas, NPL per segmen, dan outstanding per produk.

![Ringkasan Eksekutif](images/01-ringkasan-eksekutif.png)

💡 **Konteks perbankan:** Urutan kartu mengikuti cara pimpinan membaca laporan: seberapa besar portofolio, seberapa sehat, seberapa terlindungi agunan, dan berapa biaya cadangannya.

---

### Halaman 2 — Kualitas & Risiko Kredit
Peta risiko (heatmap) outstanding per segmen × kolektibilitas, NPL per kota untuk melihat konsentrasi wilayah, tabel perhitungan PPAP per kolektibilitas, dan komposisi kolektibilitas per jenis agunan.

![Kualitas dan Risiko Kredit](images/02-kualitas-risiko-kredit.png)

💡 **Konteks perbankan:** Kredit bermasalah **tanpa agunan** adalah kerugian murni karena tidak ada aset yang bisa dieksekusi, sehingga biasanya diprioritaskan tim recovery.

---

### Halaman 3 — Tren Pembayaran
Tren Collection Rate bulanan terhadap target 90%, komposisi status pembayaran (tepat waktu, terlambat, tidak bayar), heatmap Collection Rate per segmen × tahun, dan total denda per tahun.

![Tren Pembayaran](images/03-tren-pembayaran.png)

💡 **Konteks perbankan:** Collection Rate adalah KPI utama tim penagihan. Penurunan beruntun beberapa bulan adalah *early warning* sebelum angka NPL ikut memburuk.

---

### Halaman 4 — Watch List Debitur
Daftar debitur dalam pantauan, dipecah per prioritas (Segera, Tinggi, Sedang) dan per produk, ditambah tabel Top 10 debitur berdasarkan outstanding dengan pewarnaan prioritas otomatis.

![Watch List Debitur](images/04-watch-list-debitur.png)

💡 **Konteks perbankan:** Tindak lanjut berjenjang: "Segera" dieskalasi ke komite kredit atau restrukturisasi, "Tinggi" dikunjungi langsung, "Sedang" cukup dihubungi dan diberi surat peringatan. Sistem ini disebut *Early Warning System*.

---

## Kamus Istilah Singkat

| Istilah | Arti |
|---|---|
| **Outstanding** | Sisa pokok pinjaman yang belum dibayar |
| **Kolektibilitas** | Penilaian kelancaran bayar, dari Kol 1 (Lancar) sampai Kol 5 (Macet) |
| **NPL** | Kredit bermasalah, yaitu Kol 3 sampai 5 |
| **Agunan / Coverage** | Jaminan kredit, dan seberapa besar nilainya menutup outstanding |
| **PPAP** | Cadangan kerugian yang dibentuk bank dan memotong laba |
| **Collection Rate** | Persentase tagihan angsuran yang berhasil tertagih |

---

## Teknik yang Digunakan

| Area | Detail |
|---|---|
| **Pemodelan data** | Satu halaman memakai satu view, sehingga filter bekerja tanpa relasi yang rumit |
| **DAX** | `CALCULATE`, `DIVIDE`, `SUMX` dengan `FILTER`, `SWITCH`, `DISTINCTCOUNT`, dan kolom bantu untuk pengurutan |
| **Visualisasi** | Gauge dengan target, heatmap berbasis conditional formatting, data bars, dan warna dinamis berdasarkan *field value* |
| **Interaktivitas** | Button slicer dengan 5 state warna (default, hover, pressed, selected, disabled) |
| **Desain** | Palet "Ivory, Gold & Midnight" yang terinspirasi identitas Bank Jatim, dengan warna status yang konsisten di semua halaman |

Contoh measure:

```dax
NPL Ratio = DIVIDE([Outstanding NPL], [Outstanding Aktif], 0)

PPAP Wajib =
SUMX(
    FILTER(NplSummary, NplSummary[status_kredit] = "Aktif"),
    MAX(0, NplSummary[total_outstanding] - NplSummary[total_agunan]) *
    SWITCH(NplSummary[kolektibilitas_kode], 1, 0.01, 2, 0.05, 3, 0.15, 4, 0.5, 5, 1, 0)
)
```

---

## Catatan dan Keterbatasan

- **Data sintetis.** Angka dibuat untuk tujuan simulasi dan tidak merepresentasikan bank mana pun.
- **PPAP disederhanakan.** Persentase 1%, 5%, 15%, 50%, dan 100% dipakai untuk simulasi. Praktik bank saat ini memakai pendekatan penurunan nilai berbasis PSAK 71.
- **Perhitungan PPAP per baris view.** Pengurangan agunan dilakukan pada level baris view. Angkanya bisa sedikit berbeda dari query SQL yang menghitung per fasilitas.
- **Pengembangan lanjutan.** Pemodelan bintang (*star schema*) dengan tabel dimensi bersama (segmen, kota, produk) akan memungkinkan satu slicer mengontrol semua halaman.

---

## Cara Membuka

1. Unduh file `loan_monitoring.pbix` dari repository ini.
2. Buka dengan **[Power BI Desktop](https://powerbi.microsoft.com/desktop/)** (gratis).
3. Jika ingin menyambungkan ke database sendiri, jalankan dulu proyek SQL, lalu ubah sumber data lewat **Transform Data → Data source settings**.

---

## File

| File | Keterangan |
|---|---|
| `loan_monitoring.pbix` | File laporan Power BI |
| `images/` | Tangkapan layar tiap halaman dashboard |

---

## Tools

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=flat&logo=microsoft&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)

---

## Tentang Saya

**Muhammad Fauzi Romadhoni**
D4 Teknik Elektro Industri, Politeknik Elektronika Negeri Surabaya
Bersertifikat K3 Umum (BNSP) | Magang di PT PLN UPT Gresik (Perencana dan Evaluator)
Berfokus pada Monitoring & Evaluasi dan Data Analytics di sektor perbankan

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mfauziromadhoni/)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:mfauzir2477@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-Portfolio-181717?style=flat&logo=github&logoColor=white)](https://github.com/mfauziromadhoni)

---

*Portofolio ini dibuat sebagai bagian dari seri portofolio data analytics untuk posisi Monitoring & Evaluasi di sektor perbankan.*
