# Japan Property Investment — Landing Page

A single-page static website targeting international investors interested in Japanese real estate.

## Deployment

This is a purely static site (single `index.html` with embedded CSS/JS). Deploy anywhere:

### GitHub Pages
1. Push to a GitHub repo
2. Go to Settings → Pages → Deploy from branch (`main`, root `/`)
3. Site live at `https://<user>.github.io/<repo>/`

### Netlify
1. Drag-and-drop the folder at [app.netlify.com/drop](https://app.netlify.com/drop)
2. Or connect your Git repo for continuous deployment

### Vercel
```bash
npx vercel --prod
```

### Any Static Host
Just serve `index.html`. No build step required.

## Customisation

- **Contact form**: Currently uses a Formspree placeholder. Replace the `action` URL in the `<form>` tag with your endpoint.
- **Colors**: Search for `--gold`, `--bg`, `--bg-card` CSS variables at the top of the `<style>` block.
- **Content**: All content is in the single HTML file — edit directly.

## License

© 2026 All rights reserved.
