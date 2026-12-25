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
| NUN-0031 | P0 | M0–2 | Maschinenlesbarer Capability-Vertrag: versioniertes, streng begrenztes INI-Profil bzw. verifizierte strukturierte Adapter-Evidenz; Parsing, Validierung, Capability-Entscheid, Autorisierung und Ausführung getrennt. Unbekannt/widersprüchlich/veraltet sperrt erforderliche Aktionen. Spezifikation und Umsetzung erst nach Abschluss von LAIS 1.1.0 und gesonderter Freigabe. |

### Präzisierte Abnahmesignale aus abgeschlossener Versuchsreihe (2026-12-24)

Ergänzungen bestehender IDs; keine neue Implementierungsfreigabe. Drei lokale Entwicklungsversuche lieferten keinen abnahmefähigen Kandidaten, obwohl zuletzt native Build-/Test-Exitcodes null gemeldet wurden. Kaltbuild und unabhängige fachliche Prüfung widersprachen der Fertigmeldung. Weitere Wiederholung derselben Aufgabe in der untersuchten Labor-Konfiguration beendet. Keine universelle Modellrangfolge; Modellwahl bleibt providerneutral.

| Bestehende ID | Konkreter Prüfauftrag |
| --- | --- |
| NUN-0004/0005/0006/0027 | Gate-Runner friert Quellmanifest, Compilerprofil und Pflicht-Testinventar ein; leere isolierte Build- UND Cachebereiche; tatsächliche Zielausführung, Exitcodes und Testanzahl. Native grüne Ergebnisse und unabhängige Strict-C89-Fehler getrennt erhalten; Widerspruch blockiert Gesamt-PASS, nicht mutmaßlich als Cachefehler erklären. Negativfixture: alter Testbestand grün, neuer Vertrag defekt oder neuer Quellstand nicht kompiliert. |
| NUN-0004/0005 | Anforderungs-ID → tatsächlicher Laufzeitpfad → unabhängiger positiver/negativer Test. Prüfe neue normative Zustandsformate per gültiger Eingabe und kanonischem Roundtrip; pauschale Ablehnung aller Eingaben besteht keinen Negativtest allein. Prüfe transaktionale Persistenz-/Aufrufreihenfolge und Recovery mit Fakes/Fault-Injection; Hilfsstruktur ohne echte Integration zählt nicht. |
| NUN-0006/0018 | Coverage real je Profil messen (Covered/Total, Produktions-/Header-Scope, unveränderter Ratchet, Negativprobe knapp unter der Schwelle); fehlende Messung bleibt BLOCKED. Keine historischen PASS oder Modell-CLAIM als neue Evidenz. |
| NUN-0012/0013/0014 | Ausgabelimit-/Streamabbruch als unvollständig markieren; begrenzte automatische Fortsetzungen, kein Abschluss aus abgeschnittener Antwort. Nach Budgeterschöpfung PAUSED/BLOCKED, Checkpoint mit unverifizierten Änderungen, bekannten Fehlern, offenen Gates und nächstem Schritt; beim Resume Nachweise/Seiteneffekte revalidieren. Automatische Fortsetzungen und menschliche Eingriffe separat zählen. |
| NUN-0030/0013 | Testfälle für PowerShell-`where`-Alias trotz erreichbarer Executables, `Get-Command`-Typauflösung und sichere Versionsprobe; strukturierte Tool-Ergebnisse (nicht ungeprüft als String), unbekannter Toolname/fehlende Laufzeit-API. Scheiternde Discovery-Skripte sind kein Beweis fehlender Toolchain. Keine Wiederholung ohne neue Evidenz. |
| NUN-0009/0018/0024 | Skill-Dateihash, bestätigtes Laden und beobachtete Befolgung trennen. Task-Fertigmeldung, eingefrorener Kandidat, verifizierter Abschluss, Owner-Abnahme, Korrektur/Operatorwartezeit separat. Ohne gültigen Kandidaten TtCS nicht erreicht. Größerer Kontext und Skillwechsel sind mehrere Variablen; keine kausale Attribution ohne kontrollierte Messung. |
| NUN-0020/0027 | Source-only-Manifest/Archiv-Positivliste; Tests gegen versehentliche Aufnahme von Build-/Compiler-/Tack-Caches, Sicherungskopien, lokalen Konfigurationen/States und SCM-Verwaltungsdaten. Notwendige Abhängigkeitsquellen ausdrücklich manifestieren, keine produktiven Zustände oder Secrets. |


