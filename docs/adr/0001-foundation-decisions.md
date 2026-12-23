# ADR 0001 — Foundation / Grundlagen

Status: PROPOSED · 2026-12-23 · M0

## DE

Kontext: Agentische Entwicklungsarbeit offenbart Unterschiede zwischen isolierter Funktionsfähigkeit, Systemintegration und wahrheitsgetreuer Validierung. Die Laufzeit soll Intelligenz nicht mit Autorität verwechseln. Die BA-STD-C89-v0.5-Arbeitsfassung ist eine nicht ratifizierte Orientierung; dieser ADR behauptet keine Freigabe oder gruppenweite Normänderung.

| Entscheidung | Status | Begründung |
| --- | --- | --- |
| ISO C89, tack, Single-Binary je Plattform | bestehende Projektzielvorgabe | Wartbarkeit, Portabilität, einfache Bereitstellung |
| Eigenständiger Agent mit eigener kontrollierter Laufzeit, nicht nur Framework | vorgeschlagen | Vollständiger Aufgaben-/Aktions-/Verifikationszyklus; keine Modell- oder Assistentenduplizierung |
| Modell/Policy/Gate/Execution separat | vorgeschlagen | Modell kann Gate nicht selbst bestehen lassen |
| M0 nur Architektur/Forschung | vorgeschlagen für Review | Keine Ablenkung laufender Projekte; Entwurf vor Code |
| Native Plattformadapter, provider- und hardwareunabhängiger Kern | vorgeschlagen | Lokale/remote Nutzung und realistische Portabilität |
| Nebenläufigkeit von M0 an entwerfen, serieller Coordinator als erste Implementierungsoption | vorgeschlagen | deterministische Aggregation, begrenzte Worker |
| Deutsch zuerst/Englisch danach, CommonMark | projektbezogener Vorschlag nach BA-STD-Entwurf | Mehrsprachige, offline wartbare Normdokumentation |
| GitHub führend, spätere ARCA-Migration optional | vorgeschlagen | Provenance, keine ungeprüfte History-Umschreibung |
| Lizenz | OFFEN — Owner | ISC (wie LAIS) oder MIT (wie tack) als Optionen; nicht automatisch Rechte einräumen |
| Numerische Qualitätsziele, OS-Isolation, ABI/IPC/TLS, Signaturen, Update | OFFEN — eigene ADRs | Testbarkeit, sichere Abstufung und kein Dependency-Lock-in |

SCM-Vorschlag nach BA-STD-Entwurf: nach M0-Review stabile main, je freigegebener Version dev/vX.Y.Z, scoped feature branch pro Milestone, Review/echter Zwei-Eltern-Merge für angenommene Features, kein automatisches Rebase/Squash, kein History-Rewrite; DCO durch echte berechtigte Identität und getrennte kryptografische Signaturpolitik, Recovery vor Erzwingung. Initialer Dokumentationsentwurf wird als Review-Kandidat auf separatem Branch vorgelegt; keine Owner-Signatur fingiert und kein Tag/Release erzeugt. Owner entscheidet Lizenz und Integrationsweg. Keine privaten Standardentwürfe als öffentliche Kopie beilegen.

## EN

Context: agentic development exposes gaps between isolated functionality, integration and truthful validation. The runtime must not confuse intelligence with authority. The BA-STD-C89 v0.5 working draft is unratified guidance; this ADR claims no group-wide approval or standards change.

| Decision | Status | Rationale |
| --- | --- | --- |
| ISO C89, tack, single binary per platform | existing project target | Maintainability, portability, easy distribution |
| Standalone agent with its own controlled runtime, not only a framework | proposed | Complete task/action/verification loop; no duplication of model or assistant |
| Separate model/policy/gate/execution | proposed | Models cannot pass their own gates |
| M0 architecture/research only | proposed for review | Avoid displacing ongoing projects, design before code |
| Native platform adapters, provider-/hardware-neutral core | proposed | Local/remote deployment, realistic portability |
| Design concurrency in M0; serial coordinator as first implementation option | proposed | deterministic aggregation, bounded workers |
| German-first/English-second CommonMark | project proposal based on draft BA-STD | bilingual offline-maintainable documentation |
| GitHub authoritative; optional future ARCA migration | proposed | provenance, no untested history rewriting |
| License | OPEN — owner | ISC (as LAIS) or MIT (as tack) are options; no automatic grant of rights |
| Numerical quality targets, OS isolation, ABI/IPC/TLS, signatures, update | OPEN — separate ADRs | testability, deliberate security stages, no dependency lock-in |

SCM proposal based on draft BA-STD: after M0 review, stable main, dev/vX.Y.Z for each authorized version, scoped feature branch per milestone, review/true two-parent merges for accepted feature branches, no automatic rebase/squash or history rewrites; DCO from a real authorized identity and separate cryptographic signature policies, recovery before enforcement. Initial documentation submitted as review candidate on a separate branch; no fake owner sign-off or tag/release. Owner selects license and integration path. Do not publish private standards drafts verbatim.
