# Analisis Dua Ide PKM untuk PIMNAS 40 (Siklus PKM 2027)

## WARAS (PKM-PM) dan HEPA-BREATH (PKM-KC)

**Tanggal analisis:** 26 Desember 2026  
**Sumber ide:** `/home/zdann/Downloads/BIKOM 1.pdf`  
**Rujukan analisis sebelumnya:** `/home/zdann/Documents/bismillah pimnas/riset-ide-asisten-penerjemah-puskesmas.md`  
**Catatan waktu:** PIMNAS 39 (Universitas Diponegoro, 2–7 November 2026) sudah selesai. Analisis ini diarahkan untuk siklus PKM 2027/PIMNAS 40. Panduan PKM 2027 belum terbit, sehingga aturan teknis memakai Panduan PKM 2026 sebagai acuan sementara; periksa kembali panduan resmi saat terbit.

> **Keputusan tim (26 Desember 2026):** bahasa yang dipilih adalah **Bahasa Madura**, bukan Bahasa Jawa. Bagian yang menyebut Bahasa Jawa/Blitar di dokumen ini adalah arsip pembanding. Rencana operasional terbaru ada di `rencana-waras-bahasa-madura.md`.

---

## 0. Ringkasan Eksekutif

| Aspek | **WARAS** (PKM-PM) | **HEPA-BREATH** (PKM-KC) |
|---|---|---|
| Inti ide | Pendampingan kader, tenaga kesehatan, dan pasien lansia di Blitar untuk komunikasi kesehatan lintas bahasa Jawa–Indonesia, didukung penerjemah digital, kamus offline, modul, dan rapor komunikasi. | Prototipe hidung elektronik portabel dengan sampling napas alveolar, kompensasi kelembapan, dan model pembelajaran mesin untuk triase gangguan fungsi hati kronis. |
| Kesesuaian skema | **Sangat sesuai PKM-PM** jika diposisikan sebagai program pemberdayaan, bukan pengembangan aplikasi. | **Sesuai PKM-KC** karena luaran utamanya prototipe; tetapi uji klinis pada manusia menambah kompleksitas etik dan waktu. |
| Kebaruan | Sedang. Penerjemah AI dan kamus medis Jawa sudah ada; kebaruan harus diletakkan pada korpus klinis tervalidasi, register, keamanan, dan pemberdayaan kader. | Sedang–tinggi. E-nose untuk penyakit hati sudah banyak; kebaruan ada pada integrasi sampling alveolar + pengkondisian kelembapan + validasi klinis di Indonesia. |
| Kelayakan teknis | Tinggi untuk teks dan kamus offline; **rendah untuk input suara bebas** karena ASR Jawa lansia masih sulit. | Sedang–rendah. Target deteksi amonia ≤1 ppm tidak sesuai dengan kadar klinis; perlu revisi target dan uji analitik. |
| Kesiapan mitra/data | Mitra posyandu lansia dan puskesmas masuk akal; data lokal masih berupa placeholder. | Perlu mitra rumah sakit/hepatologi, ethical clearance, dan akses laboratorium; belum disebutkan. |
| Risiko utama | Program terlihat seperti proyek aplikasi; partisipasi masyarakat dangkal; etika data suara belum dibahas. | Klaim akurasi terlalu cepat; sampel kecil; bias spektrum; sensor tidak selektif; misclassifikasi pasien. |
| Penilaian indikatif (1–5) | **4,0** | **3,0** (bisa naik ke 4,0 jika direvisi tajam) |
| Rekomendasi | **Prioritas utama untuk siklus 2027.** Perbaiki posisi, judul, ruang lingkup suara, register, etika, dan evaluasi. | **Pertimbangkan hanya jika** ada mitra hepatologi, akses lab/etik, dan tim terpisah. Jika tidak, siapkan untuk 2028 dengan data pendahuluan. |

**Kesimpulan utama:**

1. **WARAS lebih mature dan lebih cocok untuk PIMNAS.** Kekuatan terbesarnya adalah kedekatan dengan masalah nyata: istilah keluhan Jawa (`mriyang`, `kemeng`, `mumet`) yang sulit dipetakan ke istilah medis dan rendahnya pemahaman pasien lansia terhadap istilah penyakit. Namun, draft saat ini masih *technology-led*: judul menonjolkan "AI", fitur suara dijanjikan tanpa bukti kelayakan, dan unsur partisipasi/etika belum eksplisit. Jika diperbaiki, WARAS punya peluang kuat di PKM-PM.
2. **HEPA-BREATH punya ambisi dan relevansi tinggi, tetapi draft saat ini mengandung masalah ilmiah kritis.** Target batas deteksi amonia ≤1 ppm bertentangan dengan kadar amonia napas pada sirosis yang dalam literatur hanya sekitar 150–200 ppb (bahkan beberapa studi menemukan perbedaan tidak bermakna). Selain itu, e-nose untuk penyakit hati sudah dipublikasikan sejak 2016, sehingga klaim "belum ada" tidak bisa dipertahankan. Ide ini bisa diubah menjadi proyek yang kuat bila fokusnya digeser ke **modul sampling/pengkondisian napas + validasi analitik + pilot klinis eksploratif**, bukan klaim skrining layanan primer dalam 5 bulan.
3. **Keduanya berada di ruang kompetisi yang ramai.** Penerjemah bahasa daerah berbasis AI sudah ada di PKM-KC (misalnya Norjemah Pihtar, Untan, 2026), dan kamus kedokteran Jawa sudah pernah lolos PIMNAS sejak 2012 (KKJ, UGM). Sensor napas/VOC juga sedang tren di PKM-KC (Glyra UGM, HypoSense ITS, HEBAT USK, ECGRhythmia UNDIP). Karena itu, kebaruan harus dirumuskan secara spesifik dan diuji, bukan sekadar "pakai AI" atau "pakai sensor".
4. **Jangan mengerjakan kedua ide dengan tim yang sama sebagai dua proposal utama.** Keduanya menuntut mitra, data, dan waktu lapangan yang berbeda. Rekomendasi portofolio: **WARAS sebagai prioritas 2027**; HEPA-BREATH dijalankan hanya dengan tim terpisah dan mitra rumah sakit, atau disiapkan untuk siklus 2028 dengan data pendahuluan.

### Lima perbaikan yang paling mendesak

| No | Masalah | Tindakan |
|---|---|---|
| 1 | Judul kedua ide memakai akronim/brand ("WARAS", "AI", "HEPA-BREATH") dan belum menonjolkan aktivitas/hasil. | Ganti judul sesuai usulan di Bagian 3.8 dan 4.8. Simpan nama program di badan proposal. |
| 2 | WARAS menjanjikan input suara bebas, padahal ASR Jawa spontan lansia belum andal. | Jadikan **teks + audio playback** sebagai jalur utama; input suara hanya untuk frasa terbatas dengan konfirmasi. |
| 3 | WARAS belum membahas register (ngoko/krama), ambiguitas makna keluhan, partisipasi, dan etika data. | Tambahkan ke desain program, instrumen, dan lampiran etik. |
| 4 | HEPA-BREATH menargetkan batas deteksi amonia ≤1 ppm, terlalu tinggi untuk kadar klinis. | Turunkan target ke ≤50–100 ppb (idealnya lebih rendah), atau jangan jadikan amonia satu-satunya penanda; tambahkan DMS dan VOC lain. |
| 5 | HEPA-BREATH belum menetapkan endpoint, sampel, dan rencana validasi. | Tetapkan endpoint primer (mis. sirosis/fibrosis lanjut), hitung sampel, pisahkan data latih–uji, dan siapkan etik sejak awal. |

---

## 1. Peta Kompetisi: Apa yang Menang di PIMNAS 37–39 dan 2026?

### 1.1 Skala kompetisi

PIMNAS 39 2026 mempertemukan sekitar **420 tim dari 99 perguruan tinggi**; Universitas Hasanuddin menjadi juara umum ketiga kalinya berturut-turut (PIMNAS 39 UNDIP, 2026). Menurut laporan berita, dari sekitar **25.253 proposal PKM** yang masuk, sekitar **1.121** memperoleh pendanaan dan sekitar **420** tim lolos ke final. Angka ini menunjukkan bahwa lolos PIMNAS bukan hanya soal ide bagus, tetapi soal **kualitas proposal, data pendahuluan, kesiapan mitra, dan kemampuan eksekusi**.

### 1.2 Tren PKM-PM: program, bukan produk

Contoh PKM-PM yang menonjol di PIMNAS 37–39 (sebagian sudah dirangkum di dokumen analisis sebelumnya) menunjukkan pola yang konsisten:

| Contoh | Tahun | PT | Capaian | Pelajaran |
|---|---|---|---|---|
| GEMA IMAM: pendampingan kemandirian ibadah siswa SLB melalui integrasi sensor visual–audio dan sistem manajemen pembelajaran | 39 | ITS | Emas presentasi PM | Teknologi masuk ke dalam program pendampingan, bukan berdiri sendiri. |
| Menstrual Care Education Program untuk murid putri hambatan intelektual | 39 | UNY | Perak poster & presentasi | Sasaran spesifik, praktik terbimbing, evaluasi kemandirian. |
| Sensory-Magnetic Board: edukasi gizi taktil-visual untuk siswa autisme/ADHD | 39 | Politeknik Negeri Jember | Juara favorit presentasi | Media sederhana, tepat sasaran, melibatkan guru. |
| Papan Komunikasi Visual berbasis komunikasi augmentatif dan alternatif untuk siswa tunarungu-wicara | 39 | Undiksha | Finalis PM | Tema komunikasi inklusif sudah terbukti kuat. |
| Transformasi Posyandu Srikandi IV melalui aplikasi triase digital deteksi dini risiko kehamilan | 39 | UMSU | Finalis PM | Aplikasi berfungsi sebagai alat bantu kader, bukan produk utama. |
| Surat Kecil untuk Tuhan: wellbeing dan kewirausahaan anak kompleks kusta | 38 | Unhas | Emas poster & presentasi | Mitra spesifik, program holistik, bukti dampak. |
| Wening Ati: mindfulness untuk lansia | 38 | Unnes | Perak | Intervensi sederhana, mitra panti, evaluasi wellbeing. |
| PEKA REMAJA: peningkatan kapasitas kader kesehatan berbasis budaya lokal | 38 | Gunadarma | Perunggu | Pemberdayaan kader sebagai agen perubahan. |
| KKJ: Kamus Kedokteran Bahasa Jawa (Latin–Inggris–Indonesia–Jawa) | 2012 (PIMNAS XXV) | UGM | Lolos PIMNAS (PKM-K) | **Preseden langsung** untuk kamus medis Jawa; kebaruan WARAS tidak boleh berhenti di kamus. |

**Pola yang menang di PKM-PM:**

- masalah spesifik dan kelompok sasaran jelas (lansia, siswa SLB, santriwati, anak kompleks kusta);
- mitra nyata dan surat kesediaan;
- program pelatihan/pendampingan/terapi yang terstruktur;
- media sederhana yang benar-benar dipakai mitra;
- bukti dampak (pre-post, observasi, FGD, testimoni);
- keberlanjutan (kader champion, SOP, buku pedoman, serah terima);
- kearifan lokal/bahasa sebagai nilai tambah.

**Implikasi untuk WARAS:** posisi "komunikasi kesehatan inklusif untuk lansia penutur bahasa Jawa" masih relatif kosong di PKM-PM. Yang belum banyak adalah program pemberdayaan kader yang **mengubah cara komunikasi** di posyandu/puskesmas, bukan hanya membuat aplikasi. Peluang ini kuat selama luaran utamanya tetap program, dan teknologi hanya alat bantu.

### 1.3 Tren PKM-KC: AI dan sensor kesehatan sedang ramai

Di PKM-KC, ide berbasis sensor dan AI kesehatan sudah sangat kompetitif:

| Contoh | PT | Inti | Status/catatan |
|---|---|---|---|
| **HypoSense** | ITS | Gelang dengan sensor VOC + detak jantung untuk deteksi dini hipoglikemia saat tidur (aseton napas, satuan ppm). | PKM-KC 2026; medali perunggu presentasi PIMNAS 39 (menurut pemberitaan ITS/NGOPI Senja). |
| **Glyra (Glycemia Breath Analyzer)** | UGM | Alat deteksi diabetes non-invasif melalui aseton dalam embusan napas. | PKM-KC; dipublikasikan sebagai inovasi mahasiswa. |
| **HEBAT** | Universitas Syiah Kuala | Inovasi deteksi penyakit paru berbasis sensor. | PKM-KC 2025. |
| **ECGRhythmia** | UNDIP | Wearable ECG berbasis edge AI dengan 1D-CNN untuk deteksi dini aritmia. | PKM-KC 3; perak poster & presentasi PIMNAS 39. |
| **NyxAId** | UNAIR | Smart glasses berbasis AI untuk pertolongan pertama tunanetra. | Finalis PIMNAS 39. |
| **Norjemah Pihtar** | Universitas Tanjungpura | Perangkat penerjemah suara dua arah, real-time, offline, untuk Bahasa Dayak Serawai Ambalau–Indonesia. | PKM-KC 2026; contoh langsung bahwa "penerjemah bahasa daerah berbasis AI" sudah ada di KC. |

**Implikasi untuk HEPA-BREATH:** "e-nose + AI + penyakit" bukan lagi pembeda yang cukup. Juri kemungkinan sudah melihat presentasi serupa dan akan bertanya:

- Apa bedanya dengan Glyra/HypoSense yang juga memakai napas/VOC?
- Apa bedanya dengan studi e-nose penyakit hati (De Vincentis 2016; Germanese 2019; Voss 2022; War 2025)?
- Apakah sensornya benar-benar bisa mendeteksi penanda pada kadar klinis?
- Apakah sudah diuji pada pasien, dengan standar rujukan apa?
- Apakah aman dan etis untuk kader memakainya?

Jawaban atas pertanyaan-pertanyaan ini harus ada di proposal, bukan hanya di presentasi.

### 1.4 Pola yang sering gagal

1. **PKM-PM yang terlalu teknologis:** proposal 80% arsitektur aplikasi, 20% kegiatan masyarakat; mitra hanya pemberi tanda tangan; tidak ada perubahan perilaku yang diukur.
2. **PKM-KC yang terlalu konseptual:** prototipe belum berfungsi, belum ada data uji, klaim "pertama" tanpa pembanding, target kinerja tidak realistis.
3. **Judul melanggar aturan:** memakai akronim/brand, lebih dari 20 kata, atau tidak menonjolkan kegiatan/hasil.
4. **Tanpa baseline:** klaim dampak tanpa data awal; tanpa pre-post; tanpa pembanding.
5. **Tanpa etik:** penelitian pada manusia, data pribadi, atau rekaman suara tanpa consent dan perlindungan data.
6. **Sampel kecil dan tanpa validasi:** AUC tinggi pada data latih, tetapi tidak diuji pada data baru; model overfit.
7. **Mitra tidak berkomitmen:** tidak ada surat kesediaan, pembagian peran, atau rencana keberlanjutan.

---

## 2. Metode dan Batasan Analisis

- Analisis ini berbasis telaah literatur terarah (bukan systematic review) pada PubMed/PMC, situs penerbit, ACL Anthology, IEEE, dan sumber resmi PKM/PIMNAS.
- Untuk ide WARAS, analisis sebelumnya (`riset-ide-asisten-penerjemah-puskesmas.md`) menjadi rujukan awal; artikel terbaru 2025–2026 ditambahkan, terutama tentang ASR Jawa, keamanan terjemahan medis, dan preseden PKM.
- Untuk ide HEPA-BREATH, penelusuran difokuskan pada e-nose penyakit hati, amonia napas, VOC hati, karakteristik sensor BME688/SGP41/TGS2602, serta metodologi sampling dan validasi.
- Sebagian sumber 2026 masih sangat baru (mis. ACS Nano Oktober 2026, PKM-KC 2026). Klaim dari sumber tersebut diberi catatan "baru/awal" dan sebaiknya diverifikasi ulang sebelum dikutip di proposal.
- Penilaian kelayakan bersifat ex-ante; validasi sesungguhnya baru bisa dilakukan setelah uji laboratorium, uji lapangan, dan konsultasi mitra.

---

## 3. Ide 1: WARAS — Penerjemah Bahasa Jawa untuk Komunikasi Kesehatan di Blitar (PKM-PM)

### 3.1 Ringkasan ide dari PDF

**Judul draf:** "WARAS: Penerapan AI Penerjemah Bahasa Jawa untuk Memperlancar Komunikasi Pasien dan Tenaga Kesehatan Blitar"

**Skema:** PKM-PM. **Mitra:** posyandu lansia/kelompok kader kesehatan di Kabupaten Blitar, Jawa Timur; Puskesmas menjadi validator istilah medis.

**Konteks kebahasaan:** Indonesia memiliki 718 bahasa daerah, dan 74,77% penduduk usia 5 tahun ke atas menggunakan bahasa daerah di lingkungan keluarga (Badan Bahasa, 2022; BPS, 2024). Artinya, hambatan bahasa di layanan kesehatan bukan fenomena marginal, terutama bagi pasien lansia.

**Masalah yang diangkat (tiga prioritas):**

1. Pasien menyampaikan keluhan dengan istilah Jawa seperti `mriyang`, `kemeng`, dan `mumet`, sehingga kader/tenaga kesehatan sulit memetakannya ke istilah medis.
2. Pasien kurang memahami nama penyakit dan anjuran tenaga kesehatan (mis. hipertensi, diabetes melitus) karena disampaikan dalam bahasa Indonesia baku.
3. Belum tersedia media penerjemah dan instrumen evaluasi komunikasi kesehatan.

**Tiga media yang ditawarkan:**

1. **Waras Translator:** aplikasi berbasis AI yang menerjemahkan keluhan pasien berbahasa Jawa (teks atau suara) menjadi istilah kesehatan Indonesia dan sebaliknya, tanpa memberi diagnosis.
2. **Kamus Waras:** kamus digital istilah kesehatan Jawa–Indonesia yang disusun bersama kader dan tenaga kesehatan, dapat dipakai tanpa internet.
3. **Modul dan rapor komunikasi kesehatan:** untuk melatih kader dan mencatat perkembangan pemahaman mitra.

**Tahapan:** baseline (pretest, kuesioner), persiapan (koordinasi, konsultasi tenaga kesehatan dan ahli bahasa Jawa), penyusunan (pengumpulan istilah, pembuatan media, buku pedoman mitra), pelaksanaan (pelatihan kader, simulasi, pendampingan), evaluasi (posttest, rapor, kepuasan). **Keberlanjutan:** buku pedoman, kader pendamping sebaya, replikasi ke posyandu lain.

### 3.2 Kesesuaian dengan PKM-PM

| Elemen PKM-PM | Isi draft WARAS | Status | Catatan |
|---|---|---|---|
| Mitra nonkomersial | Posyandu lansia/kelompok kader; Puskesmas sebagai validator | Kuat | Perlu surat kesediaan dari puskesmas dan posyandu; jelaskan peran masing-masing. |
| Masalah prioritas mitra | Keluhan istilah Jawa; pemahaman penyakit; tidak ada media | Kuat | Sudah spesifik dan lokal; lengkapi dengan data baseline (jumlah lansia, prevalensi hipertensi/diabetes, hasil wawancara). |
| Program pemberdayaan | Pelatihan kader, simulasi, pendampingan, modul, rapor | Kuat | Pastikan porsi program > teknologi; tunjukkan kurikulum dan jadwal. |
| Partisipasi masyarakat | Kader dilibatkan menyusun kamus | Sedang | Belum eksplisit co-design, FGD, uji coba oleh pasien, kepemilikan. Tambahkan. |
| Luaran wajib | Laporan, buku pedoman mitra, media sosial | Ada | Tambahan: kamus, translator, modul, rapor. Pastikan kualitas buku pedoman. |
| Keberlanjutan | Kader pendamping sebaya, replikasi | Sedang | Tambahkan SOP, penanggung jawab, jadwal monitoring, komitmen mitra. |
| Etika dan data pribadi | Belum dibahas | Lemah | Wajib: consent, rekaman suara, de-identifikasi, penyimpanan lokal, UU PDP. |
| Judul | "WARAS: PENERAPAN AI ... BLITAR" | Belum patuh | "AI" akronim tidak baku; tidak ada kata pemberdayaan/kader; kata "Blitar" di akhir kurang konteks. |

