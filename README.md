# AI Mastery Blueprint — Sales Funnel

A complete, high-converting sales funnel for the AI Mastery Blueprint PDF guide.

## 📁 File Structure

```
/
├── index.html          ← Main sales landing page
├── checkout.html       ← Order summary / bridge page
├── thankyou.html       ← Post-purchase download page
└── AI_Mastery_Blueprint.pdf  ← The product (upload this!)
```

## 🚀 Deploy to GitHub Pages (Step-by-Step)

### Step 1 — Create Your Repository
1. Go to [github.com](https://github.com) and sign in
2. Click the **+** icon → **New repository**
3. Name it: `ai-mastery-blueprint` (or anything you like)
4. Set to **Public**
5. Click **Create repository**

### Step 2 — Upload Your Files
1. In your new repo, click **Add file** → **Upload files**
2. Upload ALL files:
   - `index.html`
   - `checkout.html`
   - `thankyou.html`
   - `AI_Mastery_Blueprint.pdf`
3. Click **Commit changes**

### Step 3 — Enable GitHub Pages
1. Go to your repo **Settings** tab
2. Scroll to **Pages** in the left sidebar
3. Under **Source**, select **Deploy from a branch**
4. Select branch: **main** · folder: **/ (root)**
5. Click **Save**

### Step 4 — Get Your Live URL
- Your funnel will be live at:
  `https://YOUR-USERNAME.github.io/ai-mastery-blueprint/`
- GitHub Pages takes **2–5 minutes** to go live after enabling

---

## 💳 Stripe Payment Link
Your Stripe payment link is already wired into all pages:
```
https://buy.stripe.com/cNi9AT1mYd9I1h1cx900005
```

## ✅ Post-Purchase Setup (Important!)
In your **Stripe Dashboard**:
1. Go to **Payment Links** → click your link → **Settings**
2. Under **After payment**, set the confirmation page to:
   `https://YOUR-USERNAME.github.io/ai-mastery-blueprint/thankyou.html`
3. This redirects buyers to your download page automatically after payment

---

## 📧 Update Your Support Email
In `thankyou.html`, replace `support@aimastery.com` with your real email.

## 🔗 Share URL for Sharing Buttons  
In `thankyou.html`, replace `[YOUR_URL]` in the social share links with your live GitHub Pages URL.

---

## 🏗️ Funnel Flow
```
Landing Page (index.html)
        ↓
Checkout Bridge (checkout.html)
        ↓
Stripe Payment (buy.stripe.com)
        ↓
Thank You / Download (thankyou.html)
```

---

## 📊 Conversion Optimization Tips
- Drive traffic to `index.html` — never directly to Stripe
- The checkout bridge page reduces cart abandonment
- The countdown timer creates urgency (resets per session)
- Update testimonials with real customer feedback as it comes in

---

*Built with pure HTML/CSS — no frameworks, no dependencies, loads instantly on any device.*
