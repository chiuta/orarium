# ORARIUM

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · **Romani čhib** · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versia:** 2.3.4 · **Ankaltuno nevo:** 2026-11-22

**Statusi:** stabilo · **Offline:** kompleto (kerel buti ko `file://`; o linkuri “↗ TerRa” thaj “↗ Bolta” putren avre online aplikacii numa te klikis pe lende)

**Aplikacia live:** [https://chiuta.github.io/orarium/](https://chiuta.github.io/orarium/)

**O vakti pe sa e lumi**

**Kartica cikni:** O vakti pe sa e lumi: jek standardo sekunda, duj formule thaj štar ghonduri (ceasuri) vaś o Alunu (Luna), o Marsi thaj sa o Suvlengo Sistemo. Jek fajlo, offline, bi kontosko.

Limbi e interfaceski: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**.

## Detalimo description

ORARIUM si jek web aplikacia andi jek fajlo, offline (`index.html`, bi server, bi kontosko, bi tracking), save mothol jek mangipe sar te phenel o vakti pe Alunu, pe Marsi, pe sa e planete, pe e cikne planete, asteroide, kometi thaj pe e Alune andar o Suvlengo Sistemo. Lija ideja andar o diskusia pala o alunesko vakti (jek diferencia e ghonduresqi ≈56 µs/dive, i rezolucia CGPM pala jek alunesko referencialo skala e vaktesqi, thaj e putardi pučimata pala “o učipe zero” thaj pala e rjetea e ghondurenqe).

## O ideja: štar ghonduri, duj formule

| Ghondo | Pe save pučimata del jevap |
|---|---|
| **Standardo Ghondo** | Sar sigo phirel jek atomiko ghondo odori? SI sekunda, proprio vakti pe referencialo ekvipotencialo uči e trupuskiri, “Local Surface Time” (TLS), le ritmosa ρ e Phuvjaha. |
| **Ritmosko Ghondo** | O lokalo sulesko dive kherado an 24 lokale ore e *P*<sub>sol</sub>/24 SI sekundenqe, ađi kaj o mesdive si 12:00 pe sa e lumi. |
| **Fazako Ghondo** | Save si e čačuni lokali ora? Katar e IAU orientacia + jek keplerosko efemerida (planete), mediano elongacia (Luna), MSD/MTC (Marsi). Avrikaś o ritmos si exakto thaj o začetko si thodo pala konvencia. |
| **Ghondo-Ponto (Bridge)** | Sa o mesaj lel (TLS, UTC, ρ); o primitori ladel avri o vakti e svetlostiko thaj lagarel e ρ. |

```
ρ = (Φ⊕ − Φ_b) / c²          Φ = 3·GM☉/2a☉ + 3·GM_p/2a_s + GM_b/R + ½ω²R²
P_sol = 1 / | 1/P_sid ∓ 1/P_year |
```

## So si andi aplikacia

- **Akana (Now)** — live lokalo vakti pe 45 trupura (planete, 22 Alune, cikne planete, asteroide, jek kometa, jek aerostato e Venusosko), le ritmosa e ghondoresko ρ, lungimos e divesesko, **live dur katar i Phuv** (km, mi, AU, svetlostika sekunde/minute/ore/berša, alunesko dura) thaj **vakti e komunikaciaqo džipe-pale**.
- **Lila e trupurenqe** — fizikane bară andar buteder mezuri, razdelimos e ritmosesko e ghondoresko, bučarde misalura, jek kalkulatori e učipeseko, ankerisaripe e začetkosko e ghondoresko vaś e trupura save naj lenqe jek primimo, thaj jek ocenisaripe e kolonizaciaqo.
- **Metoda (Method)** — e štar ghonduri, e formule, jek live neve kalkulisaripe e Alunosko +56 µs/dive, jevapi pe e putarde pučimata, čače limiti.
- **Konvertori (Converter)** — “so ora si odori kana si … kate?” vaś sa o trupo thaj sa e lungimos, le sa e Phuvjakre vaktesqe zone (e DST dikhle ekvimata/ekvimata ande palal savore sine čhindo).
- **Kolonie (Colonies)** — jek indikativo rangosko e kandidatonqo vaś kolonizacia, le kilosa e rodardone katar o xasnaldo (7 faktora, pragi e džipnasqo faktoreskero).
- **Harti (Maps)** — shemakere harti e optimalone zonenqe vaś kolonizacia vaś sa o trupo, le terminatorosa e dive/rat, o lokalo vakti paše o referencialo ghondo e Phuvjako, thaj o aver lokalo mesdive.
- **Komunikacie (Comms)** — kana si lokalo mesrat pe sa o trupo (ande ćiro referencialo vakti thaj ando UTC) thaj o prozoro e transmisiaqo Phuv–trupo (alosardo statia pe phuv, alosardo ponto pe trupo, le vakti e svetlostiko), thaj e periodi e solarone konjunkciaqe kana o link si phagardo.
- **Komunikacia maškar e trupura** — vaś sa o per e trupurenqo (na numa le Phuvjaha): o prozoro e komunikaciako kana svako dikhel e avrese opre katar o orizonto, o vakti e svetlostiko thaj e periodi e solarone konjunkciaqe; ando ađahar, akana svako trupo sikavel te piro lokalo mesdive (12:00).
- **Link TerRa** — buton “↗ TerRa” pe svako kalkulisardo mesrat / mesdive thaj ando lil e trupuskero: putren [TerRa](https://chiuta.github.io/TerRa/) ando kova momento, le 3D globosa vaś i Phuv vaj le ćeręsa dikhlo katar o alosardo trupo (jedinstveno link). O link lel sa e 44 trupura (kai si o Phobos, Charon, Ceres, Eris, Bennu, thaj aver), thaj o prozoro e komunikaciako e perosko isi te “↗ TerRa” link vaś svako agor.
- **Jedinstveno link thaj duj-rigaquo TerRa kontakto** — o buton "🔗 Jedinstveno link" kopirinel o akanutno dikhipe (tab, trupo, ankerdo momento, statia, per trupurenqo, solaro prago); [TerRa](https://chiuta.github.io/TerRa/) putrel o trupo, o vakti thaj o prozoro e transmisiaqo katar ćiro than akate.
- **Bolta thaj .ics** — "↗ Bolta" putrel o offline planetariumo [Bolta](https://chiuta.github.io/apps/Bolta/) vaś i alosardi statia (ando ankerdo momento, vaj live); vaś sa duj trupura, "📅 Export windows as .ics" ladel e aver komunikaciake prozora thaj o phagaripe e solarone konjunkciaqo sar RFC 5545 kalendari (UTC) save importirinel ando Orar vaj ando sa kalendari. E "Now" linkuri kaj TerRa na maj ankerinen o vakti.
- **Planeri e kidimaqo (2.0)** — vaś sa o per e trupurenqo (p.e. Phuv–Marsi): e slotura ande save sikavel jek kidimos e alosardone lungimosa andar e lokale butiake ore pe duj agora, le putardo link (bi solaro konjunkcia) thaj le zakašni e signalosqi (jek rig thaj džipe-pale); sikavel o lokalo vakti pe svako agor ando prastaripe thaj ando aresipe. Indikativo, na vaś čače operacie.
- **Scenaria** — konkrete misalura (o than e Apollo 11, Jezero, Titan, Bennu, Venus, Mercury, Pluto–Charon, tabela e džipe-paleske).
- **Referencialo ghondo e Phuvjako** — UTC vaj sa IANA vaktesqi zona (p.e. Bucharest), xasnalde ande sa.

## Čače limiti

O kalkulisaripe si e ptheste ordinosko (Kham + o dad-planeta + i uči + i rotacia, orbiti ando mediumo kruglo). Vaś o Marsi del ≈488 µs/dive, ke e kompletne modelura andi literatura den ≈477 µs/dive, le periodikane variacie e šelenqe µs pala o ekscentricitato. E “čače” vaktura xasnaljuvena mediane IAU orientacie (bi libracie) thaj sasto keplerike efemeride. Ladino le Mars24 formulasa thaj le astronomikane bibliotekasa astronomy-engine: o solaro vakti pe Marsi diferencil maximum ≈0,5 min ando 1900–2100 (tele 1 min ando 1800–2200, ≈5 min ando bera 1000–3000); o vakti e svetlostiko si čačo e ≈0,5% ando 1900–2200 (dži ko ≈2% pe o berš 3000); e ucipa e statiengo pe Phuv diferenčin maximum ≈0,04° vaś Marsi thaj Venus thaj ≈0,3° vaś Jupiteri, Saturni thaj o Alunu (2020–2100). TT − UTC = 32,184 s + (TAI − UTC): katar 1972 xasnalol i tabela e kicitone sekundengi (69,184 s katar 2017, pherdo kaj naj maj avena), angle 1972 ΔT pala Espenak–Meeus. E harti si shemakere. O indekso e kolonizaciako si indikativo, na jek šerokano ocenisaripe. Vaś čači navigacia xasnalde sa numerikane efemeride.

## Xasnaripe

Putar o `index.html` ando sa moderno browseri (kerel buti ko `file://`), vaj ushtav les le GitHub Pages (si ande jek workflow: **Settings → Pages → Source: GitHub Actions**).

## Dezvoltaripe

O `index.html` kerdol katar o `src/template.html` (motoro + UI, stringuri andar o romanikano sursa) thaj katar o dictionara e lokhipesqe ando `src/i18n/`.

```bash
python3 tools/validate.py     # translations: same keys, {n} placeholders and HTML tags as the source
python3 tools/build.py        # regenerates index.html (step 1 of 2; on its own it drops the fff-info block)
node ../chiuta.github.io/fff-kit/build.mjs info . --slug orarium   # step 2: rewrites fff-info / data-fff-hash in index.html and app.json (sha256, size); needs the fff-kit from chiuta.github.io
npm install && npm test       # jsdom walk-through of every screen/body (per language), reports missing keys/errors/NaN
node tests/regression.test.mjs   # regression tests: dates/years, ICS, PWA/service worker, unique link
node tools/exercise.js index.html fr   # one language only
```

**Lokhipe (Translations).** Ando kodo, svako string save dikhel o xasnalno si `T('romanikano sursa texto', …args)`; o `src/i18n/keys.json` lel sa e keys thaj o `tr_<lang>.json` rakhel o lokhipe vaś svako key. Te ankerdes jek limba: ande leskero entry ando `LANGS` thaj `UNITS` ando `src/template.html`, kere `tr_<lang>.json` le ađala keys, ruldav `validate.py` thaj `build.py`. E koregisarde lokhipe si but mangle. Ađava README si ande sa e limbi e interfaceski (`README.<lang>.md`); o `README.md` (English) si i versia referencialo.

## Surse thaj mulaćipe

- O artikolo save ankaldas o projekto: "[What time is it on the Moon…](https://www.stiripesurse.ro/cat-este-ceasul-pe-luna_3928805)" (ando romanikano; AFP/Agerpres, stiripesurse.ro, 18.10.2026).
- E orientacie e polosqe thaj e mediane meridianosqe: IAU WGCCRE 2009. Mediane keplerike elemente: JPL (Standish). Marsosko vakti MSD/MTC: Allison & McEwen. Seria e alunesko dura: J. Meeus, *Astronomical Algorithms*.
- E fizikane bară si e xasnalde bară andar i literatura, rotunjime. E datura vaś kolonizacia si kvalitative thaj indikative.

## Changelog

### 2.3.3 — 2026-11-18

Adversarialo komparativo audito (pala astronomy-engine thaj i formula Mars24, diferenciale teste, jek phirdipe ande sa e 8 limbi) thaj korekcie:
- E ucipa e statiengo akana lel i precesia e ekvinokcienqi (sine ladine 0,3–1,5°; akana ≲ 0,04° vaś Marsi thaj Venus, ≲ 0,3° vaś Jupiteri, Saturni thaj o Alunu).
- TT − UTC: i tabela e kicitone sekundengi katar 1972 thaj ΔT (Espenak–Meeus) angle leste, ande than e konstantako 69,184 s vaś sa e datura.
- E berša 1–99 sine kalkulisarde bi te phenen sar 1901–1999, thaj e datura pala o ladino interval (berš 275760 thaj palal) ankalnas jek exkepcia; duj si akana rezolvime, thaj o konvertori phenel “O alosardo data si avri o ladino interval.”
- E .ics fajlura: `PRODID` lel i versia (ORARIUM 2.3.3).
- E numera ando jedinstveno link si ramome sar simple decimale te šaj te len pale (e notacia e eksponentosqi xasnaljas).
- PWA: o CSP e lehkesqo na muklas e web manifestos, o service worker thaj e ikone, tai i aplikacia na šaj sine instalirinel vaj te kerel buti offline; korigisardo (`manifest-src`, `worker-src 'self'`, `img-src 'self'`) thaj pokrito katar jek test save ushtavel i aplikacia pe HTTP thaj registririnel o service worker.
- “Čače limiti” akana phenen i mezurime čačuti.
- Neve regresiako test `tests/regression.test.mjs` (51 kontrole; xasavel pe 2.3.2).

Purane versie: [`CHANGELOG.md`](CHANGELOG.md).

## Licenca

[MIT](LICENSE) © 2026 Alexandru-Ionuț Chiuță (Alexio).