**Verdict:** **4/5 — cocok dan layak dilanjutkan**, dengan catatan repositioning dan perbaikan teknis/etis.

### 3.3 Penelitian terdahulu yang serupa

#### A. Hambatan bahasa dan komunikasi kesehatan di Indonesia

| Studi | Konteks | Metode | Temuan utama | Relevansi untuk WARAS |
|---|---|---|---|---|
| Tage et al. (2021) | 22 perawat di wilayah perifer dan perbatasan Indonesia | Fenomenologi | Kesulitan bahasa menimbulkan distres emosional, konflik, dan kesalahpahaman; perlu dukungan pengembangan kompetensi. | Bukti bahwa hambatan bahasa nyata dan berdampak pada relasi perawat–pasien. |
| Dewi et al. (2025) | Puskesmas Hantakan, Kalimantan Selatan; staf dan pasien suku Banjar | Kualitatif | Hambatan bahasa dan persepsi memengaruhi pelayanan. | Konteks puskesmas Indonesia; memperkuat urgensi. |
| Indriani (2025) | Klinik nyeri RSUD Genteng Banyuwangi | Analisis percakapan | Dokter memakai repetition, strategic questioning, koreksi tuturan, adaptasi bahasa untuk mengatasi hambatan verbal/nonverbal. | Strategi komunikasi yang bisa dimasukkan ke pelatihan kader/petugas. |
| Natsir et al. (2026) | Pasien Bugis/Makassar | Pengembangan media + kuasi-eksperimen | Media instruksi medis bilingual (Indonesia–Bugis/Makassar) dengan glosarium meningkatkan pemahaman: +21,8 poin vs +5,5 poin (p<0,001). | **Bukti langsung** bahwa media bilingual terstruktur meningkatkan pemahaman; WARAS perlu membuktikan hal serupa untuk bahasa Jawa dan format digital. |
| Divi et al. (2007); Karliner et al. (2007) | Rumah sakit AS | Studi observasional dan systematic review | Keterbatasan bahasa berhubungan dengan adverse events; interpreter profesional meningkatkan kualitas dan kepuasan. | Justifikasi bahwa komunikasi lintas bahasa adalah isu keselamatan pasien, bukan sekadar kenyamanan. |
| Kreienbrinck et al. (2025) | Layanan kesehatan global | Scoping review 16 alat teknologi | Tantangan utama: akurasi terjemahan, aksesibilitas, learnability; evaluasi usability belum standar. | Alat digital saja tidak cukup; perlu pelatihan, usability, dan bukti dampak. |

**Kesimpulan:** masalah yang diangkat WARAS nyata dan didukung literatur. Namun, bukti di Indonesia masih didominasi studi kualitatif dan media cetak. Belum banyak program pemberdayaan kader berbasis teknologi bahasa daerah yang diuji dampaknya secara kuantitatif. Itulah celah yang bisa diisi WARAS.

#### B. Bahasa Jawa, register, dan teknologi bahasa

| Sumber | Apa yang menunjukkan | Implikasi |
|---|---|---|
| KKJ: Kamus Kedokteran Bahasa Jawa (UGM, 2012) | Sekitar 200 kosakata medis dalam empat bahasa (Latin–Inggris–Indonesia–Jawa); lolos ke PIMNAS XXV sebagai PKM-K; dijual sebagai buku saku tenaga kesehatan. | **Bukan ide baru** untuk kamus istilah medis Jawa. WARAS harus melampaui kamus statis: digital, audio, register, frasa, dan bukti dampak. |
| Prayoga et al. (2026) | Evaluasi model MT/LLM untuk terjemahan Indonesia–Jawa lintas tingkat tutur (ngoko/krama): fine-tuning membantu, tetapi model masih tidak konsisten membedakan register. | Register adalah masalah kunci. Penerjemah klinis harus menandai ngoko/krama/krama inggil dan tidak boleh salah tutur, terutama untuk lansia. |
| Winata et al. (2023) NusaX; Cahyawijaya et al. (2023) NusaWrites; Owen et al. (2024) Komodo-7B; Tan & Zhu (2024) NusaMT-7B; Ng et al. (2025) SEA-LION | Sumber daya dan model bahasa daerah Indonesia sudah berkembang; bahasa Jawa relatif besar. | Model dasar tersedia, tetapi domain umum. Untuk puskesmas, dibutuhkan korpus dan validasi klinis, bukan model serba tahu. |
| Raharjo & Zahra (2025) | Fine-tuning Whisper untuk Jawa–Sunda menghasilkan WER 14,97% (Jawa) pada data uji. | ASR Jawa bisa cukup baik pada kondisi terkontrol, tetapi ini hasil fine-tuning pada korpus tertentu. |
| Pranida et al. (2025) | Uji ketahanan Whisper pada suara bising Jawa/Sunda; noise-aware training membantu. | Suara posyandu/puskesmas tidak bersih; perlu evaluasi dalam kondisi bising. |
| Jarin et al. (2025) | Generative fusion decoding untuk Indonesian/javanese/Sundanese: keuntungan untuk Jawa kecil/tidak konsisten; WER Jawa masih tinggi pada benchmark. | Jangan mengandalkan ASR zero-shot untuk keluhan spontan. |
| Mozilla Data Collective & DrivenData (2026), Lost in Transcription | Lomba ASR percakapan campur Indonesia–Jawa: WER terbaik sekitar 20,9% pada data uji privat; baseline Whisper jauh lebih buruk. | Bahkan model juara masih salah ~2 dari 10 kata pada percakapan alami. Input suara bebas untuk lansia jelas berisiko. |
| Al Kautsar et al. (2025) | Survei nasional kebutuhan teknologi bahasa Indonesia: penerjemahan dan pencarian informasi menjadi prioritas; privasi menjadi kekhawatiran. | Ada kebutuhan pengguna, tetapi privasi harus ditangani sejak awal. |

**Kesimpulan:** untuk **teks**, model bahasa dan kamus sudah layak; untuk **suara bebas**, terutama lansia dengan logat lokal, campur kode, dan kondisi bising, belum layak dijadikan andalan dalam 5 bulan. Desain sebaiknya **text-first + audio playback**, dengan input suara sebagai opsi terbatas yang dikonfirmasi.

#### C. Keamanan terjemahan medis berbasis AI

| Studi | Temuan | Implikasi desain |
|---|---|---|
| Khoong et al. (2025) | Evaluasi terjemahan instruksi pulang: akurasi tingkat kalimat tinggi, tetapi 16–56% set instruksi mengandung setidaknya satu ketidakakuratan; potensi bahaya hingga 6% per set. | Kesalahan kecil bisa berdampak klinis; perlu pemeriksaan per set instruksi, bukan hanya BLEU/kalimat. |
| Martos et al. (2025) | AI tidak inferior untuk beberapa bahasa, tetapi inferior untuk bahasa lain (China, Somali, Vietnam); kesalahan klinis lebih tinggi pada bahasa kurang terwakili. | Kualitas tidak merata antarbahasa; perlu evaluasi khusus bahasa Jawa dan istilah klinis. |
| Brewster et al. (2025) | Human-in-the-loop (AI + post-editing linguis) menyamai/melampaui terjemahan profesional, lebih disukai, dan lebih cepat. | Penerjemah harus memiliki mode "usulan + konfirmasi petugas"; jangan sepenuhnya otomatis. |
| Nigatu et al. (2025) | Kesalahan MT kesehatan pada Amharic/Tigrinya sering pada terminologi medis, prosedur, bahasa figuratif, dan urutan kata. | Frasa berisiko tinggi (dosis, red flags) harus dikurasi manual. |
| Kreienbrinck et al. (2025) | Review alat digital: akurasi, aksesibilitas, learnability, dan evaluasi usability belum standar. | Rencanakan uji usability dan pelatihan, bukan hanya peluncuran aplikasi. |

**Kesimpulan:** WARAS harus punya **lapisan keselamatan**: frasa tervalidasi, back-translation, label "jangan diterjemahkan otomatis" untuk instruksi berisiko, tombol eskalasi ke petugas, dan disclaimer bukan diagnosis. Risiko ini juga diperkuat oleh bias ASR pada aksen dan penutur non-native (Kumar et al., 2025; Fatapour et al., 2026). Ini justru bisa menjadi **pembeda** dari aplikasi penerjemah umum.

#### D. Pemberdayaan masyarakat dan teach-back

| Sumber | Inti | Relevansi |
|---|---|---|
| Mathie & Cunningham (2003) | Asset-Based Community Development: masyarakat sebagai pemilik aset dan kapasitas. | Kader, posyandu, dan bahasa Jawa adalah aset; program harus berbasis aset, bukan daftar kekurangan. |
| Wallerstein & Duran (2010) | Community-Based Participatory Research: masyarakat terlibat dalam identifikasi, perencanaan, pelaksanaan, evaluasi. | Bukti bahwa partisipasi meningkatkan relevansi dan keadilan intervensi. |
| Yen & Leasure (2019) | Teach-back meningkatkan pemahaman dan outcome edukasi pasien. | Jadikan teach-back metrik utama, bukan sekadar "sudah dijelaskan". |

**Kesimpulan:** WARAS harus mengukur **pemahaman pasien** (teach-back), **self-efficacy kader**, dan **perubahan praktik komunikasi**, bukan hanya jumlah pelatihan atau jumlah pengguna aplikasi.

#### E. Preseden PKM/PIMNAS yang relevan

| Preseden | Skema/tahun | Kemiripan | Perbedaan | Yang harus dilakukan WARAS |
|---|---|---|---|---|
| KKJ: Kamus Kedokteran Bahasa Jawa (UGM) | PKM-K, PIMNAS XXV 2012 | Kamus istilah medis Jawa; target tenaga kesehatan. | Buku statis, empat bahasa; tidak ada AI, audio, kader, atau evaluasi dampak. | Jangan klaim "kamus pertama"; posisikan sebagai pengembangan digital + program pemberdayaan. |
| Norjemah Pihtar (Untan) | PKM-KC 2026 | Penerjemah suara dua arah, offline, bahasa daerah. | Bahasa Dayak Serawai Ambalau; fokus pelestarian budaya; bukan program kesehatan/kader. | WARAS di PKM-PM berbeda karena fokus klinis + pemberdayaan; tetapi jangan menjanjikan kemampuan suara yang belum terbukti. |
| MutaCare (UPNVJ) | PKM-KC 39 | AI untuk latihan komunikasi; kesehatan. | Bukan penerjemah bahasa daerah; fokus komunikasi terstruktur. | Ambil pelajaran evaluasi keterampilan komunikasi. |
| Papan Komunikasi Visual (Undiksha) | PKM-PM 39 | Komunikasi inklusif untuk tunarungu-wicara. | Media visual statis; bukan bahasa daerah/AI. | WARAS bisa belajar dari kesederhanaan media dan fokus pada pengguna. |
| GEMA IMAM (ITS) | PKM-PM 39 (emas presentasi) | Teknologi asistif + pendampingan. | Fokus ibadah siswa SLB; bukan bahasa/kesehatan. | Teknologi harus melebur dalam program pendampingan. |

### 3.4 Inovasi: apa yang benar-benar baru?

Banyak klaim di draft WARAS berisiko dianggap bukan kebaruan. Gunakan tabel berikut untuk mempertajam klaim.

| Klaim lemah (hindari) | Mengapa lemah | Klaim yang lebih tepat (gunakan) |
|---|---|---|
| "Aplikasi AI pertama untuk bahasa Jawa." | Google Translate, LLM umum, Komodo-7B, NusaMT, dan Norjemah Pihtar sudah ada. | "Korpus frasa klinis Jawa–Indonesia tervalidasi untuk anamnesis dan edukasi penyakit tidak menular pada lansia." |
| "Penerjemah pertama." | Penerjemah umum dan proyek bahasa daerah sudah banyak. | "Penerjemah yang dioptimalkan untuk register, ambiguitas makna keluhan, dan keselamatan klinis, dengan mode usulan + konfirmasi petugas." |
| "Kamus pertama istilah medis Jawa." | KKJ (2012) sudah ada. | "Kamus digital offline yang dikurasi bersama kader, dilengkapi audio, label ngoko/krama, dan terhubung ke modul pelatihan." |
| "Meningkatkan derajat kesehatan masyarakat." | Terlalu jauh untuk program 5 bulan. | "Meningkatkan pemahaman pasien (teach-back) dan self-efficacy komunikasi kader/petugas." |
| "Mengatasi hambatan bahasa di puskesmas." | Klaim terlalu luas dan tidak terukur. | "Mengurangi hambatan komunikasi pada layanan posyandu lansia untuk topik hipertensi, diabetes, dan keluhan umum." |

**Novelty statement yang disarankan (bisa diadaptasi ke proposal):**

> Sejauh penelusuran kami, belum ada program pemberdayaan kader posyandu lansia di Indonesia yang mengintegrasikan (1) korpus frasa klinis Jawa–Indonesia tervalidasi dengan label register, (2) mekanisme keselamatan penerjemahan untuk keluhan ambigu dan instruksi berisiko, (3) media offline yang ramah lansia (teks + audio + piktogram), dan (4) evaluasi dampak pemahaman pasien serta kapasitas kader. WARAS mengisi celah tersebut, bukan sebagai aplikasi penerjemah umum, melainkan sebagai program komunikasi kesehatan inklusif.

### 3.5 Research gap untuk WARAS

| Gap | Bukti yang ada | Yang belum ada | Peluang WARAS |
|---|---|---|---|
| **1. Korpus klinis Jawa–Indonesia** | NusaX/NusaWrites, Komodo-7B, NusaMT-7B, SEA-LION adalah domain umum; KKJ statis dan terbatas. | Korpus frasa anamnesis, instruksi obat, edukasi hipertensi/diabetes, red flags, dengan padanan Jawa dan label register. | Bangun korpus 100–200 frasa tervalidasi bersama kader, penutur asli, dan klinisi; jadikan Buku Pedoman Mitra + Kamus Waras. |
| **2. Register dan dialek** | Prayoga et al. (2026) menunjukkan MT/Jawa masih salah register; penelitian umum tidak menangani register klinis. | Evaluasi register (ngoko/krama/krama inggil) dan dialek Mataraman/Blitar dalam komunikasi kesehatan. | Libatkan penutur asli/tokoh masyarakat; label register; uji kesopanan; hindari salah tutur. |
| **3. Ambiguitas keluhan** | `mumet`, `kemeng`, `mriyang` punya banyak makna; literatur etnomedis menunjukkan konsep sakit lokal. | Alat bantu yang menampilkan beberapa kemungkinan makna dan pertanyaan klarifikasi, bukan terjemahan satu kata. | Desain "multi-candidate mapping + pertanyaan klarifikasi"; ini pembeda dari kamus/translator biasa. |
| **4. ASR lansia dan campur kode** | Whisper fine-tuned WER ~15% pada data tertentu; percakapan campur Indonesia–Jawa WER ~21% bahkan pada model juara; zero-shot jauh lebih buruk. | ASR khusus lansia, suara posyandu, logat Blitar, kalimat pendek keluhan. | Hindari dulu; mulai dari teks + audio playback; jika memakai suara, batasi ke frasa terpilih dan minta konfirmasi. |
| **5. Keselamatan klinis** | Studi terjemahan medis AI menunjukkan kesalahan berdampak klinis; belum ada taksonomi risiko untuk bahasa Jawa. | Safety layer, daftar frasa yang tidak boleh otomatis, protokol eskalasi, audit kesalahan. | Buat "daftar frasa merah" (dosis, red flags, instruksi kritis) yang hanya bisa ditampilkan setelah validasi; sediakan tombol eskalasi ke petugas. |
| **6. Implementasi dan keberlanjutan** | Bukti Indonesia masih kualitatif/media cetak; evaluasi program kader terbatas. | Model pemberdayaan kader yang partisipatif, offline-first, dengan SOP dan evaluasi. | Kader champion, modul, rapor komunikasi, SOP, serah terima, monitoring 3 bulan. |
| **7. Keadilan digital lansia** | Survei kebutuhan bahasa (Al Kautsar et al., 2025) menunjukkan prioritas dan kekhawatiran privasi; lansia berisiko rendah literasi digital. | Bukti usability untuk lansia dengan literasi rendah dan akses internet terbatas. | UI audio + piktogram + teks besar; uji ke lansia; siapkan mode tanpa internet. |

### 3.6 Penilaian kritis draft WARAS

**Kekuatan:**

- Masalah sangat konkret dan lokal: contoh istilah `mriyang`, `kemeng`, `mumet`; penyakit hipertensi/diabetes; mitra posyandu lansia di Blitar.
- Struktur program jelas: baseline → persiapan → penyusunan → pelaksanaan → evaluasi.
- Tiga media saling melengkapi: translator, kamus offline, modul/rapor.
- Ada batas keselamatan ("tanpa memberikan diagnosis") dan rencana validasi oleh puskesmas serta ahli bahasa Jawa.
- Ada rencana keberlanjutan: buku pedoman, kader pendamping sebaya, replikasi.
- Luaran wajib PKM-PM disebut.

**Kelemahan dan risiko:**

1. **Judul belum patuh dan belum mencerminkan PKM-PM.**
   - "AI" adalah akronim/singkatan yang tidak baku (panduan melarang; gunakan "kecerdasan buatan" atau "asisten digital").
   - Tidak ada kata "pemberdayaan/penguatan/pendampingan", "kader", atau hasil yang ingin dicapai.
   - "WARAS" berisiko dibaca sebagai akronim; simpan sebagai nama program di badan proposal, bukan judul.
   - "Blitar" di akhir kurang konteks; lebih jelas "Kabupaten Blitar".

2. **Janji input suara bebas terlalu berisiko.**
   - Draft menyatakan "melalui teks atau suara". Ini berarti dua jalur: teks dan ASR.
   - Bukti: WER percakapan campur Indonesia–Jawa masih ~21% pada model juara (2026), dan zero-shot Whisper pada Jawa jauh lebih buruk. Lansia dengan suara pelan, logat, dan kalimat terpotong akan lebih sulit.
   - Rekomendasi: jalur utama **teks** (diketik kader/petugas) + **audio playback** untuk pasien. Jika ingin tetap "suara", batasi ke **daftar frasa terpilih** (mis. "nyeri kepala", "mual", "obat habis") dengan tombol konfirmasi; jangan menjanjikan terjemahan suara bebas.

3. **Tidak menjelaskan arsitektur offline/online.**
   - Draft hanya menyebut Kamus Waras dapat dipakai tanpa internet; Waras Translator tidak jelas.
   - Model LLM ukuran besar tidak realistis di ponsel murah/offline penuh. Rekomendasi: **offline-first**: pencarian frasa/kamus + retrieval lokal; LLM hanya sebagai penyusun kalimat saat online; di posyandu tanpa internet, mode offline tetap berfungsi untuk frasa umum.
   - Sebutkan model apa, berapa ukuran, berjalan di perangkat apa, bagaimana fallback.

4. **Register dan kesopanan belum dibahas.**
   - Dalam bahasa Jawa, ngoko/krama/krama inggil menentukan rasa hormat. Pasien lansia bisa tersinggung atau tidak percaya jika disapa dengan register yang salah, meskipun makna literal benar.
   - Tambahkan label register, sapaan, dan uji kesopanan bersama penutur asli/tokoh masyarakat. Ini pembeda kuat dari translator umum.

