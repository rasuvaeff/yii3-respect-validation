# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

- **Internal:** CI runs PHP 8.6 as a regular matrix entry (#17): the job drops
  `--ignore-platform-req` and runs the full 8.6 script (validate, normalize,
  psalm, test), unlocked by `yiisoft/validator` 2.6.3. The BC job carries the
  template script: advisory ignore-list propagation (ER-050) and tolerance for
  an intentional compatibility boundary. No user-facing change — the `>=8.5`
  contract already covers 8.6.

## 1.0.2 — 2026-11-23

- Require `yiisoft/validator` ^2.6.2 for the fix to [GHSA-c4w6-v59v-38v5](https://github.com/yiisoft/validator/security/advisories/GHSA-c4w6-v59v-38v5).

- Mutation testing now counts uncovered code (`--with-uncovered`, template mutator settings): overall MSI 97% against `minMsi` 85. Added tests for message-formatter stringification (`Stringable`, arrays, objects), `RespectRule` option normalization (enums, objects, non-string keys, non-array parameters) and handler parameter normalization, `input`/`subject` parameters, nested value paths and unknown-template fallback. No src changes.

## 1.0.1 — 2026-07-03

- Fix CI `Prefer lowest` job: pin dev-dependency floors (`amphp/*`,
  `daverandom/libdns`, `spatie/array-to-xml`, `netresearch/jsonmapper`,
  `danog/advanced-json-rpc`, `revolt/event-loop`) whose older releases carry
  implicitly-nullable parameters that crash Psalm's preload on PHP 8.5.
  No runtime dependency changes.

## 1.0.0 — 2026-07-03

- Initial release: `RespectRule` attribute, `RespectRuleHandler`,
  `RespectMessageFormatter` — Respect/Validation v3 rules as native
  `yiisoft/validator` rules.
- Bundled Russian translation catalog (`messages/ru/`, all Respect template
  strings) with a build-time canary pinning catalog keys to the installed
  `respect/validation` templates.
- `config/di.php` wires the translation category through the bundled catalogs
  when `yiisoft/translator-message-php` is installed, falling back to
  untranslated English otherwise.
