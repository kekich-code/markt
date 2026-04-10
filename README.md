# Basedmarket

A lightweight, zero-config prediction market (Polymarket clone) designed for private group chats and Discord communities. 

Built to resolve group chat debates with actual (virtual) stakes. Everyone starts with $50k. You create a market ("Will Alex push the code to prod by Friday?"), bet Yes/No, and the app handles the math.

## 🛠 Tech Stack
* **Framework:** Next.js (App Router)
* **Styling:** Tailwind CSS + shadcn/ui
* **Database:** SQLite + Prisma ORM
* **Auth:** NextAuth.js (Credentials)

## ✨ Core Features
* **Zero-Config Deployment:** Uses local SQLite. No external DB provisioning needed—just clone and run.
* **Pari-Mutuel Payouts:** Custom automated algorithm calculates dynamic odds and distributes the pool proportionally to the winning side.
* **Transparent Resolution:** Any user can resolve a market, but the resolver's identity is permanently stamped on the UI to prevent griefing.
* **Modern React:** Heavy use of Server Actions for fast, optimistic UI mutations without unnecessary API routes.

## 🚀 Quick Start
1. Clone the repo
2. `npm install`
3. `npx prisma db push`
4. `npm run dev`

Open `http://localhost:3000`. Expose via Ngrok to play with friends locally.