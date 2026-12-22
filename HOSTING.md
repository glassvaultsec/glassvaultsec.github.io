# Putting glassvaultsec.net live on GitHub Pages

GitHub Pages hosts a site like this one for free. These steps take about 20 minutes, plus up to a day for DNS to settle.

## Before you start

1. **Add your Canela web font.** Copy `Canela-Regular-Web.woff2` from your Canela web license download into the `fonts` folder, next to `Inter-Variable.woff2`. Your web license covers glassvaultsec.net, so it's fine to serve it here. Without it, the site falls back to a similar serif.
2. **Fill in the placeholders.** Open `index.html` in a text editor and search for:
   - `hello@glassvaultsec.net`: change it if you use a different address. Set up the mailbox before the site goes live.
   - `https://www.linkedin.com/`: replace it with your LinkedIn profile URL.
   - `<a class="btn solid" href="#contact">Get in touch</a>`: once your Calendly link exists, put it in place of `#contact` and change the words to `Book a 20-minute call`.

## Publish

1. Sign in to GitHub and create a new **public** repository. Name it `glassvaultsec.net` or anything you like.
2. On the new repository's page, click **uploading an existing file**. Drag in everything in this folder: `index.html`, `CNAME`, `_config.yml`, `security.txt`, and the `assets`, `fonts` and `writing` folders. Click **Commit changes**.
3. Add the security contact file. A Mac hides folders that start with a dot, so create this one on GitHub: click **Add file > Create new file**, type `.well-known/security.txt` as the name, paste in the contents of `security.txt` from this folder, and click **Commit changes**. Security researchers look for this file to report a problem with your site.
4. Go to **Settings**, then **Pages** in the left sidebar.
5. Under **Build and deployment**, set **Source** to **Deploy from a branch**. Choose the `main` branch and the `/ (root)` folder, then click **Save**.
6. Under **Custom domain**, type `glassvaultsec.net` and click **Save**.

## Point your domain at GitHub

At the company where you bought glassvaultsec.net, open the DNS settings and add:

| Type | Name | Value |
| --- | --- | --- |
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | YOUR-GITHUB-USERNAME.github.io |

Remove any old records for `@` and `www` that point to the previous host first. Don't add a wildcard (`*`) record.

## Finish

1. Back in **Settings > Pages**, wait for the DNS check to pass. That can take up to 24 hours.
2. Tick **Enforce HTTPS**.
3. GitHub recommends verifying the domain on your account so nobody else can claim it: your profile **Settings > Pages > Add a domain**.

## Once a year

`security.txt` carries an expiry date of December 18, 2027. Before then, change the `Expires:` line in both copies to a date about a year out.

## Updating the site later

Edit `index.html`, or ask Claude to, then upload the changed file to the repository the same way. The site updates within a minute or two.
