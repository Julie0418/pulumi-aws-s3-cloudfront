# Static Website on AWS S3 + CloudFront with Pulumi

A static website hosted on Amazon S3 and delivered globally through Amazon CloudFront, with all infrastructure defined in Pulumi (TypeScript) and automated deployment via GitHub Actions.

## Architecture
- **Hosting:** Amazon S3 bucket configured for static website hosting (`index.html`, `error.html`), synced with the `@pulumi/synced-folder` component
- **Delivery:** Amazon CloudFront distribution with redirect-to-HTTPS and a custom 404 page
- **Infrastructure as Code:** Pulumi TypeScript program in `mypulumi/index.ts`
- **CI/CD:** GitHub Actions workflows for deploying (`.github/workflows/main.yml`) and tearing down (`.github/workflows/destroy.yml`) the stack

## Tech Stack
Pulumi · TypeScript · AWS S3 · AWS CloudFront · GitHub Actions

## Key Files
| File | Purpose |
|---|---|
| `mypulumi/index.ts` | Pulumi infrastructure program |
| `mypulumi/www/` | Website content |
| `.github/workflows/main.yml` | Deploy workflow |
| `.github/workflows/destroy.yml` | Teardown workflow |

## Deploy
```bash
cd mypulumi
npm install
pulumi up
```
Pushes can also trigger deployment through the GitHub Actions workflow.

## Author
Julekha Khatoon — Cloud & IT Support, Oshawa, Canada
