# SPEC 0003 — Ausführungsfähigkeiten / Execution capabilities

Status: DRAFT · M0 · NUN-0030 · Umsetzung / implementation: M2 after owner authorization

## DE

### Ziel und Abgrenzung

NUNTIUS als eigenständiger Agent darf nicht anhand des Betriebssystems des Modellservers auf die Umgebung eines Tool-Adapters schließen. Ein Windows-Host kann CMD, Windows PowerShell, PowerShell 7, Git Bash oder WSL bereitstellen; nicht jede dieser Umgebungen ist installiert, aktiv oder autorisiert. Eine Capability beschreibt tatsächlich beobachtete Verfügbarkeit und einen typisierten Aktionsvertrag, keine Berechtigung. LAIS darf private lokale Discovery-Evidenz liefern, ist aber keine Autoritätsinstanz. Skills beeinflussen Vorschläge; der Runtime-/Policy-Adapter entscheidet.

### Vertrag (Entwurf)

- Erfasse vor READY/Planung pro Tool-Adapter OS, Architektur, Shell-Familie und Version, Adapter-ID/Version, Arbeitsbereichsbindung und Discovery-Evidenz. Host-/Shell-Information aus einem anderen Prozess ist ausdrücklich nicht als gleichwertig anzunehmen.
- Versionierter, größenbegrenzter Snapshot mit eindeutigen stabilen Tool-IDs in kanonischer Reihenfolge, Ergebnis AVAILABLE, UNAVAILABLE oder UNKNOWN, aufgelöster Identität/Version soweit sicher prüfbar, unterstützten typisierten Aktionen und Fehlerklasse. Unbekannte Version kann zulässig sein, sofern keine Versionsvoraussetzung besteht. Keine beliebige PATH-/Environment-Ausleitung, Secrets, Profile, private Pfade oder Nutzdaten zum Provider.
- Das Modell erhält nur verfügbare und durch aktuelle Policy ([SPEC 0002](0002-permission-profiles.md)) erlaubte Aktionsschemata. Discovery, ein Skill oder ein präsentierter Toolname erteilt keine Rechte. Bei fehlender Freigabe greift der separate Approval-Mechanismus; UNKNOWN/UNAVAILABLE nicht als ausführbar darstellen.
- Nutze typisierte native Operationen (Datei lesen, Literal-Suche, Inventar, Hash, Build/Test); keine implizite Übersetzung beliebiger Shell-Pipelines. Shell-spezifische Fallbacks nur mit expliziter Prüfung, gleichen Wirkungen und Policy, etwa PowerShell LiteralPath statt angenommener GNU-Dienstprogramme. tack bleibt der projektspezifische Buildtreiber.
- Vor Ausführung aktuelle Toolidentität, Projektbindung, Rechte und Voraussetzungen prüfen. Bei Drift: Snapshot ungültig machen, kontrolliert neu entdecken, nicht blind ausführen. Pfadauflösung ist keine Sandbox. Keine automatische Installation, PATH-/Shell-/Rechteänderung oder WSL-Wechsel. Erforderliches Tool fehlt: BLOCKED, keine Ersatzabnahme.
- Fehlerklassen mindestens: TOOL_UNAVAILABLE, DIALECT_MISMATCH (nur bei Evidenz), POLICY_DENIED, LAUNCH_ERROR, TIMEOUT, TOOL_EXIT_NONZERO, UNKNOWN. Fehlende Tools nicht als Compilerfehler ausgeben; identischen gescheiterten Aufruf nicht ohne neue Evidenz wiederholen. Gate-Ergebnisse, Trace und Wartezeiten bleiben separat.

### Abnahme

Synthetische Win32-/PowerShell- und POSIX-Adapter-Fakes: fehlendes grep, vorhandenes find.exe mit anderer Semantik, Alias statt Programm, mehrere Treffer, Pfad mit Leerzeichen, unbekannte/fehlende Version, unterschiedliche Eltern-/Kind-Shell, veralteter Snapshot, Deny/Widerruf, nicht vorhandene Pflichttoolchain, nicht-null Exitcode eines gestarteten Compilers. Beweisen: kein Aufruf nicht verfügbarer/unerlaubter Aktionen, kein beliebiger Shell-Fallback, keine automatische Installation/Netzoperation, kein Secret-Leak, gleiche kanonische Eingabe ergibt gleichen Snapshot-/Policy-Entscheid. Separat echte Win64-/POSIX-Validierung; nicht aus Fakes ableiten. Kein neues Abhängigkeits-, IPC- oder Serialisierungsformat ohne ADR. Genaue Schema-/Plattformgrenzen vor Implementierung entscheiden.

## EN

### Goal and boundary

A standalone NUNTIUS agent must not infer the tool adapter environment from the model server OS. A Windows host may offer CMD, Windows PowerShell, PowerShell 7, Git Bash or WSL; none is necessarily installed, active or authorized. A capability describes observed availability and a typed action contract, not authority. LAIS may supply private local discovery evidence, but is not an authorization authority. Skills influence proposals; runtime/policy adapters decide.

### Contract (draft)

- Before READY/planning, per tool adapter establish OS, architecture, shell family/version, adapter ID/version, workspace binding and discovery evidence. Never assume another process has the same host/shell.
- Versioned bounded snapshot with stable unique tool IDs in canonical order, AVAILABLE, UNAVAILABLE or UNKNOWN status, resolved identity/version where safely verifiable, supported typed actions and failure class. Unknown version may be allowed only if no version prerequisite exists. No wholesale PATH/environment, secrets, private paths or user data to providers.
- Expose to the model only available action schemas authorized by the current policy ([SPEC 0002](0002-permission-profiles.md)). Discovery, skills and tool visibility grant no authority. Missing permission uses the separate approval mechanism; UNKNOWN/UNAVAILABLE are not presented as executable.
- Use typed native operations (file read, literal search, inventory, hash, build/test); no implicit translation of arbitrary shell pipelines. Shell-specific fallback requires explicit verification, equivalent effects and policy, e.g. PowerShell LiteralPath instead of assumed GNU utilities. tack remains the project-specific build driver.
- Before execution check current tool identity, project binding, permissions and prerequisites. On drift invalidate snapshot and rediscover in a controlled way; never execute blindly. Path resolution is not an OS sandbox. No automatic installs, PATH/shell/permission changes or switching to WSL. Missing mandatory tool: BLOCKED, no substitute acceptance.
- Failure classes at least TOOL_UNAVAILABLE, DIALECT_MISMATCH (only with evidence), POLICY_DENIED, LAUNCH_ERROR, TIMEOUT, TOOL_EXIT_NONZERO, UNKNOWN. Do not report missing tools as compiler failures; do not repeat identical failed invocations without new evidence. Gate results, trace and wait times remain separate.

### Acceptance

Synthetic Win32/PowerShell and POSIX adapter fakes: missing grep, available find.exe with different semantics, alias vs executable, multiple matches, path containing spaces, unknown/missing version, different parent/child shell, stale snapshot, deny/revocation, missing mandatory toolchain, nonzero exit from a launched compiler. Prove no unavailable/unauthorized action invocation, arbitrary shell fallback, automatic installation/network operation or secret leak; identical canonical input yields identical snapshot/policy decision. Separate real Win64/POSIX validation; do not infer it from fakes. No new dependency, IPC or serialization format without ADR. Decide precise schema/platform limits before implementation.
