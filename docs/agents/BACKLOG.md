# NUNTIUS — Backlog

## DE

Status aller Einträge: OPEN / Vorschlag; kein Implementierungsauftrag. P0 = Voraussetzung für sicher abnehmbaren Kern; P1 = Kernnutzen; P2 = späterer Ausbau. IDs stabil, Reihenfolge ist kein Freigabeplan.

| ID | P | Phase | Anforderung / Abnahmesignal |
| --- | --- | --- | --- |
| NUN-0001 | P0 | M1–3 | Providerabstraktion: versionierte Ein-/Ausgabe, Fake-Provider, lokale und entfernte Adapter; gleicher Vertrag, Fehler/Timeout/Streamende getestet. |
| NUN-0002 | P0 | M1 | Deterministischer Ereignisautomat: gleiche Eingaben + Uhr-/I/O-Fakes ergeben identische Transitionen; ungültige Transitionen scheitern geschlossen. |
| NUN-0003 | P0 | M2 | Typisierte Tool- und Prozessausführung: begrenzte argv, cwd, Exitcode, stdout/stderr, Timeout/Abbruch; keine untrusted Shell-Interpolation. |
| NUN-0004 | P0 | M4 | Acceptance Gate: Pflichten als maschinenprüfbare Kriterien, Build/Test/Coverage/Integration/Owner-Gates; fehlender oder fehlgeschlagener Nachweis blockiert. |
| NUN-0005 | P0 | M2–4 | Projektinvarianten: tack-only, build/-Artefakte, Scope, Testinventar, Abhängigkeiten, Normen, geschützte Dateien; negative Fixtures. |
| NUN-0006 | P0 | M4 | Verification Integrity: Modellmeldung gegen Exitcodes, tatsächliche Toolausführung und Evidenz prüfen; falsches PASS wird rejected. |
| NUN-0007 | P0 | M4 | Neustartfester State: versionierter Journal-/Snapshot-Vertrag, atomare Grenzen, idempotente Wiederaufnahme, Crash-Fault-Injection; kein blindes Replay externer Effekte. |
| NUN-0008 | P2 | M5 | OSC-/plattformgerechter Terminaltitel und Statusindikator, Zustand statt Modelltext, inaktiv bei Redirect/unsupported, ASCII/no-color fallback, Titel sicher escapen/zurücksetzen. |
| NUN-0009 | P1 | M0–6 | Reproduzierbare unabhängige Agenten-Benchmarks: identische Baseline/Task, eingefrorene Kandidaten, blinded Review, TtCS, Wait/Interventions, Evidenz. |
| NUN-0010 | P0 | M2 | Projekt- und Arbeitsbereichsregistrierung: kanonische Roots, Rechte, Traversal/UNC/Unicode/Symlinks/Junctions/TOCTOU; OS-Grenzen nicht als Shell-Sandbox ausgeben. |
| NUN-0011 | P0 | M3–4 | Ressourcen-/Kostenbudgets: Zeit, Schritte, Kontext, Bytes, Tokens und Providerkosten; Reservierung vor nicht kostenlosen Effekten, dauerhafte Limits, Unterbrechung/Recovery. |
| NUN-0012 | P1 | M3 | [Kontextverwaltung und Cache](../specs/0004-context-cache.md): stabiler Prompt-Präfix, budgetierte Kontextauswahl, versionierte Checkpoints, konservative Invalidierung, kontrollierte Kompression; Pflichtregeln, Herkunft und offene Gates bleiben erhalten. |
| NUN-0013 | P0 | M1–4 | Korrektur- und Stop-Policy: begrenzte Wiederholungen, Stagnationserkennung, expliziter BLOCKED-Status, keine unendliche Schleife oder ungefragte Scope-Ausweitung. |
| NUN-0014 | P0 | M2–4 | Append-only Audit/Event-Trace mit monotonic sequence, Version, Ursache, redigierten Daten; exportierbar und gegen unerwartetes Reordering getestet. |
| NUN-0015 | P1 | M5 | NILES-Integration (Assistent/Intent und kontrollierte Delegation) sowie LAIS (Inference-Discovery/Health); getrennte Transport-/Providerverträge, keine produktiven Secrets. |
| NUN-0016 | P1 | M5 | CLI/TUI mit interaktivem und batchfähigem Modus, Resume/Cancel, klaren Exitcodes, keine Unicode-/Farbpflicht, Redirect-fähige strukturierte Ausgabe. |
| NUN-0017 | P0 | M0–5 | Nebenläufigkeit ab Architekturphase: begrenzte Worker, isolierte Fixtures/Worktrees, deterministische Aggregation, keine gleichzeitigen Writes in denselben State; Scheduler-Gates. |
| NUN-0018 | P1 | M4–6 | cdxu-kompatible Messschnittstelle, Gate-Fingerprints, SHA-256-Manifeste, cold-run und negative Coverage-Ratchet-Proben, dokumentierte Messprofile; kalte/warme Präfixwiederverwendung, Kompressions- und erneute Lesekosten separat messen (SPEC 0004). |
| NUN-0019 | P1 | M6 | Signed self-update: signiertes Manifest, vertrauenswürdige Schlüssel/Rotation, Download opt-in, Integritätsprüfung, plattformsicherer Austausch, Validierung/Rollback, keine Hintergrundupdates. ba_core als potenzieller gemeinsamer Baustein. |
| NUN-0020 | P1 | M6 | Lieferkette: SBOM/Lizenzinventar, reproduzierbares vollständiges Quell-ZIP, SHA-256, Release-Signatur/Key-Recovery nach ADR, keine privaten Daten im Archiv. |
| NUN-0021 | P1 | M2–6 | Portabilität und Performance: Win64/POSIX-Adapter, Hardware-/Providerneutralität, messbare Speicherkosten/Latenzen auf unterschiedlichen Plattformen, keine Herstellerbindung. |
| NUN-0022 | P2 | M6 | SCM-/Archivadapter für GitHub, später ARCA/Fossil nach eigenem geprüften Migrationsvertrag; keine automatische Veröffentlichung, Hashes/History nicht gleichsetzen; echte Feature-/Versionsbranch-Integration und geschützte Baselines prüfen. |
| NUN-0023 | P0 | M0 | BA-STD-Abgleich, Lizenzentscheidung, Vorgabe von Coverage-/Anforderungszielen, DCO-/Review-/Versionsbranch-Policy; keine fingierte Ratifikation; C89-028/028a/030 und SCM-Profil für Git und Fossil auf freigegebenen Normstand abgleichen. |
| NUN-0024 | P1 | M5 | Projektvorlagen/Skills: versionierte providerneutrale AGENTS/Task/Policy-Profile, kompatible Adapter-Konfiguration, keine Prompt-Regel als Ersatz technischer Kontrolle. |
| NUN-0025 | P0 | M2–4 | Geheimnisschutz: scoped transient credentials, keine Secrets in Modellausgabe/Logs/Manifests, redigierte Fehler, synthetic negative tests; getrennte reale Providerfreigabe. |
| NUN-0026 | P1 | M1–6 | Messbare Progress-/Statusberichte: tatsächliche Zähler, keine erfundenen ETA/Prozente, sparse logs bei Redirect, Fehler/Abschluss eindeutig. |
| NUN-0027 | P0 | M4 | Kandidaten-/Review-Vertrag: Tool-Erfolg nicht gleich Owner-Abnahme, immutable source snapshot, unabhängige Referenzprüfung, keine unbeaufsichtigten Release-Aktionen. |
| NUN-0028 | P1 | M0–6 | BA-Wiederverwendung: Komponentenverträge mit ba_core/tack/cdxu prüfen, keine automatische Übernahme, Lizenz- und API-Kompatibilität bewerten; BASS/BASE/BAS-Pilotprofile. |
| NUN-0029 | P0 | M2 | Persistente Berechtigungsprofile: benutzerverwaltetes, versioniertes Profil + Projektscope + Session-Ausnahmen + Widerruf, deny hat Vorrang; neue Vertrauensbereiche explizit bewilligen. Siehe [SPEC 0002](../specs/0002-permission-profiles.md). |
| NUN-0030 | P0 | M2 | [Capability-Register](../specs/0003-execution-capabilities.md): tatsächlicher Ausführungshost und Shell, typisierte verfügbare UND autorisierte Tools, explizite Unbekannt-/Fehlerzustände, kontrollierte Neuentdeckung, keine geratenen Unix-Befehle unter Windows. Missing-tool- und Codefehler getrennt testen. |

