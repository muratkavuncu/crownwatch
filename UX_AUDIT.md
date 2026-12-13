# Crownwatch UX denetimi

İncelenen sürüm **a4d70fa**. Önceki tasarım kararlarını, ilerleme notlarını ve tek dosyalık oyunu inceledim. Edge'de iki temiz profilde dokunma olaylarıyla Standard oynadım. 844 × 390 ve 750 × 369 oyun alanlarını kullandım. İkincisinde 844 × 390 ekranın sağından ve solundan 47'şer, altından 21 CSS piksel ayırdım. Başlığı, ilk satın almayı, 1–10. dalgaları, araları, ilk relic seçimini ve ogre karşılaşmasını kaydettim. Masaüstü karşılaştırması 1440 × 900. Bu bir uzman incelemesi. Gerçek iPhone veya kullanıcı araştırması sonucu değildir.

## İlk 60 saniye

- **0–10 sn.** Standard ve Start Campaign anlaşılır. Hiç oynamamışken “Best wave 0” yer kaplıyor. Otomatik ateş ipucu yararlı ama her koşuda aynı. Altın soldaki simgeden kopuk. 70 altınla Damage ve Fire rate alınca 9 kaldı. Oyuncu satın almayı yalnızca küçük sayı ve bakiye değişiminden takip ediyor.
- **10–30 sn.** 1× hızda ilk dalga yaklaşık 24 oyun saniyesi. İlk altı düşman kolay. Bu, yeteneklerin ne yaptığını öğretmek için iyi bir aralık. Rally ve Frost Bell başta yalnızca birer isim. Hız düğmeleri, asıl kaynaklarla aynı görsel ağırlıkta.
- **30–60 sn.** 1× hızda ilk ara ve ikinci dalga, 3× ve erken başlatmayla birkaç alışveriş ve ilk relic kararı mümkün. İlk arada kazanılan 28g yazısını bir sonraki dalganın 32g paneli örtüyor. 12 saniyelik mola 3× hızda dört gerçek saniye. Tekrar satın almaya çalışırken mola bitebilir. Mağaza açıkken durması korunmalı.

## Savaş, dokunma ve kararlar

- Alt iki köşe başparmağa yakın. Üstteki üç hız düğmesi 44 × 44, araları yalnızca 4 px. Duraklat ile hız artırma komşu. Küçük kapatma simgeleri için görünen alan ile dokunma alanı farklı algılanıyor. İşlem parmak değdiği an gerçekleşiyor. Sürükleyip dışarıda bırakmak hatayı önlemiyor. Relic kartının her yeri kalıcı seçim yapıyor.
- 10. dalgaya iki koşuda da 94 öldürme ve tam canla girdim. Ogre göründüğünde 750 px genişliğinde uçan para boss bilgisinin üstünden geçti. Rally'nin “3s” yazısı kalan etkiyi mi yoksa beklemeyi mi gösteriyor anlaşılmıyor. Hasar sayısı kuleden yükseliyor, can çubuğu uzakta. Yetenekleri, ses durumunu, para ve canı hızdan daha hızlı okumak gerekiyor.
- Mağazadaki “2 ›” dört ek özelliği gizliyor. “Tier 1” sonraki silahı ve şartlarını söylemiyor. Kilit, yetersiz altın ve en yüksek seviye birbirine benziyor. Mobilde bir kartı incelemek ve satın almak ayrı kalmalı. PC'de hızlı tek tık ve Info korunmalı.
- Relic ekranı avantajları gösteriyor ama hasar, savunma ve ekonomi seçeneklerini ayırt etmek zor. İlk kartı seçmekten vazgeçemiyorum. Duraklatma ve yardım ekranlarında boşluk çok, küçük yazılar yatay sıkışıyor. Yenilgi bir sonraki deneme için yön vermiyor.

## Görsel ve işitsel geri bildirim

- Rakamlar dahil her yerde kalın serif, 13–17 px metin ve yüksek frekanslı ahşap dokusu yarışıyor. Eski renklerden örnek kontrastlar altın #e6b459 / ahşap #955432 **3,07:1**, relic kırmızısı #a42e29 / parşömen #d49757 **2,79:1**. Bunlar düz renk örnekleri, tüm piksel ve durumların ölçümü değil. WCAG AA hedefi normal metinde en az 4,5:1, büyük metin ve anlam taşıyan grafiklerde 3:1. Başlıklar serif, küçük rakamlar ve açıklamalar sade sans olmalı.
- Geçişler keskin. 3× savaş zamanı kısa geri bildirimleri de hızlandırıyor. Bazı dokunmalarda basılı görüntü çizilmeden ekran değişiyor. Hareket hassasiyeti için seçenek yok.
- Mevcut sesler aynı çıkışa bağlanıyor. Yay ve arbalet, balista ve mancınık sesleri ortak. Tüm ölümler tek ses, giriş ve faz aynı kükreme. Tekrar eşiği 55 ms, toplam eşzamanlı sınır yok. Müzik, ayrı seviye ayarı, kapanış vurgusu ve görünürlükte ses yönetimi eksik.

## Uygulama planı

| Sıra | Etki | Maliyet | Karar ve gerekçe |
|---|---|---|---|
| 1 | Yüksek | Orta | Ortak renk, tipografi, yüzey, aralık ve hareket ölçeği kur. Bırakınca çalıştır, dışarı kaydırınca iptal et. Yanlış dokunmayı azalt. |
| 2 | Yüksek | Orta | HUD, mola, mağaza ve relic seçimini yenile. Kazanılanı ve maliyeti ayır, tüm silah seçeneklerini göster, kalıcı seçime onay ekle. |
| 3 | Yüksek | Orta | İlk kullanım ipuçları, ayarlar, azaltılmış hareket, dalga ve boss vurgusu, sonuca özgü özet ve öneri ekle. Zamanlamayı oyun hızından ayır. |
| 4 | Yüksek | Yüksek | Sınırlı ses kanalları, kısa yankı, ayrı kimlikler, geçişli gündüz/gece/boss müziği, önemli anlarda müziği kısma ve sekme yaşam döngüsü kur. |
| 5 | Yüksek | Orta | Her büyük adımda üç boyutu görsel olarak incele. Kayıt, denge, ses grafiği, performans sınırları, finaller ve sonsuz modu yeniden dene. |
