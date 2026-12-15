# Asingura Rose Desire Portfolio

A single page portfolio built with Next.js 14, React, TypeScript, and Tailwind CSS.

## Run locally

```bash
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Deploy to Cloudflare Pages

This site is exported as static files. `npm run build` creates the `out` directory, which the GitHub Actions workflow deploys to Cloudflare Pages. The site does not need a Next.js server at runtime.

### One time setup

1. In Cloudflare, create a Pages project using **Direct Upload**. Note its project name. If you already have a project connected to Cloudflare Git integration, disable its automatic production builds to avoid deploying the same push twice.
2. In your GitHub repository, open **Settings**, then **Secrets and variables**, then **Actions**.
3. Add repository secrets named `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`. Create an API token with the **Account / Cloudflare Pages / Edit** permission.
4. Add a repository variable named `CLOUDFLARE_PAGES_PROJECT_NAME` and set it to the Pages project name from step 1.

After setup, each push to `main` runs type checking, linting, and a production build. If those checks pass, GitHub Actions deploys the generated `out` directory to Cloudflare Pages. Pull requests run the checks and build without deploying to production.

Connect a custom domain from the Pages project in the Cloudflare dashboard after the first successful deployment.

## Static hosting notes

The Next.js configuration uses `output: 'export'` and disables the built in image optimizer because Cloudflare Pages serves static assets. Server APIs, middleware, and other features that require a Next.js server are not part of this deployment.
