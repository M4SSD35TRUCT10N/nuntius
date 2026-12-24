# SPEC 0004 — Kontext, Cache und Wiederaufnahme / Context, cache and resumption

Status: PROPOSED / ENTWURF · NUN-0012, NUN-0018 · M3–4. Keine Implementierungsfreigabe / Not implementation authorization.

## DE

### Problem und Zuständigkeit

Bei agentischer Kontextverdichtung kann sich der bisherige Token-Präfix ändern: Backend-Prefill wird erneut nötig; zusätzlich kann der Agent Quellen erneut lesen. Hohe angezeigte Cache-Quote beweist weder niedrige Latenz noch korrekte Wiederaufnahme. LAIS verwaltet Backend, effektiven Kontext sowie Ressourcen; NUNTIUS verwaltet Task-Kontext, Checkpoints, Quellenreferenzen, Auswahl und Wiederaufnahme. Backend-KV, RAM-Prompt-Cache, optionaler Disk-Cache und fachlicher Zustand sind getrennte Schichten.

### Vertrag

1. Kontextbudget = nachgewiesene effektive Providergrenze minus Ausgabe-/Tool-/Sicherheitsreserve, mit konservativer Schätzung und expliziter Behandlung unbekannter Tokenisierung. Kein stilles Abschneiden verpflichtender Regeln oder Tool-Ergebnisse. 128k ist ein messbares Profil, keine Voraussetzung für jedes Modell.
2. Stabile kanonische Reihenfolge für Task, Pflichtregeln und statische Tools, soweit Adapter erlaubt; keine volatilen Zeitstempel im wiederverwendbaren Präfix. Neue Ereignisse anhängen, nach Möglichkeit selektiv referenzieren statt große unveränderte Tool-Ausgaben erneut einzufügen. Untrusted Quellen bleiben Daten. Nie Rechte aus einem Cache ableiten.
3. Separater versionierter Checkpoint: Task-ID, Projekt-/Worktree-ID, Basisrevision und Fingerprint des relevanten aktuellen Inhalts (auch uncommitted), Policy-/Skill-/SPECrevision, Budget-/Journal-Cursor, laufende/abgeschlossene Schritte, offene Gates/Blocker, Evidenzreferenzen und Hashes, nächste konkrete Aktion. Keine Secrets oder ungefilterten Rohprompts, keine Annahme externer Seiteneffekte aus einer Summary.
4. Vor Verdichtung/Inaktivität sicheren Checkpoint atomar speichern. Verdichtung nur budgetiert, nicht als Überschreiben des Audit-Journals; Zusammenfassungen sind modellgenerierte Hinweise, niemals Nachweis oder Autorisierung. Pflichtregeln und offene Blocker bleiben erhalten. Bei Wiederaufnahme Scope und aktuelle Revision, Regeln, relevante Inhalte sowie Evidenzidentität prüfen; fehlende, veränderte oder unklare Quellen erneut lesen, nötige Gates neu ausführen. Kein blindes Wiederholen von Seiteneffekten.
5. Invalidation: Scope-/Provider-/Modell-/Tokenizer-/Template-/Policy-/Skill-/Tool-Schema- oder relevante Inhaltsänderung invalidiert die betroffene Wiederverwendung; fremde Projekte, Kandidaten und Sessions isolieren; keine Vermischung konkurrierender Lösungen. Backend-Restart/Cache-Eviction ist keine fachliche Zustandsänderung. Providerkompatibilität und tatsächlich wiederverwendete Tokens messen, nicht voraussetzen.
6. Begrenzte Speicher-/Zeitbudgets, explizite Eviction, keine unendliche Kompressions-/Reread-Schleife. Fehlende Ressourcen führen zu kontrolliertem PAUSED/BLOCKED, nicht zu stiller Qualitätsabsenkung. Persistenter Prompt-/Slot-Cache nur nach eigener Sicherheitsentscheidung (Zugriff, Geheimnisse, Retention, Integrität, Version, Löschung); standardmäßig keine Disk-Prompt-Persistenz. Opt-in und aufgelöste Berechtigung vor Seiteneffekten.

### Abnahme

