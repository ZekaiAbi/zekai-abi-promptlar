# Pil Peşinde · Unity'de kod yazmadan oyun

Boş Unity projesinden bitmiş oyuna giden promptlar, videodaki sırayla.
Video: [Unity'de Kod Yazmadan Oyun Yaptım](https://www.youtube.com/@ZekaiAbi) · Oyunun tamamı: [pil-pesinde](https://github.com/ZekaiAbi/pil-pesinde)

**Koşullar:** Unity 6.7 LTS (6000.7.0f1), Unity CLI 1.4.0, Claude Code 2.1.355, Claude Opus 5.6, 25 Aralık 2026.

**Hazırlık:** Universal 3D şablonuyla boş proje aç, proje klasöründe terminalde `unity pipeline install` yaz, sonra `claude` ile Claude Code'u başlat.

## 1 · Tanışma

```
Sahneye kırmızı bir küp koy.
```

## 2 · Oyunu kur

```
Unity'de küçük bir 3D oyun yap. Düz, kare bir arenada küçük bir robot var; ok tuşlarıyla yürüyor. Arenanın kenarlarından içeri doğru variller yuvarlanıyor; varil robota çarparsa bir can gidiyor, üç can bitince oyun bitiyor. Yerde rastgele piller beliriyor; robot pile dokununca puan artıyor. Kamera arenayı yukarıdan, hafif eğik görsün. Şimdilik bütün nesneleri Unity'nin hazır şekillerinden yap, dışarıdan dosya indirme; görünüşü sonra güzelleştireceğiz. Bitince oyunu kendin çalıştırıp bir ekran görüntüsü al ve ne yaptığını sade bir dille anlat.
```

## 3 · Işık ve efektler

```
Oyun çalışıyor ama çok sade duruyor. Şimdi görüntüyü ve efektleri çok daha gösterişli yap; oyunun kuralları aynı kalsın.

Kamera: arenaya yaklaşsın. Robot, variller ve piller ekranda büyük ve net seçilsin, arena ekranı doldursun, kenarlardaki boş siyah alan kalmasın.

Işık ve renk: sıcak bir ana ışık, yumuşak gölgeler, canlı ama birbirine uyan renkler olsun. Arka plan düz siyah olmasın. Sahne küçük, özenli bir maket gibi dursun.

Görüntü efektleri: parlama (bloom), renk düzeltme, hafif vinyet ve köşelerde ortam gölgesi olsun; arenanın uzak ve yakın kenarı hafifçe bulanık olabilir.

Hareket ve his:
- Piller parlasın, yavaşça dönsün ve hafifçe süzülsün. Toplayınca kıvılcımlar saçılsın.
- Variller yuvarlanırken arkalarında toz bıraksın.
- Varil robota çarpınca kıvılcım ve duman çıksın, kamera kısa bir an sarsılsın, ekran kırmızıya çalsın.
- Robot yürürken ayaklarının dibinde hafif toz olsun, gövdesi adım attıkça hafifçe yaylansın.
- Puan artınca puan yazısı kısa bir an büyüyüp geri küçülsün; yazılar daha şık dursun.

Hepsini Unity'nin kendi araçlarıyla yap, dışarıdan dosya indirme. Bitince oyunu oynatıp birkaç ekran görüntüsü al, kendin bak; beğenmediğin yeri düzelt. Sonra ne yaptığını sade bir dille anlat.
```

## 4 · Kamerayı yaklaştır

```
Kamera hâlâ biraz uzak, robotu zor seçiyorum. Daha yakından baksın: robot ekran yüksekliğinin yaklaşık beşte biri kadar görünsün, variller ve piller de iri ve net seçilsin. Kamera robotu yumuşakça izlemeye devam etsin ve robotun gittiği yönün biraz ilerisini göstersin ki gelen varili vaktinde görebileyim. Arka plan bulanıklığı robotu, varilleri ve pilleri bulandırmasın. Oyunun kuralları ve efektler aynı kalsın. Bitince oynatıp birkaç ekran görüntüsü al, kendin bak; robot küçük kalıyorsa ya da gelen varil görünmüyorsa düzelt.
```

## 5 · Hazır paketler

Önce [kenney.nl](https://kenney.nl) sitesinden Factory Kit, Space Station Kit, Particle Pack, Digital Audio, Impact Sounds ve Interface Sounds paketlerini (hepsi CC0), bir de Baloo 2 yazı tipini indirip `Assets/Paketler` klasörüne koy.

```
Assets/Paketler klasörüne hazır paketler koydum: FactoryKit ve SpaceStationKit (3D modeller), ParticlePack (efekt dokuları), Baloo2 (yazı tipi) ve Sesler. Bunlarla oyunu güzelleştir; oyunun kuralları, robot, variller, piller, kamera ve var olan efektler aynı kalsın. Arenanın çevresini FactoryKit modelleriyle küçük bir oyuncak fabrikaya çevir: konveyörler, makineler, borular, robot kollar, kutular, uyarı konileri; variller bu fabrikadan geliyormuş hissi versin. Oynanan alanın içi boş kalsın, hiçbir model kamerayla robotun arasına girmesin. Toz, duman, kıvılcım ve pil parıltısında ParticlePack dokularını kullan. Puan ve oyun sonu yazılarını Baloo2 ile yaz; Türkçe harfler düzgün çıksın. Sesleri şimdilik ekleme, onu ayrıca isteyeceğim. Modeller farklı boyda gelebilir; birbirine ve robota uysun diye boyutlarını sen ayarla. Bitince oynatıp birkaç ekran görüntüsü al, kendin bak; yakışmayan, üst üste binen ya da robotu kapatan bir şey varsa düzelt.
```

## 6 · Takla: anlatamadığını göster

[takla.png](takla.png) çizimini projede `Referans` klasörüne koy.

```
Boşluk tuşuna basınca robot baktığı yöne doğru takla atsın; takla sırasında variller ona zarar vermesin. Taklanın nasıl görüneceğini Referans/takla.png dosyasındaki altı karede çizdim; hareket o karelerdeki gibi olsun.
```

Claude taklalar arasına bekleme koymayı sorunca yanıtım:

```
Evet, koy.
```

Kıyas için çizimsiz denediğim hâli:

```
Boşluk tuşuna basınca robot baktığı yöne doğru takla atsın; takla sırasında variller ona zarar vermesin.
```

## 7 · Üç işi üç alt ajana ver

```
Şu üç işi yap. Ses: Assets/Paketler/Sesler klasöründeki hazır seslerden pil toplama, çarpma, takla ve oyun sonu için uygun olanları seç ve bağla. Başlangıç ekranı: oyun "Başlamak için Enter'a bas" yazısıyla açılsın, Esc tuşu oyunu duraklatsın. Kalkan: arada bir mavi bir kalkan pili çıksın; robot onu alınca beş saniye varillerden etkilenmesin, çevresinde mavi bir hale olsun. Bu üç işi üç ayrı alt ajana ver, aynı anda çalışsınlar; bitince birleştir, oyunu çalıştırıp üçünü de dene.
```

Kıyas için tek ajana verdiğim hâli:

```
Şu üç işi yap. Ses: Assets/Paketler/Sesler klasöründeki hazır seslerden pil toplama, çarpma, takla ve oyun sonu için uygun olanları seç ve bağla. Başlangıç ekranı: oyun "Başlamak için Enter'a bas" yazısıyla açılsın, Esc tuşu oyunu duraklatsın. Kalkan: arada bir mavi bir kalkan pili çıksın; robot onu alınca beş saniye varillerden etkilenmesin, çevresinde mavi bir hale olsun. Bitince oyunu çalıştırıp üçünü de dene.
```

Bende tek ajan daha hızlı bitirdi (4 dk 54 sn, sürü 8 dk 21 sn) ve daha az kullanım harcadı. Tek deneme bu; sende farklı çıkabilir.
