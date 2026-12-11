# ORARIUM

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versioni:** 2.3.4 · **Përditësimi i fundit:** 22 nëntor 2026

**Statusi:** i qëndrueshëm · **Offline:** plotësisht (punon nga `file://`; lidhjet “↗ TerRa” dhe “↗ Bolta” hapin aplikacione të tjera online vetëm nëse klikoni mbi to)

**Aplikacioni live:** [https://chiuta.github.io/orarium/](https://chiuta.github.io/orarium/)

**Koha në çdo botë**

**Kartë e shkurtër:** Koha në çdo botë: një sekondë standarde, dy formula dhe katër orë për Hënën, Marsin dhe gjithë Sistemin Diellor. Një skedar i vetëm, offline, pa llogari.

Gjuhët e ndërfaqes: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**.

## Përshkrim i hollësishëm

ORARIUM është një aplikacion web me një skedar të vetëm, offline (`index.html`, pa server, pa llogari, pa gjurmim), që propozon një mënyrë të vetme e koherente për të treguar kohën në Hënë, Mars, të gjithë planetët, planetët xhuxhë, asteroidët, kometat dhe hënat e Sistemit Diellor. U frymëzua nga debati mbi kohën hënore (një zhvendosje ore ≈56 µs/ditë, rezoluta e CGPM-së mbi një shkallë referuese kohe hënore, dhe pyetjet e hapura mbi “lartësinë zero” dhe rrjetet e orëve).

## Ideja: katër orë, dy formula

| Ora | Çfarë përgjigjet |
|---|---|
| **Ora standarde** | Sa shpejt ecën atje një orë atomike? Sekonda SI, koha vetjake mbi sipërfaqen ekuipotenciale referuese të trupit (“Koha lokale e sipërfaqes”, TLS), me një ritëm ρ në raport me Tokën. |
| **Ora e ritmit** | Dita diellore lokale e ndarë në 24 orë lokale prej *P*<sub>sol</sub>/24 sekondash SI, kështu që mesdita është ora 12:00 në çdo botë. |
| **Ora e fazës** | Cila është ora e vërtetë lokale? Nga orientimi i IAU + një efemeridë kepleriane (planetët), elongacioni mesatar (Hëna), MSD/MTC (Marsi). Gjetkë ritmi është i saktë dhe origjina caktohet me konvencion. |
| **Ora urë** | Çdo mesazh bart (TLS, UTC, ρ); marrësi zbret kohën e dritës dhe zbaton ρ. |

```
ρ = (Φ⊕ − Φ_b) / c²          Φ = 3·GM☉/2a☉ + 3·GM_p/2a_s + GM_b/R + ½ω²R²
P_sol = 1 / | 1/P_sid ∓ 1/P_year |
```

## Çfarë ka në aplikacion

- **Tani** — koha lokale live në 45 trupa (planetë, 22 hëna, planetë xhuxhë, asteroidë, një kometë, një aerostat i Venusit), me ritmin e orës ρ, gjatësinë e ditës, **largësinë live nga Toka** (km, mi, AU, sekonda/minuta/orë/vite dritë, largësi hënore) dhe **kohën e komunikimit vajtje-ardhje**.
- **Fletët e trupave** — madhësi fizike në disa njësi, zbërthimi i ritmit të orës, shembuj të zgjidhur, një llogaritës lartësie, ankorimi i origjinës së orës për trupat që nuk kanë një të pranuar, dhe një vlerësim kolonizimi.
- **Metoda** — katër orët, formulat, një rillogaritje live e +56 µs/ditë të Hënës, përgjigje për pyetjet e hapura, kufijtë e ndershëm.
- **Konvertuesi** — “sa është ora atje kur është … këtu?” për çdo trup dhe gjatësi gjeografike, me çdo zonë kohore të Tokës (boshllëqet/mbivendosjet e orës verore shënohen).
- **Kolonitë** — një renditje orientuese e kandidatëve për kolonizim, me pesha të caktuara nga përdoruesi (7 faktorë, portë e faktorit jetik).
- **Hartat** — harta skematike të zonave optimale të kolonizimit për çdo trup, me terminatorin ditë/natë, kohën lokale kundrejt orës referuese të Tokës dhe mesditën e ardhshme lokale.
- **Komunikimet** — kur është mesnata lokale në çdo trup (në kohën tuaj referuese dhe në UTC) dhe dritarja e transmetimit Tokë–trup (stacioni tokësor i zgjedhur, pika e zgjedhur në trup, me kohën e dritës të përfshirë), plus periudhat e konjuksionit diellor kur lidhja ndërpritet.
- **Komunikimi mes trupave** — për çdo çift trupash (jo vetëm me Tokën): dritarja e komunikimit në të cilën secili e sheh tjetrin mbi horizont, koha e dritës dhe periudhat e konjuksionit diellor; përveç kësaj, tani çdo trup tregon edhe mesditën e tij lokale (12:00).
- **Lidhja me TerRa** — butonat “↗ TerRa” në çdo mesnatë / mesditë të llogaritur dhe në fletën e trupit: ato hapin [TerRa](https://chiuta.github.io/TerRa/) në atë çast, me globin 3D për Tokën ose qiellin e parë nga trupi i zgjedhur (lidhje e veçantë). Lidhja mbulon të 44 trupat (përfshirë Phobosin, Charonin, Ceresin, Erisin, Bennu-n etj.), dhe dritarja e komunikimit të çiftit ka gjithashtu një lidhje “↗ TerRa” për secilin skaj.
- **Lidhja e veçantë dhe lidhja dydrejtimëshe me TerRa** — butoni “🔗 Lidhja e veçantë” kopjon pamjen aktuale (skeda, trupi, çasti i fiksuar, stacioni, çifti i trupave, pragu diellor); [TerRa](https://chiuta.github.io/TerRa/) hap këtu trupin, kohën dhe dritaren e transmetimit nga vendndodhja juaj.
- **Bolta dhe .ics** — “↗ Bolta” hap planetariumin offline [Bolta](https://chiuta.github.io/apps/Bolta/) për stacionin e zgjedhur (në çastin e fiksuar, ose live); për çdo dy trupa, “📅 Eksporto dritaret si .ics” shkarkon dritaret e ardhshme të komunikimit dhe ndërprerjen nga konjuksioni diellor si kalendar RFC 5545 (UTC) që importohet në Orar ose në çdo kalendar. Lidhjet “Tani” drejt TerRa-s nuk e ngrijnë më kohën.
- **Planifikuesi i takimeve (2.0)** — për çdo çift trupash (p.sh. Toka–Marsi): hapësirat kohore në të cilat një takim me kohëzgjatjen e zgjedhur futet brenda orarit lokal të punës në të dy skajet, me lidhjen të hapur (pa konjuksion diellor) dhe me vonesën e sinjalit (njëdrejtimëshe dhe vajtje-ardhje) të përfshirë; tregon kohën lokale të secilit skaj në nisje dhe në mbërritje. Orientuese, jo për operacione reale.
- **Skenarët** — shembuj konkretë (vendi i Apollo 11, Jezero, Titani, Bennu, Venusi, Merkuri, Plutoni–Charon, tabela vajtje-ardhje).
- **Ora referuese e Tokës** — UTC ose çdo zonë kohore IANA (p.sh. Bukureshti), e përdorur kudo.

## Kufijtë e ndershëm

Llogaritja është e rendit të parë (Dielli + planeti mëmë + sipërfaqja + rrotullimi, orbitat mesatarisht rrethore). Për Marsin jep ≈488 µs/ditë, ndërsa modelet e plota në literaturë japin ≈477 µs/ditë, me ndryshime periodike prej qindra µs për shkak të ekscentricitetit. Kohët “reale” përdorin orientime mesatare të IAU (pa librime) dhe efemerida kepleriane të thjeshtuara. Kontrolluar me formulën Mars24 dhe bibliotekën astronomike astronomy-engine: koha diellore në Mars devijon më së shumti ≈0,5 min në 1900–2100 (nën 1 min në 1800–2200, ≈5 min në vitet 1000–3000); koha e dritës është e saktë deri në ≈0,5% në 1900–2200 (deri në ≈2% drejt vitit 3000); lartësitë e stacioneve në Tokë ndryshojnë më së shumti ≈0,04° për Marsin dhe Venusin dhe ≈0,3° për Jupiterin, Saturnin dhe Hënën (2020–2100). TT − UTC = 32,184 s + (TAI − UTC): nga 1972 përdoret tabela e sekondave të brishta (69,184 s që nga 2017, duke supozuar se nuk vijnë të tjera), para 1972 ΔT sipas Espenak–Meeus. Hartat janë skematike. Treguesi i kolonizimit është orientues, jo vlerësim shkencor. Për navigim real përdoren efemeridat e plota numerike.

## Përdorimi

Hapni `index.html` në çdo shfletues modern (punon nga `file://`), ose publikojeni me GitHub Pages (përfshihet një workflow: **Settings → Pages → Source: GitHub Actions**).

## Zhvillimi

`index.html` gjenerohet nga `src/template.html` (motori + UI, vargje burimore në rumanisht) dhe fjalorët e përkthimit në `src/i18n/`.

```bash
python3 tools/validate.py     # translations: same keys, {n} placeholders and HTML tags as the source
python3 tools/build.py        # regenerates index.html (step 1 of 2; on its own it drops the fff-info block)
node ../chiuta.github.io/fff-kit/build.mjs info . --slug orarium   # step 2: rewrites fff-info / data-fff-hash in index.html and app.json (sha256, size); needs the fff-kit from chiuta.github.io
npm install && npm test       # jsdom walk-through of every screen/body (per language), reports missing keys/errors/NaN
node tests/regression.test.mjs   # regression tests: dates/years, ICS, PWA/service worker, unique link
node tools/exercise.js index.html fr   # one language only
```

**Përkthimet.** Në kod, çdo varg i dukshëm për përdoruesin është `T('romanian source text', …args)`; `src/i18n/keys.json` rendit të gjithë çelësat dhe `tr_<lang>.json` mban përkthimin e secilit çelës. Për të shtuar një gjuhë: shtoni hyrjen e saj te `LANGS` dhe `UNITS` në `src/template.html`, krijoni `tr_<lang>.json` me të njëjtët çelësa, ekzekutoni `validate.py` dhe `build.py`. Korrigjimet e përkthimeve ekzistuese janë shumë të mirëpritura. Ky README ofrohet edhe në çdo gjuhë të ndërfaqes (`README.<lang>.md`); `README.md` (anglisht) është versioni referues.

## Burimet dhe kreditet

- Artikulli që nxiti projektin: “[What time is it on the Moon…](https://www.stiripesurse.ro/cat-este-ceasul-pe-luna_3928805)” (në rumanisht; AFP/Agerpres, stiripesurse.ro, 18.10.2026).
- Orientimet e poleve dhe të meridianit zero: IAU WGCCRE 2009. Elementet mesatare kepleriane: JPL (Standish). Koha marsiane MSD/MTC: Allison & McEwen. Seria e largësisë hënore: J. Meeus, *Astronomical Algorithms*.
- Vlerat fizike janë shifrat e zakonshme të literaturës, të rrumbullakosura. Të dhënat e kolonizimit janë cilësore dhe orientuese.

## Regjistri i ndryshimeve

### 2.3.3 — 18.11.2026

Auditim krahasues kundërshtar (kundrejt astronomy-engine dhe formulës Mars24, teste diferenciale, një përshkim në të 8 gjuhët) dhe rregullime:
- Lartësitë e stacioneve tani përfshijnë precesionin e ekuinokseve (ishin gabim me 0,3–1,5°; tani ≲ 0,04° për Marsin dhe Venusin, ≲ 0,3° për Jupiterin, Saturnin dhe Hënën).
- TT − UTC: tabela e sekondave të brishta nga 1972 dhe ΔT (Espenak–Meeus) para saj, në vend të konstantes 69,184 s për çdo datë.
- Vitet 1–99 llogariteshin në heshtje si 1901–1999, dhe datat përtej intervalit të mbështetur (viti 275760 e tutje) shkaktonin një përjashtim; të dyja tani trajtohen, dhe konvertuesi thotë “Data e zgjedhur është jashtë intervalit të mbështetur.”
- Skedarët .ics: `PRODID` mban versionin (ORARIUM 2.3.3).
- Numrat në lidhjen e veçantë shkruhen si dhjetorë të thjeshtë që të mund të rilexohen (shënimi eksponencial humbiste).
- PWA: CSP e faqes nuk lejonte web manifest-in, service worker-in dhe ikonat, kështu që aplikacioni nuk mund të instalohej as të përdorej offline; u rregullua (`manifest-src`, `worker-src 'self'`, `img-src 'self'`) dhe mbulohet nga një test që e shërben aplikacionin përmes HTTP dhe regjistron service worker-in.
- “Kufijtë e ndershëm” tani shprehin saktësinë e matur.
- Test i ri regresioni `tests/regression.test.mjs` (51 kontrolle; dështon në 2.3.2).

Versionet e mëparshme: [`CHANGELOG.md`](CHANGELOG.md).

## Licenca

[MIT](LICENSE) © 2026 Alexandru-Ionuț Chiuță (Alexio).
