# thekeysoft.com

Company website for TheKeySoft, the software house operated by Shadi Abedrabboh for Programming Est. Plain HTML
and CSS, no build step, no cookies, no trackers.

The site is in English and Arabic. English is the default and lives at the root (`/`, `/services.html`, ...);
Arabic lives under `/ar/` with the same file names, right-to-left. Every page links to its other-language twin
from the header and declares it with `hreflang`, and `sitemap.xml` lists both. `404.html` carries both languages,
because GitHub Pages serves one 404 page for the whole site.

The site describes the company only. Each app keeps its own website, privacy policy and support contact, and the
company's privacy policy and terms say so.

## Before you publish

Check these against the business, and edit the HTML where they differ. Each page exists twice, so change the
English page and its twin under `ar/` together:

- `services.html` and `ar/services.html`: the six services, including "Learning platforms". Remove any you do not offer.
- `about.html` and `ar/about.html`: the founder paragraph.
- The mailbox `info@thekeysoft.com` must exist and receive mail.

## Publish on GitHub Pages

1. Create a repository, for example `thekeysoft.com`, and push the contents of this folder to its `main` branch.
   The `CNAME` file already holds `thekeysoft.com`.
2. In the repository: **Settings > Pages**, set **Source** to *Deploy from a branch*, branch `main`, folder `/`.
3. Optional but recommended: prove to GitHub that you own the domain, so no other GitHub user can publish a site
   on it. This is in your **account** settings, not the repository's:
   1. On GitHub, click your profile picture (top right) > **Settings** > **Pages** in the left sidebar.
   2. Click **Add a domain**, type `thekeysoft.com`, click **Add domain**.
   3. GitHub shows a TXT record: a host like `_github-pages-challenge-<your-github-user>` and a random value.
   4. At Name.com: **My Domains > thekeysoft.com > Manage DNS Records**, add a record of type `TXT`, host
      `_github-pages-challenge-<your-github-user>` (without `.thekeysoft.com`, Name.com adds it), and paste the
      value as the answer.
   5. Back on GitHub, click **Verify**. If it fails, wait a few minutes for DNS to update and click it again.
4. At Name.com (the domain's DNS host), **remove the parking records** first: today the domain points to Sedo
   parking at `91.195.240.94`. Then add:

   | Type  | Host | Value                  |
   |-------|------|------------------------|
   | A     | @    | 185.199.108.153        |
   | A     | @    | 185.199.109.153        |
   | A     | @    | 185.199.110.153        |
   | A     | @    | 185.199.111.153        |
   | AAAA  | @    | 2606:50c0:8000::153    |
   | AAAA  | @    | 2606:50c0:8001::153    |
   | AAAA  | @    | 2606:50c0:8002::153    |
   | AAAA  | @    | 2606:50c0:8003::153    |
   | CNAME | www  | `<your-github-user>.github.io` |

5. Back in **Settings > Pages**, wait for the DNS check to pass, then tick **Enforce HTTPS**. The certificate can
   take up to an hour to be issued.
6. Check that `https://thekeysoft.com` and `https://www.thekeysoft.com` both load.

## Email on the domain

Add the MX records of a mail provider at Name.com (Zoho Mail, Google Workspace, or Name.com's own email). The
stores send one-time codes to these addresses, so they must receive mail, and replying from them looks more
official than replying from a personal address.

## After it is live

- Verify the site in Google Search Console with the Google Account that owns the Play developer account, so Play
  Console can confirm the website automatically.
- Use `https://thekeysoft.com` as the developer or organization website in Play Console, App Store Connect and
  the D&B profile. Each app's privacy policy, support and account deletion URLs point to that app's own website.
