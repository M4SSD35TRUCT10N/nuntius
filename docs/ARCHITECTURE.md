# NUNTIUS — Architektur / Architecture

Status: PROPOSED / ENTWURF · M0

## DE

### Verantwortlichkeiten

NUNTIUS ist die kontrollierte Ausführungs- und Transportebene für agentische Arbeitsabläufe und soll als eigenständiger Agent selbst Aufgaben entgegennehmen, planen, ausführen, beobachten, verifizieren und gegebenenfalls korrigieren. Er ist weder das Sprachmodell noch der persönliche Endnutzer-Assistent. NILES: Benutzeroberfläche/Intent, persönliche Assistenz; LAIS: lokale Inferenzbereitstellung, Modell-/Backendverwaltung; NUNTIUS: autorisierte Orchestrierung, Tooling, Zustände, Nachweise. Diese Grenzziehung ist ein M0-Entwurf; konkrete Transportprotokolle/Ownership vor Implementierung entscheiden. tack bleibt Buildtreiber, cdxu Messinstrument, ba_core möglicher statisch einbindbarer Baustein, ARCA zukünftige SCM-Option.

```text
 Operator / NILES / CLI
           |
           v
   Task + approved policy
           |
           v
  +----------------------------+
  | NUNTIUS state machine      |
  | scheduler / budget ledger  |<----> provider adapter ---> LAIS / remote
  | typed request validation   |
  +------------+---------------+
               |
               v
       Policy decision + lease
               |
       +-------+-------+
       | Tool adapters | ---> approved workspace / process
       +-------+-------+
               |
         result + evidence
               v
   Journal / candidate / acceptance gate
               |
      VERIFIED / REJECTED / BLOCKED
               |
      separate human acceptance
```

Der Provider bekommt nur den für die Aufgabe benötigten Kontext. Modelle können Aktionen und Kandidaten vorschlagen, aber keine Rechte, Gates, Budgetgrenzen oder Ergebnisse selbst festsetzen. Zustandsübergänge hängen von kanonisierten Eingaben, sequenzierten externen Ereignissen und injizierten I/O-/Uhrwerten ab; reale Providerantworten sind nicht deterministisch. Wiederholung exakt erfasster synthetischer Inputs muss denselben Kernverlauf reproduzieren. Keine Garantie über die Deterministik externer Systeme.

### Kernverträge (vorläufig)

- Task: ID, Basisrevision, Scope, Anforderungen, Gate-Definitionen, Budget, konfigurierte Policy-Version. Modellaufruf: Provider-ID, typisierte Nachrichten, Kontextgrenze, Timeout, Usage wenn gemeldet; keine angenommene Text-/Tool-Call-Kompatibilität zwischen Providern.
- Capability-Register: getrennte Ermittlung des wirklichen Tool-Ausführungshosts und Shell-Dialekts, Werkzeugidentität/Verfügbarkeit sowie gültige Projekt-Policy. Nur Schnittmenge verfügbarer, autorisierter Aktionen wird angeboten; Discovery allein vergibt keine Rechte. Siehe [SPEC 0003](specs/0003-execution-capabilities.md).
- Kontextmanager: versionierter, budgetierter Task-Kontext, unveränderter Präfix soweit möglich, Checkpoints mit Revisions-/Policy-/Evidenzbindung; keine Rechte aus Summaries, keine Vermischung von Provider-KV und fachlichem Zustand. Wiederaufnahme und Kompression siehe [SPEC 0004](specs/0004-context-cache.md).
- Tool request: ID, typisierte Aktion/Ressource, erwartete Auswirkung, Projekt-/Sessionbindung; keine vom Modell frei konstruierte Shell-Zeile als einziger Autorisierungsgegenstand. Ergebnis: Exitcode/Fehlerklasse, Ausgabegrenzen/Trunkierungsflag, Evidenzreferenz. UI zeigt nur sicheren, redigierten Text.
- State machine (Beispiel): CREATED → READY → PLANNING → REQUESTED → AUTHORIZED → RUNNING → OBSERVED → VERIFYING → CANDIDATE. WAITING_APPROVAL/PAUSED/CANCELLED/BLOCKED/REJECTED sind explizite Zustände. VERIFIED ist nicht ACCEPTED; erst Owner-Review akzeptiert. Eine Modellbehauptung ist kein Ereignis vom Typ GATE_PASS.
- Journal und persistente Budgets: vor externen Seiteneffekten durable intent/Reservation, eindeutige ID, Ergebnis danach; unklarer Zustand nach Crash stoppt oder wird anhand des Adapters reconciled. Kein pauschales Exactly-once-Versprechen.
- Korrekturschleife: separater Gate-Runner, maximal definierte Wiederholungen, monotone Zeit-/Kosten-/Schrittgrenzen, Abbruch, keine Endlosschleife. Fehlende Evidenz nicht durch Sprache ersetzen.
- Concurrency: bereits in M0 Ownership und Isolation entwerfen; Start mit einem seriellen deterministischen Coordinator, optionale begrenzte Worker für unabhängige Aufgaben, kanonische Zusammenführung, keine parallelen Mutationen gemeinsamer Dateien/Zustände. Thread-/Synchronisationsprimitiven kapseln; Scheduler-Parallelität separat testen.
- API/ABI: eng versionierte C89-Schnittstellen, explizite Größen/Rückgabecodes/Ownership; Windows- und POSIX-Adapter, Hardwareneutralität. Ressourcenprofile (CPU/RAM/GPU/Netz/Context) messen, nicht aus Herstellerdaten ableiten. Kein festes GPU-/Backend-Ökosystem.

