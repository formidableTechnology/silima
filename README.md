# silima.dev

One static page. No build step, no dependencies, no framework. Edit `index.html`,
commit, push.

```
index.html   the whole page
og.png       1200x630 social card (regenerate if the headline changes)
.nojekyll    stops GitHub trying to run Jekyll over it
```

The Apps Script that receives the form lives outside this repo, in
`../silima-form-setup/form-handler.gs`, so nothing about the handler beyond its
public URL ends up in a public repo.

## 1. The form (already wired up)

Signups go to a Google Sheet, through an Apps Script web app that runs as the
Google account owning it. No quota to blow through and no third party holding
the list.

- Sheet: **Silima signups**, tab `signups`, columns `timestamp` / `email`
- Script project: **Silima signup handler**, bound to that sheet
- Deployment: Web app, *Execute as: Me*, *Who has access: Anyone*
- The `/exec` URL is already in `index.html`

"Anyone" controls who may call the endpoint, not who may read anything. The
script source and the sheet stay private; a caller only ever gets back the small
thank-you page. The tradeoff is that the URL is visible in the published HTML, so
anyone can post junk rows to it.

Source of truth for the code is `../silima-form-setup/form-handler.gs`. Editing
the script in the browser does not update that file, and editing that file does
not update the deployment. After changing the code: paste it in, save, then
Deploy > Manage deployments > pencil > Version: New. Keeping the same deployment
keeps the same URL.

Alerts go to whoever owns the script. Set `NOTIFY_EMAIL` to send them elsewhere.

A repeat of an address already on the list is answered with the same thank-you
but writes no second row. That comparison ignores case and surrounding spaces,
and if reading the sheet fails for any reason it writes the row anyway: a
duplicate costs nothing, a dropped signup costs a lead. It is the only case
where a valid address does not produce a row.

Tested end to end on 2026-12-08. Accepted and written: plus-addressing, multiple
subdomains, underscores, hyphens, an apostrophe in the local part, mixed case,
and a two-letter domain. Rejected without a row: a malformed address. Accepted
and dropped: a filled honeypot, and a repeat submission. `GET` on the URL
returns "silima form handler is up."

The page shows success as soon as the request leaves the browser, because Apps
Script redirects through another host and the response cannot be read
cross-origin. The sheet is the source of truth.

## 2. Published

Live at <https://formidabletechnology.github.io/silima/>, from `main` / `root`
of the public repo `formidableTechnology/silima`. GitHub Pages will not serve a
private repo on a free account, which is why this one is public.

To update the page: edit `index.html`, commit, push. The build takes a minute.

## 3. Point silima.dev at it

DNS for silima.dev is at Squarespace. Do this **before** setting the custom domain
in GitHub, or Pages redirects the github.io URL to a domain that isn't answering
yet and you lose both.

1. If the domain is attached to a Squarespace site, detach it first.
2. Apex `A` records -> `185.199.108.153`, `185.199.109.153`, `185.199.110.153`,
   `185.199.111.153`
3. `CNAME` for `www` -> `formidabletechnology.github.io`
4. Wait for `dig silima.dev +short` to return those IPs.
5. Settings > Pages > Custom domain > `silima.dev` > Save, then tick
   **Enforce HTTPS** once the certificate is issued.

GitHub writes the `CNAME` file into the repo itself at step 5. Don't commit one by
hand beforehand.

## 4. Domain verification

`silima.dev` is a **verified** domain on the `formidableTechnology` account
(Settings > Pages > Verified domains), so no other GitHub user can attach it to
their own Pages site. Without this, deleting or renaming this repo while DNS
still points at `185.199.x` would leave the domain claimable by anyone.

That rests on a TXT record at Squarespace:

```
_github-pages-challenge-formidableTechnology   TXT   924536b5eed8e0cc410a0948f08e30
```

**Leave it there.** Removing it drops the domain back to unverified. Verification
covers immediate subdomains too.
