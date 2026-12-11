# ORARIUM

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

**Versio:** 2.3.4 · **Laste ĝisdatigita:** 2026-11-22

**Stato:** stabila · **Senrete:** plene (funkcias el `file://`; la ligiloj “↗ TerRa” kaj “↗ Bolta” malfermas aliajn enretajn aplikaĵojn nur se vi alklakas ilin)

**Vivanta aplikaĵo:** [https://chiuta.github.io/orarium/](https://chiuta.github.io/orarium/)

**Tempo sur ĉiu mondo**

**Mallonga karto:** Tempo sur ĉiu mondo: unu norma sekundo, du formuloj kaj kvar horloĝoj por la Luno, Marso kaj la tuta Sunsistemo. Unu dosiero, senrete, sen konto.

Interfacaj lingvoj: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**.

## Detala priskribo

ORARIUM estas unudosiera, senreta TTT-aplikaĵo (`index.html`, sen servilo, sen konto, sen spurado), kiu proponas unu koheran manieron diri la tempon sur la Luno, Marso, ĉiuj planedoj, nanaj planedoj, asteroidoj, kometoj kaj lunoj de la Sunsistemo. Ĝin inspiris la debato pri luna tempo (horloĝa deŝovo de ≈56 µs/tago, la rezolucio de CGPM pri luna referenca temposkalo, kaj la malfermitaj demandoj pri la “alteco nul” kaj pri horloĝaj retoj).

## La ideo: kvar horloĝoj, du formuloj

| Horloĝo | Kion ĝi respondas |
|---|---|
| **Norma Horloĝo** | Kiom rapide iras atoma horloĝo tie? SI-sekundo, propra tempo sur la referenca ekvipotenciala surfaco de la korpo (“Loka Surfaca Tempo”, TLS), kun rapideco ρ relative al la Tero. |
| **Ritma Horloĝo** | La loka suna tago dividita en 24 lokajn horojn de *P*<sub>sol</sub>/24 SI-sekundoj, tiel ke tagmezo estas 12:00 sur ĉiu mondo. |
| **Faza Horloĝo** | Kiu estas la reala loka horo? El IAU-orientiĝo + kepleriana efemerido (planedoj), meza elongacio (Luno), MSD/MTC (Marso). Aliloke la ritmo estas preciza kaj la origino estas fiksita per konvencio. |
| **Ponta Horloĝo** | Ĉiu mesaĝo portas (TLS, UTC, ρ); la ricevanto subtrahas la lumtempon kaj aplikas ρ. |

```
ρ = (Φ⊕ − Φ_b) / c²          Φ = 3·GM☉/2a☉ + 3·GM_p/2a_s + GM_b/R + ½ω²R²
P_sol = 1 / | 1/P_sid ∓ 1/P_year |
```

## Kio estas en la aplikaĵo

- **Nun** — viva loka tempo sur 45 korpoj (planedoj, 22 lunoj, nanaj planedoj, asteroidoj, unu kometo, unu Venusa aerostato), kun horloĝa rapideco ρ, tagolongo, **viva distanco de la Tero** (km, mejloj, AU, lumsekundoj/-minutoj/-horoj/-jaroj, lunaj distancoj) kaj **ambaŭdirekta komunikada tempo**.
- **Korpaj folioj** — fizikaj grandoj en pluraj unuoj, detaligo de la horloĝa rapideco, laboritaj ekzemploj, alteca kalkulilo, ankrado de la horloĝa origino por korpoj sen akceptita, kaj takso de koloniigeblo.
- **Metodo** — la kvar horloĝoj, la formuloj, viva rekalkulo de la +56 µs/tago de la Luno, respondoj al la malfermitaj demandoj, honestaj limoj.
- **Konvertilo** — “kioma horo estas tie, kiam ĉi tie estas …?” por iu ajn korpo kaj longitudo, kun iu ajn tera horzono (diferencoj/interkovroj de somera tempo markitaj).
- **Kolonioj** — indika, de la uzanto pezigita rangotabelo de koloniaj kandidatoj (7 faktoroj, pordo de vitala faktoro).
- **Mapoj** — skemaj mapoj de optimumaj koloniigaj zonoj por ĉiu korpo kun tag-nokta terminatoro, loka tempo kontraŭ la tera referenca horloĝo, kaj venonta loka tagmezo.
- **Komunikado** — kiam estas loka noktomezo sur ĉiu korpo (en via referenca tempo kaj en UTC) kaj la transmisia fenestro Tero–korpo (elektita grunda stacio, elektita punkto sur la korpo, lumtempo inkluzivita), plus la periodoj de suna konjunkcio, kiam la ligo interrompiĝas.
- **Komunikado inter korpoj** — por iu ajn paro de korpoj (ne nur kun la Tero): la komunikada fenestro, en kiu ĉiu vidas la alian super la horizonto, la lumtempo kaj la periodoj de suna konjunkcio; krome, ĉiu korpo nun montras ankaŭ sian lokan tagmezon (12:00).
- **TerRa-ligilo** — butonoj “↗ TerRa” ĉe ĉiu kalkulita noktomezo / tagmezo kaj en la korpa folio: ili malfermas [TerRa](https://chiuta.github.io/TerRa/) en tiu momento, kun la 3D-terglobo por la Tero aŭ la ĉielo vidata de la elektita korpo (unika ligilo). La ligilo kovras ĉiujn 44 korpojn (inkluzive de Fobo, Karono, Cerero, Erido, Bennu, ktp.), kaj la paroka komunikada fenestro havas ankaŭ ligilon “↗ TerRa” por ĉiu fino.
- **Unika ligilo kaj dudirekta TerRa-konekto** — la butono "🔗 Unika ligilo" kopias la nunan vidon (langeto, korpo, fiksita momento, stacio, korpa paro, suna sojlo); [TerRa](https://chiuta.github.io/TerRa/) malfermas la korpon, la tempon kaj la transmisian fenestron de via loko ĉi tie.
- **Bolta kaj .ics** — "↗ Bolta" malfermas la senretan planetarion [Bolta](https://chiuta.github.io/apps/Bolta/) por la elektita stacio (en la fiksita momento, aŭ vive); por iuj du korpoj, "📅 Eksporti fenestrojn kiel .ics" elŝutas la venontajn komunikadajn fenestrojn kaj la interrompon pro suna konjunkcio kiel kalendaron laŭ RFC 5545 (UTC), importeblan en Orar aŭ ajnan kalendaron. La ligiloj de “Nun” al TerRa ne plu frostigas la tempon.
- **Kunvena planilo (2.0)** — por iu ajn paro de korpoj (ekz. Tero–Marso): la tempoj, en kiuj kunveno de la elektita daŭro enkalkuliĝas en la lokajn labor-horojn ĉe ambaŭ finoj, kun malfermita ligo (sen suna konjunkcio) kaj signala prokrasto (unudirekta kaj ambaŭdirekta) inkluzivitaj; montras la lokan tempon de ĉiu fino ĉe foriro kaj alveno. Indika, ne por realaj operacioj.
- **Scenaroj** — konkretaj ekzemploj (loko de Apolo 11, Jezero, Titano, Bennu, Venuso, Merkuro, Plutono–Karono, tabelo de irvojaĝo kaj reveno).
- **Tera referenca horloĝo** — UTC aŭ iu ajn IANA-horzono (ekz. Bukareŝto), uzata ĉie.

## Honestaj limoj

La kalkulo estas unuaorda (Suno + gepatra planedo + surfaco + rotacio, orbitoj averaĝe cirklaj). Por Marso ĝi donas ≈488 µs/tago, dum la plenaj modeloj en la literaturo donas ≈477 µs/tago, kun periodaj varioj de centoj da µs pro ekscentreco. La “realaj” tempoj uzas mezajn IAU-orientiĝojn (sen libracioj) kaj simpligitajn keplerianajn efemeridojn. Kontrolite kontraŭ la formulo de Mars24 kaj la astronomia biblioteko astronomy-engine: la suna tempo sur Marso deviĝas maksimume ≈0,5 min en 1900–2100 (malpli ol 1 min en 1800–2200, ≈5 min en la jaroj 1000–3000); la lumtempo estas preciza ĝis ≈0,5% en 1900–2200 (ĝis ≈2% al la jaro 3000); stacio-altecoj sur la Tero diferencas maksimume ≈0,04° por Marso kaj Venuso kaj ≈0,3° por Jupitero, Saturno kaj la Luno (2020–2100). TT − UTC = 32,184 s + (TAI − UTC): ekde 1972 oni uzas la tabelon de superŝaltaj sekundoj (69,184 s ekde 2017, supozante ke aliaj ne sekvos), antaŭ 1972 ΔT laŭ Espenak–Meeus. La mapoj estas skemaj. La koloniiga indekso estas indika, ne scienca takso. Por reala navigado oni uzas plenajn nombrajn efemeridojn.

## Uzo

Malfermu `index.html` en iu ajn moderna foliumilo (funkcias el `file://`), aŭ publikigu ĝin per GitHub Pages (laborfluo estas inkluzivita: **Settings → Pages → Source: GitHub Actions**).

## Disvolvo

`index.html` estas generita el `src/template.html` (motoro + UI, rumanaj fontaj ĉenoj) kaj la tradukaj vortaroj en `src/i18n/`.

```bash
python3 tools/validate.py     # translations: same keys, {n} placeholders and HTML tags as the source
python3 tools/build.py        # regenerates index.html (step 1 of 2; on its own it drops the fff-info block)
node ../chiuta.github.io/fff-kit/build.mjs info . --slug orarium   # step 2: rewrites fff-info / data-fff-hash in index.html and app.json (sha256, size); needs the fff-kit from chiuta.github.io
npm install && npm test       # jsdom walk-through of every screen/body (per language), reports missing keys/errors/NaN
node tests/regression.test.mjs   # regression tests: dates/years, ICS, PWA/service worker, unique link
node tools/exercise.js index.html fr   # one language only
```

**Tradukoj.** En la kodo, ĉiu por la uzanto videbla ĉeno estas `T('romanian source text', …args)`; `src/i18n/keys.json` listigas ĉiujn ŝlosilojn kaj `tr_<lang>.json` enhavas la tradukon de ĉiu ŝlosilo. Por aldoni lingvon: aldonu ĝian enskribon al `LANGS` kaj `UNITS` en `src/template.html`, kreu `tr_<lang>.json` kun la samaj ŝlosiloj, rulu `validate.py` kaj `build.py`. Korektoj de ekzistantaj tradukoj estas tre bonvenaj. Ĉi tiu README estas disponebla ankaŭ en ĉiu interfaca lingvo (`README.<lang>.md`); `README.md` (angla) estas la referenca versio.

## Fontoj kaj dankoj

- Artikolo, kiu instigis la projekton: "[What time is it on the Moon…](https://www.stiripesurse.ro/cat-este-ceasul-pe-luna_3928805)" (en la rumana; AFP/Agerpres, stiripesurse.ro, 18.10.2026).
- Orientiĝoj de polusoj kaj ĉefmeridianoj: IAU WGCCRE 2009. Mezaj keplerianaj elementoj: JPL (Standish). Marsa tempo MSD/MTC: Allison & McEwen. Serio de lunaj distancoj: J. Meeus, *Astronomical Algorithms*.
- Fizikaj valoroj estas la kutimaj literaturaj nombroj, rondigitaj. Koloniigaj datumoj estas kvalitaj kaj indikaj.

## Ŝanĝoprotokolo

### 2.3.3 — 2026-11-18

Kontraŭstara kompara revizio (kontraŭ astronomy-engine kaj la formulo de Mars24, diferencialaj testoj, trairo en ĉiuj 8 lingvoj) kaj korektoj:
- Stacio-altecoj nun inkluzivas la precesion de la ekvinoksoj (ili eraris je 0,3–1,5°; nun ≲ 0,04° por Marso kaj Venuso, ≲ 0,3° por Jupitero, Saturno kaj la Luno).
- TT − UTC: la tabelo de superŝaltaj sekundoj ekde 1972 kaj ΔT (Espenak–Meeus) antaŭ ĝi, anstataŭ la konstanta 69,184 s por ĉiu dato.
- Jaroj 1–99 estis silente kalkulataj kiel 1901–1999, kaj datoj ekster la subtenata intervalo (jaro 275760 kaj poste) ĵetis escepton; ambaŭ nun estas traktataj, kaj la konvertilo diras “La elektita dato estas ekster la subtenata intervalo.”
- .ics-dosieroj: `PRODID` portas la version (ORARIUM 2.3.3).
- Nombroj en la unika ligilo estas skribitaj kiel simplaj decimalaj, por ke ili estu relegeblaj (eksponenta notacio perdiĝis).
- PWA: la CSP de la paĝo ne permesis la TTT-manifeston, la servan laboranton (service worker) kaj la ikonojn, do la aplikaĵo ne povis esti instalita nek uzata senrete; korektite (`manifest-src`, `worker-src 'self'`, `img-src 'self'`) kaj kovrite per testo, kiu servas la aplikaĵon per HTTP kaj registras la servan laboranton.
- “Honestaj limoj” nun deklaras la mezuritan precizecon.
- Nova regresa testo `tests/regression.test.mjs` (51 kontroloj; ĝi malsukcesas en 2.3.2).

Pli fruaj versioj: [`CHANGELOG.md`](CHANGELOG.md).

## Licenco

[MIT](LICENSE) © 2026 Alexandru-Ionuț Chiuță (Alexio).
