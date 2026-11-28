PERSONAL CHANNEL MANAGER — GitHub Pages

Before publishing:
1. Replace YOUR_SUPPORT_EMAIL@example.com in all three HTML files with your actual support email. Set the exact app name used in Google Cloud if different.
2. Review privacy.html against the actual application. This draft assumes a private desktop tool, local token files, local or in-memory API processing, no unrelated sharing or advertising, and GitHub Pages hosting. Edit any inaccurate statement, including storage, logs, cloud or AI providers, retention, and deletion practices. Implement the described controls and obtain agreement to the privacy policy before app use. The HTML itself does not enforce these practices.
3. Upload index.html, privacy.html and terms.html to the repository root (or /docs if that is the Pages source). Settings > Pages > Deploy from a branch > main > /(root) or /docs as appropriate.
4. Once published, enter the real URLs in Google Auth Platform > Branding. Add the authorized domain first. Example for a project site:
   Homepage: https://USERNAME.github.io/REPO/
   Privacy: https://USERNAME.github.io/REPO/privacy.html
   Terms: https://USERNAME.github.io/REPO/terms.html
   Authorized domain: USERNAME.github.io (if accepted by Google)
5. Verify domain ownership if Google requires it. Google may not accept a particular hosting subdomain; the template does not guarantee approval.
6. Save Branding, go to Audience, and publish the External application. Reauthorize accounts and store tokens privately.

Never upload credentials.json, token files, client secrets, videos or private logs to this public website repository.
