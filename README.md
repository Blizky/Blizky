# Blizky Addons

A lightweight, static website for sharing World of Warcraft addons.

## Website

The site is a single `index.html` file. It has no build step, package manager, or external dependencies.

## Publish with GitHub Pages

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and the `/(root)` folder, then save.
4. After GitHub finishes publishing, the site will be available at:

   https://blizky.github.io/Blizky/

GitHub Pages can take several minutes to publish the first time.

## Adding addons

When you have an addon ready to share:

1. Add its source folder to this repository (or keep its source in a separate repository).
2. Create a ZIP release and attach it to a GitHub Release. Include the install folder itself in the ZIP.
3. Replace the empty-state block inside `<div id="addon-list">` in `index.html` with an addon card. Link the card to the GitHub release page or ZIP asset.
4. Include the supported WoW client (Retail, Classic, or a specific Classic era) and the addon version in the card.

Example card:

```html
<article class="addon">
  <span class="tag">Retail · Interface 120000</span>
  <h3>Addon name</h3>
  <p>A short explanation of what the addon does.</p>
  <a href="GITHUB_RELEASE_URL">Download latest release ↗</a>
</article>
```

Keep release ZIPs attached to GitHub Releases rather than committing large packaged downloads directly to the website.
