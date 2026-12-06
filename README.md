# Mostafa Yehia Gouda — Cybersecurity & Digital Forensics Portfolio

A static, responsive portfolio website with a dedicated Autopsy laboratory gallery containing all **35 original screenshots** extracted from the supplied Activity 2 report.

## Run locally
Open `index.html` in a modern browser. No build step or package installation is required.

## Publish on GitHub Pages
1. Create a new **public** GitHub repository (for example, `digital-forensics-portfolio`).
2. Upload the complete contents of this folder. Keep the folder structure unchanged:
   - `index.html`
   - `styles.css`
   - `script.js`
   - `assets/` (including all 35 Autopsy screenshots)
   - `reports/` (the four original DOCX reports)
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. Wait for GitHub Pages to publish the site. The public URL will appear in the Pages settings.

## Important: make every screenshot visible to everyone
The gallery uses relative paths such as `assets/autopsy/01.png`. The screenshots are included in this repository as real image files. Do not upload only `index.html`; upload the entire folder structure. Anyone opening the published GitHub Pages URL can then view the gallery and open each original image at full size.

## Before publishing
- In `index.html`, replace the generic `https://github.com/` button URL with your personal GitHub profile or portfolio repository URL.
- Review the four DOCX reports in `reports/` and confirm they are the final versions you want to publish.
- If you want the site itself to be reachable by a public URL, enable GitHub Pages as described above. A ZIP file alone does not publish a website.

## Evidence and reporting note
The Activity 2 gallery captions describe the supplied screenshots. The portfolio intentionally does not claim hash verification, deleted-file recovery, or independent peer validation where those steps are not documented in the supplied evidence.
