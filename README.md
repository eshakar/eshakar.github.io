# Esha's profile card

A responsive personal website for Esha, a Senior Full Stack Developer. The card highlights MERN Stack, Next.js and Python and gives visitors quick ways to connect or save Esha's contact details.

All HTML, CSS, JavaScript and icons are included in [index.html](index.html). No packages, build tools or server are required.

## Features

- The circular avatar uses Esha's GitHub photo and displays **E** while the image loads or if it fails.
- Light and dark themes follow the system preference until the visitor chooses a theme. The page remembers that choice when local storage is available.
- **Save Contact** downloads `Esha.vcf` with Esha's name, role and email address.
- **Copy Email** shows “Email copied!” after a successful copy. If the Clipboard API fails, the page tries selection-based copying, then presents the selected address for manual copying.
- GitHub, LinkedIn and email links have accessible names. Keyboard users get visible focus indicators, and the page respects reduced-motion preferences.

## Run locally

1. Download or clone the repository. If you downloaded a ZIP file, extract it first.
2. Double-click `index.html` to open it in a browser.
3. To customize the card, edit `index.html` in a text editor, save it and refresh the browser.

The card works offline with the initial avatar. Loading the GitHub photo and visiting external profiles require internet access.

## Testing performed

The following checks passed in Chrome after fixes for a toast that covered mobile links and delayed clipboard responses that could overwrite a newer result.

| Area | Checks |
| --- | --- |
| Layout | Tested 320 × 568, 375 × 667, 390 × 844, 568 × 320, 768 × 1024 and 1440 × 900 viewports. Checked horizontal overflow and toast placement. |
| Themes | Verified system defaults, 30 consecutive toggles, Enter and Space activation, persistence after reload and switching with storage blocked. |
| Accessibility | Checked accessible names, targets of at least 44 × 44 CSS pixels and text contrast at 320, 768 and 1440 pixels in both themes. Minimum measured text contrast was 5.97:1 in light mode and 8.57:1 in dark mode. |
| Contact download | Downloaded the vCard and verified its name, role and email fields. |
| Email copying | Simulated success, unavailable and denied clipboard access, manual selection, toast dismissal and delayed responses. |
| Avatar | Verified the GitHub photo and forced an image failure to check the initial in both themes. |
| Console | No console errors or uncaught exceptions appeared in the final regression run. |

These checks used Chrome's emulated viewports. Clipboard responses were simulated to preserve the system clipboard. For a live check, open the published site on a phone, copy the email into a blank note and preview the downloaded vCard in a contacts app.

## Publish with GitHub Pages

Publishing makes the email address and downloadable contact details public. Review them before uploading.

1. Sign in as `eshakar` and [create a public repository](https://github.com/new) named `eshakar.github.io`. Enable **Add README** to create the default branch.
2. From the repository's **Code** tab, choose **Add file → Upload files**. Upload only `index.html` and this `README.md` at the repository root. The uploaded README replaces the starter README.
3. Commit the files to `main`. If you use a pull request, merge it into `main` first.
4. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then click **Save**.
5. Allow up to 10 minutes for publishing. Return to **Settings → Pages** and open the published URL. For this repository name, the expected address is [eshakar.github.io](https://eshakar.github.io/).

If an existing site already uses `eshakar.github.io`, keep it intact by creating a separate repository named `profile-card` instead. With the default GitHub Pages domain, the project URL will be [eshakar.github.io/profile-card/](https://eshakar.github.io/profile-card/).

To update the live card, commit the revised `index.html` to the publishing branch. If the page does not appear, check the deployment status in **Actions** and confirm that lowercase `index.html` is at the root of the selected branch.

See the [GitHub Pages quickstart](https://docs.github.com/en/pages/quickstart) and [publishing source settings](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
