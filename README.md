# JTW Card Site

A one-page tap-to-share business card for **Judson Trade Works LLC**.

Designed for an NFC sticker on the back of an iPhone case — strangers tap their phone to yours, this page opens on their phone, they tap "Save to Contacts" and you're in.

## Files

| File | Purpose |
|---|---|
| `index.html` | The card page — single file, no build step, no dependencies |
| `judson.vcf` | The vCard the "Save to Contacts" button downloads |

## Preview locally

Just double-click `index.html`. It'll open in your browser. Try it on your phone too:

1. Make sure your computer and iPhone are on the same Wi-Fi
2. Find your computer's IP (Run > `cmd` > `ipconfig` > look for "IPv4 Address")
3. From the project folder run: `python -m http.server 8000`
4. On your phone, open `http://YOUR-COMPUTER-IP:8000/`

## Deploy to GitHub Pages (free hosting)

Once approved, deployment is ~5 minutes:

1. Create a new GitHub account if you don't have one (github.com → Sign up)
2. Create a new public repo named `jtw-card` (or anything you like)
3. Upload `index.html` and `judson.vcf` (drag & drop in the GitHub web UI works)
4. Repo → Settings → Pages → Source: "Deploy from a branch" → main / root → Save
5. Wait 1–2 minutes. Your site will be live at: `https://YOUR-USERNAME.github.io/jtw-card/`

That URL is what goes on the NFC sticker.

## Program the NFC sticker

1. Buy an **NTAG215 NFC sticker** ($5 for 10 on Amazon — search "NTAG215 NFC sticker")
2. Install the free **NFC Tools** app on your iPhone (App Store)
3. Open NFC Tools → Write → Add a record → URL → paste your GitHub Pages URL
4. Tap "Write" → hold the NFC sticker against the top-back of your iPhone for 2 seconds
5. Stick it on the back of your phone case

Now: anyone with an iPhone XR or newer can tap their phone to yours and your card pops up on their screen. They tap "Save to Contacts" — done.

## Why URL on the tag, not the .vcf directly

iPhones can't reliably read raw vCards from NFC. They CAN open URLs natively — and a URL pointing at a .vcf gives users a smooth "Add to Contacts" flow. You also get to update the page later (new services, photo, etc.) without reprogramming the sticker.

## Updating the card later

Edit `index.html` or `judson.vcf` → push to GitHub → live within seconds. The NFC sticker URL stays the same.
