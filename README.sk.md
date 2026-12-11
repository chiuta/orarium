# ORARIUM

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzia:** 2.3.4 · **Posledná aktualizácia:** 2026-11-22

**Stav:** stabilná · **Offline:** úplne (funguje z `file://`; odkazy „↗ TerRa“ a „↗ Bolta“ otvoria iné online aplikácie, len ak na ne kliknete)

**Živá aplikácia:** [https://chiuta.github.io/orarium/](https://chiuta.github.io/orarium/)

**Čas na každom svete**

**Krátka karta:** Čas na každom svete: jedna štandardná sekunda, dva vzorce a štyri hodiny pre Mesiac, Mars a celú Slnečnú sústavu. Jeden súbor, offline, bez účtu.

Jazyky rozhrania: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**.

## Podrobný opis

ORARIUM je jednosúborová offline webová aplikácia (`index.html`, bez servera, bez účtu, bez sledovania), ktorá navrhuje jeden jednotný spôsob určovania času na Mesiaci, Marse, všetkých planétach, trpasličích planétach, asteroidoch, kométach a mesiacoch Slnečnej sústavy. Inšpirovala ju diskusia o lunárnom čase (rozdiel chodu hodín ≈56 µs/deň, rezolúcia CGPM o lunárnej referenčnej časovej stupnici a otvorené otázky o „nulovej výške“ a sieťach hodín).

## Myšlienka: štyri hodiny, dva vzorce

| Hodiny | Na čo odpovedajú |
|---|---|
| **Štandardné hodiny** | Ako rýchlo tam bežia atómové hodiny? Sekunda SI, vlastný čas na referenčnej ekvipotenciálnej ploche telesa („miestny povrchový čas“, TLS), s rýchlosťou chodu ρ vzhľadom na Zem. |
| **Rytmické hodiny** | Miestny slnečný deň rozdelený na 24 miestnych hodín po *P*<sub>sol</sub>/24 sekundách SI, takže poludnie je 12:00 na každom svete. |
| **Fázové hodiny** | Aká je skutočná miestna hodina? Z orientácie IAU + keplerovskej efemeridy (planéty), strednej elongácie (Mesiac), MSD/MTC (Mars). Inde je rytmus presný a počiatok sa určuje konvenciou. |
| **Mostové hodiny** | Každá správa nesie (TLS, UTC, ρ); príjemca odpočíta svetelný čas a použije ρ. |

```
ρ = (Φ⊕ − Φ_b) / c²          Φ = 3·GM☉/2a☉ + 3·GM_p/2a_s + GM_b/R + ½ω²R²
P_sol = 1 / | 1/P_sid ∓ 1/P_year |
```

## Čo je v aplikácii

- **Teraz** — miestny čas naživo na 45 telesách (planéty, 22 mesiacov, trpasličie planéty, asteroidy, kométa, aerostat na Venuši), s rýchlosťou chodu hodín ρ, dĺžkou dňa, **vzdialenosťou od Zeme naživo** (km, mi, AU, svetelné sekundy/minúty/hodiny/roky, lunárne vzdialenosti) a **časom obojsmernej komunikácie**.
- **Karty telies** — fyzikálne veličiny v niekoľkých jednotkách, rozklad rýchlosti chodu hodín, vyriešené príklady, kalkulačka výšky, ukotvenie počiatku hodín pre telesá bez uznaného počiatku a posúdenie vhodnosti na kolonizáciu.
- **Metóda** — štyri hodiny, vzorce, prepočet lunárnych +56 µs/deň naživo, odpovede na otvorené otázky, úprimné obmedzenia.
- **Prevodník** — „koľko je tam hodín, keď je tu …?“ pre ľubovoľné teleso a dĺžku, s ľubovoľným pozemským časovým pásmom (medzery/prekrytia pri letnom čase sú označené).
- **Kolónie** — orientačné poradie kandidátov na kolonizáciu s váhami podľa používateľa (7 faktorov, prah životne dôležitého faktora).
- **Mapy** — schematické mapy optimálnych zón kolonizácie pre každé teleso s terminátorom deň/noc, miestnym časom v porovnaní s pozemskými referenčnými hodinami a najbližším miestnym poludním.
- **Komunikácia** — kedy je na každom telese miestna polnoc (vo vašom referenčnom čase a v UTC) a prenosové okno Zem–teleso (zvolená pozemná stanica, zvolený bod na telese, so započítaním svetelného času), ako aj obdobia slnečnej konjunkcie, keď je spojenie prerušené.
- **Komunikácia medzi telesami** — pre ľubovoľnú dvojicu telies (nielen so Zemou): komunikačné okno, v ktorom každé vidí druhé nad horizontom, svetelný čas a obdobia slnečnej konjunkcie; navyše každé teleso teraz zobrazuje aj svoje miestne poludnie (12:00).
- **Odkaz na TerRa** — tlačidlá „↗ TerRa“ pri každej vypočítanej polnoci / poludní a v karte telesa: otvoria [TerRa](https://chiuta.github.io/TerRa/) v danom okamihu, s 3D globusom pre Zem alebo oblohou videnou zo zvoleného telesa (jedinečný odkaz). Odkaz pokrýva všetkých 44 telies (vrátane Phobosu, Charonu, Ceres, Eris, Bennu atď.) a aj komunikačné okno dvojice má odkaz „↗ TerRa“ pre každý koniec.
- **Jedinečný odkaz a obojsmerné prepojenie s TerRa** — tlačidlo „🔗 Jedinečný odkaz“ skopíruje aktuálne zobrazenie (kartu, teleso, pevný okamih, stanicu, dvojicu telies, slnečný prah); [TerRa](https://chiuta.github.io/TerRa/) otvorí teleso, čas a prenosové okno z vašej polohy tu.
- **Bolta a .ics** — „↗ Bolta“ otvorí offline planetárium [Bolta](https://chiuta.github.io/apps/Bolta/) pre zvolenú stanicu (v pevnom okamihu alebo naživo); pre ľubovoľné dve telesá „📅 Export windows as .ics“ stiahne najbližšie komunikačné okná a prerušenie spôsobené slnečnou konjunkciou ako kalendár RFC 5545 (UTC), ktorý sa dá importovať do Orar alebo do ľubovoľného kalendára. Odkazy „Now“ na TerRa už čas nezmrazujú.
- **Plánovač stretnutí (2.0)** — pre ľubovoľnú dvojicu telies (napr. Zem–Mars): intervaly, v ktorých sa stretnutie zvolenej dĺžky zmestí do miestneho pracovného času na oboch koncoch, pri otvorenom spojení (bez slnečnej konjunkcie) a so zohľadnením oneskorenia signálu (jedným smerom aj tam a späť); zobrazuje miestny čas každého konca pri odchode a pri príchode. Orientačné, nie pre skutočné operácie.
- **Scenáre** — konkrétne príklady (miesto Apolla 11, Jezero, Titan, Bennu, Venuša, Merkúr, Pluto–Charon, tabuľka času tam a späť).
- **Pozemské referenčné hodiny** — UTC alebo ľubovoľné časové pásmo IANA (napr. Bukurešť), používané všade.

## Úprimné obmedzenia

Výpočet je prvého rádu (Slnko + materská planéta + povrch + rotácia, obežné dráhy v priemere kruhové). Pre Mars dáva ≈488 µs/deň, zatiaľ čo úplné modely v literatúre dávajú ≈477 µs/deň, s periodickými odchýlkami stoviek µs spôsobenými excentricitou. „Skutočné“ časy používajú stredné orientácie IAU (bez librácií) a zjednodušené keplerovské efemeridy. Overené voči vzorcu Mars24 a astronomickej knižnici astronomy-engine: slnečný čas na Marse sa odchyľuje najviac o ≈0,5 min v rokoch 1900–2100 (menej ako 1 min v rokoch 1800–2200, ≈5 min v rokoch 1000–3000); svetelný čas je presný na ≈0,5 % v rokoch 1900–2200 (až ≈2 % smerom k roku 3000); výšky staníc na Zemi sa líšia najviac o ≈0,04° pre Mars a Venušu a ≈0,3° pre Jupiter, Saturn a Mesiac (2020–2100). TT − UTC = 32,184 s + (TAI − UTC): od roku 1972 sa používa tabuľka priestupných sekúnd (69,184 s od roku 2017, za predpokladu, že už nepribudnú ďalšie), pred rokom 1972 ΔT podľa Espenaka–Meeusa. Mapy sú schematické. Index kolonizácie je orientačný, nie vedecké hodnotenie. Pre skutočnú navigáciu sa používajú úplné numerické efemeridy.

## Použitie

Otvorte `index.html` v ľubovoľnom modernom prehliadači (funguje z `file://`) alebo ho zverejnite cez GitHub Pages (pracovný postup je súčasťou: **Settings → Pages → Source: GitHub Actions**).

## Vývoj

`index.html` sa generuje zo `src/template.html` (jadro + používateľské rozhranie, zdrojové reťazce v rumunčine) a slovníkov prekladov v `src/i18n/`.

```bash
python3 tools/validate.py     # translations: same keys, {n} placeholders and HTML tags as the source
python3 tools/build.py        # regenerates index.html (step 1 of 2; on its own it drops the fff-info block)
node ../chiuta.github.io/fff-kit/build.mjs info . --slug orarium   # step 2: rewrites fff-info / data-fff-hash in index.html and app.json (sha256, size); needs the fff-kit from chiuta.github.io
npm install && npm test       # jsdom walk-through of every screen/body (per language), reports missing keys/errors/NaN
node tests/regression.test.mjs   # regression tests: dates/years, ICS, PWA/service worker, unique link
node tools/exercise.js index.html fr   # one language only
```

**Preklady.** V kóde je každý reťazec viditeľný používateľovi zapísaný ako `T('rumunský zdrojový text', …args)`; `src/i18n/keys.json` uvádza všetky kľúče a `tr_<lang>.json` obsahuje preklad každého kľúča. Ak chcete pridať jazyk: pridajte jeho záznam do `LANGS` a `UNITS` v `src/template.html`, vytvorte `tr_<lang>.json` s rovnakými kľúčmi, spustite `validate.py` a `build.py`. Opravy existujúcich prekladov sú veľmi vítané. Tento README je dostupný aj v každom jazyku rozhrania (`README.<lang>.md`); `README.md` (angličtina) je referenčná verzia.

## Zdroje a poďakovania

- Článok, ktorý projekt podnietil: „[What time is it on the Moon…](https://www.stiripesurse.ro/cat-este-ceasul-pe-luna_3928805)“ (v rumunčine; AFP/Agerpres, stiripesurse.ro, 18.10.2026).
- Orientácie pólov a nultých poludníkov: IAU WGCCRE 2009. Stredné keplerovské elementy: JPL (Standish). Marsovský čas MSD/MTC: Allison & McEwen. Rady lunárnych vzdialeností: J. Meeus, *Astronomical Algorithms*.
- Fyzikálne hodnoty sú bežné literárne hodnoty, zaokrúhlené. Údaje o kolonizácii sú kvalitatívne a orientačné.

## Zoznam zmien

### 2.3.3 — 2026-11-18

Adversariálny porovnávací audit (voči astronomy-engine a vzorcu Mars24, diferenciálne testy, prechod vo všetkých 8 jazykoch) a opravy:
- Výšky staníc teraz zahŕňajú precesiu rovnodenností (boli posunuté o 0,3–1,5°; teraz ≲ 0,04° pre Mars a Venušu, ≲ 0,3° pre Jupiter, Saturn a Mesiac).
- TT − UTC: tabuľka priestupných sekúnd od roku 1972 a ΔT (Espenak–Meeus) pred ním, namiesto konštantných 69,184 s pre každý dátum.
- Roky 1–99 sa potichu počítali ako 1901–1999 a dátumy mimo podporovaného rozsahu (rok 275760 a neskôr) vyvolávali výnimku; obe sú teraz ošetrené a prevodník hlási „Zvolený dátum je mimo podporovaného rozsahu.“
- Súbory .ics: `PRODID` obsahuje verziu (ORARIUM 2.3.3).
- Čísla v jedinečnom odkaze sa zapisujú ako obyčajné desatinné čísla, aby sa dali načítať späť (exponenciálny zápis sa strácal).
- PWA: CSP stránky nepovoľovalo webový manifest, service worker ani ikony, takže aplikáciu nebolo možné nainštalovať ani používať offline; opravené (`manifest-src`, `worker-src 'self'`, `img-src 'self'`) a pokryté testom, ktorý poskytuje aplikáciu cez HTTP a registruje service worker.
- „Úprimné obmedzenia“ teraz uvádzajú nameranú presnosť.
- Nový regresný test `tests/regression.test.mjs` (51 kontrol; na 2.3.2 zlyháva).

Staršie verzie: [`CHANGELOG.md`](CHANGELOG.md).

## Licencia

[MIT](LICENSE) © 2026 Alexandru-Ionuț Chiuță (Alexio).
