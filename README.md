# mycards-www

Website for [MyCards](https://github.com/mdelta/mycards), the offline-first Android app for loyalty cards.

Published at <https://apps.orisian.de/mycards>.

## Content

A single static page without a framework, build step, JavaScript or third-party requests:

| Path         | Content                                                                         |
| ------------ | ------------------------------------------------------------------------------- |
| `index.html` | The page; texts follow the app's Play store listing and README                  |
| `css/`       | Styles, mobile-first, light and dark mode follow the system setting             |
| `img/`       | Logo, favicon, Apple touch icon and the Open Graph image (Play feature graphic) |

The images come from the app repository (`branding/logo.svg`, `src/assets/icon/favicon.png`,
`fastlane/metadata/android/en-US/images/`). Colors follow the app (ADR-0009): `#0F766E` main color,
`#14B8A6` in dark mode.

The privacy policy and the user manual are not copied: the page links to the versions published from
the app repository (<https://mdelta.github.io/mycards/privacy>, <https://mdelta.github.io/mycards/manual>).

## Local preview

```bash
python3 -m http.server 8080   # then open http://localhost:8080/
```

Format with `npx prettier@3 --write index.html css/style.css`.

## Deployment

[`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) uploads `index.html`, `css/` and `img/`
with rsync over SSH on every push to `main` (or manually via "Run workflow"). Without any of the secrets
it skips the upload with a warning; with only some of them it fails.

| Secret               | Content                                                                        |
| -------------------- | ------------------------------------------------------------------------------ |
| `DEPLOY_HOST`        | Web server host name                                                           |
| `DEPLOY_USER`        | SSH user                                                                       |
| `DEPLOY_SSH_KEY`     | Private SSH key of a key pair used only for this deployment                    |
| `DEPLOY_KNOWN_HOSTS` | Host key line(s), e.g. from `ssh-keyscan -p <port> <host>`                     |
| `DEPLOY_PATH`        | Folder served as `/mycards`; rsync deletes files there that aren't in the site |
| `DEPLOY_PORT`        | Optional SSH port, default 22                                                  |

## License

GNU General Public License v3 or later (`GPL-3.0-or-later`) – see [LICENSE](LICENSE).
