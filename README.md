# 07-composer-with-lock

Composer project with `composer.lock` (+ `vendor/`) already present. Expected:
no action, no warning — `composer.lock` embeds license metadata already.

Packages: phpmailer/phpmailer@5.2.16 (CVE-2016-10033, also LGPL-2.1),
drupal/core@10.6.15 (GPL-2.0-or-later), smarty/smarty@5.8.4 (LGPL-3.0).
Project's own composer.json declares "license": "proprietary" (Composer's
supported closed-source marker — stands in for the "no real public proprietary
Packagist package" gap noted during brainstorm).
