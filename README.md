# Gemini API AI – Hacktiv8 Sesi 4

Project ini merupakan implementasi **Google Gemini API (gemini-2.5-flash)** menggunakan **Node.js + Express**, dibuat sebagai bagian dari **Hacktiv8 – Sesi 4**.

Aplikasi ini mendemonstrasikan penggunaan **AI multimodal**, yaitu:

- Generate text
- Generate text dari image
- Generate text dari document
- Generate text dari audio

---

## 🚀 Teknologi yang Digunakan

- Node.js
- Express.js
- Google Gemini API (`@google/genai`)
- Multer (file upload)
- dotenv

---

## 📁 Struktur Project

```bash
.
├── index.js
├── package.json
├── .env           # tidak ikut di-commit
├── .gitignore
└── README.md
```

## 🔐 Environment Variable

Buat file .env di root project:

```bash
API_KEY=YOUR_GEMINI_API_KEY
PORT=3000
```

_⚠️ Jangan pernah commit .env ke repository_

## ▶️ Cara Menjalankan Project

**1. Install Dependencies:**

```bash
npm install
```

**2. Jalankan Server:**

```bash
node index.js
```

**3. Server akan berjalan di:**

```bash
http://localhost:3000
```
