# Umesha Tilakarathna — academic website

This is a self-contained academic homepage designed for GitHub Pages using the supplied CV (December 2026). No build tools, packages, or subscriptions are required.

## Upload to GitHub

1. Open your repository: **https://github.com/Umesha-Tilakarathna/Umesha-Tilakarathna.github.io** (if this is your GitHub Pages repository).
2. Upload the **contents of this folder** to the **root** of that repository. `index.html` must be at the root, alongside `images/` and `assets/`.
3. In GitHub, go to **Settings → Pages** and set **Deploy from a branch → main → / (root)**. Save.
4. Visit **https://umesha-tilakarathna.github.io/** after deployment.

If your repository uses a different owner/username, the repository should be named `<github-username>.github.io` for a user homepage.

## Adding your photos — no HTML changes required

Upload these files using **exactly these names** (all lowercase):

| Image file | Where it appears | Suggested content |
|---|---|---|
| `images/profile.jpg` | Large portrait at top right | Professional headshot, ideally portrait / 4:5 |
| `images/ehg.jpg` | Preterm birth research card | EHG waveform, pilot study, or nonidentifying research figure |
| `images/lung-sounds.jpg` | Lung-sound research card | Heart/lung spectrogram or signal figure |
| `images/ppg.jpg` | Cardiovascular project card | PPG waveform, model schematic, or experiment |

The homepage displays elegant fallbacks until you add those images. JPG is the simplest format; the filenames in the HTML currently end in `.jpg`. If you use PNG or WebP files, update the corresponding `src="images/..."` names.

**Privacy:** Avoid including patient-identifiable or participant-identifiable research photos, clinical records, or raw data unless you have the appropriate permission.

## CV download

The file `assets/CV.pdf` is a copy of the supplied CV with the personal mobile number and the **referees' entire contact section** redacted for public posting. This avoids disclosing private contact information on a public GitHub repository. Review this public version before uploading; replace it with your preferred public CV if desired.

## Updating the homepage

Everything is in `index.html`. Open it with GitHub's pencil (Edit) icon. Search for the title or author name you want to update.

**Publications:** The manuscript statuses in the page reflect the supplied CV, not a live database. Update the status text when a paper is published. Check that linked Google Drive documents are actually public before distributing the site.

**Affiliations:** Check that current roles and time ranges are accurate before deploying.

**Contact:** The site's contact email is `umeshaamodama@gmail.com`; profile URLs are extracted from the hyperlinks embedded in the supplied CV.

## Design and technical details

- Responsive layout for desktop, tablet, and mobile
- Pure HTML, CSS, and a few lines of JavaScript
- No build tools, analytics, tracking scripts, or external dependencies
- No code compilation required
- Semantic HTML and accessible navigation
