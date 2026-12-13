# Analisis Ide PKM-PM
## Asisten Virtual Penerjemah Bahasa Daerah Berbasis LLM-RAG untuk Puskesmas

**Diposisikan sebagai:** Program pemberdayaan komunikasi kesehatan inklusif (“Puskesmas Ramah Bahasa”) dengan media bilingual dan asisten penerjemah digital sebagai alat bantu.

**Target skema:** PKM-PM (Pengabdian kepada Masyarakat)
**Fokus:** penelitian terdahulu, research gap, referensi judul PIMNAS 37–39, dan desain program pengabdian
**Tanggal analisis:** 14 Desember 2026
**Catatan:** PIMNAS 39 (Undip, 2–7 November 2026) sudah selesai. Jika ide ini diarahkan ke kompetisi berikutnya, sasaran paling realistis adalah siklus PKM 2027/PIMNAS 40. Ketentuan resmi tetap mengikuti panduan PKM/PIMNAS yang berlaku.

---

## 0. Ringkasan Eksekutif

**Verdict:** ide ini **lebih cocok untuk PKM-PM daripada PKM-KC**, tetapi hanya jika diposisikan sebagai **program pemberdayaan komunikasi kesehatan**, bukan sebagai proposal pembuatan aplikasi.

Perbedaan paling penting:

> Di PKM-KC, aplikasi adalah **produk utama**. Di PKM-PM, aplikasi hanyalah **media/alat bantu**; produk utamanya adalah **program pemberdayaan** yang meningkatkan kapasitas mitra, partisipasi masyarakat, dan keberlanjutan layanan.

Artinya, proposal harus menjawab:

1. **Siapa mitranya** dan apa masalah prioritas yang mereka hadapi?
2. **Apa program pemberdayaannya** — pelatihan, pendampingan, penguatan kader, SOP, media komunikasi?
3. **Bagaimana partisipasi masyarakat** dalam merancang, menjalankan, dan menjaga program?
4. **Apa bukti dampak** yang terukur — pemahaman pasien, kualitas komunikasi, kepuasan, kemampuan kader?
5. **Bagaimana keberlanjutan** setelah mahasiswa selesai?

Asisten penerjemah LLM-RAG tetap bisa menjadi **nilai tambah dan pembeda**, tetapi ia harus tunduk pada tujuan pengabdian: membantu petugas dan kader berkomunikasi lebih baik dengan pasien penutur bahasa daerah.

**Rekomendasi posisi:**

> **“Puskesmas Ramah Bahasa”: program pemberdayaan petugas dan kader puskesmas dalam komunikasi kesehatan inklusif, didukung media bilingual dan asisten penerjemah digital berbasis LLM-RAG.**

**Skor kelayakan ringkas (1–5; semakin tinggi semakin baik):**

| Aspek | Skor | Alasan |
|---|---:|---|
| Dampak sosial | 5 | Hambatan bahasa di layanan primer nyata dan berdampak pada pemahaman pasien |
| Kesesuaian PKM-PM | 5 | Ada mitra nonkomersial, masalah komunitas, program pemberdayaan, dan keberlanjutan |
| Partisipasi mitra | 4 | Puskesmas dan kader bisa dilibatkan; pasien perlu pendekatan etis |
| Kebaruan | 4 | Interseksi bahasa daerah + komunikasi klinis + LLM-RAG + pemberdayaan belum banyak |
| Kelayakan teknis | 3 | Aplikasi bisa disederhanakan; data bahasa dan ASR tetap menantang |
| Ketersediaan data | 2–3 | Belum ada korpus klinis paralel; harus dibangun bersama mitra |
| Risiko etik | 2 | Skor rendah = risiko tinggi; kesalahan medis, privasi, dan bias bahasa |
| Potensi publikasi | 4 | Health communication, community health, MT low-resource, HCI |
| Keberlanjutan | 4 | Buku pedoman, kader champion, SOP, dan aplikasi offline bisa diwariskan |

**Syarat wajib sebelum lanjut:**

1. Mitra puskesmas dengan masalah bahasa yang jelas dan surat kesediaan.
2. Minimal satu kelompok masyarakat (posyandu, PKK, karang taruna, atau komunitas pasien) yang bersedia terlibat.
3. Minimal dua penutur asli bahasa daerah dan satu klinisi sebagai validator.
4. Rencana etik, consent, dan perlindungan data yang jelas.
5. Komitmen mitra untuk melanjutkan program setelah pendampingan selesai.

Tanpa lima hal ini, ide sebaiknya tidak diajukan sebagai PKM-PM.

---

## 1. Mengapa PKM-PM, dan Apa Konsekuensinya?

### 1.1 Hakikat PKM-PM

PKM-PM bertujuan menumbuhkan empati mahasiswa terhadap persoalan masyarakat melalui penerapan IPTEK yang menjadi solusi tepat bagi masalah atau kebutuhan masyarakat **yang tidak berorientasi laba** (Simbelmawa, 2026a). Ciri utamanya:

- Ada **mitra nonkomersial** dan masalah prioritas yang disepakati.
- Ada **program pemberdayaan**: pelatihan, pendampingan, penguatan kapasitas, atau perubahan perilaku.
- Ada **partisipasi masyarakat**, bukan sekadar intervensi satu arah.
- Ada **luaran wajib** berupa **Buku Pedoman Mitra**, laporan kemajuan/akhir, dan akun media sosial; artikel dan poster diperlukan jika lolos PIMNAS.
- Ada **keberlanjutan** setelah mahasiswa selesai.

Menurut Panduan PKM-PM 2026, judul dibatasi maksimum 20 kata, tidak boleh menggunakan akronim atau singkatan yang tidak baku, dan harus menonjolkan kata kunci kegiatan serta hasil utamanya (Simbelmawa, 2026a). Pelaksanaan dilakukan secara luring di lokasi mitra, dengan jarak maksimum 200 km dari kampus.

### 1.2 Konsekuensi untuk ide ini

Jika ide ini diajukan sebagai PKM-PM, maka:

| Elemen | Jika PKM-KC | Jika PKM-PM |
|---|---|---|
| Produk utama | Aplikasi/prototipe | Program pemberdayaan |
| Peran aplikasi | Produk yang dinilai | Media/alat bantu |
| Mitra | Pengguna/validator | Mitra nonkomersial yang berdaya |
| Luaran wajib | Prototipe (artikel jika lolos PIMNAS) | Buku Pedoman Mitra (artikel jika lolos PIMNAS) |
| Evaluasi | Akurasi, fungsionalitas, usability | Pengetahuan, perilaku, partisipasi, dampak, keberlanjutan |
| Risiko utama | Teknologi tidak selesai | Program tidak berdampak/berkelanjutan |

**Implikasi:** jangan menulis proposal yang 80% berisi arsitektur model dan 20% kegiatan masyarakat. Sebaliknya, buat proposal yang **70% program pemberdayaan** dan **30% teknologi sebagai pendukung**.

### 1.3 Posisi yang disarankan

> **Program:** “Puskesmas Ramah Bahasa” — penguatan komunikasi kesehatan inklusif bagi pasien penutur bahasa daerah.
>
> **Komponen:**
> 1. Diagnosis komunikasi dan pemetaan bahasa.
> 2. Pelatihan petugas puskesmas dan kader dalam komunikasi terapeutik lintas bahasa, teach-back, dan penggunaan media bilingual.
> 3. Pengembangan **Buku Pedoman Mitra** berisi frasa anamnesis/instruksi tervalidasi, SOP komunikasi, dan modul pelatihan.
> 4. Pengembangan **asisten penerjemah digital sederhana** berbasis LLM-RAG sebagai alat bantu, bukan pengganti petugas.
> 5. Edukasi pasien/komunitas dan penguatan kader sebagai “jembatan bahasa”.
> 6. Serah terima, SOP, dan rencana keberlanjutan.

Dengan posisi ini, aplikasi tetap ada, tetapi tidak menutupi tujuan pengabdian.

---

## 2. Latar Belakang dan Rumusan Masalah

### 2.1 Konteks kebahasaan Indonesia

Indonesia memiliki **718 bahasa daerah** yang telah dipetakan Badan Bahasa, dan **694 bahasa** di antaranya digunakan sehari-hari menurut Long Form SP2020 (Badan Bahasa, 2022; BPS, 2024). Data BPS menunjukkan **74,77% penduduk usia 5 tahun ke atas menggunakan bahasa daerah di lingkungan keluarga**, dan **72,78% di lingkungan tetangga/masyarakat** (BPS, 2024). Bahasa daerah bukan fenomena marginal; ia adalah bahasa utama komunikasi bagi sebagian besar masyarakat, terutama kelompok usia lanjut dan masyarakat di daerah.

Pada saat yang sama, tenaga kesehatan di puskesmas sering berasal dari luar wilayah. Terjadi **language discordance**: petugas berbicara Indonesia, pasien berbicara bahasa daerah, atau keduanya bercampur. Studi fenomenologi terhadap 22 perawat di wilayah perifer dan perbatasan Indonesia menemukan empat tema utama: kesulitan berkomunikasi, distres emosional, konflik dan kesalahpahaman, serta kurangnya dukungan pengembangan kompetensi (Tage et al., 2021). Studi di Puskesmas Hantakan, Kalimantan Selatan, menemukan hambatan bahasa dan persepsi antara staf puskesmas dan pasien suku Banjar (Dewi et al., 2025). Studi di Makassar menunjukkan pasien penutur Bugis/Makassar memahami instruksi medis jauh lebih rendah daripada pasien dominan Indonesia, dan intervensi media bilingual meningkatkan pemahaman secara signifikan (Natsir et al., 2026).

### 2.2 Mengapa puskesmas dan masyarakat?

Puskesmas adalah pintu masuk pertama layanan kesehatan. Di sana terjadi komunikasi berulang: anamnesis, pemeriksaan, penjelasan diagnosis, instruksi obat, edukasi gizi, rujukan, dan informed consent. Kesalahan komunikasi di titik ini dapat menyebabkan:

- anamnesis tidak lengkap atau keliru;
- diagnosis dan tindakan yang tidak tepat;
- ketidakpatuhan minum obat;
- pasien tidak memahami tanda bahaya (red flags);
- ketidakpercayaan pada tenaga kesehatan;
- biaya tambahan akibat kunjungan ulang atau rujukan yang tidak perlu.

Bukti global menunjukkan bahwa hambatan bahasa berhubungan dengan hasil klinis yang lebih buruk (Divi et al., 2007), dan bahwa penggunaan interpreter profesional meningkatkan kualitas serta kepuasan pasien (Karliner et al., 2007). Namun di Indonesia, akses ke interpreter bahasa daerah di puskesmas tidak merata, dan solusi yang ada masih bersifat statis: leaflet bilingual, papan komunikasi, atau pelatihan bahasa Inggris untuk pasien asing (Zoraya & Azhar, 2024). Belum ada program pemberdayaan yang **sistematis, partisipatif, dan didukung teknologi** untuk komunikasi bahasa daerah di layanan primer.

### 2.3 Mengapa PKM-PM relevan?

