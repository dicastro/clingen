# Deployment

## Platform: Cloudflare Pages

The application is deployed to Cloudflare Pages. This provides:
- Global CDN distribution
- Automatic HTTPS
- Preview deployments for every branch
- Cloudflare Workers support (for potential future use)

## Repository: GitHub

Code is hosted on GitHub. Cloudflare Pages is connected directly to the GitHub repository.

## Automatic Deployments

| Trigger | Environment | URL |
|---------|-------------|-----|
| Push to `main` | Production | `https://{project}.pages.dev` (or custom domain) |
| Push to any other branch | Preview | `https://{branch-hash}.{project}.pages.dev` |

Preview deployments allow testing in-progress work without affecting production. The URL for a branch preview is shown in the Cloudflare Pages dashboard and in GitHub PR comments (if the GitHub integration is configured).

## Build Configuration (Cloudflare Pages)

| Setting | Value |
|---------|-------|
| Build command | `npm run build` |
| Build output directory | `dist` |
| Node.js version | 20.x |

## GitHub Actions: Quality Gate

A GitHub Actions workflow runs on every push and pull request. It does **not** deploy (Cloudflare handles deployment); it enforces quality gates:

```yaml
# .github/workflows/ci.yml
# Triggers: push to any branch, pull request to main
# Steps: install → lint → type-check → test → build
```

The build step in CI ensures the production build always succeeds before code reaches `main`.

## SPA Routing

React Router uses `HashRouter` (`#/`-based URLs). This avoids the need for server-side redirect rules for SPA deep links, and works natively on Cloudflare Pages without additional configuration.

## Custom Domain

A custom domain can be configured in the Cloudflare Pages dashboard. DNS is managed in Cloudflare (if the domain is already there, it is a one-click setup).

## Environment Variables in Cloudflare

Environment variables (if needed in future) are set in the Cloudflare Pages dashboard under Settings → Environment variables. They are available at build time as `VITE_*` variables.