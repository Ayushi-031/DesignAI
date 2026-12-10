# Deploying DesignAI

Stack: **MongoDB Atlas** (database) + **Render** (backend) + **Vercel** (frontend). All have free tiers.
Deploy in this order, because each step needs the URL from the previous one.

## 0. Before you start
- Rotate your Cloudinary API secret (the old one was committed in git).
- Make sure `.env` is NOT committed. Push the latest code to GitHub.
- Remove already-committed uploads from git:
  `git rm -r --cached backend/public/uploads backend/cloudflare-output.png`

## 1. MongoDB Atlas
1. Create a free M0 cluster at mongodb.com/atlas.
2. Database Access -> add a user with a password.
3. Network Access -> add IP `0.0.0.0/0` (Render's IPs change).
4. Connect -> Drivers -> copy the connection string and add the database name:
   `mongodb+srv://USER:PASSWORD@cluster0.xxxxx.mongodb.net/designai?retryWrites=true&w=majority`
   (If the password has special characters, URL-encode them.)

## 2. Seed the database (once, from your computer)
```
cd backend
npm install
MONGO_URI="your-atlas-string" npm run seed        # Mac/Linux
$env:MONGO_URI="your-atlas-string"; npm run seed  # Windows PowerShell
```
This inserts products and categories. It deletes existing products first, so don't run it again on live data.

## 3. Backend on Render
1. New -> Web Service -> connect your GitHub repo.
2. Settings:
   - Root Directory: `backend`
   - Build Command: `npm install`
   - Start Command: `npm start`
3. Environment variables:
   | Name | Value |
   |---|---|
   | MONGO_URI | Atlas string from step 1 |
   | JWT_SECRET | long random string |
   | CLOUDINARY_CLOUD_NAME / API_KEY / API_SECRET | from Cloudinary (new, rotated secret) |
   | CLOUDFLARE_ACCOUNT_ID / CLOUDFLARE_API_TOKEN | from Cloudflare |
   | FRONTEND_URL | leave blank for now, fill in at step 5 |
4. Deploy, then open the Render URL. You should see "DesignAI Backend is running".
   Note the URL, e.g. `https://designai-api.onrender.com` (no trailing slash).

Free Render services sleep after ~15 minutes idle, so the first request can take 30-60 seconds.

## 4. Frontend on Vercel
1. New Project -> import the same repo.
2. Root Directory: `frontend` (Vite is detected automatically).
3. Environment variable: `VITE_API_URL` = your Render URL (no trailing slash).
4. Deploy. `frontend/vercel.json` makes page refreshes and direct links (e.g. `/shop`) work.

## 5. Connect them (CORS)
In Render, set `FRONTEND_URL` to your exact Vercel URL, e.g. `https://designai.vercel.app`
(no trailing slash, https). Render redeploys automatically.

## 6. Test checklist
- [ ] Sign up, then log in
- [ ] Shop page shows products and categories
- [ ] Add to cart / wishlist, place an order
- [ ] Upload a room photo, generate a design, save it, see it in Saved Designs

## Troubleshooting
- **CORS error in browser console**: `FRONTEND_URL` doesn't exactly match the Vercel URL.
- **Network error / requests go to localhost**: `VITE_API_URL` not set; redeploy the frontend after adding it (Vite bakes it in at build time).
- **Backend crashes on start**: check Render logs; usually missing `JWT_SECRET` or a bad `MONGO_URI`.
- **Shop is empty**: the seed step wasn't run against the Atlas database.
- **Upload/generate fails**: check Cloudinary and Cloudflare variables on Render.