PKM-PM menuntut mahasiswa bekerja bersama masyarakat, bukan hanya membuat produk. Ini cocok dengan masalah komunikasi kesehatan karena:

1. **Masalahnya bersifat sosial, bukan hanya teknis.** Solusi tidak cukup dengan aplikasi; perlu pelatihan, perubahan SOP, dan kepercayaan pasien.
2. **Mitra puskesmas adalah nonkomersial.** Mereka punya kebutuhan nyata, tetapi terbatas sumber daya.
3. **Masyarakat perlu dilibatkan.** Pasien, kader, dan keluarga adalah pengguna akhir yang harus dilibatkan dalam desain.
4. **Keberlanjutan bisa diukur.** Kader bisa dilatih, SOP bisa diadopsi, buku pedoman bisa digunakan ulang.

### 2.4 Rumusan masalah

1. **RM1:** Bagaimana merancang program pemberdayaan komunikasi kesehatan lintas bahasa di puskesmas yang melibatkan petugas, kader, dan pasien?
2. **RM2:** Bagaimana media bilingual dan asisten penerjemah digital berbasis LLM-RAG dapat meningkatkan pemahaman pasien dan kualitas komunikasi petugas?
3. **RM3:** Bagaimana partisipasi dan kepemilikan mitra dapat dijaga agar program berlanjut setelah pendampingan?
4. **RM4:** Apa risiko etik, bias, dan kegagalan yang harus dimitigasi dalam penggunaan teknologi terjemahan di layanan kesehatan?

**Hipotesis kerja:**

- **H1:** Setelah pelatihan dan pendampingan, pengetahuan dan self-efficacy petugas/kader dalam komunikasi lintas bahasa meningkat.
- **H2:** Penggunaan media bilingual (buku + aplikasi) meningkatkan pemahaman pasien (teach-back) dan kepuasan pasien.
- **H3:** Keterlibatan kader sebagai “jembatan bahasa” meningkatkan jangkauan dan keberlanjutan program.

---

## 3. State of the Art

### 3.1 LLM dan RAG

RAG diperkenalkan oleh Lewis et al. (2020) sebagai cara menggabungkan model generatif dengan basis pengetahuan eksternal. Pada terjemahan, RAG dapat berupa **retrieval contoh paralel** (translation memory), **retrieval istilah** (glosarium), atau **retrieval pengetahuan** (materi edukasi). RAG bukan jaminan bebas halusinasi: kualitas retrieval, relevansi konteks, dan faithfulness output tetap harus dievaluasi (Es et al., 2024).

Untuk program pengabdian, RAG punya dua peran:

1. **RAG terjemahan:** mengambil pasangan kalimat Indonesia–bahasa daerah yang mirip untuk memandu model menghasilkan terjemahan yang konsisten.
2. **RAG pengetahuan:** mengambil materi edukasi/klinis yang disetujui untuk menghasilkan jawaban yang grounded, bukan mengarang.

Kombinasi keduanya adalah desain yang lebih kuat daripada “LLM + vector database” generik.

### 3.2 NLP bahasa daerah Indonesia

Riset NLP bahasa daerah Indonesia sudah berkembang, tetapi belum merata:

- **NusaX** menyediakan korpus paralel untuk 10 bahasa daerah (Aceh, Bali, Banjar, Bugis, Madura, Minang, Jawa, Ngaju, Sunda, Toba Batak) dan menjadi benchmark penting (Winata et al., 2023).
- **NusaWrites** menambahkan 12 bahasa dan menunjukkan bahwa korpus yang ditulis penutur asli lebih kaya secara leksikal dan kultural daripada hasil scraping (Cahyawijaya et al., 2023).
- **Komodo-7B** dan **SEA-LION** menunjukkan peningkatan dukungan LLM untuk bahasa Indonesia dan Asia Tenggara (Owen et al., 2024; Ng et al., 2025).
- **NusaMT-7B** menunjukkan fine-tuning LLM dapat mengungguli NMT pada arah terjemahan ke Bali dan Minangkabau, tetapi masih tertinggal pada arah ke bahasa beresource tinggi (Tan & Zhu, 2024).
- Studi register Jawa menunjukkan bahwa model masih kesulitan membedakan **Ngoko, Krama, dan Krama Alus**; fine-tuning membantu, tetapi inkonsistensi tetap ada (Prayoga et al., 2026).

**Implikasi:** untuk bahasa daerah yang relatif besar (Jawa, Sunda, Bugis, Makassar, Banjar, Minang), model dasar sudah tersedia. Untuk bahasa daerah kecil, data menjadi hambatan utama. Karena itu, pemilihan bahasa harus mempertimbangkan ketersediaan data, jumlah penutur, dan akses mitra.

### 3.3 RAG untuk terjemahan low-resource

Bukti terbaru menunjukkan RAG membantu, tetapi tidak ajaib:

- **Mambai (Timor-Leste):** penambahan kamus dan contoh kalimat yang di-retrieve meningkatkan BLEU hingga 21,2 pada materi manual, tetapi hanya 4,4 pada test set penutur asli. Ini menunjukkan **gap antara data benchmark dan bahasa nyata** (Merx et al., 2024).
- **Bengali dialek:** pipeline RAG berbasis pasangan kalimat menurunkan WER dari 76% ke 55% untuk dialek Chittagong; model kecil (Llama-3.1-8B) bisa mengalahkan model besar (GPT-OSS-120B) jika retrieval dirancang baik (Sami et al., 2025).
- **Dhao (Indonesia):** RAG + LLM post-editing memulihkan chrF++ dari 27,11 ke 35,21 pada domain shift; **volume konteks** lebih menentukan daripada algoritma retrieval (Setiawan et al., 2026).
- **Paiwan (Taiwan):** kombinasi kamus + RAG + LLM meningkatkan BLEU dari 1,7–4,4 menjadi 40,8–51,9, tetapi sangat bergantung pada cakupan kamus (Wang et al., 2026).

**Implikasi:** RAG paling berguna ketika ada **translation memory domain-spesifik** dan **glosarium**. Untuk puskesmas, ini berarti membangun korpus kalimat anamnesis/instruksi yang tervalidasi, bukan mengandalkan model umum.

### 3.4 Terjemahan medis dan keselamatan pasien

Bukti tentang terjemahan medis berbasis AI memberi peringatan penting:

- **BMJ Quality & Safety (2025):** pada 316 kalimat instruksi pulang, akurasi tingkat kalimat ≥90% untuk Spanyol/China, tetapi hanya 89%/80% untuk Rusia; pada tingkat set instruksi, 16–56% set mengandung setidaknya satu ketidakakuratan. Potensi bahaya ≤1% per kalimat, tetapi ≤6% per set instruksi (Khoong et al., 2025).
- **JAMA Network Open (2025):** AI tidak inferior untuk Spanyol, tetapi inferior untuk China, Somali, dan Vietnam; kesalahan berdampak klinis lebih tinggi pada bahasa yang kurang terwakili (Martos et al., 2025).
- **npj Digital Medicine (2025):** ChatGPT-4o bervariasi antar bahasa; **human-in-the-loop** (AI + post-editing linguis profesional) menyamai atau melampaui terjemahan profesional, lebih disukai, dan lebih cepat (7,1 vs 16,8 menit) (Brewster et al., 2025).
- **EMNLP (2025):** untuk Amharic dan Tigrinya, kesalahan MT paling sering terjadi pada terminologi medis, deskripsi prosedur, sinonim, bahasa figuratif, dan perbedaan urutan kata; intervensi pra-terjemahan tidak cukup jika model dasar buruk (Nigatu et al., 2025).

**Implikasi:** alat ini **tidak boleh** sepenuhnya otomatis untuk konten berisiko tinggi. Diperlukan mode “usulan terjemahan + konfirmasi petugas”, back-translation, dan eskalasi ke manusia.

### 3.5 ASR dan komunikasi lisan

Karena banyak pasien lansia atau berliterasi rendah, input suara penting. Namun ASR untuk bahasa daerah dan domain klinis masih lemah:

- **ASR Under the Stethoscope (2025):** WER Whisper pada Kannada mencapai 98,55%; model terbaik (Gemini) masih 35,01%. Model gagal pada code-mixing dan vernakular, dengan gap berdasarkan peran pembicara dan gender (Kumar et al., 2025).
- **npj Digital Medicine (2026):** Whisper/WhisperX lebih buruk pada penutur non-native; post-processing GPT-4o mengurangi error, tetapi tidak menghilangkan risiko (Fatapour et al., 2026).

**Implikasi:** jangan jadikan ASR terbuka sebagai satu-satunya jalur. Mulai dari **teks + audio playback**, atau ASR dengan konfirmasi petugas. Ini juga menjadi pembeda yang etis: alat tidak memaksa pasien berbicara ke mesin.

### 3.6 Hambatan bahasa di layanan kesehatan Indonesia

Studi-studi Indonesia yang relevan:

- **Tage et al. (2021):** 22 perawat, 3 wilayah perifer + 2 perbatasan; kesulitan bahasa menimbulkan distres emosional dan konflik.
- **Dewi et al. (2025):** 6 staf Puskesmas Hantakan; hambatan bahasa dan persepsi dalam pelayanan suku Banjar.
- **Natsir et al. (2026):** 40 istilah glosarium, 6 topik instruksi, 65 pasien; pemahaman kelompok intervensi naik 21,8 poin vs 5,5 poin (p<0,001).
- **Indriani (2025):** analisis percakapan di klinik nyeri RSUD Genteng Banyuwangi; dokter memakai repetition, strategic questioning, koreksi tuturan, dan adaptasi bahasa untuk mengatasi hambatan verbal/nonverbal.
- **Kreienbrinck et al. (2025):** scoping review 16 alat teknologi; tantangan utama adalah akurasi terjemahan, aksesibilitas, dan learnability; evaluasi usability belum standar.

**Implikasi:** ada kebutuhan nyata, tetapi sejauh penelusuran kami belum ada program pemberdayaan yang menguji teknologi AI secara klinis di puskesmas Indonesia. Studi yang ada bersifat kualitatif, kecil, atau berbasis media cetak.

### 3.7 Pemberdayaan masyarakat dan komunikasi kesehatan

PKM-PM bukan sekadar intervensi; ia harus memberdayakan. Dua kerangka yang relevan:

1. **Asset-Based Community Development (ABCD):** masyarakat dilihat sebagai pemilik aset dan kapasitas, bukan objek yang deficit. Program harus memetakan aset (kader, posyandu, tradisi, bahasa daerah) dan menggunakannya sebagai basis solusi (Mathie & Cunningham, 2003).
2. **Community-Based Participatory Research (CBPR):** masyarakat terlibat dalam identifikasi masalah, perencanaan, pelaksanaan, dan evaluasi; tujuan akhirnya adalah kesehatan yang lebih adil (Wallerstein & Duran, 2010).

Untuk komunikasi kesehatan, metode **teach-back** penting: pasien diminta mengulang instruksi dengan kata sendiri untuk memastikan pemahaman, bukan hanya bertanya “sudah paham?” (Yen & Leasure, 2019). Ini bisa menjadi komponen inti program dan sekaligus metrik evaluasi.

