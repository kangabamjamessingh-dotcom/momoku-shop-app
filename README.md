# MOMOKU Shop App — starter project

A responsive React/PWA starter for MOMOKU with customer ordering, order status tracking, an owner order dashboard, and a delivery GPS-sharing screen.

## Shop configuration currently included
- Store: MOMOKU
- Tagline: Steam. Spice. Repeat.
- Product: Momo — ₹100 per plate
- Service area: Imphal 795008
- Payment choices: COD and UPI intent to angkiimybam-4@okicici (payment verification is not connected)
- Delivery: ₹20 up to 2 km; ₹30 from over 2 km through 5 km; beyond 5 km requires shop approval

## Run locally
1. Install Node.js 20+.
2. Copy `.env.example` to `.env` and fill Supabase values.
3. In Supabase SQL Editor, run `supabase/schema.sql`.
4. Install and start:
   ```bash
   npm install
   npm run dev
   ```
5. Build for hosting:
   ```bash
   npm run build
   ```

## Important before public launch
This is a working UI starter, not a production-ready ordering/payment service.
- Supabase schema includes permissive development policies. Replace them with secure customer/admin/driver authentication and role-based RLS before launch. Never expose a service-role key in the browser.
- The demo owner PIN is not secure authentication. Replace it with Supabase Auth and server-side role checks.
- UPI is only a payment selection placeholder. Integrate a payment provider or verified UPI flow and verify payment server-side before marking paid.
- Delivery price is not calculated yet. Add your distance bands and define whether distance means one-way road distance from the shop.
- GPS sharing requires HTTPS and customer/driver permission. The driver page shares a location only when manually triggered; background tracking is not implemented.
- For Android, this PWA can be installed from Chrome. A Play Store APK/AAB requires packaging (e.g. Capacitor), app signing, and Play Console setup.
- Add product photos, serving size, shop phone, opening hours, delivery radius, and cancellation/refund rules.

## Screens
- Customer: browse, cart, checkout, COD/UPI selection, order lookup, order progress.
- Owner: order list and status updates (demo PIN defaults to 1234).
- Delivery: enter order ID and manually share current GPS coordinates.


## Confirmed settings
- UPI ID: `angkiimybam-4@okicici`
- Checkout uses customer-entered distance in kilometres; it is not automatic road-distance calculation.
- UPI payment must be verified manually by the shop before marking an order paid.
- Add the exact shop address before launch and replace manual distance with validated route distance.
