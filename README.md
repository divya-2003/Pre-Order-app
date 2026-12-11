# Aromas

Aromas is a restaurant ordering project built with React, TypeScript and Vite. The project is intended to make the food-ordering experience clearer for customers and provide a foundation for restaurant-side order handling.

## Project goals

- Browse the restaurant menu and review item details.
- Build and review an order before checkout.
- Support the project's configured checkout and payment flow.
- Help staff manage incoming orders and pickup workflows where enabled.
- Keep the customer experience responsive across desktop and mobile screens.

> **Project status:** This repository is under active development. Feature availability depends on the current application configuration and connected services. Verify payment, pickup and administrative flows in a development environment before using them operationally.

## Technology

- React 18 and TypeScript
- Vite
- Tailwind CSS and shadcn/ui
- React Router
- Supabase client integration
- Cashfree payment SDK dependency

## Getting started

### Requirements

- Node.js compatible with the project's Vite version
- npm (or Bun if you use the existing Bun lockfile)
- Environment configuration for any connected services used by your local setup

### Install and run

```bash
git clone https://github.com/divya-2003/aromas.git
cd aromas
npm install
npm run dev
```

Vite prints the local development URL in the terminal.

### Available scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the local development server |
| `npm run build` | Generate a production build (also runs the sitemap-generation prebuild script) |
| `npm run build:dev` | Build using development mode |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

The sitemap prebuild script uses `bunx`; install Bun as well if your environment does not already provide it.

## Environment configuration

1. Check the source code and your service dashboards to identify the environment variables required by your setup.
2. Add local values to an untracked `.env` file.
3. Configure production values through your hosting provider's environment-variable settings.
4. Never commit real API keys, payment credentials, access tokens, database credentials or private service-role keys.

The repository intentionally does not provide real credentials. If a credential has ever been committed to a public repository, revoke or rotate it with the relevant provider; deleting the file alone does not remove it from Git history.

## Security

- Keep server-only credentials on the server; variables prefixed with `VITE_` are exposed to client-side code.
- Validate payment results on the server before treating an order as paid.
- Use test/sandbox credentials during development.
- Report suspected vulnerabilities privately; see [SECURITY.md](SECURITY.md).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for a lightweight development and review checklist.

## Repository

Source code: https://github.com/divya-2003/aromas
