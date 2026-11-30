# ORARIUM

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzija:** 2.3.4 · **Zadnje ažuriranje:** 2026-11-22

**Status:** stabilna · **Izvan mreže:** potpuno (radi s `file://`; poveznice „↗ TerRa“ i „↗ Bolta“ otvaraju druge mrežne aplikacije samo ako kliknete na njih)

**Aplikacija uživo:** [https://chiuta.github.io/orarium/](https://chiuta.github.io/orarium/)

**Vrijeme na svakom svijetu**

**Kratka kartica:** Vrijeme na svakom svijetu: jedna standardna sekunda, dvije formule i četiri sata za Mjesec, Mars i cijeli Sunčev sustav. Jedna datoteka, izvan mreže, bez računa.

Jezici sučelja: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**.

## Detaljan opis

ORARIUM je jednodatotečna web-aplikacija koja radi izvan mreže (`index.html`, bez poslužitelja, bez računa, bez praćenja) i predlaže jedan dosljedan način iskazivanja vremena na Mjesecu, Marsu, svim planetima, patuljastim planetima, asteroidima, kometima i mjesecima Sunčeva sustava. Nadahnuta je raspravom o lunarnom vremenu (razlika u hodu sata od ≈56 µs/dan, rezolucija CGPM-a o lunarnoj referentnoj vremenskoj ljestvici te otvorena pitanja o „nultoj visini“ i mrežama satova).

## Ideja: četiri sata, dvije formule

| Sat | Na što odgovara |
|---|---|
| **Standardni sat** | Koliko brzo ondje ide atomski sat? SI sekunda, vlastito vrijeme na referentnoj ekvipotencijalnoj plohi tijela („lokalno površinsko vrijeme“, TLS), s brzinom hoda ρ u odnosu na Zemlju. |
| **Sat ritma** | Lokalni sunčev dan podijeljen na 24 lokalna sata od po *P*<sub>sol</sub>/24 SI sekundi, tako da je podne 12:00 na svakom svijetu. |
| **Sat faze** | Koji je stvarni lokalni sat? Iz IAU orijentacije + keplerovske efemeride (planeti), srednje elongacije (Mjesec), MSD/MTC (Mars). Drugdje je ritam točan, a ishodište je određeno konvencijom. |
| **Mosni sat** | Svaka poruka nosi (TLS, UTC, ρ); primatelj oduzima svjetlosno vrijeme i primjenjuje ρ. |

```
ρ = (Φ⊕ − Φ_b) / c²          Φ = 3·GM☉/2a☉ + 3·GM_p/2a_s + GM_b/R + ½ω²R²
P_sol = 1 / | 1/P_sid ∓ 1/P_year |
```

## Što je u aplikaciji

- **Sada** — lokalno vrijeme uživo na 45 tijela (planeti, 22 mjeseca, patuljasti planeti, asteroidi, jedan komet, jedan aerostat na Veneri), s brzinom hoda sata ρ, duljinom dana, **udaljenošću od Zemlje uživo** (km, mi, AU, svjetlosne sekunde/minute/sati/godine, lunarne udaljenosti) i **vremenom dvosmjerne komunikacije**.
- **Listovi tijela** — fizikalne veličine u nekoliko jedinica, raščlamba brzine hoda sata, riješeni primjeri, kalkulator visine, učvršćivanje ishodišta sata za tijela koja nemaju prihvaćeno te procjena prikladnosti za kolonizaciju.
- **Metoda** — četiri sata, formule, preračun uživo lunarnih +56 µs/dan, odgovori na otvorena pitanja, iskrena ograničenja.
- **Pretvarač** — „koliko je sati ondje kad je ovdje …?“ za bilo koje tijelo i zemljopisnu dužinu, s bilo kojom zemaljskom vremenskom zonom (praznine/preklapanja zbog ljetnog računanja vremena označeni su).
- **Kolonije** — okvirni poredak kandidata za kolonizaciju s težinama koje određuje korisnik (7 čimbenika, prag životno važnog čimbenika).
- **Karte** — shematske karte optimalnih zona kolonizacije za svako tijelo s terminatorom dan/noć, lokalnim vremenom u odnosu na zemaljski referentni sat i sljedećim lokalnim podnevom.
- **Komunikacije** — kada je lokalna ponoć na svakom tijelu (u vašem referentnom vremenu i u UTC-u) te prozor prijenosa Zemlja–tijelo (odabrana zemaljska postaja, odabrana točka na tijelu, uključujući svjetlosno vrijeme), kao i razdoblja sunčeve konjunkcije kad je veza prekinuta.
- **Komunikacija među tijelima** — za bilo koji par tijela (ne samo sa Zemljom): komunikacijski prozor u kojem svako vidi drugo iznad horizonta, svjetlosno vrijeme i razdoblja sunčeve konjunkcije; osim toga, svako tijelo sada prikazuje i svoje lokalno podne (12:00).
- **Poveznica na TerRa** — gumbi „↗ TerRa“ uz svaku izračunatu ponoć / podne i u listu tijela: otvaraju [TerRa](https://chiuta.github.io/TerRa/) u tom trenutku, s 3D globusom za Zemlju ili nebom viđenim s odabranog tijela (jedinstvena poveznica). Poveznica obuhvaća svih 44 tijela (uključujući Fobos, Haron, Cerera, Eridu, Bennu itd.), a i komunikacijski prozor para ima poveznicu „↗ TerRa“ za svaki kraj.
- **Jedinstvena poveznica i dvosmjerna veza s TerRa** — gumb „🔗 Jedinstvena poveznica“ kopira trenutačni prikaz (karticu, tijelo, fiksirani trenutak, postaju, par tijela, sunčev prag); [TerRa](https://chiuta.github.io/TerRa/) otvara tijelo, vrijeme i prozor prijenosa s vaše lokacije ovdje.
- **Bolta i .ics** — „↗ Bolta“ otvara planetarij izvan mreže [Bolta](https://chiuta.github.io/apps/Bolta/) za odabranu postaju (u fiksiranom trenutku ili uživo); za bilo koja dva tijela „📅 Export windows as .ics“ preuzima sljedeće komunikacijske prozore i prekid zbog sunčeve konjunkcije kao kalendar RFC 5545 (UTC) koji se uvozi u Orar ili bilo koji kalendar. Poveznice „Now“ na TerRa više ne zamrzavaju vrijeme.
- **Planer sastanaka (2.0)** — za bilo koji par tijela (npr. Zemlja–Mars): termini u koje se sastanak odabrane duljine uklapa u lokalno radno vrijeme na oba kraja, uz otvorenu vezu (bez sunčeve konjunkcije) i uračunato kašnjenje signala (u jednom smjeru i u oba smjera); prikazuje lokalno vrijeme svakog kraja pri polasku i dolasku. Okvirno, ne za stvarne operacije.
- **Scenariji** — konkretni primjeri (mjesto slijetanja Apolla 11, Jezero, Titan, Bennu, Venera, Merkur, Pluton–Haron, tablica vremena u oba smjera).
- **Zemaljski referentni sat** — UTC ili bilo koja IANA vremenska zona (npr. Bukurešt), koristi se posvuda.

## Iskrena ograničenja

Izračun je prvog reda (Sunce + matični planet + površina + rotacija, orbite u prosjeku kružne). Za Mars daje ≈488 µs/dan, dok potpuni modeli u literaturi daju ≈477 µs/dan, uz periodične varijacije od stotina µs zbog ekscentriciteta. „Stvarna“ vremena koriste srednje IAU orijentacije (bez libracija) i pojednostavljene keplerovske efemeride. Provjereno prema formuli Mars24 i astronomskoj biblioteci astronomy-engine: sunčevo vrijeme na Marsu odstupa najviše ≈0,5 min u razdoblju 1900.–2100. (manje od 1 min u 1800.–2200., ≈5 min u godinama 1000.–3000.); svjetlosno vrijeme točno je na ≈0,5 % u 1900.–2200. (do ≈2 % prema 3000. godini); visine postaja na Zemlji razlikuju se najviše ≈0,04° za Mars i Veneru te ≈0,3° za Jupiter, Saturn i Mjesec (2020.–2100.). TT − UTC = 32,184 s + (TAI − UTC): od 1972. koristi se tablica prijestupnih sekundi (69,184 s od 2017., uz pretpostavku da ih više neće biti), prije 1972. ΔT prema Espenaku–Meeusu. Karte su shematske. Indeks kolonizacije je okviran, a ne znanstvena procjena. Za stvarnu navigaciju koriste se potpune numeričke efemeride.

## Uporaba

Otvorite `index.html` u bilo kojem modernom pregledniku (radi s `file://`) ili ga objavite putem GitHub Pagesa (radni tijek je uključen: **Settings → Pages → Source: GitHub Actions**).

## Razvoj

`index.html` se generira iz `src/template.html` (jezgra + sučelje, izvorni nizovi na rumunjskom) i rječnika prijevoda u `src/i18n/`.

```bash
python3 tools/validate.py     # translations: same keys, {n} placeholders and HTML tags as the source
python3 tools/build.py        # regenerates index.html (step 1 of 2; on its own it drops the fff-info block)
node ../chiuta.github.io/fff-kit/build.mjs info . --slug orarium   # step 2: rewrites fff-info / data-fff-hash in index.html and app.json (sha256, size); needs the fff-kit from chiuta.github.io
npm install && npm test       # jsdom walk-through of every screen/body (per language), reports missing keys/errors/NaN
node tests/regression.test.mjs   # regression tests: dates/years, ICS, PWA/service worker, unique link
node tools/exercise.js index.html fr   # one language only
```

**Prijevodi.** U kodu je svaki niz vidljiv korisniku zapisan kao `T('rumunjski izvorni tekst', …args)`; `src/i18n/keys.json` navodi sve ključeve, a `tr_<lang>.json` sadrži prijevod svakog ključa. Za dodavanje jezika: dodajte njegov unos u `LANGS` i `UNITS` u `src/template.html`, izradite `tr_<lang>.json` s istim ključevima, pokrenite `validate.py` i `build.py`. Ispravci postojećih prijevoda vrlo su dobrodošli. Ovaj je README dostupan i na svakom jeziku sučelja (`README.<lang>.md`); `README.md` (engleski) referentna je verzija.

## Izvori i zasluge

- Članak koji je pokrenuo projekt: „[What time is it on the Moon…](https://www.stiripesurse.ro/cat-este-ceasul-pe-luna_3928805)“ (na rumunjskom; AFP/Agerpres, stiripesurse.ro, 18.10.2026.).
- Orijentacije polova i početnih meridijana: IAU WGCCRE 2009. Srednji keplerovski elementi: JPL (Standish). Marsovsko vrijeme MSD/MTC: Allison & McEwen. Nizovi lunarnih udaljenosti: J. Meeus, *Astronomical Algorithms*.
- Fizikalne vrijednosti uobičajene su literaturne vrijednosti, zaokružene. Podaci o kolonizaciji kvalitativni su i okvirni.

## Dnevnik promjena

### 2.3.3 — 2026-11-18

Suparnička usporedna revizija (prema astronomy-engine i formuli Mars24, diferencijalni testovi, prolaz kroz svih 8 jezika) i ispravci:
- Visine postaja sada uključuju precesiju ravnodnevica (pogreška je bila 0,3–1,5°; sada ≲ 0,04° za Mars i Veneru, ≲ 0,3° za Jupiter, Saturn i Mjesec).
- TT − UTC: tablica prijestupnih sekundi od 1972. i ΔT (Espenak–Meeus) prije toga, umjesto konstantnih 69,184 s za svaki datum.
- Godine 1–99 neprimjetno su se računale kao 1901–1999, a datumi izvan podržanog raspona (godina 275760 i kasnije) izazivali su iznimku; oba su slučaja sada obrađena, a pretvarač javlja „Odabrani datum izvan je podržanog raspona.“
- Datoteke .ics: `PRODID` sadrži verziju (ORARIUM 2.3.3).
- Brojevi u jedinstvenoj poveznici zapisuju se kao obični decimalni brojevi kako bi se mogli pročitati natrag (eksponencijalni zapis se gubio).
- PWA: CSP stranice nije dopuštao web-manifest, service worker i ikone, pa se aplikacija nije mogla instalirati niti koristiti izvan mreže; ispravljeno (`manifest-src`, `worker-src 'self'`, `img-src 'self'`) i pokriveno testom koji poslužuje aplikaciju preko HTTP-a i registrira service worker.
- „Iskrena ograničenja“ sada navode izmjerenu točnost.
- Novi regresijski test `tests/regression.test.mjs` (51 provjera; pada na 2.3.2).

Ranije verzije: [`CHANGELOG.md`](CHANGELOG.md).

## Licencija

[MIT](LICENSE) © 2026 Alexandru-Ionuț Chiuță (Alexio).
