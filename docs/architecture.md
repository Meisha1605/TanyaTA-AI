# System Architecture — TanyaTA-AI

## 1. Overview

TanyaTA-AI menggunakan pendekatan Retrieval-Augmented Generation (RAG) untuk mengintegrasikan pencarian informasi berbasis dokumen dengan kemampuan generative AI.

Sistem dibangun menggunakan n8n sebagai platform workflow automation. Proses pengolahan dokumen dan interaksi chatbot digabungkan dalam satu workflow sehingga pengelolaan sistem dapat dilakukan melalui satu rangkaian integrasi.

Secara umum, arsitektur sistem terdiri dari dua proses utama:

1. **Document Ingestion:** Mengolah dokumen panduan menjadi knowledge base berbasis vektor.
2. **Retrieval-Augmented Generation:** Mengambil informasi relevan dari knowledge base dan menggunakannya sebagai konteks untuk menghasilkan jawaban.

## 2. System Components

Berikut komponen utama yang digunakan dalam arsitektur TanyaTA-AI.

| Komponen | Teknologi | Tanggung Jawab |
|---|---|---|
| Workflow Engine | n8n | Mengatur integrasi dan alur pemrosesan |
| Document Source | Google Drive | Menyediakan dokumen PDF |
| Document Loader | Default Data Loader | Membaca dan memproses dokumen |
| Embedding Model | Google Gemini Embeddings | Mengubah teks menjadi vektor |
| Vector Database | Supabase Vector Store | Menyimpan dan mengambil embedding |
| AI Model | Google Gemini Chat Model | Memproses konteks dan menghasilkan jawaban |
| Retrieval Tool | pencarian_skripsi | Mengambil informasi relevan dari knowledge base |
| Conversation Memory | PostgreSQL Chat Memory | Menyimpan konteks percakapan |
| User Interface | n8n Web Chat | Menjadi media interaksi pengguna |

## 3. Architecture Design

### 3.1 Document Ingestion Layer

Document Ingestion merupakan proses persiapan data sebelum digunakan oleh chatbot.

Tahapan pemrosesan:

1. **Google Drive:** Dokumen Panduan Penulisan Ilmiah Tugas Akhir Skripsi disimpan dan diakses melalui Google Drive.
2. **Document Loading:** Default Data Loader membaca dokumen PDF dan mempersiapkan konten untuk proses selanjutnya.
3. **Text Embedding:** Google Gemini Embeddings mengubah representasi teks menjadi embedding vektor.
4. **Vector Storage:** Supabase Vector Store menyimpan embedding dan informasi dokumen agar dapat digunakan dalam proses pencarian.

Hasil dari tahap ini adalah knowledge base yang dapat dimanfaatkan oleh chatbot untuk mencari informasi berdasarkan isi dokumen.

### 3.2 Retrieval Layer

Retrieval Layer bertugas menemukan informasi yang memiliki keterkaitan dengan pertanyaan pengguna.

Prosesnya meliputi:

1. Pengguna mengirimkan pertanyaan melalui Web Chat.
2. AI Agent menerima dan memahami kebutuhan informasi pengguna.
3. AI Agent menggunakan tool `pencarian_skripsi` untuk melakukan pencarian pada Supabase Vector Store.
4. Sistem mengambil informasi yang relevan sebagai konteks untuk proses pembentukan jawaban.

Proses pencarian ini menggunakan pendekatan semantic retrieval sehingga pencarian tidak hanya bergantung pada kecocokan kata secara langsung, tetapi juga keterkaitan makna informasi.

### 3.3 Generation Layer

Generation Layer bertugas menghasilkan jawaban berdasarkan konteks informasi yang berhasil ditemukan.

Google Gemini Chat Model digunakan sebagai model bahasa untuk memproses pertanyaan dan konteks hasil retrieval.

AI Agent bekerja berdasarkan System Message yang mengatur peran chatbot, ruang lingkup informasi, serta ketentuan dalam memberikan jawaban.

