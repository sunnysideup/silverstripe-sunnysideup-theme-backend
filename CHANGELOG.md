# Changelog

## [Unreleased] — from d4fd012 to 6c6bf0b (2026-11-29)

### Added
- Pages have two new settings for the random header image: horizontal and vertical focal position (0–1 as a percentage), editable in the Theme tab of the CMS.
- More "shadow over logo" options: full blue, full yellow, full purple and full green overlays.
- Each page now stores its depth in the page tree (`SplashBackgroundColourLevel`), calculated on save and filled in lazily for existing pages.
- Page controllers expose a `SplashBackgroundColour` (default `#f7cd55`) for templates to use.

### Changed
- Upgraded to Silverstripe 5: extensions now extend `SilverStripe\Core\Extension` and use `getOwner()` instead of the `owner` property.
- Random images now accept `jpg`, `jpeg`, `png`, `webp` and `avif` (case-insensitive); previously only lowercase `.jpg` was allowed.
- Sunnysideup module dependencies moved from `dev-master` to `5.x-dev`.
- Code tidy-up (formatting, simplified conditions, removed unused imports) with no intended behaviour change.

### Dependencies
- All `sunnysideup/*` packages (googleanalyticsbasics, metatags, webpack_requirements_backend, simple-template-caching, sunnysideup-theme, phone_field, email_address_database_field, silverstripe-verbosefields, plus dev: templateoverview, prettyphoto, typography, sswebpack_engine_only, config_manager): `dev-master` -> `5.x-dev`.
- No composer delta file was supplied, so resolved versions are not listed.

### ⚠️ Review carefully
- Database schema change: new `RandomImageX`, `RandomImageY` and `SplashBackgroundColourLevel` columns on pages, and the `ShadowOverLogo` enum gains values. Run `dev/build` on deploy.
- `getCalculatedLevel()` runs raw SQL updates against `Page` and `Page_Live` when the level is unset. This writes during page rendering, and it assumes those tables exist.
- `PageExtension` and `SiteConfigExtras` no longer extend `SiteTreeExtension` / `DataExtension`. Check that their database fields, CMS fields and `requireDefaultRecords` still run in SS5. Also check that `onBeforeWrite` fires on the extension.
- Public API change: the extensions' base classes changed, which may affect code that extends or calls them.
- Dependencies now track the moving `5.x-dev` branches, so installs are not pinned.
- The spam check still ends the request with `die()` when the `Website` honeypot field is filled in. This is unchanged.


To save time and speed up development, we do not maintain a change log.

Please see commit log on github for changes or contact Sunny Side Up for more information.
