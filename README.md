# AquaPure — Water Purifier Store 💧

A full-stack-style e-commerce app for a water purifier business: **Customer store, Dealer wholesale portal, Admin dashboard, and an AI Instagram Post Studio** — built for the Califnco Round 1 assignment. One codebase runs as a website (Vercel), and as an Android app via Capacitor.

> AI coding tools were used to build this, as explicitly allowed in the assignment brief.

## 🔑 Demo logins (one-tap buttons on the login screen)

| Role | Email | Password |
|---|---|---|
| Customer | `customer@aquapure.demo` | `demo123` |
| Dealer (approved) | `dealer@aquapure.demo` | `demo123` |
| Admin | `admin@aquapure.demo` | `demo123` |
| Dealer (pending approval demo) | `faiz@example.com` | `demo123` |

Razorpay **test** payment: card `4111 1111 1111 1111`, any future expiry, any CVV. No real money moves.

## ✨ Features

**Customer**
- 54 products (RO, UV, alkaline purifiers, filters, spare parts, AMC plans) with search, category filters, sort by price/rating, ratings, MRP strike-through and stock badges
- Product detail modal + **image zoom/lightbox**, quantity picker
- Cart with GST (18% included) breakup, free-delivery threshold, totals in ₹
- Checkout with **OpenStreetMap address picker**, latitude/longitude pin fields and “use current location” (Geolocation API; degrades gracefully offline)
- **Razorpay test-mode** payment modal → success screen with payment ID; Cash on Delivery option
- Order history with **live tracking timeline** (Placed → Packed → Shipped → Delivered)
- Service booking (installation / repair / AMC / filter change) + my requests
- Profile with **referral code**, dark-mode toggle, push-notification opt-in, notification center

**Dealer**
- Same catalog at **wholesale prices** with margin % and **MOQ bulk enforcement** (quantities step in MOQ units)
- Bulk cart/checkout, dealer order history
- Pending-approval state for new dealers until admin approves

**Admin**
- Dashboard KPIs (revenue, orders, dealers, open service tickets)
- Orders table — status updates **reflect instantly in the customer's order history** (shared data layer + cross-tab `storage` sync, no refresh)
- Dealer approve / reject / suspend
- Service desk — assign technician, update ticket status (customer notified)
- Product stock +/- and live/hidden toggle
- **AI Instagram Post Studio** — daily schedule (time picker, next run, workflow visualization), “Run now (demo)”, run history, AI caption + hashtag generator with Instagram-style preview, schedule queue
- Notification log (in-app / email / SMS) and one-click demo-data reset

**Polish** — dark mode, animations, toasts, empty states, mobile bottom-nav, Indian price formatting, fully offline-capable single file (product visuals are generated inline SVG, zero external dependencies).

## 🏗️ Architecture

- `index.html` — the entire app (HTML/CSS/JS inline). `www/index.html` is an identical copy used as Capacitor's `webDir`.
- **Data layer:** all state (products, orders, dealers, services, notifications, AI queue) persists in `localStorage` under a versioned key, seeded with realistic demo data. The layer is deliberately shaped like Firestore documents so it can swap to Firebase without UI changes.
- **Firebase-ready:** `FIREBASE_CONFIG` placeholder at the top of the script. If filled, new orders also sync to Firestore via dynamic CDN import; if empty/blocked/offline, the app silently stays in localStorage demo mode.
- **Notifications:** in-app notification center + browser Notification API. Email (EmailJS-style) and SMS (TextBee-style) sends are recorded in the notification log as demo entries; FCM push can plug into the same `notify()` function.

## ▶️ Run locally

```bash
# any static server works, or just open index.html
npx serve .
```

## 🚀 Deploy admin/web on Vercel

1. Push this folder to a public GitHub repo.
2. Vercel → Add New Project → import the repo → Framework preset **Other**, no build command, output directory **`.`** (root `index.html` is served; admin is the same app via the Admin demo login).
3. Deploy — share the live URL as the admin panel link.

## 📱 Build the Android APK (Capacitor)

Prerequisites: Node 18+, Android Studio (or JDK 17 + Android SDK).

```bash
npm install
npm run sync:www          # copies index.html -> www/index.html
npx cap add android       # one-time: creates android/ project
npx cap sync android
npm run apk:debug         # builds debug APK via Gradle
# APK output: android/app/build/outputs/apk/debug/app-debug.apk
```

Or open in Android Studio with `npm run cap:open` and use **Build → Build APK(s)**. Upload the APK to Google Drive (anyone-with-link) and share that download link.

## 🔥 5-minute Firebase setup (optional, for live Firestore sync)

1. [console.firebase.google.com](https://console.firebase.google.com) → Add project → name it `aquapure`.
2. Build → **Firestore Database** → Create (start in test mode for the demo; tighten rules before real use).
3. Project settings → **Add app → Web** → copy the `firebaseConfig` object.
4. Paste it into `FIREBASE_CONFIG` at the top of `index.html` (and re-copy to `www/index.html` via `npm run sync:www`).
5. Place a test order — it appears in Firestore → `orders` collection. Authentication (email/password + dealer approval claims) and FCM push are the natural next steps on the same config.

## ⚠️ Honest limitations

- **Instagram auto-publishing** requires a Meta developer app + Instagram Graph API approval and a Business/Creator account linked to a Facebook Page — that approval can't be obtained inside a 48-hour assignment. The AI Studio therefore generates the creative, caption, hashtags, daily schedule and queue, and logs demo runs; the publish step is one Graph API call once approved.
- **Email/SMS/push** are simulated in the notification log (EmailJS/TextBee/FCM-ready `notify()` hook) — no real messages are sent in demo mode.
- **Payments** are Razorpay test mode only; live keys + server-side order verification are needed for production.
- **Data** is localStorage per device in demo mode (admin/customer sync is instant on the same device/browser); Firestore config above enables cloud sync of orders.
- Product images are generated SVG illustrations, not photographs.

## 🧪 Testing done

- `node --check` on the extracted script — syntax OK.
- Headless smoke test: 54 products seeded, customer order flow, dealer MOQ enforcement, admin status sync, dealer approval, AI run generation, email/SMS notification log — all passing.
