# renovate-config

Gemeinsame [Renovate](https://docs.renovatebot.com/)-Regeln für alle Repos der Organisation `mitwachsen-spiele`.

Einbinden in der `renovate.json` eines Repos:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>mitwachsen-spiele/renovate-config"]
}
```

Regeln, die nur ein Repo betreffen (etwa eine Obergrenze für TypeScript), stehen dort zusätzlich in `packageRules`.

Kleine Updates (minor, patch, digest, Lockfile) werden nach 3 Tagen Wartezeit automatisch gemergt, sobald die Pflicht-Checks grün sind (Label `automerge`). Major-Updates bekommen das Label `manuell prüfen`. Beide Labels muss es in jedem Repo geben.
