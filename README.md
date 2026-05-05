# Salinas Family Reunion 2026 — Live Scoreboard

A walnut-and-brass scoreboard you host on **GitHub Pages**. Public-readable, admin-gated by GitHub collaborators, with a self-serve team signup page that scales to 20+ teams.

## What's in this folder

| File | Purpose |
|---|---|
| `index.html`  | Public scoreboard — podium for top 3, standings list, full event matrix |
| `games.html`  | Browseable library of 41 games across 7 categories |
| `signup.html` | Public team signup form (mailto / Google Form / Formspree) |
| `admin.html`  | Score keeper page — requires GitHub PAT + write access |
| `style.css`   | Shared walnut-wood theme used by every page |
| `scores.json` | Tournament data (teams, events, scores, settings) |
| `games.json`  | Full games library |
| `README.md`   | This file |

## Setup (10 minutes)

### 1. Create the GitHub repo
1. Go to **https://github.com/new**
2. Name it `salinas-reunion-scoreboard` (or anything you like)
3. Make it **Public** (required for free GitHub Pages)
4. Click **Create repository**

### 2. Upload these files
Drag-and-drop all 8 files onto the empty repo page, or push from a terminal:
```
git init
git add .
git commit -m "Initial scoreboard"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/salinas-reunion-scoreboard.git
git push -u origin main
```

### 3. Turn on GitHub Pages
1. Repo → **Settings** → **Pages**
2. Source: **Deploy from a branch**, branch `main`, folder `/ (root)`
3. Click **Save**, wait ~1 minute. Your site is live at:
   `https://YOUR-USERNAME.github.io/salinas-reunion-scoreboard/`

### 4. Add score-keeper collaborators
1. Repo → **Settings → Collaborators**
2. Invite the 2–3 family members who'll keep score
3. They each follow the score-keeper steps below

### 5. Pick a team-signup backend
The signup page works in three modes — pick whichever fits. Open the **score keeper page** and configure under "Sign-up Settings":

#### Mode A — Email (mailto), zero setup
Just put your email in **Organizer email** and choose **Email (mailto link)**. When someone submits, their email client opens with the team info prefilled — they hit send and it lands in your inbox. Simplest, no third-party signup.

#### Mode B — Google Form
1. Make a Google Form with the fields you want (team name, captain, email, etc.)
2. Get the share link (`https://forms.gle/...`)
3. Paste it into **Google Form URL** and choose method **Google Form**.
   The page will redirect submitters to your form.

#### Mode C — Formspree / Basin (POST endpoint)
1. Sign up for free at https://formspree.io or https://usebasin.com
2. Create a new form and copy the endpoint URL
3. Paste into **Formspree / Basin endpoint URL** and choose method **Formspree**.
   Submissions land in their dashboard and your email.

Click **Save to GitHub** in the admin to store the settings. Public signup page picks them up within 30 seconds.

### 6. Score-keeper personal access token (per person, ~3 min)
> 1. Accept the collaborator invite I sent.
> 2. Go to **https://github.com/settings/personal-access-tokens/new**.
> 3. Token name: `Salinas scoreboard`. Expiration: end of June 2026.
> 4. **Resource owner**: the account that owns the repo.
> 5. **Repository access** → **Only select repositories** → pick the scoreboard repo.
> 6. **Repository permissions** → **Contents: Read and write**.
> 7. Click **Generate token**, copy it.
> 8. Open the admin page → fill in owner / repo / branch / token → **Connect**.
> 9. Token saves in your browser only. Bookmark and you're done.

## Adding & removing teams (up to 20+)

Two ways to add teams:
- **Admin page** → **Teams & Captains** → click **+ Add team**. Pick a color, type a name, save.
- Edit `scores.json` directly on GitHub. Each team needs `id`, `name`, `color`, and `captain`. The `id` must be unique and not contain spaces.

The scoreboard automatically:
- Splits into a **podium** (top 3) plus a compact **standings list** for the rest.
- Pivots the event-score table to **teams as rows, events as columns**, which scales much better than the other way around.
- Shows a sticky team column on horizontal scroll so you can read across.

The signup page only shows colors that aren't already taken — submitters can't double-book a color.

## Running scoring during the event

1. Score keeper opens **admin.html**, hits **Connect**.
2. For each finished event: hit **Auto-fill from places** and tap each team's place. Standard `10 / 7 / 5 / 3 / 2 / 1` fills in. Marquee events (×2) double automatically.
3. **Bonuses** column: type a number for any team that earns Spirit Award, Kid MVP, etc.
4. Hit **💾 Save to GitHub**. Public scoreboard refreshes within 30 seconds.

At the end: pick the champion in the **Champion** dropdown and save once more — a gold banner appears on the public page.

## Things you might want to customize

- **Active event list**: pick games from `games.json` and put their `id`s into `scores.json` under `events`. Each event needs `id`, `name`, `day`, `multiplier` (1 normal, 2 marquee), and a `scores` object (admin auto-fills team slots when teams are added).
- **Add new games**: drop another entry into `games.json`. `cat` must match one of the seven category ids. The new game shows up in the library page immediately.
- **Color palette**: edit `scores.json` → `settings.color_palette` to add or remove suggested team colors. The signup page uses this list.
- **Look and feel**: open `style.css` and tweak the `:root` palette. Walnut variables (`--wood-deep`, `--wood-mid`), brass (`--accent`), and barn red (`--primary`) drive everything.

## Troubleshooting

- **Public page shows "Couldn't load scores"** → make sure `scores.json` is in the repo root and Pages is enabled.
- **Signup page says "organizer hasn't set their email"** → admin → Sign-up Settings → fill in the email or URL for your chosen method, save.
- **Admin says "GitHub 401"** → token expired or wrong permissions. Re-issue with **Contents: Read and write**.
- **Admin says "GitHub 409"** → another keeper saved at the same time. Click **Reload from GitHub**, redo your edits, save again.

Have fun. Hand the trophy to the right people.
