# AUTOPILOT OCTA — GitHub Pages deployment
Static informational website for the personal-use OCTA Studio 0.8 desktop app.
No server, JavaScript, paid hosting, database, custom domain or subscription needed.

## 1. Set your public support contact
Open index.html in Notepad (right-click > Open with > Notepad). Ctrl+H:
- Find: REPLACE_WITH_SUPPORT_EMAIL
- Replace with: the real email address you want to publish for support/privacy requests.
- Replace All, then Save.
Or from PowerShell inside this extracted folder run:
```powershell
$email = Read-Host "Public support email"
if ($email -notmatch '^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$') { throw "Enter a valid email" }
$p = Join-Path (Get-Location) 'index.html'
$s = [IO.File]::ReadAllText($p)
if (-not $s.Contains('REPLACE_WITH_SUPPORT_EMAIL')) { throw "Contact placeholder not found" }
[IO.File]::WriteAllText($p, $s.Replace('REPLACE_WITH_SUPPORT_EMAIL',$email), [Text.UTF8Encoding]::new($false))
```
The address will be visible to the public. Use a dedicated support address if desired.
Read all three pages and check that they match how you operate OCTA. The privacy
policy describes the current desktop implementation, including limitations.
Do not deploy with a placeholder.

## 2. Publish the website free
Recommended: a dedicated GitHub user Pages site at the host root, which makes
domain ownership verification easier.

1. Sign in at https://github.com/new.
2. Create a **Public** repository named YOUR-GITHUB-USERNAME.github.io,
   using your exact GitHub username, e.g. if your username is octa-example,
   the repository is octa-example.github.io. Initialize with a README.
3. In the repository, select Add file > Upload files. Upload the five files
   index.html, privacy.html, terms.html, styles.css, octa-logo.png from
   the extracted folder directly to the repository root. Include the empty
   .nojekyll file if convenient (the site also works without it).
   Do not upload the ZIP itself, the surrounding folder or your OCTA Studio
   application, its API keys, credentials, local database or videos.
4. Commit changes to main.
5. Open repository Settings > Pages > Build and deployment.
   Set Source to Deploy from a branch, choose main and /(root), then Save.
6. Wait for deployment; open the live HTTPS URL shown in Settings > Pages.
   Check Home, Privacy, Terms and the support address from a private browser.
   GitHub says deployment can take up to 10 minutes.

If you already have a user Pages site, do not overwrite it. You may create
a public repository named autopilot-octa and enable Pages the same way,
which gives https://YOUR-GITHUB-USERNAME.github.io/autopilot-octa/.
For Google domain ownership verification you may still need the ability to
publish verification files on the root user Pages site. Do not change your
existing site or claim ownership of github.io itself.

Official GitHub guide:
https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## 3. Verify site ownership if requested
Use the same Google account that is an owner or editor of your Google Cloud project.
- Visit https://search.google.com/search-console/welcome
- Select URL prefix, enter https://YOUR-GITHUB-USERNAME.github.io/ for the root
  user site, and continue. For a project-site property enter its full base URL.
- Choose HTML file verification, download Google's actual verification file.
- Upload that file unchanged to the root corresponding to the selected URL;
  commit, wait for Pages, and check the exact verification file URL loads publicly.
- Click Verify, and retain the file.

A project-path property may not be enough to verify the whole host for OAuth.
Google determines which domain and ownership method it accepts. If required,
verify the exact host root using your user Pages site. GitHub controls github.io;
you control your own GitHub Pages host, not the shared parent domain. If Google
rejects that host or requires a separately owned domain, don't invent URLs or
claim GitHub's domain. Continue using Testing while resolving it through Google,
or use a domain you already own if available. No paid purchase is required
for the website itself; OAuth acceptance of a free hosted domain is not guaranteed.

Google guide: https://support.google.com/webmasters/answer/9008080

## 4. Exact Branding fields
After successful deployment, open:
https://console.cloud.google.com/auth/branding?project=autopilot-octa-519303

For a root user Pages site:
| Field | Value (replace YOUR-GITHUB-USERNAME) |
| --- | --- |
| App name | AUTOPILOT OCTA |
| User support email | Your chosen Google support email |
| App logo | octa-logo.png (optional, under 1 MB) |
| Application home page | https://YOUR-GITHUB-USERNAME.github.io/ |
| Application privacy policy link | https://YOUR-GITHUB-USERNAME.github.io/privacy.html |
| Application terms of service link | https://YOUR-GITHUB-USERNAME.github.io/terms.html |
| Authorized domains | YOUR-GITHUB-USERNAME.github.io (no scheme or path; only if Google accepts and you can verify it) |
| Developer contact information | Your real contact email |

For a project Pages site use the actual /autopilot-octa/ prefix in all three
page URLs, but do not enter a path in Authorized domains.

Save. If Google requires Verify Branding / Publish branding, follow the
official prompts. Then visit:
https://console.cloud.google.com/auth/audience?project=autopilot-octa-519303
and publish the app if appropriate. A published OAuth status, branding
verification, sensitive-scope verification and YouTube API compliance/quotas
are separate processes. Personal-use exceptions may apply; do not describe the
app as a public service, bypass warnings or claim it is Google-verified.
Google may require further review or decline a configuration.

Keep the existing Desktop app OAuth client. The public site is **not** an
OAuth callback endpoint and should not be used for web client redirect URIs.
Reconnect your channels after moving to production as needed. Testing-mode
external refresh tokens for the YouTube scopes normally expire in seven days;
production removes that specific testing expiry but not other revocation risks.

Official references:
https://developers.google.com/identity/verification/authentication-policy-compliance
https://developers.google.com/identity/verification/authentication-verification
https://developers.google.com/identity/protocols/oauth2
https://developers.google.com/youtube/terms/developer-policies
https://developers.google.com/youtube/terms/api-services-terms-of-service

## 5. Remaining implementation work
The website is intentionally separate from the working desktop app. This package
does not modify OCTA Studio 0.8. The app still needs explicit in-app linked
privacy/terms acceptance, programmatic token revocation and periodic validation,
and automatic authorized-data retention and deletion controls for full API policy
implementation. Until addressed, the operator must review and manually manage
stored data and revocation, as explained in the privacy policy. Manual procedures
are not a substitute for required software controls. Don't treat this site as
proof of compliance or submit inaccurate claims to an OAuth reviewer.

The website has no sign-in forms or embedded videos, and no app analytics,
tracking or advertising scripts. GitHub's hosting privacy policy applies.
This document is not legal advice; review before publishing and update on
material changes.
