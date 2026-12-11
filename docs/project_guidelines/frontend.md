<!-- esoul-guidelines:begin frontend -->
# Project guidelines - Frontend

## Stack

Vite builds the frontend assets on Node with pnpm. `package.json` and its lockfile are authoritative for versions ([tools.md](tools.md#versions)).

A Filament admin panel is a separate user interface: the Inertia and Vue rules do not apply to it. Only the Vite and command rules of this file hold for its theme; the theme's CSS follows the Filament layer.

## Vite and bundling

- Vite builds the frontend assets with the Laravel plugin (`@vite` in Blade views, the Laravel Vite entry points); `pnpm build` is part of CI.

## Frontend commands

- pnpm is the only package manager ([dependencies.md](dependencies.md#pnpm-repositories)).
- Vite builds the assets: `pnpm dev` serves them during development and `pnpm build` produces the production build that CI runs ([deployment.md](deployment.md#pipeline)).

## Tailwind CSS

<!-- from: package/filament -->
- A Filament panel is themed with a Filament theme: a CSS file built by Vite and registered on the panel (`viteTheme()`), generated with `php artisan make:filament-theme --pm=pnpm` (without the option Filament uses npm and creates an npm lockfile). The panel keeps Tailwind CSS whichever styling layer the project has (`package/tailwind-shadcn`, `package/design-system` or none). The theme and the application's own Blade views follow these Tailwind token rules: Tailwind CSS is configured CSS-first, with no JavaScript Tailwind configuration; the tokens are declared in the Tailwind entry (`app.css` in a project with `package/tailwind-shadcn`, the theme's own CSS otherwise) as semantic colours; no hex values and no arbitrary values where a token or a standard utility exists. The design-system and Vue rules do not apply to them.
- Colours come from the panel's colour configuration and the semantic design tokens, not from hex values in the theme; a utility class does not override a Filament component's internals where a panel option, a colour or a theme token exists.

> Local additions go below this managed block. Content outside the block is preserved when the guidelines are synced.
<!-- esoul-guidelines:end frontend -->
