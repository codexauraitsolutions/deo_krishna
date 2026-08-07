# DEO Krishna website — setup guide

Static site (same architecture as the Uday Infra reference project): plain HTML/CSS/JS on
Vercel, **Firebase** (Auth + Firestore) for the database and admin login, **AWS S3** for
storing the PDF/Excel files, with one small Vercel serverless function that hands out
short-lived S3 upload URLs.

Nothing will work until you complete the steps below and paste the real values into
`index.html` and `admin.html` (search for `PASTE_YOUR_`).

---

## 1. Create the Firebase project

1. Go to the [Firebase console](https://console.firebase.google.com/) → **Add project** →
   name it e.g. `deo-krishna` → create.
2. **Build → Authentication → Get started → Sign-in method → Email/Password → Enable.**
3. **Build → Firestore Database → Create database** → start in **production mode** → pick a
   region close to India (e.g. `asia-south1`).
4. **Project settings (gear icon) → General → Your apps → Web (`</>`)** → register an app
   (no Hosting needed) → copy the `firebaseConfig` object.
5. Paste that config into **both** `index.html` and `admin.html`, replacing the
   `PASTE_YOUR_...` placeholders in the `firebaseConfig` block of each file.

### Firestore security rules

**Firestore → Rules**, replace with:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    match /releases/{releaseId} {
      allow read: if true;
      allow create, update, delete: if request.auth != null &&
        exists(/databases/$(database)/documents/admins/$(request.auth.uid));
    }

    match /admins/{uid} {
      allow read: if request.auth != null;
      allow write: if request.auth != null &&
        get(/databases/$(database)/documents/admins/$(request.auth.uid)).data.role == 'superadmin';
    }
  }
}
```

- Anyone can **read** notifications/releases (public landing page).
- Only signed-in users who have a document in `admins/{uid}` can create/edit/delete releases.
- Only a `superadmin` can create or remove entries in `admins` (i.e. manage other admins).

### Create the first Super Admin (bootstrap)

The app has no way to create the very first Super Admin from the UI (chicken-and-egg —
`admins` writes require an existing superadmin). Do it once, manually:

1. **Authentication → Users → Add user** → enter your email + a password.
2. **Firestore Database → Start collection** → collection ID `admins` → document ID = the
   **UID** of the user you just created (copy it from the Authentication tab) → add fields:
   - `name` (string) — your name
   - `email` (string) — same email
   - `role` (string) — `superadmin`
   - `createdAt` (timestamp) — now

You can now log in at `/admin.html` with that account, and use **Manage Admins** in the
dashboard to create every other admin/superadmin from then on.

---

## 2. Create the AWS S3 bucket

1. **S3 console → Create bucket** → name e.g. `deo-krishna-edu-releases` → region e.g.
   `ap-south-1 (Mumbai)` → keep **Block all public access** settings as default
   (recommended) — see the bucket policy below for public *read* access instead.
2. **Permissions → CORS configuration**:
   ```json
   [
     {
       "AllowedHeaders": ["*"],
       "AllowedMethods": ["PUT", "GET"],
       "AllowedOrigins": ["https://your-vercel-domain.vercel.app", "http://localhost:3000"],
       "ExposeHeaders": []
     }
   ]
   ```
3. **Permissions → Bucket policy** (allows public downloads of published files only):
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "PublicReadReleases",
         "Effect": "Allow",
         "Principal": "*",
         "Action": "s3:GetObject",
         "Resource": "arn:aws:s3:::deo-krishna-edu-releases/releases/*"
       }
     ]
   }
   ```
4. **IAM console → Users → Create user** (e.g. `deo-krishna-uploader`) → **Attach policy
   directly** → create a custom policy limited to this bucket:
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Action": ["s3:PutObject"],
         "Resource": "arn:aws:s3:::deo-krishna-edu-releases/releases/*"
       }
     ]
   }
   ```
5. On that IAM user, create an **access key** (Security credentials → Access keys →
   Command Line Interface) and save the Access Key ID / Secret Access Key — you'll add
   these as Vercel environment variables, never commit them to git.

---

## 3. Configure Vercel

1. Import this repo into Vercel (framework preset: **Other** / static).
2. **Project → Settings → Environment Variables**, add:
   | Name | Value |
   |---|---|
   | `AWS_ACCESS_KEY_ID` | from the IAM user above |
   | `AWS_SECRET_ACCESS_KEY` | from the IAM user above |
   | `AWS_REGION` | e.g. `ap-south-1` |
   | `S3_BUCKET` | e.g. `deo-krishna-edu-releases` |
   | `UPLOAD_SECRET` | `e35c105d4880ddc3d8ce05865b17e17dca882816ae498391` (already set as `ADMIN_UPLOAD_SECRET` in admin.html — must match exactly) |
3. Deploy.

This shared secret is a light check on the upload endpoint only, not a substitute for the
Firebase Auth login already required to reach that part of the admin panel. If you ever want
to rotate it, generate a new random string, update `UPLOAD_SECRET` in Vercel **and**
`ADMIN_UPLOAD_SECRET` in `admin.html` together, then redeploy.

---

## 4. Assets already included

- `images/ap-emblem.svg` — official State Emblem of Andhra Pradesh (Wikimedia Commons).
- `images/district-logo.png` — Krishna District logo, sourced from the official district
  site (krishna.ap.gov.in).
- `images/banner-*.jpg` — Krishna district landmark photos (Prakasam Barrage,
  Indrakeeladri / Kanaka Durga Temple) from Wikimedia Commons, used for the homepage
  banner. Swap these for official department photography whenever available.

Office details on the site (address, phone, email, DEO name) were taken from the public
krishna.ap.gov.in listing — double-check and update them if the officer or contact details
have since changed.

---

## 5. Local preview

No build step — it's static HTML. From the project folder:

```bash
npx serve .
```

Then open `http://localhost:3000`. The `/api/s3-presign` function only runs on Vercel
(or via `vercel dev`), so uploads won't work with a plain static server — but the public
page and login screen will render fine.
