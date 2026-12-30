# RENSTONE

An online store for watches, pendants, rings, bracelets and chains, built for customers in Bangladesh.

**[Visit the live store](https://renstone.vercel.app)**

![RENSTONE home page](docs/screenshot.png)

## Features

- Product pages with an image gallery, size and finish options, and specifications
- Search, wishlist and shopping bag
- Ordering through WhatsApp, with the product, options and delivery address already filled in
- Delivery fees for inside and outside Dhaka, and free delivery above a set order value
- Cash on delivery
- An admin area for products, categories, orders and store settings

## Built with

React, TypeScript, Vite, Tailwind CSS, React Router and Supabase. Hosted on Vercel.

## Run it locally

```bash
git clone https://github.com/mdrokon2004/RENSTONE.git
cd RENSTONE
npm install
npm run dev
```

Then open http://localhost:5173.

The store runs without a database: it uses the sample catalogue in `src/data/mockProducts.ts` and keeps changes in the browser.

## Connect the database and admin area

Admin sign-in works only when Supabase is connected. Until then the admin area stays closed. The live store currently runs without a database.

1. Create a Supabase project and run `supabase/migrations/20260101000000_init_renstone.sql` in its SQL editor. This creates the tables and their row level security rules.
2. Copy `.env.example` to `.env.local` and fill in `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`. Set the same two values in Vercel for the live site.
3. In Supabase, add a user under **Authentication > Users**, then give that user admin rights:

   ```sql
   INSERT INTO public.admin_users (id, email, role)
   SELECT id, email, 'admin'
   FROM auth.users
   WHERE email = 'your-admin-email@example.com';
   ```

Never commit `.env` files, and never put the Supabase `service_role` key in a variable that starts with `VITE_`. Those variables are visible to every visitor.

## Project structure

```
src/
  pages/        storefront pages, with the admin area in pages/admin
  components/   cart, checkout, product and layout components
  context/      store data, cart and wishlist state
  data/         sample catalogue
  lib/          Supabase client and formatting helpers
supabase/       database schema and security rules
```
