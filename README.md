# Obveznik – upravljanje šolskih obveznosti

Čelni del (frontend) spletne aplikacije v Angularju 21 za pregled šolskih obveznosti, predmetov in rokov. Projekt je izdelan kot projektna naloga *Načrtovanje spletne aplikacije in izdelava komponentno zasnovanega čelnega dela*. Zaledje, prava prijava in podatkovna baza **še niso implementirani**, so pa načrtovani spodaj.

## Problem
Dijaki imajo več predmetov hkrati, roki za domače naloge, teste in projekte pa so razpršeni po zvezkih, e-učilnicah in sporočilih. Obveznik jih zbere v enem pregledu, ki kaže, kaj je nujno, kaj je v delu in kaj je opravljeno.

## Ciljna skupina
Dijaki srednjih šol (uporabniki) in šolski administratorji ali učitelji (upravljanje predmetov in uporabnikov).

## Načrtovane funkcionalnosti
1. **Upravljanje obveznosti**: dodajanje, urejanje, zaključevanje nalog, testov in projektov.
2. **Filtriranje in iskanje** po predmetu, stanju in roku.
3. **Opomniki** pred iztekom roka.
4. **Pregled napredka** (nadzorna plošča s statistiko).
5. **Administracija** uporabnikov in predmetov.
6. Registracija, prijava in odjava.

## Uporabniške vloge in pravice
| Vloga | Pravice |
|---|---|
| Uporabnik (dijak) | Upravlja lastne obveznosti, pregleduje predmete, ureja svoj profil |
| Administrator | Vse pravice uporabnika + upravljanje uporabnikov in predmetov, pregled poročil |

## Podatkovni model (načrt)
- **Uporabnik**: id, ime, priimek, e-pošta, zgostitev gesla, vloga
- **Predmet**: id, ime, učitelj, barva
- **Obveznost**: id, naslov, opis, vrsta (naloga/test/projekt), rok, stanje (načrtovano/v delu/nujno/opravljeno), id_uporabnika, id_predmeta

Povezave: uporabnik 1 : N obveznost, predmet 1 : N obveznost.

## Strani (prikazi)
Pregled · Obveznosti · Predmeti · Prijava · Registracija · O aplikaciji · Kontakt · Administracija

## Angular komponente

Vse komponente so samostojne (standalone) in v `src/app/`.

### Skupne (večkratno uporabne) – `skupno/`
| Komponenta | Opis | Kje je uporabljena |
|---|---|---|
| `glava` | Orodna vrstica z navigacijo in menijem uporabnika | `app` (vse strani) |
| `noga` | Noga s povezavami in stikom | `app` (vse strani) |
| `naslov-strani` | Naslov z ikono in podnaslovom (vhodi: naslov, podnaslov, ikona) | 6 strani |
| `info-kartica` | Kartica z ikono, naslovom in besedilom | Pregled, Predmeti, O aplikaciji, Kontakt |
| `statistika-kartica` | Številka z oznako in ikono | Pregled, Administracija |
| `znacka-stanja` | Barvna značka stanja | `kartica-obveznosti`, Administracija |
| `kartica-predmeta` | Kartica predmeta z oceno | Pregled, Predmeti |
| `kartica-obveznosti` | Vrstica obveznosti z rokom in značko | Pregled, Obveznosti |

### Strani – `strani/`
`pregled`, `obveznosti`, `predmeti`, `prijava`, `registracija`, `o-aplikaciji`, `kontakt`, `administracija`.

Skupaj: 8 skupnih komponent + 8 strani + korenska `app` = 17 komponent. Komponente sprejemajo podatke prek `input()`, zato so ponovno uporabljene z različno vsebino. V predlogah se ne uporablja `*ngIf`, `*ngFor`, `@if` ali `@for` (vsebina je statična).

## Uporabljene tehnologije
- Angular 21 (standalone komponente, SCSS)
- Angular Material 21: `mat-toolbar`, `mat-button`, `mat-menu`, `mat-card`, `mat-form-field` + `matInput`, `mat-select`, `mat-tab-group`, `mat-checkbox`
- Font Awesome (`@fortawesome/angular-fontawesome` 4, `free-solid-svg-icons`): ikone uvožene v TypeScriptu in prikazane z `<fa-icon>`
- Pisava Plus Jakarta Sans (Google Fonts)

## Namestitev in zagon
Potrebuješ Node.js 20+ (priporočeno 22).

```bash
npm install
npm start          # http://localhost:4200
npm run build      # izdelava v dist/
```

## Tedenski dnevnik napredka
Glej tudi `DNEVNIK-DELA.md` in `docs/NACRT-DELA.md`.

| Teden | Načrtovano | Izdelano | Težave | Sledi |
|---|---|---|---|---|
| 1 | Ideja, funkcionalnosti, vloge, podatkovni model, osnutki, seznam komponent, Angular projekt, README | Vse naštete točke (`docs/osnutki/`, `docs/NACRT-DELA.md`) | Izbira ideje | Komponente |
| 2 | Komponente z Angular CLI, glava, noga, osnovna postavitev (brez `@if`/`@for`) | Struktura komponent in usmerjanje | – | Razširitev UI |
| 3 | Obrazci, statični prikazi, kartice, odzivnost | Prijava, registracija, obrazec za obveznost, kartice | – | Ponovna uporaba |
| 4 | Odprava podvajanja, skupne komponente | 8 skupnih komponent z `input()` | – | Knjižnice |
| 5 | Angular Material in Font Awesome | 8 vrst Material komponent, ikone prek TypeScripta | Različica FA za Angular 21 (4.x) | Zaključek |
| 6 | Preverjanje, posnetki, README | Build brez napak, posnetki v `docs/posnetki-zaslonov/` | Pisave iz Googla se pri gradnji niso mogle vgraditi (izklopljeno v `angular.json`) | Zaledje |

## Še neimplementirano in nadaljnji razvoj
1. Node.js strežnik in REST API (obveznosti, predmeti, uporabniki)
2. Podatkovna baza (npr. PostgreSQL) po zgornjem modelu
3. Prava registracija, prijava, odjava (JWT), zgostitev gesel
4. Avtorizacija po vlogah (varovalke poti za administracijo)
5. Dinamični prikazi (`@for`, `@if`), obrazci z validacijo, filtriranje in iskanje
6. Opomniki po e-pošti

## Oddaja
Posnetki zaslona: `docs/posnetki-zaslonov/`. Osnutki zaslonov: `docs/osnutki/`. Načrt dela: `docs/NACRT-DELA.md` (po potrebi ga prenesi v Trello ali GitHub Projects in dodaj posnetek zaslona).