5. **Ambiguitas makna keluhan belum ditangani.**
   - `mumet` bisa berarti pusing, vertigo, sakit kepala, atau merasa tidak nyaman; `kemeng` bisa pegal/linu/myalgia; `mriyang` meriang/demam. Memetakan satu kata ke satu istilah medis berpotensi menyesatkan.
   - Rekomendasi: tampilkan **2–4 kemungkinan makna + pertanyaan klarifikasi** (mis. "Apakah keluhan disertai demam?", "Apakah pusing berputar?"). Jangan pernah menghasilkan diagnosis.

6. **Partisipasi masyarakat masih dangkal.**
   - Kader dilibatkan menyusun kamus, tetapi belum ada co-design, FGD, uji coba oleh pasien, atau kepemilikan.
   - Tambahkan: lokakarya co-design, FGD awal, uji coba 20 frasa ke pasien/kader, pemilihan kader champion, musyawarah serah terima.

7. **Etika dan perlindungan data belum dibahas.**
   - Rekaman suara pasien adalah data pribadi (bisa data kesehatan) → UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi; Permenkes No. 24 Tahun 2022 tentang Rekam Medis.
   - Wajib: informed consent, de-identifikasi, penyimpanan lokal/terenkripsi, akses terbatas, retensi, larangan memakai data pasien untuk training tanpa izin, dan persetujuan etik.
   - Jangan merekam percakapan pasien secara default; jika perlu, rekam hanya dengan consent dan hapus setelah transkripsi.

8. **Evaluasi belum mengukur pemahaman pasien.**
   - Draft menyebut pretest/posttest, rapor, kuesioner kepuasan. Belum ada teach-back, belum ada pembanding, belum ada indikator perilaku kader.
   - Tambahkan: pemahaman pasien (teach-back), self-efficacy kader, kualitas rujukan, jumlah klarifikasi yang berhasil, usability lansia, penggunaan media, keberlanjutan.
   - Jika memungkinkan: bandingkan dengan posyandu kontrol atau desain interrupted time series; minimal pre-post dengan triangulasi.

9. **Ruang lingkup terlalu banyak untuk 5 bulan.**
   - Tiga media + modul + rapor + pelatihan + pendampingan + replikasi + buku pedoman. Prioritaskan MVP:
     1. Kamus 100–150 frasa/istilah prioritas (hipertensi, diabetes, keluhan umum, red flags).
     2. Translator teks berbasis retrieval + frasa tervalidasi.
     3. Modul pelatihan kader 2–3 sesi + rapor sederhana.
     4. Audio playback dan piktogram.
     5. Tunda ASR bebas dan fitur lain.

10. **Mitra dan keberlanjutan perlu dikunci.**
    - Posyandu lansia adalah mitra yang baik, tetapi surat kesediaan, peran puskesmas, penanggung jawab, dan pemilik aplikasi harus jelas.
    - Siapa yang memperbarui kamus setelah mahasiswa selesai? Siapa yang melatih kader baru? Bagaimana kuota internet/biaya operasional? Tuliskan.
    - "WARAS" sebagai nama program kemungkinan umum (banyak posyandu "Waras"); tidak masalah sebagai nama program, tetapi jangan bergantung pada nama untuk kebaruan.

11. **Data lokal masih placeholder.**
    - `[Nama Mitra]`, `[jumlah]`, `[tanggal]`, `[data pendukung]` harus diisi dengan data nyata: jumlah lansia, kader, prevalensi hipertensi/diabetes di wilayah kerja, penggunaan bahasa Jawa, hasil wawancara.
    - Lakukan kunjungan awal dan dokumentasikan.

**Pertanyaan juri yang harus diantisipasi:**

1. Apa bedanya dengan Google Translate atau penerjemah AI lain?
2. Kenapa harus AI? Apa yang tidak bisa dilakukan kamus/kartu frasa?
3. Bagaimana Anda menjaga agar terjemahan tidak menyesatkan (mis. dosis obat)?
4. Apakah aplikasinya bisa dipakai tanpa internet? Di perangkat apa?
5. Bagaimana Anda mengukur dampak pada pasien, bukan hanya pada kader?
6. Apa peran masyarakat dalam merancang dan menjalankan program?
7. Bagaimana keberlanjutan setelah 5 bulan? Siapa yang merawat kamus/aplikasi?
8. Bagaimana perlindungan data suara dan data pasien?
9. Mengapa Blitar? Mengapa posyandu lansia? Apa data baseline-nya?
10. Apakah program ini bukan sekadar sosialisasi aplikasi?

### 3.7 Rekomendasi perbaikan

#### A. Logika program

Gunakan kerangka sederhana yang bisa ditulis di proposal:

| Input | Aktivitas | Output | Outcome | Impact |
|---|---|---|---|---|
| Kader, petugas, pasien lansia, dosen, penutur asli, klinisi, puskesmas | Diagnosis, co-design, penyusunan kamus, pelatihan, simulasi, pendampingan, FGD | Kamus, translator teks, modul, rapor, SOP, buku pedoman | Kader lebih percaya diri; pasien lebih paham (teach-back); komunikasi lebih jelas | Komunikasi kesehatan inklusif yang berkelanjutan di posyandu/puskesmas |

#### B. Desain program yang disarankan

1. **Diagnosis partisipatif (Bulan 1):** wawancara kader/petugas/pasien; observasi 2–3 sesi posyandu; pemetaan istilah; baseline pengetahuan dan teach-back; identifikasi aset (kader, tokoh, bahasa).
2. **Co-design (Bulan 1–2):** lokakarya dengan kader, petugas, penutur asli, dan pasien; menyusun daftar prioritas frasa/istilah; menentukan alur rujukan dan tombol eskalasi.
3. **Produksi media (Bulan 2):** kamus offline (100–150 entri prioritas), terjemahan teks, audio, piktogram, modul pelatihan 2–3 sesi, rapor. Validasi: 2–3 penutur asli, 1–2 klinisi, back-translation; catat kesepakatan.
4. **Pelatihan dan simulasi (Bulan 3):** pelatihan kader (komunikasi terapeutik, teach-back, penggunaan media, etika); role-play; uji coba 20 frasa dengan pasien lansia; perbaikan.
5. **Pendampingan (Bulan 3–4):** kader memakai media di posyandu; observasi; coaching; catat penggunaan dan kendala.
6. **Refleksi dan evaluasi (Bulan 4–5):** FGD, posttest, teach-back pasien, kepuasan, usability; analisis; serah terima; rencana monitoring 3 bulan.

#### C. Indikator evaluasi yang disarankan

| Level | Indikator | Cara ukur |
|---|---|---|
| Kader/petugas | Pengetahuan istilah dan red flags; self-efficacy komunikasi; keterampilan teach-back | Pre-post test; skala Likert; observasi/role-play |
| Pasien | Pemahaman instruksi (teach-back); kepuasan komunikasi; kepercayaan | Wawancara terstruktur; skor teach-back; survei singkat |
| Program | Jumlah kader terlatih; jumlah sesi; penggunaan media; frasa yang dipakai; kendala | Logbook; data penggunaan; FGD |
| Media | Usability lansia; waktu menemukan frasa; tingkat kesalahan | Uji tugas; SUS/UMUX; wawancara |
| Keberlanjutan | Kader champion; SOP disetujui; jadwal monitoring; ketersediaan media | Dokumen; wawancara; komitmen mitra |

#### D. Etika dan data

- Informed consent untuk wawancara, rekaman, dan uji coba.
- Rekaman suara: hanya jika perlu; transkripsi; hapus file mentah; simpan terenkripsi; akses terbatas.
- Tidak memakai data pasien untuk training model tanpa izin eksplisit.
- Persetujuan etik dari universitas dan puskesmas.
- Tampilkan disclaimer "bukan diagnosis" dan tombol eskalasi.
- Patuhi UU PDP dan Permenkes 24/2022; WHO (2021, 2023) untuk etika AI kesehatan.

#### E. Peran tim

Jika tim tetap 5 orang (mayoritas teknik + DKV):

- Setiap anggota harus punya peran lapangan (wawancara, dokumentasi, pelatihan, observasi), bukan hanya kerja laboratorium.
- Karena tidak ada mahasiswa kedokteran/keperawatan/linguistik, kunci peran **dokter/perawat puskesmas** sebagai validator klinis dan **penutur asli/tokoh masyarakat** sebagai validator bahasa. Dosen pendamping sebaiknya dari kesehatan masyarakat/keperawatan; jika tidak, tambahkan co-advisor informal.
- Tentukan ketua yang bisa mengoordinasikan jadwal lapangan, bukan otomatis yang paling teknis.

#### F. Anggaran (porsi indikatif)

| Komponen | Porsi | Catatan |
|---|---:|---|
| Pelatihan dan pendampingan | 30% | Konsumsi, materi, transport, fasilitator |
| Media dan Buku Pedoman Mitra | 20% | Cetak, desain, audio, aplikasi sederhana |
| Validasi bahasa dan klinis | 15% | Honor penutur asli/klinisi, back-translation |
| Dokumentasi dan diseminasi | 15% | Kamera, editing, poster, media sosial |
| Evaluasi dan FGD | 10% | Kuesioner, konsumsi, transport |
| Operasional | 10% | ATK, komunikasi, tak terduga |

Sesuaikan dengan pagu dan panduan 2027.

### 3.8 Saran judul untuk WARAS

Semua judul di bawah **≤20 kata**, tanpa akronim/brand, memakai bahasa Indonesia, dan menonjolkan kegiatan/hasil.

| No | Judul | Jumlah kata | Kelebihan | Catatan |
|---|---|---:|---|---|
| 1 | Pemberdayaan Kader Posyandu Lansia dalam Komunikasi Kesehatan Berbasis Penerjemah Bahasa Jawa di Kabupaten Blitar | 14 | Singkat, jelas, ada pemberdayaan, sasaran, media, lokasi. | Tidak menyebut media digital/kamus; bisa ditambahkan di subjudul. |
| 2 | **Pemberdayaan Kader Posyandu Lansia melalui Media Dwibahasa dan Penerjemah Digital untuk Komunikasi Kesehatan Bahasa Jawa di Kabupaten Blitar** | 18 | Lengkap: pemberdayaan, kader, media, penerjemah digital, komunikasi kesehatan, bahasa Jawa, lokasi. | **Rekomendasi utama.** Tidak memakai akronim. |
| 3 | Penguatan Komunikasi Kesehatan Lintas Bahasa melalui Pelatihan Kader dan Media Penerjemah Bahasa Jawa di Posyandu Lansia Kabupaten Blitar | 18 | Menonjolkan pelatihan dan media; kata "lintas bahasa" kuat. | Sedikit lebih panjang; "penguatan" baik untuk PM. |
| 4 | Pendampingan Kader Posyandu Lansia untuk Meningkatkan Pemahaman Istilah Kesehatan Pasien Berbahasa Jawa di Kabupaten Blitar | 15 | Fokus hasil (pemahaman) dan sasaran. | Tidak menyebut media digital; cocok jika ingin menonjolkan dampak. |
| 5 | Pemberdayaan Kader Kesehatan dalam Komunikasi Lintas Bahasa Berbasis Kamus dan Asisten Penerjemah Digital Bahasa Jawa di Kabupaten Blitar | 18 | Menyebut kamus dan asisten digital; cocok jika media ingin ditonjolkan. | "Asisten penerjemah digital" lebih aman daripada "AI". |
| 6 | Penguatan Kapasitas Kader Posyandu Lansia dalam Komunikasi Kesehatan Bahasa Jawa Berbasis Kamus dan Penerjemah Digital di Kabupaten Blitar | 18 | Fokus kapasitas kader; menyebut media. | Alternatif jika anonim "Blitar" ingin dihindari. |

**Catatan kepatuhan:**

- Judul draf "WARAS: PENERAPAN AI PENERJEMAH BAHASA JAWA UNTUK MEMPERLANCAR KOMUNIKASI PASIEN DAN TENAGA KESEHATAN BLITAR" = 14 kata, tetapi mengandung **"AI"** (akronim tidak baku; panduan melarang akronim/singkatan tidak baku — Simbelmawa, 2026a) dan **"WARAS"** (berpotensi dianggap akronim). Selain itu, judul tidak menyebut pemberdayaan/kader.
- Jangan memakai "LLM-RAG" di judul; jika perlu, tulis "kecerdasan buatan" atau "penerjemah digital".
- Nama "WARAS" tetap bisa dipakai di dalam proposal sebagai nama program (mis. "Program WARAS"), selama tidak dijadikan akronim di judul.

---

## 4. Ide 2: HEPA-BREATH — Hidung Elektronik untuk Triase Penyakit Hati Kronis (PKM-KC)

### 4.1 Ringkasan ide dari PDF

**Judul draf:** "HEPA-BREATH: Hidung Elektronik dengan Sampling Napas Alveolar dan Kompensasi Kelembapan Berbasis Kecerdasan Buatan untuk Triase Penyakit Hati Kronis"

**Skema:** PKM-KC.

**Latar belakang yang diangkat:**

- Penyakit hati kronis akibat hepatitis B/C, perlemakan hati, dan alkohol sering tanpa gejala sampai muncul komplikasi.
- Skrining yang ada bermasalah: HBsAg cepat hanya menangkap satu penyebab dan memakai darah; panel darah/elastografi butuh laboratorium atau alat mahal; biopsi invasif; penilaian bau napas oleh dokter subjektif dan muncul terlambat.
- GC-MS terbukti di literatur, tetapi berkelas laboratorium dan tidak portabel.
- Belum ada penyaring non-invasif yang dapat dibawa kader ke masyarakat.

**Solusi yang ditawarkan:**

1. **Modul sampling terstandar:** membuang udara ruang rugi, mengurangi kelembapan, membilas dengan udara bersih agar sampel tahan pengaruh udara ruangan.
2. **Larik sensor MOx kelas ppb:** BME688, SGP41, dan TGS2602 untuk mendeteksi limonene, dimetil sulfida, keton, dan amonia.
3. **Model pembelajaran mesin pada mikrokontroler ESP32:** menghasilkan kategori risiko gangguan fungsi hati + saran rujukan ke CKG/laboratorium, bukan diagnosis.
4. Klaim: mendeteksi gangguan hati apa pun penyebabnya, melengkapi HBsAg, tanpa jarum dan reagen, biaya sekitar **Rp8.000 per tes**.
5. Pengguna sasaran: kader Posbindu PTM, tenaga kesehatan lapangan, puskesmas, klinik pratama.

**Rencana pengembangan (4 tahap):**

1. **Perancangan:** memilih BME688, SGP41, TGS2602; merancang modul sampling; merakit prototipe dalam casing cetak 3D; biaya komponen sekitar **Rp4,5 juta**.
2. **Karakterisasi:** uji gas standar; target batas deteksi amonia **≤1 ppm**; koefisien variasi <10%; mengukur penurunan pengaruh kelembapan 40–95% setelah kompensasi dan koreksi drift.
3. **Pilot klinis:** mengumpulkan data napas pasien bersama mitra rumah sakit setelah ethical clearance; melatih model dengan validasi silang per subjek; target sensitivitas ≥80%, spesifisitas ≥75%, AUC ≥0,80.
4. **Evaluasi:** uji baterai minimal 30 tes; satu tes <3 menit; validasi oleh tiga dokter di luar dosen pembimbing.
5. **Pengembangan lanjutan:** pemantauan berkala pasien sirosis.
6. **Luaran:** laporan kemajuan, laporan akhir, prototipe alat, akun media sosial.

### 4.2 Kesesuaian dengan PKM-KC

| Elemen PKM-KC | Isi draft HEPA-BREATH | Status | Catatan |
|---|---|---|---|
| Luaran utama prototipe | Alat hidung elektronik portabel | Sesuai | Harus benar-benar berfungsi dan siap diuji, bukan hanya desain 3D. |
| Kebaruan karya | Sampling alveolar + kompensasi kelembapan + ML | Sedang | Komponen sudah ada secara terpisah; kebaruan pada integrasi dan validasi. |
| Tim pelaksana | Mayoritas teknik/elektro; bisa merakit dan memprogram | Kuat untuk prototipe | Perlu mitra klinis untuk etik dan validasi; perlu ahli sensor/kimia analitik. |
| Mitra | Rumah sakit untuk pilot klinis | Belum dikunci | Perlu surat kesediaan, akses pasien, dan lab; ethical clearance. |
| Timeline 5 bulan | Rancang + karakterisasi + pilot klinis + evaluasi | **Sangat padat** | Etik, rekrutmen, dan validasi biasanya memerlukan waktu lebih dari 5 bulan. |
| Etika | Disebut ethical clearance | Baru sebatas rencana | Perlu protokol, consent, perlindungan data, rujukan temuan, dan persetujuan etik. |
| Klaim manfaat | "Mendeteksi gangguan hati apa pun penyebabnya" | Terlalu kuat | Perlu dibatasi sesuai data; jangan menjanjikan di luar bukti. |
| Judul | "HEPA-BREATH: ... BERBASIS KECERDASAN BUATAN ..." | Belum patuh | "HEPA-BREATH" adalah brand/akronim; "sampling" istilah Inggris; judul 18 kata tetapi melanggar aturan akronim. |

**Verdict:** **3/5 untuk draft saat ini.** PKM-KC adalah skema yang tepat untuk prototipe ini, tetapi proposal belum siap secara ilmiah. Dengan revisi fokus (sampling + validasi analitik + pilot eksploratif), ide ini bisa menjadi proyek KC yang kuat (4/5). Tanpa revisi, risiko gagal tinggi karena juri akan menemukan ketidaksesuaian target deteksi dan klaim.

### 4.3 Penelitian terdahulu yang serupa

#### A. E-nose untuk penyakit hati

| Studi | Populasi | Sensor/metode | Temuan utama | Keterbatasan |
|---|---|---|---|---|
| De Vincentis et al. (2016) | 65 sirosis (LC), 39 penyakit hati kronis non-sirosis (NC-CLD), 56 sehat | BIONOTE e-nose (sensor piezoelektrik/quartz microbalance); PLS-DA | Sensitivitas 86,2% dan spesifisitas 98,2% untuk CLD vs sehat; 87,5%/69,2% untuk LC vs NC-CLD; AUC 0,84 (CLD), 0,76 (LC), 0,70 (decompensated LC). | Satu pusat; proof-of-concept; tanpa uji set independen; komorbiditas dan etiologi bervariasi. |
| De Vincentis et al. (2017) | 89 pasien sirosis, follow-up median 23 bulan | BIONOTE + Pneumopipe | Empat klaster breath-print berhubungan dengan mortalitas (HR 2,9) dan rawat inap (HR 2,6), independen dari Child-Pugh/MELD. | Studi prognostik, bukan uji skrining; sampel kecil; satu pusat. |
| Germanese et al. (2019) | 64 subjek: 16 sehat, 20 NC-CLD, 22 sirosis, 6 sirosis dengan HE | Wize Sniffer (6 sensor MOS Figaro; TGS2444 & TGS2602 untuk amonia); sampling ekspirasi campuran | AUC 0,867 untuk sehat vs penyakit hati; AUC 0,642 untuk NC-CLD vs sirosis; AUC 0,864 untuk sirosis dengan vs tanpa HE. | Sampel kecil; batas antar-kelompok lemah; tanpa validasi eksternal; amonia napas bervariasi. |
| Zaim et al. (2021) | 54 subjek: 22 sirosis, 32 sehat | Hybrid e-nose (5 sensor gas komersial + 6 sensor WO3) + voltammetric e-tongue; napas + urin | Diskriminasi sirosis vs sehat modest; fusi data e-nose + e-tongue meningkatkan performa. | Proof-of-concept; sampel kecil; bukan skrining layanan primer. |
| Voss et al. (2022) | 30 subjek: 10 sehat, 10 sirosis kompensata, 10 sirosis dekompensata | LiverTracer: 3 modul, 9 lapisan MOx; ekstraksi fitur nonlinear; LDA | Sehat vs sirosis: 100% sensitivitas, spesifisitas, akurasi; kompensata vs dekompensata: sensitivitas 90%, spesifisitas 100%, akurasi 95%. | Sampel sangat kecil; satu pengukuran per pasien; satu pusat; tanpa validasi eksternal; sensor drift. |
| War et al. (2025) | 55 subjek: 27 sirosis, 28 sehat; 165 sampel napas | 5 sensor MQ (MOx); PCA, DFA, SVM | PCA menjelaskan 92,5% varians; SVM mencapai akurasi 100% pada data uji (33 sampel dari 11 subjek). | Sampel kecil; perbedaan usia/perokok; tanpa validasi eksternal; risiko overfitting. |
| Sinha et al. (2025) | 90 subjek: 30 sirosis MASLD (Child-Pugh A), 30 MASLD non-sirosis, 30 sehat | eNose; PCA + clustering + follow-up 5 tahun | eNose membedakan MASLD vs sehat dengan sensitivitas 100% (cross-validation 96%); klaster breath-print berhubungan dengan prognosis. | Satu pusat; perlu validasi independen; belum untuk layanan primer. |
| Ozturk et al. (2026) | Review | Breath test isotop (13C) dan VOC | Breath test menjanjikan untuk menilai fibrosis/fungsi hati; LIBRA (multi-substrat) masih perlu validasi besar. | Review; belum ada standar ambang klinis rutin. |

