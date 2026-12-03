# Hang Out?

A small interactive page that ends by asking her out. Plain HTML/CSS/JS, no build step — deploy as-is.

## 1. Set up the email form (one-time, ~1 minute)

The page has a "leave a note" box at the end that emails you her reply. Since this is a static
site with no backend, it uses [Web3Forms](https://web3forms.com) (free) to do the sending.

1. Go to https://web3forms.com
2. Enter your email: `sijojoshua3094@gmail.com`
3. Click "Create Access Key" and check your inbox to confirm
4. Copy the access key it gives you
5. Open `index.html`, find this line near the top of the `<script>` block:
   ```js
   var WEB3FORMS_ACCESS_KEY = "PASTE_YOUR_WEB3FORMS_ACCESS_KEY_HERE";
   ```
   and replace the placeholder with your real key.

That's it — no server, no API routes, nothing else to configure. Every time she submits a note,
Web3Forms emails it straight to you.

## 2. Push to GitHub

```bash
git init
git add index.html README.md
git commit -m "Initial version"
```

Then create a new repo on GitHub (github.com/new), and run the two commands it gives you, e.g.:

```bash
git remote add origin https://github.com/<your-username>/<repo-name>.git
git branch -M main
git push -u origin main
```

## 3. Deploy on Vercel

- Go to https://vercel.com/new
- Import the GitHub repo you just pushed
- Leave all settings as default (it's a static site — no framework, no build command needed)
- Click Deploy

Vercel will give you a live URL (like `your-repo.vercel.app`). That's the link to send her.

## Notes

- Everything is in one file (`index.html`) — fonts load from Google Fonts, no other dependencies.
- The "no" button in the final question is intentionally impossible to click — it dodges every tap.
- If you ever want to reuse the same access key for another project, Web3Forms lets you create more at the same email.
