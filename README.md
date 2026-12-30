# Duncan Robertson — Design & Leadership

Private first-pass homepage concept. This is a static site, with no application dependencies, backend, tracking, or build step.

## Files
- `dist/index.html`: all copy, section anchors, story previews, diagram labels, contact links.
- `dist/styles.css`: responsive layout, brand color tokens, typography, diagrams, and focus styles.
- `dist/assets/icons/`: the seven selected Phosphor SVGs exported from Figma, plus their MIT license notice. Keep this folder alongside the HTML and CSS when deploying. The interest icons retain their original Marfa Sky 950 coloring; arrow icons inherit link and button colors through CSS masks.

## Local review
Open `dist/index.html` in your browser, or serve the folder locally, e.g. `python3 -m http.server 8000 --directory dist` from the project folder.

## Edit content
Edit the corresponding semantic HTML section. The diagrams are HTML/CSS, not image files. When a case study is ready, link its title or add a genuine link to it; do not add empty links.

The type system uses Nort from the Adobe Fonts web project linked in `dist/index.html`. CSS weights map to Regular (400), Bold (700), and Black (800). The Helvetica Neue/Helvetica/Arial stack remains as a fallback if the external stylesheet is blocked or unavailable. Adobe hosts the fonts; do not copy font files into the repository. An active Adobe Fonts subscription and the selected weights in the web project are required for continued web font delivery.

## GitHub Pages (when the homepage has been reviewed)
1. Create a repository under your own GitHub account.
2. Copy the **contents** of `dist/` into the repository root (or its `docs/` directory).
3. Commit the files. In the repository's Pages settings, choose deployment from a branch and select the correct branch and root or docs folder.
4. Verify the generated GitHub Pages URL and test the layout and links on desktop and mobile.

Assets are relative to the HTML file, so this can work at a repository subpath. No application-specific hosting configuration is needed for GitHub Pages. Do not publish until all copy, evidence, and any additional imagery have been approved.

## Next review
- Headline line breaks and visual weight, especially desktop versus mobile.
- Whether the first story should carry more or less homepage copy.
- Check Nort rendering at desktop and mobile sizes in an ordinary browser with network access.
- Permission-cleared real team charter, Beam examples, and FPDS artifacts for case-study pages.
- Confirm all contact destinations and editorial sign-off before public launch.
