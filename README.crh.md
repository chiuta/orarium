# ORARIUM

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Sürüm:** 2.3.4 · **Soñki yañılama:** 2026-11-22

**Vaziyet:** sabit · **Oflayn:** tam (`file://` üzerinden çalışa; “↗ TerRa” ve “↗ Bolta” bağlantıları, ancaq basqanıñızda, diger onlayn ilâvelerni açalar)

**Canlı ilâve:** [https://chiuta.github.io/orarium/](https://chiuta.github.io/orarium/)

**Er bir dünyada vaqıt**

**Qısqa kart:** Er bir dünyada vaqıt: Ay, Mars ve bütün Küneş sisteması içün bir standart saniye, eki formul ve dört saat. Bir dosya, oflayn, hesapsız.

Interfeys tilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**.

## Tafsilâtlı tarif

ORARIUM — Ayda, Marsta, bütün sayyarelerde, cüce sayyarelerde, asteroidlerde, kuyruqlı yıldızlarda ve Küneş sisteması peykellerinde vaqıtnı aytmaqnıñ bir tutarlı yolunı teklif etken, bir dosyalı, oflayn veb-ilâvedir (`index.html`; server yoq, hesap yoq, közetüv yoq). O, Ay vaqtı haqqındaki munaqaşadan ilham alğan (künde ≈56 µs saat farqı, Ay esas vaqıt şkalası aqqında CGPM qararı ve “sıfır yükseklik” ve saat tarmaqları aqqındaki açıq suallar).

## Fikir: dört saat, eki formul

| Saat | Neni cevaplay |
|---|---|
| **Standart Saat** | Orada atom saatı ne qadar tez yürer? SI saniyesi, cismniñ esas ekvipotensial yüzündeki öz vaqıt (“Yerli Yüz Vaqtı”, TLS), Yerge köre ρ sürʼeti ile. |
| **Ritm Saatı** | Yerli küneş künü, er biri *P*<sub>sol</sub>/24 SI saniyeli 24 yerli saatke bölünür; boyle ögle er bir dünyada 12:00 ola. |
| **Faza Saatı** | Aqiqiy yerli saat nedir? IAU yönelişi + Kepler efemeridi (sayyareler), ortaça uzaqlıq (Ay), MSD/MTC (Mars) ile. Diger yerlerde ritm aniq, başlanğıç ise adet ile belgilenir. |
| **Köprü Saatı** | Er bir haber (TLS, UTC, ρ) taşıy; alıcı yarıq vaqtını çıqara ve ρ ni tatbiq ete. |

```
ρ = (Φ⊕ − Φ_b) / c²          Φ = 3·GM☉/2a☉ + 3·GM_p/2a_s + GM_b/R + ½ω²R²
P_sol = 1 / | 1/P_sid ∓ 1/P_year |
```

## İlâvede neler bar

- **Şimdi** — 45 cismde (sayyareler, 22 peykel, cüce sayyareler, asteroidler, bir kuyruqlı yıldız, bir Venera aerostatı) canlı yerli vaqıt; saat sürʼeti ρ, kün uzunlığı, **canlı Yerden uzaqlıq** (km, mil, AU, yarıq saniyesi/daqiqası/saatı/yılı, Ay uzaqlıqları) ve **barıp-kelüv alâqa vaqtı** ile.
- **Cisim sayfaları** — bir qaç ölçüde fizik büyüklikler, saat sürʼeti tafsilâtı, çözülgen misaller, yükseklik hesaplayıcısı, qabul etilgen başlanğıcı olmağan cisimler içün saat başlanğıcınıñ bekitilmesi ve kolonizatsiya añlatması.
- **Usul** — dört saat, formuller, Ayıñ künde +56 µs ini canlı ketten esaplav, açıq suallarğa cevaplar, dürüst sıñırlar.
- **Çevirgiç** — er bir cisim ve boylam içün, er bir Yer saat kemeri ile “… burada olğanda orada saat neçe?” (yay vaqtı boşluqları/üst-üste kelüvleri işaretlenir).
- **Kolonialar** — kolonizatsiya namzetlerniñ qullanıcı ağırlıqlı, işaret xarakterli sıralaması (7 amil, ayatiy amil eşigi).
- **Haritalar** — er bir cisim içün, kün/gece terminatorı, Yer esas saatine köre yerli vaqıt ve soñki yerli ögle ile, eñ yaraşqan kolonizatsiya bölgeleriniñ şematik haritaları.
- **Alâqa** — er bir cismde yerli yarım gecenıñ qaçan olğanı (esas vaqtıñızda ve UTC de) ve Yer–cisim ketiriv penceresi (saylanğan yer istansiyası, cismdeki saylanğan noqta, yarıq vaqtı daħil), ayrıca bağlantı üzülgen küneş qavuşuv devirleri.
- **Cisimler arası alâqa** — er bir cisim jübü içün (ancaq Yer ile degil): er biriniñ digerini ufuq üstünde körgen alâqa penceresi, yarıq vaqtı ve küneş qavuşuv devirleri; bundan ğayrı, endi er cisim öz yerli ögleni (12:00) de köstere.
- **TerRa bağlantısı** — esaplanğan er yarım gece / ögle ve cisim sayfasında “↗ TerRa” töymeleri: olar [TerRa](https://chiuta.github.io/TerRa/) ni o anda, Yer içün 3B küre ya da saylanğan cisimden körülgen kök ile açalar (biricik bağlantı). Bağlantı 44 cismniñ episini qapsay (Phobos, Charon, Ceres, Eris, Bennu ve ilâ ahır daħil), ve jüp alâqa penceresinde de er uç içün “↗ TerRa” bağlantısı bar.
- **Biricik bağlantı ve eki taraflı TerRa bağlantısı** — "🔗 Biricik bağlantı" töymesi cari körünişni (sekme, cisim, bekitilgen an, istansiya, cisim jübü, küneş eşigi) kopiyalay; [TerRa](https://chiuta.github.io/TerRa/) cismni, vaqıtnı ve ketiriv penceresini sizniñ bu yerdeki yeriñizden aça.
- **Bolta ve .ics** — "↗ Bolta", saylanğan istansiya içün (bekitilgen anda ya da canlı) oflayn planetariy [Bolta](https://chiuta.github.io/apps/Bolta/) nı aça; er eki cisim içün "📅 Export windows as .ics", soñraki alâqa pencerelerini ve küneş qavuşuvı üzülüvini Orar'ğa ya da er bir takvimge ketirilebilir RFC 5545 takvimi (UTC) olaraq yükley. TerRa'ğa kete "Now" bağlantıları endi vaqıtnı toñdırmaylar.
- **Toplaşuv planlayıcısı (2.0)** — er bir cisim jübü içün (meselâ Yer–Mars): saylanğan uzunlıqtaki toplaşuvnıñ eki uçta yerli iş saatleri içine siğğan aralıqlar; bağlantınıñ açıq olması (küneş qavuşuvı yoq) ve sinyal keçikmesi (bir yönlü ve barıp-kelüv) hesapqa alına; er uçnıñ çıqış ve yetiş vaqtındaki yerli vaqtını köstere. İşaret xarakterli, aqiqiy operatsiyalar içün degil.
- **Senariyler** — muayyen misaller (Apollo 11 yeri, Jezero, Titan, Bennu, Venera, Merkuriy, Pluton–Charon, barıp-kelüv cedveli).
- **Yer esas saatı** — UTC ya da er bir IANA saat kemeri (meselâ Bükreş); er yerde qullanıla.

## Dürüst sıñırlar

Esaplav birinci derece yaqınlaşuvdır (Küneş + ana sayyare + yüz + aylanuv; orbitalar ortaça tögerek). Mars içün ≈488 µs/kün bere; edebiyattaki tam modeller ise ≈477 µs/kün bere ve eksentrisitetten yüz µs lerce devirli deñişmeler bar. “Aqiqiy” vaqıtlar ortaça IAU yönelişlerini (librasiyasız) ve sadeleştirilgen Kepler efemeridlerini qullana. Mars24 formulasına ve astronomy-engine astronomiya kitapçanesine qarşı teşkerilgen: Marstaki küneş vaqtı 1900–2100 yıllarında eñ çoq ≈0,5 daq. ayrıla (1800–2200 de 1 daqiqadan az, 1000–3000 yıllarında ≈5 daq.); yarıq vaqtı 1900–2200 de ≈%0,5 aniqlıqta (3000 yılğa doğru ≈%2 ge qadar); Yerdeki istansiya yükseklik açıları Mars ve Venera içün eñ çoq ≈0,04°, Yupiter, Saturn ve Ay içün ≈0,3° ayrıla (2020–2100). TT − UTC = 32,184 s + (TAI − UTC): 1972 den berli sıçrama saniyeler cedveli qullanıla (2017 den berli 69,184 s; ğayrı qoşulmaz dep farz etilip), 1972 den evel Espenak–Meeus boyunca ΔT. Haritalar şematikdir. Kolonizatsiya indeksi işaret xarakterlidir, ilmiy añlatma degil. Aqiqiy seyrüsefer içün tam sayılı efemeridler qullanıla.

## Qullanuv

`index.html` nı er bir zamanavi brauzerde açıñız (`file://` üzerinden çalışa) ya da GitHub Pages ile neşir etiñiz (iş aqımı qoşulğan: **Settings → Pages → Source: GitHub Actions**).

## İşlep çıqaruv

`index.html`, `src/template.html` (motor + interfeys, Romen tilindeki menba satırları) ve `src/i18n/` içindeki tercime lüğetlerinden yaratıla.

```bash
python3 tools/validate.py     # translations: same keys, {n} placeholders and HTML tags as the source
python3 tools/build.py        # regenerates index.html (step 1 of 2; on its own it drops the fff-info block)
node ../chiuta.github.io/fff-kit/build.mjs info . --slug orarium   # step 2: rewrites fff-info / data-fff-hash in index.html and app.json (sha256, size); needs the fff-kit from chiuta.github.io
npm install && npm test       # jsdom walk-through of every screen/body (per language), reports missing keys/errors/NaN
node tests/regression.test.mjs   # regression tests: dates/years, ICS, PWA/service worker, unique link
node tools/exercise.js index.html fr   # one language only
```

**Tercimeler.** Kodda, qullanıcığa körüngen er satır `T('Romen menba metni', …args)` kibi yazılğan; `src/i18n/keys.json` bütün açarlarnı sayıp çıqa, `tr_<lang>.json` ise er açarnıñ tercimesini saqlay. Til qoşmaq içün: onıñ yazısını `src/template.html` içindeki `LANGS` ve `UNITS` ge qoşuñız, aynı açarlarnen `tr_<lang>.json` yaratıñız, `validate.py` ve `build.py` nı çalıştırıñız. Bar olğan tercimelerge tüzetmeler pek qadirlidir. Bu README er interfeys tilinde de bar (`README.<lang>.md`); `README.md` (İngiliz tili) esas nusıhadır.

## Menbalar ve minnetdarlıq

- Proektni tuşürgen maqale: "[What time is it on the Moon…](https://www.stiripesurse.ro/cat-este-ceasul-pe-luna_3928805)" (Romen tilinde; AFP/Agerpres, stiripesurse.ro, 18.10.2026).
- Qutup ve başlanğıç meridian yönelişleri: IAU WGCCRE 2009. Ortaça Kepler elementleri: JPL (Standish). Mars vaqtı MSD/MTC: Allison & McEwen. Ay uzaqlığı serisi: J. Meeus, *Astronomical Algorithms*.
- Fizik qıymetler, yuvarlaqlanğan adet edebiyat qıymetleridir. Kolonizatsiya malümatları keyfiyetlidir ve işaret xarakterlidir.

## Deñişiklikler jurnalı

### 2.3.3 — 2026-11-18

Munaqaşalı qıyaslav teşkerüvi (astronomy-engine ve Mars24 formulasına qarşı, differensial testler, 8 tilniñ episinde bir aylanuv) ve tüzetmeler:
- İstansiya yükseklik açıları endi ekinokslar presessiyasını da özünde tuta (0,3–1,5° yañlış edi; şimdi Mars ve Venera içün ≲ 0,04°, Yupiter, Saturn ve Ay içün ≲ 0,3°).
- TT − UTC: er tarih içün sabit 69,184 s yerine, 1972 den berli sıçrama saniyeler cedveli ve ondan evel ΔT (Espenak–Meeus).
- 1–99 yılları sessizce 1901–1999 olaraq esaplanğan edi ve desteklengen aralıqtan tışqarı tarihler (275760 yılı ve soñra) istisna çıqara edi; ekisi de endi işlene ve çevirgiç “Saylanğan tarih desteklengen aralıqtan tışqarıdır.” dey.
- .ics dosyaları: `PRODID` sürümni taşıy (ORARIUM 2.3.3).
- Biricik bağlantıdaki sanlar, keri oqula bilsin dep, sade ondalıq olaraq yazıla (üstel yazılış yoq ola edi).
- PWA: saytnıñ CSP si veb-manifestke, hızmet işçisine (service worker) ve nışanlarğa izin bermey edi, bunıñ içün ilâve quruluvı ya da oflayn qullanıluvı mümkün degil edi; tüzetildi (`manifest-src`, `worker-src 'self'`, `img-src 'self'`) ve ilâveni HTTP üzerinden berip hızmet işçisini qayd etken bir test ile qaplandı.
- “Dürüst sıñırlar” endi ölçülgen aniqlıqnı köstere.
- Yañı regressiya testi `tests/regression.test.mjs` (51 teşkerüv; 2.3.2 de muvafaqiyetsiz ola).

Evelki sürümler: [`CHANGELOG.md`](CHANGELOG.md).

## Lisenziya

[MIT](LICENSE) © 2026 Alexandru-Ionuț Chiuță (Alexio).
