# Sharmin Lopes Realty website (Astro)

A static website built with [Astro](https://astro.build). It has a homepage and a Reviews page.

## Run it on your computer

Requires Node 22.23.4 or newer.

```bash
npm install
npm run dev      # opens a live preview at http://localhost:4321
npm run build    # creates the finished site in the dist folder
```

## Where to change things

| To change | Edit this file |
|---|---|
| Reviews (add, fix, remove) | `src/data/reviews.json` |
| Review photos and logo | `public/images/` |
| Homepage text, phone, email | `src/pages/index.astro` |
| Menu and footer (DRE number) | `src/layouts/Base.astro` |
| Social icons and links | `src/components/Social.astro` |
| Colors and fonts | `src/styles/global.css` |

### Adding a review
Add an entry to `src/data/reviews.json`:

```json
{
  "title": "Great experience!",
  "text": "The client's words, exactly as written.",
  "author": "Name, Buyer, City",
  "photo": "/images/my-photo.webp",
  "photoAlt": "Clients celebrating with Sharmin",
  "featured": false
}
```

`author`, `photo` and `photoAlt` are optional. `"featured": true` also shows the review in the homepage carousel. The counter, for example (3/18), updates by itself.

## Publish with GitHub and Netlify

1. Create a new repository on github.com and push this folder to it.
2. In Netlify choose **Add new site, Import an existing project**, pick GitHub, then select the repository.
3. Netlify reads `netlify.toml`, so the build command (`npm run build`) and publish folder (`dist`) are already set. Click Deploy.
4. In Domain management, add `homesbysharmin.com` and follow the DNS steps Netlify shows.

Every time you commit a change to GitHub, Netlify rebuilds and republishes the site.
