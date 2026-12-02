# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/).

## [3.0.5] - 2026-12-02

### Fixed

- Deutsche Übersetzungen vollständig: fehlende Texte ergänzt, Deutsch (Schweiz) und Deutsch (Österreich) vollständig.

## [3.0.4] - 2026-11-25

### Behoben
- Verwaltung › Sicherheit: Das Feld der erlaubten Sonderzeichen heißt für Bildschirmleser wie sein sichtbarer Text „Auf diese Sonderzeichen beschränken:“.

## [3.0.3] - 2026-11-13

### Behoben
- Verwaltung › Sicherheit: Die Zahlenfelder der Passwortregeln tragen den Namen ihrer Regel und werden von Bildschirmlesern angesagt.

## [3.0.2] - 2026-11-13

### Behoben
- Kennwortwechsel-Seite: Die Liste der Anforderungen blieb leer, wenn eine Regel ohne eigenen Wert eingeschaltet war; es gelten jetzt die Standardwerte.

## [3.0.1] - 2026-11-06

### Behoben
- Sicherheit verbessert.

## [3.0.0] - 2026-11-04

Eigene Versionslinie des Redesign-Zweigs; Inhalt wie 2.3.5.

### Geändert
- Setzt owncloud.online 11.1 voraus.

## [2.3.5] - 2026-10-29

### Fixed

- Sicherheit verbessert.
- Verwaltung: Kartentitel wie die übrigen Karten, Karte über die volle
  Breite, Kästchen und Zahlenfelder bleiben in jeder Breite in einer Spalte,
  Speichern ist der Hauptknopf der Karte.
- Seite „Passwort abgelaufen“: gleiche Abstände zwischen den Feldern,
  Fehlermeldungen rot, Speichern so breit wie die Felder.

## [2.3.4] - 2026-10-07

Redesign-Linie (Zweig `redesign`): enthält main bis 2.3.3.

### Fixed

- Sprache: Die Warnung „The passwords do not match.“ auf der Seite „Passwort abgelaufen“ und die Sprachausgabe „Allowed special characters“ in der Verwaltung fehlten in allen deutschen Katalogen.
- Sprache: „Passwort Anforderungen:“ heißt „Passwortanforderungen:“; „Dein/Deine“ in den Ablaufhinweisen klein.
- de_CH: die Passwortanforderungen („Mindestens %n Zeichen“, Klein-/Großbuchstaben, Ziffern, Sonderzeichen) fehlten und erschienen englisch; jetzt aus de, Schweizer Schreibung ohne ß.

## [2.3.3] - 2026-09-26

### Added

- Umzug alter Datenbanken: Wird die App auf einer Datenbank erstmals
  installiert, in der noch die Vorgänger-App `security` (ownCloud bis 10.0.8)
  Kennwortregeln hinterlassen hat, übernimmt der Reparaturschritt
  `ImportLegacySecuritySettings` sie in die `spv_*`-Schlüssel: Mindestlänge
  (ohne gespeicherten Wert wie bei `security` 8), Groß- und Kleinbuchstaben,
  Ziffern, Sonderzeichen. Nur wenn die App noch keinen `spv_*`-Schlüssel hat;
  nichts wird überschrieben, der Altbestand bleibt liegen, ein zweiter Lauf tut
  nichts. Die Übernahme steht im Serverprotokoll, samt Hinweis, dass die Regeln
  hier auch für Kennwörter öffentlicher Links gelten. War die App in der alten
  Datenbank schon installiert (Update-Weg), läuft der Schritt nicht.
- README und Klassenkommentar nennen die übrigen Unterschiede zu `security`
  (Mindestlänge in Zeichen statt Bytes, Groß- und Kleinbuchstaben nach
  Unicode), den Update-Weg aus der Enterprise-Fassung 1.x (gleiche
  `spv_*`-Schlüssel) und `occ app:enable password_policy` nach dem Upgrade,
  weil die App nicht standardmäßig eingeschaltet ist.

## [2.3.2] - 2026-09-24

### Fixed

- Kontrast der Fehlermarkierung: Stimmen neues Kennwort und Bestätigung nicht
  überein, färbt die Seite beide Felder jetzt in `#c00000` statt `red`.
  Reines Rot erreicht auf Weiß nur etwa 4:1 und verfehlt WCAG 2.1 AA (4,5:1).
  Der Fix stand schon vor 2.3.1 im Repository (efc349a), das SaaS-Bündel trug
  unter derselben Nummer 2.3.1 aber noch den alten Stand. Die eigene Nummer
  macht den Unterschied auf einer Instanz sichtbar. Sonst keine Änderung
  gegenüber dem gebündelten 2.3.1 (abgesehen von Kopfkommentaren).

## [2.3.1] - 2026-08-13

### Changed

- Produktname, Beschreibung und uebersetzte Zeichenketten nennen owncloud.online;
  Verweise auf Fehlerbereich, Repository und Dokumentation zeigen auf das eigene
  Repository. Screenshots aus fremden Repositories entfernt.

## [Unreleased] - 



## [2.2.0] - 2023-07-27

### Changed