**Implikasi:** program tidak boleh hanya “memberi aplikasi”. Harus ada pelatihan, pendampingan, dan bukti bahwa kapasitas mitra meningkat.

### 3.8 Etika dan regulasi

WHO (2021) menetapkan enam prinsip etika AI untuk kesehatan: melindungi otonomi, meningkatkan kesejahteraan dan keselamatan, transparansi, tanggung jawab, inklusivitas/equity, dan keberlanjutan. WHO (2023) menambahkan risiko spesifik model multimodal: privasi, bias, misinformation, otoritas epistemik, dan keamanan siber.

Di Indonesia, **UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi** mengklasifikasikan **data kesehatan** sebagai data pribadi spesifik (Pasal 4). **Permenkes No. 24 Tahun 2022** mewajibkan puskesmas menyelenggarakan rekam medis elektronik dengan prinsip keamanan dan kerahasiaan. Artinya, jika aplikasi merekam percakapan atau menyimpan ringkasan, desainnya harus comply: consent, minimisasi data, enkripsi, kontrol akses, dan retensi terbatas.

---

## 4. Penelitian Terdahulu

### 4.1 Tabel ringkasan

| Studi | Konteks | Metode | Temuan utama | Keterbatasan | Relevansi untuk PKM-PM |
|---|---|---|---|---|---|
| Winata et al. (2023), NusaX | 10 bahasa daerah Indonesia | Korpus paralel + benchmark | Korpus paralel pertama untuk 10 bahasa; MT masih tertinggal | Domain umum, bukan klinis | Basis data & benchmark |
| Cahyawijaya et al. (2023), NusaWrites | 12 bahasa daerah | Perbandingan scraping, terjemahan, penulisan | Korpus tulisan penutur asli lebih kaya dan kultural | Tidak ada domain klinis | Metode pembangunan korpus |
| Owen et al. (2024), Komodo-7B | 11 bahasa daerah | LLM 7B, continued pretraining | Mendukung 11 bahasa; mengalahkan beberapa model besar pada tugas tertentu | Domain umum; bukan medis | Model dasar yang mungkin dipakai |
| Tan & Zhu (2024), NusaMT-7B | Bali, Minangkabau | Fine-tuning LLM + data cleaning | Unggul pada arah ke bahasa daerah, tertinggal ke bahasa beresource tinggi | Terbatas pada 2 bahasa | Bukti fine-tuning |
| Prayoga et al. (2026) | Jawa Ngoko/Krama | Benchmark NLLB, M2M100, Gemini | Fine-tuning membantu; LLM instruksi unggul; register masih inkonsisten | Corpus ~4.000 pasangan; domain umum | Tantangan register |
| Merx et al. (2024), Mambai | Mambai–Inggris | Few-shot + RAG (kamus, kalimat) | BLEU 21,2 di manual vs 4,4 di test penutur asli | Gap benchmark vs realitas | Bukti RAG untuk LRL |
| Sami et al. (2025), Bengali | 6 dialek Bengali | Dua pipeline RAG | WER turun 76%→55% (Chittagong); model kecil bisa menang | Dialek, bukan klinis | Desain retrieval |
| Setiawan et al. (2026), Dhao | Dhao–Indonesia | NMT + LLM post-editing + RAG | chrF++ 27,11→35,21; volume konteks penting | Domain agama; bukan klinis | Bukti domain shift |
| Wang et al. (2026), Paiwan | Paiwan–Mandarin | Kamus + RAG + LLM | BLEU 1,7–4,4→40,8–51,9; bergantung kamus | 250 kalimat; domain terbatas | Hybrid dictionary-RAG |
| Khoong et al. (2025) | Instruksi pulang, 3 bahasa | GPT-4 vs Google Translate | Akurasi kalimat tinggi, tetapi error level set signifikan | Bahasa Eropa/China; bukan Indonesia | Peringatan keselamatan |
| Martos et al. (2025) | Instruksi pulang, 4 bahasa | AI vs penerjemah profesional | AI inferior untuk China, Somali, Vietnam | Setting RS anak AS | Bukti disparitas bahasa |
| Brewster et al. (2025) | 6 bahasa | ChatGPT-4o vs HITL vs profesional | HITL setara/lebih baik, lebih cepat | Fokus tertulis, bukan lisan | Desain human-in-the-loop |
| Nigatu et al. (2025) | Amharic, Tigrinya | Analisis error MT kesehatan | Error pada terminologi, prosedur, kiasan | Bahasa Afrika; bukan Indonesia | Taksonomi risiko klinis |
| Kumar et al. (2025) | Kannada, Hindi, English | Audit ASR klinis | WER tinggi; bias peran/gender | India; bukan Indonesia | Risiko ASR |
| Fatapour et al. (2026) | Inggris klinis | Whisper/WhisperX + GPT-4o | Error lebih tinggi pada non-native; koreksi LLM membantu | Bahasa Inggris; bukan LRL | Mitigasi ASR |
| Tage et al. (2021) | Perifer/perbatasan Indonesia | Fenomenologi, 22 perawat | Kesulitan bahasa → distres, konflik | Kualitatif, kecil | Bukti konteks Indonesia |
| Dewi et al. (2025) | Puskesmas Hantakan | Fenomenologi, 6 staf | Hambatan bahasa & persepsi | Kualitatif, satu lokasi | Bukti puskesmas |
| Natsir et al. (2026) | Bugis/Makassar | Pengembangan + kuasi-eksperimen | Pemahaman naik 21,8 vs 5,5 poin | Media cetak, bukan AI | Efektivitas bahasa lokal |
| Indriani (2025) | RSUD Genteng | Analisis percakapan | Strategi komunikasi dokter | Kualitatif, satu lokasi | Model komunikasi |
| Kreienbrinck et al. (2025) | Layanan kesehatan global | Scoping review | 16 alat; akurasi/akses/learnability jadi hambatan | Evaluasi tidak standar | Peta solusi |
| Al Kautsar et al. (2025) | 861 responden, 70 bahasa | Survei nasional | MT & information retrieval prioritas; privasi jadi kekhawatiran | Survei, bukan uji klinis | Kebutuhan pengguna |
| Mathie & Cunningham (2003) | Pengembangan komunitas | Konseptual | ABCD: aset komunitas sebagai basis pemberdayaan | Teoretis | Kerangka PM |
| Wallerstein & Duran (2010) | Kesehatan masyarakat | Konseptual/review | CBPR meningkatkan relevansi dan keadilan intervensi | Teoretis | Kerangka partisipasi |
| Yen & Leasure (2019) | Edukasi pasien | Review | Teach-back meningkatkan pemahaman dan outcome | Bukan khusus bahasa daerah | Metode evaluasi |

### 4.2 Apa yang sudah terbukti

1. **Bahasa daerah penting dan masih dominan** di rumah dan komunitas (BPS, 2024).
2. **Hambatan bahasa di puskesmas nyata** dan berdampak pada komunikasi, kepercayaan, dan pemahaman (Tage et al., 2021; Dewi et al., 2025; Natsir et al., 2026).
3. **Model bahasa daerah sudah ada**, tetapi belum menjangkau semua bahasa dan belum domain klinis (Winata et al., 2023; Owen et al., 2024; Tan & Zhu, 2024).
4. **RAG membantu terjemahan low-resource**, terutama jika ada kamus/translation memory yang baik (Merx et al., 2024; Sami et al., 2025; Wang et al., 2026).
5. **Terjemahan medis otomatis belum aman untuk semua bahasa**; human-in-the-loop adalah strategi yang paling menjanjikan (Brewster et al., 2025; Martos et al., 2025; Nigatu et al., 2025).
6. **ASR klinis masih bias** terhadap aksen, dialek, dan code-switching (Kumar et al., 2025; Fatapour et al., 2026).
7. **Pemberdayaan komunitas yang partisipatif lebih berkelanjutan** daripada intervensi satu arah (Mathie & Cunningham, 2003; Wallerstein & Duran, 2010).

### 4.3 Apa yang belum terbukti

1. Belum ada program PKM-PM yang menguji **RAG untuk komunikasi klinis Indonesia–bahasa daerah**.
2. Belum ada **korpus paralel domain puskesmas** yang terbuka dan tervalidasi.
3. Belum ada bukti bahwa media digital lebih baik daripada **interpreter manusia** atau **media bilingual cetak** dalam setting puskesmas Indonesia.
4. Belum ada evaluasi **keselamatan klinis** (clinical harm) untuk terjemahan bahasa daerah.
5. Belum ada studi yang mengukur **dampak pemberdayaan** (pengetahuan petugas/kader, partisipasi pasien, keberlanjutan) dari program semacam ini.

---

## 5. Research Gap untuk PKM-PM

### Gap 1: Domain klinis

**Apa yang ada:** NLP bahasa daerah fokus pada sentimen, terjemahan umum, pembelajaran bahasa, atau pelestarian budaya (Winata et al., 2023; Cahyawijaya et al., 2023; Owen et al., 2024).

**Apa yang hilang:** korpus dan media untuk **anamnesis, instruksi obat, edukasi pasien, red flags, informed consent** di puskesmas.

**Mengapa penting:** kesalahan pada “minum obat tiga kali sehari setelah makan” atau “nyeri dada menjalar ke lengan kiri” jauh lebih berbahaya daripada kesalahan pada kalimat wisata.

**Peluang PKM-PM:** membangun **Buku Pedoman Mitra** berisi frasa bilingual tervalidasi + translation memory untuk aplikasi. Ini luaran yang konkret dan bisa diwariskan.

### Gap 2: Register dan dialek

**Apa yang ada:** studi Jawa menunjukkan model masih gagal konsisten pada Ngoko/Krama (Prayoga et al., 2026); NusaX/NusaWrites mencakup beberapa bahasa tetapi tidak menangani register secara mendalam.

**Apa yang hilang:** Evaluasi **kesopanan/register** dan **dialek lokal** dalam konteks klinis. Di puskesmas, pasien lansia mungkin lebih nyaman dengan Krama, sementara pasien muda memakai Ngoko. Salah register bisa mengurangi kepercayaan, meskipun makna literalnya benar.

**Peluang PKM-PM:** melibatkan penutur asli dan tokoh masyarakat dalam memvalidasi register, serta menjadikan register sebagai bagian dari pelatihan petugas/kader.

### Gap 3: ASR dan komunikasi lisan

**Apa yang ada:** ASR multilingual makin baik, tetapi masih bias pada aksen, dialek, dan code-switching (Kumar et al., 2025; Fatapour et al., 2026).

**Apa yang hilang:** ASR untuk bahasa daerah Indonesia dalam percakapan klinis spontan, terutama lansia dan pasien dengan gangguan bicara.

**Peluang PKM-PM:** pendekatan **teks + audio playback** dan **ASR dengan konfirmasi petugas**; ini lebih realistis untuk program 5 bulan dan lebih aman. Program bisa dimulai tanpa ASR penuh.

### Gap 4: Keselamatan dan evaluasi klinis

**Apa yang ada:** studi terjemahan medis mengukur akurasi, fluency, adequacy, dan potensi bahaya (Khoong et al., 2025; Martos et al., 2025; Brewster et al., 2025). Namun, sejauh penelusuran kami, belum ada studi Indonesia yang menghubungkan metrik MT dengan **clinical harm** di puskesmas.

