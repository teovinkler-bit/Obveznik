# Dnevnik dela – Obveznik

Datum dela: 13. 12. 2026

- Ustvarjen Angular 21 projekt (SCSS, brez SSR, brez testov).
- Nameščeni Angular Material 21, CDK ter Font Awesome (`@fortawesome/angular-fontawesome` 4, solid ikone).
- Nastavljena tema Material (azure/cyan) in globalni stili (barve, mreže, odzivnost).
- Izdelane skupne komponente: `glava`, `noga`, `naslov-strani`, `info-kartica`, `statistika-kartica`, `znacka-stanja`, `kartica-predmeta`, `kartica-obveznosti`.
- Izdelane strani: `pregled`, `obveznosti`, `predmeti`, `prijava`, `registracija`, `o-aplikaciji`, `kontakt`, `administracija`; usmerjanje v `app.routes.ts`.
- Prvi `ng build` se je zataknil, ker je poskušal vgraditi Google pisave (omrežje blokirano); vgrajevanje pisav izklopljeno v `angular.json` (`optimization.fonts.inline: false`).
- Odpravljeni opozorili o neuporabljenem `FaIconComponent` (Predmeti, Prijava).
- Build uspešen brez napak in opozoril.
- Posnetki zaslona (namizni in mobilni) shranjeni v `docs/posnetki-zaslonov/`.
- Dokumentacija: `README.md`, `docs/NACRT-DELA.md`, `docs/osnutki/OSNUTKI-ZASLONOV.md`.
- Na mobilnih zaslonih (pod 960 px) je navigacija v glavi zamenjana z menijem.