### Architekturlehre aus der LAIS-1.1.0-Abnahme (2026-12-25)

Ergänzung NUN-0031; Vorschlag zur späteren Präzisierung von SPEC 0003,
NUN-0030 und NUN-0004/0006. Keine M0-Abnahme, M1-/M2-Freigabe oder Änderung
des laufenden LAIS-Releaseumfangs.

- Maschinenlesbare Verträge steuern; menschenlesbare Hilfe, stdout/stderr,
  Modellmeldungen und Logs informieren. Keine Autorisierung oder bestätigte
  Fähigkeit allein daraus ableiten. Externe Systeme ohne strukturierten
  Vertrag nur über eng begrenzte, real qualifizierte und versionierte
  Adapter anbinden; kein universeller Freitextparser als Vertrauensanker.
- INI als bevorzugtes einfaches internes Austausch-/Profilformat im Rahmen
  eines noch zu genehmigenden ADR prüfen. Grammatik, Kodierung, Größen- und
  Zahlengrenzen, Eindeutigkeit von Schlüsseln/Abschnitten, Pflichtfelder,
  zulässige Werte und kanonische Serialisierung festlegen. Unbekannte
  Versionen, fehlende/mehrdeutige Pflichtfelder, Duplikate, Überläufe und
  Trunkierung sicher behandeln; keine stillschweigende Fähigkeit.
  Benutzervorgaben sind Sollwerte, keine Runtime-Evidenz.
- Capability-Snapshot an tatsächlichen Host/Adapter/Tool-Identität,
  Version/Build, gegebenenfalls Integritätshash, Schema und nachgewiesenen
  effektiven Werten binden. Bei Drift invalidieren und kontrolliert
  neuentdecken. Fähigkeit (AVAILABLE/UNAVAILABLE/UNKNOWN), Policy
  (erlaubt/verweigert/Freigabe erforderlich) und beobachteten Laufzeiterfolg
  getrennt halten; Modell und externe Adapter erteilen keine Rechte.
- Striktes ISO C89 mit kleinen begrenzten Funktionen, typisierten
  Ergebnissen, expliziten Fehlercodes, Besitzregeln und Seiteneffekten:
  Parsing -> Validierung -> Capability-Entscheid -> Policy/Plan ->
  Ausführung -> unabhängige Evidenz. Entscheidungen sind deterministisch,
  Validierung hat keine Seiteneffekte; nur validierte autorisierte Pläne
  dürfen ausgeführt werden. C89 allein ersetzt den Vertrag nicht.
- Abnahmesignale: gültige Schema-Roundtrips, negative/positive/grenzwertige
  Eingaben, Mehrdeutigkeiten und äquivalente Formatierungen (metamorphische
  Tests), widersprüchliche Aliase, unbekannter Zustand, veralteter/ersetzter
  Adapter, echte Fehlercodes und Nachweis, dass abgelehnte Fälle keine
  Ausführung oder Rechteänderung bewirken. Identische Eingaben ergeben
  identische Entscheidungen. Tatsächlich installierte Tools separat
  read-only und später nativ qualifizieren; synthetisch grün ist keine
  Betriebsfreigabe. Keine neue Abhängigkeit ohne ADR.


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
| NUN-0031 | P0 | M0–2 | Machine-readable capability contract: versioned, strictly bounded INI profile or verified structured adapter evidence; separate parsing, validation, capability decision, authorization and execution. Unknown/contradictory/stale evidence blocks required actions. Specify and implement only after LAIS 1.1.0 closure and separate authorization. |

### Refined acceptance signals from the closed experiment (2026-12-24)

Refinements to existing IDs; no new implementation authorization. Three local development attempts produced no acceptable candidate, even though the last reported zero native build/test exit codes. A cold build and independent functional checks contradicted the completion claim. Further repetitions of the same task in the tested laboratory configuration have been stopped. No universal model ranking; model selection remains provider-neutral.

