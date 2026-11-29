# 0001 Mimari: batch, streaming ve tablo formatı

Durum: Önerildi
Tarih: 23 Kasım 2026

## Bağlam

<!-- Kararı gerektiren durum: kaynaklar, tüketiciler, gecikme ihtiyaçları ve kısıtlar. -->

## Karar
Structured Streaming ve Kafka ile Durak Yoğunluğu Raporu alınacak. 
Aylık Hat Raporu ise batch ile bronze, silver ve gold katmanlarından geçer. 
Her iki raporda iceberg tablolarına yazılacak ve katalog olarak polaris kullanılacak.  

Dersteki: Aylık dosyalar batch olarak bronze, silver ve gold
katmanlarından geçer. Geçiş olayları Kafka ve
Structured Streaming ile aynı kataloğa yazılır.
Tablo formatı Iceberg, katalog Polaris olur.
<!-- Seçilen yol, tek cümleyle: batch ve streaming bileşenleri, tablo formatı ve katalog. -->

## Gerekçe
Durak yoğunluğu raporu maksimum 5 dakikalık gecikme ile alınacak. 
Aylık hat raporu her ayın ilk iş günü alınacak. 

Dersteki: Aylık rapor bir gün gecikmeyi kabul eder.
Durak yoğunluğu en geç 5 dakikada güncellenir.
DuckDB ve Spark aynı tabloları okur ve yazar.
<!-- Ölçülebilir ihtiyaçlar ve elenen seçenekler. -->

## Sonuçlar

<!-- Kararın getirdiği iş, maliyet ve risk. -->
