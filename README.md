# Deepak Gupta - Portfolio Website

Static site: `index.html` + image files in the project root. No build step, no dependencies.

## Deploy (free, takes about 2 minutes)
**Netlify Drop** - go to app.netlify.com/drop and drag this whole folder in. You get a public URL immediately.
**Vercel** - `npm i -g vercel`, then run `vercel --prod` in this folder.
**GitHub Pages** - push the folder to a repo, then Settings > Pages > deploy from the main branch.
**Cloudflare Pages** - Create project > Direct Upload > drop the folder.

## Custom domain
Add your domain in the host's dashboard and set the DNS records it shows you.

## Edit
- Text, colours and layout: `index.html` (colours are the CSS variables at the top).
- Work gallery: the `const I=[...]` list in the script holds each image path, title and category.
  Add an image beside `index.html`, then add a line with `cat` set to uni, social, manip, thumb or ui. Set `feat:1` to feature it.
- The contact form opens the visitor's email app addressed to your email.
