# ✨ Prompt Optimizer

> One Word In → Super Prompt Out

Transform any short idea into a detailed, tool-optimized AI prompt. Supports **ChatGPT**, **Claude**, **Gemini**, and **Grok** with separate modes for **Text**, **Image**, **Audio**, and **Video** generation.

**100% Free** — Free Groq API + Free Vercel Hosting.

---

## 🚀 Deploy in 5 Minutes

### Step 1: Get a Free Groq API Key

1. Go to **[console.groq.com](https://console.groq.com)**
2. Sign up (no credit card needed)
3. Click **API Keys** → **Create API Key**
4. Copy the key (starts with `gsk_...`)

### Step 2: Push to GitHub

1. Create a **new repository** on GitHub (name it `prompt-optimizer`)
2. Run these commands:

```bash
cd prompt-optimizer
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/prompt-optimizer.git
git push -u origin main
```

### Step 3: Deploy to Vercel (Free)

1. Go to **[vercel.com](https://vercel.com)** → Sign up with GitHub
2. Click **"Add New Project"**
3. Import your `prompt-optimizer` repo
4. Before deploying, add your **Environment Variable**:
   - Click **"Environment Variables"**
   - Name: `GROQ_API_KEY`
   - Value: paste your Groq key
5. Click **Deploy**
6. Done! Your app is live at `https://prompt-optimizer-xxxxx.vercel.app`

---

## 🛠 Local Development

```bash
npm install
# Add your GROQ_API_KEY to .env.local
npm run dev
# Open http://localhost:3000
```

---

## 📁 Project Structure

```
prompt-optimizer/
├── app/
│   ├── layout.js          # HTML shell + fonts
│   ├── page.js            # Main UI (client component)
│   └── api/
│       └── generate/
│           └── route.js   # Server-side API route (Groq proxy)
├── package.json
├── next.config.js
├── .env.local             # Your GROQ_API_KEY (never committed)
└── .gitignore
```

---

## 💰 Cost Breakdown

| Service   | Cost   | What You Get                        |
| --------- | ------ | ----------------------------------- |
| Groq API  | **$0** | Free tier, Llama 3.3 70B, ~30 RPM  |
| Vercel    | **$0** | 100GB bandwidth, unlimited deploys  |
| **Total** | **$0** | Full production app, custom domain  |

---

## ⚡ How It Works

1. User enters a short prompt (even a single word)
2. Selects output type (Text/Image/Audio/Video)
3. Selects AI tool (ChatGPT/Claude/Gemini/Grok)
4. Selects tone (Professional/Creative/Casual/etc.)
5. Server sends request to Groq API (Llama 3.3 70B)
6. Returns a detailed, optimized super-prompt
7. User copies and pastes into their AI tool of choice

---

## 🔒 Security

- API key is **server-side only** (never exposed to browser)
- The `.env.local` file is git-ignored
- Vercel environment variables are encrypted

---

Built with Next.js 15 + Groq + Vercel
