---
name: allianceauth-react
description: How to add a React + TypeScript single-page app to an AllianceAuth plugin, for pages that need rich client-side interactivity beyond Django templates (which remain the default UI) - a Vite + React + TypeScript app in frontend/ (React 19, react-router, @tanstack/react-query, react-bootstrap, i18next), package.json scripts, vite.config.ts with a manifest build, dev-server proxy to runserver and asset paths, copy-assets.sh to commit the build into the app's static dir so the wheel ships without Node, loading the Vite manifest from a Django template that extends allianceauth/base-bs5.html, a typed API client generated from the django-ninja OpenAPI schema with openapi-typescript + openapi-fetch, ESLint flat config, Prettier, Vitest with jsdom/Testing Library, i18n extraction, Makefile targets, frontend checks in pre-commit and CI (GitHub Actions or GitLab CI), and schema-drift and stale-build checks. Use this whenever adding or modifying a React/TypeScript/JavaScript app inside an AllianceAuth plugin, or the user mentions React, TypeScript, Vite, npm, node, a JS build, eslint, prettier, vitest, copy-assets, manifest.json, openapi-typescript, openapi-fetch, SPA, or "build the JS" - even if they don't name the tool explicitly.
---

**Django templates are the default UI** for AllianceAuth apps. They extend `allianceauth/base-bs5.html` (see the `allianceauth-app-dev` skill). Reach for a React + TypeScript app only for pages that need heavy client-side interactivity: live dashboards, complex filtering tools, single-page workflows. The setup below follows the `frontend/` layout used by [allianceauth-corp-tools](https://github.com/Solar-Helix-Independent-Transport/allianceauth-corp-tools).

The model:
- The source lives in `frontend/`, next to the Django app.
- The **built assets are committed** into `yourapp/static/yourapp/<bundle>/` and ship in the wheel, so installing the app never needs Node.
- The React app talks to the app's django-ninja API through types generated from its OpenAPI schema.

For the Python side of the repo (pyproject, tox, pre-commit, CI), see the `allianceauth-packaging` skill. Designing the django-ninja API itself is out of scope here; this skill starts from its OpenAPI schema.

## 1. Layout and toolchain

```text
frontend/
├── .nvmrc                 # current Node LTS, e.g. 26
├── package.json           # "engines": {"node": ">=26"}, "private": true, "type": "module"
├── package-lock.json
├── vite.config.ts  tsconfig.json  tsconfig.node.json  eslint.config.js
├── index.html  global.d.ts
├── copy-assets.sh  copy-langs.sh
├── openapi.json           # exported from the ninja API
├── i18n/
└── src/
    ├── main.tsx  App.tsx  queryClient.ts  testSetup.ts
    ├── api/               # Api.ts (typed client), YourApi.d.ts (generated)
    ├── Components/  Pages/  helpers/
```

- **Runtime:** React 19, react-router, `@tanstack/react-query`, react-bootstrap with `bootstrap` 5, i18next / react-i18next, and `openapi-fetch` + `js-cookie` for the API client (§5).
- **Dev tooling:** Vite with `@vitejs/plugin-react-swc`, TypeScript `strict`, ESLint flat config (`@eslint/js` + `typescript-eslint` + `eslint-plugin-react-hooks` + `eslint-plugin-react-refresh`), Prettier (`tabWidth: 2`, `printWidth: 100`), and Vitest with jsdom and Testing Library.

```json
"scripts": {
  "dev": "vite",
  "build": "tsc && vite build && ./copy-assets.sh",
  "lint": "eslint . --report-unused-disable-directives --max-warnings 0",
  "test": "vitest run",
  "test:watch": "vitest",
  "buildApiTypes": "npx openapi-typescript ./openapi.json -o ./src/api/YourApi.d.ts",
  "buildTranslations": "npx i18next-scanner --config i18next-scanner.config.cjs && ./copy-langs.sh",
  "checkApiTypes": "npx openapi-typescript ./openapi.json -o /tmp/YourApi.d.ts && diff -q /tmp/YourApi.d.ts ./src/api/YourApi.d.ts",
  "typecheck": "tsc --noEmit",
  "check": "npm run checkApiTypes && npm run typecheck && npm run lint && prettier -c ."
}
```

## 2. `vite.config.ts`

```ts
import react from "@vitejs/plugin-react-swc";
import { defineConfig } from "vitest/config";

export default defineConfig({
  plugins: [react()],
  test: { environment: "jsdom", setupFiles: ["./src/testSetup.ts"], css: true },
  server: {
    port: 3002,
    proxy: {
      "/yourapp/api/": { target: "http://localhost:8000", changeOrigin: true, secure: false },
      "/static": { target: "http://localhost:8000", changeOrigin: true, secure: false },
    },
  },
  build: {
    sourcemap: true,
    manifest: true,
    outDir: "build/static/",
    rollupOptions: {
      output: {
        assetFileNames: (assetInfo) => {
          let ext = assetInfo.name?.split(".").at(-1) ?? "bin";
          if (/png|jpe?g|svg|gif|tiff|bmp|ico/i.test(ext)) ext = "img";
          return `static/yourapp/bundle/static/${ext}/[name]-[hash][extname]`;
        },
      },
    },
  },
});
```

`npm run dev` serves on :3002 and proxies the API and static files to a local `runserver` on :8000, so you log in to Django there and develop against real data. Use `manualChunks` to split large vendor libraries (router, bootstrap, i18n, charts) into their own chunks. Add an `@` → `./src` alias here and in `tsconfig.json` `paths` for imports like `@/api/Api`.

## 3. `copy-assets.sh`: build output into the Django app

```bash
#!/bin/bash
set -euo pipefail
cd "$(dirname "$0")"
DEST=../yourapp/static/yourapp/bundle

rm -rf "$DEST/manifest.json" "$DEST/assets" "$DEST/static"
mkdir -p "$DEST"
cp build/static/.vite/manifest.json "$DEST/manifest.json"
cp -r build/static/assets "$DEST/assets"
cp -r build/static/static/yourapp/bundle/static "$DEST/static"
```

Never hand-edit files under the destination; every build overwrites them.

## 4. Loading the bundle from Django

The page template extends `allianceauth/base-bs5.html`, renders a `<div id="root">` with loading and error placeholders, and reads the Vite manifest at runtime, so hashed filenames never appear in the template. Pass `version=__version__` from the view as a cache-buster:

```django
{% block extra_javascript %}
<script>
  const BASE = "/static/yourapp/bundle/";
  fetch(`${BASE}manifest.json?version={{ version }}`, { cache: "no-store" })
    .then((r) => { if (!r.ok) throw new Error(r.status); return r.json(); })
    .then((manifest) => {
      const entry = manifest["index.html"];
      for (const css of entry.css ?? []) {
        document.head.append(Object.assign(document.createElement("link"), { rel: "stylesheet", href: BASE + css }));
      }
      for (const src of [...(entry.imports ?? []).map((k) => manifest[k].file), entry.file]) {
        document.head.append(Object.assign(document.createElement("script"), { type: "module", src: BASE + src }));
      }
    })
    .catch(() => {
      document.getElementById("loading-div").classList.add("d-none");
      document.getElementById("error-div").classList.remove("d-none");
    });
</script>
{% endblock %}
```

## 5. Typed API client

Export the ninja API's schema to `frontend/openapi.json`, generate types with `openapi-typescript`, and call the API through `openapi-fetch`:

```ts
// src/api/Api.ts
import type { paths } from "./YourApi";
import Cookies from "js-cookie";
import createClient from "openapi-fetch";

export const getApi = () =>
  createClient<paths>({
    baseUrl: "/",
    headers: { "x-csrftoken": Cookies.get("csrftoken") ?? "" },
  });
```

Wrap calls in an `unwrap()` helper that checks `response.ok` and throws an `ApiError` carrying the HTTP status and body. Components then use react-query with fully typed data.

## 6. `Makefile`

The Makefile covers the multi-step JS build tasks:

```make
buildjs:
	cd frontend/ && npm ci && npm run build

devjs:
	cd frontend/ && npm install && npm run dev

translate:
	django-admin makemessages -l en
	cd frontend/ && npm run buildTranslations
```

## 7. Keeping the build and API types honest

- **Editor settings:** add `[*.{js,jsx,ts,tsx,json,css}]` with `indent_size = 2` to `.editorconfig`, and add the built bundle directory to the pre-commit `exclude` block.
- **A schema export command with a drift check.** A `yourapp_openapi` management command writes `api.get_openapi_schema()` to `frontend/openapi.json`, and `--check` exits non-zero when the file is stale. A `make openapi` target runs it, then `buildApiTypes`.
- **Backend tests that guard the schema:**
  - `frontend/openapi.json` equals the live schema. Skip the test when `frontend/` is absent, as in an installed package.
  - Every operation's responses are typed schemas, not bare `dict`/`str`, so the React app never receives `unknown`.
- **The `check` script** (§1), wired into pre-commit as a local hook that only runs for `frontend/` changes:

  ```yaml
  - repo: local
    hooks:
      - id: frontend-check
        name: React app typecheck, lint and format
        entry: bash -c 'cd frontend && npm run check'
        language: system
        files: ^frontend/
        pass_filenames: false
  ```

- **A Node job in CI** on whichever host the repo uses, using the same Node LTS as `.nvmrc`, with the package build depending on it. It runs `npm ci`, `npm run check`, `npm test`, then `npm run build` followed by a stale-build check: `test -z "$(git status --porcelain -- yourapp/static/yourapp/bundle)"`. Set `SKIP: frontend-check` on the Python pre-commit job so the check runs only here.
  - **GitHub Actions:** `actions/setup-node` with `node-version-file: frontend/.nvmrc`.
  - **GitLab CI:** a `node:<LTS>-trixie` image job with `rules: changes: [frontend/**/*]` plus a tag rule, so it only runs when `frontend/` changes and on releases.

## Gotchas worth knowing

- **Rebuild before you release.** The wheel ships whatever is committed under `yourapp/static/yourapp/<bundle>/`, so run `make buildjs` and commit the result whenever the React app changes.
- **Asset paths are absolute under `/static/yourapp/bundle/`.** Keep `assetFileNames` and `copy-assets.sh` in sync. Moving the bundle means changing both, plus the template's manifest URL.
- **CSRF on mutating calls.** Every non-GET request needs the `x-csrftoken` header from the `csrftoken` cookie, so set it on the shared client, not per call.
- **Regenerate API types after backend API changes** (`buildApiTypes`). Stale types compile fine and fail at runtime.
