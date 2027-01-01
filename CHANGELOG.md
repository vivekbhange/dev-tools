# Changelog

## Unreleased

- Fixed: CSV to JSON kept only the last of several columns with the same name. They now become `phone`, `phone_2` and so on (#1).
- Fixed: the JSON formatter rounded long numbers, changed values such as `1.10`, dropped repeated keys and moved keys such as `"2"` to the front. It now changes only the whitespace, and the order when "Sort keys" is ticked (#2).
- Fixed: cron steps that do not divide evenly, such as `*/45`, are described by the times they really run at, and `*/1` reads "Every minute" (#3). Thanks to @CraftCamp1.
- Fixed: JSON to CSV rounded long numbers and turned `1.10` into `1.1`. Numbers are now written exactly as they are in the JSON.
- Fixed: CSV to JSON dropped cells beyond the last column of the header. They now become `column3` and so on.
- Fixed: the timestamp converter read microseconds as milliseconds, which gave the year 56971, and refused nanoseconds. Both are now detected, and can be chosen.
- Fixed: the timestamp converter turned days that do not exist, such as `2026-02-30`, into a day of the next month. It now says what is wrong.

## 0.1.0 (2026-12-01)

First release at https://devtools.vivekbhange.tech.

- 14 tools: JSON formatter and validator, JSON to CSV, CSV to JSON, JWT decoder and verifier, Base64, URL encoding, hash generator, regex tester, diff checker, case converter, lorem ipsum, cron expression explainer, Unix timestamp converter and UUID generator (v4 and v7).
- Everything runs in the browser; a Content-Security-Policy and Connection-Allowlist keep the page on its own origin.
- JSON errors show the exact line and column with a plain-English reason.
- JWT signatures verified with Web Crypto (HS, RS, PS and ES algorithms).
- Regexes run in a Web Worker with a 2-second timeout.
