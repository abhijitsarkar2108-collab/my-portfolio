ABHIJIT — GITHUB-POWERED PORTFOLIO
==================================

FILES
- index.html : public portfolio + admin panel
- data.json  : starter content / public portfolio data
- uploads/   : created automatically when you upload photos/files

PUBLISH WITH GITHUB PAGES
1. Create a new GitHub repository (e.g. abhijit-portfolio).
2. Upload index.html and data.json to the repository root.
3. Open repository Settings > Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Select branch main and folder /(root), then Save.
6. Wait for GitHub Pages to publish your site.

PUBLIC PORTFOLIO
https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/

ADMIN PANEL
Open your public website and append #admin:
https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/#admin

FIRST-TIME ADMIN CONNECTION
1. Create a GitHub Fine-grained Personal Access Token:
   GitHub > Settings > Developer settings > Personal access tokens > Fine-grained tokens.
2. Choose "Only select repositories" and select this portfolio repository.
3. Grant Repository permissions: Contents = Read and write.
4. Create the token and paste it into the Admin connection screen.
5. The token is kept in sessionStorage for the current browser tab/session.
   It is NOT written into index.html or data.json. Never share it or paste it
   into a public repository file. Revoke it from GitHub if it is exposed.

HOW CONTENT IS STORED
- Text, links, skills and profile details are stored in data.json.
- Uploaded images/files are stored under uploads/ in the same repository.
- The Admin panel updates GitHub using its Contents API.
- Link items open the external website/app.
- File items open the uploaded file URL (download behaviour depends on browser).
- Photo items open an image preview.

IMPORTANT LIMITS / HONEST NOTES
- This is a static GitHub Pages website. GitHub Pages does not provide private
  server-side admin authentication. The #admin path is not a security boundary.
  The actual write permission is controlled by the GitHub token. Use a fine-grained
  token limited to this single repository, Contents read/write only.
- Anyone who obtains the token can write to the repository until the token is revoked.
- The current starter upload interface is intended for individual files up to ~10 MB.
  For larger APKs or files, use GitHub Releases and add the release download URL as
  a normal Link item instead of uploading the binary through this admin panel.
- Public assets in the repository are public. Do not upload private documents,
  personal information, secrets, or anything that should not be public.
- Keep the repository public for a public GitHub Pages portfolio on the standard
  GitHub Free plan.
- For a project repository page URL, paste its full https:// URL in the Admin panel.

CUSTOMIZATION
Use the Admin panel for profile, bio, skills and content. You do not need to edit
the code for normal updates. The visual layout can be customized in index.html
if you want a different design later.
