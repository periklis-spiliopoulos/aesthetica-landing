# GitHub, Vercel, and Namecheap deployment

## 1. Create the GitHub repository

Create a new empty repository, for example `aesthetica-landing`. Do not initialize
it with a README, `.gitignore`, or license because this folder already contains
them.

From a terminal opened inside this folder:

```bash
git init
git add .
git commit -m "Add Aesthetica landing and legal pages"
git branch -M main
git remote add origin https://github.com/YOUR-GITHUB-USERNAME/aesthetica-landing.git
git push -u origin main
```

Alternatively, add the folder in GitHub Desktop and select **Publish repository**.
A private repository works with Vercel after GitHub access is authorized.

## 2. Import into Vercel

1. In Vercel, select **Add New > Project**.
2. Import the `aesthetica-landing` GitHub repository.
3. Confirm the Framework Preset is **Other**.
4. Leave Root Directory at the repository root.
5. The included `vercel.json` sets Output Directory to `public` and skips dependency installation.
6. No environment variables are required.
7. Deploy.

Test the temporary Vercel URL:

- `/`
- `/legal/`
- `/terms/`
- `/privacy/`
- `/assets/legal.css`
- `/assets/legal.js`
- `/assets/landing.css`
- `/assets/landing.js`
- `/robots.txt`
- `/sitemap.xml`

## 3. Add the custom domains in Vercel

In the Vercel project, open **Settings > Domains** and add:

1. `omniderma-aesthetica.com`
2. `www.omniderma-aesthetica.com`

Keep `www.omniderma-aesthetica.com` as the primary production domain. Preserve
the existing permanent redirect from `omniderma-aesthetica.com` to
`www.omniderma-aesthetica.com` in the Vercel Domains screen.

Vercel will display the exact DNS record required for each hostname. Copy those
values rather than relying on an old generic Vercel IP or CNAME from a tutorial.

## 4. Configure Namecheap DNS

1. Sign in to Namecheap.
2. Open **Domain List > Manage** for `omniderma-aesthetica.com`.
3. Confirm Nameservers are using a Namecheap DNS option if you want to manage
   records under **Advanced DNS**.
4. Open **Advanced DNS > Host Records**.
5. Remove conflicting parking, URL redirect, A, ALIAS, or CNAME records only for
   the hosts `@` and `www`.
6. Add the apex record for host `@` using the exact type and value shown by Vercel.
7. Add the subdomain record for host `www` using the exact type and value shown by Vercel.
8. Use Automatic TTL unless Vercel shows otherwise.
9. Keep all MX and email-verification TXT records unchanged.

Return to Vercel's Domains screen and use **Refresh** or **Verify** until both
hostnames show as correctly configured. Vercel provisions HTTPS automatically
after DNS validation.

## 5. Final checks

Confirm that each canonical URL returns HTTP 200 without a redirect.

- `https://www.omniderma-aesthetica.com/`
- `https://www.omniderma-aesthetica.com/legal/`
- `https://www.omniderma-aesthetica.com/terms/`
- `https://www.omniderma-aesthetica.com/privacy/`

Check redirects and site behavior.

- `https://omniderma-aesthetica.com/terms/` redirects to `https://www.omniderma-aesthetica.com/terms/`.
- Append `index.html?ref=test` to each canonical URL. Expect one HTTP 308 redirect to the directory URL with `?ref=test` intact.
- `robots.txt` points to `https://www.omniderma-aesthetica.com/sitemap.xml`, which lists the four canonical URLs above.
- English/Greek switching and the mobile layout work.
- The browser certificate is valid.

Use the following canonical URLs for references to the legal documents.

```text
https://www.omniderma-aesthetica.com/terms/
https://www.omniderma-aesthetica.com/privacy/
```
