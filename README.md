# Tazmim

An AI interior design app. Upload a photo of a room, choose the room type and a style, and it creates a redesigned version of the room.

Tazmim is built on [interior-designer-ai](https://github.com/siegblink/interior-designer-ai) by Siegfred Balona, used under the MIT License. The room redesign feature, which runs an image model on Replicate, comes from that project.

## What I added

- Sign-up and sign-in with email or Google, using Supabase
- User accounts with a credit balance
- Stripe checkout for buying credits or the Pro plan
- New pages: dashboard, pricing, about, privacy policy and terms of service

## Run it on your computer

1. Clone the repo and install the packages:

   ```bash
   git clone https://github.com/MoeezHyper/Tazmim.git
   cd Tazmim
   npm install
   ```

2. Create `.env.local` with your own values:

   ```env
   REPLICATE_API_TOKEN=
   NEXT_PUBLIC_SUPABASE_URL=
   NEXT_PUBLIC_SUPABASE_ANON_KEY=
   SUPABASE_SERVICE_ROLE_KEY=
   GOOGLE_CLIENT_ID=
   GOOGLE_CLIENT_SECRET=
   JWT_SECRET=
   STRIPE_SECRET_KEY=
   NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=
   NEXT_PUBLIC_BASE_URL=http://localhost:3000
   PAGE_URL=http://localhost:3000
   ```

3. Start it:

   ```bash
   npm run dev
   ```

The app opens at http://localhost:3000.

## License

[MIT](LICENSE). Copyright for the original project belongs to Siegfred Balona.
