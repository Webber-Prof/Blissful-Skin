# Blissful Skin — owner's manual

You never edit code. You edit two spreadsheets and drop in photos.

```
index.html          the shop page          ← don't touch
track.html          order status page      ← don't touch
assets/             styling and logic      ← don't touch
data/products.csv   YOUR PRODUCTS          ← edit in Excel
data/settings.csv   YOUR SETTINGS          ← edit in Excel
images/             YOUR PHOTOS            ← drop files here
apps-script/Code.gs paste into Google once ← setup only
```

---

## Part 1 — Put it online (15 minutes, once)

1. Free account at **github.com**.
2. **New repository**, name it `blissfulskin`, set it **Public** (Pages doesn't work on private repos on the free plan), tick *Add a README file*, Create.
3. **Add file → Upload files.** Unzip the site first, then drag the *contents* — `index.html`, `track.html`, `assets`, `data`, `images`, `apps-script` — onto the page. Not the outer folder. Commit.
4. **Settings → Pages.** Source *Deploy from a branch*, branch `main`, folder `/ (root)`. Save.
5. Two minutes later it's live at `https://yourusername.github.io/blissfulskin`.

Put that link in the Instagram bio where the phone number is now. Keep the phone number too.

> **Don't test by double-clicking `index.html`.** The shelf will be empty and a warning appears. Browsers block local file reads. It only works from a real web address.

---

## Part 2 — Orders and notifications (30 minutes, once)

Skip this and the site still works — Place Order falls back to WhatsApp with the full order pre-written. This part adds the order log, the emails and customer tracking.

1. New **Google Sheet**, name it `Blissful Skin Orders`.
2. **Extensions → Apps Script.** Delete what's there.
3. Paste in all of `apps-script/Code.gs`.
4. Change `OWNER_EMAIL` at the top to your email. Save.
5. Function dropdown → **setup** → **Run**. Approve permissions (Google warns about an unverified app — it's your own script; *Advanced → Go to (unsafe)*).
6. **Deploy → New deployment → ⚙ → Web app.** Execute as **Me**. Access **Anyone**. Deploy. Copy the `/exec` URL.
7. Paste it into `data/settings.csv` as the value for `orders_url`. Upload to GitHub.

Now every order lands in your Sheet and emails you within seconds.

> **After any later edit to `Code.gs`**: Deploy → Manage deployments → ✏️ → New version → Deploy. Saving alone doesn't publish.

---

## Part 3 — Updating products

Open `data/products.csv` in Excel. One row per piece.

| Column | What goes in it |
|---|---|
| `id` | short lowercase, no spaces — `pearl-halo-studs`. Never change it once orders exist. |
| `name` | what customers see |
| `category` | makes the filter buttons — Necklaces, Earrings, Rings, Bracelets, Watches |
| `price` | digits only. `749`, not `₹749` |
| `material` | shows under the name — "Anti-tarnish gold plated" |
| `status` | `available`, `sold out`, `preorder`, or `hidden` |
| `options` | sizes or letters, separated by `\|`. Blank if none. |
| `description` | the two lines on the card |
| `detail` | the smaller grey line — sizing, clasp type, what's included |
| `image` | filename in `images/`, e.g. `pearl-halo-studs.jpg` |
| `sort` | 1, 2, 3… order on the page |

**Options that change the price:**

```
16 inch|18 inch|20 inch (+50)
Size 6|Size 7|Size 8|Size 9
```

Picking the 20 inch adds ₹50 automatically. Use `(-50)` to take money off.

**Sold out:** set `status` to `sold out` — the card stays up with a badge and the button greys out. Better than deleting, because people still see the piece and ask when it's back.

**Made to order:** `preorder` shows a "Made to order" badge. Used for the initial necklace.

### Saving correctly

Excel: **File → Save As → CSV UTF-8 (Comma delimited) (.csv)**. Not plain CSV — that breaks the ₹ symbol.

### Getting it live

GitHub → `data/products.csv` → pencil icon → paste the new content → Commit. Live in a minute. Hard-refresh if you don't see it (`Ctrl+Shift+R`).

---

## Part 4 — Settings

`data/settings.csv`, the rows you'll actually touch:

| Key | Notes |
|---|---|
| `whatsapp` | `917427044189` — country code, no `+`, no spaces |
| `orders_url` | the `/exec` URL from Part 2 |
| `free_shipping_over` | in rupees |
| `ship_flat_india` | flat shipping charge |
| `policy_returns` | shows on the shipping section and at checkout |

---

## Part 5 — Photos

Drop files into `images/`, named to match the `image` column. Missing files show a grey placeholder naming what they wanted — nothing breaks.

You already have the hard part solved: shooting on a real hand is genuinely the right call and it's what separates this from every dropship page selling the same chains. Keep doing it. Just crop **square** for the website — the grid is square, and portrait photos get cut off at the top and bottom.

Resize to about 1000px wide before uploading. Straight-from-phone files are 4MB each and will make the page crawl on mobile data.

---

## When something goes wrong

**Shelf empty, red banner.** You opened it locally, or a CSV row has the wrong number of commas.

**A product vanished.** `status` is `hidden`, or `id` is blank.

**Price shows ₹NaN.** There's a comma or ₹ inside the price cell. Digits only.

**Orders not emailing.** `orders_url` blank or wrong, or you edited `Code.gs` without redeploying. Check the Sheet first — rows appearing but no email means it's the `OWNER_EMAIL` line.

**Tracking can't reach the system.** Deployment access isn't set to *Anyone*.

---

## Two things worth doing in the first week

**Add the link to Instagram** and to your story highlights. The site only works if people find it, and right now every order goes through a DM you have to answer manually.

**Keep answering DMs anyway.** The site doesn't replace that — it just means people can browse prices and sizes at 11pm without waiting for you. The orders that matter will still come with a conversation attached.
