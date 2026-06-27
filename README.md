# 🌾 Cattle Feed Enterprise Ledger — Web App

This is a **Next.js** web app that works on Vercel with a Neon Postgres database.

---

## 🚀 Deploy to Vercel (Step-by-Step)

### Step 1 — Push to GitHub
Replace your old code with these new files (overwrite everything).
Commit and push to your GitHub repo.

### Step 2 — Set up Database Environment Variable
In your Vercel project:
1. Go to **Settings → Environment Variables**
2. Add a variable: `DATABASE_URL` = your Postgres connection string
   - If you already have `POSTGRES_URL` set, copy that same value here

### Step 3 — Redeploy
Go to your project → **Deployments** tab → click **Redeploy** on the latest deploy.

### Step 4 — Done! ✅
The app will auto-create all database tables on first load.

---

## 🖥️ Run Locally

```bash
npm install
```

Create a `.env.local` file:
```
DATABASE_URL="your_connection_string_here"
```

Then run:
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

---

## 📁 File Structure

```
/pages
  index.js                  ← Full frontend (React)
  /api
    products.js             ← GET all products, POST new product
    /products
      [id].js               ← PATCH restock, DELETE product
    checkout.js             ← POST process sale
    /order
      [id].js               ← GET order detail for invoice
    analytics.js            ← GET sales history
    crm.js                  ← GET customer ledger
/lib
  db.js                     ← Neon Postgres connection + table setup
```

---

## ✅ Features
- 🛒 **Billing** — Add to cart, checkout, generate invoice, print to PDF
- 📦 **Warehouse** — Add/restock/delete products, low stock warning
- 📊 **Analytics** — Full sales history with date filter and revenue summary
- 📋 **Customer CRM** — Search any customer by phone, see their order history
