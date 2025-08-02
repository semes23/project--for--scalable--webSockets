## Turborepo Project Blueprint

This repository serves as an official starting point for Turborepo-based projects.

### Getting Started

To initialize this example, execute the following command:

```sh
npx create-turbo@latest
```

### Project Overview

This Turborepo setup includes a collection of applications and packages:

  * **`docs`**: A [Next.js](https://nextjs.org/) application for documentation.
  * **`web`**: Another [Next.js](https://nextjs.org/) application.
  * **`@repo/ui`**: A foundational React component library, shared between the `web` and `docs` applications.
  * **`@repo/eslint-config`**: Standardized `eslint` configurations, incorporating `eslint-config-next` and `eslint-config-prettier`.
  * **`@repo/typescript-config`**: Centralized `tsconfig.json` files utilized across the monorepo.

All components within this project are built entirely with [TypeScript](https://www.typescriptlang.org/).

### Integrated Development Tools

This Turborepo comes pre-configured with several essential development tools:

  * **[TypeScript](https://www.typescriptlang.org/)**: For robust static type checking.
  * **[ESLint](https://eslint.org/)**: For maintaining code quality through linting.
  * **[Prettier](https://prettier.io)**: For automated code formatting.

### Building the Project

To compile all applications and packages, navigate to the `my-turborepo` directory and run:

```
cd my-turborepo
pnpm build
```

### Development Workflow

For concurrent development across all applications and packages, use the following command from the `my-turborepo` directory:

```
cd my-turborepo
pnpm dev
```

### Leveraging Remote Caching

Turborepo offers [Remote Caching](https://turbo.build/repo/docs/core-concepts/remote-caching) to facilitate sharing build artifacts among team members and CI/CD pipelines.

By default, caching operates locally. To enable Remote Caching, you'll need a Vercel account. If you don't have one, you can [sign up here](https://vercel.com/signup). Afterward, run these commands:

```
cd my-turborepo
npx turbo login
```

This command will establish authentication between the Turborepo CLI and your [Vercel account](https://vercel.com/docs/concepts/personal-accounts/overview).

To connect your Turborepo with its Remote Cache, execute the following from the root of your Turborepo:

```
npx turbo link
```

### Further Information

Explore more about Turborepo's capabilities through these resources:

  * [Tasks](https://turbo.build/repo/docs/core-concepts/monorepos/running-tasks)
  * [Caching](https://turbo.build/repo/docs/core-concepts/caching)
  * [Remote Caching](https://turbo.build/repo/docs/core-concepts/remote-caching)
  * [Filtering](https://turbo.build/repo/docs/core-concepts/monorepos/filtering)
  * [Configuration Options](https://turbo.build/repo/docs/reference/configuration)
  * [CLI Usage](https://turbo.build/repo/docs/reference/command-line-reference)