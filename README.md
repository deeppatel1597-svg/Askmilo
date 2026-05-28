# 🤖 Ask Milo — AI Business Consulting Platform (v2.1)

> Your On-Demand AI Consultant powered by Google Gemini

A full-stack web application built with **React + Vite** (frontend) and **Node.js + Express + MongoDB** (backend).

---

## 🚀 What's in v2.1 (this release)

| Feature | Status |
|---------|--------|
| ✅ Stripe Payment Gateway | Checkout sessions + webhooks + billing portal |
| ✅ Email Notifications | Welcome, subscription, reset, expiry reminders, contact ack |
| ✅ Password Forgot/Reset | Secure token-based reset (1hr expiry) |
| ✅ Streaming AI Responses | Real-time SSE token streaming |
| ✅ File Upload & Document Analysis | PDF/TXT with 80K char context (10x increase) |
| ✅ Blog CMS (Admin) | Create, edit, publish/unpublish posts |
| ✅ Blog Public Page | Live API fetch, search, categories, pagination, detail view |
| ✅ Subscription Enforcement | Trial/expiry + plan message limits enforced |
| ✅ Monthly Usage Reset (Cron) | Auto-reset messagesThisMonth |
| ✅ Expiry Reminder Emails | 7-day warning emails |
| ✅ Admin Stats Dashboard | Users, MRR estimate, recent signups, blog count |
| ✅ Admin Prompts Tab | Full CRUD prompt management in admin panel |
| ✅ Prompt Library Generate | "Generate with Milo" button — instant AI response in modal |
| ✅ Subscription Cancel | Cancel plan with confirmation |
| ✅ Billing Portal (Stripe) | Manage billing via Stripe Customer Portal |
| ✅ Plan Message Limits | Per-plan monthly limits enforced server-side |
| ✅ File Type Validation | Magic byte validation (not just mimetype) |
| ✅ Archive Conversations | Archive chats from sidebar |
| ✅ Contact Form | Sends ack email + notifies admin |

---

## 📁 Project Structure

```
askmilo/
├── frontend/              # React 18 + Vite + Tailwind CSS
│   └── src/
│       ├── pages/         # All page components
│       ├── components/    # Reusable UI components
│       ├── services/      # API service layer (axios)
│       └── store/         # Zustand state management
│
└── backend/
    └── src/
        ├── server.js              # Entry point
        ├── controllers/           # Route handlers
        ├── models/                # Mongoose models
        ├── routes/                # Express routes
        ├── middleware/            # Auth middleware
        └── services/
            ├── gemini.service.js  # AI + streaming + doc analysis
            ├── email.service.js   # Nodemailer email service
            └── cron.service.js    # Scheduled jobs
```

---

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- MongoDB (local or Atlas)
- Google Gemini API key (required)
- Gmail app password (for emails — optional but recommended)

### 1. Backend Setup

```bash
cd backend
npm install
cp .env.example .env
# Edit .env — minimum required: MONGODB_URI, JWT_SECRET, GEMINI_API_KEY
npm run dev
# Server: http://localhost:5000
```

### 2. Frontend Setup

```bash
cd frontend
npm install
npm run dev
# App: http://localhost:3000
```

### 3. Run both at once (from root)

```bash
npm install      # installs concurrently
npm run dev      # runs both frontend + backend
```

---

## 💳 Stripe Setup (optional)

Without Stripe keys, the app uses a **simulated purchase flow** — perfect for development.

To enable real payments:
1. Create account at stripe.com
2. Copy Secret Key to `STRIPE_SECRET_KEY`
3. Create 5 products (one per plan) in Stripe Dashboard → Products
4. Copy each Price ID to `.env`
5. For webhooks: `stripe listen --forward-to localhost:5000/api/subscriptions/webhook`

---

## 📧 Email Setup (Gmail)

1. Enable 2FA on Gmail
2. Google Account → Security → App Passwords → Create for "Mail"
3. Set `GMAIL_USER` and `GMAIL_APP_PASSWORD` in `.env`

---

## 📊 Plan Message Limits

| Plan | Monthly Limit |
|------|--------------|
| Free / Trial | 20 messages |
| Student | 300 messages |
| Team (1-5) | 500 messages |
| Consultant | 1,000 messages |
| Team (6-49) | 2,000 messages |
| Team (50+) | Unlimited |

---

## ⏰ Scheduled Jobs

| Job | Schedule | Purpose |
|-----|----------|---------|
| Expiry Reminders | Daily 9am | Email users 7 days before expiry |
| Mark Expired | Every hour | Set expired subscriptions |
| Monthly Reset | 1st of month | Reset `messagesThisMonth` |

---

## 🔒 Security Highlights

- JWT auth (7d expiry), bcrypt(12), Helmet, CORS, rate limiting
- Subscription + message limits checked server-side on every chat
- Password reset via SHA-256 hashed crypto token (1hr expiry)
- File validation with magic bytes (not just MIME type spoofing)
- Google OAuth token parsed immediately, never stored in URL
- Email enumeration protection on forgot-password endpoint

---

## 📦 Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, Vite, Tailwind CSS |
| State | Zustand + React Query |
| AI | Google Gemini 1.5 Flash (streaming) |
| Backend | Node.js, Express |
| Database | MongoDB + Mongoose |
| Auth | JWT + Passport Google OAuth |
| Payments | Stripe Checkout + Webhooks + Portal |
| Email | Nodemailer (Gmail / SMTP) |
| Jobs | node-cron |
| Security | Helmet, CORS, Rate Limiting, file-type |

---

© Ask Milo Pvt Ltd. All rights reserved 2026
