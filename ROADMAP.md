# Roadmap

[Meilensteine / Milestones](docs/milestones/0000-research.md) · [Backlog](docs/agents/BACKLOG.md)

## DE

Planung ohne Termine und ohne Freigabe nachfolgender Implementierung. Qualität vor Funktionsumfang und Geschwindigkeit. ASCENDERE DESCENDERE und bestehende Verpflichtungen werden durch NUNTIUS nicht verdrängt.

| Phase | Ergebnis | Status |
| --- | --- | --- |
| M0 | Forschungsarchiv, Architekturvertrag, Threat Model, SPEC/ADR-Entwürfe, überprüfbare Abnahme und geklärte Lizenz | Offen — Review |
| M1 | Minimaler C89-Kern: Ereignisse, Zustandsautomat, Fehler, manuelle Eingaben, tack-Tests, erste gemessene Baseline | Geplant |
| M2 | Autorisierung, sichere Tool-/Prozessadapter, Capability-Register, Projekte, persistente Profile, Audit | Geplant |
| M3 | Provideradapter lokal/remote, Budget- und Kontextkontrolle, begrenzte Wiederholungen | Geplant |
| M4 | Dauerhafte Zustände, Crash-Recovery, Gate-Engine, Kandidaten und Reproduzierbarkeit | Geplant |
| M5 | CLI/TUI, Statusanzeige, NILES/LAIS-Integrationen, kontrollierte Parallelität | Geplant |
| M6 | Portabilität, Performance, unabhängige Benchmarks, Release-/Supply-Chain-Engineering | Geplant |
| 1.0 | Vollständig abgenommene erste Produktversion | Nicht freigegeben |

M0 entscheidet, ob die vorgeschlagene Phasenfolge angepasst werden muss. Keine Version, Tag oder Veröffentlichung vor Owner-Abnahme. Ab M1 echte Versions-/Feature-Branches und nachvollziehbare Merge-Historie gemäß projektspezifisch freigegebenem SCM-Vertrag.

## EN

No deadlines or authorization of later implementation. Quality outranks feature count and speed. NUNTIUS does not displace ASCENDERE DESCENDERE or existing commitments.

| Phase | Deliverable | Status |
| --- | --- | --- |
| M0 | Research archive, architecture contract, threat model, draft SPECs/ADRs, verifiable acceptance and license decision | Open — review |
| M1 | Minimal C89 core: events, state machine, errors, manual input, tack tests, first measured baseline | Planned |
| M2 | Authorization, secure tool/process adapters, capability registry, projects, persistent profiles, audit | Planned |
| M3 | Local/remote provider adapters, budget/context control, bounded retries | Planned |
| M4 | Durable states, crash recovery, gate engine, candidates and reproducibility | Planned |
| M5 | CLI/TUI, status display, NILES/LAIS integrations, controlled concurrency | Planned |
| M6 | Portability, performance, independent benchmarks, release/supply-chain engineering | Planned |
| 1.0 | First fully accepted product version | Not authorized |

M0 will determine whether this sequence needs revision. No version, tag or publication before owner acceptance. From M1, real version/feature branches and traceable merge history under an approved project-specific SCM contract.
