# ROG Store (starter website)

A static storefront for Georgia: laptops, gaming PCs, monitors and accessories.

## Preview locally
Open `index.html` in a browser.

## Important before publishing
- The starter includes demo products. In Admin, edit them and set real prices/details or delete them.
- Demo admin password is `change-me`. **Change it before publishing** in `index.html` (search for `change-me`). This is only a front-end demo lock, not secure authentication.
- Product edits are saved in the current browser's local storage only. They do NOT sync to other devices or customers. For a real shared admin panel, connect a database and authentication (e.g. Supabase) before public launch.
- Add your WhatsApp number by editing `index.html`: search for `const wa=...` and replace the empty fallback with your country code + number, digits only (e.g. 9955XXXXXXXX). Do not include `+`.
- Product image URLs must be public HTTPS image links.

## Publish free with GitHub Pages
1. Create/sign in to GitHub.
2. Create a new public repository named `rog-store`.
3. Upload `index.html` and `README.md` to the repository root.
4. Open repository Settings → Pages.
5. Under Build and deployment, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
6. Wait for GitHub to provide your `https://USERNAME.github.io/rog-store/` address.

## Connect your own domain
1. Buy a domain from a registrar (domain registration is normally paid; GitHub Pages hosting remains free).
2. In repository Settings → Pages → Custom domain, enter your domain (e.g. `rogstore.ge`) and save.
3. At your domain registrar, add the DNS records GitHub lists for your domain. For an apex domain, GitHub commonly uses A records `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`; for `www`, add a CNAME to `USERNAME.github.io`. Verify current values in GitHub's official docs before changing DNS.
4. Wait for DNS propagation, then enable Enforce HTTPS in GitHub Pages settings when available.

## Real admin panel upgrade
For shared product management, use a backend such as Supabase (database + authentication + image storage) and connect it to this frontend. Never rely on a password embedded in public JavaScript for real security.
