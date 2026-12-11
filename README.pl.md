# ORARIUM

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Wersja:** 2.3.4 · **Ostatnia aktualizacja:** 22.11.2026

**Status:** stabilna · **Offline:** pełny (działa z `file://`; linki „↗ TerRa” i „↗ Bolta” otwierają inne aplikacje online tylko po kliknięciu)

**Aplikacja online:** [https://chiuta.github.io/orarium/](https://chiuta.github.io/orarium/)

**Czas na każdym świecie**

**Krótka karta:** Czas na każdym świecie: jedna standardowa sekunda, dwa wzory i cztery zegary dla Księżyca, Marsa i całego Układu Słonecznego. Jeden plik, offline, bez konta.

Języki interfejsu: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**.

## Szczegółowy opis

ORARIUM to jednoplikowa aplikacja webowa działająca offline (`index.html`, bez serwera, bez konta, bez śledzenia), która proponuje jeden spójny sposób odmierzania czasu na Księżycu, Marsie, wszystkich planetach, planetach karłowatych, planetoidach, kometach i księżycach Układu Słonecznego. Zainspirowała ją debata o czasie księżycowym (różnica chodu zegara ≈56 µs/dobę, rezolucja CGPM w sprawie księżycowej referencyjnej skali czasu oraz otwarte pytania o „zerową wysokość” i sieci zegarów).

## Idea: cztery zegary, dwa wzory

| Zegar | Na co odpowiada |
|---|---|
| **Zegar standardowy** | Jak szybko chodzi tam zegar atomowy? Sekunda SI, czas własny na referencyjnej powierzchni ekwipotencjalnej ciała („lokalny czas powierzchniowy”, TLS), z tempem ρ względem Ziemi. |
| **Zegar rytmu** | Lokalna doba słoneczna podzielona na 24 lokalne godziny po *P*<sub>sol</sub>/24 sekund SI, tak że południe jest o 12:00 na każdym świecie. |
| **Zegar fazy** | Jaka jest rzeczywista godzina lokalna? Z orientacji IAU + keplerowskiej efemerydy (planety), średniej elongacji (Księżyc), MSD/MTC (Mars). Gdzie indziej rytm jest dokładny, a początek ustalony konwencją. |
| **Zegar mostu** | Każda wiadomość niesie (TLS, UTC, ρ); odbiorca odejmuje czas światła i stosuje ρ. |

```
ρ = (Φ⊕ − Φ_b) / c²          Φ = 3·GM☉/2a☉ + 3·GM_p/2a_s + GM_b/R + ½ω²R²
P_sol = 1 / | 1/P_sid ∓ 1/P_year |
```

## Co zawiera aplikacja

- **Teraz** — bieżący czas lokalny na 45 ciałach (planety, 22 księżyce, planety karłowate, planetoidy, jedna kometa, aerostat wenusjański), z tempem zegara ρ, długością doby, **bieżącą odległością od Ziemi** (km, mi, AU, sekundy/minuty/godziny/lata świetlne, odległości księżycowe) i **czasem łączności w obie strony**.
- **Karty ciał** — wielkości fizyczne w kilku jednostkach, rozbicie tempa zegara, przykłady obliczeń, kalkulator wysokości, zakotwiczenie początku zegara dla ciał, które nie mają przyjętego, oraz ocena kolonizacji.
- **Metoda** — cztery zegary, wzory, bieżące przeliczenie księżycowych +56 µs/dobę, odpowiedzi na otwarte pytania, uczciwe ograniczenia.
- **Konwerter** — „która godzina jest tam, gdy jest … tutaj?” dla dowolnego ciała i długości geograficznej, z dowolną strefą czasową Ziemi (luki/nakładki czasu letniego są oznaczone).
- **Kolonie** — orientacyjny ranking kandydatów do kolonizacji z wagami ustawianymi przez użytkownika (7 czynników, bramka czynnika kluczowego).
- **Mapy** — schematyczne mapy optymalnych stref kolonizacji dla każdego ciała z terminatorem dzień/noc, czasem lokalnym względem zegara referencyjnego Ziemi i następnym lokalnym południem.
- **Łączność** — kiedy na każdym ciele jest lokalna północ (w twoim czasie referencyjnym i w UTC) oraz okno transmisji Ziemia–ciało (wybrana stacja naziemna, wybrany punkt na ciele, z uwzględnieniem czasu światła), a także okresy koniunkcji słonecznej, gdy łącze jest przerwane.
- **Łączność między ciałami** — dla dowolnej pary ciał (nie tylko z Ziemią): okno łączności, w którym każde widzi drugie nad horyzontem, czas światła i okresy koniunkcji słonecznej; ponadto każde ciało pokazuje teraz także swoje lokalne południe (12:00).
- **Link TerRa** — przyciski „↗ TerRa” przy każdej obliczonej północy / południu i na karcie ciała: otwierają [TerRa](https://chiuta.github.io/TerRa/) w danej chwili, z globusem 3D dla Ziemi lub niebem widzianym z wybranego ciała (unikalny link). Link obejmuje wszystkie 44 ciała (w tym Fobosa, Charona, Ceres, Eris, Bennu itd.), a okno łączności pary ma także link „↗ TerRa” dla każdego końca.
- **Unikalny link i dwukierunkowe połączenie z TerRa** — przycisk „🔗 Unikalny link” kopiuje bieżący widok (karta, ciało, ustalona chwila, stacja, para ciał, próg słoneczny); [TerRa](https://chiuta.github.io/TerRa/) otwiera tutaj ciało, czas i okno transmisji z twojej lokalizacji.
- **Bolta i .ics** — „↗ Bolta” otwiera planetarium offline [Bolta](https://chiuta.github.io/apps/Bolta/) dla wybranej stacji (w ustalonej chwili lub na żywo); dla dowolnych dwóch ciał „📅 Eksportuj okna jako .ics” pobiera najbliższe okna łączności i przerwę z powodu koniunkcji słonecznej jako kalendarz RFC 5545 (UTC), który można zaimportować do Orar lub dowolnego kalendarza. Linki „Teraz” do TerRa nie zamrażają już czasu.
- **Planer spotkań (2.0)** — dla dowolnej pary ciał (np. Ziemia–Mars): przedziały, w których spotkanie o wybranej długości mieści się w lokalnych godzinach pracy na obu końcach, przy otwartym łączu (bez koniunkcji słonecznej) i z uwzględnieniem opóźnienia sygnału (w jedną stronę i w obie); pokazuje czas lokalny każdego końca przy wysłaniu i odbiorze. Orientacyjne, nie do rzeczywistych operacji.
- **Scenariusze** — konkretne przykłady (miejsce lądowania Apollo 11, Jezero, Tytan, Bennu, Wenus, Merkury, Pluton–Charon, tabela łączności w obie strony).
- **Zegar referencyjny Ziemi** — UTC lub dowolna strefa czasowa IANA (np. Bukareszt), używana wszędzie.

## Uczciwe ograniczenia

Obliczenie jest pierwszego rzędu (Słońce + planeta macierzysta + powierzchnia + rotacja, orbity średnio kołowe). Dla Marsa daje ≈488 µs/dobę, podczas gdy pełne modele z literatury dają ≈477 µs/dobę, z okresowymi zmianami rzędu setek µs wynikającymi z mimośrodu. „Rzeczywiste” czasy używają średnich orientacji IAU (bez libracji) i uproszczonych efemeryd keplerowskich. Sprawdzono ze wzorem Mars24 i biblioteką astronomiczną astronomy-engine: czas słoneczny na Marsie odbiega co najwyżej o ≈0,5 min w latach 1900–2100 (poniżej 1 min w latach 1800–2200, ≈5 min w latach 1000–3000); czas światła jest dokładny do ≈0,5% w latach 1900–2200 (do ≈2% w stronę roku 3000); wysokości stacji na Ziemi różnią się co najwyżej o ≈0,04° dla Marsa i Wenus oraz ≈0,3° dla Jowisza, Saturna i Księżyca (2020–2100). TT − UTC = 32,184 s + (TAI − UTC): od 1972 używana jest tabela sekund przestępnych (69,184 s od 2017, przy założeniu, że kolejnych nie będzie), przed 1972 ΔT według Espenaka–Meeusa. Mapy są schematyczne. Wskaźnik kolonizacji jest orientacyjny, nie jest oceną naukową. Do rzeczywistej nawigacji używa się pełnych numerycznych efemeryd.

## Użycie

Otwórz `index.html` w dowolnej nowoczesnej przeglądarce (działa z `file://`) albo opublikuj go przez GitHub Pages (workflow jest dołączony: **Settings → Pages → Source: GitHub Actions**).

## Rozwój

`index.html` jest generowany z `src/template.html` (silnik + UI, ciągi źródłowe po rumuńsku) oraz słowników tłumaczeń w `src/i18n/`.

```bash
python3 tools/validate.py     # translations: same keys, {n} placeholders and HTML tags as the source
python3 tools/build.py        # regenerates index.html (step 1 of 2; on its own it drops the fff-info block)
node ../chiuta.github.io/fff-kit/build.mjs info . --slug orarium   # step 2: rewrites fff-info / data-fff-hash in index.html and app.json (sha256, size); needs the fff-kit from chiuta.github.io
npm install && npm test       # jsdom walk-through of every screen/body (per language), reports missing keys/errors/NaN
node tests/regression.test.mjs   # regression tests: dates/years, ICS, PWA/service worker, unique link
node tools/exercise.js index.html fr   # one language only
```

**Tłumaczenia.** W kodzie każdy widoczny dla użytkownika napis to `T('romanian source text', …args)`; `src/i18n/keys.json` wylicza wszystkie klucze, a `tr_<lang>.json` zawiera tłumaczenie każdego klucza. Aby dodać język: dodaj jego wpis do `LANGS` i `UNITS` w `src/template.html`, utwórz `tr_<lang>.json` z tymi samymi kluczami, uruchom `validate.py` i `build.py`. Poprawki istniejących tłumaczeń są bardzo mile widziane. Ten README jest dostępny także w każdym języku interfejsu (`README.<lang>.md`); `README.md` (angielski) jest wersją referencyjną.

## Źródła i podziękowania

- Artykuł, który zainspirował projekt: „[What time is it on the Moon…](https://www.stiripesurse.ro/cat-este-ceasul-pe-luna_3928805)” (po rumuńsku; AFP/Agerpres, stiripesurse.ro, 18.10.2026).
- Orientacje biegunów i południka zerowego: IAU WGCCRE 2009. Średnie elementy keplerowskie: JPL (Standish). Czas marsjański MSD/MTC: Allison & McEwen. Szereg odległości księżycowej: J. Meeus, *Astronomical Algorithms*.
- Wartości fizyczne to zwyczajowe, zaokrąglone dane z literatury. Dane o kolonizacji są jakościowe i orientacyjne.

## Lista zmian

### 2.3.3 — 18.11.2026

Kontradyktoryjny audyt porównawczy (względem astronomy-engine i wzoru Mars24, testy różnicowe, przejście przez wszystkie 8 języków) i poprawki:
- Wysokości stacji uwzględniają teraz precesję punktów równonocy (były przesunięte o 0,3–1,5°; teraz ≲ 0,04° dla Marsa i Wenus, ≲ 0,3° dla Jowisza, Saturna i Księżyca).
- TT − UTC: tabela sekund przestępnych od 1972 i ΔT (Espenak–Meeus) przed tą datą, zamiast stałej 69,184 s dla każdej daty.
- Lata 1–99 były po cichu liczone jako 1901–1999, a daty poza obsługiwanym zakresem (rok 275760 i później) zgłaszały wyjątek; oba przypadki są teraz obsłużone, a konwerter komunikuje „Wybrana data jest poza obsługiwanym zakresem.”
- Pliki .ics: `PRODID` zawiera wersję (ORARIUM 2.3.3).
- Liczby w unikalnym linku zapisywane są jako zwykłe ułamki dziesiętne, aby można je było odczytać z powrotem (zapis wykładniczy był gubiony).
- PWA: CSP strony nie zezwalała na web manifest, service worker i ikony, więc aplikacji nie dało się zainstalować ani używać offline; naprawiono (`manifest-src`, `worker-src 'self'`, `img-src 'self'`) i objęto testem, który serwuje aplikację przez HTTP i rejestruje service worker.
- „Uczciwe ograniczenia” podają teraz zmierzoną dokładność.
- Nowy test regresyjny `tests/regression.test.mjs` (51 kontroli; nie przechodzi na 2.3.2).

Wcześniejsze wersje: [`CHANGELOG.md`](CHANGELOG.md).

## Licencja

[MIT](LICENSE) © 2026 Alexandru-Ionuț Chiuță (Alexio).
