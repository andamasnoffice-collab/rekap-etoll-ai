# RekapToll — Firebase security rollout checklist

This document covers Console-side steps that cannot safely be performed by changing the public web source alone.

## Current application changes in this branch

- Email/password sign-in is required before any Firebase data is loaded.
- Only Firebase users with custom claim `admin: true` or `reader: true` are accepted by the web app.
- Admin-only tabs and write operations remain restricted to `admin: true`.
- Realtime Database rules have no root-level `.read` or `.write` grant. Reader access is limited to the transaction, card, and deposit-summary nodes. Receipt history, SPJ profile, master driver/vehicle data, kasbon balances, and bot session nodes remain restricted.
- Ordinary card-number UI is masked to the last four digits. Official SPJ output and privileged edit inputs retain full numbers.
- Deposit proof input accepts a Google Drive URL, not an image file. Legacy inline Base64 proof fields are stripped from client state and rejected by the app's deposit serializer.
- Firebase App Check SDK/token-header support is present but deliberately inactive until a valid reCAPTCHA v3 site key is configured below.

## 1. Firebase Authentication

1. Open Firebase Console → Authentication → Sign-in method.
2. Enable Email/Password.
3. Disable Anonymous only after confirming that no other trusted integration in this Firebase project still depends on anonymous accounts.
4. Create/retain named staff accounts. Do not share one account/password among staff.
5. Ensure Firebase Authentication → Settings → Authorized domains contains only the actual production host(s) and any required development host(s).

### Custom claims

The app does not allow a user to self-assign a role. Claims must be set by a trusted Admin SDK environment (Cloud Functions, Cloud Run, or a secured local admin script). Never put a service-account key in this repository or browser.

Example using Firebase Admin SDK in a trusted server environment:

```js
const { getAuth } = require('firebase-admin/auth');

// Use the UID from Firebase Authentication, not an email supplied by the browser.
await getAuth().setCustomUserClaims(userUid, { reader: true });
// Admin account:
await getAuth().setCustomUserClaims(adminUid, { admin: true });
```

Important: `setCustomUserClaims` replaces the user's custom-claims object. Preserve any unrelated claims required by trusted integrations. Ask users to sign out and sign in again (or refresh their ID token) after claims are updated.

Reader accounts can read:
- `transactionsByMonth`
- `cards`
- `monthlyDeposits`

Reader accounts cannot write, and cannot read receipt history, SPJ profile, master driver/vehicle data, kasbon balances, or bot session data. Admin and trusted bot claims retain their node-specific access. Do not grant `reader` to bot/service accounts.

**Data visibility note:** the UI masks card numbers, but Reader's Firebase read permission still returns the underlying transaction/card objects, including full card numbers, to that authenticated browser. Masking is a display safeguard, not field-level database redaction. Grant `reader` only to staff who are authorized to access the underlying records. True field-level masking requires a trusted backend to publish a separate sanitized read model; that bot/backend code is not in this repository.

## 2. Apply Realtime Database Rules

1. Open Firebase Console → Realtime Database → Rules.
2. Compare the rules with this branch's `database.rules.json`.
3. Apply the reviewed rules only after confirming the trusted bot uses a custom claim `bot: true` and Admin accounts use `admin: true`.
4. Publish the rules.
5. Test with the Firebase Rules Playground or a non-production test account:
   - unauthenticated read/write: denied;
   - authenticated account without claims: denied;
   - reader read of the three permitted nodes: allowed;
   - reader write to every node: denied;
   - reader read of `monthlyDepositHistory`, `spjProfile`, `masterDrivers`, `masterVehicles`, and `kasbonMonthlyBalances`: denied;
   - Admin read/write of Admin nodes: allowed;
   - bot access only to its explicitly granted nodes: allowed.

Do not add a root `.read` rule: a parent read grant cascades to all descendants and would defeat the per-node reader restrictions. Root-level backup has therefore been changed to Admin-only reads of individually managed nodes.

## 3. Firebase App Check

1. Open Firebase Console → App Check → Register app → Web.
2. Select reCAPTCHA v3 and register the exact production hostname(s).
3. Copy the reCAPTCHA v3 **site key** (public key, not the secret key).
4. In `index.html`, replace the empty value in:
   `const REKAPTOLL_RECAPTCHA_V3_SITE_KEY = '';`
   with the site key.
5. Deploy to a test environment and verify App Check tokens are being sent in the `X-Firebase-AppCheck` header.
6. Monitor App Check metrics and verify legitimate browser and bot traffic. If the Telegram bot accesses RTDB directly, configure an appropriate supported App Check provider/token flow for that trusted backend separately; the browser's reCAPTCHA token is not a bot credential.
7. Only then enable Realtime Database enforcement in Firebase Console. Start with monitoring; do not enable enforcement until legitimate clients have valid tokens.

Until a real site key is configured and enforcement is enabled, App Check is **not active**. The code intentionally does not invent a key or pretend enforcement is complete.

## 4. Restrict the Firebase Web API key

1. Open Google Cloud Console → APIs & Services → Credentials.
2. Identify the API key used by Firebase Web configuration in `index.html`.
3. Add HTTP referrer restrictions for the exact deployed RekapToll hostname(s), including the correct GitHub Pages/custom domain. Do not guess the domain; read it from GitHub Pages settings.
4. Add only the API restrictions actually required by this Firebase app and verify Email/Password sign-in and RTDB access in a test environment before saving the final restrictions.
5. Keep the API key public but restricted. Never treat a browser Firebase API key as a server secret.

## 5. Receipt image storage and Telegram bot

The web UI no longer converts deposit proof files into Base64 or stores inline image payloads in RTDB. It accepts a Google Drive URL only. Legacy `proofData` values are removed from the browser's in-memory history representation.

The Telegram bot/backend source is not present in this repository. Its storage path must be audited separately:
- upload the image to the intended Google Drive folder using the backend's authenticated Google integration;
- store only `proofUrl` (or a stable Drive file ID) and `proofName` in RTDB;
- never write `data:image/...;base64,...` into `monthlyDepositHistory`;
- do not make Drive files public unless policy explicitly requires it; use controlled sharing/access;
- do not delete legacy Base64 records until a verified backup and a separately approved migration exist.

## 6. GitHub repository visibility

This repository currently has GitHub Pages enabled and is public. Do not switch it to private without checking the current GitHub plan and Pages hosting requirements: changing visibility can affect the deployed website and CI access. If internal-only access is required, put an identity-aware access layer (for example, Cloudflare Access) in front of the hosted site or migrate hosting to a platform with supported private access. Repository visibility alone does not secure Firebase data; the Firebase Rules remain mandatory.

## 7. Appeal evidence

After the Console-side hardening is complete, submit the appeal from Google's notice. Include:
- the Firebase project ID and database instance;
- the exact date/time the suspension notice was received;
- a factual explanation that the app is an internal e-Toll transaction reporting tool;
- the security changes made (named login, custom claims, node-level Rules, App Check once enforced, API-key referrer restrictions);
- confirmation that no unauthorized data collection was intended and what third-party services receive data (for example, Gemini OCR only after explicit user consent);
- confirmation of whether the project/account was compromised, based on an actual audit of Cloud Audit Logs, Authentication usage, RTDB usage, API metrics, and billing.

Do not claim App Check or API-key restrictions are active until they have been configured and verified in the Console. Do not claim the database has been restored until Google removes the suspension.
