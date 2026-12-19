# League Manager: setup for your own website

This folder is a complete website. Visitors sign in with **Google** or an **email link**, and the league
data is stored in **Firebase Firestore** so every device stays in sync in real time. Only the email
addresses you list can open the league.

## What to upload to GitHub

Upload these files to the root of a new **public** repository:

| File | What it is |
|---|---|
| `index.html` | the whole app |
| `firebase-config.js` | your Firebase settings (you edit this) |
| `.nojekyll` | tells GitHub Pages to serve the files as they are |
| `firestore.rules` | the access rules (you paste these into Firebase, see step 5) |
| `README.md` | this guide |
| `source/` | *optional*: the source code and tests, only needed if you want to change the app |

You do **not** need anything else. (A public repository is fine: the file contains no secrets, and the league
data is protected by the Firestore rules, not by hiding the code. GitHub Pages on a private repository needs a paid plan.)

## Step by step

### 1. Create the Firebase project (free)
1. Go to https://console.firebase.google.com and click **Add project**. Any name. You can skip Google Analytics.
2. In the project, click the **</>** (Web) icon to add a web app. Give it a nickname. You do not need Firebase Hosting.
3. Firebase shows a block of settings (`apiKey`, `authDomain`, `projectId` ...). Copy them into **`firebase-config.js`**.

### 2. Turn on sign-in
**Build -> Authentication -> Get started -> Sign-in method**
- **Google**: enable it, choose a support email, save.
- **Email/Password**: enable it and also switch on **Email link (passwordless sign-in)**, save.

### 3. Allow your website's address
**Authentication -> Settings -> Authorized domains -> Add domain**: add `YOURNAME.github.io`
(`localhost` is already allowed for testing).

### 4. Create the database
**Build -> Firestore Database -> Create database**: choose **production mode** and the region closest to you.

### 5. Say who is allowed in
**Firestore Database -> Rules**: delete what is there, paste the contents of `firestore.rules`, and replace the three example
emails with the real ones (lowercase, one per person). Click **Publish**.
Everyone who should use the league must be on this list. Anyone else who signs in sees a "No access" screen and cannot read or change anything.

### 6. Put it online
1. Create a new GitHub repository (public) and upload the files from the table above.
2. **Settings -> Pages -> Build and deployment -> Source: Deploy from a branch -> Branch: `main`, folder `/ (root)` -> Save.**
3. After a minute your site is at `https://YOURNAME.github.io/REPOSITORY/`.

### 7. First use
1. Open the site and sign in with your own account (Google, or type your email and open the link we send).
2. Open **Teams** and type each manager's sign-in email next to their name. When that person signs in they land on their own clubs.
3. Send the link to the others. They sign in with an email from the allowed list.

## Moving the league you already have
In the Claude version: **Admin -> Download backup**. On the new site: **Admin -> Restore from file** (press the button twice to confirm).

## How it behaves
- **Always in sync**: every change is saved to Firestore and appears on the other devices within moments.
- **Two people at once**: saves take a short turn, and each save re-reads the latest data first, so one person cannot overwrite another's change.
- **"Viewing as"** in the sidebar only chooses whose clubs you are looking at. It is not a security lock: everyone on the allowed list can act as any manager or the League Admin. The email list is what keeps outsiders out.
- Firebase's free plan is far more than a league of this size needs.

## Testing on your computer first
Open a terminal in this folder and run `python3 -m http.server 8000`, then visit http://localhost:8000.

## If something goes wrong
| You see | Fix |
|---|---|
| "Almost there / not connected to Firebase" | `firebase-config.js` still has the example values |
| `auth/unauthorized-domain` | add your `github.io` address in step 3 |
| "No access" screen | the email is not in the rules list (step 5) |
| Google pop-up closes or is blocked | use "Email me a sign-in link" instead |
| Blank page | check `firebase-config.js` for a missing quote or comma, then reload |

## Updating the app later
Replace `index.html` in the repository with the new file. Your data stays in Firebase and is not touched.
