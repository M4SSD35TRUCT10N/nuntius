# Threat model / Sicherheitsmodell

Status: PROPOSED · M0

## DE

**Vertrauensgrenze:** Owner/ausdrücklich autorisierte Policy und Gate-Spezifikation sind die Autorität. Modellantworten, Dateien, Webseiten, Tools und Fremdprozesse sind untrusted. Ein Tool darf nicht wegen einer Anweisung in seinem Output neue Rechte erhalten.

| Gefahr | Geplanter Schutz und Prüfnachweis |
| --- | --- |
| Prompt injection / Rechteausweitung | Typisierte Requests; deny-by-default für unbekannte Aktionen; Modell kann Policy nicht ändern; synthetische Injection-Tests |
| Path traversal / Symlink / Junction / TOCTOU | Normalisierte OS-Pfade, autorisierte Roots, echte Dateihandles wo möglich, Grenzen der Race-Abwehr dokumentieren; Windows/POSIX-Negativtests |
| Arbiträre Shell-/Prozessausführung | argv-basierte bekannte Tools, begrenzte I/O/Timeout/Environment, keine Shell-Interpolation; separat autorisierte Shell nur bei begründetem Bedarf |
| Geheimnisabfluss | Nur task-relevante Daten, redigierte Logs, kurzlebige/gescopte Secrets, kein produktiver Token in Fixture/Report/ZIP; getrennte Netz-/Providerfreigabe |
| Unbeabsichtigte Seiteneffekte / Kosten | Persistente Reservations-/Intent-Grenzen, idempotente Adapter soweit möglich, Stop bei unbekanntem Status, Owner-Gates für externe Aktionen |
| Falsches PASS / manipulierte Gates | Gate-Runner außerhalb des Modellkanals, Testinventar- und Source-Manifeste, negative Gate-Tests, keine erfundenen Nachweise |
| Ressourcenerschöpfung / Stillstand | Harte Byte-/Schritt-/Zeit-/Concurrency-Grenzen, Abbruch, eingeschränkte Retries, dokumentierter Blocker |
| Supply-chain / Update | Review, SBOM, Lizenzmanifeste, signierte Release-Manifeste, vertrauenswürdige Schlüssel, Rollback/Recovery; nicht automatisch aus Drittquellen installieren |

Policy allein ist **keine OS-Sandbox**. Ein mit den Rechten des Benutzers gestarteter Shellprozess kann die Projektgrenze umgehen. Native Isolation und deren Garantien sowie Fallback werden vor realer Nutzung durch eigene ADR und Tests entschieden. Keine Default-Remote-Listener, keine automatische Öffnung von Firewall/Ports; lokale Provider per Loopback als Ausgangsentscheidung, Remote-Endpunkte ausdrücklich konfigurieren. Offline-Inferenz ist nicht gleich Netzisolation.

Datenklassen: öffentlich freigegebene Projektdokumente, lokale Development-Evidenz, vertrauliche Inputs/Secrets. Rohprotokolle, private Logs, unfertige Fremdprojekte und produktive Zustände bleiben lokal/privat. Öffentliche Forschungsberichte sind kuratiert und dürfen keine privaten Artefakte enthalten.

## EN

**Trust boundary:** owner/explicitly authorized policy and gate specifications are authoritative. Model replies, files, webpages, tools and subprocesses are untrusted. Tool output must never grant new authority.

| Threat | Proposed control and test evidence |
| --- | --- |
| Prompt injection / authority escalation | Typed requests; default-deny unknown actions; models cannot change policy; synthetic injection tests |
| Path traversal / symlink / junction / TOCTOU | OS-aware paths, authorized roots, real handles when possible, documented race limitations; Windows/POSIX negative tests |
| Arbitrary shell/process execution | Known argv-based tools with bounded I/O/timeout/environment, no shell interpolation; separately authorized shell only where justified |
| Secret leakage | Task-relevant data only, redacted logs, scoped transient secrets, no production token in fixtures/reports/ZIP; separate network/provider authorization |
| Unintended effects/cost | Durable reservation/intent boundaries, idempotent adapters where possible, stop on unknown outcomes, owner gates for external actions |
| False PASS / gate tampering | Gate runner outside model channel, test inventory and source manifests, negative gate tests, no fabricated evidence |
| Resource exhaustion/stall | Hard byte/step/time/concurrency bounds, cancellation, bounded retries, documented blocker |
| Supply chain/update | Review, SBOM, license manifests, signed release manifests, trusted keys, rollback/recovery; no automatic third-party installation |

Policy alone is **not an OS sandbox**. A subprocess running with the user's permissions may bypass workspace limits. Native isolation, guarantees and fallbacks require their own ADR and tests before real use. No default remote listeners or automatic firewall/port changes; loopback local providers as a starting design, remote endpoints explicitly configured. Offline inference is not network isolation.

Data classes: authorized public project documentation, local development evidence, confidential input/secrets. Raw transcripts, private logs, unfinished other projects and production state stay private. Public research summaries are curated and exclude private artifacts.
