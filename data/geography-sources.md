# Coğrafi verilerin kaynakları

Yöre Atlası 1.0.0, Türkiye için 81 il ve 973 ilçenin etkileşimli sınırlarını sunar. Yerleşim katmanında 29.635 mahalle ile 17.855 köyün konumu bulunur. Her ilçede en az bir eşleşmiş yerleşim vardır.

## Veri ve atıf

- Sınırlar ve konumlar © OpenStreetMap katkıcıları. Bu dizindeki türetilmiş coğrafi veritabanı ODbL 1.0 lisansıyla sunulur. [OpenStreetMap telif bilgisi](https://www.openstreetmap.org/copyright) · [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/) · [Database Contents License](https://opendatacommons.org/licenses/dbcl/1-0/)
- Veri derlemesi Topografya Açık Veri v2026.12.0 sürümünden alınmıştır. OSM görüntüsünün tarihi 1 Aralık 2026'dır. Kaynak, kara sınırlarına kırpılmış ve ortak kenarları korunarak genelleştirilmiş WGS84 geometrileri sağlar. [Sabitlenmiş kaynak sürümü](https://github.com/topografya/veri/tree/253c24d5c901f72979250c311da0c3c934dcc689) · [Üretim yöntemi](https://github.com/topografya/veri) · [Kaynak lisansları](https://github.com/topografya/veri/blob/253c24d5c901f72979250c311da0c3c934dcc689/LISANS.md)
- Yerleşim adları ve sınıflandırması ile ilçe adları TÜİK Adrese Dayalı Nüfus Kayıt Sistemi Sonuçları, 2025 sürümüne dayanır. Yerleşimler ilçe içindeki OSM nesneleriyle eşleştirilmiştir. [TÜİK Veri Portalı](https://veriportali.tuik.gov.tr/) · [Yerleşimlere ait eşleştirme raporu](https://github.com/topografya/veri/tree/253c24d5c901f72979250c311da0c3c934dcc689/rapor/mahalle)

## Kapsam ve ölçek

İllerin ülke görünümündeki genelleştirme toleransı yaklaşık 500 metre, ilçelerin ayrıntı görünümündeki toleransı yaklaşık 30 metredir. Etiket konumları ilgili geometrinin en büyük parçasında yer alır. Bu noktalar il ve ilçe merkezi koordinatlarından farklı olabilir. Sınırlar eğitim ve keşif amaçlıdır. Hukuki işlemlerde resmî kadastro ve idari kayıtlar esas alınır.

Yerleşimler kaynakta belirtilen nokta veya poligon içi temsil noktasıyla gösterilir. Kırsal bir yerleşim resmî kayıtlarda mahalle olabilir. Yerleşim türü TÜİK kaydını izler. 50.437 birimden 2.795'inin konumu eşleşmemiştir. 152 birim için birden fazla coğrafi aday bulunmuştur. Atlas bu 2.947 birime konum atamaz. Yerleşimin `osm` alanı nesnenin OpenStreetMap kimliğini, `districtId` üst ilçenin OSM ilişki numarasını taşır. Köy ve mahalle kimliklerindeki ilk harf, ayrı TÜİK kimlik aralıklarını ayırt eder.

## Doğrulama ve yeniden üretim

Üretim betiği 01–81 il kodlarını, 973 benzersiz ilçe kimliğini, her ilçenin üst ilini, kapalı halkaları, geometri geçerliliğini ve yerleşimlerin üst ilçe konumuyla uyumunu denetler. İlçe geometrilerinin alan toplamı ile birleşim alanı arasındaki farkın %0,01'i, ayrıntılı il geometrisiyle simetrik farkının %0,1'i aşması hatadır. Kaynaktaki bir ilçe geometrisinde GEOS ile poligon onarımı uygulanmıştır. Alan değişiminin %0,1'i aşmadığı doğrulanmıştır.

Kaynak arşivinin SHA-256 özeti `478c26bb4022591d2dfccd2f550c3c526515da7eb6491380b36135ad145187c1` değeridir. Python 3 ve Shapely 2.1.2 ile proje kökünden çalıştırılabilir.

```sh
curl -fL https://codeload.github.com/topografya/veri/tar.gz/253c24d5c901f72979250c311da0c3c934dcc689 -o /tmp/yore-veri.tar.gz
tar -xzf /tmp/yore-veri.tar.gz -C /tmp
python scripts/build-geography.py /tmp/veri-253c24d5c901f72979250c311da0c3c934dcc689
```
