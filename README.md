# KineCount Public Support Site

This repository hosts the public support and privacy pages for KineCount, an iPhone-first, camera-based workout counter by Camca AI.

The repository name still contains `FormCoach-AI-Public` for historical reasons, but the public-facing app brand is **KineCount**.

## Public URLs

- Support URL: `https://caragao.github.io/FormCoach-AI-Public/`
- Privacy Policy URL: `https://caragao.github.io/FormCoach-AI-Public/privacy.html`

Use these in App Store Connect for both English (U.S.) and Portuguese (Brazil).

## KineCount PT (trainer app)

The `kinecount-pt/` folder holds the bilingual (English and Portuguese) support and privacy pages for KineCount PT, the trainer-side app. The KineCount pages above are not affected.

- Support URL: `https://caragao.github.io/FormCoach-AI-Public/kinecount-pt/`
- Privacy Policy URL: `https://caragao.github.io/FormCoach-AI-Public/kinecount-pt/privacy.html`

## GitHub Pages setup

Settings → Pages → Deploy from branch → main → root.

1. Open repository **Settings**.
2. Go to **Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Select branch **main**.
5. Select folder **/root**.
6. Save.
7. Wait for publication.
8. Verify `index.html` and `privacy.html` are reachable at the URLs above.

## Repository scope

This repository is for static public documentation only.

- No secrets belong in this repository.
- No private app code belongs in this repository.
- Do not add Apple credentials, Expo tokens, API keys, certificates, provisioning profiles, or private project materials.
