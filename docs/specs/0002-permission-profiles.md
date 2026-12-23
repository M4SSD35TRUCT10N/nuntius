# SPEC 0002 — Persistent Permission Profiles / Persistente Berechtigungsprofile

Status: DRAFT · M0 · NUN-4711

## DE

Ziel: Ein Owner kann ein bewusst autorisiertes BA-C89-Profil mehrfach in verschiedenen **explizit registrierten** Projekten nutzen, ohne Routinefreigaben pro Session zu wiederholen. Keine globale automatische Vertrauensübernahme aus „immer erlauben“. Profil, Projektbindung und Session-Entscheidung sind getrennt.

- Profil: versionierte ID/Revision, typed actions/resources/effects, erlaubte Roots/Toolidentitäten, optionale Limits; keine Secrets, keine freie Shell als Standard. Projektregistrierung bindet kanonischen Checkout und Profilversion; keine automatische Übertragung auf fremde Worktrees. Session-Ausnahme ist zeitlich/aktional begrenzt und kann keine übergeordnete deny-Regel oder Owner-Sicherheitsgrenze aufheben.
- Entscheidungsreihenfolge: harte Sicherheitsregeln/deny > explizite Konflikte/ungültige Konfiguration (deny) > passende autorisierte Regeln mit engstem Scope > ASK bzw. DENY für unbekannte Aktion. Keine Modellentscheidung oder Toolausgabe als Freigabe. Regelpriorität und Pfadmatching vor Implementierung per ADR präzisieren.
- Approvals: once / session / project-profile nur mit Owner-Bestätigung und konkreter Auswirkung. Speichern/Erweitern eines dauerhaften Profils ist eigene Freigabe. Externe Writes, Push/Release, Installationen, echte Provider-/Kostenaktion, Secret-Zugriff und Änderungen an Policy/Gates benötigen gesonderte autorisierte Grenzen.
- Persistenz: sichere Dateirechte/Integrität, atomare Speicherung, Versionierung, Widerruf, Audit mit alter/neuer Policy-Version und Entscheidungsgrund. Policy-Änderung invalidiert aktive Leases, laufende Prozesse müssen kontrolliert beendet/neu bewertet werden; bereits eingetretene Effekte können nicht rückgängig garantiert werden. Fehler, veraltete oder beschädigte Policy -> fail closed.
- Beispiel (logischer Entwurf, kein existierendes Dateiformat):

```ini
[profile:ba-c89]
file.read.project = allow
file.write.project = allow
file.write.external = ask
tool.tack.build = allow
tool.tack.test = allow
git.commit = ask
git.push = ask
network = ask
secrets.access = deny
```

Das Profil würde nur in ausdrücklich gebundenen Projektroots gelten. Builds führen darin fremden Code aus und sind nicht automatisch isoliert; vertrauenswürdiger Checkout und Prozessrechte müssen separat kontrolliert werden. Profile nicht in eine undifferenzierte Shell-Whitelist umwandeln.

Akzeptanz: Neustart erhält exakt erlaubte Rechte; zweites registriertes Projekt nutzt Profil nur innerhalb seines Roots; unregistriertes Projekt, Traversal/UNC/Symlink, Modell-Policy-Änderung, widerrufene Lease, unbekannte Aktion und korrupte Datei verweigern Zugriff/fordern erforderliche Freigabe; kein übergeordnetes deny überschreibbar. Windows/POSIX-Negativtests. Export/Import nur mit expliziter Prüfung, kein Secret-Transfer.

## EN

Goal: owner can reuse a deliberately authorized BA-C89 profile across **explicitly registered** projects without repeating routine approvals each session. No global automatic transfer of trust from “always allow.” Distinguish profile, project binding and session decision.

- Profile: versioned ID/revision, typed actions/resources/effects, authorized roots/tool identities, optional limits; no secrets or arbitrary shell by default. Project registration binds canonical checkout and profile version; no automatic transfer to unrelated worktrees. Session exceptions are time/action bounded and cannot override higher-level denies or owner safety boundaries.
- Decision order: hard safety rules/deny > conflicts/invalid configuration (deny) > matching authorized rules at narrowest scope > ASK/DENY unknown action. No model or tool-output approval. Specify precedence/path matching in ADR before implementation.
- Approvals: once / session / project-profile require owner confirmation and specific effect. Saving/widening durable permissions is a separate approval. External writes, push/release, installs, real provider/cost actions, secret access and policy/gate changes need separately authorized bounds.
- Persistence: appropriate file permissions/integrity, atomic writes, versioning, revocation, audit old/new policy revision and rationale. Policy changes invalidate active leases; cancel/reassess running processes safely, cannot guarantee undo of effects already made. Error, stale or corrupt policy -> fail closed.
- The example above is a logical draft, not an implemented file format. It applies only to explicitly bound project roots. Builds run code and are not intrinsically isolated; trusted checkout and subprocess permissions are separately controlled. Do not convert profiles to undifferentiated shell allowlists.

Acceptance: after restart, preserve exactly authorized privileges; a second registered project uses profile only within its root; unregistered project, traversal/UNC/symlink, model policy mutation, revoked lease, unknown action and corrupt file deny or request required approval; higher-level deny cannot be overridden. Windows/POSIX negative tests. Explicitly review imports/exports, no secret transfer.
