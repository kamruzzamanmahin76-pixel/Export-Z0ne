# Export Zone - E-commerce scaffold (Demo Amazon/Daraz style)

This repository is a demo scaffold of an e-commerce marketplace called **Export Zone**.
It includes a React + Vite + Tailwind frontend, a demo Seller Center, cart, product pages,
and placeholders for Firebase & Stripe integration.

## Quick start (demo mode)

1. Install dependencies:
   ```
   npm install
   ```
2. Run dev server:
   ```
   npm run dev
   ```
3. Open http://localhost:5173

## What to replace for production

- Add your Firebase project keys as environment variables (VITE_FIREBASE_...)
- Implement backend endpoints for Stripe Checkout (/api/create-checkout-session)
- Replace demo sample-data with Firestore product collection fetches
- Secure Seller Center behind authentication & role checks

## Notes
This project is intentionally packaged as a demo to get you started quickly.