## EN

All items OPEN/proposed, not implementation authorization. P0 = prerequisite for safely accepted core; P1 = core value; P2 = later expansion. Stable IDs; sequence is not an approval plan.

| ID | P | Phase | Requirement / acceptance signal |
| --- | --- | --- | --- |
| NUN-0001 | P0 | M1–3 | Provider abstraction: versioned I/O, fake provider, local and remote adapters; shared contract, tested errors/timeouts/stream termination. |
| NUN-0002 | P0 | M1 | Deterministic event machine: same inputs + clock/I/O fakes yield identical transitions; invalid transitions fail closed. |
| NUN-0003 | P0 | M2 | Typed tool/process execution: bounded argv, cwd, exit code, stdout/stderr, timeout/cancel; no untrusted shell interpolation. |
| NUN-0004 | P0 | M4 | Acceptance gate: machine-checkable obligations, build/test/coverage/integration/owner gates; missing or failed evidence blocks. |
| NUN-0005 | P0 | M2–4 | Project invariants: tack-only, build/ artifacts, scope, test inventory, dependencies, standards, protected files; negative fixtures. |
| NUN-0006 | P0 | M4 | Verification integrity: compare model report with exit codes, actual tool execution and evidence; reject false PASS. |
| NUN-0007 | P0 | M4 | Restart-durable state: versioned journal/snapshot contract, atomic boundaries, idempotent resumption, crash fault injection; no blind replay of external effects. |
| NUN-0008 | P2 | M5 | OSC/platform terminal title and status indicator, actual state not model text, disabled on redirect/unsupported, ASCII/no-color fallback, safe escaping/restoration. |
| NUN-0009 | P1 | M0–6 | Reproducible independent agent benchmarks: identical baseline/task, frozen candidates, blinded review, TtCS, wait/intervention and evidence. |
| NUN-0010 | P0 | M2 | Project/workspace registration: canonical roots, permissions, traversal/UNC/Unicode/symlinks/junctions/TOCTOU; don't claim policy is OS sandboxing. |
| NUN-0011 | P0 | M3–4 | Resource/cost budgets: time, steps, context, bytes, tokens, provider cost; reserve before paid effects, durable limits, cancel/recovery. |
| NUN-0012 | P1 | M3 | [Context and cache management](../specs/0004-context-cache.md): stable prompt prefix, budgeted selection, versioned checkpoints, conservative invalidation, controlled compaction; retain mandatory rules, provenance and open gates. |
| NUN-0013 | P0 | M1–4 | Correction/stop policy: bounded retries, stagnation detection, explicit BLOCKED state; no infinite loops or unsolicited scope expansion. |
| NUN-0014 | P0 | M2–4 | Append-only audit/event trace with monotonic sequence, version, cause, redacted data; exportable, tested against unexpected reordering. |
| NUN-0015 | P1 | M5 | NILES integration (assistant/intent and controlled delegation) and LAIS (inference discovery/health); separate transport/provider contracts, no production secrets. |
| NUN-0016 | P1 | M5 | CLI/TUI interactive and batch modes, resume/cancel, clear exit codes, no Unicode/color requirement, structured redirected output. |
| NUN-0017 | P0 | M0–5 | Concurrency from architecture phase: bounded workers, isolated fixtures/worktrees, deterministic aggregation, no concurrent writes to shared state; scheduler gates. |
| NUN-0018 | P1 | M4–6 | cdxu-compatible measurement, gate fingerprints, SHA-256 manifests, cold runs and negative coverage ratchet probes, documented measurement profiles; measure cold/warm prefix reuse, compaction and reread costs separately (SPEC 0004). |
| NUN-0019 | P1 | M6 | Signed self-update: signed manifest, trusted keys/rotation, opt-in download, integrity verification, platform-safe replacement, validation/rollback, no background updates. ba_core candidate shared component. |
| NUN-0020 | P1 | M6 | Supply chain: SBOM/license inventory, reproducible complete source ZIP, SHA-256, release signature/key recovery per ADR, no private archive contents. |
| NUN-0021 | P1 | M2–6 | Portability/performance: Win64/POSIX adapters, hardware/provider neutrality, measurable memory cost/latency across platforms, no vendor lock-in. |
| NUN-0022 | P2 | M6 | SCM/archive adapters for GitHub, later ARCA/Fossil after reviewed migration; no autonomous publication or conflating hashes/history; verify actual feature/version branch integration and protected baselines. |
| NUN-0023 | P0 | M0 | BA-STD alignment, license decision, coverage/requirements targets, DCO/review/version branch policy; no fabricated ratification; reconcile C89-028/028a/030 and Git/Fossil SCM profile with approved standards. |
| NUN-0024 | P1 | M5 | Project templates/skills: versioned provider-neutral AGENTS/task/policy profiles, compatible adapter config, prompt rules never substitute for technical controls. |
| NUN-0025 | P0 | M2–4 | Secret protection: scoped transient credentials, no secrets in model output/logs/manifests, redacted errors, synthetic negatives; separate real-provider authorization. |
| NUN-0026 | P1 | M1–6 | Measurable progress/status: actual counters, no fabricated ETA/percentages, sparse redirected logs, distinct failure/completion. |
| NUN-0027 | P0 | M4 | Candidate/review contract: tool success is not owner acceptance, immutable source snapshot, independent reference check, no unattended release actions. |
| NUN-0028 | P1 | M0–6 | BA reuse: review ba_core/tack/cdxu component contracts, no automatic import, license/API compatibility; BASS/BASE/BAS pilot profiles. |
| NUN-0029 | P0 | M2 | Persistent permission profiles: user-managed versioned profile + project scope + session exceptions + revocation, deny prevails; explicitly approve new trust boundaries. See [SPEC 0002](../specs/0002-permission-profiles.md). |
| NUN-0030 | P0 | M2 | [Capability registry](../specs/0003-execution-capabilities.md): actual execution host/shell, typed available AND authorized tools, explicit unknown/failure states, controlled rediscovery, no guessed Unix commands on Windows. Test missing-tool and code failures separately. |