**Kesimpulan:** e-nose untuk penyakit hati **bukan ide baru**. Sudah ada bukti proof-of-concept sejak 2016, termasuk untuk sirosis, derajat keparahan, dan MASLD. Yang belum banyak: **(a) validasi prospektif di layanan primer/Indonesia, (b) deteksi dini fibrosis/penyakit hati kronis sebelum sirosis, (c) standardisasi sampling alveolar untuk sensor MOx murah, (d) validasi eksternal dan analisis utilitas keputusan.** Di sinilah HEPA-BREATH bisa mengambil posisi, asalkan tidak mengklaim "pertama".

#### B. Amonia napas: bukti yang bertentangan

| Studi | Populasi | Metode | Temuan | Implikasi |
|---|---|---|---|---|
| Shimamoto et al. (2000) | Pasien sirosis vs kontrol | Pengukuran amonia napas | Sirosis 0,745 ppm vs kontrol 0,278 ppm; lebih tinggi pada hiperamonemia; menurun setelah terapi. | Perbedaan besar dilaporkan, tetapi metode dan populasi berbeda-beda. |
| Adrover et al. (2012) | 106 subjek: 51 sehat, 55 sirosis | Sensor elektrokimia | Sehat 151,4 ppb; sirosis 169,9 ppb; cutoff 165 ppb; AUC 0,86; cutoff 175 ppb untuk HE (AUC 0,83). | Perbedaan absolut kecil (~18 ppb); butuh sensor sangat sensitif dan presisi. |
| Spacek et al. (2015) | 10 sehat, 10 sirosis | QEPAS (quartz-enhanced photoacoustic spectrometry) | Median amonia napas 379 vs 350 pmol/mL CO2 (tidak berbeda bermakna); CV 17%; tidak berkorelasi dengan amonia darah. | Amonia napas saja tidak dapat diandalkan sebagai penanda tunggal; standardisasi kritis. |
| Brannelly et al. (2016) | Review | Berbagai metode | Pengukuran amonia napas menantang secara analitik; rentang dan metode belum standar. | Perlu protokol sampling dan validasi analitik. |

**Kesimpulan:** target "batas deteksi amonia ≤1 ppm" dalam draft **jauh di atas** kadar yang relevan (150–200 ppb pada studi Adrover; bahkan Spacek menemukan perbedaan yang tidak bermakna). Sensor dengan LOD 1 ppm tidak akan mampu membedakan sehat vs sirosis berdasarkan amonia. Jika amonia tetap dipakai, target LOD harus **≤50–100 ppb** (lebih baik ≤20–50 ppb), atau amonia tidak dijadikan penanda utama.

#### C. VOC lain dan sensor baru

- **Dimetil sulfida (DMS):** kadar >30 ppb dilaporkan berhubungan dengan kondisi hati seperti sirosis dan hipermetioninemia. Zhang et al. (2026, *ACS Nano*) mengembangkan sensor Pd–WO3 dengan lapisan filter CuO/Al2O3 yang mendeteksi DMS 10 ppb pada kelembapan 90%, dengan rasio respons DMS/H2S meningkat dari 3,3 menjadi 50,4 (Chinese Academy of Sciences, 2026). Ini menunjukkan standar baru untuk sensor penanda hati: **selektif, tahan kelembapan, dan sensitif pada ppb**.
- **Limonene, aseton, 2-butanon, keton, dan VOC lain:** sering dilaporkan berubah pada penyakit hati (Ozturk et al., 2026; Zheng et al., 2024). Namun, Zheng et al. (2024) menekankan bahwa VOC belum menjadi biomarker tervalidasi secara klinis untuk penyakit non-kanker; standardisasi sampling dan studi prospektif masih kurang.
- **Implikasi:** daftar penanda di draft (limonene, DMS, keton, amonia) masuk akal secara biologis, tetapi **tidak semua bisa dideteksi oleh BME688/SGP41/TGS2602 pada kadar tersebut**. Sensor array harus diuji dulu terhadap gas standar dan dibandingkan dengan metode referensi (GC-MS/PTR-MS) bila memungkinkan.

#### D. Karakteristik sensor yang dipakai

| Sensor | Prinsip & kegunaan | Klaim/rentang dari datasheet | Catatan kritis |
|---|---|---|---|
| **BME688** (Bosch) | MOx SnO2 + suhu/kelembapan/tekanan; untuk deteksi VOC, VSC, CO, H2 | Dapat mendeteksi VOC/VSC/CO/H2 dalam rentang ppb (datasheet); studi karakterisasi menguji NO2, CO, SO2, isobutylene pada ppm–sub-ppm | Sensitivitas sangat dipengaruhi kelembapan; resistansi baseline berbeda antarperangkat; perlu kalibrasi individual; bukan sensor amonia selektif. |
| **SGP41** (Sensirion) | MOx untuk VOC dan NOx; dirancang untuk pemurni udara/DCV | VOC Index 0–500, NOx Index; rentang pengukuran 0–1000 ppm; waktu respons <10 detik | Keluaran berupa **indeks relatif**, bukan konsentrasi absolut; tidak selektif; bukan untuk diagnosis. |
| **TGS2602** (Figaro) | MOx untuk gas berbau; sensitif terhadap amonia, H2S, VOCs | Sensitif terhadap gas berbau pada konsentrasi rendah; rentang deteksi tipikal 1–30 ppm etanol | Sangat cross-sensitive; sensitivitas terhadap amonia ada, tetapi tidak spesifik; perlu pemanasan dan kalibrasi. |

**Implikasi:** ketiga sensor dapat membentuk "sidik jari" pola gas, tetapi klaim "larik MOx kelas ppb" perlu diperjelas: **tidak semua sensor/analit mencapai ppb**, dan yang lebih penting, **selektivitas** tidak dijamin. Untuk amonia pada 150–200 ppb, TGS2602/TGS2602-like sensor perlu diuji apakah responnya cukup dan tidak tenggelam oleh etanol, aseton, kelembapan, dan H2S.

#### E. Metodologi sampling dan validasi

| Sumber | Pesan kunci | Relevansi untuk HEPA-BREATH |
|---|---|---|
| Horváth et al. (2017), ERS technical standard | Standarkan sampling napas; bedakan mixed expiratory vs alveolar; gunakan CO2 trigger/penghentian dead space; catat flow, volume, suhu, kelembapan. | Draft menyebut "membuang udara ruang rugi", tetapi belum menjelaskan bagaimana; harus ada CO2/flow sensor atau protokol volume yang jelas. |
| Bikov et al. (2014) | Flow ekspirasi, breath hold, dan dead space secara signifikan mengubah breath-print dan kemampuan e-nose mendeteksi kanker. | Sampling alveolar bukan detail kecil; ini variabel yang bisa menentukan hasil. |
| Bikov et al. (2015) | Banyak studi e-nose memiliki masalah metodologis: sampel kecil, kurang validasi, standardisasi buruk. | HEPA-BREATH harus menunjukkan desain yang lebih baik dari studi sebelumnya. |
| Yang et al. (2021) | Meta-analisis 44 studi, 5.728 pasien: sensitivitas pooled 90,0%, spesifisitas 88,4%, AUC 0,93; heterogenitas tinggi; perlu test set dan pelaporan standar. | Angka publikasi tinggi tidak otomatis berlaku di setting baru; laporkan CI, validasi, dan keterbatasan. |
| van Riswijk et al. (2025) | Kebutuhan sampel sangat bergantung pada prevalensi dan jumlah perangkat; ~400 titik data/perangkat pada prevalensi 50%, ~2.100 pada 5%; beberapa perangkat membutuhkan data lebih banyak. | Pilot kecil di RS bisa jadi proof-of-concept, tetapi tidak cukup untuk klaim skrining layanan primer. |
| Saktiawati et al. (2019) | e-Nose TB di Yogyakarta: sensitivitas 85% dan 78%, spesifisitas 55% dan 42% pada fase kalibrasi dan validasi; performa turun. | Contoh nyata dari Indonesia: performa e-nose bisa jauh lebih rendah saat diuji pada populasi tersangka yang sebenarnya. |

**Kesimpulan:** HEPA-BREATH harus diperlakukan sebagai **penelitian diagnostik eksploratif** dengan protokol ketat, bukan sekadar "bikin alat lalu klasifikasi". Kualitas sampling dan validasi akan lebih menentukan daripada pilihan algoritma.

#### F. Preseden PKM/PIMNAS

- **Glyra** (UGM): alat deteksi diabetes melalui aseton napas (PKM-KC).
- **HypoSense** (ITS): gelang sensor VOC + detak jantung untuk deteksi hipoglikemia; PKM-KC 2026; medali perunggu presentasi PIMNAS 39.
- **HEBAT** (USK): inovasi deteksi penyakit paru berbasis sensor; PKM-KC 2025.
- **ECGRhythmia** (UNDIP): wearable ECG + edge AI; perak poster & presentasi PIMNAS 39.
- **NyxAId** (UNAIR): smart glasses AI untuk tunanetra; finalis PIMNAS 39.
- **Norjemah Pihtar** (Untan): penerjemah suara offline; PKM-KC 2026.

**Implikasi:** "sensor napas + AI + penyakit" adalah tema yang sudah ramai di PKM-KC. HEPA-BREATH harus menjawab: **apa yang belum diselesaikan oleh Glyra/HypoSense/e-nose liver studies?** Jawaban yang paling defensible: (1) penyakit hati kronis dengan beban besar dan jalur rujukan CKG yang jelas; (2) sampling alveolar + pengkondisian kelembapan yang tervalidasi untuk sensor murah; (3) validasi klinis di Indonesia dengan standar rujukan; (4) analisis utilitas keputusan untuk triase, bukan diagnosis.

### 4.4 Inovasi: apa yang benar-benar baru?

| Bukan hal baru (jangan diklaim) | Bisa menjadi kebaruan (dengan bukti) |
|---|---|
| E-nose untuk penyakit hati (De Vincentis 2016; Germanese 2019; Voss 2022; War 2025; Sinha 2025). | Integrasi **modul sampling alveolar + pengkondisian kelembapan + kontrol kualitas** dalam satu perangkat portabel murah, dengan uji pemulihan analit (bukan hanya "mengurangi kelembapan"). |
| Sensor MOx dan machine learning untuk klasifikasi napas. | Protokol **kalibrasi dan kendali drift** yang diuji lintas perangkat dan lintas hari; model dengan **open-set/uncertainty** ("tidak yakin, rujuk"). |
| Gagasan "triase ke lab" atau "bukan diagnosis". | **Alur rujukan layanan primer Indonesia** (Posbindu/CKG) yang diuji: siapa yang memakai, kapan merujuk, bagaimana menangani false positive/negative. |
| Sensor DMS selektif (Zhang et al., 2026) sudah ada. | **Bukti diagnostik prospektif di populasi Indonesia** dengan spektrum penyakit hati (HBV, HCV, MASLD, alkohol) dan confounding yang terkendali. |
| Alat portabel untuk napas. | **Keterjangkauan dan keterbaikan lokal**: BOM transparan, komponen yang bisa diganti, biaya per tes yang dihitung jujur, tanpa cloud. |

**Novelty statement yang disarankan (jujur dan spesifik):**

> Sejauh penelusuran kami, e-nose untuk penyakit hati sudah dilaporkan dalam studi proof-of-concept, tetapi belum ada perangkat portabel berbiaya rendah yang secara khusus memvalidasi (1) pengambilan sampel napas alveolar dengan pembuangan dead space dan pengkondisian kelembapan yang tidak menghilangkan analit target, (2) kendali kualitas dan kalibrasi lintas perangkat untuk sensor MOx murah, serta (3) utilitas triase dalam populasi pasien Indonesia dengan spektrum penyakit hati yang beragam. HEPA-BREATH mengisi celah integrasi dan validasi tersebut, bukan mengklaim sebagai sensor pertama untuk penyakit hati.

### 4.5 Research gap untuk HEPA-BREATH

| Gap | Bukti yang ada | Yang belum ada | Peluang HEPA-BREATH |
|---|---|---|---|
| **1. Deteksi dini dan spektrum penyakit** | Studi e-nose dominan pada sirosis vs sehat atau derajat sirosis; beberapa studi MASLD (Sinha 2025). | Deteksi fibrosis lanjut/penyakit hati kronis pada populasi berisiko sebelum sirosis; validasi pada HBV/HCV/MASLD/alkohol. | Pilih endpoint yang jelas (mis. fibrosis lanjut/sirosis) dan populasi berisiko; jangan mengklaim deteksi "semua gangguan hati". |
| **2. Standardisasi sampling alveolar** | ERS 2017; Bikov 2014; Germanese 2019 memakai ekspirasi campuran. | Protokol alveolar yang tervalidasi untuk perangkat murah: dead space, flow, breath hold, CO2 trigger, humidity conditioning. | Jadikan modul sampling sebagai inti kebaruan; uji pemulihan VOC dan reproduktibilitas. |
| **3. Performa sensor pada kadar klinis** | Amonia napas 150–200 ppb (Adrover 2012) atau tidak berbeda (Spacek 2015); DMS >30 ppb; sensor DMS baru 10 ppb @90% RH. | Data karakterisasi BME688/SGP41/TGS2602 untuk amonia/DMS pada ppb, dalam matriks napas, dengan interferensi. | Lakukan uji gas standar + uji matriks; laporkan LOD, selektivitas, CV, drift; jika tidak tercapai, ubah target/penanda. |
| **4. Confounding dan variabilitas pra-analitik** | Banyak VOC dipengaruhi diet, merokok, diabetes, penyakit ginjal, obat, higiene mulut, lingkungan. | Protokol puasa/pantangan, kontrol lingkungan, pencatatan confounder, stratifikasi. | Rancang SOP pra-analitik yang ketat; laporkan pengaruhnya. |
| **5. Validasi prospektif di layanan primer/Indonesia** | Sejauh penelusuran kami, belum banyak studi e-nose penyakit hati di Indonesia yang dipublikasikan; studi e-nose TB Indonesia menunjukkan performa turun pada validasi. | Data prospektif pada populasi Posbindu/puskesmas dengan prevalensi rendah; validasi eksternal. | Mulai dari pilot RS (proof-of-concept), lalu rencanakan validasi primer sebagai studi lanjutan; jangan klaim sekarang. |
| **6. Sampel, overfitting, dan pelaporan** | Meta-analisis 2021: heterogenitas tinggi; van Riswijk 2025: kebutuhan sampel bergantung prevalensi dan perangkat; banyak studi tanpa test set. | Studi dengan protokol terdaftar, data latih–uji terpisah, CI, kalibrasi, decision curve, STARD/TRIPOD. | Terapkan nested CV, hold-out, kalibrasi, dan pelaporan standar; ini akan menonjol di antara proposal KC. |
| **7. Utilitas klinis dan implementasi** | Belum ada bukti bahwa kader Posbindu dapat memakai alat ini dengan aman; belum ada analisis PPV/NPV pada prevalensi rendah; belum ada biaya-efektivitas. | Ambang keputusan, alur rujukan, pelatihan kader, analisis net benefit, biaya per kasus terdeteksi. | Sertakan decision curve dan rencana alur rujukan CKG; lakukan uji kegunaan pada kader (setelah prototipe stabil). |
| **8. Kebaruan sensor** | Sensor DMS selektif 2026; e-nose MASLD 2025. | Integrasi sensor baru ke perangkat murah dan validasi klinisnya. | Pertimbangkan menambah sensor DMS selektif atau menjadikannya benchmark; jangan hanya mengandalkan tiga sensor lama. |

### 4.6 Penilaian kritis draft HEPA-BREATH

#### Kekuatan

- Masalah kesehatan yang besar dan relevan: penyakit hati kronis sering terlambat terdeteksi; ada kebutuhan nyata untuk penapisan non-invasif yang terjangkau.
- Alur solusi jelas: sampling → sensor array → model → kategori risiko → rujukan; batas "bukan diagnosis" sudah disebut.
- Kesadaran biaya dan komponen: target Rp8.000/test, BOM ~Rp4,5 juta; ini menunjukkan pemikiran engineering yang baik.
- Memakai beberapa sensor dan target beberapa VOC (bukan hanya satu), sehingga secara konsep selaras dengan "breath-print".
- Ada rencana karakterisasi (gas standar, kelembapan, drift) dan pilot klinis dengan validasi silang per subjek.
- Relevan dengan program CKG dan Posbindu PTM, sehingga jalur implementasi bisa dibayangkan.
- Tim teknik elektro/informatika cocok untuk prototipe.

#### Masalah teknis kritis

1. **Ketidaksesuaian batas deteksi amonia (paling kritis).**
   - Draft menetapkan target **LOD amonia ≤1 ppm = 1.000 ppb**.
   - Studi Adrover et al. (2012): sehat 151,4 ppb, sirosis 169,9 ppb, cutoff 165 ppb; perbedaannya hanya ~18 ppb.
   - Spacek et al. (2015): 379 vs 350 pmol/mL CO2, tidak berbeda bermakna.
   - Shimamoto et al. (2000): 278 vs 745 ppb, tetapi metodologi berbeda.
   - Artinya: sensor dengan LOD 1 ppm **tidak mungkin** mendeteksi perbedaan sehat vs sirosis berdasarkan amonia. Target harus **≤50–100 ppb** (lebih baik ≤20–50 ppb), atau amonia tidak dijadikan penanda utama.

2. **Klaim "MOx kelas ppb" tidak seragam.**
   - BME688: datasheet menyebut ppb untuk VOC/VSC/CO/H2, tetapi studi Panzardi et al. (2025) menguji rentang ppm–sub-ppm untuk NO2, CO, SO2, isobutylene; kelembapan sangat memengaruhi; resistansi baseline berbeda antarperangkat.
   - SGP41: keluarannya **VOC Index/NOx Index relatif**, dirancang untuk pemurni udara, rentang 0–1.000 ppm; bukan pengukur konsentrasi amonia.
   - TGS2602: rentang deteksi tipikal 1–30 ppm etanol; sensitif terhadap amonia/H2S tetapi sangat cross-sensitive.
   - Kesimpulan: ketiganya bisa membentuk pola, tetapi klaim "mendeteksi amonia ppb" harus dibuktikan dengan uji gas standar, bukan dari datasheet.

3. **Pengurangan kelembapan bisa menghilangkan analit.**
   - Sensor MOx sangat sensitif terhadap uap air. Mengurangi kelembapan dengan HME filter, silika gel, atau kondensor bisa ikut menyerap amonia, DMS, dan VOC polar.
   - Draft perlu membedakan **"mengurangi kelembapan"** dan **"mengompensasi kelembapan"**: apakah memakai dryer, dilusi, pemanasan, atau algoritma? Setiap pilihan punya trade-off.
   - Uji yang diperlukan: recovery analit pada RH 40–95%, bukan hanya "penurunan pengaruh kelembapan"; bandingkan sinyal dengan dan tanpa modul pengkondisian.

