# Symfony + Tailwind CSS template

A starting point for Symfony projects that avoids repeating the initial setup:
Symfony 8.1, Tailwind CSS, and shadcn styling are already configured.

## What's included

- Symfony 8.1 with Twig, AssetMapper, Stimulus, Turbo, Doctrine, and Security.
- Tailwind CSS 4 through SymfonyCasts Tailwind Bundle.
- shadcn and `tw-animate-css` styles imported through AssetMapper, with light
  and dark theme variables in `assets/styles/app.css`.

The template includes shadcn styling, not preinstalled Symfony UX Toolkit
components. Add components separately as needed; see the
[Symfony UX Toolkit documentation](https://ux.symfony.com/toolkit).

## Getting started

Requirements: PHP 8.4 or newer, Composer, and the
[Symfony CLI](https://symfony.com/download) for the development server.

1. Create a repository from this template or clone it, then enter its directory.
2. Install dependencies:

   ```bash
   composer install
   ```

   Composer also runs `importmap:install` to download the frontend dependencies.

3. Build the CSS and start the development server:

   ```bash
   php bin/console tailwind:build
   symfony serve -d
   ```

   Run `php bin/console tailwind:build --watch` in a separate terminal while
   developing to rebuild CSS when files change.

The template does not include an application page or home route. Add a
controller and template to start building your project.

## Customization

- Edit `assets/styles/app.css` to change the Tailwind imports and theme colors.
- Extend `templates/base.html.twig` in your templates; it loads the `app`
  AssetMapper entry point, which imports the stylesheet.
- Configure local environment values in `.env.local`, not in the committed
  `.env` file. Doctrine defaults to PostgreSQL; update `DATABASE_URL` if your
  project uses a database.

Run the test suite with `php bin/phpunit`.
