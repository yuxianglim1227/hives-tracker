# 🩹 Hives Tracker

A mobile-first web app to track allergy / hives breakouts and hunt down what's triggering them.

- **Log** food & drink, environment, medication, and body/lifestyle factors — plus breakouts (severity, itch, body location, notes).
- **Calendar** — month view with breakout days shaded by severity and trigger dots; tap any day for the full log.
- **Analytics** — a *suspect ranking* that scores each trigger by how often it appeared shortly before a breakout, corrected for how often you log it (so a food you eat daily isn't wrongly blamed).
- **Medication log** — record antihistamines/steroids as *relief* and suspect drugs (NSAIDs, antibiotics) as *possible triggers*.
- **Works offline** on your device by default; **optionally syncs across devices** via a free Supabase database.

> ⚠️ This is a personal tracking tool, **not a medical device**. It finds statistical associations, not proof of cause. Hives are frequently idiopathic and reactions can be delayed. Always review patterns with a doctor or allergist before eliminating anything.

---

## 1. Use it right now (no setup)

Just open `index.html` on your phone or computer. Everything is saved on that device (browser localStorage). Add it to your home screen for an app-like experience:

- **iPhone (Safari):** Share → *Add to Home Screen*.
- **Android (Chrome):** ⋮ menu → *Add to Home screen*.

To move data between devices without cloud sync, use **Settings → Export JSON** on one device and **Import JSON** on the other.

---

## 2. Host it for free (recommended): GitHub Pages

This puts the app at a real URL (e.g. `https://yourname.github.io/hives-tracker`) you can open from any device.

1. Create a free account at <https://github.com>.
2. Click **New repository** → name it `hives-tracker` → **Public** → **Create**.
3. Click **Add file → Upload files**, drag in `index.html` (and optionally this README), then **Commit changes**.
4. Go to **Settings → Pages**. Under *Build and deployment*, set **Source = Deploy from a branch**, **Branch = `main`**, folder **`/ (root)`**, then **Save**.
5. Wait ~1 minute, refresh the Pages settings — your live URL appears at the top. Open it on your phone and *Add to Home Screen*.

GitHub Pages is free and needs no server. On its own it stores your data **on each device** (localStorage). To share one dataset across devices, add cloud sync below.

---

## 3. Add free cloud sync: Supabase (recommended backend)

Supabase gives you a real Postgres database with a secure API, on a free tier that's plenty for personal use. No server to run.

1. Create a free project at <https://supabase.com> (pick any region near you; save the database password somewhere safe).
2. In the project, open **SQL Editor → New query**, paste the contents of **`supabase-schema.sql`**, and click **Run**. This creates the `entries` table and access policy.
3. Open **Project Settings → API** and copy two values:
   - **Project URL** (looks like `https://abcdxyz.supabase.co`)
   - **anon public** key (a long `eyJ...` string — the *anon* key, **not** the service_role key).
4. In the app, go to **Settings → Cloud sync** and paste:
   - **Supabase URL** → your Project URL
   - **Supabase anon key** → the anon public key
   - **Your private data key** → invent a hard-to-guess string, e.g. `yux-hives-8f3k2`. Use the **exact same value on every device** — it's what links your data together.
5. Tap **Save & sync**. Your existing local entries upload, and the ☁️ dot turns green. On another device, open the same URL and enter the **same three values**, then **Pull from cloud**.

**Security note:** because there's no login, your private data key acts like a password. Anyone who has *both* your anon key and that key could read your rows, so keep the key private and non-obvious. For a personal hives log this is normally fine; if you want stronger protection later, enable Supabase Auth and switch the policy to `auth.uid()`.

---

## 4. Last-resort alternative: AWS EC2 (Windows)

Only worth it if you specifically need your own Windows server — it **costs money** and is far more upkeep than the options above. If you go this route:

1. Launch a Windows Server EC2 instance (t3.micro is enough for static hosting).
2. Install **IIS** (Server Manager → Add Roles → Web Server/IIS), or install Node and serve the folder with a static server (e.g. `npx serve`).
3. Drop `index.html` into the site root (`C:\inetpub\wwwroot\` for IIS).
4. Open port 80/443 in the instance **Security Group**, and ideally put it behind HTTPS (a load balancer or a reverse proxy like Caddy/Nginx). Browsers restrict some features on plain `http://`.
5. For cross-device data you still want a database — either point the app at Supabase (section 3) or stand up your own Postgres and adapt the sync code.

> Recommendation: use **GitHub Pages + Supabase** (sections 2–3). It's free, secure enough for personal use, needs zero maintenance, and syncs everywhere. Keep EC2 only if you have a hard requirement for a self-managed Windows box.

---

## How the suspect ranking works (plain English)

For each thing you log, the app looks at every breakout and asks: *was this logged within the chosen window (default 24 h) before the breakout started?*

- **Coverage** — the share of your breakouts that this trigger preceded (e.g. "before 3 of 4 breakouts").
- **Lift** — how much more often a breakout follows this trigger than follows an average logged item. Lift > 1 means "suspicious"; lift around 1 means "no different from background".
- **Badge** — combines the two: **High** (strong, consistent association with enough data), **Medium** (a real but weaker signal), **Low** (little/no association), **Need data** (logged too few times to judge).

Adjusting the window (12/24/48/72 h) lets you probe faster vs. slower reactions. The more consistently you log, the sharper the ranking gets — aim for at least 2–4 weeks.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The entire app (HTML + CSS + JS in one file). This is all you need to host. |
| `supabase-schema.sql` | Run once in Supabase to create the database table + policy. |
| `README.md` | This guide. |

## Privacy

All data lives on your device and (if you enable it) in *your own* Supabase project. Nothing is sent to any third party. The only external request the app makes is loading the Supabase client library — and only if you've turned on cloud sync.
