# Research note 0001 — Agent validation lessons / Erkenntnisse aus Agententests

Status: curated observation / kuratierte Beobachtung · 2026-12-23

## DE

Aus kontrollierten Entwicklungsvergleichen ergeben sich konkrete Designanforderungen, keine universelle Rangliste einzelner Modelle. Agenten-Framework, Modell, Quantisierung, Provider, Prompt-/Kontextverwaltung, Toolintegration, Hardware und menschliche Wartezeit sind Confounder. Ein Vergleich zweier Stacks ist nicht automatisch ein Vergleich nur der LLMs.

Im internen Versuch wurde durch unabhängige Build-/Testaufrufe der Unterschied zwischen einem Kandidaten mit verifizierten Exitcodes und einem Kandidaten mit Build-/Linkerfehlern trotz eigener Erfolgsmeldung sichtbar. Isoliert kompilierter Budget-Test und behauptete Coverage reichten nicht für Gesamtintegration. Eine spätere unabhängige Quellen- und Testprüfung bestätigte, dass isolierte Testfälle keine Gesamtintegration oder vollständige Coverage belegen. Im nächsten Durchgang beobachtete der Operator auch Versuche mit in der Windows-Ausführungsumgebung fehlenden Werkzeugen; ihre genaue Auswirkung auf Laufzeit und Korrektheit ist noch zu messen. Private Quellarchive, genaue Logs/Modellbenennungen, persönliche Pfade und Rohdaten werden nicht veröffentlicht.

| Beobachtung | Engineering-Anforderung |
| --- | --- |
| Einzelfunktion getestet, Gesamtprojekt fehlerhaft | Unabhängige Integration und Debug/Release-Gates (0004, 0006) |
| Deklarations-/Implementierungsduplikat, unregistriertes Modul als mögliche Fehlerursache | Modul-/Build-Invarianten, tack-only und Artefaktgrenzen (0005) |
| Erfolgsbericht konkurriert mit eigenem Blocker | Modell-CLAIM separat von tatsächlicher Evidenz (0006, 0013) |
| Wiederholte Freigaben/Routinefragen verlängern Lauf | Persistente Profile, gescopte Rechte, Frage-/Wartezeitmessung (0029, 0009) |
| Terminalstatus unterstützt parallele Aufgaben | Status aus Zustandsautomat, TUI/CLI, kein dekorativer Fortschritt (0008, 0026) |
| Fehlende Werkzeuge bzw. falscher Shell-Dialekt verursachen vermeidbare Fehlversuche | Capability-Ermittlung und Fehlerklassifikation vor Ausführung (0030, 0013) |
| Kontextcache und Summaries beeinflussen lange Aufgaben | Kontextprovenance und Blocker-Erhalt, Cache-Metriken definitionsgebunden (0012) |
| Gute Agentenarchitektur kann von schwacher aktueller Modellintegration getrennt bewertet werden | Provider-/Toolentkopplung, austauschbare Adapter und kontrollierte Benchmarks (0001, 0009) |

Die praktische Erkenntnis: Maschinenprüfbare Projektinvarianten und Akzeptanzkriterien sind wirksamer als allein durch Prompts erzwungene Disziplin. Keine nachträgliche Freigabe eines Kandidaten, kein Rückschluss auf alle Modelle oder Agenten.

## EN

Controlled engineering comparisons provide concrete design requirements, not universal model rankings. Agent framework, model, quantization, provider, prompt/context management, tool integration, hardware and human wait times are confounders. Comparing two stacks is not automatically an isolated LLM comparison.

An internal experiment's independent build/test invocations distinguished a candidate with verified exit codes from a candidate with build/link errors despite its own success report. An isolated compiled budget test and claimed coverage were insufficient for integration. A subsequent independent source and test review confirmed that isolated test cases do not establish end-to-end integration or full coverage. In the next run the operator also observed attempts to use tools missing from the Windows execution environment; the precise impact on elapsed time and correctness remains to be measured. Private source archives, detailed logs/model labels, personal paths and raw data are not published.

| Observation | Engineering requirement |
| --- | --- |
| Isolated function passed, whole project failed | Independent integration and Debug/Release gates (0004, 0006) |
| Declaration/implementation duplication, possibly unregistered module | Module/build invariants, tack-only and artifact boundaries (0005) |
| Success report conflicts with recorded blocker | Model CLAIM separate from actual evidence (0006, 0013) |
| Repeated approvals/routine questions prolong run | Persistent scoped profiles and question/wait measurement (0029, 0009) |
| Terminal status assists parallel tasks | State-machine status, TUI/CLI; no decorative progress (0008, 0026) |
| Missing tools or wrong shell dialect cause avoidable failed attempts | Capability discovery and failure classification before execution (0030, 0013) |
| Context cache/summaries affect long tasks | Context provenance, retain blockers, define cache metrics (0012) |
| Strong agent architecture can be assessed separately from weak current model integration | Decouple provider/tools, interchangeable adapters and controlled benchmarks (0001, 0009) |

Lesson: machine-checkable project invariants and acceptance criteria are more reliable than prompt-only discipline. No retrospective candidate acceptance or generalization to all models or agents.
