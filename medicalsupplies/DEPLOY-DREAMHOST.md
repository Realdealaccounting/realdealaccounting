# Putting medicalsupplies.realdealaccounting.com live on DreamHost

Everything in this folder is a plain static site. No build step, no database,
no server code. Upload the files and it works.

## What's true of your setup right now

Checked against public DNS today:

| | |
|---|---|
| Nameservers | `ns1/ns2/ns3.dreamhost.com` — **all DNS is edited at DreamHost** |
| Apex `realdealaccounting.com` | A record to `216.198.79.1` — served by **Vercel**, not DreamHost |
| `care.` and `clarity.` | CNAMEs to `*.vercel-dns-017.com` — also on Vercel |
| `medicalsupplies.` | **does not exist yet** |

So DreamHost is where your DNS lives, and the main site is hosted elsewhere.
That is fine — it means this subdomain can go on DreamHost hosting without
touching anything that serves the main site.

**One thing to confirm before you start:** that your DreamHost plan includes
web hosting and not only DNS/registrar service. In the panel, go to
**Websites → Manage Websites**. If you see sites hosted there with a web
directory, you have hosting. If the list is empty or every row says "DNS
only", skip to [Plan B](#plan-b--vercel-instead) at the bottom.

---

## Step 1 — Create the subdomain in the panel

1. Sign in at **panel.dreamhost.com**
2. **Websites → Manage Websites → Add Website**
3. Enter the domain exactly:

   ```
   medicalsupplies.realdealaccounting.com
   ```

4. Choose **Host this website on DreamHost** (not "DNS only", not a redirect).
5. It will ask for:

   | Field | What to use |
   |---|---|
   | Web directory | leave the default, `/home/<your-user>/medicalsupplies.realdealaccounting.com` |
   | User account | your existing SFTP user is fine |
   | PHP version | irrelevant here — the site is pure HTML |
   | WordPress | **no** |

6. Create it.

Because your DNS is already at DreamHost, the panel adds the A record for the
subdomain itself. **You do not need to add a DNS record by hand.** (The CNAME
dance in `Marketing Funnel/DREAMHOST-DNS.md` was only needed because that page
was hosted on Vercel.)

## Step 2 — Turn on HTTPS

In **Websites → Secure Hosting** (older panels: **Domains → Secure Hosting**),
add a free **Let's Encrypt** certificate for
`medicalsupplies.realdealaccounting.com`.

Newer panels offer this during Add Website — if it did, you're done here.

The certificate usually issues within a few minutes but can take up to an
hour, and it will not issue until DNS resolves. Do this step, then leave it
alone.

## Step 3 — Upload the files

Connect by SFTP:

| Field | Value |
|---|---|
| Host | `<your-server>.dreamhost.com` (shown in panel under **Users → Manage Users**) |
| Port | `22` |
| Protocol | SFTP |
| User / password | your DreamHost shell/SFTP user |

Use FileZilla, Cyberduck, or WinSCP.

Upload **the contents of this folder**, not the folder itself, into
`/home/<your-user>/medicalsupplies.realdealaccounting.com/`.

When you're done the server should look like this:

```
medicalsupplies.realdealaccounting.com/
├── index.html
├── .htaccess
├── robots.txt
├── sitemap.xml
├── favicon.ico
├── favicon-16.png
├── favicon-32.png
├── favicon.png
├── apple-touch-icon.png
├── logo-mark-ibm.png
├── logo-mark-white.png
├── assets/
│   ├── rda.css
│   └── rda.js
└── img/
    ├── sister-edge.png
    └── sister-resolved.png
```

`DEPLOY-DREAMHOST.md` does not need to be uploaded. If it ends up there it
does no harm, but delete it if you'd rather it not sit on a public server.

Two things that go wrong here:

- **Uploading the folder instead of its contents**, which gives you
  `medicalsupplies.realdealaccounting.com/medicalsupplies/index.html` and a
  403 on the real address. If you get a directory listing or a 403, this is why.
- **Missing `.htaccess`**, because most SFTP clients hide dotfiles by default.
  In FileZilla: *Server → Force showing hidden files*. The site works without
  it; you just won't get the automatic http → https redirect.

## Step 4 — Check it

Give DNS about 15 minutes, then:

```powershell
nslookup medicalsupplies.realdealaccounting.com 8.8.8.8
```

Right now that returns `Non-existent domain`. Once the panel has published it,
you'll get a DreamHost IP back. Then open:

**https://medicalsupplies.realdealaccounting.com/**

Check these four things:

1. The RDA logo and the 35-year seal show in the top left (if they don't, the
   `assets/` and image files didn't make it up).
2. **Get a Cash Flow Review** opens the Let's Connect form.
3. **Free tax savings assessment** opens the form, and a test submission
   arrives — it posts to the same Formspree form the main site uses, and the
   lead is tagged `medicalsupplies.realdealaccounting.com` so you can tell
   where it came from.
4. The FAQ items open and close.

## Step 5 — After it's live

- Add the subdomain as its own property in **Google Search Console** and
  submit `https://medicalsupplies.realdealaccounting.com/sitemap.xml`.
- Link to it from the main site so it isn't an orphan — the natural spot is
  the Medical Practices card on `industries.html`, or a line in the services
  page. Internal links are most of what gets a new subdomain indexed.
- Fill in the proof line. There's a ready-made block commented out in
  `index.html`, in the financing section, waiting on one real client number.

---

## Plan B — Vercel instead

If the DreamHost plan turns out to be DNS-only, this page can go where
`clarity` and `care` already live, on your **rda14** Vercel team:

1. `vercel.com/rda14` → **Add New → Project → Deploy without Git**, or drag
   this folder onto the dashboard.
2. Project **Settings → Domains → Add** `medicalsupplies.realdealaccounting.com`.
3. Vercel gives you a CNAME target like `xxxxxxxx.vercel-dns-017.com`.
4. At DreamHost: **Manage Websites → DNS → Add a custom record**
   — Name `medicalsupplies` (just that word, not the full domain), Type
   `CNAME`, Value exactly what Vercel showed you.

The `_vercel` TXT record that let `care` and `clarity` onto this domain is
still in your DNS, so this should verify without a fight. Delete the
`.htaccess` if you go this way — Vercel ignores it.
