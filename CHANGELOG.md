# Changelog

Änderungen an michael-ferreira.com, neueste oben. Format nach
[Keep a Changelog](https://keepachangelog.com/de/1.1.0/).

## Unreleased

### Fixed

- **Sicherheitsupdate (Wartung Dezember 2026):** Symfony 8.0.7 → 8.1 (Komponenten 8.1.12
  bzw. 8.1.13), Twig 3.24.0 → 3.31.1. `composer audit` vorher 74 Advisories in 20 Paketen
  (darunter 1 kritische, 14 hohe laut Dependabot), nachher keine. Symfony 8.0 bekommt seit
  Juli 2026 keine Korrekturen mehr; das neueste 8.0-Patch (8.0.15) hätte 28 Advisories in
  13 Paketen offen gelassen, deshalb der Sprung auf die nächste Minor-Version.
  `symfony/ux-turbo` und `symfony/stimulus-bundle` bleiben bewusst auf 2.33.0 (kein Befund,
  passt zum npm-Paket `@symfony/ux-turbo` 2.33.0). Kein Test musste angepasst werden.
- **PHP 8.4.27 → 8.4.28** im Produktions-Image (`ARG PHP_VERSION`): schließt u. a. die RCEs
  über Sessions (CVE-2026-126714, CVE-2026-115560) und den Zeitzonen-Cache
  (CVE-2026-129496).
