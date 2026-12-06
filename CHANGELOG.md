# Changelog

The versions of this package have three parts, `design.breaking.compatible`: the first changes with a redesign, the second with a change that breaks existing users, the third with every other change. Newest first. Each entry is written from the issues closed since the previous release.

## 1.1.0 (2026-12-06)

* Breaking change: Requires Primitives 1.2.0, Factory 1.1.0 and Records 1.1.0, in which code sets are numbered from one as the ISO 20022 specification does (#14).
* Added: First stable release: read ISO 20022 XML into an object and validate it in one call, depending on the stable Primitives 1.1.1 (#11).
* Changed: Run the netstandard2.0 build on .NET Framework 4.8 in CI (test gap) (#2).

## 1.0.0 (2026-10-25)

* Added: First stable release: read ISO 20022 XML into an object and validate it in one call, depending on the stable Primitives 1.1.1 (#11).
* Changed: Run the netstandard2.0 build on .NET Framework 4.8 in CI (test gap) (#2).

## 1.0.0-alpha (2026-10-23)

* Added: The first version of the package.
