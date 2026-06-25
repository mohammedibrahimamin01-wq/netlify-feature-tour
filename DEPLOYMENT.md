# Deployment Guide

This guide provides instructions on how to deploy the Netlify Feature Tour project to production.

## Prerequisites

- [Node.js](https://nodejs.org/) (v18.14.1 or higher recommended)
- [npm](https://www.npmjs.com/)
- [Netlify Account](https://app.netlify.com/signup)
- [Netlify CLI](https://docs.netlify.com/cli/get-started/) (optional for local testing)

## Deployment Steps

### 1. Build the Project Locally

Before deploying, ensure that the project builds successfully:

```bash
npm install
npm run build
```

The build artifacts will be generated in the `dist` directory.

### 2. Deploy to Netlify

There are three main ways to deploy this project to Netlify:

#### Option A: Continuous Deployment (Recommended)

1. Push your code to a Git provider (GitHub, GitLab, or Bitbucket).
2. Go to the [Netlify App](https://app.netlify.com/) and select **Add new site** > **Import an existing project**.
3. Connect your Git provider and select this repository.
4. Configure the build settings:
   - **Build command:** `npm run build`
   - **Publish directory:** `dist`
5. Click **Deploy site**.

#### Option B: Netlify CLI

If you have the Netlify CLI installed, you can deploy directly from your terminal:

```bash
# Login to Netlify
netlify login

# Initialize the project
netlify init

# Deploy to production
netlify deploy --prod
```

#### Option C: Manual Deploy (Drag and Drop)

1. Run `npm run build` to generate the `dist` folder.
2. Go to the [Netlify App](https://app.netlify.com/).
3. Drag and drop the `dist` folder onto the deployment area.

## Verification

After deployment, verify the following:

1. Visit the deployed URL.
2. Navigate through the pages (Deploy Previews, Functions, etc.).
3. Test the form on the Netlify Forms page.
4. Check the Netlify dashboard for form submissions and function logs.

## Troubleshooting

- **Build Failures:** Check the build logs in the Netlify dashboard. Ensure that the Node.js version is compatible.
- **Form Not Working:** Ensure the `form` tag has a `name` attribute and that Netlify's build process detects it.
- **Functions Not Found:** Ensure the serverless functions are located in the `netlify/functions` directory.