- [#394](https://github.com/owncloud/password_policy/pull/394) - Always return an int from Symfony Command execute method
- [#372](https://github.com/owncloud/password_policy/pull/372) - get rid of firstLogin warning
- Minimum core version 10.11, minimum php version 7.4


## [2.1.4] - 2022-01-14

### Fixed

- Fix: Api requests even work if user needs to reset the password - [#355](https://github.com/owncloud/password_policy/issues/355)


## [2.1.3] - 2021-07-05

### Changed

- Show only hints if numeric value is gt 0 - [#345](https://github.com/owncloud/password_policy/issues/345)
- Adapt ui to new login design - [#343](https://github.com/owncloud/password_policy/issues/343)
- Add password requirement hints and Capabilities API - [#335](https://github.com/owncloud/password_policy/issues/335)
- Use relative url instead of absoulute url - [#330](https://github.com/owncloud/password_policy/issues/330)

## [2.1.2] - 2020-03-20

### Fixed

- Validate expiration date for public links only - [#293](https://github.com/owncloud/password_policy/issues/293)

### Changed

- Adjust Symfony eventDispatcher->dispatch calls - [#279](https://github.com/owncloud/password_policy/issues/279)

## [2.1.1] - 2020-02-04

### Fixed

- Check if first time password change is necessary in postLogin - [#275](https://github.com/owncloud/password_policy/issues/275)

## [2.1.0] - 2019-12-06

### Changed

- Drop PHP 7.0 Support  - [#267](https://github.com/owncloud/password_policy/issues/267)
- Use CHAR_SYMBOLS to generate password when no special chars are specified - [#233](https://github.com/owncloud/password_policy/issues/233)
- Drop PHP 5.6 Support - [#211](https://github.com/owncloud/password_policy/issues/211)
- Implement phpstan and phan - [#169](https://github.com/owncloud/password_policy/issues/169)

### Fixed

- Special characters provided shouldn't be empty - [#234](https://github.com/owncloud/password_policy/issues/234)
- Increase width of numeric fields to display 3 digits - [#231](https://github.com/owncloud/password_policy/issues/231)
- Adjust link expiry UI text adding 'maximum' - [#226](https://github.com/owncloud/password_policy/issues/226)

## [2.0.2] - 2018-12-03

### Changed

- Set max version to 10 because core platform is switching to Semver

### Fixed

- Don't enforce first login password for non-local user backends like LDAP - [#173](https://github.com/owncloud/password_policy/issues/173)
- Don't enforce first login password when password already set through other means like the guests app - [#171](https://github.com/owncloud/password_policy/issues/171)

## [2.0.1] - 2018-09-28

### Added

- Add options 'all' and 'group' to occ expire-password command - [#77](https://github.com/owncloud/password_policy/issues/77) [#122](https://github.com/owncloud/password_policy/issues/122) [#144](https://github.com/owncloud/password_policy/issues/144)
- Support for PHP 7.2 - [#118](https://github.com/owncloud/password_policy/issues/118)

### Changed

- More user-friendly message in first time login page - [#81](https://github.com/owncloud/password_policy/issues/81)

### Fixed

- Disable occ user:expire-password if no expiration rule was configured - [#115](https://github.com/owncloud/password_policy/issues/115)
- Password expiration now work with Oracle databases - [#114](https://github.com/owncloud/password_policy/issues/114)
- Password history of user is now cleared when user is deleted - [#83](https://github.com/owncloud/password_policy/issues/83)
- Improve config messages and field grouping in settings - [#80](https://github.com/owncloud/password_policy/issues/80)
- Characters "<" and ">" can now be added in special chars rule - [#82](https://github.com/owncloud/password_policy/issues/82)
- Correct doc link and add notification features to description - [#75](https://github.com/owncloud/password_policy/issues/75)
- Fix off by one error where history would apply to one more history entry than configured - [#64](https://github.com/owncloud/password_policy/issues/64)
- Return a constant if the user cannot change their password - [#62](https://github.com/owncloud/password_policy/issues/62)
- Return a constant not a magic number if the user is null - [#60](https://github.com/owncloud/password_policy/issues/60)

## 2.0.0 - 2018-07-17

### Added

- Password history rule - [#10](https://github.com/owncloud/password_policy/pull/10) [#34](https://github.com/owncloud/password_policy/issues/34)
- Password expiration - [#15](https://github.com/owncloud/password_policy/pull/15) [#27](https://github.com/owncloud/password_policy/issues/27) [#31](https://github.com/owncloud/password_policy/issues/31) [#51](https://github.com/owncloud/password_policy/issues/51) [#56](https://github.com/owncloud/password_policy/issues/56)

### Changed

- Relicensed as GPLv2 starting with 2.0.0

### Fixed

- Allow empty passwords for public links even when rules are set - [#36](https://github.com/owncloud/password_policy/issues/36)
- Remove wrong placeholder on special character input field - [#6](https://github.com/owncloud/password_policy/issues/6)
- Spelling errors - [#5](https://github.com/owncloud/password_policy/issues/5)

## 1.1.0

### Added

- Add compliant password generation event handler for other apps that need it - #109

## 1.0.3

### Changed

- Change description, add docs - #105
- Translate save button - #102
- Change headline and subheadlines - #92

[Unreleased]: https://github.com/owncloud/password_policy/compare/v2.2.0...master
[2.2.0]: https://github.com/owncloud/password_policy/compare/v2.1.4...v2.2.0
[2.1.4]: https://github.com/owncloud/password_policy/compare/v2.1.3...v2.1.4
[2.1.3]: https://github.com/owncloud/password_policy/compare/v2.1.2...v2.1.3
[2.1.2]: https://github.com/owncloud/password_policy/compare/v2.1.1...v2.1.2
[2.1.1]: https://github.com/owncloud/password_policy/compare/v2.1.0...v2.1.1
[2.1.0]: https://github.com/owncloud/password_policy/compare/v2.0.2...v2.1.0
[2.0.2]: https://github.com/owncloud/password_policy/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/owncloud/password_policy/compare/v2.0.0...v2.0.1
