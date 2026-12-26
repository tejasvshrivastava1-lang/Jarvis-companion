# Jarvis Companion — build and install it using only your Android phone

No computer needed. You will use a free **GitHub** account: GitHub's servers build the APK for
you (the project includes a ready-made build workflow), and you download the finished APK
straight to your phone.

**What you need:** an Android phone, a browser (Chrome), an internet connection, and about
15 minutes of tapping. The build itself takes roughly 5–10 minutes on GitHub's servers.

**What you get:** `jarvis-companion.apk` — install it and the app is on your phone. It is
signed with a test key, which is fine for installing on your own phone. (Publishing to Google
Play later needs a proper key and a 25 USD developer account — not needed for this.)

---

## Step 1 — Make a free GitHub account (skip if you have one)

1. Open **https://github.com/signup** in Chrome.
2. Enter your email, tap **Continue**, make a password, pick a username, tap **Continue**.
3. Solve the puzzle, then enter the code GitHub emails you.
4. On the "Welcome to GitHub" screen, just tap **Continue** / skip the personalisation questions.

## Step 2 — Create a repository

1. Go to **https://github.com/new** (or tap **+** at the top right → **New repository**).
2. **Repository name:** type `jarvis-companion`.
3. Choose **Public** (free build minutes work on public repos; private also works on the free
   plan, but public is simplest).
4. Leave everything else as it is and tap the green **Create repository** button at the bottom.

## Step 3 — Upload the project

You have `jarviscompanion-source.zip` (the file attached to this chat). Upload it as-is — the
build workflow unpacks it for you.

1. On your new repository page, tap **uploading an existing file** (the blue link in the
   "Quick setup" box). If you don't see it, tap **Add file** → **Upload files**.
2. Tap **choose your files**.
3. In the Android file picker, find **Downloads** and tap `jarviscompanion-source.zip`.
4. Wait until the file name appears in the list (a few seconds).
5. Scroll down, leave the message as it is, and tap the green **Commit changes** button.

> The zip contains the whole project, including the build workflow in
> `.github/workflows/build-apk.yml`. You do not need to unzip anything on the phone.

## Step 4 — Start the build

1. On the repository page, tap the **Actions** tab (you may need to tap the **⋯** / menu if
   the tab is hidden on a narrow screen).
2. Under **Workflows** on the left, tap **Build Android APK**.
3. Tap the **Run workflow** button on the right, then tap the green **Run workflow** button
   in the small box that appears.
4. Wait a few seconds — a new run called **Build Android APK** appears in the list. Tap it.
5. Tap the **build** job to watch the steps. It takes about 5–10 minutes. When the circle
   turns green with a tick, the APK is ready.

If it turns red, tap the failed step to see the message and send me a screenshot — I'll fix
the workflow.

## Step 5 — Download the APK to your phone

1. On the finished run page, scroll down to **Artifacts**.
2. Tap **jarvis-companion-apk**. Chrome downloads a file called
   `jarvis-companion-apk.zip` (GitHub always zips artifacts).
3. Open your phone's **Files** app → **Downloads**.
4. Tap `jarvis-companion-apk.zip` → **Extract** (or use a free unzip app like **ZArchiver**
   if your phone's Files app can't extract).
5. Inside the extracted folder you'll find **`app-release.apk`** (or a name ending in
   `.apk`). Tap it.

## Step 6 — Install it

1. Android will say "For your security, your phone is not allowed to install unknown apps
   from this source." Tap **Settings**.
2. Turn on **Allow from this source** (the switch next to Chrome / Files).
3. Go back and tap the APK again → **Install**.
4. If Play Protect says "Unsafe app blocked", tap **More details** → **Install anyway**
   (this is only because the app is signed with a test key, not because anything is wrong).
5. Tap **Open**. Jarvis Companion is on your home screen.

---

## Updating the app later (still no computer)

1. On github.com, open your `jarvis-companion` repository.
2. To change a file: tap the file → tap the pencil icon → edit → **Commit changes**.
   To replace the whole project: **Add file** → **Upload files** → upload the new zip →
   **Commit changes**.
3. Go to **Actions** → **Build Android APK** → **Run workflow**.
4. Download the new artifact and install it over the old app (same test key, so it updates
   in place).

## If you'd rather use Expo's own build service

The project also has `eas.json` for Expo's cloud builds, but that route needs the `eas`
command line, which needs a computer. The GitHub route above is the phone-only one.

## How the app works (and what you set up yourself)

- **Offline brain** — built in, no setup. It ships with a knowledge base of game advice
  (Minecraft, Valorant, CS2, Fortnite, Apex Legends, Elden Ring, GTA V and general combat /
  resource / route tips). It answers with no network.
- **Learned answers** — when the online brain answers a new question, the app saves the
  question and answer on the phone. Asking something close to it again is answered offline.
- **Online brain** — optional. Open the **Brain** tab in the app, paste your own
  OpenAI-compatible API key (and optionally a different base URL / model), and tap Save.
  The key is stored in the phone's secure storage (`expo-secure-store`) and is never in the
  source code. Without a key, new questions get a clear "online brain unreachable" message.
- **Ammo tracker** — the bar at the top of the Jarvis tab. Tap − per shot; at 8 or fewer the
  card turns red and Jarvis calls you out. Tap the refresh button to reload.
- **Voice / screen reading** — not included. The app cannot listen in the background or see
  your game screen; it is a tap-to-ask companion.

## What was and was not checked

Checked before delivery: the code type-checks and the Android JavaScript bundle compiles.
Not checked: the GitHub build workflow has not been run on GitHub yet, and the app has not
been run on a real phone. If the build fails, send me the red step's message and I'll fix it.
