# ChemCrack Tutor

Static HTML/CSS migration of the publicly accessible Google Sites home page. The existing Google Sites deployment and custom domain are not changed.

- Root and /home/ render the home page.
- /payment/ contains the owner-provided PayGlocal embed. Confirm its production environment, activation and allowed domains in PayGlocal before going live. No transactions have been tested.
- Upload your own JPEG photos in root images/. See images/README.md.
- Run locally: python -m http.server 8000, then open http://localhost:8000/.

The accessible source exposed only the home page text and certificate link, not rendered layout or image inventory. Typography, colors and hero dimensions are approximate; copy is lightly paraphrased. The navigation, demo email link, and payment page are additions for review. No deployment, DNS or GitHub Pages settings have been changed.
