# ORARIUM

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Sürüm:** 2.3.4 · **Son güncelleme:** 2026-11-22

**Durum:** kararlı · **Çevrimdışı:** tam (`file://` üzerinden çalışır; “↗ TerRa” ve “↗ Bolta” bağlantıları, yalnızca tıklarsanız diğer çevrimiçi uygulamaları açar)

**Canlı uygulama:** [https://chiuta.github.io/orarium/](https://chiuta.github.io/orarium/)

**Her dünyada zaman**

**Kısa kart:** Her dünyada zaman: Ay, Mars ve tüm Güneş Sistemi için tek bir standart saniye, iki formül ve dört saat. Tek dosya, çevrimdışı, hesap gerektirmez.

Arayüz dilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**.

## Ayrıntılı açıklama

ORARIUM, Ay'da, Mars'ta, tüm gezegenlerde, cüce gezegenlerde, asteroitlerde, kuyruklu yıldızlarda ve Güneş Sistemi'nin uydularında zamanı söylemenin tutarlı tek bir yolunu öneren, tek dosyalı, çevrimdışı bir web uygulamasıdır (`index.html`; sunucu yok, hesap yok, izleme yok). Ay zamanı tartışmasından esinlenmiştir (günde ≈56 µs'lik saat farkı, bir Ay referans zaman ölçeğine ilişkin CGPM kararı ve “sıfır irtifa” ile saat ağlarına dair açık sorular).

## Fikir: dört saat, iki formül

| Saat | Yanıtladığı soru |
|---|---|
| **Standart Saat** | Orada bir atom saati ne kadar hızlı işler? SI saniyesi, cismin referans eşpotansiyel yüzeyindeki öz zaman (“Yerel Yüzey Zamanı”, TLS), Dünya'ya göre bir ρ hızıyla. |
| **Ritim Saati** | Yerel güneş gününün, her biri *P*<sub>sol</sub>/24 SI saniyelik 24 yerel saate bölünmesi; böylece öğle her dünyada 12:00'dir. |
| **Evre Saati** | Gerçek yerel saat nedir? IAU yönelimi + Kepler efemerisi (gezegenler), ortalama uzanım (Ay), MSD/MTC (Mars) ile. Başka yerlerde ritim kesindir, başlangıç ise gelenekle belirlenir. |
| **Köprü Saati** | Her mesaj (TLS, UTC, ρ) taşır; alıcı ışık süresini çıkarır ve ρ'yu uygular. |

```
ρ = (Φ⊕ − Φ_b) / c²          Φ = 3·GM☉/2a☉ + 3·GM_p/2a_s + GM_b/R + ½ω²R²
P_sol = 1 / | 1/P_sid ∓ 1/P_year |
```

## Uygulamada neler var

