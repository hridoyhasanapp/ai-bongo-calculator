# 🚀 Android AI Chat Application - Production Backend

A complete, production-ready Node.js & Express REST API Backend tailored for Android mobile AI Chat applications. Powered by Google Gemini API, SQLite (WAL mode), JWT Authentication, and a responsive Admin Dashboard built with React & Tailwind CSS.

---

## ✨ Features

- **📱 Android-Ready REST API**: `POST /api/chat` with conversation history support and structured JSON replies.
- **🛡️ Enterprise Security**: Helmet headers, Rate limiting (30 req/min), CORS configured for mobile clients, bcrypt password hashing, and JWT protected admin routes.
- **🤖 Dynamic Gemini Control**: Update API keys, switch models (`gemini-2.5-flash`, `gemini-2.5-pro`), adjust temperature, and customize system instructions directly from the UI without updating your Android APK!
- **🗄️ Zero-Config Database**: Embedded SQLite (`better-sqlite3`) with WAL performance mode. Easily migratable to PostgreSQL.
- **📊 Comprehensive Logging**: Tracks response time, status codes, prompt inputs, and errors.

---

## 🛠️ Tech Stack

- **Runtime**: Node.js & Express.js (TypeScript / ES Modules)
- **AI Engine**: `@google/genai` SDK
- **Database**: Embedded SQLite (`better-sqlite3`)
- **Admin Panel**: React 19, Tailwind CSS, Lucide Icons
- **Deployment**: Railway Nixpacks Ready (`railway.json`)

---

## 📦 Installation & Local Development

### 1. Clone the repository
```bash
git clone https://github.com/yourusername/android-ai-chat-backend.git
cd android-ai-chat-backend
```

### 2. Install dependencies
```bash
npm install
```

### 3. Configure Environment Variables
Copy `.env.example` to `.env`:
```bash
cp .env.example .env
```
Edit `.env` and add your Gemini API Key (optional, can also be configured inside the Admin UI).

### 4. Start Development Server
```bash
npm run dev
```
- **Backend API**: `http://localhost:3000/api/chat`
- **Admin Dashboard UI**: `http://localhost:3000`

---

## 🔑 Admin Login Credentials

When the server starts for the first time, it automatically seeds a default admin account into SQLite:

- **Username**: `admin`
- **Password**: `admin123`

> [!IMPORTANT]
> Please login to the Admin Dashboard immediately after deployment and navigate to **Security & Auth** to change your password!

---

## ☁️ Railway Deployment Guide

This project contains a pre-configured `railway.json` file for instant deployment on Railway.app.

1. **Upload to GitHub**:
   ```bash
   git add .
   git commit -m "Production release v1.0"
   git push origin main
   ```
2. **Deploy on Railway**:
   - Go to [Railway.app](https://railway.app/) and create a new project.
   - Select **Deploy from GitHub repo** and pick this repository.
   - Railway will automatically detect `railway.json`, run `npm run build`, and boot the server via `node dist/server.cjs`.
3. **Add Environment Variables in Railway**:
   - `GEMINI_API_KEY`: `AIzaSyYourKeyHere`
   - `JWT_SECRET`: `your-random-secret-string-2026`
   - `NODE_ENV`: `production`

---

## 📡 API Documentation

### POST `/api/chat`

Main endpoint used by your Android Studio application.

**Headers**:
```http
Content-Type: application/json
```

**Request Body**:
```json
{
  "message": "Explain quantum computing in one sentence.",
  "history": [
    {
      "role": "user",
      "parts": [{ "text": "Hello Gemini" }]
    },
    {
      "role": "model",
      "parts": [{ "text": "Hello! How can I assist you today?" }]
    }
  ]
}
```

**Success Response (HTTP 200)**:
```json
{
  "success": true,
  "reply": "Quantum computing harnesses quantum mechanics like superposition and entanglement to solve complex calculations exponentially faster than classical computers."
}
```

**Rate Limit Exceeded (HTTP 429)**:
```json
{
  "success": false,
  "error": "Too Many Requests",
  "message": "Rate limit exceeded. Please wait a minute before sending more chat messages."
}
```

---

## 📱 Android Studio Integration (Kotlin)

Use Retrofit in your Android mobile app to connect directly to the backend:

```kotlin
data class ChatRequest(val message: String, val history: List<Any> = emptyList())
data class ChatResponse(val success: Boolean, val reply: String?, val message: String?)

interface AIChatApiService {
    @Headers("Content-Type: application/json")
    @POST("api/chat")
    suspend fun sendMessage(@Body request: ChatRequest): Response<ChatResponse>
}

// Instantiate Retrofit
val retrofit = Retrofit.Builder()
    .baseUrl("https://your-app.up.railway.app/") // Your Railway public URL
    .addConverterFactory(GsonConverterFactory.create())
    .build()

val api = retrofit.create(AIChatApiService::class.java)
```

---

## 📂 Folder Structure

```text
├── data/                  # Embedded SQLite database folder (auto-created)
├── dist/                  # Production bundled outputs
├── src/
│   ├── database/          # SQLite schema, WAL configuration, and seeders
│   ├── middleware/        # JWT Auth, Rate Limiter, and Helmet Security
│   ├── routes/            # REST API endpoints (/api/chat, /api/admin)
│   ├── services/          # @google/genai SDK wrapper with retry logic
│   ├── App.tsx            # React Admin Panel Dashboard component
│   ├── main.tsx           # React entry point
│   └── index.css          # Tailwind CSS global stylesheet
├── .env.example           # Environment template
├── package.json           # Scripts & Dependencies
├── railway.json           # Railway Nixpacks deployment config
├── server.ts              # Express Backend & Vite Middleware server
├── tsconfig.json          # TypeScript Compiler Options
└── vite.config.ts         # Vite Bundler Config
```

---

## 📄 License

Licensed under the Apache License, Version 2.0.
