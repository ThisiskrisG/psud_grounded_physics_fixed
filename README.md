# Storyboard Creator Suite

The repository root is a static content hub for the included browser prototypes, storyboards, and creator tools. The Wobble House Rally page includes Xbox controller support in compatible browsers; it is not a native Xbox console build.

## GitHub Pages

The site is deployed from the `main` branch by the GitHub Actions workflow in `.github/workflows/pages.yml`.

- **Content hub:** <https://thisiskrisg.github.io/psud_grounded_physics_fixed/>
- **Wobble House Rally:** <https://thisiskrisg.github.io/psud_grounded_physics_fixed/wobble-house-rally-ai-collider/src/>

To enable deployment, set the repository's Pages build and deployment source to **GitHub Actions** in **Settings → Pages**. Subsequent pushes to `main` deploy the static site automatically; the workflow can also be started manually from the Actions tab.

## Local preview

From the repository root, run:

```bash
python3 -m http.server 4174
```

Then open <http://127.0.0.1:4174/>.