**Apa yang hilang:** taksonomi error klinis untuk bahasa daerah, ambang batas aman, dan protokol eskalasi.

**Peluang PKM-PM:** **safety layer** + evaluasi oleh klinisi dengan skala keparahan (no error, minor, moderate, severe, life-threatening). Ini bisa menjadi kontribusi metodologis dan bagian dari Buku Pedoman Mitra.

### Gap 5: Implementasi dan pemberdayaan

**Apa yang ada:** studi kualitatif tentang hambatan bahasa (Tage et al., 2021; Dewi et al., 2025), intervensi media cetak (Natsir et al., 2026), dan scoping review alat teknologi (Kreienbrinck et al., 2025).

**Apa yang hilang:** program pemberdayaan yang **melatih petugas/kader**, **melibatkan pasien**, dan **mengubah SOP** komunikasi di puskesmas.

**Peluang PKM-PM:** inilah inti PKM-PM. Program tidak hanya memberi alat, tetapi membangun kapasitas manusia dan sistem.

### Gap 6: Kebaruan di PIMNAS PM

**Apa yang ada:** PIMNAS 37–39 punya banyak PKM-PM kesehatan, pendidikan, disabilitas, lansia, dan pemberdayaan perempuan. Beberapa contoh:

- **PIMNAS 37:** literasi aksara Jawa untuk tunanetra (UNY), pembelajaran aksara Jawa berbasis AR (UGM, emas poster PM), kesehatan reproduksi santriwati (Unhas), pencegahan hipertensi melalui olahan limbah tempe (Polije).
- **PIMNAS 38:** “Surat Kecil untuk Tuhan” untuk anak kompleks kusta (Unhas, emas), “Deafnity” untuk siswa tunarungu (Unhas, emas), “Wening Ati” untuk lansia (Unnes, perak), “PEKA REMAJA” untuk kader kesehatan (Gunadarma, perunggu).
- **PIMNAS 39:** “GEMA IMAM” untuk kemandirian ibadah siswa SLB (ITS, emas), “Menstrual Care Education Program” (UNY, perak), “Sensory-Magnetic Board” untuk siswa autisme/ADHD (Polije, favorit), “Papan Komunikasi Visual” untuk siswa tunarungu (UPG), “Transformasi Posyandu Srikandi IV” dengan aplikasi triase digital (UMSU).

**Apa yang hilang:** sejauh penelusuran kami pada daftar peserta resmi PIMNAS 37–39, **tidak ada PKM-PM yang secara langsung menggabungkan penerjemah bahasa daerah + LLM/RAG + puskesmas + pemberdayaan petugas/kader.** Ini bukan bukti bahwa tidak ada di luar PIMNAS, tetapi cukup untuk menunjukkan ruang kompetisi yang jelas.

### Gap 7: Keberlanjutan

**Pola yang sering terjadi:** kegiatan PM berhenti setelah mahasiswa selesai; alat dan media tidak selalu diadopsi.

**Apa yang hilang:** model keberlanjutan yang jelas: siapa yang merawat, bagaimana pelatihan dilanjutkan, bagaimana alat diperbarui.

**Peluang PKM-PM:** **train-the-trainer**, **kader champion**, **SOP**, **Buku Pedoman Mitra**, dan aplikasi offline yang tidak bergantung pada tim mahasiswa.

---

## 6. Analisis Ide PIMNAS 37, 38, dan 39 (Fokus PKM-PM)

### 6.1 Tren PKM-PM

| Tahun | Tuan rumah | Tema PIMNAS | Tren PKM-PM yang terlihat |
|---|---|---|---|
| PIMNAS 37 (2024) | Universitas Airlangga | “Berkompetisi mengasah kreativitas mahasiswa bertalenta Indonesia menjadi pribadi yang solutif, inovatif dan produktif” | Pendidikan inklusif, literasi, kesehatan reproduksi, gizi, disabilitas, budaya lokal |
| PIMNAS 38 (2025) | Universitas Hasanuddin | “Transformasi Mahasiswa Indonesia menjadi Generasi yang Unggul, Inovatif, Kolaboratif, Berkarakter, dan Berdampak” | Kesehatan mental, lansia, anak jalanan, disabilitas, kader posyandu, gizi, kewirausahaan sosial |
| PIMNAS 39 (2026) | Universitas Diponegoro | “Mewujudkan Indonesia Maju, Berkelanjutan, dan Bermartabat melalui Inovasi Mahasiswa yang Adaptif dan Berdampak” | Psikososial, disabilitas, kesehatan ibu-anak, posyandu digital, terapi seni, komunikasi inklusif |

Data penyelenggaraan dan tema merujuk pada panduan resmi (Kementerian Pendidikan Tinggi, Sains, dan Teknologi, 2026; Simbelmawa, 2026b).

**Pola yang terlihat:**

1. **Masalah spesifik dan kelompok sasaran jelas.** Contoh: anak kompleks kusta, siswa SLB, lansia panti, remaja panti asuhan, ibu hamil di puskesmas pembantu.
2. **Ada mitra nyata** dan kegiatan luring yang terdokumentasi.
3. **Ada program, bukan hanya produk.** Pelatihan, pendampingan, terapi, kelas, atau kaderisasi.
4. **Ada bukti dampak** — pre-post, observasi, testimoni, atau luaran perilaku.
5. **Ada keberlanjutan** — kader, SOP, buku pedoman, atau serah terima.
6. **Kearifan lokal dan bahasa** menjadi nilai tambah, bukan tempelan.

### 6.2 Referensi judul PKM-PM yang relevan

Contoh-contoh berikut diverifikasi dari daftar peserta resmi dan berita kampus (Pusat Prestasi Nasional, 2024; Simbelmawa, 2025; PIMNAS 39 UNDIP, 2026; UGM DTNTF, 2024; Unnes, 2025).

| Judul | Tahun | PT | Capaian | Mengapa relevan | Yang bisa dipelajari |
|---|---|---|---|---|---|
| **Pemberdayaan Tunanetra dalam Literasi Aksara Jawa melalui Relief Pintar Aksara Jawa Berbasis Arduino di SLB-A Yaketunis Yogyakarta** | 37 | Universitas Negeri Yogyakarta | Finalis PM | Bahasa daerah + disabilitas + teknologi tepat guna | Media fisik + teknologi + mitra SLB |
| **Inovasi Pembelajaran Aksara Jawa dengan Permainan Edukatif Digital berbasis Augmented Reality pada Peserta Didik SMP Negeri 1 Nglipar** | 37 | Universitas Gadjah Mada | Emas poster PKM-PM | Bahasa Jawa + AR + sekolah | Nama program jelas, ada mitra sekolah, ada luaran media |
| **IKRAR: Optimasi Kesehatan Reproduksi Santriwati pada Pondok Pesantren Al-Haris Kota Makassar berbasis Pocket Guides for Enhanced Learning** | 37 | Universitas Hasanuddin | Finalis PM | Kesehatan + media cetak + pesantren | Media sederhana, mitra jelas, topik sensitif ditangani hati-hati |
| **Pemberdayaan Masyarakat Desa Selolembu dalam Pemanfaatan Limbah Tempe untuk Budidaya Hidroponik Brassica Juncae L. sebagai Upaya Pencegahan Hipertensi** | 37 | Politeknik Negeri Jember | Finalis PM | Gizi/kesehatan + pemberdayaan ekonomi | Menghubungkan kesehatan dengan mata pencaharian |
| **Surat Kecil untuk Tuhan: Membangun Emotional Well-Being Berbasis Social and Emotional Learning serta Entrepreneurial Self-Efficacy pada Anak-Anak Kompleks Kusta** | 38 | Universitas Hasanuddin | Emas poster & presentasi PM | Kelompok marginal + wellbeing + kewirausahaan | Mitra spesifik, program holistik, bukti dampak |
| **Deafnity: Penerapan Game-Based Learning dan Hidroponik Eco-Friendly Guna Meningkatkan Kualitas Hidup dan Entrepreneurial Knowledge Siswa Tunarungu di SLBN 2 Makassar** | 38 | Universitas Hasanuddin | Emas poster PM | Disabilitas + game + hidroponik | Integrasi keterampilan hidup dan kewirausahaan |
| **Wening Ati: Penguatan Welas Asih Diri Guna Meningkatkan Kualitas Hidup Lansia di RPSLU Wening Wardoyo Semarang melalui Pendekatan Mindfulness** | 38 | Universitas Negeri Semarang | Perak poster & presentasi PM | Lansia + mindfulness | Program terapi sederhana, mitra panti, evaluasi wellbeing |
| **Peningkatan Kapasitas Kader Kesehatan untuk Edukasi Remaja Nusantara (PEKA REMAJA) di Era Digital Berbasis Budaya Lokal** | 38 | Universitas Gunadarma | Perunggu poster PM | Kader kesehatan + budaya lokal + digital | Pemberdayaan kader sebagai agen perubahan |
| **GEMA IMAM: Program Pendampingan Kemandirian Ibadah melalui Integrasi Sensor Visual menjadi Audio dan Sistem Manajemen Pembelajaran di SLB Paedagogia Surabaya** | 39 | Institut Teknologi Sepuluh Nopember | Emas presentasi PM | Disabilitas + teknologi asistif + pendampingan | Teknologi masuk ke program pendidikan, bukan berdiri sendiri |
| **Menstrual Care Education Program: Penguatan Kemandirian melalui Guided Practice Independence dalam Mengatasi Rendahnya Higiene Menstruasi Murid Putri Hambatan Intelektual** | 39 | Universitas Negeri Yogyakarta | Perak poster & presentasi PM | Kesehatan reproduksi + disabilitas + praktik terbimbing | Program bertahap, mitra SLB, evaluasi kemandirian |
| **Sensory-Magnetic Board: Strategi Edukasi Gizi Taktil-Visual guna Tingkatkan Kemandirian Jajanan Siswa Autisme dan ADHD SLB-C TPA Jember** | 39 | Politeknik Negeri Jember | Juara favorit presentasi PM | Gizi + autisme/ADHD + media taktil | Media sederhana, tepat sasaran, melibatkan guru |
| **Penerapan Papan Komunikasi Visual Berbasis Komunikasi Augmentatif dan Alternatif untuk Meningkatkan Kemampuan Komunikasi Ekspresif dan Reseptif pada Siswa Tunarungu-Wicara** | 39 | Universitas Pendidikan Ganesha | Finalis PM | Komunikasi inklusif + media visual | Alternatif komunikasi untuk kelompok dengan hambatan bicara |
| **Transformasi Posyandu Srikandi IV Pahlawan melalui Aplikasi Triase Digital Terintegrasi Deteksi Dini Risiko Kehamilan Menuju Layanan Kesehatan Ibu Berkualitas** | 39 | Universitas Muhammadiyah Sumatera Utara | Finalis PM | Posyandu + aplikasi + kesehatan ibu | Aplikasi sebagai alat bantu kader, bukan produk utama |
| **Intervensi Reduksi Stres Kesadaran Penuh Berbantuan Musik Rindik untuk Menurunkan Kecemasan Prenatal Kelompok Ibu Hamil Binaan Puskesmas Pembantu Panji Anom** | 39 | Universitas Pendidikan Ganesha | Finalis PM | Puskesmas + kesehatan ibu + terapi lokal | Contoh langsung program berbasis puskesmas |

