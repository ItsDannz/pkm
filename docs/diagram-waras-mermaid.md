# Diagram Mermaid Sistem WARAS

> File ini berisi **kode Mermaid mentah** dalam blok Markdown.  
> Buka di editor yang mendukung Mermaid (VS Code + ekstensi Markdown Preview Mermaid, Obsidian, GitHub, Notion) agar blok ```mermaid dirender menjadi diagram.  
> Jika aplikasi chat Anda otomatis mengubah ```mermaid menjadi diagram, copy isi file ini dari editor, bukan dari tampilan chat.

---

## 1. Arsitektur sistem

```mermaid
flowchart TB
    UI["PWA atau Android<br/>UI, tombol suara, audio playback"] -->|teks atau audio| API["FastAPI"]
    API -->|suara| ASR["ASR Service<br/>Omnilingual 1B mad_Latn atau MMS-1B mad"]
    API -->|teks| ORCH["Orchestrator"]
    ASR -->|teks dan confidence| ORCH
    ORCH --> SAFE["Safety Filter<br/>red flag, dosis, diagnosis, PII"]
    SAFE -->|aman| INTENT["Intent Classifier"]
    SAFE -->|red flag atau berisiko| RESP["Formatter / template eskalasi + disclaimer"]
    INTENT --> RET["Retriever<br/>BM25/FTS5 + BGE-M3 + RapidFuzz"]
    RET --> DB["SQLite FTS5<br/>korpus tervalidasi + log anonim"]
    RET -->|top-k| GEN["Generator Jawaban<br/>template atau LLM Komodo-7B<br/>hanya dengan konteks retrieval"]
    RET -->|entri langsung| RESP
    GEN --> RESP
    RESP --> TTS["Audio / TTS<br/>rekaman penutur asli atau MMS-TTS mad"]
    TTS --> AUD["File audio"]
    RESP -->|teks| OUT["Respons ke pengguna<br/>teks + audio + disclaimer"]
    TTS -->|audio| OUT
    ORCH -.->|log anonim| DB
```

## 2. Alur input suara

```mermaid
sequenceDiagram
    autonumber
    actor K as Kader atau Pasien
    participant UI as PWA atau Android
    participant API as FastAPI
    participant ASR as ASR Service
    participant SF as Safety Filter
    participant R as Retriever
    participant LLM as LLM Opsional
    participant TTS as Audio dan TTS

    K->>UI: Tekan tombol suara dan pilih bahasa
    UI->>UI: Rekam audio 3 sampai 10 detik
    UI->>API: POST /asr audio
    API->>ASR: Transkripsi bahasa Madura
    ASR-->>API: Teks dan confidence
    alt confidence rendah
        API-->>UI: Ulangi atau ketik
    else confidence cukup
        API->>SF: Cek red flag, dosis, diagnosis, PII
        alt red flag
            SF-->>API: Eskalasi
            API-->>UI: Instruksi hubungi petugas
        else aman
            API->>R: Cari di korpus tervalidasi
            R-->>API: Top-k entri dan skor
            alt retrieval cukup
                opt LLM diaktifkan
                    API->>LLM: Susun jawaban dari konteks
                    LLM-->>API: Jawaban terstruktur
                end
                API->>TTS: Siapkan audio
                TTS-->>API: File audio
                API-->>UI: Teks, audio, disclaimer
            else retrieval rendah
                API-->>UI: Minta klarifikasi atau eskalasi
            end
        end
    end
```

## 3. Alur input teks dan safety

```mermaid
flowchart TD
    A["Input teks Indonesia atau Madura"] --> B["Normalisasi<br/>lowercase dan varian ejaan"]
    B --> C["Pilih atau deteksi bahasa"]
    C --> D{"Safety Filter"}
    D -->|red flag| E["Eskalasi ke petugas<br/>tanpa LLM"]
    D -->|dosis atau diagnosis| F["Template: tanyakan petugas"]
    D -->|aman| G["Intent dan Retrieval<br/>BM25/FTS5 + fuzzy + BGE-M3"]
    G --> H{"Skor retrieval cukup?"}
    H -->|tidak| I["Minta klarifikasi atau eskalasi"]
    H -->|ya| J{"Perlu LLM untuk merangkai jawaban?"}
    J -->|tidak| K["Tampilkan entri dan template"]
    J -->|ya| L["LLM dengan konteks retrieval<br/>output JSON"]
    L --> M["Guardrail dan disclaimer"]
    K --> M
    M --> N["Teks, audio, sumber"]
    E --> N
    F --> N
    I --> N
    N --> O["Log anonim dan feedback"]
```

## 4. Deployment dan mode offline

```mermaid
flowchart TB
    PWA["PWA di iPhone atau Android"] -->|HTTPS lokal| API["FastAPI"]
    API --> ASR["ASR Madura"]
    API --> RET["BM25 dan BGE-M3"]
    API --> LLM["Komodo-7B 4-bit"]
    API --> TTS["Audio dan TTS"]
    RET --> DB["SQLite FTS5"]
    PWA -.->|tanpa server| OFF["Mode offline PWA<br/>kamus, BM25, template, audio"]
```
