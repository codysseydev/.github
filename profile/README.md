# Codyssey

Codyssey builds **Argus** — a suite of open-source packages that give Laravel applications visibility into their queued job lifecycle.

## The Argus suite

```
┌─────────────────────────────────────────────────────────────┐
│  argus (core)                                               │
│  Records every queued job: dispatched → started → done.    │
│  Postgres and MySQL storage backends, Redis write buffer,   │
│  alerting rules, saved searches.                            │
└──────────────────────────┬──────────────────────────────────┘
                           │ query service
          ┌────────────────▼────────────────┐
          │  argus-api                       │
          │  JSON HTTP API layer over the    │
          │  core query service.             │
          └────────────────┬────────────────┘
                           │ HTTP
          ┌────────────────▼────────────────┐
          │  argus-ui                        │
          │  React + TypeScript dashboard    │
          │  SPA. Build from source.         │
          └─────────────────────────────────┘
```

| Package | Repo | Packagist |
|---------|------|-----------|
| Core | [codysseydev/argus](https://github.com/codysseydev/argus) | [![Packagist Version](https://img.shields.io/packagist/v/codysseydev/argus)](https://packagist.org/packages/codysseydev/argus) |
| API | [codysseydev/argus-api](https://github.com/codysseydev/argus-api) | [![Packagist Version](https://img.shields.io/packagist/v/codysseydev/argus-api)](https://packagist.org/packages/codysseydev/argus-api) |
| UI | [codysseydev/argus-ui](https://github.com/codysseydev/argus-ui) | — (build from source) |

## Get started

### Core (required)

```bash
composer require codysseydev/argus
php artisan vendor:publish --tag=argus-migrations
php artisan migrate
```

On Packagist: [packagist.org/packages/codysseydev/argus](https://packagist.org/packages/codysseydev/argus). See the [core README](https://github.com/codysseydev/argus#readme) and the [docs](https://github.com/codysseydev/argus/tree/main/docs) ([configuration](https://github.com/codysseydev/argus/blob/main/docs/configuration.md), [usage](https://github.com/codysseydev/argus/blob/main/docs/usage.md)) for driver configuration (Postgres, MySQL, Redis buffer) and alerting setup.

### API layer (optional)

```bash
composer require codysseydev/argus-api
php artisan vendor:publish --tag=argus-api-config
```

On Packagist: [packagist.org/packages/codysseydev/argus-api](https://packagist.org/packages/codysseydev/argus-api). Requires `codysseydev/argus`. See the [api README](https://github.com/codysseydev/argus-api#readme) and the [docs](https://github.com/codysseydev/argus-api/tree/main/docs) ([API reference](https://github.com/codysseydev/argus-api/blob/main/docs/api-reference.md), [configuration](https://github.com/codysseydev/argus-api/blob/main/docs/configuration.md), [authentication](https://github.com/codysseydev/argus-api/blob/main/docs/authentication.md)) for route registration and authentication.

### Dashboard UI (optional)

The UI is source-only — there is no npm package.

```bash
git clone https://github.com/codysseydev/argus-ui
cd argus-ui
npm install
npm run build
```

Point the built `dist/` at a web server or integrate it into your Laravel public path. See the [ui README](https://github.com/codysseydev/argus-ui#readme) and the [docs](https://github.com/codysseydev/argus-ui/tree/main/docs) ([configuration](https://github.com/codysseydev/argus-ui/blob/main/docs/configuration.md), [development](https://github.com/codysseydev/argus-ui/blob/main/docs/development.md), [deployment](https://github.com/codysseydev/argus-ui/blob/main/docs/deployment.md), [architecture](https://github.com/codysseydev/argus-ui/blob/main/docs/architecture.md)) for environment variables and API base URL configuration.

## License

MIT. Maintained by [Davor Minchorov](https://github.com/davorminchorov).
