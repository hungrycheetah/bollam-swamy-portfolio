# Bollam Swamy — Portfolio

A responsive React portfolio based on the supplied resume.

## Run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. Run `npm run build` to create a production build in `dist`.

## LinkedIn feed

The LinkedIn section uses the Elfsight LinkedIn Feed widget configured in the Elfsight dashboard. Its source is Bollam Swamy's public LinkedIn profile, in a carousel showing the posts available to Elfsight. The free plan includes Elfsight branding and 200 widget views per month. Manage the widget's source, appearance, and plan in Elfsight.

## Deployment

The GitHub Actions workflow builds pull requests and deploys pushes to `main` to GitHub Pages. In the repository settings, set Pages → Build and deployment → Source to **GitHub Actions**. The site uses relative asset paths so it works under a project URL.
