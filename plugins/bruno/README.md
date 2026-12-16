# Bruno Plugin for Backstage

Bring your [Bruno](https://www.usebruno.com) collections into [Backstage](https://backstage.io) and link them to the APIs they test.

[Live demo](https://backstage.usebruno.com) | [Documentation](https://docs.usebruno.com/integrations/backstage/overview) | [GitHub](https://github.com/usebruno/bruno-backstage-plugin)

![Bruno dashboard in Backstage](https://raw.githubusercontent.com/usebruno/bruno-backstage-plugin/main/assets/dashboard.png)

## Features

- **Link collections to your APIs.** Each API page lists its Bruno collections.
- **Preview a collection.** Browse its requests, parameters and code snippets in Backstage.
- **Find every collection in one place.** Search by name, or filter by owner and tag.
- **Add a collection from Backstage.** The plugin opens a pull request on GitHub for you.
- **Open in Bruno.** Go from Backstage to the Bruno app with one click.

## Before you start

Install the backend plugin first. Its [README](https://github.com/usebruno/bruno-backstage-plugin/blob/main/plugins/bruno-backend/README.md) covers the backend setup, catalog rules and Git access.

## Installation

From your Backstage root:

```sh
yarn --cwd packages/app add @usebruno/backstage-plugin
```

Import the Backstage UI stylesheet if your app doesn't already:

```ts
// packages/app/src/index.tsx
import '@backstage/ui/css/styles.css';
```

Then follow the steps for your frontend system: [new](#new-frontend-system) or [legacy](#legacy-frontend-system).

### Peer dependencies

The plugin supports Backstage 1.51 to 1.57. It uses the Backstage packages your app already has, so your app needs these installed:

- `@backstage/core-components`
- `@backstage/core-plugin-api`
- `@backstage/frontend-plugin-api`
- `@backstage/integration-react`
- `@backstage/plugin-app-react` (optional)
- `@backstage/plugin-auth-react`
- `@backstage/plugin-catalog`
- `@backstage/plugin-catalog-import`
- `@backstage/plugin-catalog-react`
- `@backstage/plugin-permission-react`
- `@backstage/ui`
- `react`
- `react-router-dom`

Most apps already have nearly all of them. If Yarn warns that one is missing, add it at the version that matches your Backstage release. You can find that version at `https://versions.backstage.io/v1/releases/<version>/manifest.json`.

## New frontend system

```tsx
// packages/app/src/App.tsx
import { createApp } from '@backstage/frontend-defaults';
import brunoPlugin, {
  brunoAppModule,
  brunoCatalogModule,
} from '@usebruno/backstage-plugin/alpha';

export default createApp({
  features: [
    // ...your existing features
    brunoPlugin,
    brunoAppModule,
    brunoCatalogModule,
  ],
});
```

- If your app sets `app.packages: all`, Backstage finds `brunoPlugin` by itself and you can leave it out. Keep the two modules, which add the Bruno icon.
- If your app already overrides the catalog's entity presentation API, leave out `brunoCatalogModule` and pass `kindIcons: { bruno: BrunoKindIcon }` to your own override.

### Turn parts of the plugin off

Every page, card and tab is an extension you can turn off. This example hides the Bruno card on API pages:

```yaml
# app-config.yaml
app:
  extensions:
    - entity-card:bruno/collections: false
```

See the [full list of extensions](https://docs.usebruno.com/integrations/backstage/configuration).

### Hide TechDocs on Bruno pages

Collections don't have TechDocs. To hide the empty tab and link:

```yaml
# app-config.yaml
app:
  extensions:
    - entity-content:techdocs:
        config:
          filter:
            $not:
              kind: bruno
    - entity-icon-link:techdocs/read-docs:
        config:
          filter:
            $not:
              kind: bruno
```

## Legacy frontend system

You need:

- `@backstage/app-defaults` 1.7.9 or later, with `<AlertDisplay />` in your app
- The catalog import page (`CatalogImportPage`)
- `scmIntegrationsApiRef` in `apis.ts`, as in the default Backstage app

Add the pages and the Bruno icon to your app:

```tsx
// packages/app/src/App.tsx
import {
  AddBrunoEntityPage,
  BrunoDashboardPage,
  BrunoKindIcon,
  brunoPlugin,
} from '@usebruno/backstage-plugin';

const app = createApp({
  // ...your existing options
  icons: { 'kind:bruno': BrunoKindIcon },
  bindRoutes({ bind }) {
    bind(brunoPlugin.externalRoutes, {
      catalogIndex: catalogPlugin.routes.catalogIndex,
    });
  },
});

// Inside <FlatRoutes>
<Route path="/bruno" element={<BrunoDashboardPage />} />
<Route path="/bruno/add" element={<AddBrunoEntityPage />} />
```

Next, add the sidebar item and the Bruno cards and tabs on your entity pages. Follow the [step by step guide](https://docs.usebruno.com/integrations/backstage/integration), or copy from our [example legacy app](https://github.com/usebruno/bruno-backstage-plugin/tree/main/packages/app-legacy/src).

## Configuration

| Key                             | Default             | Description                                                                                                        |
| ------------------------------- | ------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `bruno.allowRuntimeWrites`      | `false`             | Lets users add, edit and delete collections directly in Backstage. When `false`, they can only open a pull request |
| `catalog.import.entityFilename` | `catalog-info.yaml` | Name of the file added by the pull request                                                                         |

The [backend README](https://github.com/usebruno/bruno-backstage-plugin/blob/main/plugins/bruno-backend/README.md#configuration) covers the other settings and the permissions.

## Contributing

See [CONTRIBUTING.md](https://github.com/usebruno/bruno-backstage-plugin/blob/main/CONTRIBUTING.md).

## License

[MIT](https://github.com/usebruno/bruno-backstage-plugin/blob/main/plugins/bruno/LICENSE)