### 6.3 Pola judul PKM-PM yang kuat

1. **Diawali kata kerja pemberdayaan/penguatan/pendampingan.** Contoh: “Pemberdayaan…”, “Penguatan…”, “Pendampingan…”.
2. **Menyebut kelompok sasaran.** Contoh: tunanetra, santriwati, anak kompleks kusta, lansia, siswa tunarungu.
3. **Menyebut lokasi/mitra.** Contoh: SLB-A Yaketunis, RPSLU Wening Wardoyo, Puskesmas Pembantu Panji Anom.
4. **Menyebut metode/intervensi.** Contoh: relief pintar, AR, mindfulness, game-based learning, teach-back.
5. **Menyebut hasil yang diharapkan.** Contoh: literasi, kemandirian, kualitas hidup, kemampuan komunikasi.
6. **Tidak memakai akronim yang tidak baku di judul.** Panduan PKM-PM 2026 membatasi judul maksimum 20 kata dan tidak boleh memakai akronim/singkatan tidak baku (Simbelmawa, 2026a).

**Kelemahan yang harus dihindari:**

- Judul yang hanya menyebut “aplikasi” atau “sistem” tanpa kelompok sasaran dan dampak.
- Program yang hanya “sosialisasi” tanpa pendampingan dan evaluasi.
- Mitra yang tidak terlibat dalam perencanaan.
- Luaran yang tidak jelas (hanya poster, tanpa Buku Pedoman Mitra).
- Klaim dampak tanpa baseline dan endline.

### 6.4 Posisi ide ini di peta PKM-PM

```
                    Kesehatan klinis
                         ▲
                         │
   Program kesehatan     │    ★ Ide ini
   (GEMA IMAM,           │    (Puskesmas Ramah Bahasa:
    Menstrual Care,       │     komunikasi lintas bahasa
    Posyandu digital)     │     + pemberdayaan petugas/kader)
                         │
   ──────────────────────┼──────────────────────►
   Pendidikan/disabled   │    Bahasa & komunikasi
   (Aksara Jawa,         │    (Papan Komunikasi Visual,
    Sensory Board)        │     Aksara Jawa)
                         │
```

Ide ini berada di kuadran **kesehatan klinis + bahasa/komunikasi**, yang masih kosong di PKM-PM PIMNAS 37–39. Itu posisi yang kuat, asalkan programnya benar-benar pemberdayaan, bukan demo teknologi.

---

## 7. Desain Program PKM-PM

### 7.1 Nama program

**“Puskesmas Ramah Bahasa”** — program penguatan komunikasi kesehatan inklusif bagi pasien penutur bahasa daerah.

Nama ini:

- menunjukkan tujuan sosial, bukan teknologi;
- mudah diingat dan dipakai di media sosial;
- bisa menjadi “brand” untuk Buku Pedoman Mitra dan kegiatan kader;
- tidak mengandung akronim yang tidak baku.

### 7.2 Mitra

**Mitra utama:** Puskesmas [nama], dengan kriteria:

- proporsi pasien penutur bahasa daerah cukup tinggi;
- memiliki masalah komunikasi yang diakui;
- bersedia menyediakan waktu petugas untuk pelatihan dan evaluasi;
- bersedia melanjutkan program setelah pendampingan.

**Mitra pendukung:** Posyandu/PKK/karang taruna/komunitas pasien, untuk:

- membantu rekrutmen peserta;
- menjadi penghubung budaya dan bahasa;
- menjaga keberlanjutan di tingkat komunitas.

**Surat kesediaan:** dari pimpinan puskesmas untuk mitra layanan, dan dari perwakilan komunitas (posyandu/PKK/karang taruna) untuk mitra masyarakat. Panduan PKM-PM 2026 tidak mewajibkan stempel kepala desa/RW/RT; yang penting adalah kesediaan mitra yang sah dan terlibat (Simbelmawa, 2026a).

### 7.3 Komponen program

| Komponen | Kegiatan | Luaran | Indikator |
|---|---|---|---|
| 1. Diagnosis komunikasi | Observasi alur layanan, wawancara petugas/pasien, pemetaan bahasa, survei kebutuhan | Laporan baseline, peta bahasa, daftar masalah prioritas | Jumlah informan, daftar masalah, baseline pengetahuan |
| 2. Pengembangan media | Validasi frasa bilingual, glosarium, Buku Pedoman Mitra, aplikasi sederhana | Buku Pedoman Mitra, translation memory, aplikasi | Jumlah frasa tervalidasi, uji usability |
| 3. Pelatihan petugas | Komunikasi terapeutik lintas bahasa, teach-back, penggunaan media, etika | Modul pelatihan, pre-post test | Peningkatan skor pengetahuan/self-efficacy |
| 4. Pelatihan kader | Kader sebagai “jembatan bahasa”, edukasi pasien, penggunaan aplikasi | Modul kader, daftar kader champion | Jumlah kader terlatih, kemampuan simulasi |
| 5. Edukasi masyarakat | Sesi di posyandu/PKK/komunitas, teach-back, leaflet bilingual | Materi edukasi, dokumentasi sesi | Jumlah peserta, peningkatan pemahaman |
| 6. Pendampingan | Coaching petugas/kader, observasi komunikasi, feedback | Log pendampingan, catatan perbaikan | Jumlah sesi, perubahan perilaku |
| 7. Kelembagaan | SOP komunikasi ramah bahasa, serah terima, rencana keberlanjutan | SOP, SK/kesepakatan, jadwal monitoring | SOP disetujui, kader champion ditetapkan |
| 8. Monitoring & evaluasi | Pre-post, observasi, FGD, survei kepuasan | Laporan evaluasi | Perubahan skor, kepuasan, rekomendasi |

### 7.4 Peran aplikasi

Aplikasi **bukan** produk utama. Fungsinya:

1. **Menyimpan frasa tervalidasi** (translation memory) untuk anamnesis/instruksi.
2. **Menampilkan teks + audio** dalam bahasa daerah.
3. **Membantu edukasi pasien** dengan materi yang grounded.
4. **Mencatat ringkasan** untuk petugas (opsional, dengan konfirmasi).
5. **Menjadi alat pelatihan** bagi kader.

**Fitur minimal (MVP):**

- Pilih bahasa dan topik.
- Tampilkan frasa Indonesia + bahasa daerah + audio.
- Cari frasa.
- Mode “edukasi pasien” dengan gambar sederhana.
- Tombol “panggil petugas/interpreter” jika ragu.
- Offline mode.

**Fitur yang tidak perlu di tahap awal:**

- ASR real-time.
- Terjemahan bebas semua kalimat.
- Diagnosis otomatis.
- Integrasi penuh ke rekam medis.
- Dukungan 718 bahasa.

**Perbandingan dengan solusi yang ada:**

| Solusi | Kelebihan | Keterbatasan | Posisi ide ini |
|---|---|---|---|
| Google Translate | Gratis, cepat, banyak bahasa | Tidak kontekstual, tidak menangani register, tidak ada safety klinis | Mengisi celah domain dan keselamatan |
| Interpreter manusia | Akurat, empatik | Langka, mahal, tidak selalu tersedia | Tidak menggantikan; menjadi fallback |
| Leaflet bilingual | Murah, bisa dibawa | Statis, terbatas pada topik tertentu | Dilengkapi versi digital dan audio |
| Aplikasi kamus | Mudah digunakan | Tidak memahami kalimat/konteks | Menggunakan translation memory + RAG |
| Chatbot kesehatan umum | Interaktif | Tidak fokus bahasa daerah/puskesmas | Dibatasi pada komunikasi klinis |
| **Ide ini** | Kontekstual, aman, memberdayakan | Butuh data tervalidasi dan pelatihan | **Komplementer, bukan pengganti** |

### 7.5 Partisipasi masyarakat

Partisipasi bukan hanya “hadir di sosialisasi”. Bentuk nyata:

- **Co-design:** petugas, kader, dan pasien diminta mengomentari frasa dan alur aplikasi.
- **Validasi bahasa:** penutur asli dan tokoh masyarakat menilai register dan kewajaran.
- **Uji coba:** kader dan petugas mencoba aplikasi di simulasi, lalu memberi masukan.
- **Kepemilikan:** kader champion dipilih dari komunitas, bukan hanya ditunjuk.
- **Evaluasi:** FGD dengan petugas, kader, dan pasien.

### 7.6 Keberlanjutan

| Aspek | Strategi |
|---|---|
| Manusia | Train-the-trainer; kader champion; petugas penanggung jawab |
| Media | Buku Pedoman Mitra cetak + digital; aplikasi offline |
| Sistem | SOP komunikasi ramah bahasa; integrasi ke orientasi petugas baru |
| Keuangan | Tidak bergantung pada langganan cloud; gunakan model open-source/lokal |
| Monitoring | Jadwal audit komunikasi dan refresher training |
| Jejaring | Kolaborasi dengan dinas kesehatan, PKK, posyandu |

### 7.7 Luaran wajib dan tambahan

**Wajib (PKM-PM):**

- Laporan kemajuan.
- Laporan akhir.
- **Buku Pedoman Mitra**.
- Akun media sosial.

**Tambahan:**

- Artikel ilmiah.
- Poster.
- Video dokumentasi.
- Aplikasi/prototipe (sebagai media, bukan luaran utama).
- Modul pelatihan.
- SOP komunikasi.

---

## 8. Metodologi dan Evaluasi

### 8.1 Desain

Gunakan **Participatory Action Research (PAR)** atau **Community-Based Participatory Research (CBPR)** dengan siklus:

1. **Diagnosis** — masalah, kebutuhan, aset komunitas.
2. **Perencanaan** — program, media, indikator.
3. **Aksi** — pelatihan, pendampingan, edukasi.
4. **Refleksi** — FGD, perbaikan.
5. **Evaluasi** — pre-post, observasi, kepuasan, keberlanjutan.

Kerangka ini selaras dengan PKM-PM yang menekankan partisipasi dan pemberdayaan (Wallerstein & Duran, 2010).

### 8.2 Tahapan

| Tahap | Aktivitas | Luaran | Durasi |
|---|---|---|---|
| 1. Diagnosis | Observasi, wawancara, survei, pemetaan bahasa | Baseline, peta masalah, daftar mitra | Bulan 1 |
| 2. Perencanaan | Lokakarya co-design, validasi frasa, desain media | Buku Pedoman Mitra draft, aplikasi MVP | Bulan 1–2 |
| 3. Pelatihan | Pelatihan petugas dan kader, simulasi, pre-test | Modul, daftar peserta, skor pre-test | Bulan 2–3 |
| 4. Implementasi | Pendampingan, edukasi pasien, uji aplikasi | Log kegiatan, dokumentasi, data observasi | Bulan 3–4 |
| 5. Refleksi | FGD, perbaikan media/SOP | Catatan perbaikan, versi final | Bulan 4 |
| 6. Evaluasi & serah terima | Post-test, survei, FGD, SOP, handover | Laporan, Buku Pedoman Mitra final, artikel, poster | Bulan 5 |

