# Tailored Tunes website

A static site in a single `index.html`, with no build step. The pages are
Home, About, Pricing, Request, and Contact, each at its own link
(`/#about`, `/#pricing`, `/#request`, `/#contact`).

## Files

```
index.html               the whole site
songs/scooter-song.mp3   (add this) the example song on the Home page
```

## Before you deploy: replace the sample details

Search `index.html` for these and change them to your own:
- "Tailored Tunes" is your studio name (already set)
- "Nikhil" is your name on the About page (already set)
- $40 (price), 5 days (turnaround), 1 round of changes

## Put it on GitHub

```bash
git init
git add .
git commit -m "Song website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
git push -u origin main
```

## Deploy on Vercel

1. Go to https://vercel.com/new and import the GitHub repo.
2. Framework preset: **Other**. Leave the build settings empty.
3. Click **Deploy**. Every push to `main` redeploys automatically.

## Getting request emails (IMPORTANT: one-time setup)

The "Send my request" button emails every request to
**rippustakamu@gmail.com** through FormSubmit (formsubmit.co, free, no account).

1. Open your **live Vercel site** (the form can't send from a preview).
2. Fill out the Request form yourself and click **Send my request**.
3. Check your Gmail, including **Spam** and **Promotions**, for an email from
   FormSubmit. Click **Activate Form**.
4. Send one more test request. It should arrive within a minute.

What the request emails look like:
- They come **from FormSubmit**, not from the customer's address. No website
  can send email from someone else's Gmail.
- The subject is "New song request from [their name]".
- They contain a table with their name, email, who the song is for, occasion,
  style, the date they need it by, and details.
- Hitting **Reply** goes straight to the email address they typed in.

If requests stop arriving: check Spam first, then make sure the form was
activated (step 3).

Optional: your email address is visible in the site's code. The FormSubmit
activation email gives you a random string to use instead. In `index.html`,
replace `"https://formsubmit.co/ajax/" + EMAIL` with
`"https://formsubmit.co/ajax/YOUR-RANDOM-STRING"`.
