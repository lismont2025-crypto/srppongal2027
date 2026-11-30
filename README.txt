# Pongal 2027 Shared Website (Admin + View Only)

This project turns the supplied local HTML tracker into a shared website:
- Friends: public view-only access using the website link.
- Admin: sign-in with an approved Supabase Auth account; can add/edit/delete members, receive payments, and set shirt prices.
- Changes are stored online in Supabase and streamed to everyone viewing the page.

## Important
I cannot publish a live public URL or create a Supabase account on your behalf from this chat. You (or your web developer) must complete the one-time setup below. Do not share your Supabase service-role key with anyone or put it in `index.html`.

## 1. Create the online database
1. Create a project at https://supabase.com.
2. Open **SQL Editor** in the project.
3. Paste and run all of `schema.sql`.
4. In **Project Settings > API**, copy the Project URL and the `anon` / publishable key.

## 2. Configure the website
1. Open `index.html` in a text editor.
2. Replace `PASTE_SUPABASE_PROJECT_URL` with your Project URL.
3. Replace `PASTE_SUPABASE_ANON_KEY` with your anon/publishable key.
4. Save the file.

## 3. Create your admin login
1. In Supabase, open **Authentication > Users > Add user**.
2. Create your own email/password account.
3. Copy that user's UUID.
4. In SQL Editor, run:
   `insert into public.app_admins (user_id) values ('YOUR-USER-UUID');`
5. Only that approved account can write to the database. Other visitors stay view-only.

## 4. Publish and share
1. Publish the `index.html` file using a static host such as Netlify or Cloudflare Pages (upload the file/site folder).
2. Open the published URL and test your admin login.
3. Share that same URL with friends. They do not need to log in and cannot add, edit, or delete.

## Included starting data
The SQL seeds the 48 original members from your supplied tracker. Shirt prices start at ₹0. Set them once from the admin screen. Saving a size price updates the due amount for all members in that size; received amounts remain unchanged.

## Notes
- The browser page uses only the Supabase anon key; database Row Level Security controls permissions.
- Keep your admin password private. Do not disable RLS.
- Public visitors can see payment figures because the requested friend mode is view-only, not private. If you do not want friends to see individual payment amounts, the page needs a different privacy design.
- This is a starter deployment package. After publishing, test from a second browser/device to verify public view and live updates.