### 8.3 Metrik evaluasi

**Sosial/pemberdayaan:**

- Pengetahuan petugas/kader (pre-post).
- Self-efficacy komunikasi (skala Likert).
- Partisipasi mitra (jumlah sesi, kehadiran, keterlibatan).
- Kepemilikan program (SOP disetujui, kader champion ditetapkan).

**Pasien:**

- Pemahaman instruksi (teach-back).
- Kepuasan komunikasi.
- Persepsi hambatan bahasa.
- Kepercayaan pada petugas.

**Teknis (sekunder):**

- Usability (SUS).
- Task completion.
- Waktu komunikasi.
- Akurasi frasa/terminologi (dinilai klinisi).
- RAG faithfulness (RAGAS) — jika aplikasi dipakai.

**Keberlanjutan:**

- Jumlah kader yang siap melatih.
- SOP yang diadopsi.
- Rencana monitoring 3–6 bulan.
- Ketergantungan pada tim mahasiswa (semakin rendah semakin baik).

### 8.4 Sampel

- **Petugas puskesmas:** 10–15 orang.
- **Kader:** 15–25 orang.
- **Pasien/keluarga:** 30–50 orang (untuk survei kepuasan/teach-back).
- **FGD:** 3 kelompok (petugas, kader, pasien).
- **Validasi bahasa:** 2–3 penutur asli + 1 tokoh masyarakat.
- **Validasi klinis:** 1–2 dokter/perawat.

### 8.5 Analisis

- Pre-post: paired t-test/Wilcoxon.
- Perbedaan kelompok: uji sesuai desain.
- Data kualitatif: thematic analysis.
- Inter-rater reliability: Cohen’s kappa untuk penilaian frasa.
- Triangulasi: data kuantitatif + observasi + FGD.

### 8.6 Etika

1. **Bukan alat diagnosis.** Tulis jelas di UI dan proposal.
2. **Informed consent** untuk wawancara, rekaman, dan penggunaan data.
3. **De-identifikasi** sebelum analisis.
4. **Penyimpanan lokal/terenkripsi**; akses terbatas.
5. **Etik approval** dari universitas dan puskesmas.
6. **Human escalation** selalu tersedia.
7. **Tidak menggunakan data pasien untuk training** tanpa izin eksplisit.
8. **Kepatuhan UU PDP** dan Permenkes 24/2022.
9. **Tidak memberi janji kesembuhan** atau menggantikan konsultasi medis.

---

## 9. Rencana Lima Bulan

| Bulan | Fokus | Milestone |
|---|---|---|
| 1 | Diagnosis + mitra + etik | Surat mitra, protokol etik, baseline, peta bahasa |
| 2 | Co-design + media | Buku Pedoman Mitra draft, aplikasi MVP, modul pelatihan |
| 3 | Pelatihan + uji coba | Petugas/kader terlatih, simulasi, perbaikan media |
| 4 | Implementasi + pendampingan | Edukasi pasien, observasi, FGD, dokumentasi |
| 5 | Evaluasi + serah terima | Post-test, SOP, Buku Pedoman Mitra final, laporan, artikel, poster |

**Komposisi tim (5 orang) dan pembagian peran:**

| Anggota | Latar belakang | Peran utama | Peran dalam PKM-PM | Luaran |
|---|---|---|---|---|
| A | Teknik Elektro | Perangkat audio dan infrastruktur offline | Menyiapkan tablet/audio player, daya cadangan, konektivitas, uji lapangan | Panduan perangkat, audio player, hasil uji |
| B | Teknik Elektro | Pemrosesan sinyal dan integrasi suara | Integrasi TTS/ASR, kualitas audio, pengujian teknis | Modul audio, laporan pengujian |
| C | Teknik Informatika (Anda) | Aplikasi LLM-RAG dan data | Mengembangkan aplikasi, RAG, dashboard evaluasi, keamanan data | Aplikasi MVP, dashboard, dokumentasi teknis |
| D | Teknik Biomedik | Konten klinis dan keselamatan | Validasi klinis, checklist keselamatan, pelatihan, etik, liaison puskesmas | Konten klinis, checklist, modul pelatihan |
| E | Desain Komunikasi Visual | Media dan komunikasi visual | Buku Pedoman Mitra, piktogram, UI, poster/video, media sosial | Buku Pedoman Mitra, media, dokumentasi |

**Siapa ketua?** Pilih berdasarkan waktu, kepemimpinan, dan kedekatan dengan mitra—bukan otomatis yang paling teknis. Dua opsi:

- **Opsi A (disarankan jika Anda yang menginisiasi):** Anda (Informatika) sebagai ketua; anggota Biomedik menjadi *clinical gatekeeper* dan koordinator lapangan.
- **Opsi B (jika anggota Biomedik lebih siap berhubungan dengan puskesmas):** anggota Biomedik sebagai ketua; Anda menjadi *technical lead*.

Yang penting: ketua harus bisa mengoordinasikan **jadwal lapangan**, bukan hanya coding/desain.

**Celah kompetensi dan cara menutupnya:**

| Celah | Mengapa penting | Cara menutup |
|---|---|---|
| Tidak ada mahasiswa kesehatan/kedokteran | Validasi klinis, red flags, etika | Dokter/perawat puskesmas sebagai validator; dosen pendamping dari kesehatan masyarakat/keperawatan |
| Tidak ada mahasiswa linguistik/bahasa daerah | Register, dialek, kewajaran bahasa | 2 penutur asli + tokoh masyarakat; dosen bahasa/budaya sebagai co-advisor |
| Tidak ada mahasiswa sosial/komunikasi | Partisipasi, FGD, pemberdayaan | Dosen pendamping dari kesehatan masyarakat; pelatihan singkat CBPR/ABCD; kader sebagai mitra |
| Tim 4 orang teknis + 1 DKV | Risiko proposal terlalu teknologis | Setiap anggota wajib turun lapangan; bagi peran fasilitasi, wawancara, dan dokumentasi |

**Dosen pendamping:** utamakan satu dosen dari **kesehatan masyarakat/keperawatan/kedokteran** sebagai pendamping resmi, karena PKM-PM menilai dampak kesehatan dan pemberdayaan. Dosen teknologi/linguistik bisa menjadi co-advisor informal. Jika pendamping resmi harus dari fakultas teknik, pastikan puskesmas menyediakan dokter/perawat sebagai validator klinis dan ada penutur asli sebagai validator bahasa.

**Catatan penting:** komposisi ini **tidak salah** untuk PKM-PM. Panduan PKM-PM justru menganjurkan kolaborasi lintas bidang. Kuncinya adalah menunjukkan bahwa:
1. Setiap anggota punya peran yang jelas di lapangan, bukan hanya di laboratorium.
2. Validasi klinis dan bahasa dilakukan oleh pihak yang kompeten.
3. Teknologi tidak menjadi pusat proposal; ia melayani program pemberdayaan.

**Matriks kerja tim (siapa memimpin apa):**

| Kegiatan | Pemimpin | Pendukung utama | Catatan |
|---|---|---|---|
| Diagnosis komunikasi | Biomedik/Ketua | Informatika, DKV | Wawancara, observasi, pemetaan bahasa |
| Validasi frasa dan register | Biomedik + penutur asli | DKV, kader | Jangan hanya mengandalkan LLM |
| Buku Pedoman Mitra | DKV | Biomedik, Informatika | Media cetak + digital |
| Aplikasi dan RAG | Informatika | EE2 | MVP, offline, safety layer |
| Audio dan perangkat | EE1 | EE2 | Tablet/audio player, daya, uji lapangan |
| Pelatihan petugas/kader | Biomedik | DKV, Ketua | Modul, simulasi, pre-post |
| Edukasi pasien | DKV | Kader, Biomedik | Piktogram, teach-back |
| Evaluasi dan dashboard | Informatika | Biomedik, Ketua | Pre-post, SUS, FGD |
| Dokumentasi dan media | DKV | EE1 | Foto/video, poster, media sosial |
| Serah terima dan SOP | Ketua | Biomedik, DKV | Kader champion, jadwal monitoring |

**Pembagian beban yang realistis:** jangan biarkan dua anggota Teknik Elektro hanya mengerjakan hardware. Mereka juga perlu terlibat dalam wawancara, uji lapangan, dan pelatihan kader. Sebaliknya, Informatika dan DKV jangan hanya duduk di depan laptop; keduanya perlu melihat langsung alur komunikasi di puskesmas.

**Anggaran indikatif (porsi, bukan nominal):**

| Komponen | Porsi | Catatan |
|---|---:|---|
| Pelatihan dan pendampingan | 30% | Konsumsi, materi, transport, honor fasilitator |
| Media dan Buku Pedoman Mitra | 20% | Cetak, desain, audio, aplikasi sederhana |
| Validasi bahasa dan klinis | 15% | Honor penutur asli/klinisi, back-translation |
| Dokumentasi dan diseminasi | 15% | Kamera, editing, poster, media sosial |
| Evaluasi dan FGD | 10% | Kuesioner, konsumsi, transport peserta |
| Operasional | 10% | ATK, komunikasi, tak terduga |

Sesuaikan dengan pagu dan panduan PKM-PM yang berlaku; jangan mengalokasikan dana untuk hal yang tidak diizinkan.

---

## 10. Judul dan Positioning

### 10.1 Aturan judul PKM-PM

- Maksimum 20 kata.
- Tidak memakai akronim/singkatan tidak baku.
- Menonjolkan kata kunci kegiatan dan hasil.
- Ditulis dalam bahasa Indonesia.
- Tidak boleh sekadar menyebut “aplikasi” atau “sistem”.

### 10.2 Opsi judul

1. **Pemberdayaan Petugas dan Kader Puskesmas dalam Komunikasi Kesehatan Inklusif Berbasis Media Penerjemah Bahasa Daerah**
   - Paling sesuai PKM-PM: ada pemberdayaan, mitra, media, dan hasil.

2. **Penguatan Komunikasi Terapeutik Lintas Bahasa di Puskesmas melalui Pelatihan dan Media Penerjemah Digital Berbasis LLM-RAG**
   - Menonjolkan komunikasi terapeutik dan teknologi; cocok jika ingin menonjolkan kebaruan.

3. **Pendampingan Puskesmas Ramah Bahasa untuk Meningkatkan Pemahaman Pasien Penutur Bahasa Daerah**
   - Singkat, berorientasi dampak; “Ramah Bahasa” menjadi nama program.

4. **Pemberdayaan Kader Posyandu sebagai Jembatan Bahasa dalam Edukasi Kesehatan Ibu dan Anak**
   - Fokus pada kader dan kesehatan ibu-anak; lebih sempit dan kuat.

5. **Pengembangan Media Komunikasi Bilingual dan Asisten Digital untuk Menurunkan Hambatan Bahasa di Puskesmas**
   - Menonjolkan media; tetapi kata “pengembangan” bisa terdengar seperti KC.

