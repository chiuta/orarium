# ORARIUM

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina**

**Versio:** 2.3.4 · **Ultimum renovatum:** 2026-11-22

**Status:** stabilis · **Sine rete:** plene (ex `file://` operatur; nexus “↗ TerRa” et “↗ Bolta” alia instrumenta retialia aperiunt tantum si eos premis)

**Instrumentum vivum:** [https://chiuta.github.io/orarium/](https://chiuta.github.io/orarium/)

**Tempus in quovis mundo**

**Tabella brevis:** Tempus in quovis mundo: una secunda normalis, duae formulae et quattuor horologia pro Luna, Marte et toto Systemate Solari. Unum fasciculum, sine rete, sine ratione.

Linguae interfaciei: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**.

## Descriptio accurata

ORARIUM est instrumentum telae unius fasciculi, sine rete operans (`index.html`, sine servitore, sine ratione, sine vestigiis), quod unam constantem rationem proponit ad tempus dicendum in Luna, Marte, omnibus planetis, planetis nanis, asteroidibus, cometis et lunis Systematis Solaris. Impulsum est disputatione de tempore lunari (discrepantia horologii ≈56 µs/die, decreto CGPM de scala temporis lunaris referentiae, et quaestionibus apertis de “altitudine nulla” et de retibus horologiorum).

## Idea: quattuor horologia, duae formulae

| Horologium | Quid respondeat |
|---|---|
| **Horologium Normale** | Quam celeriter horologium atomicum ibi currit? Secunda SI, tempus proprium in superficie aequipotentiali referentiae corporis (“Tempus Superficiei Localis”, TLS), cum celeritate ρ respectu Terrae. |
| **Horologium Rhythmi** | Dies solaris localis in 24 horas locales partitus, quarum quaeque est *P*<sub>sol</sub>/24 secundarum SI, ita ut meridies in quovis mundo sit hora 12:00. |
| **Horologium Phasis** | Quae est hora localis vera? Ex situ IAU + ephemeride Kepleriana (planetae), elongatione media (Luna), MSD/MTC (Mars). Alibi rhythmus exactus est et origo ex conventione constituitur. |
| **Horologium Pontis** | Omnis nuntius (TLS, UTC, ρ) fert; receptor tempus lucis subtrahit et ρ adhibet. |

```
ρ = (Φ⊕ − Φ_b) / c²          Φ = 3·GM☉/2a☉ + 3·GM_p/2a_s + GM_b/R + ½ω²R²
P_sol = 1 / | 1/P_sid ∓ 1/P_year |
```

## Quid in instrumento sit

- **Nunc** — tempus locale vivum in 45 corporibus (planetis, 22 lunis, planetis nanis, asteroidibus, cometa, aerostato Veneris), cum celeritate horologii ρ, longitudine diei, **distantia a Terra viva** (km, milliaria, AU, secundae/minuta/horae/anni lucis, distantiae lunares) et **tempore communicationis reditu incluso**.
- **Paginae corporum** — quantitates physicae in pluribus unitatibus, analysis celeritatis horologii, exempla elaborata, calculator altitudinis, ancoratio originis horologii pro corporibus quae nullam receptam habent, et aestimatio coloniae condendae.
- **Methodus** — quattuor horologia, formulae, recomputatio viva +56 µs/die Lunae, responsa ad quaestiones apertas, fines sincere indicati.
- **Conversor** — “quota hora est ibi, cum hic est …?” pro quovis corpore et longitudine, cum quavis zona horaria terrestri (lacunae/coincidentiae horae aestivae notatae).
- **Coloniae** — ordo indicativus candidatorum coloniae, ab utente ponderatus (7 factores, porta factoris vitalis).
- **Mappae** — mappae schematicae regionum optimarum ad coloniam condendam pro quoque corpore, cum terminatore diei et noctis, tempore locali comparato cum horologio referentiae terrestri, et proximo meridie locali.
- **Communicationes** — quando in quoque corpore sit media nox localis (in tempore tuo referentiae et in UTC) et fenestra transmissionis Terra–corpus (statio terrestris electa, punctum in corpore electum, tempore lucis incluso), praeterea tempora coniunctionis solaris quibus nexus interrumpitur.
- **Communicatio inter corpora** — pro quovis pari corporum (non solum cum Terra): fenestra communicationis in qua utrumque alterum supra horizontem videt, tempus lucis et tempora coniunctionis solaris; insuper nunc quoque corpus omne meridiem suum locale (12:00) monstrat.
- **Nexus TerRa** — claves “↗ TerRa” ad omnem mediam noctem / meridiem computatam et in pagina corporis: [TerRa](https://chiuta.github.io/TerRa/) in eo momento aperiunt, cum globo terrestri 3D pro Terra aut caelo e corpore electo viso (nexus unicus). Nexus omnia 44 corpora complectitur (inter ea Phobum, Charontem, Cererem, Erim, Bennu, etc.), et fenestra communicationis paris etiam nexum “↗ TerRa” pro utroque termino habet.
- **Nexus unicus et coniunctio bilateralis cum TerRa** — clavis "🔗 Nexus unicus" conspectum praesentem (tabulam, corpus, momentum fixum, stationem, par corporum, limen solare) exscribit; [TerRa](https://chiuta.github.io/TerRa/) corpus, tempus et fenestram transmissionis a loco tuo hic aperit.
- **Bolta et .ics** — "↗ Bolta" planetarium sine rete [Bolta](https://chiuta.github.io/apps/Bolta/) pro statione electa aperit (in momento fixo, aut vivum); pro quibuslibet duobus corporibus, "📅 Fenestras ut .ics exportare" proximas fenestras communicationis et interruptionem coniunctionis solaris ut kalendarium RFC 5545 (UTC) deponit, quod in Orar vel in quodvis kalendarium importari potest. Nexus “Nunc” ad TerRa tempus iam non figunt.
- **Designator conventuum (2.0)** — pro quovis pari corporum (e.g. Terra–Mars): spatia in quibus conventus longitudinis electae intra horas locales laboris utriusque termini cadit, nexu aperto (sine coniunctione solari) et mora signi (unius viae et reditus) inclusis; tempus locale utriusque termini in profectione et adventu monstrat. Indicativum, non ad operationes veras.
- **Condiciones** — exempla concreta (locus Apollinis 11, Jezero, Titan, Bennu, Venus, Mercurius, Pluto–Charon, tabula itineris cum reditu).
- **Horologium referentiae terrestre** — UTC aut quaevis zona horaria IANA (e.g. Bucarestum), ubique adhibita.

## Fines sincere indicati

Computatio est primi ordinis (Sol + planeta parens + superficies + rotatio, orbitae in medio circulares). Pro Marte ≈488 µs/die dat, cum exemplaria plena in litteris ≈477 µs/die dent, cum variationibus periodicis centenorum µs propter eccentricitatem. Tempora “vera” orientationibus mediis IAU (sine librationibus) et ephemeridibus Keplerianis simplificatis utuntur. Cum formula Mars24 et bibliotheca astronomica astronomy-engine comparatum: tempus solare in Marte plurimum ≈0,5 min deviat annis 1900–2100 (minus quam 1 min annis 1800–2200, ≈5 min annis 1000–3000); tempus lucis ad ≈0,5% exactum est annis 1900–2200 (usque ad ≈2% versus annum 3000); altitudines stationum in Terra plurimum ≈0,04° differunt pro Marte et Venere et ≈0,3° pro Iove, Saturno et Luna (2020–2100). TT − UTC = 32,184 s + (TAI − UTC): ab anno 1972 tabula secundarum intercalarium adhibetur (69,184 s ab anno 2017, supposito nullas amplius sequi), ante annum 1972 ΔT secundum Espenak–Meeus. Mappae schematicae sunt. Index coloniae condendae indicativus est, non aestimatio scientifica. Ad navigationem veram ephemerides numericae plenae adhibentur.

## Usus

`index.html` in quovis navigatro recenti aperi (ex `file://` operatur), aut per GitHub Pages publica (ordo operis inclusus est: **Settings → Pages → Source: GitHub Actions**).

## Evolutio

`index.html` ex `src/template.html` (machina + interfacies, series fontis Romanicae) et lexicis translationum in `src/i18n/` generatur.

```bash
python3 tools/validate.py     # translations: same keys, {n} placeholders and HTML tags as the source
python3 tools/build.py        # regenerates index.html (step 1 of 2; on its own it drops the fff-info block)
node ../chiuta.github.io/fff-kit/build.mjs info . --slug orarium   # step 2: rewrites fff-info / data-fff-hash in index.html and app.json (sha256, size); needs the fff-kit from chiuta.github.io
npm install && npm test       # jsdom walk-through of every screen/body (per language), reports missing keys/errors/NaN
node tests/regression.test.mjs   # regression tests: dates/years, ICS, PWA/service worker, unique link
node tools/exercise.js index.html fr   # one language only
```

**Translationes.** In codice omnis series utenti visibilis est `T('romanian source text', …args)`; `src/i18n/keys.json` omnes claves enumerat et `tr_<lang>.json` translationem cuiusque clavis continet. Ad linguam addendam: introitum eius ad `LANGS` et `UNITS` in `src/template.html` adde, `tr_<lang>.json` cum eisdem clavibus crea, `validate.py` et `build.py` curre. Emendationes translationum exstantium gratissimae sunt. Hoc README etiam in omni lingua interfaciei praesto est (`README.<lang>.md`); `README.md` (Anglice) est versio referentiae.

## Fontes et grates

- Articulus qui consilium excitavit: "[What time is it on the Moon…](https://www.stiripesurse.ro/cat-este-ceasul-pe-luna_3928805)" (Romanice; AFP/Agerpres, stiripesurse.ro, 18.10.2026).
- Orientationes polorum et meridianorum primorum: IAU WGCCRE 2009. Elementa Keplerianorum media: JPL (Standish). Tempus Martium MSD/MTC: Allison & McEwen. Series distantiarum lunarium: J. Meeus, *Astronomical Algorithms*.
- Valores physici sunt numeri in litteris usitati, rotundati. Data de colonia condenda qualitativa et indicativa sunt.

## Historia mutationum

### 2.3.3 — 2026-11-18

Recognitio comparativa adversaria (cum astronomy-engine et formula Mars24, probationibus differentialibus, perambulatione in omnibus 8 linguis) et emendationes:
- Altitudines stationum nunc praecessionem aequinoctiorum includunt (errabant 0,3–1,5°; nunc ≲ 0,04° pro Marte et Venere, ≲ 0,3° pro Iove, Saturno et Luna).
- TT − UTC: tabula secundarum intercalarium ab anno 1972 et ΔT (Espenak–Meeus) ante eum, loco constantis 69,184 s pro omni data.
- Anni 1–99 tacite ut 1901–1999 computabantur, et dies extra spatium sustentatum (annus 275760 et post) exceptionem excitabant; utrumque nunc tractatur, et conversor dicit “Dies electus extra spatium sustentatum est.”
- Fasciculi .ics: `PRODID` versionem fert (ORARIUM 2.3.3).
- Numeri in nexu unico ut decimales simplices scribuntur, ut relegi possint (notatio exponentialis amittebatur).
- PWA: CSP paginae manifestum telae, operarium servitii (service worker) et icones non permittebat, itaque instrumentum nec institui nec sine rete adhiberi poterat; emendatum (`manifest-src`, `worker-src 'self'`, `img-src 'self'`) et probatione tectum quae instrumentum per HTTP praebet et operarium servitii registrat.
- “Fines sincere indicati” nunc praecisionem mensuratam declarat.
- Nova probatio regressionis `tests/regression.test.mjs` (51 verificationes; in 2.3.2 deficit).

Versiones priores: [`CHANGELOG.md`](CHANGELOG.md).

## Licentia

[MIT](LICENSE) © 2026 Alexandru-Ionuț Chiuță (Alexio).
