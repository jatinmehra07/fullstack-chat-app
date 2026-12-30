# Chatty — Full-Stack Realtime Chat App

A real-time **MERN + Socket.io** messaging application with JWT authentication, online user presence, media sharing via Cloudinary, and customizable DaisyUI themes.

**Live Demo:** [fullstack-chat-app-hcp3.onrender.com](https://fullstack-chat-app-hcp3.onrender.com) *(Render free tier — may take ~30–60s to wake on first visit)*

![Chatty Live Preview](./docs/preview.png)

## Key Features

- **Real-Time Messaging:** Instant bi-directional chat and online user status powered by **Socket.io**.
- **Authentication & Authorization:** Secure JWT-based login, registration, and protected routes.
- **Media Uploads:** Image attachments handled via **Cloudinary**.
- **State Management & UI:** Clean client state with **Zustand**, styled using **Tailwind CSS** and **DaisyUI** (with theme settings).

## Tech Stack

- **Frontend:** React, Vite, Tailwind CSS, DaisyUI, Zustand
- **Backend:** Node.js, Express, MongoDB, Socket.io, JWT, Cloudinary
- **Deployment:** Render (Web Service)

## Getting Started

```bash
npm run build
npm start
```

Configure the required variables in `.env` (never commit secrets):

```env
MONGODB_URI=...
PORT=5001
JWT_SECRET=...
CLOUDINARY_CLOUD_NAME=...
CLOUDINARY_API_KEY=...
CLOUDINARY_API_SECRET=...
```
