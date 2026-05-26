# SPacheco Creations Website

Static marketing and privacy policy site for SPacheco Creations projects, with Spectrum Seek as the featured app and Luma the Light Detective as a children's book project.

## Files

- `index.html` - reusable home page for the project list.
- `spectrum-seek/index.html` - dedicated Spectrum Seek landing page with app details and CSS-built game thumbnails.
- `spectrum-seek/privacy.html` - Spectrum Seek privacy policy page suitable for App Store Connect.
- `luma-the-light-detective/index.html` - dedicated landing page for the Luma book.
- `styles/main.css` - shared styling for the site.

## Before Publishing

The contact email in `spectrum-seek/privacy.html` is `spachecocreations@gmail.com`.

For a more trustworthy public launch, capture real iPhone screenshots from the Spectrum Seek simulator and either replace the CSS mockups in `spectrum-seek/index.html` or add them alongside the mockups.

## Local Preview

Open `index.html` in a browser, or serve the folder with any static server:

```sh
python3 -m http.server 8080
```
