# State
Updated: 2026-12-08 by Claude (Opus 5.5)

## Now

1.2.4 is released (PUC 6.0). `develop` carries the fleet "current and consistent" pass: the fleet exclusion list in `.distignore` and `.gitattributes`, PHPStan at level 5 with a day-one baseline (11 errors), `config.platform.php` pinned to `Requires PHP` 8.1, and `mai-sites.json` gitignored.

## Next

- Patch re-release with the new exclusions (fleet plan decision 4B), when Mike approves it.

## Blocked / waiting on

Nothing.

## Verify

- `zsh ~/Plugins/.agents/audit.sh mai-config-generator` prints only the plugin name.
- `zsh ~/Plugins/.agents/stan-baseline.sh mai-config-generator check` reports no errors.
- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.

## Gotchas

- All PHP is in `mai-config-generator.php`. The JS in `assets/js` is hand-written, with no npm build.
- No test suite. PHPStan is the only automated check besides the guard.
- It calls Mai Engine functions (`mai_get_options`, `mai_get_dir`, `mai_has_string`), which sit in the PHPStan baseline as unknown functions.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.
