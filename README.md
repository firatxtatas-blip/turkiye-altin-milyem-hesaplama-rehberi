Türkiye Altın Milyem, Darphane Ziynet Standartları ve Gram Altın Hesaplama Rehberi

Türkiye kıymetli madenler piyasasında kullanılan Darphane ziynet altın ağırlıkları, ayar / milyem (saflık) katsayıları, uluslararası spot gram altın formülü ve alış-satış makası (%) hesaplama yöntemlerini geliştiriciler ve finansal veri araçları için tek yerde toplayan açık kaynak başvuru rehberidir.

Canlı Referans Uygulama: Bu formüllerin ve standartların canlı piyasa verileriyle reklamsız çalışan örneğini Piyasanomi Gram Altın Fiyatı, Çeyrek Altın Fiyatı ve Canlı Altın Fiyatları Tablosu sayfalarında inceleyebilirsiniz.

1. Spot Gram Altın Hesaplama Formülü

Uluslararası piyasalarda altın 1 troy ons (XAU) cinsinden fiyatlanır ve 1 troy ons = 31,1034768 gram saf (24 ayar) altına eşittir.

text
Spot Gram Altın (TRY) = (Ons Altın [XAU/USD] ÷ 31.1034768) × Dolar/TL [USD/TRY]
Ekran (Spot) Fiyatı ile Kapalıçarşı Fiziki Fiyatı Neden Farklıdır?
Uluslararası Spot Kur: İşçiliksiz, primsiz ve nakliye maliyetsiz ham kağıt/ekran baz fiyatıdır.
Kapalıçarşı / Fiziki Serbest Piyasa Kuru: Ham spot fiyatın üzerine yurt içi külçe tedarik primi, rafineri paketleme maliyeti, sigortalı lojistik ve piyasa içi nakit arz-talep makası eklenerek oluşur.
TCMB Gösterge Bazlı Referans: Ons altının Türkiye Cumhuriyet Merkez Bankası günlük gösterge USD/TRY kuruyla çarpılmasıyla bulunur.

Detaylı üç katmanlı fiyatlama yaklaşımı için: Piyasanomi Veri Metodolojisi.

2. Darphane Resmi Ziynet Altın Standartları

Hazine ve Maliye Bakanlığı Darphane ve Damga Matbaası Genel Müdürlüğü tarafından basılan tüm standart ziynet ve meskuk altınları 22 ayar (916 milyem) saflıktadır.

