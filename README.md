# AR Studio — Object Box AR (Security-Hardened)

A Vite + React WebAR studio that captures/uploads images, detects common objects in the browser, renders estimated 3D bounding boxes, stores public AR projects in Firestore, and stores images in Firebase Storage.

## Security architecture

- Browser Firebase config uses `VITE_FIREBASE_*`. Firebase Web config is public configuration, not a server secret.
- Gemini API credentials are server-only Firebase Secret Manager values.
- Project creation/deletion and LLM classification go through the Firebase Cloud Functions `api` endpoint.
- All API input is validated with Zod and unexpected fields are rejected.
- Sliding-window rate limiting:
  - public endpoint: 20/min/IP
  - authenticated mutations: 60/min/user
  - LLM endpoint: 10/min/user
- API returns HTTP 429 plus `Retry-After`.
- API uses explicit CORS origins and a non-simple CSRF protection header. It authenticates with Firebase ID tokens in `Authorization`; it does not use authentication cookies.
- Firestore client writes are disabled. Trusted Cloud Functions use the Admin SDK to mutate data.
- Storage rules enforce authenticated owner uploads, JPEG MIME type, `.jpg` extension, and 10 MiB maximum.
- React rendering escapes user text; no `dangerouslySetInnerHTML` is used.
- API errors returned to browsers are generic; server logs do not include request bodies, tokens, stack traces, or PII.
- Security headers are configured for Firebase Hosting. GitHub Pages cannot set arbitrary HTTP response headers, so its HTTPS/security settings must be completed manually.

## Local setup

1. Copy `.env.example` to `.env.local`.
2. Add the Firebase Web App configuration.
3. Run `npm install && npm run dev`.
4. In `functions/`, run `npm install`.
5. Configure Firebase CLI:
   `firebase login`
   `firebase use YOUR_PROJECT_ID`
6. Enable Anonymous Authentication, Firestore, Storage, and Functions.
7. Set the Gemini secret:
   `firebase functions:secrets:set GEMINI_API_KEY`
8. Optional: set `REDIS_URL` for multi-instance rate limiting. Without Redis, the API uses the in-memory single-instance adapter.
9. Replace `https://YOUR-USERNAME.github.io` in `functions/index.js` with the exact GitHub Pages origin.
10. Deploy:
   `firebase deploy --only functions,firestore:rules,storage`

## GitHub Pages

The GitHub Pages workflow builds with `VITE_FIREBASE_*` repository variables.

Set these GitHub repository variables:
- `VITE_FIREBASE_API_KEY`
- `VITE_FIREBASE_AUTH_DOMAIN`
- `VITE_FIREBASE_PROJECT_ID`
- `VITE_FIREBASE_STORAGE_BUCKET`
- `VITE_FIREBASE_MESSAGING_SENDER_ID`
- `VITE_FIREBASE_APP_ID`

Then enable GitHub Pages → Source → GitHub Actions.

For the backend, deploy Firebase Functions/rules separately or add a protected CI deployment using a Firebase service account stored as a GitHub Actions secret.

## Important

This project ZIP does not contain a `.git` directory, so Git history cannot be audited from the supplied archive. If an earlier version of this project was committed with a real secret, rotate/revoke that secret and inspect repository history separately.

A single image cannot produce physically accurate 3D measurements. The displayed 3D depth is an estimate derived from the 2D detector box.