- **Şimdi** — 45 cisimde (gezegenler, 22 uydu, cüce gezegenler, asteroitler, bir kuyruklu yıldız, bir Venüs aerostatı) canlı yerel zaman; saat hızı ρ, gün uzunluğu, **canlı Dünya uzaklığı** (km, mil, AU, ışık saniyesi/dakikası/saati/yılı, Ay uzaklıkları) ve **gidiş-dönüş iletişim süresi** ile.
- **Cisim sayfaları** — birkaç birimde fiziksel nicelikler, saat hızı dökümü, çözümlü örnekler, bir irtifa hesaplayıcısı, kabul görmüş bir başlangıcı olmayan cisimler için saat başlangıcının sabitlenmesi ve bir kolonizasyon değerlendirmesi.
- **Yöntem** — dört saat, formüller, Ay'ın günde +56 µs'sinin canlı yeniden hesabı, açık sorulara yanıtlar, dürüst sınırlar.
- **Dönüştürücü** — herhangi bir cisim ve boylam için, herhangi bir Dünya saat dilimiyle “… burada iken orada saat kaç?” (yaz saati uygulaması boşlukları/çakışmaları işaretlenir).
- **Koloniler** — kolonizasyon adaylarının kullanıcı ağırlıklı, gösterge niteliğinde sıralaması (7 etken, yaşamsal etken eşiği).
- **Haritalar** — her cisim için, gün/gece terminatörü, Dünya referans saatine göre yerel zaman ve bir sonraki yerel öğle ile birlikte, en uygun kolonizasyon bölgelerinin şematik haritaları.
- **İletişim** — her cisimde yerel gece yarısının ne zaman olduğu (referans zamanınızda ve UTC'de) ile Dünya–cisim iletim penceresi (seçilen yer istasyonu, cisim üzerinde seçilen nokta, ışık süresi dahil) ve bağlantının kesildiği güneş kavuşumu dönemleri.
- **Cisimler arası iletişim** — herhangi bir cisim çifti için (yalnızca Dünya ile değil): her birinin diğerini ufkun üzerinde gördüğü iletişim penceresi, ışık süresi ve güneş kavuşumu dönemleri; ayrıca artık her cisim kendi yerel öğlesini (12:00) de gösterir.
- **TerRa bağlantısı** — hesaplanan her gece yarısı / öğle ve cisim sayfasında “↗ TerRa” düğmeleri: [TerRa](https://chiuta.github.io/TerRa/) uygulamasını o anda, Dünya için 3B küre ya da seçilen cisimden görülen gökyüzü ile açarlar (benzersiz bağlantı). Bağlantı 44 cismin tamamını kapsar (Phobos, Charon, Ceres, Eris, Bennu vb. dahil) ve çift iletişim penceresinde de her uç için bir “↗ TerRa” bağlantısı vardır.
- **Benzersiz bağlantı ve iki yönlü TerRa bağlantısı** — "🔗 Benzersiz bağlantı" düğmesi geçerli görünümü (sekme, cisim, sabit an, istasyon, cisim çifti, güneş eşiği) kopyalar; [TerRa](https://chiuta.github.io/TerRa/) cismi, zamanı ve iletim penceresini sizin buradaki konumunuzdan açar.
- **Bolta ve .ics** — "↗ Bolta", seçilen istasyon için (sabit anda ya da canlı) çevrimdışı planetaryum [Bolta](https://chiuta.github.io/apps/Bolta/) uygulamasını açar; herhangi iki cisim için "📅 Export windows as .ics", sonraki iletişim pencerelerini ve güneş kavuşumu kesintisini Orar'a ya da herhangi bir takvime aktarılabilen RFC 5545 takvimi (UTC) olarak indirir. TerRa'ya giden "Now" bağlantıları artık zamanı dondurmaz.
- **Toplantı planlayıcı (2.0)** — herhangi bir cisim çifti için (ör. Dünya–Mars): seçilen uzunluktaki bir toplantının her iki uçta yerel çalışma saatleri içine sığdığı aralıklar; bağlantının açık olması (güneş kavuşumu olmaması) ve sinyal gecikmesi (tek yön ve gidiş-dönüş) hesaba katılır; her ucun kalkış ve varıştaki yerel zamanını gösterir. Gösterge niteliğindedir, gerçek operasyonlar için değildir.
- **Senaryolar** — somut örnekler (Apollo 11 alanı, Jezero, Titan, Bennu, Venüs, Merkür, Plüton–Charon, gidiş-dönüş tablosu).
- **Dünya referans saati** — UTC ya da herhangi bir IANA saat dilimi (ör. Bükreş); her yerde kullanılır.

## Dürüst sınırlar

Hesap birinci mertebedendir (Güneş + ana gezegen + yüzey + dönme; yörüngeler ortalamada dairesel). Mars için ≈488 µs/gün verir; literatürdeki tam modeller ise ≈477 µs/gün verir ve basıklıktan (eksantriklik) kaynaklanan yüzlerce µs'lik dönemsel değişimler vardır. “Gerçek” zamanlar, ortalama IAU yönelimlerini (librasyonlar olmadan) ve basitleştirilmiş Kepler efemerislerini kullanır. Mars24 formülüne ve astronomy-engine astronomi kütüphanesine karşı denetlenmiştir: Mars'taki güneş zamanı 1900–2100 arasında en fazla ≈0,5 dk sapar (1800–2200'de 1 dakikanın altında, 1000–3000 yıllarında ≈5 dk); ışık süresi 1900–2200 arasında ≈%0,5 doğrulukla hesaplanır (3000. yıla doğru ≈%2'ye kadar); Dünya'daki istasyon yükseklik açıları Mars ve Venüs için en fazla ≈0,04°, Jüpiter, Satürn ve Ay için ≈0,3° farklıdır (2020–2100). TT − UTC = 32,184 s + (TAI − UTC): 1972'den itibaren artık saniye tablosu kullanılır (2017'den beri 69,184 s; bundan sonra artık saniye eklenmeyeceği varsayılarak), 1972'den önce Espenak–Meeus'a göre ΔT. Haritalar şematiktir. Kolonizasyon endeksi gösterge niteliğindedir, bilimsel bir değerlendirme değildir. Gerçek seyrüsefer için tam sayısal efemerisler kullanılır.

## Kullanım

`index.html` dosyasını herhangi bir modern tarayıcıda açın (`file://` üzerinden çalışır) ya da GitHub Pages ile yayımlayın (bir iş akışı dahildir: **Settings → Pages → Source: GitHub Actions**).

## Geliştirme

`index.html`, `src/template.html` (motor + arayüz, Romence kaynak dizeleri) ve `src/i18n/` içindeki çeviri sözlüklerinden üretilir.

```bash
python3 tools/validate.py     # translations: same keys, {n} placeholders and HTML tags as the source
python3 tools/build.py        # regenerates index.html (step 1 of 2; on its own it drops the fff-info block)
node ../chiuta.github.io/fff-kit/build.mjs info . --slug orarium   # step 2: rewrites fff-info / data-fff-hash in index.html and app.json (sha256, size); needs the fff-kit from chiuta.github.io
npm install && npm test       # jsdom walk-through of every screen/body (per language), reports missing keys/errors/NaN
node tests/regression.test.mjs   # regression tests: dates/years, ICS, PWA/service worker, unique link
node tools/exercise.js index.html fr   # one language only
```

**Çeviriler.** Kodda, kullanıcıya görünen her dize `T('Romence kaynak metin', …args)` biçimindedir; `src/i18n/keys.json` tüm anahtarları listeler, `tr_<lang>.json` ise her anahtarın çevirisini tutar. Bir dil eklemek için: girdisini `src/template.html` içindeki `LANGS` ve `UNITS`'e ekleyin, aynı anahtarlarla `tr_<lang>.json` oluşturun, `validate.py` ve `build.py` çalıştırın. Mevcut çevirilere yönelik düzeltmeler çok makbuldür. Bu README her arayüz dilinde de mevcuttur (`README.<lang>.md`); `README.md` (İngilizce) başvuru sürümüdür.

## Kaynaklar ve katkılar

- Projeyi tetikleyen makale: "[What time is it on the Moon…](https://www.stiripesurse.ro/cat-este-ceasul-pe-luna_3928805)" (Romence; AFP/Agerpres, stiripesurse.ro, 18.10.2026).
- Kutup ve başlangıç meridyeni yönelimleri: IAU WGCCRE 2009. Ortalama Kepler elemanları: JPL (Standish). Mars zamanı MSD/MTC: Allison & McEwen. Ay uzaklığı serisi: J. Meeus, *Astronomical Algorithms*.
- Fiziksel değerler, yuvarlanmış olağan literatür değerleridir. Kolonizasyon verileri niteldir ve gösterge niteliğindedir.

## Değişiklik günlüğü

### 2.3.3 — 2026-11-18

Çekişmeli karşılaştırmalı denetim (astronomy-engine ve Mars24 formülüne karşı, diferansiyel testler, 8 dilin tümünde bir tur) ve düzeltmeler:
- İstasyon yükseklik açıları artık ekinokslerin presesyonunu içeriyor (0,3–1,5° hatalıydı; şimdi Mars ve Venüs için ≲ 0,04°, Jüpiter, Satürn ve Ay için ≲ 0,3°).
- TT − UTC: her tarih için sabit 69,184 s yerine, 1972'den itibaren artık saniye tablosu ve ondan önce ΔT (Espenak–Meeus).
- 1–99 yılları sessizce 1901–1999 olarak hesaplanıyordu ve desteklenen aralığın ötesindeki tarihler (275760 yılı ve sonrası) istisna fırlatıyordu; ikisi de artık ele alınıyor ve dönüştürücü “Seçilen tarih desteklenen aralığın dışında.” diyor.
- .ics dosyaları: `PRODID` sürümü taşır (ORARIUM 2.3.3).
- Benzersiz bağlantıdaki sayılar, geri okunabilsin diye düz ondalık olarak yazılır (üstel gösterim kayboluyordu).
- PWA: sayfanın CSP'si web manifestosuna, hizmet çalışanına (service worker) ve simgelere izin vermiyordu, bu yüzden uygulama yüklenemiyor ya da çevrimdışı kullanılamıyordu; düzeltildi (`manifest-src`, `worker-src 'self'`, `img-src 'self'`) ve uygulamayı HTTP üzerinden sunup hizmet çalışanını kaydeden bir testle kapsandı.
- “Dürüst sınırlar” artık ölçülen doğruluğu belirtiyor.
- Yeni regresyon testi `tests/regression.test.mjs` (51 denetim; 2.3.2'de başarısız olur).

Önceki sürümler: [`CHANGELOG.md`](CHANGELOG.md).

## Lisans

[MIT](LICENSE) © 2026 Alexandru-Ionuț Chiuță (Alexio).
