# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [3.7.0] - 2026-12-09

* [#400](https://github.com/OS2Forms/os2forms/issues/400)
  Fixed unnecessary address API requests and warning logs by skipping lookups for non-address search results.

## [3.6.0] - 2026-11-05

* [#331](https://github.com/OS2Forms/os2forms/issues/331)
  Deprecated datafordeler endpoints used for matrikel lookup change
 
## [3.5.0] - 2026-10-20

* [PR-31](https://github.com/OS2web/os2web_datalookup/pull/31)
  Fetch first, middle and last name in CPR Lookup.

## [3.4.2] - 2026-09-25

- Handling empty matrikula params

## [3.4.1] - 2026-08-14
  Drupal 11 compatibility fixes

## [3.4.0] - 2026-07-29
  Drupal 11 compatibility

## [3.3.1] - 2026-06-17
  Fixing Datafordeler "Remove place name" functionality

## [3.3.0] - 2026-06-08

* [PR-33](https://github.com/OS2web/os2web_datalookup/pull/33) 
  Adding Datafordeler P-number lookup

## [3.2.0] - 2026-05-29

* [PR-32](https://github.com/OS2web/os2web_datalookup/pull/32)
  Adding Datafordeler address lookup

## [3.1.0] - 2026-04-27

* [PR-29](https://github.com/OS2web/os2web_datalookup/pull/29)
  Datafordeler CVR service endpoint update - GraphQL.

## [3.0.3] - 2025-11-19

* [PR-28](https://github.com/OS2web/os2web_datalookup/pull/28)
  Fixing DatafordelerBase missing configuration keys.

## [3.0.2] - 2025-10-28

* [PR-27](https://github.com/OS2web/os2web_datalookup/pull/27)
  Fixing incorrect Datafordeler local certificate usage.

## [3.0.1] - 2025-10-28

* [PR-26](https://github.com/OS2web/os2web_datalookup/pull/26)
  Revert "Made DataLookupBase::getCertificate abstract"
  Making getCertificate non-abstract.

## [3.0.0] - 2025-06-18

* [PR-13](https://github.com/OS2web/os2web_datalookup/pull/13)
  Added support for [os2web_key](https://github.com/OS2web/os2web_key)

## [2.0.4] 2025-01-29

* Ensure postal code is only added to city if `CVRAdresse_postdistrikt` is not set.
* Added missing use statement to fix issue on datafordeler settings pages
  `pnumber_lookup`, `cvr_lookup` and `cpr_lookup`.

## [2.0.3] 2025-01-24

* Fixing warning if foedselsdato not set.

## [2.0.2] 2024-12-06

* Avoided accessing properties being they are initialized.

## [2.0.1] 2024-11-22

* Updated audit logging messages in Serviceplatformen services.

## [2.0.0] 2024-11-21

* Audit logging.

[Unreleased]: https://github.com/os2web/os2web_datalookup/compare/3.5.0...HEAD
[3.5.0]: https://github.com/os2web/os2web_datalookup/compare/3.4.2...3.5.0
[3.4.2]: https://github.com/os2web/os2web_datalookup/compare/3.4.1...3.4.2
[3.4.1]: https://github.com/os2web/os2web_datalookup/compare/3.4.0...3.4.1
[3.4.0]: https://github.com/os2web/os2web_datalookup/compare/3.3.1...3.4.0
[3.3.1]: https://github.com/os2web/os2web_datalookup/compare/3.3.0...3.3.1
[3.3.0]: https://github.com/os2web/os2web_datalookup/compare/3.2.0...3.3.0
[3.2.0]: https://github.com/os2web/os2web_datalookup/compare/3.1.0...3.2.0
[3.1.0]: https://github.com/os2web/os2web_datalookup/compare/3.0.3...3.1.0
[3.0.3]: https://github.com/os2web/os2web_datalookup/compare/3.0.2...3.0.3
[3.0.2]: https://github.com/os2web/os2web_datalookup/compare/3.0.1...3.0.2
[3.0.1]: https://github.com/os2web/os2web_datalookup/compare/3.0.0...3.0.1
[3.0.0]: https://github.com/os2web/os2web_datalookup/compare/2.0.4...3.0.0
[2.0.4]: https://github.com/os2web/os2web_datalookup/compare/2.0.3...2.0.4
[2.0.3]: https://github.com/os2web/os2web_datalookup/compare/2.0.2...2.0.3
[2.0.2]: https://github.com/os2web/os2web_datalookup/compare/2.0.1...2.0.2
[2.0.1]: https://github.com/os2web/os2web_datalookup/compare/2.0.0...2.0.1
[2.0.0]: https://github.com/os2web/os2web_datalookup/compare/1.11.5...2.0.0
