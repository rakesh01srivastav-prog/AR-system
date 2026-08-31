# Firebase setup

## 1. Create Firebase project

Create/select a Firebase project and register a Web App.

Enable:
- Authentication → Anonymous provider (or your chosen supported provider)
- Firestore Database
- Storage
- Cloud Functions

## 2. Browser configuration

Copy `.env.example` to `.env.local` and fill in the Firebase Web App values.

These Firebase Web App values are intended for browser use. They are not server credentials.

## 3. Gemini secret

Never put the Gemini API key in `src/` or any `VITE_*` variable.

Use Firebase Secret Manager:

```bash
firebase functions:secrets:set GEMINI_API_KEY
```

The LLM function receives the key server-side only.

## 4. CORS allowlist

Edit `functions/index.js` and replace:

`https://YOUR-USERNAME.github.io`

with the exact production origin of the GitHub Pages site.

Do not replace it with `*`.

For local development, `http://localhost:5173` is already allowed.

## 5. Rate limiting

The API has sliding-window limits:
- `/health`: 20 requests/min/IP
- `/projects`: 60 requests/min/user
- `DELETE /projects/:projectId`: 60 requests/min/user
- `/llm/analyze`: 10 requests/min/user

A single instance uses memory. Set `REDIS_URL` when running multiple function instances so the same limiter is shared.

## 6. Deploy backend

```bash
firebase login
firebase use YOUR_PROJECT_ID
firebase functions:secrets:set GEMINI_API_KEY
firebase deploy --only functions,firestore:rules,storage
```

If using Redis in production, configure `REDIS_URL` securely for the Functions runtime.

## 7. Database structure

### Public AR projects

`artifacts/ar-studio-app/public/data/ar_projects/{projectId}`

Contains:
- `id`
- `name`
- `type`
- `imageData`
- `detections`
- `detectionVersion`
- `createdAt`
- `isPublic`

No owner UID is stored in this public document.

### Private owner metadata

`users/{uid}/projects/{projectId}`

Contains only:
- `projectId`
- `createdAt`
- `name`

Only the authenticated owner can read this metadata. Client writes are disabled.

## 8. Storage

Images are stored at:

`project-images/{uid}/{projectId}.jpg`

Rules enforce:
- authenticated owner
- `.jpg` path
- `image/jpeg` content type
- maximum 10 MiB
- public read only when the corresponding AR project is public

The delete API also attempts to remove the corresponding Storage object.

## 9. Security headers

`firebase.json` configures:
- Content-Security-Policy
- X-Frame-Options
- X-Content-Type-Options
- Referrer-Policy
- Permissions-Policy
- Strict-Transport-Security

The camera needs `camera=(self)`. Setting `camera=()` would disable the app's camera feature.

GitHub Pages does not honor `firebase.json` response-header rules. If GitHub Pages is the production host, enable its HTTPS enforcement and use a reverse proxy/CDN if custom HTTP security headers are required.

## 10. Secret rotation

The supplied ZIP contains no detected API-key/private-key/token pattern. However, the ZIP does not include Git history. If any previous repository commit contained a real Gemini/API credential, rotate/revoke it even if the current file no longer contains it.
