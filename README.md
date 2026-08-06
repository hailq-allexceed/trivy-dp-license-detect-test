# 08-composer-missing-lock

Composer project — `composer.json` only, `composer.lock` intentionally
missing. Expected: system runs `composer install --working-dir=<path>`
automatically, generating `composer.lock` + `vendor/` in the workspace clone
(not written back to this fixture's own git history).

Packages: same 3 as `07-composer-with-lock` (phpmailer/phpmailer CVE-2016-10033,
drupal/core GPL-2.0-or-later, smarty/smarty LGPL-3.0).

Note: `composer.json` bakes in `config.platform.ext-gd` so `composer install`
succeeds even on a server without the `gd` PHP extension (this machine's own
limitation, unrelated to the fixture's purpose) — see plan Task 6 for why.
