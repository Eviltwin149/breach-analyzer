markdown
# 🛡️ Email Breach Analyzer

A privacy-first email breach checker that shows users which companies have exposed their data — **without storing the email address**.

## 🚀 Live Demo
[Check it live here](https://YOUR-LIVE-URL-HERE)

## ✨ Features
- Checks email breaches using the **XposedOrNot API**
- Proxies requests securely through a **Cloudflare Worker** (keeps frontend clean & handles CORS)
- Zero email storage — checks happen in real time
- Fully responsive, lightweight Vanilla JS UI
- Shows affected companies and breach details clearly

## 🛠️ Tech Stack
- **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES6+)
- **Backend / Proxy:** Cloudflare Workers (serverless)
- **API:** XposedOrNot Breach API

## 🔄 How It Works
1. User enters an email address in the browser.
2. Frontend sends a request to the Cloudflare Worker endpoint.
3. Worker forwards the request to XposedOrNot API and normalizes the response.
4. Breach results are displayed to the user — nothing is saved or logged.

## 🔐 Security & Privacy
- No email addresses are stored in a database or logs.
- API calls are proxied through Cloudflare Workers to manage CORS and keep the architecture serverless.
- Built with security-first principles aligned with Cybersecurity & Data Protection best practices.

## 📦 Deployment
- Frontend: Static deployment on Netlify / Vercel / Cloudflare Pages
- Backend: Cloudflare Worker
