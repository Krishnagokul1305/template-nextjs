# Template Next.js — Auth-ready

This repository is a starter Next.js + App Router template with built-in authentication (Google OAuth + email/password), MongoDB (Mongoose), and basic email utilities. It's intended as a starting point for apps that need a sign-up/sign-in flow out of the box.

## Key features

- Next.js (App Router)
- Authentication powered by NextAuth (Google + Credentials provider)
- MongoDB connection helper (Mongoose)
- User model and credential sign-in (bcryptjs hashing)
- Email helper using nodemailer (welcome emails / transactional)
- Tailwind + Radix UI components included

## Quick start

1. Install dependencies:

```bash
npm install
```

2. Copy the example env file and edit it:

```bash
cp .env.example .env.local
# edit .env.local with your values
```

3. Run the development server:

```bash
npm run dev
# open http://localhost:3000
```

## Environment variables

Create `.env.local` (or configure your hosting provider) with the following variables. A sample is provided in `.env.example`.

```env
# MongoDB connection
MONGODB_URI=mongodb+srv://<user>:<pass>@cluster0.mongodb.net/<dbname>?retryWrites=true&w=majority

# Google OAuth credentials (for Google sign-in)
AUTH_GOOGLE_ID=your-google-client-id
AUTH_GOOGLE_SECRET=your-google-client-secret

# NextAuth config
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=some-long-random-secret

# Email (nodemailer)
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-email-app-password
EMAIL_FROM="Your App <no-reply@yourapp.com>"
```

Notes:

- `MONGODB_URI` is used by `app/lib/db.js` (Mongoose connection).
- `AUTH_GOOGLE_ID` / `AUTH_GOOGLE_SECRET` are the client ID/secret from Google Cloud OAuth credentials.
- `NEXTAUTH_URL` should match where your app is served (use https in production).
- `NEXTAUTH_SECRET` is recommended in production to secure cookies/JWTs.
- If you use Gmail for SMTP, create an App Password (requires 2FA) and set it as `EMAIL_PASS`.

## How authentication works

- NextAuth is configured in `app/lib/auth.js` and exported via the API route `app/api/auth/[...nextauth]/route.js`.
- Providers included:
  - Google OAuth: `AUTH_GOOGLE_ID` + `AUTH_GOOGLE_SECRET`.
  - Credentials provider: email + password. Passwords are compared with `bcryptjs` against the password stored in the Mongoose user model.
- The `signIn` callback currently checks that a Google-signed-in user already exists in the DB; tweak this behavior if you want to auto-create users on first Google sign-in.

## Google OAuth setup (dev)

1. In Google Cloud Console create an OAuth client (Credentials → OAuth 2.0 Client IDs).
2. Set the authorized redirect URI to:

```
http://localhost:3000/api/auth/callback/google
```

3. Put the client ID/secret into `AUTH_GOOGLE_ID` and `AUTH_GOOGLE_SECRET`.

## Email notes

- Email helpers: `app/lib/email.js` (uses `EMAIL_USER`, `EMAIL_PASS`, `EMAIL_FROM`).
- For production use a proper transactional provider (SendGrid, Mailgun, Postmark) or configure your SMTP provider properly.

## Where to look in the code

- NextAuth config: `app/lib/auth.js`
- NextAuth API route: `app/api/auth/[...nextauth]/route.js`
- DB helper: `app/lib/db.js`
- Email helper: `app/lib/email.js`
- User model: `app/lib/model/user.model.js`
- Auth UI: `app/_components` and `components/`

## Running & deploying

- Development: `npm run dev` (uses `NEXTAUTH_URL=http://localhost:3000` locally).
- Build: `npm run build` then `npm run start` for production.
- When deploying (Vercel, Netlify, etc.) set the same environment variables in your provider dashboard and use a secure `NEXTAUTH_SECRET`.

## Next steps / suggestions

- Add `.env.example` to the repo (a copy is created alongside this README_TEMPLATE.md).
- Consider using a transactional email provider for production to improve deliverability.
- Add unit/integration tests for auth flows.

---

If you'd like, I can also add a `DEPLOY.md` with Vercel instructions or update the `signIn` callback to auto-create users on Google sign-in.