4. **Sampling alveolar belum terdefinisi.**
   - "Membuang udara ruang rugi" perlu angka/volume atau kriteria CO2; "membilas dengan udara bersih" perlu spesifikasi (zero air? filter?).
   - Tanpa sensor CO2/flow, sampel bisa tetap campuran; Bikov et al. (2014) menunjukkan flow, breath hold, dan dead space mengubah breath-print secara signifikan.
   - Tambahkan sensor CO2 (atau minimal flow/volume) dan protokol: tidal breathing → deep inhale → breath hold → exhalation ke chamber; buang volume dead space; catat flow; bilas chamber; baseline ruangan.

5. **Klaim "training model di ESP32".**
   - ESP32 lebih realistis untuk **inferensi** model kecil (TinyML), bukan pelatihan model kompleks. Latih model di komputer/laptop, lalu kompilasi ke ESP32; jaga ukuran model dan fitur.
   - Jelaskan pipeline data: sensor → fitur → model → kategori; bagaimana kalibrasi dan update model.

6. **Klaim biaya Rp8.000 per tes.**
   - Perlu rincian: sensor (umur pakai), pompa/katup, filter, gas kalibrasi, QC, listrik/baterai, tenaga, amortisasi alat, penggantian sensor karena drift.
   - Jika alat Rp4,5 juta dan hanya 30 tes sebelum baterai habis, biaya amortisasi per tes bisa jauh di atas Rp8.000. Hitung ulang.
   - Bandingkan dengan HBsAg cepat/ALT/elastografi; tunjukkan di mana nilai tambahnya.

7. **Baterai 30 tes dan satu tes <3 menit.**
   - Purge, stabilisasi sensor, pemanasan, siklus pembersihan termal, dan kalibrasi bisa memakan waktu lebih dari 3 menit. Uji waktu nyata dan konsumsi daya; jangan menjanjikan sebelum diukur.

#### Masalah klinis dan metodologis kritis

1. **Endpoint tidak tunggal.**
   - "Gangguan fungsi hati apa pun penyebabnya", "penyakit hati kronis", "sirosis", "fibrosis lanjut" adalah konstruk berbeda.
   - Pilih **satu endpoint primer** yang bisa diukur dengan standar rujukan (mis. sirosis/fibrosis lanjut berdasarkan elastografi, klinis, atau histologi; atau "penyakit hati kronis dengan indikasi rujukan" berdasarkan kriteria baku).
   - Tetapkan standar rujukan, waktu pengukuran, dan blinding penilaian.

2. **Desain kasus-kontrol vs populasi skrining.**
   - Perbandingan sehat vs sirosis di RS mudah dan bisa memberi AUC tinggi, tetapi tidak mewakili populasi Posbindu.
   - Prevalensi rendah → PPV rendah; spektrum penyakit berbeda; komorbiditas berbeda → performa turun (lihat Saktiawati et al., 2019).
   - Untuk PKM-KC, pilot kasus-kontrol di RS boleh sebagai **proof-of-concept**, tetapi klaim harus dibatasi; rencanakan validasi prospektif di layanan primer sebagai studi lanjutan.

3. **Ukuran sampel belum dihitung.**
   - Draft tidak menyebut jumlah subjek. Target sensitivitas ≥80%, spesifisitas ≥75%, AUC ≥0,80 tanpa N tidak bermakna.
   - Contoh: jika 24 dari 30 pasien terdeteksi (80%), interval kepercayaan 95% sekitar **62,7–90,5%**; jika 22/30 (73%), **55,6–85,8%**. Dengan 30 per kelompok, estimasi sangat impresisi.
   - Untuk presisi ±10% pada sensitivitas 80%: n ≈ 62 pasien sakit; untuk spesifisitas 75%: n ≈ 72 non-sakit (belum termasuk dropout). Untuk studi definitif, perlu ~150–170 subjek. Untuk skrining dengan prevalensi 10%, dibutuhkan populasi yang jauh lebih besar.
   - van Riswijk et al. (2025): kebutuhan data juga naik jika memakai beberapa perangkat dan prevalensi rendah.

4. **Validasi eksternal dan overfitting.**
   - "Validasi silang per subjek" sudah bagus untuk mencegah kebocoran data, tetapi bukan pengganti uji set independen.
   - "Divalidasi tiga dokter" adalah validasi konten/klinis, bukan validasi diagnostik.
   - Gunakan nested cross-validation, hold-out test, kalibrasi (Brier score/calibration plot), dan decision curve analysis; daftarkan protokol; laporkan STARD/TRIPOD.

5. **Confounding.**
   - Amonia dan VOC napas dipengaruhi: merokok, diet (limonene dari jeruk, alkohol, makanan), diabetes/ketosis (aseton), penyakit ginjal (amonia), higiene mulut, obat (laktulose, rifaximin, PPI), alkohol, lingkungan (pembersih, cat), usia, BMI, jenis kelamin.
   - Draft belum menyebut kriteria inklusi/eksklusi, puasa, pantangan merokok, pencucian mulut, kontrol udara ruangan, atau pencatatan obat.
   - Rancang SOP pra-analitik, catat confounder, dan lakukan analisis stratifikasi/sensitivitas.

6. **Etika dan timeline.**
   - Pilot klinis pada pasien penyakit hati memerlukan persetujuan etik, informed consent, penanganan temuan insidental, rujukan, dan perlindungan data pribadi (UU PDP).
   - Dalam 5 bulan, proses etik + rekrutmen + validasi + analisis sangat padat. Ajukan etik sejak bulan pertama; siapkan mitra RS dan formulir.
   - Jangan merekam data pasien tanpa consent; jangan menyimpan data di cloud tanpa enkripsi.

7. **Klaim "melengkapi HBsAg" dan "belum ada penyaring non-invasif".**
   - HBsAg hanya menangkap penyebab HBV; HEPA-BREATH mengklaim "gangguan hati apa pun penyebabnya" — terlalu luas tanpa bukti.
   - Sudah ada banyak tes non-invasif (APRI, FIB-4, elastografi, USG, dsb.), meskipun tidak sempurna. Klaim "belum ada" berisiko ditanya balik.
   - Lebih tepat: "belum ada alat triase berbasis napas berbiaya sangat rendah yang tervalidasi untuk digunakan kader di layanan primer Indonesia".

8. **Utilitas klinis dan keamanan.**
   - Pada prevalensi rendah, PPV bisa rendah; false positive bisa menyebabkan kecemasan dan rujukan berlebihan; false negative bisa memberi rasa aman palsu.
   - Tentukan ambang keputusan, output tiga kategori (rendah–sedang–tinggi/tidak yakin), dan protokol eskalasi.
   - Analisis decision curve (net benefit) dan biaya per kasus terdeteksi; bandingkan dengan strategi rujukan langsung.

**Pertanyaan juri yang harus diantisipasi:**

1. Apa bedanya dengan e-nose penyakit hati yang sudah dipublikasikan?
2. Apa bedanya dengan Glyra/HypoSense yang juga memakai napas/VOC?
3. Berapa LOD sensor terhadap amonia/DMS? Bagaimana dibuktikan?
4. Bagaimana Anda tahu sampelnya benar-benar alveolar?
5. Bagaimana pengurangan kelembapan tidak menghilangkan analit?
6. Berapa jumlah sampel dan bagaimana perhitungannya?
7. Apa standar rujukan diagnosis? Bagaimana blinding?
8. Bagaimana mencegah overfitting dan data leakage?
9. Apa yang terjadi jika hasil positif/negatif? Siapa yang merujuk?
10. Bagaimana etik, consent, dan perlindungan data?
11. Apakah kader bisa memakai alat ini dengan aman? Bagaimana pelatihannya?
12. Apa yang terjadi setelah 5 bulan? Siapa yang merawat alat dan model?

### 4.7 Rekomendasi perbaikan

#### A. Pilihan positioning

| Opsi | Isi | Kelebihan | Kekurangan | Rekomendasi |
|---|---|---|---|---|
| **A. Prototipe + validasi analitik + pilot eksploratif** | Fokus kebaruan pada modul sampling/pengkondisian + kendali kualitas; uji analitik di lab; pilot klinis kecil di RS; klaim sebagai proof-of-concept. | Realistis untuk 5 bulan; data bisa dipakai untuk proposal lanjutan; risiko lebih rendah. | Belum menjawab klaim skrining layanan primer. | **Disarankan untuk PKM-KC 2027.** |
| **B. Skrining layanan primer prospektif** | Uji pada populasi Posbindu/puskesmas dengan prevalensi rendah; validasi eksternal; analisis keputusan. | Dampak sangat tinggi; menjawab gap besar. | Butuh sampel besar, waktu >5 bulan, etik, biaya; tidak realistis untuk PKM-KC 5 bulan. | Tidak disarankan untuk 2027; rencanakan sebagai studi lanjutan (PKM-RE/penelitian tesis). |
| **C. Sensor selektif DMS** | Kembangkan/validasi sensor DMS selektif (mis. Pd–WO3 dengan filter) atau integrasikan sensor baru. | Kebaruan sensor lebih kuat; selaras dengan perkembangan 2026. | Butuh keahlian material/sensor dan lab; risiko tinggi; bisa jadi bukan kompetensi tim. | Pertimbangkan sebagai kolaborasi/benchmark; bukan proyek utama kecuali ada ahli material. |

#### B. Target teknis yang disarankan (revisi)

| Analit | Kadar relevan (literatur) | Target draft | Target yang disarankan | Cara uji |
|---|---|---|---|---|
| Amonia | 150–200 ppb (Adrover 2012); hasil lain bertentangan (Spacek 2015) | LOD ≤1 ppm | **LOD ≤50–100 ppb; lebih baik ≤20–50 ppb**; atau jadikan penanda sekunder | Gas standar NH3 pada RH 40–95%, interferensi etanol/aseton/H2S/CO; bandingkan dengan sensor referensi. |
| Dimetil sulfida (DMS) | >30 ppb terkait sirosis/hipermetioninemia; sensor baru 10 ppb @90% RH | Tidak spesifik | **LOD ≤10–30 ppb**, selektif terhadap H2S | Gas standar DMS + H2S; uji filter; RH tinggi. |
| Aseton/keton | Berubah pada gangguan metabolik; juga dipengaruhi diabetes/puasa | Disebut | Tetapkan ambang setelah uji; kontrol diabetes/puasa | Gas standar; catat status puasa/diabetes. |
| Limonene/VOC lain | Dilaporkan berubah pada penyakit hati | Disebut | Tetapkan prioritas berdasarkan literatur dan kemampuan sensor | GC-MS/PTR-MS bila tersedia; minimal gas standar. |
| Kelembapan | 40–95% RH | "Penurunan pengaruh" | **Recovery analit ≥80–90%** setelah pengkondisian; CV <10%; tidak ada kehilangan analit sistematis | Uji pada RH 40, 60, 80, 95%; dengan/tanpa modul. |
| Flow/volume | Bikov 2014; ERS 2017 | Tidak dijelaskan | Flow terkontrol (mis. 50–100 mL/s), buang dead space (mis. 150 mL atau CO2 threshold), breath hold standar | Sensor flow/CO2; protokol tertulis. |
| Drift/kalibrasi | MOx drift | Koreksi drift | Uji harian/mingguan; kalibrasi per perangkat; CV antarperangkat | Gas kalibrasi; beberapa unit sensor. |
| Waktu/baterai | Draft: <3 menit, 30 tes | Belum diuji | Ukur nyata; target realistis (mis. <5–10 menit termasuk purge); baterai sesuai kebutuhan | Uji bench dan lapangan. |

#### C. Desain studi yang disarankan

**Tahap 1 — Validasi analitik (lab, bulan 1–2):**

- Uji gas standar untuk NH3, DMS, aseton, etanol, H2S, CO, NO2 pada RH 40–95% dan suhu ruang.
- Tentukan LOD, LOQ, sensitivitas, selektivitas, waktu respons/pemulihan, drift, repeatability, dan reproducibility antarperangkat.
- Uji modul sampling: efisiensi pembuangan dead space, recovery analit, efek filter/dryer, efek aliran.
- Bandingkan dengan metode referensi (GC-MS/PTR-MS) jika memungkinkan; minimal dengan gas standar tersertifikasi.

**Tahap 2 — Pilot klinis eksploratif (RS, bulan 2–4):**

- Desain: studi diagnostik cross-sectional, prospektif, consecutive sampling di klinik hepatologi/RS mitra; atau kasus-kontrol terstratifikasi jika rekrutmen consecutive tidak memungkinkan (sebut keterbatasannya).
- Populasi: pasien dengan penyakit hati kronis (etiologi HBV, HCV, MASLD, alkohol) dan kontrol tanpa penyakit hati; tetapkan kriteria inklusi/eksklusi; catat confounder.
- Standar rujukan: fibrosis/sirosis berdasarkan elastografi, klinis, laboratorium, atau histologi; penilai standar rujukan **buta** terhadap hasil napas.
- Prosedur: puasa minimal 4–8 jam, tidak merokok 2 jam, tidak memakai produk mulut 1 jam; ukur napas alveolar dengan prototipe; ulangi 2–3 kali untuk repeatability; catat udara ruangan.
- Ukuran sampel: minimal 30 per kelompok untuk pilot (sebutkan keterbatasan); untuk klaim presisi ±10%, ~62+72 subjek; untuk skrining layanan primer, sampel jauh lebih besar (di luar scope).
- Analisis: split data latih–uji di level subjek; nested cross-validation; model sederhana (logistic regression/PLS-DA) dibandingkan dengan model kompleks; laporkan AUC dengan CI, sensitivitas/spesifisitas pada ambang yang ditetapkan, kalibrasi, dan decision curve; jangan memilih ambang berdasarkan data uji.
- Pelaporan: STARD 2015 (Bossuyt et al., 2015) dan TRIPOD (Collins et al., 2015); daftarkan protokol secara prospektif (mis. OSF/ClinicalTrials.gov jika memungkinkan); gunakan decision curve analysis (Vickers & Elkin, 2006) untuk menilai manfaat bersih triase.

**Tahap 3 — Rencana lanjutan (di luar PKM):**

- Validasi eksternal di pusat lain.
- Studi prospektif di Posbindu/puskesmas dengan prevalensi rendah.
- Analisis biaya-efektivitas dan dampak rujukan.
- Integrasi sensor DMS selektif atau sensor lain.

#### D. Ukuran sampel: ilustrasi

| Skenario | Asumsi | Perhitungan | Konsekuensi |
|---|---|---|---|
| Pilot minimal | 30 kasus + 30 kontrol | 24/30 (80%) → CI 95% 62,7–90,5%; 22/30 (73%) → 55,6–85,8% | Cukup untuk eksplorasi, **tidak cukup** untuk klaim akurasi presisi. |
| Presisi ±10% | Sensitivitas 80%, spesifisitas 75% | n ≈ 62 kasus + 72 kontrol; total ~134 + dropout (~150–170) | Perlu waktu/rekrutmen lebih besar; mungkin di luar 5 bulan. |
| Skrining prevalensi 10% | Sensitivitas 80%, spesifisitas 75% | Untuk 62 kasus, perlu ~620 subjek skrining | Tidak realistis untuk PKM-KC; butuh studi lanjutan. |

**Pesan kunci:** jangan mengklaim "siap skrining layanan primer" berdasarkan pilot 30–60 subjek. Klaim yang jujur: "proof-of-concept di RS; validasi layanan primer adalah langkah berikutnya."

#### E. Rencana 5 bulan yang realistis (revisi)

| Bulan | Fokus | Milestone |
|---|---|---|
| 1 | Perancangan final + etik + mitra | Prototipe v1; surat mitra RS; protokol etik diajukan; SOP sampling; uji bench awal |
| 2 | Karakterisasi analitik | Data LOD/CV/humidity/interferensi; perbaikan modul sampling; kalibrasi sensor; **go/no-go** |
| 3 | Pilot klinis (rekrutmen + pengukuran) | Ethical clearance turun; 30–60 subjek direkrut; data napas + standar rujukan; catatan confounder |
| 4 | Analisis + validasi internal | Model terlatih; nested CV; kalibrasi; evaluasi fitur; FGD dengan klinisi/kader tentang usability |
| 5 | Evaluasi + luaran | Laporan, video prototipe, artikel/poster; rekomendasi validasi lanjutan; serah terima data |

**Catatan:** jika ethical clearance belum turun pada bulan 2, rencanakan fallback: selesaikan karakterisasi analitik + uji usability pada sukarelawan sehat (dengan etik) dan tunda pilot klinis; jangan memaksakan data klinis tanpa etik.

#### F. Mitra dan keahlian yang perlu dikunci

- **Rumah sakit/klinik hepatologi:** akses pasien, standar rujukan, validasi klinis, etik.
- **Laboratorium sensor/kimia analitik:** uji gas standar, GC-MS/PTR-MS jika ada, kalibrasi.
- **Puskesmas/Posbindu:** untuk uji kegunaan dan rencana implementasi (bukan klaim skrining).
- **Dosen pembimbing:** minimal satu dari teknik elektro/informatika (prototipe) dan satu dari kedokteran/kesehatan (klinis) atau co-advisor.
- **Ahli statistik/ML:** untuk desain validasi, sample size, dan analisis.

#### G. Biaya: template yang perlu diisi

| Komponen | Biaya satuan | Jumlah | Total | Catatan |
|---|---:|---:|---:|---|
| Sensor BME688/SGP41/TGS2602 | | | | Umur pakai & penggantian |
| Mikrokontroler, PCB, display, baterai | | | | |
| Pompa, katup, flow sensor, CO2 sensor | | | | |
| Modul pengkondisian kelembapan/filter | | | | Biaya consumable |
| Casing 3D, assembling | | | | |
| Gas kalibrasi & QC | | | | Per batch |
| Tenaga kerja/operasional | | | | |
| **Total per unit** | | | | |
| **Biaya per tes** (total unit / jumlah tes + consumable) | | | | Harus transparan |

#### H. Kriteria go/no-go

- **Go:** LOD amonia ≤100 ppb (atau penanda alternatif tervalidasi), CV <10%, recovery analit ≥80% pada RH 40–95%, tidak ada kehilangan analit sistematis, prototipe stabil, etik turun, mitra siap.
- **Revisi:** LOD tercapai tetapi belum stabil; ganti penanda/desain sampling; perkecil klaim.
- **No-go:** LOD >1 ppm untuk amonia dan tidak ada penanda alternatif; tidak ada mitra/etik; tidak ada waktu untuk pilot → ubah menjadi studi analitik/modul sampling saja, atau tunda ke siklus berikutnya.

### 4.8 Saran judul untuk HEPA-BREATH

Semua judul di bawah **≤20 kata**, tanpa akronim/brand, memakai bahasa Indonesia, dan menonjolkan produk/kegiatan.

| No | Judul | Jumlah kata | Kelebihan | Catatan |
|---|---|---:|---|---|
| 1 | **Hidung Elektronik Portabel dengan Pengambilan Sampel Napas Alveolar dan Kompensasi Kelembapan untuk Triase Gangguan Fungsi Hati Kronis** | 17 | Lengkap: produk, modul sampling, kompensasi, tujuan. | **Rekomendasi utama.** Tidak memakai "HEPA-BREATH"/"AI". |
| 2 | Prototipe Hidung Elektronik Berbasis Larik Sensor Oksida Logam untuk Triase Gangguan Fungsi Hati Kronis melalui Napas Alveolar | 17 | Menonjolkan prototipe dan sensor; "larik sensor oksida logam" = MOx. | Cocok jika ingin menonjolkan teknologi sensor. |
| 3 | Hidung Elektronik dengan Pengkondisian Napas Alveolar Berbasis Pembelajaran Mesin untuk Triase Penyakit Hati Kronis di Layanan Primer | 17 | Menonjolkan ML dan layanan primer. | Klaim layanan primer harus dibatasi di proposal; jangan jika belum diuji di primer. |
| 4 | Pengembangan Alat Triase Noninvasif Gangguan Fungsi Hati Kronis Berbasis Analisis Napas Alveolar dan Larik Sensor Gas | 16 | Fokus fungsi (triase) dan metode. | "Pengembangan" dekat dengan KC; baik. |
| 5 | Prototipe Penyaring Gangguan Fungsi Hati Kronis melalui Analisis Napas Alveolar Menggunakan Hidung Elektronik Portabel | 14 | Singkat, jelas, ada produk dan metode. | "Penyaring" bisa diganti "Penapis". |
| 6 | Hidung Elektronik Portabel dengan Kompensasi Kelembapan dan Pembelajaran Mesin untuk Deteksi Dini Gangguan Fungsi Hati Kronis | 16 | Menonjolkan kompensasi kelembapan dan ML. | "Deteksi dini" harus sesuai bukti; hati-hati klaim. |

