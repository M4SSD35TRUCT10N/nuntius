# SPEC 0001 — Acceptance and Evidence / Abnahme und Nachweise

Status: DRAFT · M0 · NUN-0004/0005/0006/0018/0027

## DE

**Ziel:** Die Laufzeit entscheidet anhand externer, reproduzierbarer Nachweise, nicht anhand des Textes des Modells. Alle Pflichtanforderungen haben eine eindeutige ID, Prüfmethode, erwarteten Exitcode, erwartete Artefakte und referenzierte Basisrevision. Das Modell darf eine Completion-Anfrage einreichen, niemals ein PASS setzen.

1. Gate-Definition vor Implementierung einfrieren (Task, SPEC/ADR, Scope, Testinventar, Compilerprofile, Coverage-Quellmenge, Owner-Freigaben). Modell darf Gates weder editieren noch auslassen. Gate runner mit getrenntem Kontrollbereich; Änderungen an Gate/Policy müssen vor dem nächsten Lauf genehmigt werden.
2. Erfassen: Gate-ID, Kandidat-/Manifest-Hash, Ausgangsrevision, Tool/Version, tatsächlicher Befehl/argv, cwd, Start/Ende, Exitcode/Signal, Resultat-/Output-Hash bzw. redigierter Nachweis, Verdict und Begründung. Geheimnisse ausschließen. Tool/Prozessfehler nicht als Erfolg interpretieren. Ausgaben können ebenfalls gefälscht sein, deshalb vertrauenswürdige direkte Prozess-/Artefaktbeobachtung und unabhängige Prüfumgebung.
3. PASS, FAIL, SKIP, NOT RUN, BLOCKED haben verschiedene Zustände. FAIL und fehlende Pflichtprüfungen blockieren VERIFIED; SKIP nur bei vorher definierter Plattform-Nichtanwendbarkeit oder nachgewiesenem Ersatz-Gate zulässig, nie als PASS zählen. Modellmeldung unverändert als CLAIM erfassen, nicht als Ergebnis.
4. Debug/Release Build und Tests über tack; GCC/Clang Strict-ISO-C89-Profile und Sanitizer sofern unterstützt separat. Native Windows/POSIX-Prüfung mit tatsächlicher Evidenz, keine Emulationsbehauptungen. Kaltstart mit eingefrorenem Kandidaten und sauberem Build-Verzeichnis; unabhängige Tests für kritische Anforderungen ergänzen. Unit-Tests beweisen keine Systemintegration.
5. Test-Ratchet schützt Testinventar/Assertions, Coverage-Ratchet schützt reale produktive Zeilen (src/include, Headerzeilen über TUs deduplizieren). Neue Module einbeziehen; niemals Quellumfang oder Nenner verengen, um PASS zu erzeugen. Pro vergleichbarem Profil Covered/Total, Tool-Version, Optionen, Quellinventar, HWM und Revision; ungerundete Vergleichsrechnung. HWM nur nach Messung und Owner-Abnahme anheben. Windows/Linux getrennt; inkompatible Profile -> BLOCKED. Projektziele zur M0-Abnahme festlegen: Vorschlag 100 % testbare kritische Sicherheits-/Datenintegritätsverträge und langfristig 100 % ausführbare Produktionszeilen in definierten Referenzprofilen; begründete Messgrenzen gesondert bewerten. Kein erfundener Nullwert.
6. Repo-Invarianten: alle Build-/Test-Binaries unter build/, tack-Konfiguration explizit, keine Fremdänderung/Dependency/Scope-Ausweitung, keine nicht autorisierte Mutation von geschützten Tests/Policy, keine private/Secret-Datei im Kandidaten. Ein bloßer git diff beweist keine transienten Effekte; Audit plus Snapshot prüfen.
7. Kandidat mit vollständigem Quellmanifest einfrieren. Weitere Änderungen erzeugen neue Kandidaten-ID (K1, K2 …), keine Überschreibung. cdxu-Zeit und Work-/Wait-/Review-Intervalle getrennt. VERIFIED gilt nur bezogen auf den exakt geprüften Hash; ACCEPTED erfordert separate Owner-Entscheidung; kein automatischer Push/Tag/Release.

