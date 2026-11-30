# Unraid Community Apps

Unraid Community Apps templates for apps maintained by [Alex Swensen](https://github.com/AlexSwensen).

## Apps

| App | Description | Project |
| --- | --- | --- |
| [Sheafly](templates/sheafly.xml) | Notion-style notes app with cloud sync, offline support (PWA), and instant full-text search | [AlexSwensen/sheafly](https://github.com/AlexSwensen/sheafly) |
| [Shortlink](templates/shortlink.xml) | URL shortener with an admin dashboard, QR code generation, and scan analytics | [AlexSwensen/shortlink](https://github.com/AlexSwensen/shortlink) |

## Repository Layout

- `ca_profile.xml`: repository overview and metadata shown in Community Apps.
- `templates/`: one XML template per Docker app.
- `plugins/`: one XML wrapper per plugin (none yet).

## Adding a New App

1. Add a new XML template under `templates/`, one file per app.
2. Point the template's `TemplateURL` at the raw GitHub URL for that exact file, e.g. `https://raw.githubusercontent.com/AlexSwensen/unraid-community-apps/main/templates/<app>.xml`.
3. Mention the app in `ca_profile.xml` and the table above.
4. Commit and push.

## Support

Open an issue on the app's own repository (linked in the table above).