**Catatan kepatuhan:**

- Judul draf 18 kata, tetapi memakai **"HEPA-BREATH"** (brand/akronim) dan **"sampling"** (istilah Inggris). Panduan PKM-KC 2026 (Simbelmawa, 2026b): judul maksimal 20 kata, tidak boleh memakai akronim/singkatan tidak baku, ditulis dalam bahasa Indonesia. Ganti "sampling" dengan "pengambilan sampel" atau "penyampelan".
- Hindari "AI" atau "MOx" di judul; gunakan "kecerdasan buatan"/"pembelajaran mesin"/"oksida logam".
- Nama "HEPA-BREATH" boleh dipakai di dalam proposal sebagai nama produk, tetapi tidak di judul; "HEPA" juga berpotensi disalahpahami sebagai *High Efficiency Particulate Air* (filter udara).

---

## 5. Perbandingan Kedua Ide dan Rekomendasi Portofolio

### 5.1 Perbandingan ringkas

| Aspek | WARAS (PKM-PM) | HEPA-BREATH (PKM-KC) |
|---|---|---|
| Masalah | Komunikasi kesehatan lintas bahasa pada lansia; istilah lokal dan pemahaman penyakit. | Deteksi dini/triase penyakit hati kronis; keterbatasan tes invasif/mahal. |
| Solusi | Program pemberdayaan kader + kamus offline + penerjemah teks + modul/rapor. | Prototipe hidung elektronik + sampling alveolar + ML + rujukan. |
| Luaran utama | Buku Pedoman Mitra + program + media. | Prototipe alat + data uji. |
| Kebaruan | Korpus klinis Jawa, register, keamanan, pemberdayaan kader. | Integrasi sampling alveolar + kompensasi kelembapan + validasi Indonesia. |
| Kesiapan mitra | Posyandu/puskesmas; relatif mudah dijangkau. | RS hepatologi + etik; lebih sulit. |
| Risiko teknis | Rendah–sedang (teks/offline); tinggi jika suara bebas. | Sedang–tinggi (LOD, selektivitas, kelembapan, drift). |
| Risiko klinis/etik | Sedang (data suara, miskomunikasi). | Tinggi (patient safety, false positive/negative, etik). |
| Waktu 5 bulan | Cukup jika scope dibatasi. | Padat; perlu etik dan rekrutmen cepat. |
| Peluang PIMNAS 40 | **Menengah–tinggi** jika direvisi. | **Menengah**; tinggi hanya jika data analitik + pilot kuat. |
| Prioritas | **1 (utama)** | **2 (hanya dengan tim & mitra terpisah)** |

### 5.2 Rekomendasi keputusan

1. **Jika tim memiliki mitra posyandu/puskesmas dan ingin peluang paling realistis:** fokus ke **WARAS**; batasi scope ke teks + kamus offline + pelatihan + rapor; jadikan suara sebagai eksperimen kecil (opsional) dengan konfirmasi.
2. **Jika tim memiliki mitra rumah sakit hepatologi, akses lab sensor, dan bisa mengurus etik cepat:** HEPA-BREATH bisa dijalankan sebagai KC, tetapi **wajib** merevisi target LOD, memilih endpoint, menghitung sampel, dan menyiapkan rencana B (jika etik/pilot tertunda).
3. **Jika keduanya ingin dijalankan:** pisahkan tim dan ketua; jangan membebani 5 orang yang sama dengan dua proposal besar. Cek aturan PKM tentang keikutsertaan ganda. Portofolio yang wajar:
   - **Skenario 1 (disarankan):** WARAS 2027 (PM) + HEPA-BREATH disiapkan untuk 2028 dengan data pendahuluan (atau diajukan oleh tim lain).
   - **Skenario 2:** HEPA-BREATH 2027 (KC) dengan tim teknik + mitra RS; WARAS ditunda atau dikerjakan tim lain.
   - **Skenario 3:** WARAS 2027 + HEPA-BREATH diajukan sebagai PKM-RE oleh tim berbeda (jika fokus riset klinis); tetapi luaran prototipe tidak menjadi utama.
4. **Jangan mengajukan dua-duanya dengan ketua yang sama dan data placeholder.** Juri akan melihat ketidaksiapan; lebih baik satu proposal kuat daripada dua proposal setengah matang.

### 5.3 Rencana aksi 14 hari

**WARAS:**

- [ ] Ganti judul ke salah satu opsi (mis. No. 2) dan hapus "AI"/"WARAS" dari judul.
- [ ] Susun scope MVP: 100–150 frasa/istilah prioritas; teks + audio; kamus offline; modul 2–3 sesi; rapor.
- [ ] Kunjungan awal ke posyandu/puskesmas; kumpulkan data baseline (jumlah lansia, kader, prevalensi hipertensi/diabetes, penggunaan bahasa Jawa, hasil wawancara).
- [ ] Minta surat kesediaan puskesmas dan posyandu; tetapkan penanggung jawab.
- [ ] Susun protokol co-design (lokakarya) dan rencana validasi bahasa (2–3 penutur asli + 1–2 klinisi).
- [ ] Susun protokol etik dan formulir consent (termasuk rekaman suara).
- [ ] Uji 20 frasa kunci ke 3–5 kader/pasien lansia; catat pemahaman dan kendala.
- [ ] Tentukan indikator evaluasi (teach-back, self-efficacy, usability) dan instrumennya.

**HEPA-BREATH:**

- [ ] Hitung ulang target LOD untuk amonia (≤50–100 ppb) dan DMS (≤10–30 ppb); jika tidak tercapai, ubah penanda/klaim.
- [ ] Hubungi laboratorium sensor/kimia untuk uji gas standar dan (jika mungkin) GC-MS/PTR-MS.
- [ ] Hubungi bagian hepatologi RS untuk mitra, standar rujukan, dan etik; siapkan surat kesediaan.
- [ ] Pilih satu endpoint primer (mis. sirosis/fibrosis lanjut) dan definisi operasionalnya.
- [ ] Hitung ukuran sampel; rencanakan pilot 30/30 (eksploratif) dan jelaskan keterbatasannya.
- [ ] Uji bench: BME688/SGP41/TGS2602 pada gas standar, RH 40–95%, interferensi; catat LOD/CV/response time.
- [ ] Rancang protokol sampling alveolar (dead space, flow, breath hold, CO2/flow sensor).
- [ ] Susun rencana analisis (nested CV, hold-out, kalibrasi, decision curve) dan daftar confounder.
- [ ] Cek prior art/paten dan publikasi terbaru (DMS sensor 2026, MASLD eNose 2025) untuk memperkuat posisi.

### 5.4 Checklist final sebelum menulis proposal

**WARAS (PKM-PM):**

- [ ] Mitra puskesmas/posyandu dan surat kesediaan.
- [ ] Data baseline masalah (wawancara, observasi, angka).
- [ ] Program pemberdayaan jelas (pelatihan, pendampingan, kaderisasi).
- [ ] Partisipasi masyarakat (co-design, FGD, uji coba, kepemilikan).
- [ ] Buku Pedoman Mitra dan media (kamus, translator teks, modul, rapor).
- [ ] Evaluasi (pre-post, teach-back, self-efficacy, usability, FGD).
- [ ] Keberlanjutan (SOP, kader champion, monitoring, penanggung jawab).
- [ ] Etika, consent, perlindungan data suara/pasien.
- [ ] Judul ≤20 kata, tanpa akronim/brand.
- [ ] Anggaran dan timeline realistis.

**HEPA-BREATH (PKM-KC):**

- [ ] Prototipe berfungsi (bukan hanya desain).
- [ ] Target LOD/selectivity/CV yang realistis dan terukur.
- [ ] Uji analitik gas standar + kelembapan + interferensi.
- [ ] Protokol sampling alveolar (dead space, flow, breath hold, CO2).
- [ ] Endpoint klinis tunggal dan standar rujukan.
- [ ] Ukuran sampel dan rencana analisis (nested CV, hold-out, kalibrasi, decision curve).
- [ ] Mitra RS, ethical clearance, consent, perlindungan data.
- [ ] Rencana biaya dan uji daya tahan/baterai.
- [ ] Judul ≤20 kata, tanpa akronim/brand.
- [ ] Rencana keberlanjutan/pengembangan lanjutan.

---

## 6. Daftar Pustaka

1. Adrover, R., Cocozzella, D., Ridruejo, E., García, A., Rome, J., & Podestá, J. J. (2012). Breath-ammonia testing of healthy subjects and patients with cirrhosis. *Digestive Diseases and Sciences, 57*(1), 189–195. https://doi.org/10.1007/s10620-011-1858-9
2. Al Kautsar, M. D., Susanto, L., Wijaya, D., & Koto, F. (2025). What do Indonesians really need from language technology? A nationwide survey. In *Proceedings of EMNLP 2025* (pp. 7220–7245). https://aclanthology.org/2025.emnlp-main.367
3. Antara News. (2026). *Norjemah Pihtar karya Untan atasi kendala komunikasi di pelosok*. https://www.antaranews.com/berita/5724140/norjemah-pihtar-karya-untan-atasi-kendala-komunikasi-di-pelosok
4. Badan Pengembangan dan Pembinaan Bahasa. (2022). *Masa depan bahasa daerah*. https://badanbahasa.kemendikdasmen.go.id/artikel-detail/4540/masa-depan-bahasa-daerah
5. Badan Pusat Statistik. (2024). *Profil suku dan keragaman bahasa daerah hasil Long Form Sensus Penduduk 2020*. https://www.bps.go.id/id/publication/2024/12/12/6feb932e24186429686fb57b/profil-suku-dan-keragaman-bahasa-daerah-hasil-long-form-sensus-penduduk-2020.html
6. Bikov, A., Hernadi, M., Korosi, B. Z., Kunos, L., Zsamboki, G., Sutto, Z., Tarnoki, A. D., Tarnoki, D. L., Losonczy, G., & Horvath, I. (2014). Expiratory flow rate, breath hold and anatomic dead space influence electronic nose ability to detect lung cancer. *BMC Pulmonary Medicine, 14*, 202. https://doi.org/10.1186/1471-2466-14-202
7. Bikov, A., Lázár, Z., & Horváth, I. (2015). Established methodological issues in electronic nose research: how far are we from using these instruments in clinical settings of breath analysis? *Journal of Breath Research, 9*(3), 034001. https://doi.org/10.1088/1752-7155/9/3/034001
8. Bosch Sensortec. (2025). *BME688 datasheet*. https://bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bme688-ds000.pdf
9. Bossuyt, P. M., Reitsma, J. B., Bruns, D. E., Gatsonis, C. A., Glasziou, P. P., Irwig, L., et al. (2015). STARD 2015: an updated list of essential items for reporting diagnostic accuracy studies. *BMJ, 351*, h5527. https://doi.org/10.1136/bmj.h5527
10. Brannelly, N., Hamilton-Shield, J., & Killard, A. (2016). The measurement of ammonia in human breath and its potential in clinical diagnostics. *Critical Reviews in Analytical Chemistry, 46*(6), 490–501. https://doi.org/10.1080/10408347.2016.1153949
11. Brewster, R. C. L., et al. (2025). Evaluating human-in-the-loop strategies for artificial intelligence-enabled translation of patient discharge instructions: a multidisciplinary analysis. *npj Digital Medicine, 8*, 629. https://doi.org/10.1038/s41746-025-02055-6
12. Cahyawijaya, S., et al. (2023). NusaWrites: Constructing high-quality corpora for underrepresented and extremely low-resource languages. In *IJCNLP-AACL 2023* (pp. 921–945). https://aclanthology.org/2023.ijcnlp-main.60
13. Chinese Academy of Sciences. (2026, November 11). *New gas sensor detects liver disease-related compounds in breath*. https://english.cas.cn/newsroom/research-news/202611/t20261111_1213661.shtml
14. Collins, G. S., Reitsma, J. B., Altman, D. G., & Moons, K. G. M. (2015). Transparent Reporting of a multivariable prediction model for Individual Prognosis Or Diagnosis (TRIPOD): the TRIPOD statement. *Annals of Internal Medicine, 162*(1), 55–63. https://doi.org/10.7326/M14-0697
15. De Vincentis, A., Pennazza, G., Santonico, M., Vespasiani-Gentilucci, U., Galati, G., Gallo, P., Vernile, C., Pedone, C., Antonelli Incalzi, R., & Picardi, A. (2016). Breath-print analysis by e-nose for classifying and monitoring chronic liver disease: a proof-of-concept study. *Scientific Reports, 6*, 25337. https://doi.org/10.1038/srep25337
16. De Vincentis, A., Pennazza, G., Santonico, M., Vespasiani-Gentilucci, U., Galati, G., Gallo, P., Zompanti, A., Pedone, C., Antonelli Incalzi, R., & Picardi, A. (2017). Breath-print analysis by e-nose may refine risk stratification for adverse outcomes in cirrhotic patients. *Liver International, 37*(2), 242–250. https://doi.org/10.1111/liv.13214
17. Dewi, P. A., Ferdina, D., Ngalimun, & Haitami. (2025). Peran bahasa dan komunikasi dalam pelayanan kesehatan puskesmas pada masyarakat suku Banjar. *JIKES: Jurnal Ilmu Kesehatan, 3*(2), 265–270. https://doi.org/10.71456/jik.v3i2.1219
18. Divi, C., Koss, R. G., Schmaltz, S. P., & Loeb, J. M. (2007). Language proficiency and adverse events in US hospitals: a pilot study. *International Journal for Quality in Health Care, 19*(2), 60–67. https://doi.org/10.1093/intqhc/mzl069
19. Fatapour, Y., Samaan, J. S., Tatonetti, N. P., & Inclusive AI Research Group. (2026). Accent related errors in clinical speech transcription and a LLM-based remedy. *npj Digital Medicine, 9*, 297. https://doi.org/10.1038/s41746-026-02490-z
20. Figaro Engineering Inc. (2023). *TGS 2602 product information*. https://figarosensor.com/product/docs/tgs2602_product%20information%28fusa%29_rev07.pdf
21. Germanese, D., Colantonio, S., D'Acunto, M., Romagnoli, V., Salvati, A., & Brunetto, M. (2019). An E-Nose for the Monitoring of Severe Liver Impairment: A Preliminary Study. *Sensors, 19*(17), 3656. https://doi.org/10.3390/s19173656
22. Horváth, I., Barnes, P. J., Loukides, S., Sterk, P. J., Högman, M., Olin, A. C., et al. (2017). A European Respiratory Society technical standard: exhaled biomarkers in lung disease. *European Respiratory Journal, 49*(4), 1600965. https://doi.org/10.1183/13993003.00965-2016
23. Indriani, K. S. (2025). Communication strategies in a medical setting: Overcoming language barriers at the Pain Clinic of RSUD Genteng Banyuwangi. *International Journal of Multilingual Education and Applied Linguistics, 2*(2). https://doi.org/10.61132/ijmeal.v2i2.339
24. Institut Teknologi Sepuluh Nopember. (2026). *Mahasiswa ITS rancang gelang untuk deteksi gula darah rendah*. https://www.its.ac.id/news/mahasiswa-its-rancang-gelang-untuk-deteksi-hipoglikemia-saat-tidur/
25. Jarin, A., et al. (2025). Evaluating generative fusion decoding for Indonesian and regional language speech recognition. In *2025 International Conference on Computer, Control, Informatics and its Applications (IC3INA)*. https://doi.org/10.1109/IC3INA68387.2025.11325733
26. Karliner, L. S., Jacobs, E. A., Chen, A. H., & Mutha, S. (2007). Do professional interpreters improve clinical care for patients with limited English proficiency? A systematic review of the literature. *Health Services Research, 42*(2), 727–754. https://doi.org/10.1111/j.1475-6773.2006.00629.x
27. Kementerian Kesehatan Republik Indonesia. (2022). *Peraturan Menteri Kesehatan Nomor 24 Tahun 2022 tentang Rekam Medis*. https://peraturan.go.id/id/permenkes-no-24-tahun-2022
28. Khoong, E. C., et al. (2025). Evaluation of the accuracy and safety of machine translation of patient-specific discharge instructions: a comparative analysis. *BMJ Quality & Safety*. https://doi.org/10.1136/bmjqs-2024-018384
29. Kreienbrinck, A., Hanft-Robert, S., Forray, A. I., Nozewu, A., & Mösko, M. (2025). Usability of technological tools to overcome language barriers in healthcare – a scoping review. *Archives of Public Health, 83*, 52. https://doi.org/10.1186/s13690-025-01543-1
30. Kumar, S., et al. (2025). *ASR under the stethoscope: Evaluating biases in clinical speech recognition across Indian languages*. arXiv:2512.10967. https://arxiv.org/abs/2512.10967
31. Martos, M., et al. (2025). Accuracy of artificial intelligence vs professionally translated discharge instructions. *JAMA Network Open, 8*(9), e2532312. https://doi.org/10.1001/jamanetworkopen.2025.32312
32. Mathie, A., & Cunningham, G. (2003). From clients to citizens: Asset-based community development as a strategy for community-driven development. *Development in Practice, 13*(5), 474–486. https://doi.org/10.1080/0961452032000125857
33. Mozilla Data Collective & DrivenData. (2026). *Lost in Transcription: Indonesian–Javanese Track*. https://competitions.mozilladatacollective.com/competitions/1/lost-in-transcription
34. Natsir, N., Asyima, Hermansyah, S., & Anggraini, A. S. (2026). Media instruksi medis bilingual Indonesia–Bugis dan Indonesia–Makassar dengan glosarium istilah biomedis serapan bahasa Inggris. *Concept: Journal of Social Humanities and Education, 5*(3), 100–108. https://doi.org/10.55606/concept.v5i3.3070
35. Ng, R., et al. (2025). SEA-LION: Southeast Asian languages in one network. In *IJCNLP-AACL 2025* (pp. 512–526). https://aclanthology.org/2025.ijcnlp-long.30
36. Nigatu, H. H., Mehandru, N., Abadi, N. H., Gebremeskel, B., Alaa, A., & Choudhury, M. (2025). Viability of machine translation for healthcare in low-resourced languages. In *EMNLP 2025* (pp. 10584–10598). https://aclanthology.org/2025.emnlp-main.535
37. Owen, L., Tripathi, V., Kumar, A., & Ahmed, B. (2024). *Komodo: A linguistic expedition into Indonesia's regional languages*. arXiv:2403.09362. https://arxiv.org/abs/2403.09362
38. Ozturk, N. B., Qureshi, K., Syn, W. K., & Alkhouri, N. (2026). Breath-based diagnostics in liver diseases: Dynamic assessment of hepatic metabolic reserve and liver fibrosis. *Gastro Hep Advances, 5*(8), 101008. https://doi.org/10.1016/j.gastha.2026.101008
39. Panzardi, E., Fort, A., Vignoli, V., Cappelli, I., Gaioni, L., Verzeroli, M., Dello Iacono, S., & Flammini, A. (2025). Assessing BME688 sensor performance under controlled outdoor-like environmental conditions. *Sensors, 25*(23), 7102. https://doi.org/10.3390/s25237102
40. PIMNAS 39 UNDIP. (2026). *Malam penutupan PIMNAS ke-39 umumkan peraih penghargaan*. https://pimnas39.undip.ac.id/malam-penutupan-pimnas-ke-39-umumkan-peraih-penghargaan
41. Pranida, S. Z., Genadi, R. A., et al. (2025). ASR under noise: Exploring robustness for Sundanese and Javanese. In *Proceedings of the 9th Widening NLP Workshop*. https://aclanthology.org/2025.winlp-main.16
42. Prayoga, M. B., Ermawan, B. R., Fadhillah, A. R., Farizi, M. N., & Utami, E. (2026). Evaluating machine translation models and LLMs for Indonesian–Javanese translation across speech levels. *Journal of Applied Informatics and Computing, 10*(2), 1549–1560. https://jurnal.polibatam.ac.id/index.php/JAIC/article/view/12326
43. Raharjo, A., & Zahra, A. (2025). Javanese and Sundanese speech recognition using Whisper. *Computer Science and Information Technologies, 6*(3), 253–261. https://doi.org/10.11591/csit.v6i3.p253-261
44. Saktiawati, A. M. I., Stienstra, Y., Subronto, Y. W., Rintiswati, N., Sumardi, Gerritsen, J. W., Oord, H., Akkerman, O. W., & van der Werf, T. S. (2019). Sensitivity and specificity of an electronic nose in diagnosing pulmonary tuberculosis among patients with suspected tuberculosis. *PLoS ONE, 14*(6), e0217963. https://doi.org/10.1371/journal.pone.0217963
45. Sensirion. (2024). *SGP41 VOC and NOx sensor for indoor air quality*. https://sensirion.com/products/catalog/SGP41
46. Shimamoto, C., Hirata, I., & Katsu, K. (2000). Breath and blood ammonia in liver cirrhosis. *Hepato-Gastroenterology, 47*(32), 443–445. PMID: 10791209.
47. Simbelmawa. (2026a). *Panduan PKM-PM 2026*. https://simbelmawa.kemdiktisaintek.go.id/portal/wp-content/uploads/2026/03/PKM-PM-2026_fix.pdf
48. Simbelmawa. (2026b). *Panduan PKM-KC 2026*. https://simbelmawa.kemdiktisaintek.go.id/portal/wp-content/uploads/2026/03/PKM-KC-2026_fix.pdf
49. Sinha, R., Gillespie, S. L., Brinkman, P., Bassett, P., Lockman, K. A., Jaap, A. J., Fallowfield, J. A., Hayes, P. C., & Plevris, J. N. (2025). Volatomics for diagnosis and risk stratification of MASLD: A proof-of-concept study. *Alimentary Pharmacology & Therapeutics, 62*(2), 180–192. https://doi.org/10.1111/apt.70176
50. Spacek, L. A., et al. (2015). Clinical utility of breath ammonia for evaluation of ammonia physiology in healthy and cirrhotic adults. *Journal of Breath Research, 9*(4), 047109. https://doi.org/10.1088/1752-7155/9/4/047109
51. Tage, P. K. S., Djogo, H. M. A., Letor, Y. M. K., Bina, M. Y., & Rahmawati. (2021). Nurses' communicating with patients in peripheral and border areas in Indonesia: A phenomenology study. *Jurnal Keperawatan Padjadjaran, 9*(3), 224–231. https://doi.org/10.24198/jkp.v9i3.1931
52. Tan, W., & Zhu, K. (2024). *NusaMT-7B: Machine translation for low-resource Indonesian languages with large language models*. arXiv:2410.07830. https://arxiv.org/abs/2410.07830
53. Universitas Gadjah Mada. (2012). *Atasi salah diagnosis dengan Kamus Kedokteran Jawa*. https://ugm.ac.id/id/berita/4349-atasi-salah-diagnosis-dengan-kamus-kedokteran-jawa/
54. Universitas Gadjah Mada. (2025). *Mahasiswa UGM kembangkan alat deteksi diabetes melalui embusan napas*. https://ugm.ac.id/id/berita/mahasiswa-ugm-kembangkan-alat-deteksi-diabetes-melalui-embusan-napas
55. Undang-Undang Republik Indonesia Nomor 27 Tahun 2022 tentang Pelindungan Data Pribadi. https://peraturan.bpk.go.id/Details/229798/uu-no-27-tahun-2022
56. van Riswijk, M. L. M., van Tintelen, B. F. M., Lucas, R. H., van der Palen, J., & Siersema, P. D. (2025). Overcoming methodological barriers in electronic nose clinical studies, a simulation data-based approach. *Journal of Breath Research, 19*(3). https://doi.org/10.1088/1752-7163/add291
57. Vickers, A. J., & Elkin, E. B. (2006). Decision curve analysis: a novel method for evaluating prediction models. *Medical Decision Making, 26*(6), 565–574. https://doi.org/10.1177/0272989X06295361
58. Voss, A., Schroeder, R., Schulz, S., Haueisen, J., Vogler, S., Horn, P., Stallmach, A., & Reuken, P. (2022). Detection of liver dysfunction using a wearable electronic nose system based on semiconductor metal oxide sensors. *Biosensors, 12*(2), 70. https://doi.org/10.3390/bios12020070
59. Wallerstein, N., & Duran, B. (2010). Community-based participatory research contributions to intervention research: the intersection of science and practice to improve health equity. *American Journal of Public Health, 100*(Suppl 1), S40–S46. https://doi.org/10.2105/AJPH.2009.184036
60. War, M., Bouchikhi, B., Zaim, O., Lagdali, N., Ajana, F. Z., & El Bari, N. (2025). Electronic nose system based on metal oxide semiconductor sensors for the analysis of volatile organic compounds in exhaled breath for the discrimination of liver cirrhosis patients and healthy controls. *Chemosensors, 13*(7), 260. https://doi.org/10.3390/chemosensors13070260
61. Winata, G. I., et al. (2023). NusaX: Multilingual parallel sentiment dataset for 10 Indonesian local languages. In *EACL 2023* (pp. 815–834). https://aclanthology.org/2023.eacl-main.57
62. World Health Organization. (2021). *Ethics and governance of artificial intelligence for health: WHO guidance*. https://www.who.int/publications/i/item/9789240029200
63. World Health Organization. (2023). *Ethics and governance of artificial intelligence for health: Guidance on large multi-modal models*. https://www.who.int/publications/i/item/9789240084759
64. Yang, H. Y., Chen, W. C., & Tsai, R. C. (2021). Accuracy of the electronic nose breath tests in clinical application: A systematic review and meta-analysis. *Biosensors, 11*(11), 469. https://doi.org/10.3390/bios11110469
65. Yen, P. H., & Leasure, A. R. (2019). Use and effectiveness of the teach-back method in patient education and health outcomes. *Federal Practitioner, 36*(6), 284–289. https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6590951/
66. Zaim, O., Diouf, A., El Bari, N., Lagdali, N., Benelbarhdadi, I., Ajana, F. Z., Llobet, E., & Bouchikhi, B. (2021). Comparative analysis of volatile organic compounds of breath and urine for distinguishing patients with liver cirrhosis from healthy controls by using electronic nose and voltammetric electronic tongue. *Analytica Chimica Acta, 1184*, 339028. https://doi.org/10.1016/j.aca.2021.339028
67. Zhang, R., Xie, X., Deng, Z., et al. (2026). Exclusive detection of dimethyl sulfide by a Pd–WO3 sensor with a CuO/Al2O3 filtering overlayer. *ACS Nano, 20*(42), 28207–28216. https://doi.org/10.1021/acsnano.6c07624
68. Zheng, W., Pang, K., Min, Y., & Wu, D. (2024). Prospect and challenges of volatile organic compound breath testing in non-cancer gastrointestinal disorders. *Biomedicines, 12*(8), 1815. https://doi.org/10.3390/biomedicines12081815
69. Nawacita. (2026). *Smart glasses AI untuk tunanetra, inovasi mahasiswa UNAIR tembus final PIMNAS 39*. https://nawacita.co/index.php/2026/10/29/smart-glasses-ai-untuk-tunanetra-inovasi-mahasiswa-unair-tembus-final-pimnas-39
70. Tribun Aceh. (2025). *HEBAT, mahasiswa Universitas Syiah Kuala Banda Aceh buat inovasi deteksi penyakit paru*. https://aceh.tribunnews.com/komunitas/983810/hebat-mahasiswa-universitas-syiah-kuala-banda-aceh-buat-inovasi-deteksi-penyakit-paru
71. UPNVJ. (2026). *Tim PKM-KC FIK UPNVJ lolos ke PIMNAS ke-39 hadirkan MutaCare berbasis artificial intelligence*. https://new-fik.upnvj.ac.id/tim-pkm-kc-fik-upnvj-lolos-ke-pimnas-ke-39-hadirkan-mutacare-berbasis-artificial-intelligence/

