# FirstContact authentication prototype

This repository contains the standalone account and session flow. The [larger FirstContact project](https://github.com/AYUSHPALLAV1/FIRSTCONTACT--COMPLETE-MEDICAL-SOLUTION) adds optional AI modules. This prototype is for synthetic data only.

## Local setup

Use Node 22 and MongoDB 7. From the project root run `npm ci` and copy .env.example to .env. Set MONGO_URI to a local development database such as mongodb://127.0.0.1:27017/firstcontact_dev, set PORT to 5000 and generate a private JWT_SECRET locally. Keep the file out of Git.

Start MongoDB and run `node server.js`. Open http://127.0.0.1:5000/ to register a test patient and log in. The browser requests the profile from /api/auth/me using a short-lived bearer token. Self-registration never grants elevated roles.

With a disposable database only, run `node scripts/check-auth.cjs` in another terminal. It creates a synthetic account and verifies sign-in, profile access, unauthenticated rejection and page delivery.
