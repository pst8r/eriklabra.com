# eriklabra.com

A plain static site with no build step. Upload the folder as-is.

## Structure
- `index.html`: home page and post list
- `blog/<slug>/index.html`: one folder per post, giving clean URLs like `/blog/agents-need-an-id-badge/`
- `style.css`: shared styles, with light and dark mode
- `CNAME`: tells GitHub Pages the custom domain

## Deploy option A: GitHub Pages (free)
1. Create a public repo, for example `eriklabra.com`, and upload these files to the root.
2. Go to Settings → Pages → Source: "Deploy from a branch" → `main` / root.
3. Set Custom domain to `eriklabra.com` and turn on Enforce HTTPS once the certificate is issued.
4. In GoDaddy DNS for eriklabra.com:
   - Remove the parking/forwarding records.
   - Add A records for `@` pointing to 185.199.108.153, 185.199.109.153, 185.199.110.153 and 185.199.111.153.
   - Add a CNAME record for `www` pointing to `<your-github-username>.github.io`.

## Deploy option B: Cloudflare Pages or Vercel (free)
Create a project, upload this folder as a direct upload (no framework), add `eriklabra.com` as a custom domain, and create the DNS records the dashboard shows you in GoDaddy. Delete `CNAME` if you use this option; it's only needed for GitHub Pages.

## Adding a post
1. English: copy `blog/agents-need-an-id-badge/` to `blog/<new-slug>/` and edit the text.
2. Spanish: copy `es/blog/agentes-gafete-presupuesto-reglas/` to `es/blog/<slug-en-espanol>/` and edit the text.
3. Point each version's language switch and `hreflang` links at the other.
4. On `index.html` and `es/index.html`, make the new post the `lead` article and move the previous one into `<ul id="more">` as an `<li class="story" data-tags="...">`.

## Topics
`data-tags` drives the topic filter. Use any of: `infrastructure`, `cloud`, `ai`, `networks`, `cybersecurity`, `digital-workplace`. Article tag links go to `/?topic=<tag>` (or `/es/?topic=<tag>`).

## Before going live
- Replace the two `https://www.linkedin.com/` links with your profile URL.