---

## Lampiran A. Cek Kepatuhan Judul

| Judul | Kata | Akronim/brand | Status | Catatan |
|---|---:|---|---|---|
| WARAS: PENERAPAN AI PENERJEMAH BAHASA JAWA UNTUK MEMPERLANCAR KOMUNIKASI PASIEN DAN TENAGA KESEHATAN BLITAR | 14 | WARAS, AI | **Tidak patuh** | "AI" akronim tidak baku; tidak ada pemberdayaan/kader; "Blitar" kurang konteks. |
| Pemberdayaan Kader Posyandu Lansia melalui Media Dwibahasa dan Penerjemah Digital untuk Komunikasi Kesehatan Bahasa Jawa di Kabupaten Blitar | 18 | Tidak ada | **Patuh** | Rekomendasi utama; "dwibahasa" baku. |
| Hidung Elektronik Portabel dengan Pengambilan Sampel Napas Alveolar dan Kompensasi Kelembapan untuk Triase Gangguan Fungsi Hati Kronis | 17 | Tidak ada | **Patuh** | Rekomendasi utama; "sampel" baku. |
| HEPA-BREATH: HIDUNG ELEKTRONIK DENGAN SAMPLING NAPAS ALVEOLAR DAN KOMPENSASI KELEMBAPAN BERBASIS KECERDASAN BUATAN UNTUK TRIASE PENYAKIT HATI KRONIS | 18 | HEPA-BREATH | **Tidak patuh** | Brand/akronim di judul; "sampling" istilah Inggris. |
| Prototipe Hidung Elektronik Berbasis Larik Sensor Oksida Logam untuk Triase Gangguan Fungsi Hati Kronis melalui Napas Alveolar | 17 | Tidak ada | **Patuh** | Alternatif yang menonjolkan sensor. |

---

## Lampiran B. Checklist Proposal

### B.1 PKM-PM (WARAS)

- [ ] Mitra puskesmas/posyandu dan surat kesediaan.
- [ ] Data baseline masalah (wawancara, observasi, angka).
- [ ] Program pemberdayaan jelas: pelatihan, pendampingan, kaderisasi.
- [ ] Partisipasi masyarakat: co-design, FGD, uji coba, kepemilikan.
- [ ] Buku Pedoman Mitra dan media (kamus, translator teks, modul, rapor).
- [ ] Evaluasi: pre-post, teach-back, self-efficacy, usability, FGD.
- [ ] Keberlanjutan: SOP, kader champion, monitoring, penanggung jawab.
- [ ] Etika, consent, perlindungan data suara/pasien.
- [ ] Judul ≤20 kata, tanpa akronim/brand.
- [ ] Anggaran dan timeline realistis.
- [ ] Setiap anggota punya peran lapangan.
- [ ] Dosen pendamping mendukung (kesehatan masyarakat/keperawatan bila memungkinkan).

### B.2 PKM-KC (HEPA-BREATH)

- [ ] Prototipe berfungsi (bukan hanya desain).
- [ ] Target LOD/selectivity/CV realistis dan terukur.
- [ ] Uji analitik gas standar + kelembapan + interferensi.
- [ ] Protokol sampling alveolar (dead space, flow, breath hold, CO2).
- [ ] Endpoint klinis tunggal dan standar rujukan.
- [ ] Ukuran sampel dan rencana analisis (nested CV, hold-out, kalibrasi, decision curve).
- [ ] Mitra RS, ethical clearance, consent, perlindungan data.
- [ ] Rencana biaya dan uji daya tahan/baterai.
- [ ] Judul ≤20 kata, tanpa akronim/brand.
- [ ] Rencana keberlanjutan/pengembangan lanjutan.
- [ ] Kesiapan video prototipe dan dokumentasi teknis.

---

## Lampiran C. Ringkasan Sumber Kunci per Klaim

| Klaim | Sumber utama |
|---|---|
| Bahasa daerah masih dominan; 718 bahasa daerah | Badan Bahasa (2022); BPS (2024) |
| Hambatan bahasa di layanan kesehatan Indonesia | Tage et al. (2021); Dewi et al. (2025); Indriani (2025) |
| Media bilingual meningkatkan pemahaman pasien | Natsir et al. (2026) |
| Kamus istilah medis Jawa sudah ada | UGM (2012), KKJ |
| Register Jawa masih sulit untuk MT/LLM | Prayoga et al. (2026) |
| ASR Jawa belum andal untuk percakapan alami | Raharjo & Zahra (2025); Pranida et al. (2025); Jarin et al. (2025); Mozilla/DrivenData (2026) |
| Terjemahan medis AI berisiko; HITL lebih baik | Khoong et al. (2025); Martos et al. (2025); Brewster et al. (2025); Nigatu et al. (2025) |
| E-nose sudah digunakan untuk penyakit hati | De Vincentis et al. (2016, 2017); Germanese et al. (2019); Zaim et al. (2021); Voss et al. (2022); War et al. (2025); Sinha et al. (2025) |
| Amonia napas sirosis ~150–200 ppb; hasil lain bertentangan | Adrover et al. (2012); Spacek et al. (2015); Shimamoto et al. (2000) |
| DMS >30 ppb; sensor DMS 10 ppb @90% RH | Zhang et al. (2026); Chinese Academy of Sciences (2026) |
| BME688/SGP41/TGS2602 tidak selektif; perlu kalibrasi | Bosch (2025); Panzardi et al. (2025); Sensirion (2024); Figaro (2023) |
| Sampling alveolar, flow, dead space memengaruhi e-nose | Horváth et al. (2017); Bikov et al. (2014) |
| E-nose performa turun pada validasi populasi nyata | Saktiawati et al. (2019); Yang et al. (2021) |
| Kebutuhan sampel bergantung prevalensi/perangkat | van Riswijk et al. (2025) |
| Preseden PKM: penerjemah bahasa daerah, sensor napas | Antara News (2026); ITS (2026); UGM (2025); PIMNAS 39 (2026) |

---

## Lampiran D. Catatan Verifikasi dan Batasan

1. Artikel 2026 (mis. *ACS Nano* Oktober 2026, PKM-KC 2026, PIMNAS 39) sangat baru; verifikasi versi final dan peer review sebelum dikutip di proposal.
2. Daftar peserta PIMNAS 37–39 digunakan untuk analisis tren, bukan sensus sistematis; beberapa judul dapat berubah pada laporan akhir.
3. Angka performa e-nose dari studi primer tidak otomatis berlaku untuk populasi Indonesia; ini justru menjadi argumen mengapa validasi lokal diperlukan.
4. Klaim "belum ada" sebaiknya dihindari; gunakan "sejauh penelusuran kami" dan "belum banyak".
5. Periksa Panduan PKM 2027 saat terbit untuk aturan terbaru tentang judul, skema, etika, dan luaran.

---

## Lampiran E. Addendum: Ekspektasi Luaran Chatbot Input Teks dan Suara (WARAS)

**Konteks:** Tim menginginkan luaran berupa **chatbot yang dapat menerima input teks dan suara, baik bahasa Jawa maupun bahasa Indonesia**. Addendum ini menilai kelayakan, merumuskan scope MVP, arsitektur, cara evaluasi, dan cara memposisikannya di PKM-PM.

### E.1 Keputusan positioning: chatbot sebagai media, bukan produk utama

Ekspektasi tim **bisa dipenuhi**, tetapi ada syarat penting: **chatbot harus diposisikan sebagai media pendukung program pemberdayaan**, bukan sebagai produk utama. Di PKM-PM, yang dinilai adalah:

- perubahan kapasitas kader/petugas;
- pemahaman pasien;
- partisipasi masyarakat;
- keberlanjutan program dan SOP;
- bukti dampak sosial.

Kalau proposal menulis "luaran utama: chatbot" atau "aplikasi chatbot kesehatan", proposal akan terbaca seperti PKM-KC/PKM-PI dan kehilangan kekuatan PKM-PM.

**Rumusan yang disarankan:**

> Program inti tetap pemberdayaan kader dan pendampingan komunikasi kesehatan. Chatbot adalah **media percakapan dwibahasa** (teks dan suara) yang dibangun di atas korpus klinis tervalidasi, dengan batas keselamatan jelas; keputusan klinis tetap pada petugas.

**Kalimat yang bisa dipakai di proposal:**

> Media pendukung berupa asisten percakapan kesehatan dwibahasa (teks dan suara) yang berbasis korpus frasa tervalidasi. Asisten ini tidak memberi diagnosis, tidak menentukan dosis, tidak menafsirkan hasil laboratorium, dan selalu menyediakan opsi eskalasi kepada petugas/kader.

### E.2 Definisi chatbot yang disarankan

Bukan **chatbot medis bebas** (open-domain), melainkan **asisten percakapan terbatas domain** (*domain-restricted, retrieval-grounded, safety-first*).

**Input:**
- teks atau suara;
- bahasa Indonesia atau Jawa;
- pemilihan bahasa manual (tombol "Jawa"/"Indonesia") atau deteksi otomatis dengan fallback manual;
- untuk suara: tombol *hold-to-talk*; jika pengenalan suara gagal/ragu, minta ulangi atau ketik.

**Output:**
- teks + audio playback (rekaman penutur asli atau TTS yang tervalidasi);
- sumber rujukan frasa (mis. "dari Kamus Waras");
- disclaimer "bukan diagnosis";
- tombol "hubungi kader/petugas" atau "ini gejala bahaya".

**Empat mode yang disarankan:**

| Mode | Pengguna | Input | Output | Batas |
|---|---|---|---|---|
| **1. Pahami Keluhan** (Jawa→Indonesia) | Kader/petugas/pasien | Keluhan Jawa: `mumet`, `kemeng`, `mriyang` | 2–4 kemungkinan makna + pertanyaan klarifikasi + istilah Indonesia | Tidak menyimpulkan diagnosis; menampilkan pilihan makna. |
| **2. Jelaskan Istilah** (Indonesia→Jawa) | Kader/pasien lansia | Istilah penyakit/obat: hipertensi, diabetes, dosis? | Penjelasan sederhana, padanan Jawa, register krama untuk lansia, audio | Untuk dosis/obat hanya menampilkan "tanyakan petugas"; tidak menghitung dosis. |
| **3. Latihan Kader** (role-play) | Kader | Simulasi pasien lansia | Pertanyaan latihan + umpan balik | Bukan pengganti pelatihan; hanya alat bantu. |
| **4. Red Flag/Eskalasi** | Semua | Gejala bahaya: nyeri dada, sesak, pingsan, kejang, perdarahan | Instruksi segera hubungi petugas/fasilitas kesehatan | **Tidak dijawab dengan LLM bebas**; langsung eskalasi. |

**Batasan mutlak:**
- tidak mendiagnosis;
- tidak memberi dosis obat atau mengubah resep;
- tidak menafsirkan hasil laboratorium;
- tidak menjanjikan kesembuhan;
- tidak meminta/menyimpan identitas pasien pada chat;
- tidak menyimpan audio tanpa consent;
- tidak memberi jawaban di luar basis pengetahuan tervalidasi.

### E.3 Arsitektur teknis yang realistis untuk 5 bulan

