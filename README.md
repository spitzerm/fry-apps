# fry-apps

Webseiten zu den Apps von fry.de, veröffentlicht über GitHub Pages unter **https://apps.fry.de**.
Je App ein Unterverzeichnis mit Datenschutzerklärung und Support-Seite (Pflicht-URLs für App Store Connect).

```
fry-apps/
├── index.html          Übersicht aller Apps
├── impressum.html      Impressum (für alle Apps)
├── style.css           gemeinsames Aussehen (hell/dunkel)
├── CNAME               eigene Domain apps.fry.de
├── .nojekyll           Seiten unverändert ausliefern (kein Jekyll)
└── count/
    ├── index.html      Kurzvorstellung, Links
    ├── datenschutz.html
    └── support.html
```

## Adressen für App Store Connect

| Feld | URL |
|---|---|
| Datenschutzerklärung | https://apps.fry.de/count/datenschutz |
| Support-URL | https://apps.fry.de/count/support |
| Marketing-URL (optional) | https://apps.fry.de/count/ |

GitHub Pages liefert `datenschutz.html` auch ohne Endung aus. Lokal im Browser (file://) funktionieren die Links ohne Endung nicht, online schon.