| Existing ID | Concrete acceptance task |
| --- | --- |
| NUN-0004/0005/0006/0027 | Gate runner freezes source manifest, compiler profile and mandatory test inventory; empty isolated build AND cache directories; observe actual target execution, exit codes and test counts. Preserve green native results and independent strict C89 failures separately; contradiction blocks overall PASS, do not speculate that cache is the cause. Negative fixture: old suite passes, new contract fails or changed sources were never compiled. |
| NUN-0004/0005 | Requirement ID → actual runtime path → independent positive/negative test. Verify new normative state formats using valid input and canonical roundtrip; rejecting all inputs does not by itself prove a negative test. Verify transactional persistence/call ordering and recovery with fakes/fault injection; helper structures without actual integration do not count. |
| NUN-0006/0018 | Measure real coverage per profile (covered/total, production/header scope, unchanged ratchet, negative probe just below threshold); missing measurements remain BLOCKED. Historical PASS and model CLAIM never constitute new evidence. |
| NUN-0012/0013/0014 | Mark output-limit/stream termination as incomplete; bound automatic continuations, never complete from truncated output. At limit PAUSED/BLOCKED with checkpoint containing unverified changes, known failures, open gates and next step; revalidate evidence/effects on resume. Count automatic continuations and human interventions separately. |
| NUN-0030/0013 | Test PowerShell `where` alias despite reachable executables, `Get-Command` typed resolution and safe version probe; structured tool returns (not assumed strings), unknown tool name/missing runtime API. A failed discovery script does not prove a missing toolchain. No repeat without new evidence. |
| NUN-0009/0018/0024 | Separate skill file hash, confirmed loading and observed adherence. Distinguish completion claim, frozen candidate, verified completion, owner acceptance, correction and operator wait. With no valid candidate TtCS is not reached. Larger context and skill changes are multiple variables; no causal attribution without controlled measurement. |
| NUN-0020/0027 | Source-only manifest/archive allowlist; tests against accidental inclusion of build/compiler/tack caches, backup copies, local config/state and SCM metadata. Explicitly manifest required dependency sources; no production states or secrets. |

### Architectural lesson from LAIS 1.1.0 acceptance (2026-12-25)

NUN-0031 addition; proposal for later refinement of SPEC 0003,
NUN-0030 and NUN-0004/0006. No M0 acceptance, M1/M2 authorization or
change to the ongoing LAIS release scope.

- Machine-readable contracts control; human-readable help, stdout/stderr,
  model reports and logs inform. Never infer authorization or confirmed
  capability from them alone. Integrate external systems without a
  structured contract only through narrowly scoped, actually qualified,
  versioned adapters; no universal free-text parser as trust anchor.
- Evaluate INI as a preferred simple internal exchange/profile format
  under an ADR yet to be approved. Specify grammar, encoding, size and
  numeric bounds, unique keys/sections, mandatory fields, allowed values
  and canonical serialization. Treat unknown versions, missing/ambiguous
  required fields, duplicates, overflow and truncation safely; no implicit
  capability. User preferences are desired values, not runtime evidence.
- Bind capability snapshots to actual host/adapter/tool identity,
  version/build, integrity hash where applicable, schema and evidenced
  effective values. Invalidate on drift and rediscover in a controlled way.
  Separate capability (AVAILABLE/UNAVAILABLE/UNKNOWN), policy
  (allowed/denied/approval required) and observed runtime success; models
  and external adapters grant no rights.
- Strict ISO C89 with small bounded functions, typed results, explicit
  error codes, ownership and side effects: parse -> validate -> decide
  capability -> policy/plan -> execute -> independent evidence.
  Decisions are deterministic, validation has no side effects; execute
  only validated authorized plans. C89 alone does not replace the contract.
- Acceptance signals: valid schema roundtrips, negative/positive/boundary
  inputs, ambiguity and equivalent formatting (metamorphic tests),
  conflicting aliases, unknown state, stale/substituted adapter, actual
  error codes and proof that rejected cases cannot execute or change
  rights. Identical inputs yield identical decisions. Separately qualify
  actually installed tools read-only and later natively; passing synthetic
  tests is not operational acceptance. No new dependency without an ADR.