- Synthetischer Provider/Tokenizer und I/O-Fakes: gleicher Input/Checkpoint ergibt gleiche Auswahl/Reihenfolge; Kontextgrenze mit Reserve, exakte/abweichende Präfixe, geänderte Datei/Policy/Tool-Schema, stale/fehlende Evidenz, Crash vor/nach Checkpoint, Budgetgrenze, getrennte Projekte, Tool-Ausgabe-Trunkierung und Geheimnisschutz testen.
- Fake-Backend ohne Cache-Unterstützung bleibt korrekt; unbekannte Kapazität/Telemetry wird explizit gemeldet. Keine Freigabe aus Summary, kein Überspringen von Gates, keine Wiederholung unklarer externer Effekte.
- Separater Performanceversuch (cold/warm/append/changed/compaction/resume); angeforderte/effektive Kontextgrenze, KV-Format, Backend-Version/Cachekonfiguration, tatsächlich wiederverwendete und evaluierte Tokens (wenn verfügbar), Prefill/TTFT, Summary-Zeit/Tokens, Dateizugriffe/Bytes, RAM/VRAM pro Gerät, Evictions, Wall-clock und unabhängige Korrektheit erfassen. Nicht verfügbare Daten = unbekannt. Kein Vergleich konkurrierender Implementierungen mit gemeinsamem Cache. Versuche gemäß [Benchmark-Protokoll](../research/0002-benchmark-protocol.md).
- Kein neuer Laufzeit-Stack, ISO C89, tack und Single-Binary bleiben; Architektur-/Persistenz-/Security-ADR und Freigabe vor Implementierung. Vollständige Pflichtgates unabhängig von Performance.

## EN

### Problem and responsibility

Agent compaction may change the token prefix, requiring backend prefill; the agent may also reread source files. A high displayed cache ratio proves neither low latency nor correct resume. LAIS owns backend provisioning, effective context and resources; NUNTIUS owns task context, checkpoints, source references, selection and resumption. Backend KV, RAM prompt cache, optional disk cache and workflow state are distinct layers.

### Contract

1. Context budget = verified effective provider limit minus output/tool/safety reserve, with conservative estimates and explicit unknown tokenization. Never silently truncate mandatory rules or tool results. 128k is a measurable profile, not a universal model requirement.
2. Stable canonical order of task, mandatory rules and static tools where adapter permits; keep volatile timestamps out of reusable prefix. Append new events; selectively reference rather than reinserting large unchanged output where feasible. Untrusted sources remain data. Cache grants no permissions.
3. Separate versioned checkpoint: task ID, project/worktree ID, base revision and relevant current content fingerprint (including uncommitted changes), policy/skill/spec versions, budget/journal cursor, completed/pending steps, open gates/blockers, evidence references/hashes, next concrete action. No secrets or unfiltered raw prompts; no inferred external effects from summaries.
4. Atomically save a safe checkpoint before compaction/pause. Bound compaction; never overwrite audit journal. Model summaries are hints, not evidence or authorization. Retain mandatory rules and open blockers. On resume verify scope, current revision, rules, relevant content and evidence identity; reread changed/missing/ambiguous sources, rerun necessary gates. Never blindly replay side effects.
5. Invalidation: scope/provider/model/tokenizer/template/policy/skill/tool schema or relevant content change invalidates affected reuse; isolate other projects, candidates and sessions, never mix competing solutions. Backend restart/eviction does not change workflow state. Measure provider compatibility and actual reused tokens.
6. Bound memory/time, explicitly evict, prevent infinite compaction/reread loops. Insufficient resources lead to controlled PAUSED/BLOCKED, not silent quality reduction. Persistent prompt/slot cache requires a separate security decision (access, secrets, retention, integrity, version, deletion); no default disk prompt persistence. Opt-in and verified permission before effects.

### Acceptance

- Synthetic provider/tokenizer/I/O fakes: identical input/checkpoint yields identical selection/order; test context reserve, exact/changed prefix, file/policy/tool schema changes, stale/missing evidence, crash around checkpoint save, budget bound, project isolation, tool output truncation and secret protection.
- Fake backend without cache remains correct; surface unknown capacity/telemetry. No acceptance from summary, no skipped gates, no replay of uncertain external effects.
- Separate cold/warm/append/changed/compaction/resume performance experiment; record requested/effective context, KV type, backend version/cache settings, actual reused/evaluated tokens when available, prefill/TTFT, summary time/tokens, file reads/bytes, per-device RAM/VRAM, evictions, wall-clock and independent correctness. Missing telemetry = unknown. No shared cache between competing implementations. See [benchmark protocol](../research/0002-benchmark-protocol.md).
- No new runtime stack; ISO C89, tack and single binary remain; architecture/persistence/security ADR and approval before implementation. Mandatory gates independent of performance.
