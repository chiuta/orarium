# ORARIUM

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verze:** 2.3.4 · **Poslední aktualizace:** 22. 11. 2026

**Stav:** stabilní · **Offline:** plně (funguje z `file://`; odkazy „↗ TerRa“ a „↗ Bolta“ otevřou jiné online aplikace, jen pokud na ně kliknete)

**Živá aplikace:** [https://chiuta.github.io/orarium/](https://chiuta.github.io/orarium/)

**Čas na každém světě**

**Stručná karta:** Čas na každém světě: jedna standardní sekunda, dva vzorce a čtyři hodiny pro Měsíc, Mars a celou Sluneční soustavu. Jediný soubor, offline, bez účtu.

Jazyky rozhraní: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**.

## Podrobný popis

ORARIUM je jednosouborová offline webová aplikace (`index.html`, bez serveru, bez účtu, bez sledování), která navrhuje jednotný způsob měření času na Měsíci, Marsu, všech planetách, trpasličích planetách, planetkách, kometách a měsících Sluneční soustavy. Inspirovala ji diskuse o měsíčním čase (rozdíl chodu hodin ≈56 µs/den, rezoluce CGPM o referenční časové stupnici Měsíce a otevřené otázky ohledně „nulové nadmořské výšky“ a sítí hodin).

## Myšlenka: čtyři hodiny, dva vzorce

| Hodiny | Na co odpovídají |
|---|---|
| **Standardní hodiny** | Jak rychle tam jdou atomové hodiny? Sekunda SI, vlastní čas na referenční ekvipotenciální ploše tělesa („místní povrchový čas“, TLS), s rychlostí chodu ρ vůči Zemi. |
| **Hodiny rytmu** | Místní sluneční den rozdělený na 24 místních hodin o délce *P*<sub>sol</sub>/24 sekund SI, takže poledne je na každém světě ve 12:00. |
| **Hodiny fáze** | Jaká je skutečná místní hodina? Z orientace IAU + keplerovské efemeridy (planety), střední elongace (Měsíc), MSD/MTC (Mars). Jinde je rytmus přesný a počátek je určen konvencí. |
| **Hodiny mostu** | Každá zpráva nese (TLS, UTC, ρ); příjemce odečte světelný čas a použije ρ. |

```
ρ = (Φ⊕ − Φ_b) / c²          Φ = 3·GM☉/2a☉ + 3·GM_p/2a_s + GM_b/R + ½ω²R²
P_sol = 1 / | 1/P_sid ∓ 1/P_year |
```

## Co aplikace obsahuje

- **Nyní** — živý místní čas na 45 tělesech (planety, 22 měsíců, trpasličí planety, planetky, jedna kometa, venušinský aerostat) s rychlostí chodu hodin ρ, délkou dne, **živou vzdáleností od Země** (km, mi, AU, světelné sekundy/minuty/hodiny/roky, měsíční vzdálenosti) a **dobou obousměrné komunikace**.
- **Karty těles** — fyzikální veličiny v několika jednotkách, rozklad rychlosti chodu hodin, řešené příklady, kalkulačka nadmořské výšky, ukotvení počátku hodin pro tělesa, která žádný uznaný nemají, a posouzení kolonizace.
- **Metoda** — čtyři hodiny, vzorce, živý přepočet měsíčních +56 µs/den, odpovědi na otevřené otázky, poctivé meze.
- **Převodník** — „kolik je tam hodin, když je … tady?“ pro libovolné těleso a délku, s libovolným časovým pásmem Země (mezery/překryvy letního času jsou označeny).
- **Kolonie** — orientační žebříček kandidátů na kolonizaci vážený uživatelem (7 faktorů, brána životně důležitého faktoru).
- **Mapy** — schematické mapy optimálních kolonizačních zón pro každé těleso s terminátorem den/noc, místním časem oproti referenčním hodinám Země a příštím místním polednem.
- **Spojení** — kdy je na každém tělese místní půlnoc (ve vašem referenčním čase a v UTC) a okno přenosu Země–těleso (zvolená pozemní stanice, zvolený bod na tělese, včetně světelného času), plus období sluneční konjunkce, kdy je spojení přerušeno.
- **Komunikace mezi tělesy** — pro libovolnou dvojici těles (nejen se Zemí): komunikační okno, v němž každé vidí to druhé nad obzorem, světelný čas a období sluneční konjunkce; kromě toho každé těleso nyní ukazuje i své místní poledne (12:00).
- **Odkaz TerRa** — tlačítka „↗ TerRa“ u každé vypočtené půlnoci / poledne a v kartě tělesa: otevřou [TerRa](https://chiuta.github.io/TerRa/) v daném okamžiku, s 3D globem pro Zemi nebo s oblohou viděnou ze zvoleného tělesa (jedinečný odkaz). Odkaz pokrývá všech 44 těles (včetně Phobosu, Charonu, Ceres, Eris, Bennu atd.) a okno komunikace dvojice má také odkaz „↗ TerRa“ pro každý konec.
- **Jedinečný odkaz a obousměrné propojení s TerRa** — tlačítko „🔗 Jedinečný odkaz“ zkopíruje aktuální pohled (záložka, těleso, pevně zvolený okamžik, stanice, dvojice těles, sluneční práh); [TerRa](https://chiuta.github.io/TerRa/) odtud otevře těleso, čas a přenosové okno z vaší polohy.
- **Bolta a .ics** — „↗ Bolta“ otevře offline planetárium [Bolta](https://chiuta.github.io/apps/Bolta/) pro zvolenou stanici (v pevně zvoleném okamžiku, nebo živě); pro libovolná dvě tělesa „📅 Exportovat okna jako .ics“ stáhne příští komunikační okna a přerušení kvůli sluneční konjunkci jako kalendář RFC 5545 (UTC), který lze importovat do Orar nebo do libovolného kalendáře. Odkazy „Nyní“ do TerRa už čas nezmrazují.
- **Plánovač schůzek (2.0)** — pro libovolnou dvojici těles (např. Země–Mars): časy, v nichž se schůzka zvolené délky vejde do místní pracovní doby na obou koncích, při otevřeném spojení (bez sluneční konjunkce) a se zahrnutím zpoždění signálu (jednosměrného i obousměrného); ukazuje místní čas každého konce při odeslání a při příjmu. Orientační, ne pro skutečný provoz.
- **Scénáře** — konkrétní příklady (místo přistání Apolla 11, Jezero, Titan, Bennu, Venuše, Merkur, Pluto–Charon, tabulka obousměrného spojení).
- **Referenční hodiny Země** — UTC nebo libovolné časové pásmo IANA (např. Bukurešť), používané všude.

## Poctivé meze

Výpočet je prvního řádu (Slunce + mateřská planeta + povrch + rotace, dráhy v průměru kruhové). Pro Mars dává ≈488 µs/den, zatímco úplné modely v literatuře dávají ≈477 µs/den, s periodickými odchylkami stovek µs způsobenými excentricitou. „Skutečné“ časy používají střední orientace IAU (bez librací) a zjednodušené keplerovské efemeridy. Ověřeno podle vzorce Mars24 a astronomické knihovny astronomy-engine: sluneční čas na Marsu se odchyluje nanejvýš o ≈0,5 min v letech 1900–2100 (pod 1 min v letech 1800–2200, ≈5 min v letech 1000–3000); světelný čas je přesný na ≈0,5 % v letech 1900–2200 (až ≈2 % směrem k roku 3000); výšky stanic na Zemi se liší nanejvýš o ≈0,04° pro Mars a Venuši a ≈0,3° pro Jupiter, Saturn a Měsíc (2020–2100). TT − UTC = 32,184 s + (TAI − UTC): od roku 1972 se používá tabulka přestupných sekund (69,184 s od roku 2017, za předpokladu, že žádné další nenásledují), před rokem 1972 ΔT podle Espenaka–Meeuse. Mapy jsou schematické. Index kolonizace je orientační, nikoli vědecké posouzení. Pro skutečnou navigaci se používají úplné numerické efemeridy.

## Použití

Otevřete `index.html` v libovolném moderním prohlížeči (funguje z `file://`) nebo jej zveřejněte pomocí GitHub Pages (workflow je součástí: **Settings → Pages → Source: GitHub Actions**).

## Vývoj

`index.html` se generuje ze `src/template.html` (engine + UI, zdrojové řetězce v rumunštině) a překladových slovníků v `src/i18n/`.

```bash
python3 tools/validate.py     # translations: same keys, {n} placeholders and HTML tags as the source
python3 tools/build.py        # regenerates index.html (step 1 of 2; on its own it drops the fff-info block)
node ../chiuta.github.io/fff-kit/build.mjs info . --slug orarium   # step 2: rewrites fff-info / data-fff-hash in index.html and app.json (sha256, size); needs the fff-kit from chiuta.github.io
npm install && npm test       # jsdom walk-through of every screen/body (per language), reports missing keys/errors/NaN
node tests/regression.test.mjs   # regression tests: dates/years, ICS, PWA/service worker, unique link
node tools/exercise.js index.html fr   # one language only
```

**Překlady.** V kódu je každý uživatelsky viditelný řetězec `T('romanian source text', …args)`; `src/i18n/keys.json` uvádí všechny klíče a `tr_<lang>.json` obsahuje překlad každého klíče. Přidání jazyka: přidejte jeho záznam do `LANGS` a `UNITS` v `src/template.html`, vytvořte `tr_<lang>.json` se stejnými klíči, spusťte `validate.py` a `build.py`. Opravy stávajících překladů jsou velmi vítány. Tento README je k dispozici také ve všech jazycích rozhraní (`README.<lang>.md`); `README.md` (angličtina) je referenční verze.

## Zdroje a poděkování

- Článek, který projekt podnítil: „[What time is it on the Moon…](https://www.stiripesurse.ro/cat-este-ceasul-pe-luna_3928805)“ (rumunsky; AFP/Agerpres, stiripesurse.ro, 18. 10. 2026).
- Orientace pólů a nultého poledníku: IAU WGCCRE 2009. Střední keplerovské elementy: JPL (Standish). Marsovský čas MSD/MTC: Allison & McEwen. Řada měsíčních vzdáleností: J. Meeus, *Astronomical Algorithms*.
- Fyzikální hodnoty jsou obvyklé zaokrouhlené údaje z literatury. Údaje o kolonizaci jsou kvalitativní a orientační.

## Seznam změn

### 2.3.3 — 18. 11. 2026

Kontradiktorní srovnávací audit (proti astronomy-engine a vzorci Mars24, diferenciální testy, průchod ve všech 8 jazycích) a opravy:
- Výšky stanic nyní zahrnují precesi rovnodennostních bodů (byly mimo o 0,3–1,5°; nyní ≲ 0,04° pro Mars a Venuši, ≲ 0,3° pro Jupiter, Saturn a Měsíc).
- TT − UTC: tabulka přestupných sekund od roku 1972 a ΔT (Espenak–Meeus) před ním, místo konstanty 69,184 s pro každé datum.
- Roky 1–99 se tiše počítaly jako 1901–1999 a data mimo podporovaný rozsah (rok 275760 a později) vyvolávala výjimku; obojí se nyní ošetřuje a převodník hlásí „Zvolené datum je mimo podporovaný rozsah.“
- Soubory .ics: `PRODID` nese verzi (ORARIUM 2.3.3).
- Čísla v jedinečném odkazu se zapisují jako prostá desetinná čísla, aby je bylo možné načíst zpět (exponenciální zápis se ztrácel).
- PWA: CSP stránky nepovolovala web manifest, service worker a ikony, takže aplikaci nešlo nainstalovat ani používat offline; opraveno (`manifest-src`, `worker-src 'self'`, `img-src 'self'`) a pokryto testem, který aplikaci servíruje přes HTTP a registruje service worker.
- „Poctivé meze“ nyní uvádějí naměřenou přesnost.
- Nový regresní test `tests/regression.test.mjs` (51 kontrol; na 2.3.2 selhává).

Dřívější verze: [`CHANGELOG.md`](CHANGELOG.md).

## Licence

[MIT](LICENSE) © 2026 Alexandru-Ionuț Chiuță (Alexio).
