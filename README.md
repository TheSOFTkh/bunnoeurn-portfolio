# Try Bunnoeurn — Personal Portfolio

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