### Produktübergreifende Perspektive

BASS: sichere langlebige Werkzeuge, reproduzierbare Freigaben, Single-Binary, versionierte Daten. BASE: kontrollierte Nebenläufigkeit, reproduzierbare Builds/Regressionen, unabhängige Tests in echten Engine-Projekten; keine Übernahme fremder Spielassets. BAS: portable lokale Inferenz, unabhängige Hardwaremessung, messbare Ressourcenbudgets, einfache Installation und Wartung, Supply-Chain-Vertrauen. Keine Hardware-, Spiel- oder Assistentenfunktion wird deshalb stillschweigend in NUNTIUS implementiert.

### Offene technische Fragen

Persistenzformat und atomare Commits, OS-Sandbox und Rechtevererbung, Prozessmanagement, Protokoll/IPC, Provider-Streaming und Kontextkompression, parallel deterministische Aggregation, Dependency-/TLS-/Kryptografie-ADR, native Portabilitätsmatrix, Update/Signaturen. Siehe [ADR 0001](adr/0001-foundation-decisions.md) und [Backlog](agents/BACKLOG.md).

## EN

### Responsibilities

NUNTIUS is the controlled execution and transport layer for agentic workflows and is intended to be a standalone agent that receives, plans, executes, observes, verifies and, when needed, corrects tasks. It is neither the language model nor the personal end-user assistant. NILES: user interface/intent and personal assistance; LAIS: local inference provisioning and model/backend management; NUNTIUS: authorized orchestration, tools, state and evidence. These boundaries are M0 proposals; choose concrete transport protocols/ownership before implementation. tack remains the build driver, cdxu measurement tooling, ba_core a possible static component, ARCA a future SCM option. The diagram above applies in both languages.

Providers receive only task-relevant context. Models can propose operations and candidates, but cannot grant permissions, set gates/budgets, or establish their own results. State transitions depend on canonical inputs, sequenced external events and injected I/O/clock values; real provider responses are not deterministic. Replaying captured synthetic inputs must reproduce core behavior. No claim of external-system determinism.

### Proposed core contracts

- Task: ID, base revision, scope, requirements, gate definitions, budget, configured policy version. Model call: provider ID, typed messages, context limit, timeout, usage when reported; don't assume text/tool-call compatibility across providers.
- Capability registry: separately discover the actual tool execution host/shell dialect, tool identity/availability and current project policy. Offer only the intersection of available and authorized actions; discovery never grants permission. See [SPEC 0003](specs/0003-execution-capabilities.md).
- Context manager: versioned, budgeted task context, stable prefix where feasible, checkpoints bound to revision/policy/evidence; summaries grant no rights, provider KV is not workflow state. Resume and compaction: [SPEC 0004](specs/0004-context-cache.md).
- Tool request: ID, typed action/resource, intended effect, project/session binding; never authorize solely from arbitrary model-created shell text. Result: exit code/error class, output bounds/truncation flag, evidence reference. UI only presents safe redacted text.
- State machine (example): CREATED → READY → PLANNING → REQUESTED → AUTHORIZED → RUNNING → OBSERVED → VERIFYING → CANDIDATE. WAITING_APPROVAL/PAUSED/CANCELLED/BLOCKED/REJECTED are explicit states. VERIFIED is not ACCEPTED; only owner review accepts. Model assertions are not GATE_PASS events.
- Journal/durable budgets: persist intent/reservation before external effects, unique ID, record outcome afterward; ambiguous post-crash state stops or reconciles via adapter. No blanket exactly-once claim.
- Correction cycle: separate gate runner, finite retry policy, monotonic time/cost/step limits, cancellation, no infinite loop. Never replace missing evidence with prose.
- Concurrency: design ownership/isolation in M0; start with serial deterministic coordinator, optional bounded workers for independent tasks, canonical aggregation, no concurrent mutation of shared files/state. Encapsulate threading primitives; test scheduler parallelism separately.
- API/ABI: narrow versioned C89 interfaces with explicit sizes/return codes/ownership; Windows/POSIX adapters, hardware neutrality. Measure resource profiles (CPU/RAM/GPU/network/context), don't infer from vendor specs. No fixed GPU/backend ecosystem.

### Cross-product perspective

BASS: secure maintainable tools, reproducible releases, single binaries, versioned data. BASE: controlled concurrency, reproducible builds/regressions, independent testing in real engine projects; no appropriation of third-party game assets. BAS: portable local inference, independent hardware comparisons, measurable resource budgets, easy installation/maintenance, supply-chain trust. This does not silently expand NUNTIUS into hardware, game or personal-assistant functionality.

### Open technical decisions

Persistence format/atomic commits, OS sandbox/permission inheritance, process management, protocol/IPC, provider streaming/context compression, deterministic parallel aggregation, dependency/TLS/cryptography ADR, native portability matrix, update/signatures. See [ADR 0001](adr/0001-foundation-decisions.md) and [backlog](agents/BACKLOG.md).
