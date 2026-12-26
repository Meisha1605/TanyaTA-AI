# TanyaTA-AI
### AI Chatbot Berbasis Retrieval-Augmented Generation (RAG) untuk Panduan Penulisan Tugas Akhir

TanyaTA-AI merupakan aplikasi chatbot berbasis Artificial Intelligence (AI) yang dikembangkan menggunakan pendekatan **Retrieval-Augmented Generation (RAG)**. Aplikasi ini dirancang untuk membantu mahasiswa memperoleh informasi mengenai Panduan Penulisan Ilmiah Tugas Akhir Skripsi melalui interaksi percakapan.

Sistem memanfaatkan dokumen Panduan Penulisan Ilmiah Tugas Akhir Skripsi sebagai *knowledge base*. Informasi dari dokumen diproses menjadi embedding dan disimpan ke dalam Supabase Vector Store. Ketika pengguna mengajukan pertanyaan, AI Agent melakukan pencarian informasi yang relevan sebelum menghasilkan jawaban menggunakan Google Gemini.

## Fitur Utama

- **Document Processing:** Mengambil dan memproses dokumen PDF dari Google Drive.
- **Text Embedding:** Mengubah informasi dokumen menjadi representasi vektor menggunakan Google Gemini Embeddings.
- **Vector Database:** Menyimpan dan mengelola embedding menggunakan Supabase Vector Store.
- **Semantic Retrieval:** Mencari informasi relevan melalui tool `pencarian_skripsi`.
- **AI-Powered Response:** Menghasilkan jawaban menggunakan Google Gemini Chat Model.
- **Conversation Memory:** Mempertahankan konteks percakapan menggunakan PostgreSQL Chat Memory.
- **Web Chat Interface:** Menyediakan antarmuka chatbot yang dapat diakses melalui browser.

## Teknologi yang Digunakan

| Teknologi | Fungsi |
|---|---|
| n8n Self-Host | Workflow automation dan integrasi AI |
| Google Drive | Penyimpanan dokumen sumber |
| Google Gemini Embeddings | Menghasilkan embedding dokumen |
| Google Gemini Chat Model | Menghasilkan jawaban chatbot |
| Supabase Vector Store | Penyimpanan embedding dan retrieval |
| PostgreSQL | Penyimpanan riwayat percakapan |
| GitHub | Dokumentasi dan penyimpanan workflow |

## Arsitektur Sistem

TanyaTA-AI menggabungkan proses pengolahan dokumen (*RAG Pipeline*) dan proses interaksi chatbot (*RAG AI Agent*) dalam **satu workflow n8n**.

### 1. Document Ingestion

Tahap ini digunakan untuk mengolah dokumen sumber menjadi knowledge base.

1. Workflow mengambil dokumen PDF dari Google Drive.
2. Default Data Loader memuat dan memproses dokumen.
3. Google Gemini Embeddings mengubah konten dokumen menjadi representasi vektor.
4. Supabase Vector Store menyimpan dokumen beserta embedding ke dalam tabel `documents`.

### 2. Retrieval and AI Generation

Tahap ini digunakan ketika pengguna mengajukan pertanyaan kepada chatbot.

1. Chat Trigger menerima pesan dari pengguna.
2. AI Agent memproses pertanyaan.
3. Tool `pencarian_skripsi` melakukan pencarian informasi relevan pada Supabase Vector Store.
4. Google Gemini Chat Model mengolah konteks hasil pencarian untuk menghasilkan jawaban.
5. PostgreSQL Chat Memory menyimpan riwayat percakapan agar konteks interaksi dapat dipertahankan.
6. Jawaban ditampilkan melalui Web Chat.

## Alur Workflow

**Document Ingestion:**

Google Drive → Download File → Default Data Loader → Google Gemini Embeddings → Supabase Vector Store

**Chatbot Interaction:**

Chat Trigger → AI Agent → Google Gemini Chat Model

Komponen pendukung AI Agent:
- `pencarian_skripsi` → Supabase Vector Store
- PostgreSQL Chat Memory → Penyimpanan riwayat percakapan

## Pengujian Sistem

Pengujian dilakukan menggunakan dua skenario utama:

| Skenario | Hasil |
|---|---|
| Pertanyaan mengenai unsur-unsur judul Tugas Akhir yang tersedia dalam dokumen | Berhasil dijawab berdasarkan knowledge base |
| Pertanyaan mengenai biaya pendaftaran yang tidak tersedia dalam dokumen | Chatbot memberikan respons bahwa informasi belum ditemukan |

Pengujian dilakukan melalui canvas n8n dan antarmuka Web Chat. Hasil pengujian menunjukkan bahwa sistem dapat mengambil informasi yang relevan dan membatasi jawaban ketika informasi tidak tersedia dalam sumber pengetahuan.

## Repository Structure

```text
TanyaTA-AI/
│
├── README.md
│
├── workflow/
│   └── AI-Chatbot-RAG-Panduan-Tugas-Akhir.json
│
├── docs/
│   ├── architecture.md
│   └── implementation.md
│
├── screenshots/
│   ├── workflow/
│   ├── database/
│   ├── testing/
│   └── web-chat/
│
├── LICENSE
└── .gitignore
```

## Demo

**Web Chat:**  
https://n8n-der7cwczs9en.jkt6.sumopod.my.id/webhook/895bd274-03f7-4db0-a30b-9ce867175f44/chat

## Workflow Documentation

File workflow JSON tersedia pada folder `workflow/`. File tersebut mendokumentasikan integrasi proses document ingestion dan AI chatbot dalam satu workflow n8n.

## Batasan Sistem

- Knowledge base dibatasi pada dokumen Panduan Penulisan Ilmiah Tugas Akhir Skripsi yang digunakan dalam implementasi.
- Jawaban chatbot bergantung pada informasi yang tersedia dan berhasil ditemukan melalui proses retrieval.
- Informasi di luar cakupan dokumen tidak dijadikan dasar untuk menghasilkan jawaban faktual.

## Developer

**Meisha Bongi Teluma**

GitHub: [@Meisha1605](https://github.com/Meisha1605)

Repository: [TanyaTA-AI](https://github.com/Meisha1605/TanyaTA-AI)

---

*Developed as an AI Agent implementation project using n8n and Retrieval-Augmented Generation (RAG).* 
