![Netlify examples](netlify-badge-examples.png)

# Netlify Feature Tour

**Access this demo site**: [https://feature-tour.netlify.app](https://feature-tour.netlify.app)

[![Netlify Status](https://api.netlify.com/api/v1/badges/fad6792e-1c44-44db-bd79-ea74b42b0f89/deploy-status)](https://app.netlify.com/sites/feature-tour/deploys)

## About this project

This project is a tour of Netlify features, built with [Astro](https://astro.build/). It demonstrates:

- **Netlify Functions:** Serverless functions for backend logic.
- **Netlify Forms:** Easy form handling without a backend.
- **Deploy Previews:** Automatic previews for every pull request.
- **Instant Rollbacks:** Quick recovery from deployment issues.

## Tech Stack

- **Framework:** Astro 7
- **UI Components:** Preact
- **Styling:** CSS
- **Deployment:** Netlify

## Getting Started

### Prerequisites

- Node.js (v18.14.1+)
- npm

### Installation

1. Clone the repository:

   ```bash
   git clone <repository-url>
   cd netlify-feature-tour
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

### Local Development

Run the development server:

```bash
npm run dev
```

The site will be available at `http://localhost:4321`.

### Quality Checks

Format the code:

```bash
npm run format
```

Check for linting issues:

```bash
npm run lint
```

Run Astro type checks:

```bash
npx astro check
```

## Production Build

To create a production build:

```bash
npm run build
```

The output will be in the `dist` directory.

## Deployment

For detailed deployment instructions, see [DEPLOYMENT.md](./DEPLOYMENT.md).

## License

This project is licensed under the MIT License.
