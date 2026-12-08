# You Buy We Build website

Files:
- index.html: the whole site (styles and script are inside it)
- CNAME: tells GitHub Pages to serve the site at youbuywebuild.net

## Quote form
The form sends requests through FormSubmit to info@youbuywebuild.net. The first time anyone submits it on the live site, FormSubmit emails that inbox an activation link. Click it once, then requests arrive normally. Send yourself a test request after going live.

## Upload to GitHub Pages
1. Create a repo on GitHub (for example youbuywebuild-site).
2. Upload index.html and CNAME to the main branch (Add file > Upload files > Commit).
3. Go to Settings > Pages. Under "Build and deployment", pick "Deploy from a branch", branch main, folder / (root). Save.
4. In the same Pages screen, the custom domain should show youbuywebuild.net (from the CNAME file).
5. Point the domain at GitHub in Namecheap DNS, then tick "Enforce HTTPS" once GitHub offers it.
