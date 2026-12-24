# Repository and Build Profile / Repository- und Buildprofil

## DE

M0 enthält noch keine Builddefinition und ist nicht kompilierbar. Der spätere Aufbau (nicht implementiert) folgt:

```text
AGENTS.md           # canonical agent contract
README.md           # root entry
tack.ini            # add only on M1 approval
docs/
  agents/           # state, backlog, task
  adr/              # decisions
  specs/            # technical contracts
  guides/           # manuals
  milestones/       # acceptance by milestone
  research/         # reviewed, sanitized summaries
include/            # public/internal guarded headers as designed
src/                # core, platform, adapters, CLI separated
tests/              # *_test.c and synthetic fixtures
coverage/           # accepted measured ratchet and inventory
templates/          # authorized, verified doc templates
build/              # generated, ignored; all binaries/logs/test artifacts
docs/history/       # private, ignored — never included in public archive
```

Ab M1: `tack --config .\tack.ini build debug`, `test debug`, `build release`, `test release` (POSIX `./tack.ini`). Genaue Coverage-/Strict-/Release-Targets erst im realen tack.ini definieren und validieren. Flags nur in INI, kein zweiter Buildtreiber, keine Direktkompilierung als Workaround; fehlende tack-Fähigkeiten separat erfassen. Windows- und POSIX-Pfade mit Leerzeichen, Unicode/Long-Path-Grenzen, Symlinks/Junctions bewusst behandeln; niemals globale Slash-Ersetzung. Build-/Testoutput ausschließlich in build/. Compiler-/Testsuite- und Scheduler-Parallelität unterscheiden.

Vor Implementierung: Templatepaket versionieren/prüfen, keine privaten Quellen kopieren, Lizenz/Dependency- und Plattformmatrix festlegen. Vollständiges reproduzierbares Source-ZIP mit SHA-256 und Gate-Report bei akzeptiertem Kandidaten; Raw Logs privat. Kein Code-Test oder Release für M0 behaupten.

## EN

M0 contains no build definition and cannot be compiled. The proposed future layout is shown above.

From M1: `tack --config .\tack.ini build debug`, `test debug`, `build release`, `test release` (POSIX `./tack.ini`). Define and validate exact coverage/strict/release targets in the actual tack.ini first. Flags in INI only, no second build driver or direct compiler workaround; track missing tack capabilities separately. Handle paths with spaces, Unicode/long-path limitations, symlinks/junctions under Windows and POSIX explicitly; never globally replace slashes. All build/test output under build/. Distinguish compiler parallelism from test suite and scheduler parallelism.

Before implementation: version/verify template package, don't copy private sources, decide license/dependency/platform matrix. Complete reproducible source ZIP with SHA-256 and gate report for accepted candidate; raw logs private. No claimed code test or release for M0.