```
[Pengguna: kader/pasien lansia]
   │ teks / suara (Jawa/Indonesia)
   ▼
[Frontend PWA/Android: tombol besar, hold-to-talk, pilih bahasa]
   │
   ▼
[Backend API: Python FastAPI]
   ├─ ASR (Whisper / model ASR Jawa–Indonesia)
   ├─ Normalisasi teks + deteksi bahasa
   ├─ Intent classifier + rule engine
   ├─ Retriever (BM25 + embedding) atas korpus tervalidasi
   ├─ LLM opsional (hanya jika online) dengan konteks hasil retrieval
   ├─ Safety filter: red flag, dosis, diagnosis, data pribadi
   ├─ Template jawaban / audio playback / TTS
   └─ Log anonim → dashboard evaluasi
```

**Frontend:**
- PWA dulu (lebih cepat dari Android native; bisa di-install; cache offline);
- tombol besar, kontras tinggi, audio, piktogram;
- mode kader (input cepat) dan mode pasien lansia (audio lebih dominan);
- tanpa login berbelit; jika perlu, kode sesi anonim.

**Backend dan data:**
- FastAPI/Python; SQLite (lokal) atau Postgres;
- file audio tersimpan lokal;
- hindari menyimpan data pribadi; gunakan ID anonim untuk log;
- jika memakai LLM API: hanya teks yang sudah de-identifikasi, dengan izin/etika; idealnya model open-source di server kampus.

**ASR:**
- baseline: Whisper (large-v3 jika ada GPU/cloud; small/medium untuk CPU) atau model ASR Jawa yang tersedia;
- fine-tuning hanya setelah baseline diukur; jangan langsung menjanjikan fine-tuning;
- uji pada suara lansia, logat Blitar, suara bising posyandu, dan campur kode;
- gunakan skor keyakinan; jika rendah → minta ulangi/ketik;
- untuk 5 bulan, **voice input sebaiknya dibatasi pada frasa kesehatan umum** dan dikonfirmasi, bukan percakapan bebas tanpa batas.

**NLP/chatbot:**
- intent: 5–8 kelas (tanya istilah, keluhan, edukasi, red flag, eskalasi, di luar domain);
- retrieval: BM25/embedding atas 100–150 entri tervalidasi;
- jika skor retrieval rendah → tanya klarifikasi atau eskalasi, jangan mengarang;
- LLM hanya opsional: prompt dibatasi pada konteks retrieval, suhu rendah, output template, tanpa diagnosis;
- untuk konten berisiko tinggi, gunakan **template deterministik**, bukan generasi bebas;
- evaluasi faithfulness/hallucination (mis. RAGAS; Es et al., 2024).

**Audio/TTS:**
- untuk frasa tetap: rekaman penutur asli (paling aman, jelas, dan sopan);
- untuk teks dinamis: TTS bahasa Indonesia;
- TTS bahasa Jawa hanya jika sudah diuji pelafalan dan register-nya; jangan andalkan TTS Jawa untuk instruksi penting tanpa validasi;
- audio playback adalah nilai tambah untuk lansia dengan literasi rendah.

**Offline-first:**
- mode offline: kamus + frasa + audio + template;
- mode online: ASR bebas + LLM opsional;
- jika internet putus, chatbot tetap menjawab dari basis pengetahuan lokal;
- jelaskan arsitektur hybrid ini di proposal.

**Keamanan data:**
- consent untuk rekaman/uji coba;
- enkripsi penyimpanan; akses terbatas; retensi jelas;
- UU PDP, Permenkes 24/2022, WHO ethics;
- jangan menyimpan nama, NIK, alamat, atau data kesehatan pribadi di chat.

### E.4 Scope MVP: wajib, sebaiknya, ditunda

| Prioritas | Fitur |
|---|---|
| **Wajib (MVP)** | 100–150 entri/frasa tervalidasi; chatbot teks dua bahasa; input suara untuk 30–50 frasa umum dua bahasa dengan konfirmasi; audio playback; 4 mode; safety filter/red flag; admin update kamus; log anonim; dashboard sederhana. |
| **Sebaiknya** | ASR suara bebas untuk kalimat umum; role-play kader; ekspor CSV/PDF; mode offline penuh; TTS Indonesia. |
| **Boleh ditunda** | ASR bebas untuk lansia bising; TTS Jawa penuh; multi-turn open-domain; LLM on-device; 718 bahasa. |
| **Tidak boleh** | Diagnosis, dosis obat, interpretasi lab, pengganti tenaga kesehatan, klaim kesembuhan, penyimpanan data pasien tanpa consent. |

**Target internal (bukan janji):**
- retrieval hit@1 ≥90% pada korpus uji;
- intent accuracy ≥90%;
- critical safety error = 0 pada test set;
- WER frasa terbatas ≤15–20% (diuji pada 10–20 pengguna sasaran);
- task success ≥85%; SUS ≥70;
- waktu respons <2–3 detik untuk teks; voice <5 detik (jika online).

Jika target suara tidak tercapai, **fallback ke teks + audio** dan jadikan suara sebagai fitur opsional. Ini lebih aman daripada memaksakan fitur yang belum matang.

### E.5 Data yang harus disiapkan

- 100–150 entri kamus/frasa (prioritas: keluhan umum, hipertensi, diabetes, red flags, instruksi obat umum);
- 20–30 alur dialog (skenario tanya jawab kader/pasien);
- 50–100 rekaman audio penutur asli (2–3 penutur; termasuk lansia);
- 10–20 pengguna uji (kader dan lansia) untuk uji usability/ASR;
- label register (ngoko/krama/krama inggil), variasi dialek, dan status validasi;
- daftar pertanyaan klarifikasi untuk istilah ambigu;
- daftar red flags dan aturan eskalasi.

**Struktur data minimal:**

`id, kategori, istilah_jawa, padanan_indonesia, variasi, register, audio, definisi_sederhana, pertanyaan_klarifikasi, red_flag, sumber, status_validasi, validator, tanggal`

### E.6 Evaluasi: teknis + program

**Teknis:**
- ASR: WER/CER per bahasa, kelompok usia, kondisi bising, dan campur kode;
- NLP: intent accuracy, retrieval recall@k, jawaban benar menurut klinisi, critical error rate, hallucination rate;
- usability: SUS/UMUX, task success, waktu, jumlah klarifikasi, tingkat pengulangan;
- audio: kejelasan, pemahaman lansia.

**Program (wajib untuk PKM-PM):**
- pengetahuan dan self-efficacy kader (pre-post);
- pemahaman pasien (teach-back);
- kepuasan pasien/kader;
- jumlah eskalasi yang berhasil;
- penggunaan media di posyandu;
- FGD dan observasi;
- keberlanjutan (kader champion, SOP, jadwal monitoring).

**Desain evaluasi:** pre-post, log penggunaan anonim, FGD, wawancara, observasi; jika memungkinkan bandingkan dengan posyandu kontrol. Jangan hanya melaporkan "chatbot banyak dipakai"; tunjukkan **pemahaman pasien meningkat**.

### E.7 Rencana 5 bulan

| Bulan | Fokus | Milestone |
|---|---|---|
| 1 | Kebutuhan, korpus, safety rules, arsitektur, uji baseline ASR, etik, co-design | Data dictionary; 100–150 entri; protokol etik; baseline WER |
| 2 | Bangun chatbot teks + retrieval + template; rekam audio; integrasi ASR; admin | MVP teks berjalan; 30–50 frasa suara; uji internal |
| 3 | Uji usability kader/lansia; perbaikan; pelatihan kader; mulai pendampingan | Laporan uji; kader terlatih; log awal |
| 4 | Implementasi dan pendampingan; kumpulkan data program; perbaikan | Data pre-post, teach-back, FGD; versi stabil |
| 5 | Evaluasi akhir, analisis, dokumentasi, video, serah terima | Laporan; Buku Pedoman; SOP; video demo; artikel/poster |

**Catatan:** jika ASR belum memadai pada bulan 3, luncurkan versi teks + audio terlebih dahulu; suara menjadi fitur opsional. Jangan menunda program hanya karena mengejar fitur suara.

### E.8 Pembagian tugas tim (indikatif)

| Peran | Tugas |
|---|---|
| **IT (Anda)** | Arsitektur, backend, retrieval, integrasi ASR, safety filter, log/dashboard, keamanan data, dokumentasi teknis |
| **DKV** | UI ramah lansia, piktogram, audio/visual, poster, video, media sosial |
| **Biomedik/klinisi** | Validasi konten, red flags, review jawaban, keselamatan klinis, pelatihan |
| **Teknik Elektro** | Perangkat/audio offline, daya, konektivitas, uji lapangan |
| **Ketua/anggota lain** | Mitra, jadwal, pelatihan, FGD, pengumpulan data lapangan |
| **Semua anggota** | Turun lapangan, dokumentasi, refleksi |

### E.9 Risiko dan mitigasi

| Risiko | Mitigasi |
|---|---|
| ASR lansia/logat/bising buruk | Batasi frasa, minta konfirmasi, fallback teks, uji pengguna sasaran |
| LLM halusinasi | Retrieval-only, template, guardrail, review klinisi, tanpa diagnosis |
| Data pribadi bocor | Consent, anonim, enkripsi, retensi, akses terbatas |
| Literasi digital rendah | Tombol besar, audio, piktogram, didampingi kader |
| Internet/power tidak stabil | Offline-first, PWA cache, mode terbatas |
| Scope creep | Patuhi MVP; tunda fitur lanjutan |
| Waktu habis | Mulai korpus dan etik di bulan 1; bangun setelah konten siap |

### E.10 Referensi tambahan untuk addendum

72. Radford, A., Kim, J. W., Xu, T., Brockman, G., McLeavey, C., & Sutskever, I. (2023). Robust speech recognition via large-scale weak supervision. In *Proceedings of the 40th International Conference on Machine Learning (ICML)*. arXiv:2212.04356. https://arxiv.org/abs/2212.04356
73. Lewis, P., et al. (2020). Retrieval-augmented generation for knowledge-intensive NLP tasks. In *Advances in Neural Information Processing Systems 33 (NeurIPS 2020)*. https://arxiv.org/abs/2005.11401
74. Es, S., James, J., Espinosa-Anke, L., & Schockaert, S. (2024). RAGAS: Automated evaluation of retrieval augmented generation. In *Proceedings of EACL 2024: System Demonstrations* (pp. 150–158). https://aclanthology.org/2024.eacl-demo.16

---

## Lampiran F. Opsi Bahasa Madura sebagai Pengganti Bahasa Jawa (WARAS)

**Pertanyaan:** tim mempertimbangkan mengganti bahasa Jawa dengan bahasa Madura. Apakah ini memperkuat atau melemahkan ide?

**Jawaban singkat:** **Bisa memperkuat kebaruan, tetapi hanya jika ada mitra nyata di wilayah penutur Madura, penutur asli untuk validasi, dan kesediaan membatasi fitur suara.** Jangan mengganti bahasa di judul tanpa mengganti mitra, lokasi, data baseline, dan validator. Jika mitra tetap di Blitar/Jawa, mengganti ke Madura tidak koheren.

### F.1 Perbandingan Jawa vs Madura untuk WARAS

| Aspek | Bahasa Jawa | Bahasa Madura |
|---|---|---|
| Jumlah penutur | ±68,2 juta (NusaWrites) | ±7,79 juta |
| Sumber teks/paralel | NusaX, NusaWrites, banyak studi MT/LLM; domain umum | NusaX, NusaWrites; INMAD (±23.086 baris / 11.548 pasangan); Komodo-7B mendukung Madura |
| Ketersediaan ASR | Whisper mendukung Jawa (`jw`); ada korpus/riset ASR Jawa | **Whisper tidak mendukung Madura**, tetapi Meta MMS (`mad`) dan Omnilingual ASR (`mad_Latn`) mencakup Madura; benchmark NusaASR tidak mencakup Madura; data tutur Madura jauh lebih langka |
| Tingkat tutur | Ngoko, Krama, Krama Alus/Inggil | Enjâ'-iyâ, Engghi-enten, Engghi-bhunten |
| Kebaruan/ruang kosong | Sudah ramai: KKJ 2012, banyak studi MT/ASR, Norjemah Pihtar | **Lebih Kosong**: belum ada korpus klinis Madura, ASR/terjemahan klinis sangat minim |
| Mitra/lokasi | Blitar (sudah ada di draft) | Harus mitra di Bangkalan/Sampang/Pamekasan/Sumenep (atau komunitas Madura yang relevan) |
| Risiko teknis chatbot suara | Sedang (masih sulit untuk lansia/bising, tetapi ada model) | **Tinggi** (harus membangun data/model ASR Madura; jangan janjikan suara bebas) |
| Nilai PIMNAS-PM | Kuat jika program & dampak jelas | Kuat jika mitra/penutur asli ada; lebih unik dan berpihak pada bahasa kurang terwakili |
| Rekomendasi | Aman, lebih siap dieksekusi | Strategis, lebih berani; hanya dengan syarat ketat |

### F.2 Fakta kunci yang harus diperhitungkan

1. **Whisper tidak memuat bahasa Madura dalam daftar bahasanya.** Daftar tokenizer Whisper memuat `jw` (Javanese) dan `id`/`su`, tetapi tidak ada kode untuk Madura. Namun, ada model ASR multilingual yang mencakup Madura: **Meta MMS** (`facebook/mms-1b-all`, adapter `mad`, mendukung ASR/TTS/LID) dan **Meta Omnilingual ASR** (`mad_Latn`, 1.600+ bahasa). Keduanya dapat dijadikan baseline, tetapi belum tentu akurat untuk tutur spontan lansia, logat lokal, suara bising, dan istilah klinis; perlu diuji dan mungkin diadaptasi. Jadi bukan "tidak ada model", melainkan "belum ada model yang tervalidasi untuk domain klinis".
2. **Riset ASR Madura masih sangat terbatas.** Benchmark NusaASR (NusaCrowd) mencakup 8 bahasa, tidak termasuk Madura; korpus tutur Madura yang terbuka jauh lebih sedikit daripada Jawa.
3. **Sumber teks Madura sudah ada, tetapi belum klinis.** NusaX/NusaWrites menyediakan data paralel umum; INMAD (Maulana et al., 2025) menyediakan ±23.086 baris/11.548 pasangan paralel, tetapi **hanya register `engghi-enten`** dan bukan domain kesehatan. Komodo-7B mendukung Madura untuk teks, tetapi bukan jaminan keamanan klinis.
4. **Madura juga memiliki tingkat tutur.** Enjâ'-iyâ (akrab/kasar), Engghi-enten (tengah), Engghi-bhunten (halus/hormat). Masalah register tidak hilang; justru bisa menjadi nilai program (pelestarian bahasa dan kesantunan) sekaligus risiko salah tutur.
5. **Lokasi dan mitra menentukan segalanya.** Jika tim berbasis di Jawa Timur, wilayah Madura relatif terjangkau (Bangkalan dekat Suramadu; Sampang/Pamekasan/Sumenep lebih jauh, perhatikan batas 200 km). Mitra posyandu/puskesmas harus benar-benar di wilayah penutur Madura.

### F.3 Kondisi wajib sebelum memilih Madura

- [ ] Ada **mitra posyandu lansia/puskesmas** di kabupaten Madura (surat kesediaan).
- [ ] Ada **2–3 penutur asli Madura** (idealnya lintas usia, dan paham tingkat tutur) yang bersedia menjadi validator.
- [ ] Ada **kader/petugas** yang bersedia terlibat pelatihan dan uji coba.
- [ ] Tim mampu melakukan **kerja lapangan** di lokasi (jarak, waktu, biaya).
- [ ] Tim menerima bahwa **input suara dibatasi** (frasa umum + konfirmasi) dan prioritas utama adalah teks + audio playback.
- [ ] Bersedia menyusun **korpus klinis 100–150 frasa** dan **20–30 alur dialog** bersama penutur asli/klinisi.

Jika minimal 4 dari 6 tidak terpenuhi, **tetap di bahasa Jawa** atau tunda pergantian bahasa.

### F.4 Jika memilih Madura: apa yang berubah

**Judul (18 kata, tanpa akronim):**

> **Pemberdayaan Kader Posyandu Lansia melalui Media Dwibahasa dan Penerjemah Digital untuk Komunikasi Kesehatan Bahasa Madura di Kabupaten [Bangkalan/Sampang/Pamekasan/Sumenep]**

Alternatif:

> **Penguatan Komunikasi Kesehatan Lintas Bahasa melalui Pelatihan Kader dan Media Penerjemah Bahasa Madura di Posyandu Lansia Kabupaten Sampang**

> **Pendampingan Kader Posyandu Lansia untuk Meningkatkan Pemahaman Istilah Kesehatan Pasien Berbahasa Madura di Kabupaten Pamekasan**

**Nama program:** jangan pakai "WARAS" (bernuansa Jawa); gunakan nama netral seperti **"Posyandu Ramah Bahasa"** atau nama lokal yang sudah divalidasi penutur asli.

**Perubahan teknis chatbot:**
- **Teks dua bahasa:** tetap layak; gunakan retrieval + template + korpus tervalidasi; LLM teks opsional (Komodo-7B atau LLM lain) dengan RAG.
- **Input suara Indonesia:** relatif aman (Whisper mendukung Indonesia).
- **Input suara Madura:** **jangan dijanjikan bebas**; gunakan Meta MMS (`mad`) atau Omnilingual ASR (`mad_Latn`) sebagai baseline, uji WER pada penutur sasaran, lalu batasi ke frasa umum dengan validasi; sediakan fallback teks.
- **Audio jawaban:** rekaman penutur asli untuk frasa tetap; TTS Indonesia untuk teks dinamis; TTS Madura hanya jika sudah diuji.
- **Data:** 100–150 istilah/frasa klinis Madura, label register, audio, pertanyaan klarifikasi; validator penutur asli + klinisi.
- **Evaluasi:** sama seperti addendum E, ditambah uji pemahaman istilah dan kesantunan register oleh penutur asli.

**Risiko tambahan:** data tutur Madura langka; kesadaran tingkat tutur dapat menurun; perlu waktu merekrut validator; klaim "pertama" tetap harus hati-hati. Peluang: kebaruan lebih tinggi, relevansi equity lebih kuat, dan cerita program lebih khas.

### F.5 Rekomendasi keputusan

- **Pilih Jawa** jika: mitra sudah di Blitar, tim tidak memiliki penutur asli Madura, dan target utama adalah eksekusi 5 bulan yang realistis.
- **Pilih Madura** jika: ada mitra nyata di Madura, penutur asli tersedia, dan tim siap dengan **teks-first + audio playback**; voice Madura hanya eksperimen terbatas.
- **Jangan menggabungkan Jawa dan Madura sekaligus** dalam 5 bulan; scope akan melebar dan validasi melemah.

### F.6 Referensi tambahan

75. Maulana, F. I., Heryadi, Y., Kusuma, G. P., & Budiharto, W. (2025). Data augmentation English–Indonesia–Madurese parallel corpus dataset using neural machine translation. *Data in Brief, 62*, 112046. https://doi.org/10.1016/j.dib.2025.112046
76. Davies, W. D. (2010). *A Grammar of Madurese*. De Gruyter Mouton.
77. NusaCrowd / Cahyawijaya, S., et al. (2023). NusaCrowd: Open source initiative for Indonesian NLP resources. In *Findings of ACL 2023*. https://aclanthology.org/2023.findings-acl.868/
78. OpenAI. (2024). *Whisper tokenizer language list* [Source code]. https://github.com/openai/whisper/blob/main/whisper/tokenizer.py
79. Linguistik, Terjemahan, Sastra (LINGTERSA). (2023). *Ondhâgga Bâsa, levels of speech in Madurese: Sociolinguistic studies in language variations*. https://talenta.usu.ac.id/lingtersa/article/view/10765
80. Meta AI. (2024). *Scaling speech technology to 1,000+ languages* (MMS). *Journal of Machine Learning Research, 25*. https://www.jmlr.org/papers/volume25/23-1318/23-1318.pdf
81. Meta AI. (2025). *Omnilingual ASR: Advancing automatic speech recognition for 1,600+ languages*. https://ai.meta.com/blog/omnilingual-asr-advancing-automatic-speech-recognition
82. Facebook Research. (2024). *facebook/mms-1b-all* [Model card]. https://huggingface.co/facebook/mms-1b-all