Sistem diarahkan untuk memberikan jawaban berdasarkan sumber pengetahuan yang tersedia dan tidak mengarang informasi ketika referensi yang dibutuhkan tidak ditemukan.

### 3.4 Conversation Memory

PostgreSQL Chat Memory digunakan untuk mempertahankan konteks percakapan pengguna.

Komponen ini memungkinkan chatbot memanfaatkan riwayat interaksi sehingga percakapan lanjutan dapat diproses dengan mempertimbangkan konteks sebelumnya.

## 4. Data Flow

Berikut gambaran aliran data dalam sistem TanyaTA-AI.

### A. Document Ingestion Flow

```text
Google Drive
     |
     v
Download PDF
     |
     v
Default Data Loader
     |
     v
Google Gemini Embeddings
     |
     v
Supabase Vector Store
     |
     v
Knowledge Base
```

### B. Chatbot Interaction Flow

```text
       User
        |
        v
    Chat Trigger
        |
        v
     AI Agent
        |
        +----------------------+
        |                      |
        v                      v
Google Gemini            pencarian_skripsi
 Chat Model                    |
        |                      v
        |              Supabase Vector Store
        |                      |
        |<---------------------+
        |
        +---- PostgreSQL Chat Memory
        |
        v
   Generated Answer
        |
        v
      Web Chat
        |
        v
       User
```

Diagram tersebut menggambarkan hubungan antarkomponen secara konseptual. Implementasi aktual mengikuti koneksi dan konfigurasi node pada workflow n8n.

## 5. Database Architecture

TanyaTA-AI menggunakan Supabase sebagai penyimpanan vector database dan PostgreSQL Chat Memory untuk pengelolaan riwayat percakapan.

### Supabase Vector Store

Digunakan untuk menyimpan representasi vektor dari dokumen panduan yang telah diproses.

Informasi yang digunakan dalam proses retrieval mencakup:

- Representasi embedding.
- Konten dokumen.
- Metadata dokumen.

Tabel yang digunakan dalam implementasi adalah `documents`.

### PostgreSQL Chat Memory

Digunakan untuk menyimpan riwayat percakapan agar chatbot dapat mempertahankan konteks interaksi.

Kedua komponen memiliki fungsi berbeda: Supabase Vector Store menangani pencarian informasi dokumen, sedangkan PostgreSQL Chat Memory menangani konteks percakapan.

## 6. AI Agent Configuration

AI Agent merupakan komponen utama yang mengatur proses interaksi antara pengguna, model bahasa, retrieval tool, dan conversation memory.

Komponen pendukungnya meliputi:

- **Chat Model:** Google Gemini Chat Model.
- **Tool:** `pencarian_skripsi`.
- **Memory:** PostgreSQL Chat Memory.

System Message digunakan untuk mengarahkan perilaku chatbot agar tetap berfokus pada informasi dalam Panduan Penulisan Ilmiah Tugas Akhir Skripsi.

## 7. System Constraints

Beberapa batasan yang diperhatikan dalam rancangan sistem:

1. Jawaban chatbot bergantung pada dokumen yang telah dimasukkan ke knowledge base.
2. Kualitas jawaban dipengaruhi oleh proses pemuatan dokumen dan pencarian informasi.
3. Informasi yang tidak tersedia dalam sumber pengetahuan tidak boleh dinyatakan sebagai fakta.
4. Riwayat percakapan dikelola secara terpisah dari penyimpanan embedding dokumen.
5. Akses ke layanan eksternal bergantung pada ketersediaan API dan konfigurasi credential yang digunakan.

## 8. Conclusion

Arsitektur TanyaTA-AI menggabungkan document ingestion, vector retrieval, generative AI, dan conversation memory dalam satu workflow n8n.

Integrasi tersebut memungkinkan dokumen panduan digunakan sebagai sumber pengetahuan chatbot sehingga mahasiswa dapat memperoleh informasi melalui interaksi percakapan.

Rancangan ini menjadi dasar implementasi sistem TanyaTA-AI sekaligus dokumentasi teknis untuk pengembangan dan pemeliharaan selanjutnya.
