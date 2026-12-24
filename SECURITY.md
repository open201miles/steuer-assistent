# Security Policy — steuer-assistent

> **Response times:** This is a small open-source project. All response times named in this repository are goals, not commitments.
>
> **Antwortzeiten:** Dies ist ein kleines Open-Source-Projekt. Alle in diesem Repository genannten Antwortzeiten sind Ziele, keine Zusagen.

`steuer-assistent` is an offline-first, local-only Python module for personal employee income-related expenses (*Werbungskosten*). It executes exclusively on local user hardware with zero network connections, zero cloud uploads, and zero third-party telemetry.

## Supported Versions

| Version | Supported | Notes |
|:---|:---:|:---|
| `0.2.x` | :white_check_mark: | Current active release branch |
| `< 0.2.0` | :x: | Legacy / unmaintained |

## Security & Privacy Invariants

1. **Zero Egress (INV-LOCAL-01):** No network sockets, HTTP requests, or external telemetry are instantiated under any circumstances.
2. **Cent-Exact Math (INV-LOCAL-02):** Monetary values and export logs are computed and stored strictly as 64-bit integer cents (`betrag_cent`, `summe_cent`), rejecting overflowing or excessive-exponent inputs before integer materialization.
3. **Path Confinement & BACH Isolation (INV-LOCAL-03):** Database storage, receipt links, and export outputs must reside strictly underneath the user home directory (`%USERPROFILE%` or `$HOME`), rejecting home-root paths, symlinks, directories, and any `bach.db` / `.bach` runtime paths.
4. **Non-Overwriting Atomic Export (INV-LOCAL-06):** Export archives are built with restrictive permissions (`0600`), refuse to overwrite existing target files or symlinks, and publish atomically via hardlink.
5. **Formula & Control-Character Defense (INV-LOCAL-07 & INV-LOCAL-05):** Exported CSV files neutralize spreadsheet formula triggers (`=`, `+`, `-`, `@`, `|`, including leading BOM/zero-width format prefixes), while input and console handlers reject NUL/ANSI/OSC control sequences and redact notes and absolute paths by default (`--mit-notiz`, `--mit-pfad`).

## Reporting a Vulnerability (English)

We take the security and privacy of user financial records seriously. If you identify a security vulnerability or privacy violation, please report it through private disclosure channels rather than public issues.

### Reporting Channel
- **GitHub Private Vulnerability Reporting:** [New repository security advisory](https://github.com/open201miles/steuer-assistent/security/advisories/new) *(Note: Private Vulnerability Reporting is currently `enabled: false` on this repository, so the link may show no reporting form.)*
- **Fallback while that form is not enabled:** open a [detail-free security contact request](https://github.com/open201miles/steuer-assistent/issues/new?title=Security%20contact%20request) that contains only the words "Security contact request" - no vulnerability details, logs, paths or data. A maintainer will then arrange a private channel.
- There is currently no monitored security mailbox; please do not report by e-mail.

### Response Targets (best effort — INV-LOCAL-10)
These are best-effort targets, not a contractual guarantee:
- **Initial Response:** We aim to acknowledge receipt of your report within **48 hours**.
- **Triage & Severity Assessment:** We aim to assess and update you within **5 business days**.
- **Remediation Target:** We aim to fix confirmed security vulnerabilities within **30 calendar days**, followed by coordinated disclosure crediting the reporter (if desired).

In the private channel, please include reproduction steps, affected environment/version, and an assessment of the security impact. Please do not open public GitHub issues for security vulnerabilities.

---

## Sicherheitsrichtlinie (Deutsch)

`steuer-assistent` ist ein rein lokales Offline-First-Python-Modul für selbst erfasste Arbeitnehmer-Werbungskosten. Die Ausführung erfolgt ausschließlich auf der lokalen Hardware des Nutzers — ohne Netzwerkverbindungen, ohne Cloud-Uploads und ohne Drittanbieter-Telemetrie.

### Unterstützte Versionen

| Version | Unterstützt | Hinweis |
|:---|:---:|:---|
| `0.2.x` | :white_check_mark: | Aktiver Release-Zweig |
| `< 0.2.0` | :x: | Veraltet / nicht mehr gepflegt |

### Sicherheitslücken melden

Bitte melden Sie Sicherheitslücken oder Datenschutzverstöße **nicht** über öffentliche GitHub-Issues, sondern vertraulich über unsere privaten Meldewege:

1. **GitHub Private Vulnerability Reporting:** [New repository security advisory](https://github.com/open201miles/steuer-assistent/security/advisories/new) *(Hinweis: Private Vulnerability Reporting ist auf diesem Repository derzeit deaktiviert [`enabled: false`]; der Link zeigt dann kein Meldeformular.)*
2. **Ausweichweg, solange das Formular nicht aktiviert ist:** eine [detailfreie Sicherheitskontakt-Anfrage](https://github.com/open201miles/steuer-assistent/issues/new?title=Security%20contact%20request) eröffnen, die nur die Worte „Security contact request“ enthält - keine Schwachstellendetails, Logs, Pfade oder Daten. Ein Maintainer vereinbart dann einen vertraulichen Kanal.
3. Derzeit gibt es kein überwachtes Postfach für Sicherheitsmeldungen; bitte nicht per E-Mail melden.

### Reaktions- und Behebungsziele (nach bestem Bemühen — INV-LOCAL-10)
Dies sind Best-Effort-Ziele, keine vertragliche Zusage:
- **Eingangsbestätigung:** Angestrebt innerhalb von **48 Stunden** (`48h`).
- **Triage & Schweregradeinschätzung:** Angestrebt innerhalb von **5 Werktagen**.
- **Behebungsziel (Remediation):** Angestrebt innerhalb von **30 Kalendertagen** für bestätigte Sicherheitslücken inklusive koordinierter Offenlegung.
