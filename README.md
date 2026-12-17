# Türkiye Altın Milyem, Darphane Ziynet Standartları ve Gram Altın Hesaplama Rehberi

Türkiye kıymetli madenler piyasasında kullanılan Darphane ziynet altın ağırlıkları, ayar / milyem (`0,916`) saflık katsayıları, uluslararası spot gram altın formülü ve alış-satış makası (%) hesaplama yöntemlerini geliştiriciler ve finansal veri araçları için tek yerde toplayan açık kaynak başvuru rehberidir.

**Gösterge Veri Uygulaması:** Bu formüllerin ve Darphane standartlarının ücretsiz uluslararası referans akışları (Binance, Swissquote), TCMB/NBG bültenleri ve model bazlı makas katsayılarıyla çalışan reklamsız örneğini [Piyasanomi Gram Altın Fiyatı](https://piyasanomi.com/gram-altin-fiyati), [Çeyrek Altın Fiyatı](https://piyasanomi.com/ceyrek-altin-fiyati) ve [Altın Fiyatları Tablosu](https://piyasanomi.com/canli-altin-fiyatlari) sayfalarında inceleyebilirsiniz.

---

## 1. Spot Gram Altın Hesaplama Formülü

Uluslararası piyasalarda altın 1 troy ons (`XAU`) cinsinden fiyatlanır ve `1 troy ons = 31,1034768 gram` saf (24 ayar) altına eşittir.

```text
Spot Gram Altın (TRY) = (Ons Altın [XAU/USD] ÷ 31.1034768) × Dolar/TL [USD/TRY]
```

### Ekran (Spot) Fiyatı ile Serbest Piyasa Fiziki Gösterge Fiyatı Neden Farklıdır?
- **Uluslararası Spot Kur:** İşçiliksiz, primsiz ve nakliye maliyetsiz ham ekran baz fiyatıdır.
- **Model Bazlı Fiziki / Serbest Piyasa Gösterge Fiyatı:** Ham spot fiyatın üzerine yurt içi külçe tedarik primi, rafineri paketleme maliyeti ve tipik piyasa alış-satış makas katsayılarının yansıtıldığı gösterge değerdir (gerçek gişe fiyatı kurumdan kuruma değişir).
- **TCMB Gösterge Bazlı Referans:** Ons altının Türkiye Cumhuriyet Merkez Bankası günlük gösterge USD/TRY kuruyla çarpılmasıyla bulunur.

Detaylı veri kaynakları ve metodoloji için: [Piyasanomi Veri Metodolojisi](https://piyasanomi.com/hakkimizda)

---

## 2. Darphane Resmî Ziynet Altın Standartları (`0,916` Tek Milyem)

Hazine ve Maliye Bakanlığı [Darphane ve Damga Matbaası Genel Müdürlüğü](https://www.darphane.gov.tr/) tarafından basılan tüm standart ziynet ve meskuk altınları **22 ayar (`0,916` milyem)** saflıktadır.

| Altın Türü | Ayar / Milyem | Brüt Ağırlık (Kulpsuz) | Saf (24K) Altın İçeriği | Çap | Çeyrek Eşdeğeri |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Çeyrek Altın (Ziynet) | 22K (916) | 1,754 g | **1,607 g** (`1,6067 g`) | 18 mm | 1,00 |
| Yarım Altın (Ziynet) | 22K (916) | 3,508 g | **3,213 g** (`3,2133 g`) | 22 mm | 2,00 |
| Tam Altın (Ziynet Lirası) | 22K (916) | 7,016 g | **6,427 g** (`6,4267 g`) | 30 mm | 4,00 |
| Cumhuriyet Altını (Ata Lira) | 22K (916) | 7,216 g | **6,610 g** (`6,6099 g`) | 22 mm | ≈ 4,11 |
| Gremse Altın (2,5'luk Ziynet) | 22K (916) | 17,540 g | **16,067 g** (`16,0666 g`) | **40 mm** | 10,00 |
| Reşat / Hamit Altını | 22K (916) | 7,200 g | **6,595 g** (`6,5952 g`) | 22 mm | ≈ 4,10 |

> **Önemli Farklar:**
> - Cumhuriyet (Ata) altını ile Tam Ziynet arasındaki fark **0,200 g brüt = 0,183 g has altındır** (`0,200 × 0,916 = 0,1832 g`; 20 adette `4,00 g` brüt = `3,664 g` has altın).
> - Yeni tarihli ve eski tarihli çeyrek/tam altınların brüt ağırlığı ve `916` milyem saflığı birebir aynıdır; aradaki fark yalnızca basım/talep priminden kaynaklanır. Kulp (halka) standart ağırlığa dahil değildir.

---

## 3. Ayar ve Milyem (Saflık) Katsayıları

| Ayar | Milyem | 1 Gramdaki Saf Altın | Yaygın Kullanım |
| :--- | :---: | :---: | :--- |
| 24 Ayar (Has / Kesme) | 999,9 | 0,9999 g | Çekili/kesme has altın, yatırım külçesi |
| 24 Ayar (Paketli Gram) | 995 / 999,9 | 0,9950 – 0,9999 g | Rafineri sertifikalı paketli gram altın |
| 22 Ayar | 916 | 0,9160 g | Ziynet altınları ve işçiliksiz bilezik |
| 18 Ayar | 750 | 0,7500 g | Mücevher ve tasarım takılar |
| 14 Ayar | 585 | 0,5850 g | Günlük yüzük, zincir ve bileklik |
| 8 Ayar | 333 | 0,3330 g | Ekonomik takı grubu |

Makinece okunabilir tam standart listesi bu repodaki [`gold-standards.json`](./gold-standards.json) dosyasında ve [piyasanomi.com/veri/darphane-standartlari.json](https://piyasanomi.com/veri/darphane-standartlari.json) adresinde yer alır.

---

## 4. Alış-Satış Makası (%) ve Başabaş Hesabı

Bir kuyumcunun veya bankanın sunduğu kurun makas maliyetini ölçmek için:

```text
Makas (TL)    = Satış Fiyatı - Alış Fiyatı
Makas (%)     = ((Satış Fiyatı - Alış Fiyatı) ÷ Alış Fiyatı) × 100
Başabaş Artış = Alış kurunun en az satın alınan satış kurunu (bankada +%0,2 BSMV dahil) aşması gerekir
```

*(Bankalarda en dar makas genellikle **hafta içi 10:00 – 17:30** aralığında görülür; resmî ve dini bayram tatilleri hariçtir.)*

---

## 5. Geliştiriciler İçin Hazır Kod Örnekleri

### JavaScript (ES6+)
```javascript
const OUNCE_TO_GRAM = 31.1034768;

function calculateSpotGramTry(onsUsd, usdTry) {
  return Number(((onsUsd / OUNCE_TO_GRAM) * usdTry).toFixed(2));
}

function calculatePureGoldValue(grossGrams, finenessPerThousand, hasGramTry) {
  const pureGrams = grossGrams * (finenessPerThousand / 1000);
  return {
    pureGrams: Number(pureGrams.toFixed(4)),
    rawValueTry: Number((pureGrams * hasGramTry).toFixed(2)),
  };
}

function calculateSpreadPct(buyPrice, sellPrice) {
  if (buyPrice <= 0) return 0;
  return Number((((sellPrice - buyPrice) / buyPrice) * 100).toFixed(2));
}

// Örnek: Çeyrek altın içindeki saf altın ham değeri (1,754 × 0,916 = 1,6067 g)
const spotGram = calculateSpotGramTry(3540.0, 50.6);
console.log("Spot Gram (TRY):", spotGram);
console.log("Çeyrek Saf Değer:", calculatePureGoldValue(1.754, 916, spotGram));
```

### C# (.NET)
```csharp
public static class TurkishGoldMath
{
    public const decimal OunceToGram = 31.1034768m;
    public const decimal CeyrekGrossGrams = 1.754m;
    public const decimal Fineness22K = 0.916m;

    public static decimal SpotGramTry(decimal onsUsd, decimal usdTry) =>
        Math.Round((onsUsd / OunceToGram) * usdTry, 2);

    public static decimal SpreadPercent(decimal buy, decimal sell) =>
        buy <= 0m ? 0m : Math.Round(((sell - buy) / buy) * 100m, 2);

    public static decimal PureGoldGrams(decimal grossGrams, decimal finenessRatio) =>
        Math.Round(grossGrams * finenessRatio, 4);
}
```

---

## 6. Web Siteleri İçin Ücretsiz Gömülebilir Gram Altın Bandı (Widget)

Blog, haber sitesi veya kuyumcu sayfalarında reklamsız gram ve çeyrek altın gösterge bandı eklemek için tek satırlık iframe kodu kullanılabilir:

```html
<iframe
  src="https://piyasanomi.com/widget/gram-altin"
  width="100%"
  height="68"
  style="border:0;overflow:hidden;"
  loading="lazy"
  title="Piyasanomi Gram Altın Gösterge Bandı">
</iframe>
```

---

## Kaynaklar ve Hesaplama Araçları

- [24 Ayar Gram Altın Fiyatı, 4 Kanallı Maliyet ve Makas Testi](https://piyasanomi.com/gram-altin-fiyati)
- [Çeyrek Altın Fiyatı, Düğün Bütçesi ve 1,607 g Has Değer](https://piyasanomi.com/ceyrek-altin-fiyati)
- [Cumhuriyet Altını (Ata Lira) ve Tam Ziynet Simülatörü](https://piyasanomi.com/cumhuriyet-altini-fiyati)
- [Gram Gümüş Fiyatı (999/925 Ayar) ve Altın/Gümüş Rasyosu](https://piyasanomi.com/gram-gumus-fiyati)
- [22 Ayar Bilezik Bozdurma ve 14–18–8 Ayar Hesaplama](https://piyasanomi.com/22-ayar-bilezik-fiyati-hesaplama)
- [Banka Altın Makas Saatleri (10:00–17:30) ve Kayıp Hesaplayıcı](https://piyasanomi.com/banka-altin-makas-saatleri)
- [Cumhuriyet Altını ile Tam Altın Farkı (0,183 g Has Altın)](https://piyasanomi.com/blog/cumhuriyet-altini-ile-tam-altin-farki)
- [Eski ve Yeni Çeyrek Altın Farkı & Basım Primi Hesaplayıcı](https://piyasanomi.com/blog/eski-ve-yeni-ceyrek-altin-farki)
- [Altın / Gümüş Rasyosu (XAU/XAG) ve Başabaş Geçiş Simülatörü](https://piyasanomi.com/altin-gumus-rasyosu-nedir-canli)
- [Altın Alım Gücü ve 2016–2026 Asgari Ücret Karşılığı Arşivi](https://piyasanomi.com/altin-enflasyon-ve-alim-gucu)
- [Altın ve Dövizde Alış-Satış Makas Rehberi ve Model Bazlı Maliyet Analizi](https://piyasanomi.com/blog/kapalicarsi-makas-raporu)
- [Kredi Kartı ile Altın Alınır mı? Komisyon, Taksit ve Yasal Kurallar](https://piyasanomi.com/blog/kredi-karti-ile-altin-alinir-mi)
- [Suudi Riyali Kuru (SAR/TRY) ve TCMB Efektif Karşılaştırması](https://piyasanomi.com/suudi-riyali)
- [Gürcistan Larisi Kuru (GEL/TRY) ve NBG Referans Çevirici](https://piyasanomi.com/gurcistan-larisi)
- [Serbest Piyasa 15 Kalem Gösterge Altın Tablosu](https://piyasanomi.com/canli-altin-fiyatlari)
- [Makinece Okunabilir Darphane Standartları (JSON)](https://piyasanomi.com/veri/darphane-standartlari.json)
- [Veri Metodolojisi ve Künye](https://piyasanomi.com/hakkimizda)
- [TCMB Günlük Gösterge Kurları](https://www.tcmb.gov.tr/kurlar/today.xml)
- [T.C. Darphane ve Damga Matbaası Genel Müdürlüğü](https://www.darphane.gov.tr/)
- [Borsa İstanbul Kıymetli Madenler Piyasası](https://www.borsaistanbul.com/)

---

## Editör ve Yasal Uyarı

- **Derleyen:** Fırat Tataş — Piyasanomi.com Kurucusu ve Veri Editörü
- **Son Güncelleme:** 17 Aralık 2026
- **Yasal Uyarı:** Bu depoda yer alan tüm formüller, tablolar ve kod örnekleri yalnızca teknik ve eğitici bilgilendirme amaçlıdır; yatırım tavsiyesi değildir (YTD).

## Lisans

[MIT License](./LICENSE) — özgürce kullanabilir, projelerinize uyarlayabilirsiniz.