6. **Peningkatan Kualitas Komunikasi Kesehatan melalui Pelatihan Bahasa Daerah dan Media Digital bagi Petugas Puskesmas**
   - Dekat dengan pelatihan; kurang menonjolkan partisipasi masyarakat.

**Catatan penting:** Panduan PKM-PM 2026 melarang akronim/singkatan yang tidak baku di judul. Karena itu, “LLM-RAG” sebaiknya tidak dipakai di judul final. Gunakan “model bahasa besar dan retrieval-augmented generation”, “asisten penerjemah digital”, atau “media penerjemah berbasis kecerdasan artifisial” agar judul tetap patuh panduan.

**Rekomendasi:** pilih **opsi 1** atau **opsi 3**, lalu tambahkan nama puskesmas/lokasi jika memungkinkan. Contoh:

> **Pemberdayaan Petugas dan Kader dalam Komunikasi Kesehatan Inklusif Berbasis Media Penerjemah Bahasa Daerah di Puskesmas [Nama]**

Judul ini:

- menunjukkan pemberdayaan;
- menyebut petugas dan kader;
- menyebut media, bukan aplikasi;
- menyebut bahasa daerah;
- menunjukkan lokasi.

### 10.3 Positioning statement

> “Program ini tidak menggantikan petugas dengan aplikasi. Program ini memperkuat kapasitas petugas dan kader untuk berkomunikasi dalam bahasa pasien, dengan media bilingual dan asisten digital yang tervalidasi.”

Kalimat ini penting untuk menjawab juri yang khawatir program terlalu teknologis.

---

## 11. Risiko dan Mitigasi

| Risiko | Dampak | Mitigasi |
|---|---|---|
| Mitra kurang terlibat | Program tidak berkelanjutan | Co-design sejak awal; surat kesediaan; petugas penanggung jawab |
| Aplikasi dianggap produk utama | Proposal dinilai seperti KC | Tonjolkan pelatihan, pendampingan, SOP, dan Buku Pedoman Mitra |
| Data bahasa tidak valid | Terjemahan salah | Validasi penutur asli + klinisi; glosarium; back-translation |
| Kesalahan medis | Bahaya pasien | Human-in-the-loop; disclaimer; eskalasi; tidak untuk diagnosis |
| Privasi bocor | Pelanggaran UU PDP | Consent; de-identifikasi; penyimpanan lokal; akses terbatas |
| Petugas menolak | Adopsi rendah | Pelatihan partisipatif; manfaat nyata; champion internal |
| Kader tidak aktif | Keberlanjutan gagal | Rekrut kader motivatif; insentif sosial; dukungan puskesmas |
| Waktu habis | Luaran tidak selesai | Scope ketat; media cetak dulu; aplikasi MVP |
| Evaluasi lemah | Klaim dampak tidak kredibel | Baseline, pre-post, triangulasi, FGD |
| Teknologi tidak stabil | Pengalaman buruk | Offline mode; fallback buku; uji lapangan |
| Juri menganggap “Google Translate” | Kebaruan diragukan | Tonjolkan konteks klinis, register, safety, dan pemberdayaan |

**Kill criteria:**

- Tidak ada mitra puskesmas → hentikan atau ubah menjadi studi simulasi.
- Tidak ada penutur asli → data tidak valid.
- Tidak ada klinisi → tidak bisa menilai keselamatan.
- Tidak ada izin etik → tidak bisa uji pasien.
- Tidak ada komitmen keberlanjutan → program hanya seremonial.

---

## 12. Kesimpulan

1. **PKM-PM adalah skema yang tepat** jika ide ini diposisikan sebagai program pemberdayaan komunikasi kesehatan, bukan pengembangan aplikasi.

2. **Nilai utamanya bukan LLM-RAG**, tetapi **peningkatan kapasitas petugas dan kader** dalam melayani pasien penutur bahasa daerah. Aplikasi adalah alat bantu.

3. **PIMNAS 37–39 menunjukkan ruang kosong**: sejauh penelusuran kami, ada PKM-PM kesehatan, disabilitas, lansia, dan komunikasi inklusif, tetapi belum ada yang menggabungkan bahasa daerah + puskesmas + pemberdayaan + LLM-RAG.

4. **Risiko terbesar adalah etika dan keberlanjutan**, bukan teknologi. Program harus punya consent, human-in-the-loop, SOP, dan kader champion.

5. **Rekomendasi akhir:** ajukan sebagai **PKM-PM** dengan judul yang menonjolkan pemberdayaan, mitra puskesmas, dan media bilingual; sertakan aplikasi sebagai media pendukung, bukan produk utama.

**Langkah berikutnya yang paling mendesak:**

1. Tentukan **satu puskesmas mitra** dan **satu bahasa daerah**.
2. Cari **2 penutur asli**, **1 klinisi**, dan **1 kelompok masyarakat** (posyandu/PKK).
3. Susun **protokol etik** dan **surat kesediaan mitra**.
4. Lakukan **diagnosis cepat**: 10 wawancara petugas, 10 wawancara pasien, observasi 3 hari.
5. Kumpulkan **50 frasa bilingual** untuk pilot Buku Pedoman Mitra.
6. Uji **20 frasa** dengan petugas dan pasien; catat pemahaman dan kendala.
7. Baru tulis proposal lengkap dengan data baseline yang nyata.

---

## 13. Daftar Pustaka

1. Al Kautsar, M. D., Susanto, L., Wijaya, D., & Koto, F. (2025). *What do Indonesians really need from language technology? A nationwide survey*. EMNLP 2025, 7220–7245. https://aclanthology.org/2025.emnlp-main.367
2. Badan Pengembangan dan Pembinaan Bahasa. (2022). *Masa depan bahasa daerah*. https://badanbahasa.kemendikdasmen.go.id/artikel-detail/4540/masa-depan-bahasa-daerah
3. Badan Pusat Statistik. (2024). *Profil suku dan keragaman bahasa daerah hasil Long Form Sensus Penduduk 2020*. https://www.bps.go.id/id/publication/2024/12/12/6feb932e24186429686fb57b/profil-suku-dan-keragaman-bahasa-daerah-hasil-long-form-sensus-penduduk-2020.html
4. Brewster, R. C. L., et al. (2025). Evaluating human-in-the-loop strategies for artificial intelligence-enabled translation of patient discharge instructions: a multidisciplinary analysis. *npj Digital Medicine, 8*, 629. https://doi.org/10.1038/s41746-025-02055-6
5. Cahyawijaya, S., et al. (2023). *NusaWrites: Constructing high-quality corpora for underrepresented and extremely low-resource languages*. IJCNLP-AACL 2023, 921–945. https://aclanthology.org/2023.ijcnlp-main.60
6. Dewi, P. A., Ferdina, D., Ngalimun, & Haitami. (2025). Peran bahasa dan komunikasi dalam pelayanan kesehatan puskesmas pada masyarakat suku Banjar. *JIKES: Jurnal Ilmu Kesehatan, 3*(2), 265–270. https://doi.org/10.71456/jik.v3i2.1219
7. Divi, C., Koss, R. G., Schmaltz, S. P., & Loeb, J. M. (2007). Language proficiency and adverse events in US hospitals: a pilot study. *International Journal for Quality in Health Care, 19*(2), 60–67. https://doi.org/10.1093/intqhc/mzl069
8. Es, S., James, J., Espinosa-Anke, L., & Schockaert, S. (2024). *RAGAS: Automated evaluation of retrieval augmented generation*. EACL 2024 Demo, 150–158. https://aclanthology.org/2024.eacl-demo.16
9. Fatapour, Y., Samaan, J. S., Tatonetti, N. P., & Inclusive AI Research Group. (2026). Accent related errors in clinical speech transcription and a LLM-based remedy. *npj Digital Medicine, 9*, 297. https://doi.org/10.1038/s41746-026-02490-z
10. Indriani, K. S. (2025). Communication strategies in a medical setting: Overcoming language barriers at the Pain Clinic of RSUD Genteng Banyuwangi. *International Journal of Multilingual Education and Applied Linguistics, 2*(2). https://doi.org/10.61132/ijmeal.v2i2.339
11. Karliner, L. S., Jacobs, E. A., Chen, A. H., & Mutha, S. (2007). Do professional interpreters improve clinical care for patients with limited English proficiency? A systematic review of the literature. *Health Services Research, 42*(2), 727–754. https://doi.org/10.1111/j.1475-6773.2006.00629.x
12. Kementerian Kesehatan RI. (2022). *Peraturan Menteri Kesehatan Nomor 24 Tahun 2022 tentang Rekam Medis*. https://peraturan.go.id/id/permenkes-no-24-tahun-2022
13. Kementerian Pendidikan Tinggi, Sains, dan Teknologi. (2026). *Panduan PIMNAS ke-39 tahun 2026*. https://pimnas39.undip.ac.id/wp-content/uploads/2026/10/Panduan-PIMNAS_39_2026.pdf
14. Khoong, E. C., et al. (2025). Evaluation of the accuracy and safety of machine translation of patient-specific discharge instructions: a comparative analysis. *BMJ Quality & Safety*. https://doi.org/10.1136/bmjqs-2024-018384
15. Kreienbrinck, A., Hanft-Robert, S., Forray, A. I., Nozewu, A., & Mösko, M. (2025). Usability of technological tools to overcome language barriers in healthcare – a scoping review. *Archives of Public Health, 83*, 52. https://doi.org/10.1186/s13690-025-01543-1
16. Kumar, S., et al. (2025). *ASR under the stethoscope: Evaluating biases in clinical speech recognition across Indian languages*. arXiv:2512.10967. https://arxiv.org/abs/2512.10967
17. Lewis, P., et al. (2020). *Retrieval-augmented generation for knowledge-intensive NLP tasks*. NeurIPS 2020. https://arxiv.org/abs/2005.11401
18. Martos, M., et al. (2025). Accuracy of artificial intelligence vs professionally translated discharge instructions. *JAMA Network Open, 8*(9), e2532312. https://doi.org/10.1001/jamanetworkopen.2025.32312
19. Mathie, A., & Cunningham, G. (2003). From clients to citizens: Asset-based community development as a strategy for community-driven development. *Development in Practice, 13*(5), 474–486. https://doi.org/10.1080/0961452032000125857
20. Merx, R., Mahmudi, A., Langford, K., de Araujo, L. A., & Vylomova, E. (2024). *Low-resource machine translation through retrieval-augmented LLM prompting: A study on the Mambai language*. EURALI 2024, 1–11. https://aclanthology.org/2024.eurali-1.1
21. Natsir, N., Asyima, Hermansyah, S., & Anggraini, A. S. (2026). Media instruksi medis bilingual Indonesia–Bugis dan Indonesia–Makassar dengan glosarium istilah biomedis serapan bahasa Inggris. *Concept: Journal of Social Humanities and Education, 5*(3), 100–108. https://doi.org/10.55606/concept.v5i3.3070
22. Ng, R., et al. (2025). *SEA-LION: Southeast Asian languages in one network*. IJCNLP-AACL 2025, 512–526. https://aclanthology.org/2025.ijcnlp-long.30
23. Nigatu, H. H., Mehandru, N., Abadi, N. H., Gebremeskel, B., Alaa, A., & Choudhury, M. (2025). *Viability of machine translation for healthcare in low-resourced languages*. EMNLP 2025, 10584–10598. https://aclanthology.org/2025.emnlp-main.535
24. Owen, L., Tripathi, V., Kumar, A., & Ahmed, B. (2024). *Komodo: A linguistic expedition into Indonesia's regional languages*. arXiv:2403.09362. https://arxiv.org/abs/2403.09362
25. Prayoga, M. B., Ermawan, B. R., Fadhillah, A. R., Farizi, M. N., & Utami, E. (2026). Evaluating machine translation models and LLMs for Indonesian–Javanese translation across speech levels. *Journal of Applied Informatics and Computing, 10*(2), 1549–1560. https://jurnal.polibatam.ac.id/index.php/JAIC/article/view/12326
26. PIMNAS 39 UNDIP. (2026). *Malam penutupan PIMNAS ke-39 umumkan peraih penghargaan*. https://pimnas39.undip.ac.id/malam-penutupan-pimnas-ke-39-umumkan-peraih-penghargaan
27. Pusat Prestasi Nasional. (2024). *Pengumuman peserta PIMNAS ke-37 tahun 2024* [PDF]. https://pusatprestasinasional.kemendikdasmen.go.id/uploads/lampiran/Pengumuman%20peserta%20PIMNAS%20ke%2037%20tahun%202024%20RILIS.pdf
28. Sami, K. M. J., Sumit, D., Hossain, A., & Sadeque, F. (2025). *A comparative analysis of retrieval-augmented generation techniques for Bengali standard-to-dialect machine translation using LLMs*. BanglaLP 2025, 266–279. https://aclanthology.org/2025.banglalp-1.22
29. Setiawan, D. S., Merx, R., & Lau, J. H. (2026). *Context volume drives performance: Tackling domain shift in extremely low-resource translation via RAG*. LoResMT 2026. https://aclanthology.org/2026.loresmt-1.7
30. Simbelmawa. (2025). *Pengumuman peserta PIMNAS ke-38 tahun 2025*. https://simbelmawa.kemdiktisaintek.go.id/portal/pengumuman-peserta-pimnas-ke-38-tahun-2025
31. Simbelmawa. (2026a). *Panduan PKM-PM 2026*. https://simbelmawa.kemdiktisaintek.go.id/portal/wp-content/uploads/2026/03/PKM-PM-2026_fix.pdf
32. Simbelmawa. (2026b). *Undangan pelaksanaan PIMNAS ke-39 tahun 2026* [PDF]. https://simbelmawa.kemdiktisaintek.go.id/portal/wp-content/uploads/2026/10/PKM-2026-PIMNAS-Peserta-Publish-ttd.pdf
33. Tage, P. K. S., Djogo, H. M. A., Letor, Y. M. K., Bina, M. Y., & Rahmawati. (2021). Nurses' communicating with patients in peripheral and border areas in Indonesia: A phenomenology study. *Jurnal Keperawatan Padjadjaran, 9*(3), 224–231. https://doi.org/10.24198/jkp.v9i3.1931
34. Tan, W., & Zhu, K. (2024). *NusaMT-7B: Machine translation for low-resource Indonesian languages with large language models*. arXiv:2410.07830. https://arxiv.org/abs/2410.07830
35. Undang-Undang Republik Indonesia Nomor 27 Tahun 2022 tentang Pelindungan Data Pribadi. https://peraturan.bpk.go.id/Details/229798/uu-no-27-tahun-2022
36. Universitas Gadjah Mada, Departemen Teknik Nuklir dan Teknik Fisika. (2024). *Mahasiswa DTNTF UGM raih sejumlah medali pada ajang PIMNAS ke-37*. https://tf.ugm.ac.id/2024/11/25/dtntf-pimnas-37
37. Universitas Negeri Semarang. (2025). *Tim PKM-PM UNNES sukses bawa pulang dua medali perak dari PIMNAS 38*. https://unnes.ac.id/tim-pkm-pm-unnes-sukses-bawa-pulang-dua-medali-perak-dari-pimnas-38
38. Wallerstein, N., & Duran, B. (2010). Community-based participatory research contributions to intervention research: the intersection of science and practice to improve health equity. *American Journal of Public Health, 100*(Suppl 1), S40–S46. https://doi.org/10.2105/AJPH.2009.184036
39. Wang, R.-C., Yang, C.-K., Yang, T.-C., & Tseng, Y.-X. (2026). Hybrid dictionary–retrieval-augmented generation–large language model for low-resource translation. *Engineering Proceedings, 120*(1), 52. https://doi.org/10.3390/engproc2025120052
40. Winata, G. I., et al. (2023). *NusaX: Multilingual parallel sentiment dataset for 10 Indonesian local languages*. EACL 2023, 815–834. https://aclanthology.org/2023.eacl-main.57
41. World Health Organization. (2021). *Ethics and governance of artificial intelligence for health: WHO guidance*. https://www.who.int/publications/i/item/9789240029200
42. World Health Organization. (2023). *Ethics and governance of artificial intelligence for health: Guidance on large multi-modal models*. https://www.who.int/publications/i/item/9789240084759
43. Yen, P. H., & Leasure, A. R. (2019). Use and effectiveness of the teach-back method in patient education and health outcomes. *Federal Practitioner, 36*(6), 284–289. https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6590951/
44. Zoraya, S. I., & Azhar, A. A. B. (2024). Medical English training for healthcare personnel at Nipah Community Health Center, North Lombok District, to overcome language barriers. *Sarwahita, 21*(2). https://doi.org/10.21009/sarwahita.212.5

