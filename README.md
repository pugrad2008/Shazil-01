# Shazil React App

A clean React starter app deployed on Vercel.

## 🚀 Getting Started

### Install dependencies
```bash
npm install
```

### Run locally
```bash
npm start
```
Opens at [http://localhost:3000](http://localhost:3000)

### Build for production
```bash
npm run build
```

---

## 📦 Deploy to Vercel

### Option 1 — Vercel Dashboard (easiest)
1. Go to [vercel.com](https://vercel.com) and sign in with GitHub
2. Click **"Add New Project"**
3. Import the **Shazil-01** repository
4. Vercel auto-detects React — click **Deploy**
5. Done! Every push to `main` auto-deploys ✅

### Option 2 — Vercel CLI
```bash
npm install -g vercel
vercel login
vercel
```

---

## 📁 Project Structure

```
src/
├── components/
│   ├── Navbar.js / Navbar.css
│   ├── Hero.js / Hero.css
│   ├── Features.js / Features.css
│   └── Footer.js / Footer.css
├── App.js
├── App.css
├── index.js
└── index.css
public/
└── index.html
vercel.json
```

---

## 🔧 Push to GitHub

```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/Shazil-01/Shazil-01.git
git push -u origin main
```
