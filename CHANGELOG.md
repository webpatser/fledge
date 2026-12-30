# Release Notes

## [Unreleased](https://github.com/webpatser/fledge/compare/v13.1.2.1...master)

* Bump framework to v13.50.0.2 (Laravel v13.50.0 sync plus PHP 8.6 idioms; new `php artisan preload:cache` writes an OPcache preload file and `preload:clear` removes it; signed URLs with a malformed or repeated `expires` are rejected, and queued broadcasts of `ShouldBeEncrypted` events and notifications are now encrypted); requires `^13.50.0.2`; skeleton release v13.50.0.2
* Bump framework to v13.49.0.3 (Carbon floor `^3.17`, `egulias/email-validator` floor `^4.0.7` and `league/commonmark` floor `^2.12`, all for security advisories; the `email` rule rejects a leading space or tab again); requires `^13.49.0.3`; skeleton release v13.49.0.3
* Lock `egulias/email-validator` at 4.0.7, `league/commonmark` at 2.12.1 and `nette/utils` at 4.1.7 for their advisories
* Lock `nesbot/carbon` at 3.17.0, which fixes two advisories about quadratic CPU time when parsing very long input; skeleton release v13.49.0.2 (2026-12-28)
* Lock `webpatser/fledge-portable-ascii` at v2.1.2.1 (linear-time `ASCII::remove_invisible_characters()`, bounded language cache, faster ASCII slugs). Its string methods are now `#[\NoDiscard]`: ignoring a result gives a PHP warning
* Bump framework to v13.49.0.2 (Laravel v13.49.0 sync, PHP 8.6 idioms, and cache lock and concurrency limiter waits inside a fiber now go through `Sleep`, so `Sleep::fake()` sees them); requires `^13.49.0.2`
* Raise the fledge-fiber floor to `^13.49.0.1` (`fledge-pgsql` now reports the server version like `pdo_pgsql`, so the framework's PostgreSQL version checks work)
* Bump framework to v13.48.0.3 (ramsey/uuid replaced by webpatser/uuid behind `Fledge\Support\Uuid`; `Str::uuid()`, `orderedUuid()` and `uuid7()` now return `Fledge\Support\Uuid` instead of `Ramsey\Uuid\UuidInterface`, code importing `Ramsey\Uuid` directly must require ramsey/uuid itself or switch); requires `^13.48.0.3`
* Raise the fledge-fiber floor to `^13.48.0.1` (league/uri replaced by native `Uri\Rfc3986\Uri`, HTTP/1 Keep-Alive timeout fix, `Fledge\Fiber\Search` deprecated in favour of webpatser/fledge-elasticsearch)
* Bump framework to v13.48.0.2 (Laravel v13.48.0 sync plus PHP 8.6 idioms); requires `^13.48.0.2`
* Raise the fledge-fiber floor to `^13.47.0.3` (HTTP/2 server, client and parser fixes; recommended for servers that accept HTTP/2 directly)
* Bump framework to v13.47.0.3 (security fixes in `Support\Uri`, new `php artisan fledge:audit`); requires `^13.47.0.3`; fledge-fiber floor raised to `^13.47.0.2` (HTTP server hardening, PKSA-hqcs-kxgp-5kvw)
* Bump framework to v13.47.0.2 (Laravel v13.47.0 sync plus PHP 8.6 idioms); requires `^13.47.0.2`; fledge-fiber floor raised to `^13.47.0.1`, which keeps MariaDB JSON selectors from resetting or discarding pooled connections and retries a lost Redis handshake once
* Bump framework to v13.46.0.3 (predis floor raised to ^3.8.1 for its security advisories; the Redis connection and broadcaster handle predis 3's refused-connection and timeout exceptions again); requires `^13.46.0.3`
* Bump framework to v13.46.0.2 (Laravel v13.46.0 sync plus PHP 8.6 idioms; includes a fix so `Uri` keeps IPv6 hosts compressed); requires `^13.46.0.2`
* Bump framework to v13.45.0.3 (PHPStan 2.3.7)
* Bump framework to v13.45.0.2 (Laravel v13.45.0 sync)
* Raise the framework floor to `^13.44.1.6` (fledge-framework v13.44.1.6): Symfony `^8.1.12` security floor; the lock resolves Symfony 8.2.0 and `composer audit` is clean.
* Bump `packages/framework` to `e02fe2b627` (fledge-framework v13.44.1.6)
* Add `#[\Override]` to `AppServiceProvider::register()`, `User::casts()` and `UserFactory::definition()`.
* **Breaking:** require PHP 8.6 (`"php": "^8.6"`); PHP 8.5 is no longer supported. CI runs on 8.6 only, with `zend.assertions=1`. The README states the PHP version policy: only the latest stable PHP release is supported.
* Raise the framework floor to `^13.43.0.3` (fledge-framework v13.43.0.3) and fledge-fiber to `^13.43.0.3`; both run on the Fledge event loop (`webpatser/fledge-loop`) instead of Revolt. Skeleton release v13.43.0.3.
* Drop `symfony/polyfill-php86`, which is redundant on PHP 8.6.
* Bump `packages/framework` to `5937c02b8d` (fledge-framework v13.44.1.2, Laravel v13.44.1).
* README: amphp and Revolt credited as the origins of Fledge's async layer and event loop, which Fledge now maintains independently.

* Raise the framework floor to `^13.42` (fledge-framework v13.42.0.4) and fledge-fiber to `^13.42` (v13.42.0.3); skeleton release v13.42.0.4 (2026-11-18).
* Fix the shipped fiber DB connections: rename `amphp-mysql`, `amphp-mariadb` and `amphp-pgsql` (connections and drivers) to `fledge-mysql`, `fledge-mariadb` and `fledge-pgsql`, the drivers `fledge-fiber` registers. Existing apps must rename theirs and update `DB_CONNECTION`.
* Remove `url` from the fiber connections: `DB_URL` would replace their driver with the URL scheme and make them blocking PDO connections. Use `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME` and `DB_PASSWORD` for them.
* Default `REDIS_CLIENT` is now `fledge` (was `amphp`, which has no connector). Existing apps with `REDIS_CLIENT=amphp` must switch to `fledge` or `phpredis`.

* Sync with Laravel skeleton v13.11.0, framework v13.35.0.2
* Bump `packages/framework` to v13.33.0.2 (Laravel framework v13.33.0 sync; opt-out of killing the worker on job timeout, `brick/math` 0.20/1.0 support, Postgres connection `server_options`, enum key fix in tagged cache `many()`/`get()`; PHP 8.5 rewrites in `MemoizedTaggedCache::many()`, `FailedJobProvider::failedJobsIterator()`, `Queue\Worker`, `FormRequest::nearestClassWithAttribute()`, `PhpRedisConnection::causedByLostConnection()`, `PostgresConnector::getDsn()` and `PredisConnection`)
* Bump `packages/framework` to v13.32.0.2 (Laravel framework v13.32.0 sync; Mercure broadcast driver, enums in queue pause/resume, exception passed to Eloquent violation callbacks, `copyToDisk()`/`moveToDisk()`, Redis tagged cache `touch()` TTL sync; PHP 8.5 rewrites in `MercureBroadcaster::auth()`, `Schema\Builder::hasIndex()` and `EnvironmentEncryptCommand`)
* Bump `packages/framework` to v13.31.0.2 (Laravel framework v13.31.0 sync; queue `totalSize()` on every driver, `JobInterrupted` event from the worker signal path, cluster-safe Redis queue `bulk()`, pivot inverse relations, `Connection::getName()` direct read/write suffix; PHP 8.5 rewrites in `AssertableJsonString`, `SupportsPivotInverseRelations` and `RedisQueue::scanQueueKeys()`)
* Bump `packages/framework` to v13.30.1.2 (Laravel framework v13.30.1 sync; queue worker stop reasons in `queue:work` output, `DevCommands` vendor/default opt-outs, SQL Server DSN connection strings, `Storage::path()` disk-root confinement, `Collection::chunkBy()`, `dropVectorIndex()`)
* Sync with Laravel skeleton v13.10.1 (upstream only adds `AGENTS.md`/`CLAUDE.md` agent-guideline files, intentionally not adopted; changelog housekeeping)
* Bump `packages/framework` to v13.29.0.2 (Laravel framework v13.29.0 sync; AWS credential cache for SQS, `Model::refreshForUpdate()`, `NotificationSkipped` event, `AsVector` cast, query-binding masking in `QueryException`, Postgres keepalive options)
* Sync with Laravel skeleton v13.10.0 (`config/logging.php` documents the `monthly` driver; `storage/framework/.gitignore` ignores `lsp-*.php`)
* Bump `packages/framework` to v13.26.1.2 (Laravel framework v13.26.1 sync; Guzzle 8 support, PhpRedis command retries, worker queue pause/resume events, read-through filesystem driver, process idle timeouts)
* Sync with Laravel skeleton v13.9.0 (`composer dev` now runs the new `php artisan dev` command; `bootstrap/app.php` renders JSON exceptions when the request `expectsJson()`; `config/logging.php` daily channel `days` renamed to `max_files`, new `monthly` channel; dependabot with auto-merge workflow)
* Bump `packages/framework` to v13.25.0.1 (Laravel framework v13.25.0 sync; `artisan dev` command via `DevCommandMode`, queue pause/resume events, `Http::withoutGlobalConfiguration()`, SQS enum queue names, image `dimensions()`)
* Sync with Laravel skeleton v13.8.0 (`bootstrap/app.php`: render JSON exceptions for `api/*` requests via `shouldRenderJsonWhen`; `resources/css/app.css`: drop the now-redundant `../**/*.blade.php` and `../**/*.js` `@source` globs)
* Bump `packages/framework` to v13.12.0.2 (Laravel framework v13.12.0 sync; array-based HTTP retry delays, `Worker::$stopOnLostConnection`, scheduled-event `withAttributes()`, Redis host-scheme validation; v13.12.0.2 fixes the symfony/http-foundation 8.1 headers-property deprecation)
* Sync with Laravel skeleton v13.6.0 (`failed_jobs` table: `connection`/`queue` columns `text` to `string`, composite `connection, queue, failed_at` index)
* Bump `packages/framework` to v13.9.0.1 (Laravel framework v13.9.0 sync; adds Cloud queue integration, Concurrency `Driver::run()` timeout parameter, `Worker::$timedOutExitCode`)
* Sync with Laravel skeleton v13.5.0 (Vite font plugin already integrated, CHANGELOG bump)
* Bump `packages/framework` to v13.8.0.1 (Laravel framework v13.8.0 sync; adds Worker Pausing/Resuming events, all* queue inspection methods, SortDirection enum support)
* Sync with Laravel skeleton 13.x HEAD (post-v13.4.0; Vite font plugin, CHANGELOG)
* Bump `packages/framework` to v13.7.0.4 (adds `schedule:terminate` for graceful schedule:work daemon reload)
* Sync with Laravel skeleton v13.4.0 (upstream changes from v13.3.0 through v13.4.0, squashed)
* Sync with Laravel skeleton v13.3.0 (upstream changes from v13.1.2 through v13.3.0, squashed)
* Consolidate fiber packages into single `webpatser/fledge-fiber`
* Bump `packages/framework` to v13.7.0.1

## [v13.1.2.1](https://github.com/webpatser/fledge/compare/v13.1.2...v13.1.2.1) - 2026-04-09

* Fix CI: require PHP 8.5 in all workflows (was using 8.3)
* Fix CI: trigger framework workflows on `fledge-*` branches
* Align PHPUnit constraint with laravel/framework (`^11.5.50 || ^12.5.8 || ^13.0.3`)

## Upstream (Laravel skeleton) releases

### [v13.6.0](https://github.com/laravel/laravel/compare/v13.5.0...v13.6.0) - 2026-05-14

* `failed_jobs` table: `connection` and `queue` columns changed from `text` to `string`, added composite index on `connection, queue, failed_at`
* MySQL SSL config simplified to use `Mysql::ATTR_SSL_CA` directly (already present in Fledge)
* `laravel/framework` constraint bumped to `^13.8` (not applicable to Fledge; skeleton uses `webpatser/fledge-framework`)

### [v13.5.0](https://github.com/laravel/laravel/compare/v13.4.0...v13.5.0) - 2026-05-05

* Use Vite font plugin for application fonts by [@joetannenbaum](https://github.com/joetannenbaum) in https://github.com/laravel/laravel/pull/6806

### [v13.4.0](https://github.com/laravel/laravel/compare/v13.3.0...v13.4.0) - 2026-04-28

* Add @no_additional_args to composer test script config clear by [@jnoordsij](https://github.com/jnoordsij) in https://github.com/laravel/laravel/pull/6799
* [13.x] Adds pao by default by [@nunomaduro](https://github.com/nunomaduro) in https://github.com/laravel/laravel/pull/6802

### [v13.3.0](https://github.com/laravel/laravel/compare/v13.2.0...v13.3.0) - 2026-04-16

* [13.x] enable npm audit by default by [@leo95batista](https://github.com/leo95batista) in https://github.com/laravel/laravel/pull/6788
* Update changelog link to Laravel framework repo by [@Rattone](https://github.com/Rattone) in https://github.com/laravel/laravel/pull/6790
* [13x] Add .codex to .gitignore by [@amdad121](https://github.com/amdad121) in https://github.com/laravel/laravel/pull/6793

### [v13.2.0](https://github.com/laravel/laravel/compare/v13.1.2...v13.2.0) - 2026-04-09

* Remove axios and enable ignore-scripts by [@WendellAdriel](https://github.com/WendellAdriel) in https://github.com/laravel/laravel/pull/6778
* Add /.cursor/ to .gitignore by [@workwithbinu](https://github.com/workwithbinu) in https://github.com/laravel/laravel/pull/6782
* Remove '.fleet' from .gitignore by [@dominiq007](https://github.com/dominiq007) in https://github.com/laravel/laravel/pull/6783
* Support all compose file naming conventions in editorconfig by [@mmachatschek](https://github.com/mmachatschek) in https://github.com/laravel/laravel/pull/6786

## [v13.1.2](https://github.com/laravel/laravel/compare/v13.1.1...v13.1.2) - 2026-03-31

* Prevents installed package from executing malicious code via `postinstall` by [@crynobone](https://github.com/crynobone) in https://github.com/laravel/laravel/pull/6777
* Add missing comma in axios by [@aziyan99](https://github.com/aziyan99) in https://github.com/laravel/laravel/pull/6779

## [v13.1.1](https://github.com/laravel/laravel/compare/v13.1.0...v13.1.1) - 2026-03-31

* Update .gitignore by [@Cegem-360](https://github.com/Cegem-360) in https://github.com/laravel/laravel/pull/6774
* [security] pin axios version by [@NickSdot](https://github.com/NickSdot) in https://github.com/laravel/laravel/pull/6776

## [v13.1.0](https://github.com/laravel/laravel/compare/v12.12.2...v13.1.0) - 2026-03-18

* Change back minimum-stability to stable by [@jnoordsij](https://github.com/jnoordsij) in https://github.com/laravel/laravel/pull/6766
* Vite 8 support

## [v12.12.2](https://github.com/laravel/laravel/compare/v12.12.1...v12.12.2) - 2026-03-14

* [12.x] Add `APP_NAME` fallback in Slack log channel username by [@hamedelasma](https://github.com/hamedelasma) in https://github.com/laravel/laravel/pull/6762

## [v12.12.1](https://github.com/laravel/laravel/compare/v12.12.0...v12.12.1) - 2026-03-10

* [12.x] Makes imports consistent by [@nunomaduro](https://github.com/nunomaduro) in https://github.com/laravel/laravel/pull/6760

## [v12.12.0](https://github.com/laravel/laravel/compare/v12.11.2...v12.12.0) - 2026-03-09

* Update phpunit version to ^11.5.50 to address CVE by [@PerryvanderMeer](https://github.com/PerryvanderMeer) in https://github.com/laravel/laravel/pull/6746
* [12.x] Add `APP_NAME` fallback in mail config by [@apoorvdarshan](https://github.com/apoorvdarshan) in https://github.com/laravel/laravel/pull/6755
* [12.x] Neutralize DB_URL in default phpunit.xml by [@Husseinadq](https://github.com/Husseinadq) in https://github.com/laravel/laravel/pull/6761

## [v12.11.2](https://github.com/laravel/laravel/compare/v12.11.1...v12.11.2) - 2026-01-19

* [12.x] Update composer dev script to ensure no timeout by [@jackbayliss](https://github.com/jackbayliss) in https://github.com/laravel/laravel/pull/6735
* [12.x] Update jobs/cache migrations by [@jackbayliss](https://github.com/jackbayliss) in https://github.com/laravel/laravel/pull/6736
* [12.x] Remove failed jobs indexes by [@jackbayliss](https://github.com/jackbayliss) in https://github.com/laravel/laravel/pull/6739
* [12.x] Add `APP_URL` fallback in filesystems config by [@KentarouTakeda](https://github.com/KentarouTakeda) in https://github.com/laravel/laravel/pull/6742
* chore: Update outdated GitHub Actions version by [@pgoslatara](https://github.com/pgoslatara) in https://github.com/laravel/laravel/pull/6743

## [v12.11.1](https://github.com/laravel/laravel/compare/v12.11.0...v12.11.1) - 2025-12-23

* Use environment variable for `DB_SSLMODE` - Postgres by [@robsontenorio](https://github.com/robsontenorio) in https://github.com/laravel/laravel/pull/6727
* fix: ensure APP_URL does not have trailing slash in filesystem by [@msamgan](https://github.com/msamgan) in https://github.com/laravel/laravel/pull/6728

## [v12.11.0](https://github.com/laravel/laravel/compare/v12.10.1...v12.11.0) - 2025-11-25

* fix: cookies are not available for subdomains by default by [@joostdebruijn](https://github.com/joostdebruijn) in https://github.com/laravel/laravel/pull/6705
* Fix PHP 8.5 PDO Driver Specific Constant Deprecation by [@RyanSchaefer](https://github.com/RyanSchaefer) in https://github.com/laravel/laravel/pull/6710
* Ignore Laravel compiled views for Vite  by [@QistiAmal1212](https://github.com/QistiAmal1212) in https://github.com/laravel/laravel/pull/6714

## [v12.10.1](https://github.com/laravel/laravel/compare/v12.10.0...v12.10.1) - 2025-11-06

* Update schema URL in package.json by [@robinmiau](https://github.com/robinmiau) in https://github.com/laravel/laravel/pull/6701

## [v12.10.0](https://github.com/laravel/laravel/compare/v12.9.1...v12.10.0) - 2025-11-04

* Add background driver by [@barryvdh](https://github.com/barryvdh) in https://github.com/laravel/laravel/pull/6699

## [v12.9.1](https://github.com/laravel/laravel/compare/v12.9.0...v12.9.1) - 2025-10-23

* [12.x] Replace Bootcamp with Laravel Learn by [@AhmedAlaa4611](https://github.com/AhmedAlaa4611) in https://github.com/laravel/laravel/pull/6692
* [12.x] Comment out CLI workers for fresh applications by [@timacdonald](https://github.com/timacdonald) in https://github.com/laravel/laravel/pull/6693

## [v12.9.0](https://github.com/laravel/laravel/compare/v12.8.0...v12.9.0) - 2025-10-21

**Full Changelog**: https://github.com/laravel/laravel/compare/v12.8.0...v12.9.0

## [v12.8.0](https://github.com/laravel/laravel/compare/v12.7.1...v12.8.0) - 2025-10-20

* [12.x] Makes test suite using broadcast's `null` driver by [@nunomaduro](https://github.com/nunomaduro) in https://github.com/laravel/laravel/pull/6691

## [v12.7.1](https://github.com/laravel/laravel/compare/v12.7.0...v12.7.1) - 2025-10-15

* Added `failover` driver to the `queue` config comment.  by [@sajjadhossainshohag](https://github.com/sajjadhossainshohag) in https://github.com/laravel/laravel/pull/6688

## [v12.7.0](https://github.com/laravel/laravel/compare/v12.6.0...v12.7.0) - 2025-10-14

**Full Changelog**: https://github.com/laravel/laravel/compare/v12.6.0...v12.7.0

## [v12.6.0](https://github.com/laravel/laravel/compare/v12.5.0...v12.6.0) - 2025-10-02

* Fix setup script by [@goldmont](https://github.com/goldmont) in https://github.com/laravel/laravel/pull/6682

## [v12.5.0](https://github.com/laravel/laravel/compare/v12.4.0...v12.5.0) - 2025-09-30

* [12.x] Fix type casting for environment variables in config files by [@AhmedAlaa4611](https://github.com/AhmedAlaa4611) in https://github.com/laravel/laravel/pull/6670
* Fix CVEs affecting vite by [@faissaloux](https://github.com/faissaloux) in https://github.com/laravel/laravel/pull/6672
* Update .editorconfig to target compose.yaml by [@fredikaputra](https://github.com/fredikaputra) in https://github.com/laravel/laravel/pull/6679
* Add pre-package-uninstall script to composer.json by [@cosmastech](https://github.com/cosmastech) in https://github.com/laravel/laravel/pull/6681

## [v12.4.0](https://github.com/laravel/laravel/compare/v12.3.1...v12.4.0) - 2025-08-29

* [12.x] Add default Redis retry configuration by [@mateusjatenee](https://github.com/mateusjatenee) in https://github.com/laravel/laravel/pull/6666

## [v12.3.1](https://github.com/laravel/laravel/compare/v12.3.0...v12.3.1) - 2025-08-21

* [12.x] Bump Pint version by [@AhmedAlaa4611](https://github.com/AhmedAlaa4611) in https://github.com/laravel/laravel/pull/6653
* [12.x] Making sure all related processed are closed when terminating the currently command by [@AhmedAlaa4611](https://github.com/AhmedAlaa4611) in https://github.com/laravel/laravel/pull/6654
* [12.x] Use application name from configuration by [@AhmedAlaa4611](https://github.com/AhmedAlaa4611) in https://github.com/laravel/laravel/pull/6655
* Bring back postAutoloadDump script by [@jasonvarga](https://github.com/jasonvarga) in https://github.com/laravel/laravel/pull/6662

## [v12.3.0](https://github.com/laravel/laravel/compare/v12.2.0...v12.3.0) - 2025-08-03

* Fix Critical Security Vulnerability in form-data Dependency by [@izzygld](https://github.com/izzygld) in https://github.com/laravel/laravel/pull/6645
* Revert "fix" by [@RobertBoes](https://github.com/RobertBoes) in https://github.com/laravel/laravel/pull/6646
* Change composer post-autoload-dump script to Artisan command by [@lmjhs](https://github.com/lmjhs) in https://github.com/laravel/laravel/pull/6647

## [v12.2.0](https://github.com/laravel/laravel/compare/v12.1.0...v12.2.0) - 2025-07-11

* Add Vite 7 support by [@timacdonald](https://github.com/timacdonald) in https://github.com/laravel/laravel/pull/6639

## [v12.1.0](https://github.com/laravel/laravel/compare/v12.0.11...v12.1.0) - 2025-07-03

* [12.x] Disable nightwatch in testing by [@laserhybiz](https://github.com/laserhybiz) in https://github.com/laravel/laravel/pull/6632
* [12.x] Reorder environment variables in phpunit.xml for logical grouping by [@AhmedAlaa4611](https://github.com/AhmedAlaa4611) in https://github.com/laravel/laravel/pull/6634
* Change to hyphenate prefixes and cookie names by [@u01jmg3](https://github.com/u01jmg3) in https://github.com/laravel/laravel/pull/6636
* [12.x] Fix type casting for environment variables in config files by [@AhmedAlaa4611](https://github.com/AhmedAlaa4611) in https://github.com/laravel/laravel/pull/6637

## [v12.0.11](https://github.com/laravel/laravel/compare/v12.0.10...v12.0.11) - 2025-06-10

**Full Changelog**: https://github.com/laravel/laravel/compare/v12.0.10...v12.0.11

## [v12.0.10](https://github.com/laravel/laravel/compare/v12.0.9...v12.0.10) - 2025-06-09

* fix alphabetical order by [@Khuthaily](https://github.com/Khuthaily) in https://github.com/laravel/laravel/pull/6627
* [12.x] Reduce redundancy and keeps the .gitignore file cleaner by [@AhmedAlaa4611](https://github.com/AhmedAlaa4611) in https://github.com/laravel/laravel/pull/6629
* [12.x] Fix: Add void return type to satisfy Rector analysis by [@Aluisio-Pires](https://github.com/Aluisio-Pires) in https://github.com/laravel/laravel/pull/6628

## [v12.0.9](https://github.com/laravel/laravel/compare/v12.0.8...v12.0.9) - 2025-05-26

* [12.x] Remove apc by [@AhmedAlaa4611](https://github.com/AhmedAlaa4611) in https://github.com/laravel/laravel/pull/6611
* [12.x] Add JSON Schema to package.json by [@martinbean](https://github.com/martinbean) in https://github.com/laravel/laravel/pull/6613
* Minor language update by [@woganmay](https://github.com/woganmay) in https://github.com/laravel/laravel/pull/6615
* Enhance .gitignore to exclude common OS and log files by [@mohammadRezaei1380](https://github.com/mohammadRezaei1380) in https://github.com/laravel/laravel/pull/6619

## [v12.0.8](https://github.com/laravel/laravel/compare/v12.0.7...v12.0.8) - 2025-05-12

* [12.x] Clean up URL formatting in README by [@AhmedAlaa4611](https://github.com/AhmedAlaa4611) in https://github.com/laravel/laravel/pull/6601

## [v12.0.7](https://github.com/laravel/laravel/compare/v12.0.6...v12.0.7) - 2025-04-15

* Add `composer run test` command by [@crynobone](https://github.com/crynobone) in https://github.com/laravel/laravel/pull/6598
* Partner Directory Changes in ReadME by [@joshcirre](https://github.com/joshcirre) in https://github.com/laravel/laravel/pull/6599

## [v12.0.6](https://github.com/laravel/laravel/compare/v12.0.5...v12.0.6) - 2025-04-08

**Full Changelog**: https://github.com/laravel/laravel/compare/v12.0.5...v12.0.6

## [v12.0.5](https://github.com/laravel/laravel/compare/v12.0.4...v12.0.5) - 2025-04-02

* [12.x] Update `config/mail.php` to match the latest core configuration by [@AhmedAlaa4611](https://github.com/AhmedAlaa4611) in https://github.com/laravel/laravel/pull/6594

## [v12.0.4](https://github.com/laravel/laravel/compare/v12.0.3...v12.0.4) - 2025-03-31

* Bump vite from 6.0.11 to 6.2.3 - Vulnerability patch by [@abdel-aouby](https://github.com/abdel-aouby) in https://github.com/laravel/laravel/pull/6586
* Bump vite from 6.2.3 to 6.2.4 by [@thinkverse](https://github.com/thinkverse) in https://github.com/laravel/laravel/pull/6590

## [v12.0.3](https://github.com/laravel/laravel/compare/v12.0.2...v12.0.3) - 2025-03-17

* Remove reverted change from CHANGELOG.md by [@AJenbo](https://github.com/AJenbo) in https://github.com/laravel/laravel/pull/6565
* Improves clarity in app.css file by [@AhmedAlaa4611](https://github.com/AhmedAlaa4611) in https://github.com/laravel/laravel/pull/6569
* [12.x] Refactor: Structural improvement for clarity by [@AhmedAlaa4611](https://github.com/AhmedAlaa4611) in https://github.com/laravel/laravel/pull/6574
* Bump axios from 1.7.9 to 1.8.2 - Vulnerability patch by [@abdel-aouby](https://github.com/abdel-aouby) in https://github.com/laravel/laravel/pull/6572
* [12.x] Remove Unnecessarily [@source](https://github.com/source) by [@AhmedAlaa4611](https://github.com/AhmedAlaa4611) in https://github.com/laravel/laravel/pull/6584

## [v12.0.2](https://github.com/laravel/laravel/compare/v12.0.1...v12.0.2) - 2025-03-04

* Make the github test action run out of the box independent of the choice of testing framework by [@ndeblauw](https://github.com/ndeblauw) in https://github.com/laravel/laravel/pull/6555

## [v12.0.1](https://github.com/laravel/laravel/compare/v12.0.0...v12.0.1) - 2025-02-24

* [12.x] prefer stable stability by [@pataar](https://github.com/pataar) in https://github.com/laravel/laravel/pull/6548

## [v12.0.0 (2025-??-??)](https://github.com/laravel/laravel/compare/v11.0.2...v12.0.0)

Laravel 12 includes a variety of changes to the application skeleton. Please consult the diff to see what's new.