Altın Türü	Ayar / Milyem	Brüt Ağırlık (Kulpsuz)	Saf (24K) Altın İçeriği	Çeyrek Eşdeğeri
Çeyrek Altın (Ziynet)	22K (916)	1,754 g	1,6065 g	1,00
Yarım Altın (Ziynet)	22K (916)	3,508 g	3,2130 g	2,00
Tam Altın (Ziynet Lirası)	22K (916)	7,016 g	6,4260 g	4,00
Cumhuriyet Altını (Ata Lira)	22K (916)	7,216 g	6,6140 g	≈ 4,11
Gremse Altın (2,5'luk Ziynet)	22K (916)	17,540 g	16,0650 g	10,00
Reşat / Hamit Altını	22K (916)	7,200 g	6,5952 g	≈ 4,10

Not: Yeni tarihli ve eski tarihli çeyrek/tam altınların brüt ağırlığı ve 916 milyem saflığı birebir aynıdır; aradaki küçük fiyat farkı yalnızca içinde bulunulan yılın yeni basım priminden kaynaklanır. Kulp (halka) standart ağırlığa dahil değildir.

3. Ayar ve Milyem (Saflık) Katsayıları
Ayar	Milyem	1 Gramdaki Saf Altın	Yaygın Kullanım
24 Ayar (Has / Kesme)	999.9	0,9999 g	Çekili/kesme has altın, yatırım külçesi
24 Ayar (Paketli Gram)	995 / 999.9	0,9950 – 0,9999 g	Rafineri sertifikalı paketli gram altın
22 Ayar	916	0,9160 g	Ziynet altınları ve işçiliksiz bilezik
18 Ayar	750	0,7500 g	Mücevher ve tasarım takılar
14 Ayar	585	0,5850 g	Günlük yüzük, zincir ve bileklik
8 Ayar	333	0,3330 g	Ekonomik takı grubu

Makinece okunabilir tam standart listesi bu repodaki gold-standards.json dosyasında yer alır.

4. Alış-Satış Makası (%) ve Başabaş Hesabı

Bir kuyumcunun veya bankanın sunduğu kurun makas maliyetini ölçmek için:

text
Makas (TL)   = Satış Fiyatı - Alış Fiyatı
Makas (%)    = ((Satış Fiyatı - Alış Fiyatı) ÷ Alış Fiyatı) × 100
Başabaş Artış = Yatırımın kâra geçmesi için alış kurunun en az satın alınan satış kurunu aşması gerekir.
5. Geliştiriciler İçin Hazır Kod Örnekleri
JavaScript (ES6+)
javascript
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
// Örnek: Çeyrek altın içindeki saf altın ham değeri
const spotGram = calculateSpotGramTry(3540.0, 50.6);
console.log("Spot Gram (TRY):", spotGram);
console.log("Çeyrek Saf Değer:", calculatePureGoldValue(1.754, 916, spotGram));
C# (.NET)
csharp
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
6. Web Siteleri İçin Ücretsiz Gömülebilir Canlı Altın Bandı (Widget)

Blog, haber sitesi veya kuyumcu sayfalarında reklamsız canlı gram ve çeyrek altın bandı göstermek için tek satırlık iframe kodu kullanılabilir:

html
<iframe
  src="https://piyasanomi.com/widget/gram-altin"
  width="100%"
  height="68"
  style="border:0;overflow:hidden;"
  loading="lazy"
  title="Piyasanomi Canlı Gram Altın">
</iframe>
Kaynaklar ve Canlı Araçlar
Canlı 24 Ayar Gram Altın, 4 Kanallı Maliyet ve Makas Testi: https://piyasanomi.com/gram-altin-fiyati
Canlı Çeyrek Altın, Düğün Bütçesi ve 1,6065 g Saf Değer: https://piyasanomi.com/ceyrek-altin-fiyati
Canlı Cumhuriyet Altını (Ata Lira) ve Tam Ziynet Simülatörü: https://piyasanomi.com/cumhuriyet-altini-fiyati
Canlı Gram Gümüş (999/925 Ayar) ve Altın/Gümüş Rasyosu: https://piyasanomi.com/gram-gumus-fiyati
22 Ayar Bilezik Bozdurma ve 14–18 Ayar Hesaplama: https://piyasanomi.com/22-ayar-bilezik-fiyati-hesaplama
Banka Altın Makas Saatleri ve Kayıp Hesaplayıcı: https://piyasanomi.com/banka-altin-makas-saatleri
Cumhuriyet Altını ile Tam Altın Farkı (Ata vs Ziynet): https://piyasanomi.com/blog/cumhuriyet-altini-ile-tam-altin-farki
Eski ve Yeni Çeyrek Altın Farkı & Basım Primi Hesaplayıcı: https://piyasanomi.com/blog/eski-ve-yeni-ceyrek-altin-farki
Canlı Altın / Gümüş Rasyosu (XAU/XAG) ve Geçiş Simülatörü: https://piyasanomi.com/altin-gumus-rasyosu-nedir-canli
Altın Alım Gücü ve 2016–2025 Asgari Ücret Karşılığı Arşivi: https://piyasanomi.com/altin-enflasyon-ve-alim-gucu
Aralık 2026 Kapalıçarşı Fiziki Prim ve Banka Makası Raporu: https://piyasanomi.com/blog/kapalicarsi-makas-raporu
Kredi Kartı ile Altın Alınır mı? Komisyon, Taksit ve Yasal Kurallar: https://piyasanomi.com/blog/kredi-karti-ile-altin-alinir-mi
Suudi Riyali Kuru (SAR/TRY) ve TCMB Efektif Karşılaştırması: https://piyasanomi.com/suudi-riyali
Gürcistan Larisi Kuru (GEL/TRY) Canlı Alış-Satış ve Çevirici: https://piyasanomi.com/gurcistan-larisi
Kapalıçarşı ve Serbest Piyasa 15 Kalem Canlı Altın Tablosu: https://piyasanomi.com/canli-altin-fiyatlari
Makinece Okunabilir Darphane Standartları (JSON): https://piyasanomi.com/veri/darphane-standartlari.json
TCMB Günlük Gösterge Kurları: https://www.tcmb.gov.tr/kurlar/today.xml
Darphane ve Damga Matbaası Genel Müdürlüğü: https://www.darphane.gov.tr/
Borsa İstanbul Kıymetli Madenler Piyasası: https://www.borsaistanbul.com/
Yasal Uyarı

Bu depoda yer alan tüm formüller, tablolar ve kod örnekleri yalnızca teknik ve eğitici bilgilendirme amaçlıdır; yatırım tavsiyesi değildir (YTD).

Lisans

MIT License — özgürce kullanabilir, projelerinize uyarlayabilirsiniz.
