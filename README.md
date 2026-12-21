# Graytide game server, in three files
 
These three files put Graytide online as a website, with online play, from one address. Anyone you send the link to
plays in their phone's browser, on any Claude account or none. It runs free on Cloudflare.

- `worker.mjs`: everything. The game (its page, fonts and icons are inside this file) and online play.
- `wrangler.toml`: Cloudflare's settings for it. The name in it, `graytide`, must match your Worker's name on
  Cloudflare.
- `README.md`: this.

The server keeps nothing: no accounts, no logs, no records of games or players. Each player's progress stays in their
own browser.

## Putting it online from an iPhone

You need a free GitHub account and a free Cloudflare account. Everything below works in Safari.

1. Save the three files to the Files app.
2. On GitHub, open your `graytide` repository (or create one: **+**, then **New repository**).
3. Tap **Add file**, then **Upload files**, and choose the three files from Files. Tap **Commit changes**. Anything
   left over from an earlier try can stay. Only these three files at the top of the repository matter.
4. On Cloudflare, go to **Workers & Pages** and open your `graytide` Worker, then **Settings > Build**.
   - If **Root directory** has anything in it, clear it and save.
   - If the repository isn't connected yet, choose **Create application**, then **Import a repository**, pick
     `graytide`, keep the name `graytide`, and choose **Save and Deploy**.
5. Each commit to the repository starts a new build. If nothing has started since step 3, open `README.md` on GitHub,
   tap the pencil, add a space, and commit.
6. When the build finishes, open the Worker's address, such as `https://graytide.yourname.workers.dev`. That's the
   game. Send the link to your friends.

## Playing

- Open the address in Safari or Chrome. To make it work like an app, add it to the home screen: in Safari, tap
  Share, then **Add to Home Screen**. It opens full screen from its own icon.
- PLAY WITH FRIENDS: one player hosts and the others join with the four-letter code. Up to four players.
- Progress is saved in each browser. On iPhone, the home-screen icon keeps its own progress, separate from Safari's.
  The game in Claude keeps its own progress too.

## Updating

When you get a newer `worker.mjs`, upload it to the repository the same way (it replaces the old one) and commit.
Cloudflare redeploys by itself. Games in progress drop for a moment and reconnect.

## What it costs

On Cloudflare's free plan, nothing. Online play uses Durable Objects, which the free plan includes with daily limits.
A day's limit covers several hours of four-player games. If it runs out, new online games can't connect until it
resets at midnight UTC. See https://developers.cloudflare.com/durable-objects/platform/pricing/.
 
