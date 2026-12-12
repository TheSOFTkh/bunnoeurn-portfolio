# Try Bunnoeurn — Personal Portfolio

A static, bilingual software and creative portfolio for GitHub Pages. React 19 + Vite 7 + Tailwind CSS 4, with custom CSS for the visual system. No database, server, credentials, or paid backend is required. This is a personal website, not an ecommerce or SaaS service hosted on GitHub Pages.

## 1. Start locally (Mac / Windows)

Install Node.js 22.12+ (22 LTS is recommended), then open the extracted folder in Terminal or your IDE.

```bash
npm install
npm run dev
```

Open the localhost URL printed by Vite (normally http://localhost:5173).

Production build and local preview:

```bash
npm run build
npm run preview
```

The output is `dist/`. Commit the `package-lock.json` created by npm install; CI will automatically use `npm ci` when a lockfile exists. The ZIP does not include a lockfile or installed dependencies because the npm registry was unreachable during creation. The production Vite build must be verified after installing dependencies.

## 2. Make it yours before going public

- Edit `src/content.js`: both English and Khmer copy, name/spelling, profile details, skill claims, project descriptions, and scope. Confirm each project status and your specific contribution. The supplied project descriptions are scope summaries, not claims that the products are live or completed.
- Optional links in `profile`: email, GitHub, LinkedIn, Telegram, CV and photo. They are blank by design, so no fake contact information or CV links appear. Add your approved public details when ready. For local assets place the files in `public/` and use relative paths such as `./cv.pdf` or `./portrait.jpg`. Use files you are permitted to publish; remove private client data from screenshots.
- `src/App.jsx` renders original illustrative artwork in CSS and SVG. Replace it with real, approved project screenshots as available, with descriptive alt text and appropriate project status. Do not present the current artwork as real product UI.
- `src/styles.css`: visual tokens, gradients, animations, and responsive breakpoints. The website uses system/installed fonts with Khmer fallback; no font files are shipped. If a visitor lacks a Khmer font, configure a licensed web font yourself. Review Khmer copy with a fluent speaker before public launch.
- `index.html`: title, description and social preview metadata. After choosing a final domain, add canonical URL and OG URL/image; the project currently avoids assuming a live domain.

## 3. Publish using GitHub Pages

1. Create a new **public** repository, for example `personal-portfolio`, under the GitHub account or organization intended to own the website. GitHub Pages is available for public repositories with GitHub Free. Do not commit secrets, customer records or private CV details.
2. Run the following from the extracted project after `npm install` and a successful local build. Replace `YOUR_USERNAME` with the actual account or organization. Use a new empty repo to avoid overwriting existing work.

```bash
git init
git add .
git commit -m "Create personal portfolio"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/personal-portfolio.git
git push -u origin main
```

3. In your repository, open **Settings > Pages**. Under Build and deployment, select **GitHub Actions**.
4. The workflow `.github/workflows/deploy.yml` is included. In **Actions**, select **Deploy portfolio to GitHub Pages**, then **Run workflow** if the initial push occurred before Pages was enabled. Future pushes to main deploy automatically.
5. Verify the deployment URL shown in Settings > Pages and check the site on phone and desktop. Relative Vite asset paths support the default repository URL as well as a custom domain. The site uses one-page anchor navigation and does not require server-side routing.

## 4. Namecheap custom domain (optional)

Suggested company-branded personal subdomain: `bunnoeurn.thesoftkh.com`. If you prefer independent personal branding, use `mycv.com` (apex domain) or `portfolio.mycv.com` (subdomain) instead. Choose ONE primary Pages custom domain; other addresses can redirect using a redirect-capable host. Do not point all domains at the same Pages repo without planning redirects.

Before creating DNS records, verify ownership of the intended domain in GitHub account/organization Settings > Pages. If TheSOFTkh is the intended publishing organization, its generated TXT verification record must be for `thesoftkh.com` (the earlier `mycv.com` TXT code is not valid for `thesoftkh.com`). Keep the verification TXT record. Domain verification is account/organization-specific.

For `bunnoeurn.thesoftkh.com`, assuming TheSOFTkh is the actual publishing organization and Namecheap manages authoritative DNS:

1. GitHub repository > Settings > Pages > Custom domain: `bunnoeurn.thesoftkh.com` > Save.
2. Namecheap > Domain List > thesoftkh.com > Manage > Advanced DNS > Add New Record:
   - Type: CNAME Record
   - Host: `bunnoeurn`
   - Target: `TheSOFTkh.github.io`
   - TTL: Automatic
3. Wait for DNS verification and enable Enforce HTTPS when available. Check using `dig +short CNAME bunnoeurn.thesoftkh.com`.

If you publish from a different account, replace the CNAME target with `YOUR_USERNAME.github.io`. If Cloudflare or another provider manages DNS, add the record there instead. For the apex `mycv.com`, follow GitHub's apex-domain instructions (A/AAAA or supported ALIAS/ANAME records), not the subdomain CNAME instructions. Do not change existing root A, MX, email, or unrelated website records. No DNS changes or live deployment were performed by the assistant.

Official references:
- https://vite.dev/guide/static-deploy.html#github-pages
- https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site
- https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages

## Features

- EN / KH content switch and remembered language preference
- Dark / Light / System theme and remembered preference
- Responsive mobile navigation, adaptive grids and touch-friendly controls
- Animated gradient, floating code panel, scroll reveal and hover effects, with reduced-motion support
- 8 project cards, 4 project filter options, keyboard-accessible detail dialogs
- 6 skill groups, creative studio, and contact section with configurable public links
- GitHub Actions workflow for static deployments
- No external script or font requests at runtime; optional links are rendered only when supplied

## Before launch

Run `npm run build`, inspect the generated site, and test desktop Chrome/Safari, iOS Safari and Android Chrome. Check EN/KH, all filters and dialogs, navigation, reduced motion, all public links and optional CV download. Review identity, Khmer spelling, project status and any personal data before making the repository public. No actual API, login, contact form submission or database is included; those require an external service. The site currently directs contact inquiries to the official company website.

### Creation-time validation

The JSX source was transpiled with a local TypeScript compiler and exercised in headless Chromium using an available local React 16 preview runtime (not included in this project). Preview checks: eight initial project cards; design/video filter shows two cards; project detail dialog opens and closes with Escape; English/Khmer switch; light/dark theme change; responsive menu opens and closes after link selection; no horizontal document overflow at tested viewport widths from 320 to 1440 pixels. No JavaScript errors in these checks. The local environment denied npm registry access and normal HTTP browser navigation; the React 19/Vite/Tailwind production build, preference persistence across reload, actual mobile browsers and GitHub deployment remain to be tested. Screenshots were generated from the local preview and may differ slightly from the production build.
