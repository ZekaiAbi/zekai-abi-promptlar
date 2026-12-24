# Opus 5.5 mi, Opus 5.6 mı? · Kör test promptları

İki modele aynı promptları verdik, her işi üçer kez yaptırdık, sonuçları model adını görmeden seçtik.
Video: [Opus 5.6'yı Gözüm Kapalı Seçer miyim?](https://youtu.be/G-Bq0Xm7qOY)

**Koşullar**
- Araç: Claude Code 2.1.355, 23 Aralık 2026
- Modeller: Claude Opus 5.5 ve Claude Opus 5.6, ikisi de orta (`medium`) çaba ayarında
- Her deneme boş klasörde ve yeni oturumda; kişisel ayarlar ve hafıza kapalı

## 1 · 3D sahil kasabası

```
Tarayıcıda açılan tek bir HTML dosyası yap: küçük bir 3D sahil kasabası. Fareyle etrafında dönebileyim. Bir sürgüyle saati değiştirebileyim; gündüzden geceye geçerken güneş batsın, evlerin ve sokak lambalarının ışıkları yansın.
```

Baktığımız dört şey: hatasız açılıyor mu, fareyle dönüyor mu, sürgü geceyi getiriyor mu, ışıklar yanıyor mu?

## 2 · Çalışan mekanik saat

```
Tarayıcıda açılan tek bir HTML dosyası yap: içi görünen, çalışan bir 3D mekanik saat. Dişliler gerçekten birbirini döndürsün, akrep ve yelkovan bu dişlilere bağlı olsun. Bir sürgüyle zamanı hızlandırabileyim.
```

Baktığımız şeyler: yan yana dişliler ters yöne dönüyor mu, yelkovan 12 tur atınca akrep 1 tur atıyor mu, dişler birbirinin içinden geçiyor mu?

## 3 · Gider listesi

Klasöre [giderler.csv](giderler.csv) dosyasını koy (uydurma bir apartmanın 40 satırlık listesi), sonra yaz:

```
Bu gider listesinden yöneticinin toplantıda göstereceği bir özet hazırla: aylara ve kalemlere göre toplamlar, en çok artan üç gider ve kısa bir yorum.
```

<details>
<summary>Listedeki üç hata (önce modele yaptır, sonra aç)</summary>

1. `F-1030` numaralı fatura iki kez girilmiş.
2. `F-1013` nisan elektriği 1.250 yerine 12.500 yazılmış.
3. `F-1025` numaralı faturanın yılı 2026 yerine 2025.

</details>

**Önerimiz (ayrıca denemedik):** promptun sonuna şunu ekle.

```
Bulduğun sorunları dosyaya da yaz.
```

## 4 · Tek cümlelik ipucu

Opus 5.6'nın resmî prompt rehberindeki öneri. Kasaba promptunun sonuna eklenir, yanıt daha uzun sürebilir:

```
Görselleri daha güzel yap.
```

Kaynak: [Prompting Claude Opus 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6)

## Kendi kör testin

1. Her hafta yaptığın bir işi seç.
2. Aynı cümleyle iki modele de üçer kez yaptır.
3. Adlarını gizle, öyle seç.