## Lampiran A. Peta Sumber

| Klaim utama | Sumber |
|---|---|
| 718 bahasa daerah | Badan Bahasa (2022) |
| 74,77% menggunakan bahasa daerah di rumah | BPS (2024) |
| Hambatan bahasa di puskesmas | Tage et al. (2021); Dewi et al. (2025); Natsir et al. (2026) |
| Hambatan bahasa berdampak pada keselamatan pasien | Divi et al. (2007); Karliner et al. (2007) |
| Intervensi bilingual meningkatkan pemahaman | Natsir et al. (2026) |
| Model bahasa daerah tersedia | Winata et al. (2023); Owen et al. (2024); Tan & Zhu (2024); Ng et al. (2025) |
| Register Jawa masih sulit | Prayoga et al. (2026) |
| RAG membantu terjemahan low-resource | Merx et al. (2024); Sami et al. (2025); Setiawan et al. (2026); Wang et al. (2026) |
| Terjemahan medis AI belum aman | Khoong et al. (2025); Martos et al. (2025); Nigatu et al. (2025) |
| Human-in-the-loop efektif | Brewster et al. (2025) |
| ASR klinis bias | Kumar et al. (2025); Fatapour et al. (2026) |
| Pemberdayaan partisipatif | Mathie & Cunningham (2003); Wallerstein & Duran (2010) |
| Teach-back | Yen & Leasure (2019) |
| Etika AI kesehatan | WHO (2021); WHO (2023) |
| Privasi data kesehatan | UU 27/2022; Permenkes 24/2022 |
| Aturan PKM-PM | Simbelmawa (2026a) |
| Tren PIMNAS PM | Daftar peserta resmi PIMNAS 37–39; berita UGM, Unnes, PIMNAS 39 UNDIP |

## Lampiran B. Batasan Analisis

1. Ini **bukan systematic review**. Sumber dipilih berdasarkan relevansi, kualitas, dan aksesibilitas; pencarian tidak dilakukan di semua database.
2. Daftar peserta PIMNAS 37–39 digunakan untuk analisis tren, bukan untuk klaim bahwa tidak ada studi lain di luar PIMNAS.
3. Beberapa sumber 2026 masih sangat baru; pembaca perlu memeriksa versi final dan peer review.
4. Tren PIMNAS dianalisis secara kualitatif dari judul, tema, dan capaian; bukan sensus sistematis atau coding manual oleh dua penilai.
5. Analisis kelayakan bersifat ex-ante; validasi sesungguhnya baru bisa dilakukan setelah diagnosis mitra dan uji lapangan.
6. Contoh judul PKM-PM diambil dari daftar peserta resmi dan berita kampus; beberapa judul mungkin telah disunting pada laporan akhir.

## Lampiran C. Checklist Proposal PKM-PM

- [ ] Mitra puskesmas dan komunitas sudah sepakat.
- [ ] Surat kesediaan mitra sudah ada.
- [ ] Masalah prioritas mitra didokumentasikan dengan data baseline.
- [ ] Program pemberdayaan jelas: pelatihan, pendampingan, kaderisasi.
- [ ] Ada peran nyata masyarakat dalam perencanaan dan pelaksanaan.
- [ ] Ada Buku Pedoman Mitra yang akan dihasilkan.
- [ ] Ada media bilingual/frasa tervalidasi.
- [ ] Ada rencana evaluasi pre-post dan FGD.
- [ ] Ada rencana keberlanjutan dan serah terima.
- [ ] Ada protokol etik, consent, dan perlindungan data.
- [ ] Ada rencana mitigasi kesalahan medis.
- [ ] Judul maksimal 20 kata, tanpa akronim tidak baku.
- [ ] Luaran wajib dan tambahan sudah direncanakan.
- [ ] Anggaran realistis dan sesuai panduan.
- [ ] Timeline 5 bulan realistis.
- [ ] Peran setiap anggota tim jelas.

## Lampiran D. Kerangka Proposal PKM-PM

| Bagian | Isi yang perlu ditulis | Kaitkan dengan ide ini |
|---|---|---|
| Judul | Maks. 20 kata, tanpa akronim tidak baku | “Pemberdayaan Petugas dan Kader dalam Komunikasi Kesehatan Inklusif Berbasis Media Penerjemah Bahasa Daerah di Puskesmas …” |
| Bab 1 Pendahuluan | Latar belakang, masalah mitra, tujuan, manfaat, urgensi | Data bahasa daerah, hambatan komunikasi, risiko kesalahan medis |
| Bab 2 Gambaran Umum Masyarakat Mitra | Profil puskesmas, demografi, bahasa, masalah prioritas, aset | Peta bahasa, jumlah pasien penutur bahasa daerah, kader/posyandu yang ada |
| Bab 3 Metode Pelaksanaan | Diagnosis, perencanaan, pelatihan, pendampingan, evaluasi | PAR/CBPR, co-design, pelatihan petugas/kader, teach-back |
| Bab 4 Hasil dan Pembahasan | Hasil kegiatan, partisipasi, luaran, dampak | Pre-post, observasi, FGD, usability |
| Bab 5 Potensi Hasil | Manfaat sosial, keberlanjutan, pengembangan | SOP, kader champion, Buku Pedoman Mitra |
| Bab 6 Rencana Tahap Berikutnya | Upaya mencapai target 100% dan keberlanjutan | Monitoring 3–6 bulan, refresher training |
| Lampiran | Surat mitra, denah, biodata, anggaran, jadwal, dokumentasi | Surat puskesmas/komunitas, peta lokasi, RAB, timeline |

**Saran proporsi narasi:** 60–70% program pemberdayaan, 20–30% media/teknologi, 10% evaluasi dan keberlanjutan.
