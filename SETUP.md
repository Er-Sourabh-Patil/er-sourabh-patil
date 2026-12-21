# Setup

1. Create a **public repository named `Er-Sourabh-Patil`** (exactly your GitHub username) if you do not already have your profile README repository.
2. Upload every file and folder from this ZIP to the repository root. Keep the `assets/` and `.github/workflows/` folders.
3. Open **Settings → Actions → General → Workflow permissions** and allow read and write permissions.
4. Open the **Actions** tab and run **Generate contribution snake** once, or wait for its scheduled run.
5. The workflow publishes `snake.svg` to the `output` branch. The README already references that generated SVG.

## Customize
- Replace the LinkedIn placeholder URL in `README.md` with your profile URL.
- Project links currently use known project URLs where available. Replace the profile-root links for projects whose exact repository URLs are not yet specified.
- GitHub stats, typing text, and skill icons are hosted image services; they need internet access to render.
- The custom SVG files in `assets/` are self-contained and stored in this repository.

All SVG animations are illustrative visuals, not live infrastructure telemetry. GitHub sanitizes SVG; CSS and SVG SMIL animations are used here, but rendering behavior can vary by client.
