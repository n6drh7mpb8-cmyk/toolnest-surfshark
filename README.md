# ToolNest Digital – Surfshark referral landing page

A responsive static website prepared for GitHub Pages.

## Files
- `index.html` – landing page
- `privacy.html` – privacy information
- `disclosure.html` – affiliate disclosure
- `404.html` – not-found page

## Before publishing
1. Replace every `REPLACE-WITH-YOUR-EMAIL` placeholder in `index.html` and `privacy.html` / `disclosure.html` with an email address you control.
2. Check that the Surfshark referral URL in `index.html` is still your current personal link.
3. Read and adapt the privacy policy to your actual setup and legal circumstances. If you add analytics, forms, advertising pixels, embedded media or other tracking, update the policy and implement any required consent controls before using them.
4. Do not describe this site as Surfshark's official website. Keep the affiliate disclosure visible.

## Publish with GitHub Pages
1. Sign in at https://github.com/.
2. Create a new **public** repository, for example `toolnest-surfshark`.
3. Upload all files from this folder to the repository root (not inside an extra nested folder).
4. Open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch `main` and folder `/(root)`, then save.
7. Wait for GitHub Pages to build. The published URL will normally be:
   `https://YOUR-GITHUB-USERNAME.github.io/toolnest-surfshark/`
8. Open the published URL and test the home page, privacy page, disclosure page and both Surfshark buttons on desktop and mobile.

Official GitHub Pages guide: https://docs.github.com/en/pages/quickstart

## Pinterest
Use the published page URL as the Pin destination only if Pinterest accepts it. Do not use this site to disguise, cloak or bypass a blocked referral URL. The page should remain a genuine informational destination, and the outgoing referral link must be clearly disclosed. Pinterest may still block a destination or outgoing link under its policies.

Pinterest affiliate guidance: https://policy.pinterest.com/en-gb/commercial-and-branded-content-guidelines

## Notes
- This is a static website; no build tools or frameworks are required.
- The supplied page does not include analytics, forms or an email signup.
- Google Fonts are loaded externally; if you prefer no third-party font request, remove the two Google Fonts `<link>` elements and font-family references will fall back to system fonts.
