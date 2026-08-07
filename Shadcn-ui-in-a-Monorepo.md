This guide shows how to set up shadcn/ui so a component can be added from an app like client, while the generated files are written into a shared package like ui.

The goal is:

- keep all reusable UI components in one shared package
- let the app install shadcn components into that shared package
- make imports work cleanly across the monorepo
- avoid the usual Tailwind, TypeScript, and package export issues

This repo already uses this pattern in apps/client/components.json, packages/ui/components.json, packages/ui/package.json, packages/ui/tsconfig.json, and apps/client/tsconfig.json.

## 0. Recommended Structure

Use a shared UI package for all shadcn components:

- apps/client is the consuming app
- packages/ui is the shared component package
- shadcn generates components into packages/ui/src/components/ui
- apps/client imports them through the package name, not by relative path

## 1. Add dependancies and initial configuration

```shell
pnpm add shadcn class-variance-authority clsx tailwind-merge lucide-react tw-animate-css @base-ui/react

```
src/lib/utils.ts

```ts
import { clsx, type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}

```

## 2. Configure components.json in Both Places

Create a components.json file in both:

- components.json
- components.json

The two files should match in almost everything.

The important difference is the Tailwind CSS path:

- in apps/client, the css field should point to the shared stylesheet exposed by packages/ui
- in packages/ui, the css field should point to the local stylesheet inside the package

Example pattern:

    {
      "$schema": "https://ui.shadcn.com/schema.json",
      "style": "base-luma",
      "rsc": false,
      "tsx": true,
      "tailwind": {
        "css": "@river/ui/globals.css",
        "baseColor": "zinc",
        "cssVariables": true
      },
      "iconLibrary": "lucide",
      "aliases": {
        "components": "@river/ui/components",
        "ui": "@river/ui/components/ui",
        "utils": "@river/ui/lib/utils",
        "hooks": "@river/ui/lib/hooks",
        "lib": "@river/ui/lib"
      }
    }

For the shared package, the same file should use:

    {
      "tailwind": {
        "css": "src/globals.css"
      }
    }

Everything else should stay aligned so the CLI resolves the same alias structure in both places.

## 3. Add the Shared UI Package as a Dependency of the App

The consuming app must depend on the shared package.

In apps/client/package.json, add the workspace package:

    "@river/ui": "workspace:*"

Use the real package name from packages/ui/package.json.

If the package is called @river/ui, use that exact name. Do not use a different name like @packages/ui unless the package itself is actually named that.

## 4. Declare React as a Peer Dependency in packages/ui

In packages/ui/package.json, add React and React DOM as peer dependencies:

    "peerDependencies": {
      "react": "^19",
      "react-dom": "^19"
    }

This prevents multiple React copies from being bundled and avoids hard-to-debug runtime issues.

## 5. Export the Shared Entry Points from packages/ui

The shared package should expose the files shadcn and the app need.

Add exports for:

- the package root
- globals.css
- lib/utils
- components/ui/*

Example:

    {
      "exports": {
        ".": {
          "import": "./src/index.ts",
          "default": "./src/index.ts"
        },
        "./globals.css": "./src/globals.css",
        "./lib/utils": "./src/lib/utils.ts",
        "./components/ui/*": "./src/components/ui/*.tsx"
      }
    }

This lets the app import shared UI pieces through package subpaths instead of deep relative imports.

## 6. Add TypeScript Path Aliases

TypeScript needs to understand the shared package paths in both the package and the app.

In packages/ui/tsconfig.json, add an alias for the package source:

    {
      "compilerOptions": {
        "paths": {
          "@river/ui/*": ["./src/*"]
        }
      }
    }

In apps/client/tsconfig.json, add a relative alias to the shared package source:

    {
      "compilerOptions": {
        "paths": {
          "@river/ui/*": ["../../packages/ui/src*"]
        }
      }
    }

Keep the app-side alias relative, because the app is resolving the package source from outside its own folder.

## 7. Add a Vite Alias in the App

TypeScript path aliases are not enough by themselves. Vite also needs to resolve the shared package during development.

In apps/client/vite.config.ts, add:

    resolve: {
      alias: {
        "@river/ui": path.resolve(__dirname, "../../packages/ui/src")
      }
    }

Without this, the app may compile in TypeScript but fail during runtime or dev server resolution.

## 8. Make Tailwind Read the Shared UI Styles

If the app uses Tailwind v4, it needs to import the shared stylesheet from packages/ui.

A common setup is:

- app stylesheet imports the shared stylesheet
- app stylesheet includes an @source entry for packages/ui/src so Tailwind scans the shared component files

Example:

    @import "tailwindcss";
    @import "@river/ui/globals.css";
    @source "../../../packages/ui/src/";

This is important because shadcn components in the shared package still rely on Tailwind utilities and theme variables.

## 9. Add a Root Export File in packages/ui

Create or maintain a root entry file such as index.ts so the app can import common exports from one place.

Example:

    export * from "./lib/utils";
    export * from "./components/ui/button";
    export * from "./components/ui/dropdown-menu";

This is optional for shadcn itself, but it makes app imports cleaner and keeps the package usable as a normal UI library too.

## 10. Install and Generate Components

From the app workspace, run shadcn commands as usual.

Example:

    pnpm dlx shadcn@latest add button

Because components.json points at the shared package paths, the generated component should land in packages/ui/src/components/ui instead of apps/client/src/components/ui.

If the aliases and exports are correct, the app can then import it through @river/ui.

## 11. Common Pitfalls

- The app package name must match the actual package name in packages/ui/package.json.
- The Tailwind css path in components.json should point to the shared CSS entry, not the local app CSS file.
- Vite aliasing is still needed even if TypeScript paths are configured.
- React and React DOM should be peer dependencies in packages/ui to avoid duplicate React instances.
- Export files in package.json should match the paths you want to import from the app.
- If Tailwind does not scan the shared package, the component may render without styles.

## 12. Minimal Checklist

- Add components.json to both apps/client and packages/ui
- Keep both files aligned except for the Tailwind CSS path
- Add @river/ui to apps/client dependencies
- Add react and react-dom as peer dependencies in packages/ui
- Export globals.css, lib/utils, and components/ui/* from packages/ui
- Add @river/ui/* paths in both tsconfig files
- Add the @river/ui Vite alias in apps/client
- Import the shared CSS and scan packages/ui/src with Tailwind

## 13. Example Workflow

1. Add or update the shared package configuration in packages/ui
2. Mirror the shadcn config in apps/client
3. Make sure the app depends on @river/ui
4. Add the TypeScript and Vite aliases
5. Run the shadcn add command from the app
6. Confirm the component files are generated in packages/ui/src/components/ui
7. Import the component from @river/ui in the app