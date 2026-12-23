<p align="center">
  <img src="docs/readme/hero.svg" width="100%" alt="TheBlackSide243 · Feather / AltStore source">
</p>

<p align="center">
  <img src="docs/readme/ticker.svg" width="100%" alt="Feather · AltStore · Ski Apex · TrackLap · ShadowWear · Quaderno Appunti">
</p>

Le mie app per iPhone in un'unica sorgente · My iPhone apps in one source.

```
https://raw.githubusercontent.com/TheBlackSide243/feather-repo/main/apps.json
```

<a name="italiano"></a>
<p align="center">
  <img src="docs/readme/h-it.svg" width="100%" alt="Italiano">
</p>

**Aggiungerla**: in Feather vai su Fonti → **+** e incolla l'indirizzo qui sopra (in AltStore: Sorgenti → +). Le nuove versioni compaiono da sole.

| App | Cos'è | Codice e release |
|---|---|---|
| **openGym Plus** | Versione non ufficiale di [openGym](https://github.com/DuarteSantos8/openGym) con funzioni in più | [TheBlackSide243/openGym](https://github.com/TheBlackSide243/openGym/releases) (ramo `plus`) |
| **TrackLap** | Cronometro da pista con GPS: giri, intermedi e delta live, ESP32-C6 via Bluetooth | codice privato, `.ipa` nelle [release `tracklap-*`](https://github.com/TheBlackSide243/feather-repo/releases) di questo repo |
| **ShadowWear** | Il tuo armadio sull'iPhone: foto dei capi senza sfondo, colori e tipi riconosciuti, tutto sul telefono | [TheBlackSide243/shadowwear-ios](https://github.com/TheBlackSide243/shadowwear-ios/releases) |
| **Ski Apex** | Il diario delle giornate sugli sci: discese e risalite riconosciute da sole, velocità, dislivello e mappa | [TheBlackSide243/skiapex-ios](https://github.com/TheBlackSide243/skiapex-ios/releases) |
| **MyGarage** | Il garage in tasca: tagliandi, lavori, scadenze e spese dei tuoi veicoli, con i km che mancano al prossimo tagliando | [TheBlackSide243/mygarage-ios](https://github.com/TheBlackSide243/mygarage-ios/releases) |

Questo repo contiene l'elenco e le icone: le `.ipa` stanno nelle release di ogni progetto, tranne quelle delle app con il codice privato (TrackLap), che stanno nelle release di questo repo.

**Una nuova versione**: dopo la release del progetto, `node update.mjs <bundleIdentifier> <versione> <file.ipa>`, poi commit e push di `apps.json`.

**Una nuova app**: aggiungi in `apps.json` un'app con gli stessi campi delle altre (nome, `bundleIdentifier`, sviluppatore, icona in `icons/`, descrizione, sottotitolo, colore, `appPermissions: {}` e almeno una versione), e in `apps.config.json` l'indirizzo di download con `{version}`. `node update.mjs --check` controlla che non ci siano campi in più: Feather sull'iPhone rifiuta la sorgente se ci sono numeri di build, iOS minimo, permessi o categoria.

**Mai rinominare o spostare `apps.json`**: Feather tiene l'indirizzo da cui l'hai aggiunta.

<a name="english"></a>
<p align="center">
  <img src="docs/readme/h-en.svg" width="100%" alt="English">
</p>

**Adding it**: in Feather go to Sources → **+** and paste the address above (in AltStore: Sources → +). New versions show up on their own.

The apps are listed in the table above. This repo holds the list and the icons; the `.ipa` files are in each project's releases, except for apps whose code is private (TrackLap), which are in this repo's releases.

**A new version**: after the project's release, `node update.mjs <bundleIdentifier> <version> <file.ipa>`, then commit and push `apps.json`.

**A new app**: add an app to `apps.json` with the same fields as the others (name, `bundleIdentifier`, developer, an icon in `icons/`, description, subtitle, colour, `appPermissions: {}` and at least one version), and its download address with `{version}` to `apps.config.json`. `node update.mjs --check` checks there are no extra fields: Feather on the iPhone refuses the source with build numbers, minimum iOS, permissions or a category.

**Never rename or move `apps.json`**: Feather keeps the address you added it from.

<p align="center"><img src="docs/readme/footer.svg" width="100%" alt=""></p>

<p align="center">
  <sub>Le altre mie app · More of my apps: <a href="https://github.com/TheBlackSide243"><b>github.com/TheBlackSide243</b></a> · <a href="https://link.tbsgaming.win">link.tbsgaming.win</a></sub>
</p>
