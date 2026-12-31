# State
Updated: 2026-12-30 by Claude (Opus 5.6)

## Now

1.2.5 is released (tag `1.2.5`): on PHP older than 8.1 the plugin turns itself off with a Dashboard notice instead of a fatal. No local site links the plugin, so it had no smoke test. It also ships the fleet "current and consistent" pass: the fleet exclusion list in `.distignore` and `.gitattributes`, PHPStan at level 5 with a day-one baseline (11 errors), `config.platform.php` pinned to `Requires PHP` 8.1, and `mai-sites.json` gitignored.

## Next

- Nothing planned.

## Blocked / waiting on

Nothing.

## Verify

- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.

## Gotchas

- All PHP is in `mai-config-generator.php`. The JS in `assets/js` is hand-written, with no npm build.
- No test suite. PHPStan is the only automated check besides the guard.
- It calls Mai Engine functions (`mai_get_options`, `mai_get_dir`, `mai_has_string`), which sit in the PHPStan baseline as unknown functions.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.