### Pflicht-Negativtests für die Gate-Engine

- Modell meldet vollständig PASS, Compiler-Exit != 0 -> REJECTED.
- Unit-Test PASS, Integration FAIL -> REJECTED.
- Fehlender Pflichtcompiler, Coverage nicht gemessen -> BLOCKED.
- 100 % behauptet, Messung unter HWM (auch unterhalb Rundungsgrenze) -> FAIL.
- Neue produktive Quelle nicht im Nenner -> FAIL/BLOCKED bis Messumfang stimmt.
- Kandidatenhash ändert sich nach Gates -> invalidieren/re-run.
- Manipulierter Gate-Output, fehlende Ausführung, Timeout oder Stagnation -> kein PASS.
- Externe Freigabe offen trotz automatisiertem VERIFIED -> kein ACCEPTED.

## EN

**Goal:** the runtime decides from external reproducible evidence, not model prose. Every mandatory requirement has an ID, validation method, expected exit code, expected artifacts and base revision. The model may request completion, never set PASS.

1. Freeze gate definitions before implementation (task, SPEC/ADR, scope, test inventory, compiler profiles, coverage scope, owner approvals). Models cannot edit/skip gates. Gate runner has a separate control boundary; changes to gate/policy need approval before the next run.
2. Record gate ID, candidate/manifest hash, base revision, tool/version, actual command/argv, cwd, start/end, exit code/signal, output hash/redacted evidence, verdict and rationale. Exclude secrets. Tool/process errors are not success. Outputs may be spoofed; rely on trusted direct process/artifact observations and an independent validation environment.
3. PASS, FAIL, SKIP, NOT RUN, BLOCKED are distinct. FAIL and missing mandatory checks block VERIFIED. SKIP only under predefined non-applicability or proven substitute gate, never counted PASS. Preserve model claims as CLAIM, not results.
4. tack Debug/Release build and tests; separate strict GCC/Clang ISO C89 and sanitizers when applicable. Native Windows/POSIX checks require actual evidence, not emulation claims. Cold-run frozen candidates with clean build directories; independent critical requirement tests. Unit tests do not prove system integration.
5. Test ratchet protects inventory/assertions; coverage ratchet protects measured executable production lines (src/include; deduplicate header lines across TUs). Include new modules; never manipulate scope or denominator to achieve PASS. Per comparable profile record covered/total, tool version, flags, source inventory, HWM, revision; compare without rounding. Raise HWM only after measurement and owner acceptance. Windows/Linux separately; incompatible profiles -> BLOCKED. Define targets at M0 acceptance: proposed 100% of testable critical security/data-integrity contracts and long-term 100% executable production line coverage in specified reference profiles; documented measurement boundaries separately reviewed. No fabricated zero baseline.
6. Repo invariants: all build/test binaries under build/, explicit tack config, no unrelated/dependency/scope change, unauthorized mutation of protected tests/policy, or private/secret files in candidate. A git diff alone cannot prove absence of transient effects; check audit and snapshots.
7. Freeze complete source manifest. Any further edit yields a new candidate ID (K1, K2 …), never overwrite. Separate cdxu time, work/wait/review intervals. VERIFIED relates to the exact checked hash; ACCEPTED requires a separate owner decision; no automatic push/tag/release.

### Mandatory negative gate-engine tests

- Model claims all PASS, compiler exit != 0 -> REJECTED.
- Unit test PASS, integration FAIL -> REJECTED.
- Mandatory compiler missing, coverage not measured -> BLOCKED.
- Claimed 100%, measured below HWM (including before rounding) -> FAIL.
- New production source missing from denominator -> FAIL/BLOCKED until scope verified.
- Candidate hash changes after gates -> invalidate/re-run.
- Tampered output, missing execution, timeout or stagnation -> no PASS.
- External review pending despite automated VERIFIED -> not ACCEPTED.
