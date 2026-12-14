# Crownwatch

## Harita geliştirildi: her bölgenin kendi manzarası (Codex + Claude, sahibinin isteği)

- [x] Sahibinin isteği: "Haritayı geliştirelim."
- [x] Greenmarch: geniş yapraklı ağaçlar, çimenli yol kenarları, uçuşan yapraklar.
- [x] Sunreach: kumtaşı tepeler, katmanlı kum tepeleri, savrulan kum.
- [x] Frostvale: karlı zirveler, buzlu yol, dönen kar.
- [x] Ashen Crown: volkanik sırtlar, yıkık su kemerleri, çatlak zemin, kıvılcımlar.
- [x] Bütün yollar: aşınmış kenarlar, taşlar ve çimen tutamları. Hepsi sabit yerlerde, titremiyor.
- [x] Sabit çizimler, var olan ekran dışı tuval atlasında bölge başına bir kez çiziliyor. "Reduced motion" ayarına uyuluyor.
- [x] Oynanış geometrisine dokunulmadı: düşman yolu, mesafeler, menzil ve sur aynı, yani denge değişmedi.
- [x] Kontrol (Claude): 1440×900'de bir karenin çizimi dört bölgede de önceki sürümle aynı düzeyde (önce 2,7–3,4 ms, sonra 2,0–3,5 ms). Frostvale ve Ashen Crown 844×390'de ekran görüntüsüyle incelendi; düşmanlar ve can çubukları net görünüyor. Konsolda hata yok.
- [x] Açık konu: Gerçek telefonun GPU'sundaki performans ölçülmedi.

## Oynadıkça gelişen oyun: Ranks merdiveni (Codex + Claude, sahibinin isteği)

- [x] Sahibinin isteği: "Progressive bir oyun olsun, oynadıkça gelişen."
- [x] Önceden olanlar: kalıcı taç (crown) parası, iade edilebilen yetenekler, komutanlar, mühürler, regalia, Veteran modu, rekorlar ve günlük görevler.
- [x] Eklenen ödül: Biten her oyun, kazanılsa da kaybedilse de, 1 taç ve ayrıca her 4 temizlenen dalga için 1 taç kazandırıyor. Sonuç ekranında "+N crowns" olarak görünüyor. Endless'ta yalnızca 30. dalgadan sonrası sayılıyor. Ödül oyun başına bir kez veriliyor.
- [x] Ranks merdiveni: Royal Court'ta yeni bir "Ranks" sekmesi var. 8 kalıcı basamak sırayla satın alınıyor, toplam 75 taç:
  - 1–4: +5 başlangıç altını (2), +20 kale canı (4), +10 menzil (6), +%1 kritik şansı (8).
  - 5–8: +5 başlangıç altını (10), +%5 kritik hasarı (12), +25 kale canı (15), +%3 temel hasar (18).
- [x] Ana menü: Sıradaki basamak ve ilerleme hep görünüyor, ör. "Next: +5 starting gold · 3/2 crowns ✓". Hemen altındaki "Royal court" butonu doğrudan Ranks sekmesini açıyor.
- [x] İlk oyun bugünkü gibi. Basamaklar yalnızca yeni başlayan oyunlara uygulanıyor; eski kayıtlar açılmaya devam ediyor.
- [x] Kontrol (Claude): 568×320 ve 1440×900'de 10. dalgada kaybedince +3 taç geldi. Menü kartı ve Ranks ekranındaki yazılar sığıyor. İlk iki basamak alınınca başlangıç altını 70'ten 75'e çıktı. Konsolda hata yok.
- [x] Açık konu: Basamakların ne hızda açıldığı gerçek oyunla denenmeli. Bonuslar bilerek küçük tutuldu.

## Kaldığın yerden devam (Codex + Claude, sahibinin isteği)

- [x] Sahibinin isteği: "Tekrar girip kaldığın yerden devam etmeli."
- [x] Her dalganın başında oyunun bir kopyası kaydediliyor. Sekme kapanınca ya da telefon arka plana geçince de kayıt yapılıyor (eski olaylar korundu).
- [x] Dalganın ortasında çıkıp geri dönersen aynı dalga baştan başlıyor; altın, geliştirmeler, kalıntılar ve kale canı o dalganın başındaki gibi. Sayfayı yenileyip bedava altın kazanılamıyor. Dalgalar arasındaki molada ise yaptığın seçimler o anki haliyle kaydediliyor.
- [x] Ana menüde en üstteki büyük buton artık "Continue · Wave N". Biten oyunlar (kazanılan ya da kaybedilen) devam ettirilmiyor; eski kayıtlar açılmaya devam ediyor.
- [x] Kontrol (Claude): 3. dalganın ortasında altın 672'ye çıkarıldı. Kayıtta dalganın başındaki 172 altın ve dalga 3 kaldı. Geri yüklenince dalga 3 baştan başladı ve düşmanlar geldi. Menüde "Continue · Wave 3" görünüyor. Konsolda hata yok. Codex kendi tarafında Edge'de gerçek yenileme ve 568×320 düzenini denedi.

## Nişan artık otomatik, satın alma geri alma kaldırıldı (Codex + Claude, sahibinin isteği)

- [x] Sahibinin isteği: "nişanı elle seçme kötü olmuş, undo da kötü".
- [x] Nişan: Üst çubuktaki "Aim · First/Strong/Fast" butonu kaldırıldı. Kule hedefini kendisi seçiyor: menzilde kaptan ya da boss varsa önce onu, yoksa kaleye en yakın düşmanı vuruyor. Sekme atışları ve kulenin dönüşü de aynı kuralı kullanıyor. Eski kayıtlardaki `aim` değeri yok sayılıyor.
- [x] Undo: Satın aldıktan sonra çıkan 3 saniyelik "Undo +Xg" penceresi, Backspace kısayolu ve ilgili mesajlar kaldırıldı. Satın alma anında gerçekleşiyor.
- [x] Kontrol (Claude): 15. dalgada 12 düşmanın arasında Banner Lord menzile girince ilk hedef oldu. 568×320'de hız ve duraklatma butonları sağa yaslanmış, boşluk ya da çakışma yok. 1024 genişlikte de doğru. Konsolda hata yok.
- [x] Not: Hedef seçimi dengeyi biraz etkileyebilir, çünkü kaptan artık daha önce vuruluyor. Bot simülasyonu bu turda çalıştırılmadı; bir sonraki uygun turda bakılacak.

## Önerilen geliştirme artık kaptanı hesaba katıyor (Codex + Claude)

- [x] Hata: Mola kartı, önerilen geliştirmeyi (counter) düşmanların temel canına göre seçiyordu ve kaptanın fazladan canını saymıyordu. Bu yüzden Banner Lord dalgalarında (kalkanlı kaptan) Piercing yerine Power öneriliyordu.
- [x] Düzeltme (kodu Codex yazdı, Claude inceledi): `scoutReport` içinde kaptanın türüne, kaptanın fazladan canı kadar ağırlık ekleniyor. Değişiklik 2 satır; denge değişmedi.
- [x] Kontrol: Önerilenler 5: Power, 15: Piercing, 25: Power, 35: Power, 45: Piercing, 55: Power. Yalnızca Banner Lord dalgaları değişti. Konsolda hata yok.

## Endless mola kartı artık dönen kaptanı da gösteriyor (Claude + Codex)

- [x] Analiz (Codex, salt okunur): Kaptanlar Endless'ta her 30 dalgada bir geri dönüyor. 45. dalgadaki Banner Lord'un canı yaklaşık 2,8 milyon; bu, aynı dalgadaki normal kalkanlı düşmanın 11,3 katı. Bu fark, kaptan canının 25. dalgaya kadar 2,1 katına çıkacak şekilde tasarlanmış artışından geliyor. Endless kuralları ise kaptana ayrıca ek bir çarpan eklemiyor. Bu yüzden denge değiştirilmedi.
- [x] Hata: 35., 45. ve 55. dalgalarda Endless kuralı ile kaptan aynı dalgaya denk geliyor. Mola kartı yalnızca kuralı gösteriyor, kaptanın adını gizliyordu. Bu yüzden 45. dalgada oyuncu Banner Lord'un geleceğinden habersizdi.
- [x] Düzeltme: Mola kartı artık kaptanı da yazıyor:
  - Geniş ekranda: "Quickstep · Foes march 30% faster · Banner Lord".
  - Telefonda kısa biçim: "Quickstep · Banner Lord".
- [x] Kontrol: 35–55 arası dalgalar 568×320'de ve 1440×900'de, normal ve büyük yazıyla tarandı. Bütün satırlar %96–100 genişlikte. Konsolda hata yok.
- [x] Yeni madde: Codex'e göre mola kartının önerdiği geliştirme kaptanı hesaba katmıyor. Bu yüzden 45. dalgada Piercing yerine Power öneriliyor. Bu madde listeye eklendi.

## Gamepad ile erken dalga başlatma kontrol edildi, değişiklik gerekmedi (Claude)

- [x] Gamepad'in A tuşu yalnızca o anki ekranın butonlarından seçili olana basıyor. "Start now" butonu (`early-call`) 568×320'de de 1440×900'de de yalnızca savaş ekranında bu listede yer alıyor. Upgrades, kalıntı seçimi ve pause ekranlarında listede yok.
- [x] `skip()` da kalıntı seçimi açıkken çalışmıyor; test sırasında 0 döndü. Yani gamepad, klavyedeki Enter kontrolüyle aynı şekilde korunuyor.
- [x] Konsoldaki "navigator.vibrate" uyarıları testten kaynaklanıyor: betik gerçek bir dokunuş olmadan çalıştığı için tarayıcı titreşimi engelledi. Normal oyunda bu olmuyor.

## Ses ayarlarının kalıcılığı kontrol edildi, değişiklik gerekmedi (Claude)

- [x] Sesi kapatma (M tuşu ve hoparlör butonu), Music ve Effects kaydırıcıları değiştiği anda `storePrefs()` ile kaydediliyor. Bu fonksiyon hem ayarları hem de ses kapalı bilgisini localStorage'a yazıyor. Oyun açılırken ikisi de geri okunuyor.
- [x] M tuşu ve ayarlardaki hoparlör butonu aynı fonksiyonu (`control.mute`) çağırıyor, bu yüzden her zaman aynı durumu gösteriyorlar. Oyunu duraklatmak ya da yeni oyun başlatmak `muted` değerini değiştirmiyor.
- [x] Not: Önizleme sayfayı `data:` adresiyle açtığı için localStorage burada kapalı. Bu yüzden sayfayı yenileyerek deneme yapılamadı; kontrol koddan yapıldı. Telefonda gerçek denemede sayfayı yenileyip ses ayarlarının korunduğuna bakılabilir.

## Endless zorluk eğrisi ölçüldü, değişiklik gerekmedi (Claude)

- [x] Yöntem: Bu makinede Node yok, Codex'te de yok. Bu yüzden `qa/endless.cjs`'deki akıllı botu (aynı tohumlar: i×7919, okul i%4) tarayıcıdaki oyuna taşıdım. Bot 30. dalgayı kazanınca Endless'a devam ediyor ve kaybedene kadar oynuyor. 10 koşu yapıldı, her biri yaklaşık 2 saniye sürdü.
- [x] Sonuç: Bütün koşular 45 ile 52. dalgalar arasında bitti.
  - Iron Tide (35) ve Wolf Moon (40) adil: Bütün koşular bu dalgaları neredeyse tam canla geçti.
  - 3 koşu tam 45. dalgada (Quickstep) öldü. Biri bu dalgaya %84 canla başlayıp tek dalgada kaybetti.
- [x] Neden: Quickstep etkisi +%20'ye indirildiğinde de, tamamen kapatıldığında da aynı 3 koşu 45'te öldü. Yani sebep hız kuralı değil. 45. dalgada Banner Lord kaptanı geliyor (kalkanlı, 5,4 kat can). Bu koşuların canı zaten 43. dalgadan beri düşüyordu. Bot burada kendi sınırına ve bir kaptan dalgasına aynı anda denk geliyor.
- [x] Endless kurallarında değişiklik gerekmedi. Kaptanın Endless'taki can artışı ayrı bir madde olarak listeye eklendi.

## Telefondaki kısa yazılar gözden geçirildi (Claude)

- [x] Telefonda kullanılan kısa yazılar tek tek okundu:
  - "★ Record", "Assault · Iron elite", "Foes have +50% health", ipucunun ilk cümlesi, "King Aldric ◆ Ember" ve "34 units" anlamını koruyor.
  - "W17 · 0:31" ise "Battle time" satırında ne anlama geldiği belli olmadan duruyordu.
- [x] Düzeltme: En hızlı dalga notu artık şu sırayla kısalıyor: "Fastest W17 · 1:05", sonra "Fast W17 · 1:05", en son "Fast W17". En kısa hâlde süre düşüyor ama notun anlamı (en hızlı dalga) korunuyor.
- [x] Kontrol: Normal ve büyük yazıyla bakıldı:
  - 568×320: kısa sürelerde "Fast W9 · 0:31", uzun sürelerde "Fast W17".
  - 1440×900: tam hâli "Fastest W17 · 1:05".
- [x] Konsolda hata yok. Liste boşaldığı için yeni maddeler eklendi.

## Onay pencereleri ve görev bildirimi kontrol edildi, değişiklik gerekmedi (Claude)

- [x] 568×320'de normal ve büyük yazıyla şunlara bakıldı, hepsi kutularına sığıyor:
  - "Daily quest complete ◆ +1 crown" bildirimi, hem savaş ekranında hem Upgrades altbilgisinde.
  - Ana menüdeki "Replace the saved run at wave 1?" / "Start over" onayı.
  - Records sekmesindeki iki adımlı silme butonu: "Erase progress" ve "Tap again to erase" (tam genişlikte).
- [x] Konsolda hata yok.

## Rehber, mühür ve plan ekranlarında yazı genişliği (Claude)

- [x] Kontrol: Rehberin dört sekmesi (Scouts, My keep, Tactics, Relics), 1–35 arası dalgalar ve her düşman sayfası 568×320'de normal ve büyük yazıyla tarandı. Toplam 3.734 yazı ölçüldü. Mühür ve plan ekranlarında sorun yok.
- [x] Düzeltme: Rehberdeki "Ashen Crown · 34 units" satırı %88'e sıkışıyordu. Artık önce aradaki boşlukları daraltıyor, yine sığmazsa yalnızca "34 units" yazıyor.
- [x] İnce ayar: `fitting()` artık %10'a kadar sıkışmayı kabul ediyor, çünkü 90 ve üstü genişlik rahat okunuyor. Böylece 844×390'da bölge adları kaybolmuyor ("Ashen Crown · 34 units"). Önceki turlardaki kısa biçimler de gerektiği yerde aynen çalışıyor: 568'de "★ Record" ve "W17 · 0:31", 844'te tam metin.
- [x] Bilerek bırakılanlar: "Dread Marshal" başlığı %86 genişlikte, çünkü bir isim ve kısaltılamıyor. Okulun "Burn 16% per second for 1.8 seconds" satırı %88 genişlikte, çünkü kısaltınca süre bilgisi kaybolurdu.
- [x] Konsolda hata yok.

## Sonuç ekranındaki notlar telefonda kısalıyor (Claude)

- [x] Sorun: Zafer/kayıp ekranında, istatistik adı ile sayısı arasındaki dar boşluğa yazılan "★ New record" notu 568×320'de %78 genişliğe kadar sıkıştırılıyordu. Zafer ekranının diğer yazıları (Endless ve High Sovereign satırları dahil) zaten sığıyordu.
- [x] Düzeltme: Notlar `fitting()` ile kısa biçime geçiyor: "★ New record" yerine "★ Record", "Fastest W17 · 0:31" yerine "W17 · 0:31".
- [x] Kontrol: Zafer ve kayıp ekranları, üç not birden açıkken (rekor, kusursuz dalga, en hızlı dalga) normal ve büyük yazıyla tarandı. Hiçbir yazı %90'ın altına inmiyor. Ekrana göre şu biçimler görünüyor:
  - 568×320: "★ Record" ve "W17 · 0:31".
  - 844×390: "★ New record".
  - 1440×900: iki notun da tam hâli.
- [x] Konsolda hata yok. Liste boşaldığı için yeni maddeler eklendi.

## Mola kartı telefonda kısa yazıya geçiyor (Claude)

- [x] Sorun: 568×320'de mola kartındaki "Next in 9s" satırı sığmayınca sıkıştırılıyordu:
  - Endless kuralları %79–87 genişliğe iniyordu (örneğin "Gilded Host · Foes carry double gold").
  - Assault satırları %80–82'ye iniyordu.
  - Uzun bir dalga ipucu %85'e iniyordu.
  - Düşman listesi satırı %89'a iniyordu.
- [x] Düzeltme: Yeni `fitting()` yardımcısı, verilen yazı seçeneklerinden kutuya ilk sığanı seçiyor. Mola satırı sırasıyla şu biçimleri deniyor:
  - Tam metin.
  - Aynı metin, aradaki boşluklar daraltılmış.
  - Kısa biçim: Endless kuralında yalnızca etkisi (kuralın adını dalga afişi zaten gösteriyor), Assault'ta "Assault · Iron elite", ipucunda yalnızca ilk cümle.
- [x] Düşman listesi gerekirse boşlukları daraltıyor.
- [x] Kontrol: 2–60 arası tüm molalar ve 10/20/30 boss dalgaları (boss çubuğu ve hücum yazısı) 568×320, 844×390 ve 1440×900'de, normal ve büyük yazıyla tarandı. Hiçbir yazı %90'ın altına inmiyor. 844 ve 1440'ta tam metin aynen görünüyor. Konsolda hata yok.
- [x] Not: Test sırasında kuşların çizimi hata verdi. Sebebi testte zamanı geriye sararak `frame()` çağırmamdı. Oyunda `frame()` yalnızca tarayıcı tarafından, hep ileri giden zamanla çağrıldığı için gerçek bir hata değil.

## Yazı sığdırma kontrolünün kare süresine etkisi ölçüldü, değişiklik gerekmedi (Claude)

- [x] 130. turda `type()` her kare, genişlik sınırı olan etiketleri ölçmeye başladı. Bunun oyunu yavaşlatıp yavaşlatmadığına bakmak için 18. dalgada `ui.draw` süresi 150 karenin ortalaması alınarak ölçüldü. Karşılaştırma için ölçme işlemi geçici olarak devre dışı bırakıldı.
- [x] 1440×900: karede 51 ölçüm yapılıyor. Kare süresi kontrolle 3,9–4,25 ms, kontrolsüz 3,9–4,05 ms; fark yaklaşık 0,1 ms.
- [x] 568×320: karede 11 ölçüm yapılıyor. Kare süresi kontrolle 2,9–3,4 ms, kontrolsüz 2,75–2,9 ms; fark ölçüm hatası sınırında.
- [x] İki boyutta da fark 0,5 ms sınırının çok altında, bu yüzden genişlikleri önbelleğe almaya gerek yok. Konsolda hata yok.

## Sığmayan yazılar artık önce küçülüyor, sonra sıkışıyor (Claude)

- [x] Sorun: Bir yazı kendi kutusuna sığmadığında tarayıcı onu yalnızca yatayda sıkıştırıyordu. Harfler incelip okunması zorlaşıyordu. 568×320'deki örnekler:
  - Upgrades kartlarında "Crit damage · Lv 0" gibi başlıklar %82–86 genişliğe iniyordu.
  - Büyük yazı açıkken "Next: Crossbow" butonu %70'e iniyordu.
  - Pause ekranının üstündeki "King Aldric · Watchkeeper ◆ Ember" satırı %78'e iniyordu.
- [x] Düzeltme 1: Sığmayan yazının önce punto boyutu küçülüyor, en fazla normal boyutunun %85'ine kadar. Böylece harflerin şekli bozulmuyor. Ancak yine de sığmazsa kalan kısım sıkıştırılıyor.
- [x] Düzeltme 2: Pause başlığı dar ekranda önce süs eşyasının (regalia) adını, gerekirse okul adını bırakıyor. 568'de "King Aldric ◆ Ember" görünüyor.
- [x] Kontrol: 568×320, 844×390 ve 1440×900'de, normal ve büyük yazıyla şu ekranlar tarandı: savaş, Upgrades (her seçimle), pause, kalıntı seçimi, ayarlar, saray sekmeleri, kayıp ekranı ve ana menü. Hiçbir yazı genişliğinin %90'ının altına inmiyor. Konsolda hata yok.

## Büyük yazıda kalıntı açıklamaları artık sıkışmıyor (Claude)

- [x] Hata: 568×320'de büyük yazı açıkken kalıntı kartlarındaki açıklamalar yatayda sıkıştırılıyordu, bazı satırlar normal genişliğinin %73'üne iniyordu (örneğin "of shot damage per second"). Sebebi şuydu: satır bölme fonksiyonu `wrap()` metni normal boyuta göre ölçüyordu, ama metin büyütülmüş boyutta çiziliyordu. Ayrıca açıklama en fazla 2 satıra bölünebiliyordu.
- [x] Düzeltme: `wrap()` artık metni çizileceği boyutta ölçüyor. Kalıntı kartlarında açıklama 3 satıra kadar bölünebiliyor. Diğer ekranlarda en fazla 2 satır kuralı aynen kaldı.
- [x] Kontrol: 17 kalıntının hepsine 568×320 ve 844×390'da, normal ve büyük yazıyla bakıldı. Hiçbir açıklama sıkışmıyor. Metin kartın içinde kalıyor (yazının alt kenarı en fazla 250, kartın alt kenarı 255). Yalnızca "Headsman's Axe" başlığı %93 genişlikte, bu da önceden de böyleydi. Konsolda hata yok.
- [x] Liste boşaldığı için yeni maddeler eklendi.

## "Start now" bonusu kontrol edildi, değişiklik gerekmedi (Claude)

- [x] Mola kartındaki "Start now +X" sayısı ve verilen altın aynı hesaptan (`callGold()`) geliyor. Butona basıldığı anda gösterilen sayı neyse o veriliyor.
- [x] Kontrol: 2.–4. dalgalarda molanın 10, 8 ve 6 saniyesi kalmışken basıldı. Gösterilen bonus 20/20/18, kazanılan altın da 20/20/18 oldu. Kalan süre azaldıkça bonus da azalıyor.

## Hiç geliştirme almadan kaybedene doğru ipucu (Claude)

- [x] Sorun: Hiç geliştirme almayan kule 5. dalgada kaybediyor. Kayıp ekranı ise yalnızca son vuran düşmana göre ipucu veriyordu (örneğin "Upgrade damage to break through knight armor"). Yeni oyuncunun asıl eksiği altını hiç harcamamış olmasıydı.
- [x] Düzeltme: Standart oyunda hiç geliştirme alınmadan kaybedilirse ipucu artık önce bunu söylüyor: "Spend gold in Upgrades between waves; your tower never grew stronger." Tek bir geliştirme bile alınmışsa eski, düşmana göre ipucu gösteriliyor.
- [x] Kontrol: Boş kule 5. dalgada kaybetti ve yeni ipucu çıktı. Bir hasar geliştirmesi alınınca şövalye ipucuna döndü. 568×320'de metin 540 piksellik alanın 516'sını kaplıyor. Konsolda hata yok.

## Kalıntı seçimi ve dalga ipucu çakışmıyor, değişiklik gerekmedi (Claude)

- [x] Kalıntı seçimi, 5. dalga bitip mola başladığında açılıyor (molanın 12 saniyesi kalmışken). 6. dalganın ipucu ise ancak 6. dalga başlayınca sıraya giriyor, yani seçim kapandıktan sonra. Bu yüzden ipucu kalıntı kartlarının altında kalmıyor.
- [x] 5. dalganın ipucu o sırada hâlâ ekranda olsaydı bile süresi bekletilirdi, çünkü seçim ekranı savaş ekranı sayılmıyor (122. turdaki düzeltme).
- [x] Liste boşaldığı için yeni maddeler eklendi.

## Vuruş nişangâhı dersi de Upgrades/pause arkasında bekliyor (Claude)

- [x] Hata: Vuruş nişangâhı dersi yaklaşık 2,2 saniye sürüyor ve süresi gerçek zamana göre işliyordu. Ders başladıktan hemen sonra Upgrades ekranı açılırsa (ya da oyun duraklatılırsa) süre arkada dolmaya devam ediyordu. Oyuncu savaş ekranına dönünce ders, gösterilmeden "görüldü" olarak işaretleniyordu ve bir daha çıkmıyordu.
- [x] Düzeltme: Dalga ipucunu bekleten kod artık nişangâhın süresini de bekletiyor. Savaş ekranı dışında geçen süre derse sayılmıyor.
- [x] Kontrol: Ders başladı, Upgrades 2,5 saniye açık kaldı. Dönüşte dersin yalnızca 1 ms'si geçmişti ve ders hâlâ tamamlanmamıştı. Savaş ekranında normal 2,2 saniyesini doldurunca tamamlandı. Konsolda hata yok.

## Diğer süreli mesajlar incelendi, değişiklik gerekmedi (Claude)

- [x] Ekranın altında beliren bildirimler Upgrades ekranı açıkken de görünüyor. Upgrades ekranı, o an geçerli bildirimi kendi alt kısmında gösteriyor. Bu yüzden geliştirme alırken gelen "Gold left unspent" gibi uyarılar kaybolmuyor.
- [x] 5 saniyelik kademe ve kaptan ipuçları yalnızca Upgrades ekranı kapalıyken ve oyun duraklatılmamışken çıkıyor. Tek seferlik ipuçları (4 saniye) oyun olaylarıyla tetikleniyor ve oyun duraklatılmışken bu olaylar yaşanmıyor.
- [x] Geriye yalnızca 1,45 saniyelik kısa bildirimler ve 1,64 saniyelik dalga afişi kalıyor. Bunlar ancak oyuncu tam o anda oyunu kendisi duraklatırsa kaçırılabilir; bu kabul edilebilir. Dalga ipucundaki gibi oyuncunun haberi olmadan tükenen bir öğretici mesaj yok.

## Endless rekorları kontrol edildi, değişiklik gerekmedi (Claude)

- [x] Records ekranında "Best Endless wave" satırı var. Bu değer, oyunu kaydeden `save()` fonksiyonunda güncelleniyor. `save()` her dalga başında, her yetenek kullanımında ve oyun duraklatıldığında çağrılıyor. Bu yüzden pause menüsünden çıkılsa bile en iyi Endless dalgası kaybolmuyor. Standart rekor da aynı yerde güncelleniyor.
- [x] Ulaşılan Endless kuralını (Iron Tide gibi) ayrıca göstermeye gerek yok, çünkü hangi kuralın geldiği dalga numarasından belli oluyor.
- [x] Liste boşaldığı için yeni maddeler eklendi.

## Upgrades ekranı açıkken de dalga ipucu bekliyor (Claude)

- [x] Hata: Telefonda Upgrades ekranı açıldığında oyun durmuyor ve ipucu şeridi savaş ekranıyla birlikte gizleniyordu. Ama ipucunun süresi işlemeye devam ediyordu. Geliştirme alırken ipucu süresi dolarsa, oyuncu ipucunu hiç görmüyordu.
- [x] Düzeltme: 119. turdaki duraklatma düzeltmesi genişletildi. Savaş ekranı dışındaki her ekranda ipucunun süresi bekletiliyor. Buna duraklatma, Upgrades, ayarlar ve diğer ekranlar dahil.
- [x] Kontrol (568×320): Upgrades 2 saniye açık kaldı ve ipucunun kalan süresi 5100 ms'de sabit kaldı. Savaş ekranına dönünce süre normal hızda azaldı: 1 saniye sonra 4095 ms. Konsolda hata yok.

## Yeniden başlatınca dalga ipucu kaybolmuyor, değişiklik gerekmedi (Claude)

- [x] Yeni bir oyun başlarken çağrılan `ui.reset()`, ipucu durumunu (`tipWave`, `pendingTip`) zaten sıfırlıyor. 120. turda listeye eklenen bu madde yanlış bir gözleme dayanıyordu.
- [x] Kontrol: 1. dalga ipucu çıkmadan önce oyun yeniden başlatıldı. İpucu durumu temizlendi ve 1. dalga ipucu yeniden, dalga başladıktan 1,72 saniye sonra çıkacak şekilde ayarlandı.

## Hızlandırılmış oyunda ipuçları kontrol edildi, değişiklik gerekmedi (Claude)

- [x] İpucu şeridi ve vuruş nişangâhının süresi oyun zamanına değil gerçek zamana bağlı. Bu yüzden oyun 2× ya da 3× hızda oynanırken de şerit 5,1 saniye, nişangâh 2,2 saniye ekranda kalıyor.
- [x] Tek risk, dalganın ipucu bitmeden sona ermesiydi. 1–4. dalgalar 1× hızda 22,7–30,1 oyun saniyesi sürüyor. 3× hızda bu 7,6–10 gerçek saniye ediyor. Şerit ise dalga başladıktan 1,7 ile 6,8 saniye arasında ekranda olduğu için dalga bitmeden kayboluyor.

## Oyun duraklatılınca dalga ipucu artık kaybolmuyor (Claude)

- [x] Hata: İpucu şeridinin 5,1 saniyelik süresi gerçek zamana göre işliyordu. İpucu ekrandayken oyun duraklatılınca pause ekranı ipucunu kapatıyor ama süre akmaya devam ediyordu. 5 saniyeden uzun bir duraklatmadan sonra ipucu oyuncu hiç görmeden bitiyordu.
- [x] Düzeltme: Oyun duraklatıldığı sürece ipucunun başlama ve bitiş zamanları ileri kaydırılıyor. Böylece ipucu, oyun devam edince kaldığı yerden sürüyor. Henüz çıkmamış bir ipucu da duraklatma süresi kadar sonra çıkıyor.
- [x] Kontrol: İpucu ekrandayken oyun gerçekten 3 saniye duraklatıldı, ipucunun kalan süresi yalnızca 1 ms azaldı (5100 → 5099 ms). Oyun devam ederken süre normal hızda azalıyor. Konsolda hata yok.

## Boss dalgalarında ipucu kontrol edildi, değişiklik gerekmedi (Claude)

- [x] İpuçları yalnızca 1–8. dalgalarda var. Boss dalgaları olan 10, 20 ve 30 için ipucu tanımlı değil, bu yüzden boss çubuğunun bir ipucunu gizlemesi mümkün değil.
- [x] Boss, dalga başladıktan sonra 10. dalgada 8,7 s, 20. dalgada 9,6 s, 30. dalgada 7,8 s'de çıkıyor. İpucu şeridi ise yaklaşık 6,8 s'de kayboluyor. Yani ileride boss dalgalarına ipucu eklense bile, boss çubuğu belirmeden önce ipucu ekrandan çıkmış olur.

## İpucu şeridi ve mola kartı aynı anda çıkmıyor, değişiklik gerekmedi (Claude)

- [x] Dalga ipucu şeridi, dalga başladıktan yaklaşık 1,7 saniye sonra çıkıyor ve 6,8 saniyede kayboluyor. Mola kartı ise ancak dalga bittiğinde açılıyor.
- [x] 1–10. dalgalarda düşmanlar 8,1 saniye ile 18,5 saniye boyunca geliyor (1. dalga 8,1 s, 10. dalga 18,5 s). Son düşman gelmeden dalga bitemeyeceği için, ipucu şeridi ekrandayken mola kartının açılması mümkün değil.
- [x] Liste boşaldığı için yeni maddeler eklendi.

## Masaüstünde 1. dalga ipucu kontrol edildi, değişiklik gerekmedi (Claude)

- [x] Masaüstünde (1440×900) 1. dalga ipucu "Use the cards below" diyor. Savaş ekranının altında gerçekten geliştirme kartları var: y=602, 674 ve 784'te üç sıra düğme. İpucu görünen bir şeyi gösteriyor.
- [x] Telefonda ipucu "Open Upgrades" diyor ve orada da alt çubukta Upgrades düğmesi bulunuyor.

## Telefonda sıkışan iki dalga ipucu kısaltıldı (Claude)

- [x] Ölçüm: 568×320'de ipucu şeridine en fazla 400 piksel genişliğinde yazı sığıyor. Daha uzun yazılar yatayda sıkıştırılıyor. İpuçlarının çoğu %95–100 genişlikte kalıyor, yani neredeyse hiç sıkışmıyor. Ancak iki ipucu belirgin biçimde daralıyordu:
  - 7. dalga ipucu %76'ya (büyük yazıyla %64'e) iniyordu.
  - 5. dalga ipucu %89'a (büyük yazıyla %74'e) iniyordu.
- [x] Düzeltme: Bu iki ipucu, anlamı korunarak kısaltıldı:
  - 7. dalga: "Tap a foe to strike it. The ring by the keep shows when it is ready." Artık %93 genişlikte.
  - 5. dalga: "Tap the tower to compare tiers. Weapon levels unlock the next." Artık %96 genişlikte.
- [x] Konsolda hata yok.

## "Reset tips" vuruş nişangâhı ipucunu da yeniden gösteriyor (Claude)

- [x] Kontrol: Ayarlar'daki "Reset tips" düğmesi tüm ipucu işaretlerini sıfırlıyor (`prefs.tips=0`). Buna dalga ipuçları, Upgrades parıltısı, vuruş nişangâhı, altın uyarısı ve kademe/kaptan ipuçları dahil.
- [x] Hata: Nişangâhın ne zaman başladığını tutan sayaç sıfırlanmıyordu. Bu yüzden aynı oturumda ipuçları sıfırlansa bile nişangâh "zaten gösterildi" sayılıyor ve ilk karede kendini kapatıyordu; ancak sayfa yeniden açılınca tekrar çıkıyordu.
- [x] Düzeltme: Sıfırlama artık bu sayacı da temizliyor. Kontrol edildi: düğmeye basınca hem işaretler hem sayaç sıfırlandı. Konsolda hata yok.
- [x] Liste boşaldığı için yeni maddeler eklendi.

## Vuruş nişangâhı artık dalga ipucuyla aynı anda çıkmıyor (Claude)

- [x] Sorun: 2. dalgada iki öğretici ipucu birbirine biniyordu. Vuruş nişangâhı (en öndeki düşmanın üstünde yanıp sönen işaret) dalga başladıktan 0,34 saniye sonra çıkıp 2,2 saniye kalıyordu. Rally ipucu şeridi ise 1,75 saniyede başlıyordu. Böylece yaklaşık 0,8 saniye boyunca oyuncuya aynı anda iki şey öğretiliyordu.
- [x] Düzeltme: O dalganın ipucu şeridi gösterilecekse ya da ekrandaysa, nişangâh başlamadan bekliyor.
- [x] Kontrol: 2. dalgada (20–30 saniye sürüyor) nişangâh, ipucu şeridi bittikten sonra çıktı. İkisinin aynı anda göründüğü hiçbir kare olmadı. Konsolda hata yok.

## "Harcanmamış altın" uyarısının yeri kontrol edildi, değişiklik gerekmedi (Claude)

- [x] "Gold left unspent" uyarısı, 2. dalgadan itibaren altın en ucuz geliştirmenin 3 katını aştığında dalga başında bir kez çıkıyor ve 4 saniye kalıyor. Uyarı ekranın altındaki bildirim kutusunda gösteriliyor: telefonda alttan 100 piksel yukarıda, masaüstünde y=545'te.
- [x] Dalga afişi ve ipucu şeridi ekranın üstünde, y≈63–106 arasında duruyor, bu yüzden uyarıyla çakışamıyorlar. Uyarı kutusu sol alttaki vuruş halkasıyla sağdaki kalıntı simgelerinin arasına yerleşiyor.

## Dalga ipuçları artık dalga afişinin altında kalmıyor (Claude)

- [x] Sorun: Yeni oyuncuya her dalgada bir kez gösterilen ipucu şeridi, dalga başladıktan 1,18 saniye sonra çıkıyordu. Ama "Wave N · Bölge" afişi aynı yükseklikte 1,64 saniye ekranda kalıyor. Bu yüzden afiş, kayarak çıkarken yaklaşık yarım saniye ipucunun üstünü kapatıyordu.
- [x] Düzeltme: İpucu artık afişin süresi kadar bekliyor ve ekstra 80 ms sonra çıkıyor. Bekleme süresi afişin sabitlerinden hesaplanıyor, böylece afişin süresi değişirse ipucu da kendiliğinden ona uyuyor.
- [x] Kontrol: İlk dört dalganın ipuçları afiş kaybolduktan sonra (yaklaşık 1,72 saniyede) birer kez çıktı ve her biri tekrar gösterilmemek üzere işaretlendi. İpucu şeridi ekranın üst kısmında, alttaki düğmelerden uzakta duruyor. Konsolda hata yok.
- [x] Not: Pencere gizli olduğu için ekran görüntüsü alınamadı. Zamanlama ve konumlar koddan ölçüldü.

## "Less motion" ayarı incelendi, değişiklik gerekmedi (Claude)

- [x] Ayar açıkken ekran sallanması tamamen kapanıyor. Hasar yazıları zıplamadan çıkıyor. Boss geliş afişi atlanıp doğrudan boss çubuğu gösteriliyor. Nabız gibi yanıp sönen efektler sabit parlaklıkta kalıyor.
- [x] Önemli uyarıların hiçbiri kaybolmuyor:
  - Boss çubuğu ve "Charge in 2.5s" sayacı çiziliyor.
  - Can %30'un altına düşünce can çubuğunun kırmızı çerçevesi yanıp sönmeden, sabit %85 görünürlükle kalıyor.
  - Hasar alınınca ekranın üstündeki kırmızı şerit çiziliyor.
- [x] 1440×900'de 10. dalgada boss (Ogre) gelmiş ve can %20'deyken ekran hatasız çizildi.
- [x] Not: Pencere gizli olduğu için ekran görüntüsü alınamadı. Kontrol, kodu okuyarak ve ekranı çizdirip hata olup olmadığına bakarak yapıldı.

## Renk körlüğü modu açılınca mühür ve durum ışıkları da renk değiştiriyor (Claude)

- [x] Hata: Ayarlar'dan "Colour-safe" açıldığında arayüz renkleri değişiyordu. Ancak mühür simgeleri ve düşmanların üzerindeki buz ve zehir ışıkları sayfa yeniden açılana kadar eski renklerinde kalıyordu. Bu görüntüler oyun açılırken bir kez çizilip saklanıyordu.
- [x] Düzeltme: renk paleti her değiştiğinde dört okulun mühür ve ışık görüntüleri yeniden çiziliyor.
- [x] Kontrol: ayar açılıp kapatıldığında buz ışığının rengi her iki yönde de doğru değişiyor; açıkken renk #56b4e9, kapalıyken #84efff. 844×390'da yanan düşmanlarda turuncu alev, donmuş düşmanlarda mavi ışık var ve ikisi kolayca ayırt ediliyor. Konsolda hata yok.

## Kraliyet sarayı sekmeleri büyük yazıyla kontrol edildi, değişiklik gerekmedi (Claude)

- [x] 568×320'de büyük yazı açıkken sarayın dört sekmesi kontrol edildi; hiçbirinde taşan ya da kesilen yazı yok:
  - **Talents:** dokuz yetenek kartı ve alttaki açıklama satırı sığıyor.
  - **Map:** bölge düğmeleri sığıyor. En uzun bölge açıklaması Greenmarch'ınki (74 karakter); ekranın neredeyse tamamını kaplıyor ama sığıyor.
  - **Quests:** en uzun görev adı ("Advance 2 weapon tiers") ilerleme sayısıyla çakışmıyor.
  - **Regalia:** dokuz ödül kartı ve alttaki başarı sayacı sığıyor.
- [x] Records sekmesi 92. turda kontrol edilmişti. Böylece büyük yazı kontrolleri tamamlandı.
- [x] Liste boşaldığı için üç yeni madde eklendi.

## Duraklatma ekranı büyük yazıyla kontrol edildi, değişiklik gerekmedi (Claude)

- [x] 568×320'de büyük yazı açıkken duraklatma ekranı sığıyor. İstatistik satırları, silah kartı ve alttaki üç düğme çakışmıyor.
- [x] Görev satırı her zaman bitmemiş ilk görevi gösteriyor. En uzun görev adıyla da denendi ("Quests 2/3 · Advance 2 weapon tiers 0/2") ve satır iki panelin genişliği içinde kaldı.

## Ayarlar ekranı büyük yazıyla kontrol edildi, değişiklik gerekmedi (Claude)

- [x] 568×320'de büyük yazı açıkken Ayarlar ekranındaki her şey sığıyor; taşan ya da üst üste binen yazı yok. Kontrol edilenler: başlık, sürüm satırı, Music ve Effects & UI kaydırıcıları (yüzdeleriyle), altı düğme, alttaki iPhone uyarısı. "Less motion Off" ve "Colour-safe Off" düğmeleri yatayda biraz sıkıştırılarak sığdırılıyor ama okunuyor.

## Endless 31–40. dalgalar kontrol edildi, değişiklik gerekmedi (Claude)

- [x] Endless'ta her beşinci dalganın özel bir kuralı var. Kural, dalga başlamadan önceki mola kartında adı ve etkisiyle yazıyor. Örneğin 844×390'da 34. dalgadan sonra kartta "Next in 10s · Iron Tide · Foes have +50% health" çıktı. Diğer kurallar:
  - Wolf Moon: kurt binicileri iki katına çıkıyor.
  - Quickstep: düşmanlar %30 daha hızlı yürüyor.
  - Gilded Host: düşmanlar iki kat altın taşıyor.
- [x] Kalenin canının birden değil, dalgalar boyunca yavaş yavaş azaldığı 94. turdaki Endless ölçümüyle doğrulanmıştı: 10 koşunun 9'unda kale, düşmeden önceki birkaç dalgada da can kaybediyor.
- [x] Liste boşaldığı için, büyük yazıyla henüz denenmemiş ekranlar için üç madde eklendi.

## Günlük görevlerin yapılabilirliği kontrol edildi, değişiklik gerekmedi (Claude)

- [x] Görev havuzunda altı görev var: 45 düşman, 5 dalga, 4 yetenek, 10 geliştirme, 2 silah kademesi, 2 kaptan. Her gün üç görev seçiliyor. Görevlerdeki ilerleme gün boyunca oyunlar arasında korunuyor, her oyunda sıfırlanmıyor.
- [x] En zor görev "Defeat 2 captains". Kaptanlar yalnızca 5., 15. ve 25. dalgalarda çıkıyor. Yine de 5. dalgayı geçemeyen yeni bir oyuncu bile iki oyunda bu görevi bitirebilir. Kademe 2 ve 3 önceki denemelerde 4. ve 9. dalgada alındı, diğer görevler de erken bir oyunda tamamlanıyor. Bir oyuncunun hiç bitiremeyeceği bir görev yok.

## Kalıntı açıklamaları kodla karşılaştırıldı, değişiklik gerekmedi (Claude)

- [x] 17 kalıntının kartlarındaki sayılar, kodun gerçekte uyguladığı değerlerle tek tek karşılaştırıldı. Hepsi birebir uyuyor:
  - Wolf Fang %17 daha fazla atış hasarı veriyor.
  - Silver Chime yetenekleri %25 daha hızlı dolduruyor.
  - Lion Shield alınan hasarı %32 azaltıyor (zırhtan sonra uygulanıyor).
  - Rowan Heart dalga sonunda +%12 can yeniliyor.
  - Royal Seal öldürülen düşmandan %12 fazla altın veriyor.
  - Hawk Eye kritik vuruş şansına +12 puan ekliyor.
  - Briar Crown, menzilin yarısı içinde %45 fazla hasar veriyor.
  - Giant Rune boss'lara %28 fazla hasar veriyor.
  - Ember Stone yanma hasarına +%40 ekliyor.
  - Split Fletching okları ikinci bir düşmana %40 hasarla sektiriyor.
  - Last Stand, can %35'in altındayken atışları %60 hızlandırıyor.
  - Headsman's Axe, canı %15'in altına düşen boss olmayan düşmanları bitiriyor.
  - Midas Coin her 10 öldürmeden birinde 5 kat altın düşürüyor.
  - Shatter, buz tutmuş düşmanlara %30 fazla hasar verdiriyor.
- [x] Damage, Giant Rune ve Briar Crown'un yüzdeleri birbiriyle çarpılmıyor, toplanıyor. Kartlardaki "% daha fazla" ifadesi tek tek doğru.

## Üst üste yetenek yazıları incelendi, değişiklik gerekmedi (Claude)

- [x] Yetenek adı (örneğin "Rally") yalnızca yetenek kullanıldığında çıkıyor ve bekleme süresi dolmadan yetenek tekrar kullanılamıyor. Ölçüm: yazı 0,77 saniyede kayboluyor, Rally'nin bekleme süresi 31 saniye. Normal oyunda aynı yazı üst üste binemez.
- [x] Veteran denemesinde görülen çift "Rally" yazısı, testin kendisinden kaynaklanıyordu. Birçok dalga tek bir komutta oynatıldı ve tarayıcı paneli gizli olduğu için ekran yenilenmedi. Yazıların süresi ekran yenilendikçe azaldığından, önceki yazılar silinmeden kaldı.
- [x] Liste boşaldığı için üç yeni madde eklendi.

## Boss afişi ve uçuşan sayılar incelendi, değişiklik gerekmedi (Claude)

- [x] Çizim sırası kontrol edildi: Önce savaş alanı ve uçuşan altın/hasar sayıları çiziliyor, boss afişi ve can çubuğu bunların üstüne geliyor. Afiş tam görünürken sayılar onun altında kalıyor.
- [x] Veteran denemesinde görülen karışıklık, ekran görüntüsünün afiş solarken alınmasından kaynaklanıyordu. Afiş gelirken ve giderken yaklaşık 0,3 saniye yarı saydam oluyor. Aynı denemede tam görünür can çubuğunun ("Charge in 2.5s") üstünde sayı yoktu. Bu kısa geçiş için kod eklemeye değmez.

## Gamepad gezinme yedeği daraltıldı (Claude)

- [x] Önceki turda eklenen yedek kuralı ("açı içinde düğme yoksa o yöndeki en yakın düğme") bütün ekranlarda tarandı. Bu kural yalnızca eskiden hiçbir şey yapmayan tuş basışlarını etkiliyor.
  - 844×390'da bu tür 40'tan fazla yeni hareket çıktı. Bazıları beklenmedikti: mağazada bir kartta sola basınca odak üstteki sekmeye çıkıyordu, Ayarlar'da sağa basınca kapatma düğmesine sıçrıyordu.
- [x] Yedek kural iki şekilde daraltıldı:
  - Hedefin basılan yöndeki uzaklığı en az yana kaymasının yarısı olmalı (yaklaşık 63°'lik bir açı).
  - Kural yalnızca yukarı ve aşağı basışlarda çalışıyor. Yana basışlarda ekran kenarındaki kapatma düğmesine ya da sekmelere tırmanmasın diye.

### Doğrulama · 14 Aralık 2026

- [x] Ana menü, savaş, mağaza, duraklatma, Ayarlar, Kraliyet sarayı, Rekorlar ve kalıntı ekranında, her düğme ve her yön için eski ve yeni davranış karşılaştırıldı. Kalan yeni hareketler:
  - Her boyutta: kalıntı ekranında soldaki ya da sağdaki karttan aşağı basınca "Take" düğmesine iniliyor (amaçlanan).
  - 568×320 ve 1440×900: ana menüde Continue'dan yukarı basınca sol üstteki ayar düğmesine gidiliyor (üstteki tek düğme).
  - 568×320: Ayarlar'da bir satırdan yukarı basınca üstteki ayara gidiliyor.
- [x] Konsolda hata yok.
- [x] Yan gözlem: Ana menüde Continue'nun üstünde kayıtlı oyunun modu ve dalgası zaten yazıyor ("Standard ◆ Wave 1 / 30"). Bu yüzden listedeki "Continue button detail" maddesi gereksiz.

## Gamepad ile kalıntı seçimi düzeltildi (Claude)

- [x] Kalıntı ekranında gamepad'in yön tuşları kartlar arasında geziyor ve A seçiyor. Ancak sağdaki kart seçiliyken aşağı basınca odak alttaki "Take" düğmesine inmiyordu, yani o kalıntı alınamıyordu. Sebep: Take düğmesi ortada ve geniş, sağ karttan bakınca "aşağı" yönünün kabul açısının dışında kalıyor.
- [x] Düzeltme: Basılan yönün açısı içinde hiçbir düğme yoksa odak, o yönde kalan en yakın düğmeye gidiyor. Açı içinde düğme varsa davranış eskisiyle aynı.
- [x] Yardım ekranındaki gamepad satırı zaten "A select" diyor, değiştirilmedi.

### Doğrulama · 14 Aralık 2026

- [x] Sahte bir gamepad ile 568×320, 844×390 ve 1440×900'de denendi. Her boyutta üç kartın her biri sağ yön, A, aşağı yön ve A ile alındı. Take düğmesinden yukarı basınca odak ortadaki karta dönüyor. Konsolda hata yok.

## Endless rekor bildirimi kontrol edildi (Claude)

- [x] Kod değişikliği yok. Kampanyadaki "New best wave!" bildirimi Endless'ta da çalışıyor. Bildirim, oyun başında kaydedilen en iyi dalgayla karşılaştırma yapıyor ve `save()` bu değeri Endless dalgalarında da güncelliyor. Bu yüzden önceki Endless rekoru 42 olan bir oyuncu 43. dalgaya geldiğinde bildirim bir kez çıkıyor (sesi ve titreşimiyle).
- [x] Tarayıcıda denendi: 42. dalgada bildirim yok, 43. dalgada "New best wave! 43" çıktı. Rekorlar ekranında ayrıca "Best Endless wave" satırı var.

## Klavye yardım listesi 844×390'da kontrol edildi (Claude)

- [x] Kod değişikliği yok. Yardım listesi 844×390'da hem normal hem büyük yazıyla açıldı; 13 satırın hepsi panele sığıyor. Büyük yazıda en uzun satır ("Call the next wave early · play again") panelin kenarına kadar uzanıyor ama taşmıyor.
- [x] Gamepad satırı bu boyutta gösterilmiyor. Kod onu yalnızca geniş ve en az 502 piksel yüksek ekranlarda gösteriyor, yani bu bilinçli bir tercih. Konsolda hata yok.

## Veteran denemesi: 1–10. dalgalar, 568×320 (Claude)

- [x] Kod değişikliği yok. Veteran modunda, her molada en ucuz geliştirmeyi ve parası yettiğinde kademeyi alan, kalabalıkta yetenekleri kullanan bir oyuncu oynatıldı. 1–9. dalgalar hasarsız geçti, kademe 3 dokuzuncu dalgada alındı.
- [x] 10. dalgadaki boss zamanında fark ediliyor:
  - 9. dalga sonrası mola kartı "Next in 12s · Ogre Warlord" diyerek bir sonraki dalganın boss dalgası olduğunu baştan söylüyor.
  - Boss gelince ekrana "Ogre Warlord · Charge at half HP" afişi çıkıyor.
  - Savaş boyunca üstte boss'un can çubuğu, yarı can işareti ve "Charge in 2.5s" geri sayımı görünüyor.
  - Kale en düşük 570/940 cana inip dalgayı geçti.
- [x] Kaybedince çıkan ipucu kaybın gerçek sebebini gösteriyor. Hiç geliştirme almayan bir oyuncu 5. dalgada şövalyelere yenilince "Upgrade damage to break through knight armor" çıktı. Ogre ve Dark King için ayrı ipuçları var (Frost Bell'i saldırıya sakla, Rally'yi muhafızlara kullan).
- [x] Küçük gözlem: Boss afişi açıkken uçuşan altın ve hasar sayıları afişin üstünden geçiyor. Afiş yine okunuyor, o yüzden ayrı bir madde açılmadı.

## Endless boss canları incelendi, değişiklik gerekmedi (Claude)

- [x] Önceki turda eklenen maddenin varsayımı ölçümle doğrulanmadı. Endless boss'ları dalgalara göre öteki düşmanlardan daha yavaş güçleniyor (geç dalga büyümesi onlara uygulanmıyor). Bir dalgadaki toplam düşman canının da küçük bir kısmını oluşturuyorlar: 40. dalgada 3,7 milyonun 0,5 milyonu, 50. dalgada 32 milyonun 2,7 milyonu. 41–49 ve 51–53. dalgalarda boss hiç yok.
- [x] Bot koşuları 45, 49, 51 ve 52 gibi boss'suz dalgalarda bitiyor. Endless'ı bitiren boss'lar değil, düşmanların toplam canının her dalga yaklaşık %16 artması; bu da modun amacına uygun. 7,7 milyon canlı kral 50. dalgada yok, o dalganın boss'u ejderha.
- [x] Liste boşaldığı için oyunu ve önceki incelemeleri temel alarak dört yeni madde eklendi.

## Endless'a geçişte hasar artık yumuşak düşüyor (Claude)

- [x] Endless hasar sınırı artık 31–35. dalgalar boyunca yavaş yavaş devreye giriyor (`C.endlessEase`). Önceden bir koçbaşı vuruşu 30. dalgada 600'ken 31. dalgada birden 165'e düşüyordu. Şimdi 30. dalgadan itibaren 600 → 551 → 400 → 165 şeklinde azalıyor; 31. dalga artık 30. dalgadan hafif vurmuyor.
- [x] Boss'lara daha yüksek bir sınır (2× ve 3×) denendi ama geri alındı. Endless boss'ları öldürülemeyecek kadar dayanıklı: 50. dalgada kralın 7,7 milyon canı var. Bu yüzden sonucu yalnızca boss'un saniye başına hasarı belirliyor. Daha yüksek sınırla bir koşu 50. dalgada tam candan tek dalgada bitti; önceki adımda giderilen ani bitişin aynısı. Boss'lar sıradan düşmanlarla aynı sınırı kullanmaya devam ediyor.
- [x] Endless boss canlarının oyunu belirlemesi için yapılacaklar listesine yeni bir madde eklendi.

### Doğrulama · 14 Aralık 2026

- [x] `qa/endless.cjs` (Codex çalıştırdı, sadece okuma izniyle; bu makinede Node yok): 10 Endless koşusunun bitiş dalgaları ve dalga başı can değerleri HEAD ile birebir aynı. Kampanyanın 20 tohumlu sonuçları ve 1–30. dalga düşman değerleri de değişmedi (Standard 10/10, Veteran 9/10).
- [x] Tarayıcıda hasar değerleri ölçüldü: koçbaşı 30. dalgada 600, 31'de 551, 33'te 400, 35'ten sonra 165. Ogre 31'de 501, 35'ten sonra 110. Ekran değişmediği için üç boyutta kontrol gerekmedi.

## Kayıtlı oyuna devam etme kontrolü (Claude)

- [x] Kod değişikliği yok. Oyun yerel bir sunucuda (127.0.0.1:8811) açıldı ve üç farklı anda sayfa yenilenip "Continue" ile devam edildi:
  - Dalga ortası (7. dalga, ekranda 5 düşman): dalga, altın, can, kalıntı, mühür, bütün geliştirme seviyeleri, kademe, puanlar ve hasarsız seri birebir geri geldi. Dalga kaldığı yerden sürdü ve temizlendi.
  - Dalga arası (7. dalga sonrası): mola süresi dahil her şey aynı geldi. Sonraki dalga normal başladı, hasarsız seri 7'den 8'e çıktı.
  - Kalıntı seçimi açıkken (5. dalga): aynı üç kart, kalıntı seçim ekranında geri geldi.
- [x] Kaybedilen bir oyunda devam kaydı tutulmadığı da görüldü; bu beklenen davranış.
- [x] Konsoldaki "fetching the script" hatası, tarayıcı panelinin çevrimdışı yardımcı dosyayı (`sw.js`) yüklememesinden. Sunucuya bu dosya için istek hiç gelmedi, oyun da hatayı yakalıyor. Titreşim uyarıları testin kendisinden.
- [x] Ekranda bir şey değişmediği için üç boyutta kontrol gerekmedi.

## Büyük yazı ayarında sonuç ekranı düzeltildi (Claude)

- [x] Büyük yazı açıkken 568×320'de mağaza, dalga arası kartı, sonuç ekranı ve Rekorlar kontrol edildi. Mağaza, dalga arası kartı ve Rekorlar sığıyordu.
- [x] Sonuç ekranında iki çakışma vardı, ikisi de düzeltildi:
  - "Waves cleared" yazısı yanındaki "1 flawless" notunun üstüne biniyordu. Satırda yan not (hasarsız dalga, en hızlı dalga, yeni rekor) varsa etiketin genişliği artık o notun başladığı yere kadar sınırlı.
  - Sağ paneldeki "First relic after wave 5" satırı, altındaki "Tap for damage by source" ipucuna değiyordu. İpucu gösterildiğinde üstteki iki satır biraz yukarı kaydırılıyor.

### Doğrulama · 14 Aralık 2026

- [x] Sonuç ekranı 568×320, 844×390 ve 1440×900'de büyük yazıyla çakışmasız. Konsolda hata yok.

## Kalıntı klavyeyle seçilebiliyor (Claude)

- [x] Kalıntı seçim ekranında 1, 2 ve 3 tuşları o sıradaki kartı seçiyor, Enter seçili kalıntıyı alıyor. Bu ekranda sayı tuşları artık oyun hızını değiştirmiyor. Başka her yerde hız tuşları eskisi gibi çalışıyor.
- [x] Klavye yardım listesindeki satır "1 / 2 / 3 · Game speed · pick a relic" olarak güncellendi.

### Doğrulama · 14 Aralık 2026

- [x] 844×390: kalıntı ekranında 3'e basınca Lion Shield seçildi ve hız 1× kaldı (önceden 3× oluyordu). Ardından 1 ile Split Fletching seçildi, Enter ile alındı ve savaş ekranına dönüldü. Seçimden sonra 2 tuşu hızı normal şekilde 2× yaptı.
- [x] Yardım listesi 568×320 ve 1440×900'de sığıyor. Konsolda hata yok.

## Üçüncü deneme oyunu: 11–20. dalgalar, 1440×900 (Claude)

- [x] Kod değişikliği yok. Kademe alan ve yetenekleri kullanan bir oyuncu, fare ve klavyeyle 20. dalgaya kadar oynatıldı. 10. ve 15. dalga sonrasındaki kalıntı seçimleri ekranda incelendi.
- [x] İyi çalışanlar: Kademe 3 (9. dalga) ve kademe 4 (16. dalga) zamanında alındı. Ateşli oklar kademe 3'ten sonra satın alınabildi. 11–20. dalgalar hasarsız geçti. Kalıntı kartları büyük ekranda okunaklı.
- [x] Bulunan hata: Kalıntı seçim ekranında 1–3 tuşları kart seçmiyor, oyun hızını değiştiriyor. 3'e basınca oyun sessizce 3× hıza geçti. Klavyeyle kalıntı seçmenin de bir yolu yok. Yapılacaklar listesine en üste eklendi.
- [x] Konsoldaki iki `navigator.vibrate` uyarısı testten kaynaklanıyor (bu sayfa yüklemesinde titreşim taklit edilmemişti); oyunun hatası değil.

## Endless artık kademeli bitiyor (Codex, Claude inceledi)

- [x] Değişiklik yalnızca Endless modunu, yani 30. dalgadan sonrasını etkiliyor. Her düşmanın bir vuruşu, saldırı aralığının her saniyesi için en fazla 55 hasarla sınırlandı. Koçbaşları dalga başına daha hızlı yürüyor (en fazla 3 kat). Ayarlar `C.endlessDps`, `C.endlessRamSpeed` ve `C.endlessRamMax` olarak eklendi. Kod Codex'e yazdırıldı; farkı Claude inceledi ve açıklama satırını netleştirdi.
- [x] Sonuç: koçbaşları kaleye daha erken ulaşıyor ama iki vuruşta öldürmek yerine kaleyi dalgalar boyunca yıpratıyor. Örnek: 43. dalgada bir koçbaşı vuruşu 1594 yerine 165.
- [x] Codex'in Node ölçümü (aynı akıllı bot, 10 tohum):
  - Koşular eskiden 43–45. dalgada bitiyordu, şimdi 45–52'de bitiyor. Ortalama 44,0'dan 48,7'ye çıktı.
  - Kaybedilen dalgadan önce en az iki dalga can kaybı görülen koşu sayısı: önce 0/10, şimdi 9/10.
  - Örnek koşu: dalga başında kale canı %97 → %73 → %54 → %52, ardından kayıp.
- [x] Kampanya değişmedi. 1–30. dalgalardaki bütün düşman değerleri ve 20 tohumlu kampanya sonuçları birebir aynı: Standard 10/10 zafer; Veteran 9/10, kayıp yine 10. dalgada.
- [x] Bilinen yan etki: Sınır bosslara da uygulanıyor. Ayrıca 31. dalgadaki koçbaşı vuruşu (165), 30. dalgadakinden (600) düşük. Yani Endless'ın ilk dalgaları hasar bakımından kampanyanın sonundan daha yumuşak. Bunun için yapılacaklar listesine bir madde eklendi.

### Doğrulama · 14 Aralık 2026

- [x] Tarayıcıda: 30. dalga koçbaşı 600 hasar (değişmemiş). 31, 43 ve 50. dalgalarda 165. Hız 43. dalgada 132 (önceden yaklaşık 46). Konsolda hata yok.
- [x] Ekran değişmediği için üç boyutta kontrol gerekmedi. Codex'in ölçüm dosyası `qa/endless.cjs` yerel olarak git dışında tutuluyor, depoya eklenmedi.

## Endless zorluk eğrisi (Claude)

- [x] Kod değişikliği yok; yalnızca ölçüm. Akıllı bot (`botRunSmart`, tohumlar i×7919, okul i%4) Endless modunda 60. dalgaya kadar devam edecek şekilde kopyalandı. Kopya geçici dosyada, depoya eklenmedi. Standard modda 10 koşu yapıldı.
- [x] Sonuç: koşular 43, 43, 43, 43, 43, 43, 45, 45, 45 ve 49. dalgada bitti. İnceleme için üç koşu dalga dalga izlendi:
  - Kale 42. dalgaya kadar %100 canda kalıyor. Sonra tek dalgada düşüyor; en uzun koşuda bu 49. dalgada oldu.
  - Zararın tamamını koçbaşları (ram) veriyor. 43. dalgada bir koçbaşının canı 678 bin, bir vuruşu 1594; kalenin azami canı 2150. Yani iki vuruş yetiyor.
- [x] Neden: Endless'ta düşman canı her dalgada ×1,156, saldırı ×1,078 büyüyor. Canlar yaklaşık 5 dalgada ikiye katlanıyor. Botun yükseltmeleri dolmamıştı (ör. can 15/30, zırh 9/18, güç 17/40), ama altın üstel büyümeye yetişemiyor.
- [x] Değerlendirme: Endless'ın bir noktada bitmesi doğal. Sorun bitişin uyarısız olması: kale tam candan tek dalgada düşüyor. Yapılacaklar listesine bunun için bir denge maddesi eklendi. Liste bittiği için üç yeni madde daha eklendi.

## Sekme arka plana geçince (Claude)

- [x] Kod değişikliği yok; yalnızca kontrol. Sekme ya da uygulama arka plana geçince (`visibilitychange` ve `pagehide`) oyun duruyor, açık paneller kapanıyor, kayıt alınıyor ve ses bağlamı askıya alınıyor. Geri dönünce ses devam ediyor ve müzik zamanlayıcısı yeniden eşitleniyor, böylece biriken notalar bir anda çalmıyor. Oyun duraklatılmış kalıyor; oyuncu kendisi devam ettiriyor.
- [x] Zaman atlaması yok: Sekme gizliyken simülasyon ilerlemiyor. Döndükten sonraki ilk karede eklenebilecek süre de en fazla 200 ms ile sınırlı.

### Doğrulama · 14 Aralık 2026

- [x] Tarayıcıda gizli sekme taklit edildi. Yükseltme paneli açıkken oyun duraklatıldı, panel kapandı ve duraklatma ekranı geldi. Geri dönünce oyun duraklatılmış kaldı ve oynanan süreye ekleme olmadı (0 sn).
- [x] Ses kısmı tarayıcıda denenemedi, çünkü testte gerçek bir dokunuş olmadığından ses hiç başlamamıştı. Bu kısım kod okunarak kontrol edildi (`suspend` / `resume` ve zamanlayıcı eşitleme). Konsolda hata yok.
- [x] Ekran düzeni değişmediği için üç boyutta kontrol gerekmedi.

## Yükseltme kartı açıklamaları, 568×320 (Claude)

- [x] Kod değişikliği yok; yalnızca kontrol. Küçük ekranda bir yükseltme kartına dokununca açıklaması panelin altındaki şeritte çıkıyor. Üç sekmedeki 14 yükseltmenin (Weapon, Tower, Economy) açıklamaları tek tek açılıp ölçüldü.
- [x] 8 açıklama tek satıra sığıyor. 6 açıklama (Range, Multi-shot, Crit damage, Fire arrows, Max HP, Armor) iki satıra kayıyor. En uzunu olan Range ("Attack distance from the wall. The gold marker shows your current reach.") ekran görüntüsünde iki satır olarak tam görünüyor. Diğer beşi daha kısa olduğu için onlar da sığıyor.
- [x] Hepsi yükseltmenin ne yaptığını sade bir dille anlatıyor; değiştirilecek bir metin bulunmadı.
- [x] Not: Büyük ekranlarda (844×390 ve üstü) açıklamalar bu şerit yerine kartın yanındaki ipucu kutusunda gösteriliyor. Bu madde yalnızca 568×320'yi kapsadığı için diğer boyutlar denenmedi. Konsolda hata yok.

## Kalıntı simgesi ve ipucu kutusu çakışması (Claude)

- [x] Kontrol: Savaş ekranının sağ altındaki kalıntı simgesine dokununca kalıntının adı ve etkisi zaten gösteriliyordu (ör. "Rowan Heart ◆ Restore an extra 12% of max HP after each wave"). Bu yüzden bu konuda yeni bir şey eklenmedi.
- [x] Bulunan sorun: 568×320'de 3 veya daha fazla kalıntı varken simge satırı sola doğru uzuyor ve ipucu kutusu ilk simgenin üstüne biniyordu. Dört kalıntıyla kalp simgesi kutunun altında kalıyordu.
- [x] Düzeltme: Küçük ekranlarda ipucu kutusu artık nişangâh ile kalıntı satırı arasına yerleşiyor. Aradaki boşluk kutuya yetmezse kutu bir sıra yukarı, savaş alanının üstüne kayıyor. Büyük ekran düzeni değişmedi.

### Doğrulama · 14 Aralık 2026

- [x] 568×320, 4 kalıntı: kutu simgelerin üstünde, dört simge de açıkta. 2 kalıntıyla yerleşim eskisi gibi; boşluk hesapla doğrulandı (308 ≥ 300 px), ekran görüntüsü alınmadı.
- [x] 844×390, 5 kalıntı: kutu kendi sırasında, simgelerle çakışmıyor. 1440×900, 5 kalıntı: düzen değişmedi.
- [x] Konsolda hata yok.

## İlk taç ödülü açıklanıyor (Claude)

- [x] Bir dalga temizlenip ilk kez taç kazanıldığında (dalga arası kartında "+1 crown") bir kerelik ipucu çıkıyor: "Crowns carry over: spend them in the Royal court". Böylece yeni oyuncu tacın oyun sonrasına kalan bir ödül olduğunu ve nerede harcanacağını öğreniyor.
- [x] Ekranda başka bir bildirim (ör. "Unlocked · Sea Glass") varken ipucu bekliyor, o bildirim bitince çıkıyor. Kalıntı seçimi, yükseltme paneli ya da duraklatma açıkken çıkmıyor. Bir kez gösterilince tekrarlanmıyor. Ayarlardaki "Reset tips" ile sıfırlanıyor.

### Doğrulama · 14 Aralık 2026

- [x] 5. dalga sonunda ipucu önce bekledi (kalıntı seçimi ve "Unlocked" bildirimi vardı), ardından çıktı.
- [x] 568×320: tek satır, nişangâhın sağında. 844×390 ve 1440×900: ortada, okunaklı. İkinci kez çıkmadı. Konsolda hata yok.

## Sonraki kademe için altın biriktirme ipucu (Claude)

- [x] Dalga arasında şu durum oluşunca bir kez ipucu çıkıyor: sonraki silah kademesinin seviye şartı tamam ama altın yetmiyor. Metin: "Crossbow is ready: save 171 more gold to unlock it" (kademe adı ve eksik altın o anki duruma göre yazılıyor). İpucu 5 saniye ekranda kalıyor.
- [x] İpucu yalnızca savaş ekranında, dalga arasında gösteriliyor. Kalıntı seçimi, yükseltme paneli, duraklatma ya da başka bir ipucu açıkken çıkmıyor. Bir kez gösterilince tekrar çıkmıyor. Ayarlardaki "Reset tips" ile sıfırlanıyor.
- [x] Neden: 4–10. dalga deneme oyununda her altını en ucuz yükseltmeye harcayan oyuncu Crossbow'u hiç alamadı ve 10. dalgada tam candan kaybetti. Kademe alındığında üç denemenin üçü 10. dalgayı geçti.
- [x] Oyun kuralı değişmedi, yalnızca ipucu eklendi. Bu yüzden bot simülasyonu çalıştırılmadı. Backlog maddesindeki "Upgrades düğmesini işaretle" kısmı yapılmadı; bu oyuncu ipucu çıktığında zaten tüm altınını harcamış oluyor, asıl gereken mesaj.

### Doğrulama · 14 Aralık 2026

- [x] Her altını harcayan test oyuncusunda ipucu 2. dalganın arasında çıktı (6 silah seviyesi, 9 altın).
- [x] 568×320: tek satıra sığıyor, nişangâhın sağında. 844×390 ve 1440×900: ortada, okunaklı.
- [x] İkinci kez çıkmıyor. Yükseltme paneli açıkken tetiklenmiyor. Konsolda hata yok.

## İkinci deneme oyunu: 4–10. dalgalar, 844×390 (Claude)

- [x] Kod değişikliği yok. Yeni oyuncuyu taklit eden basit bir oyuncu kullanıldı: her arada en ucuz yükseltmeyi alıyor, yetenek kullanmıyor. İlk kalıntı seçimi (5. dalga sonrası) dokunarak yapıldı.
- [x] İyi çalışanlar: kalıntı seçimi açık (üç kart, birer satır açıklama, seçince "Take Ember Stone" düğmesi). Dalga arası kartı, sıradaki dalganın tehlikesini yazıyor ("Iron elite · extra HP"). Kayıp ekranındaki ipucu ("Save Frost Bell for the ogre's charge…") yerinde.
- [x] En önemli bulgu: Bu oyuncu her altını en ucuz yükseltmeye harcadığı için Crossbow kademesine hiç para biriktiremedi. Silah seviyesi şartı 5. dalgada tamamdı, ama elinde yalnızca 5 altın kaldı. Sonuç: 10. dalgadaki boss (Ogre Warlord), kaleyi tam candan (1050) sıfıra indirdi. Aynı oyuncu kademeleri de alınca üç denemenin üçünde 10. dalgayı 761–1050 canla geçti. "Need N more gold" uyarısı yalnızca kademe sekmesinde görünüyor.
- [x] Yapılacaklar listesine üç yeni madde eklendi ve en üste konuldu: kademe için para biriktirme ipucu, ilk "+1 crown" ödülünün açıklanması, savaş ekranındaki kalıntı simgesinin dokununca ne yaptığının kontrolü.
- [x] Konsolda hata yok.

## Copy result'ta en uzun Flawless serisi (Claude)

- [x] "Copy result" ile kopyalanan özet metindeki Flawless satırına, en uzun hasarsız seri 2 veya daha fazlaysa, en iyi seri ekleniyor. Örnek: "Flawless waves: 5 (best ×3)".
- [x] Seri 1 ise satır eskisi gibi "Flawless waves: 1" kalıyor. Hasarsız dalga yoksa satır hiç yazılmıyor.

### Doğrulama · 14 Aralık 2026

- [x] Panoya yazılan metin yakalanıp üç durum denendi: hasarsız dalga yok → satır yok; 1 dalga, seri 1 → "Flawless waves: 1"; 5 dalga, seri 3 → "Flawless waves: 5 (best ×3)". Konsolda hata yok.
- [x] Bu değişiklik yalnızca panoya kopyalanan metni etkiliyor, ekranda bir şey değişmiyor. Bu yüzden üç ekran boyutunda kontrol gerekmedi.
- [x] Liste bittiği için dört yeni madde eklendi: 4–10. dalgaları yeni oyuncu gibi oynama, yükseltme kartı açıklamalarının küçük ekrana sığması, sekme gizlenince oyunun durması, Endless modunda zorluk eğrisi.

## Dalga arası kartında tekrar yok (Claude)

- [x] Kale hasar almadan biten dalganın kartında başlık zaten "Flawless" diyor. Bu yüzden alt satırdaki "No damage taken" yazısı kaldırıldı.
- [x] Dalgada kazanılan altın artık etiketli: "+88g" yerine "88g earned". Böylece başlıktaki temizleme ödülüyle ("+28g") karışmıyor.
- [x] Hasar alınan dalgada satırın sonunda yine "−30 HP" görünüyor.

### Doğrulama · 14 Aralık 2026

- [x] 568×320, hasarsız dalga: "6 foes defeated · 88g earned", başlıkta "Flawless". Satır sığıyor.
- [x] 844×390, hasar alınan dalga: "8 foes defeated · 125g earned · −30 HP".
- [x] 1440×900: kart sorunsuz göründü. Özet satırı birkaç saniye sonra kendiliğinden düşman önizlemesine geçtiği için bu boyutta özet yerine önizleme görüldü. Özet satırının kodu her boyutta aynı. Konsolda hata yok.

## İpucu kutusu nişangâhın üstüne binmiyor (Claude)

- [x] Küçük ekranlarda kısa ipucu kutusu (ör. "Gold left unspent…") artık sol alttaki atış nişangâhının sağından başlıyor. Ekran yeterince genişse kutu yine ortada duruyor; sağ kenardan 10 piksel içeride kalıyor.
- [x] Büyük ekran düzeni değişmedi; orada kutu zaten nişangâhtan uzakta.

### Doğrulama · 14 Aralık 2026

- [x] 568×320: kutu nişangâhın hemen sağında, ikisi de tamamen görünüyor.
- [x] 844×390: kutu ortada, nişangâhla arasında boşluk var.
- [x] 1440×900: değişiklik yok, kutu ortada. Konsolda hata yok.

## Hasar kartında tek ondalık (Claude)

- [x] Silah sekmesindeki Damage kartı artık değeri en fazla bir ondalıkla gösteriyor: "22.32 → 26.64" yerine "22.3 → 26.6", tam sayılarda "→ 31". Yalnızca görünüm değişti; denge ve hesaplama aynı.
- [x] Fire rate ve Range gibi diğer kartlar iki ondalıkla gösterilmeye devam ediyor (ör. "1.28/s → 1.44/s"); orada ince farklar anlamlı.

### Doğrulama · 14 Aralık 2026

- [x] Hiç yükseltme yokken "18 → 22.3", iki seviyede "26.6 → 31" görünüyor; Fire rate "1.28/s → 1.44/s" olarak kaldı.
- [x] 568×320, 844×390 ve 1440×900'de kart düzgün; konsolda hata yok.

## İlk kez oynayan biri gibi deneme, 568×320 (Claude)

- [x] Kodda değişiklik yok. Oyun yeni bir sekmede sıfırdan açıldı (`data:` sayfasında kayıt tutulmadığı için her açılış yeni oyuncu gibi). Ana menü → Start Campaign → Upgrades → Damage satın alma → 1. dalga → Start now → 2. ve 3. dalga oynandı. Hepsi dokunmayla yapıldı.
- [x] İyi çalışanlar:
  - Menü sade.
  - İlk ipucu ("Your tower fires automatically. Open Upgrades…") açık ve anlaşılır.
  - Upgrades düğmesi parlayarak dikkat çekiyor.
  - Satın alma ve "Start now" ilk dokunuşta çalıştı.
  - "Gold left unspent" ipucu doğru zamanda çıktı.
- [x] Takılınan üç nokta yapılacaklar listesine yeni madde olarak eklendi:
  - Hasar kartında iki ondalık basamak görünüyor ("22.32 → 26.64"). Yeni oyuncu için okuması zor.
  - "Gold left unspent" ipucu kutusu, sol alttaki atış nişangâhının üstüne biniyor.
  - Hasarsız geçilen dalganın kartında aynı bilgi iki kez yazıyor: başlıkta "Flawless", özet satırında "No damage taken". Ayrıca ödül ve kazanılan altın ("+28g" / "+88g") etiketsiz yan yana duruyor, karıştırılabilir.
- [x] Konsolda hata yok.

## Günlük görev yenilenmesi (Claude)

- [x] Listeye üç yeni madde eklendi: günlük görev kontrolü, ilk kez oynayan biri gibi deneme, Copy result'a en uzun Flawless serisi.
- [x] Kod değişikliği yok; yalnızca kontrol. Günlük görevler bilgisayarın yerel takvimine göre yenileniyor, "son oynamadan 24 saat geçti mi" hesabına göre değil.
- [x] Yenileme üç yerde tetikleniyor: oyun açılırken, her görev ilerlemesi sayılmadan önce ve oyun açıkken 30 saniyede bir. Görevler (Quests) sekmesi açıksa ekran da yeniden çiziliyor.

### Doğrulama · 14 Aralık 2026

- [x] Aynı gün içinde yenileme bir şey değiştirmedi; ilerleme [2,1,3] olarak kaldı.
- [x] Ertesi gün taklit edildi. Gün bir arttı, ilerleme [0,0,0] oldu ve görevler değişti (wave/skill/tier → kill/buy/tier). Taçlar (7) ve onurlar (5) korundu. Konsolda hata yok.
- [x] Not: Kayıtlı dosyadan açılış yolu tarayıcıda denenmedi, çünkü `data:` sayfasında localStorage çalışmıyor. Kod okunarak kontrol edildi: yükleme `day` değerini okuyor, ardından `refreshDay()` çalışıyor.

## Flawless zili (Claude)

- [x] Kale hasar almadan temizlenen dalgada, dalga sonu kornasından yaklaşık 0,4 saniye sonra üç notalı, yükselen, yumuşak bir zil çalıyor.
- [x] Ses, oyunun kendi ses sentezleyicisinde üretiliyor (yeni bir `'flawless'` sesi), dışarıdan ses dosyası kullanılmıyor. Efekt ses seviyesi ayarına ve sessiz moda uyuyor.
- [x] Son dalgada (zafer) zil çalmıyor; o anda zaten zafer müziği var.
- [x] Oyun dengesi etkilenmiyor.

### Doğrulama · 14 Aralık 2026

- [x] 1. dalga hasarsız bitti: önce "clear", sonra "flawless" sesi çaldı.
- [x] 2. dalgada kale hasar aldı: yalnızca "clear" çaldı.
- [x] Ses motoru çalışır durumda (AudioContext "running") ve hata vermedi. Konsolda hata yok.
- [x] Not: Ekranda görsel bir değişiklik olmadığı için farklı ekran boyutlarında kontrol yapılmadı. Sesin kulağa nasıl geldiği dinlenerek denenmedi.

## Kare süresi ölçümü (Claude) — kısmi

- [x] Kodda değişiklik yok, yalnızca ölçüm yapıldı.
- [x] Ölçüm 1440×900'de, 27. dalgada, 3× hızda yapıldı. Kale hasar almayacak şekilde ayarlandı. Ekranda aynı anda en fazla 36 düşman ve 234 efekt vardı.
- [x] Oyun hesaplamaları çok hafif: 3 adım (3× hızda bir kare) ortalama 0,17 ms, en kötü %5'lik dilimde (p95) 0,3 ms sürdü.
- [x] Çizim süresi ortalama 7,95 ms. Bu 16 ms sınırının altında; bu yüzden efekt azaltma modu (`perf.lean`) devreye girmedi.
- [x] p95 34 ms, en yüksek değer 110 ms çıktı. Bu ani sıçramalar, karelerin gizli bir pencerede peş peşe ve beklemeden çizilmesinden kaynaklanıyor olabilir.
- [x] Efekt azaltma eşiği kendi başına da denendi. Sürekli 22 ms'lik karelerle 26 karede açıldı, 4 ms'lik karelerle 18 karede kapandı. Yani mekanizma beklendiği gibi çalışıyor.
- [ ] Gerçek kare aralıkları (requestAnimationFrame ile) ölçülemedi. Uygulamanın içindeki tarayıcı paneli gizliydi ve kareler hiç çalışmadı.
- [ ] Sıçramaların gerçek olup olmadığını anlamak için oyun bir telefonda veya görünür bir tarayıcıda, 3× hızda ve geç bir dalgada oynanıp akıcılığına bakılmalı.
- [x] Not: İlk iki deneme yanlıştı, çünkü kale ölmüştü ve oyun durmuştu. Bunlar sonuçlara katılmadı.

## Denge kontrolü: bot simülasyonu (Claude)

- [x] Listeye üç yeni madde eklendi:
  - Denge kontrolü.
  - Kare süresi ölçümü.
  - Flawless için kısa bir ses.
- [x] Kod değişikliği yok; yalnızca ölçüm.
- [x] Güncel sürüm, otomatik oynayan bot ile her zamanki tohum değerleriyle oynatıldı (`botRunSmart`, tohumlar i×7919, mühür i%4).

### Sonuç · 14 Aralık 2026

| Mod | Kazanılan | Kaybedilen | Kaybın olduğu dalga |
|---|---|---|---|
| Standard | 10/10 | 0 | — |
| Veteran | 9/10 | 1 | 10 (boss dalgası) |

- [x] Sonuç, 13 Aralık'taki ölçümle (Standard 10/0, Veteran 9 galibiyet) birebir aynı. Bu oturumdaki değişiklikler oyun dengesini değiştirmemiş.
- [x] Kayıpların toplandığı yeni bir dalga yok, bu yüzden listeye yeni madde eklenmedi. 10. dalgadaki boss zaten bilinen zorluk noktası.
- [x] 20 oyun yaklaşık 8 saniyede bitti. Konsolda hata yok.

## Son oyunlar listesinde Flawless sayısı (Codex, Claude inceledi)

- [x] Biten her oyunun kaydına o oyundaki Flawless dalga sayısı (`f`) ekleniyor. Listenin en fazla beş oyun tutma sınırı değişmedi.
- [x] Kayıt yüklenirken `f` alanı yalnızca negatif olmayan bir tam sayıysa kabul ediliyor. Eski kayıtlarda bu alan yok; o oyunlar listede eskisi gibi görünüyor.
- [x] "Recent runs" listesinde Flawless sayısı 0'dan büyükse satıra " · 3 flawless" ekleniyor. Dar ekranda yazı küçültülmüyor, yerine kısa etiketler kullanılıyor ("Won · W45", "Fell at W12").
- [x] Bu maddeyi Codex yazdı. Değişikliği (3 yer, 6 satır) Claude satır satır inceledi.

### Doğrulama · 14 Aralık 2026

- [x] Veteran modda Storm mührüyle bir dalga hasarsız oynandı, sonra kale düşürüldü. Kayıt `f:1` ile listeye girdi.
- [x] `f` alanı olmayan eski bir kayıt satırında fazladan bir şey görünmedi.
- [x] Satırlar 568×320 (kısa etiketlerle), 844×390 ve 1440×900 boyutlarında sığdı. Konsolda hata yok.
- [x] Not: Kayıt yüklenirken yapılan doğrulama tarayıcıda denenmedi, çünkü `data:` sayfasında localStorage çalışmıyor. Kod incelemesiyle kontrol edildi.

## Erase progress yeni kayıtları da siliyor mu? (Claude)

- [x] Kodda değişiklik yok, yalnızca test yapıldı.
- [x] "Erase progress" düğmesi tüm kayıt dosyasını (`crownwatch_court_v1`) siliyor. Bu yüzden yakın zamanda eklenen alanlar da siliniyor: `fast`, `rec.flawless`, `rec.streak`.
- [x] Silme sonrasında ayarlar ve ses kapalı tercihi bilerek korunuyor.

### Doğrulama · 14 Aralık 2026

- [x] Test geçici bir yerel sunucuda (port 8811) yapıldı. Kayıttaki değerler: Flawless 3, en uzun seri 2, en hızlı dalga 1. dalga. "Erase progress" düğmesine iki kez basıldı ve sayfa yeniden yüklendi.
- [x] Silme sonrasında değerler 0, 0 ve boş (null) oldu. Records ekranında 568×320'de "Flawless waves 0" ve "Fastest wave clear —" göründü.
- [x] localStorage'da yalnızca `crownwatch_preferences` (ayarlar), `crownwatch_v1mute` (ses tercihi) ve yeni oluşturulmuş boş kayıt kaldı.
- [x] Konsoldaki tek hata, uygulamanın kendi tarayıcısındaki bilinen servis çalışanı (`sw.js`) hatası. Test bitince sunucu kapatıldı.

## Yardım listesinde Enter = "play again" (Claude)

- [x] Listeye üç yeni madde eklendi:
  - Yardım metni.
  - Erase progress'in yeni alanları silip silmediğinin kontrolü.
  - Son oyunlar (Recent runs) listesinde Flawless sayısı; Codex'e uygun bir iş.
- [x] Klavye listesindeki Enter satırı artık "Call the next wave early · play again" diyor.
- [x] Gamepad satırına "Start pause" de eklendi, fakat satır sığmak için küçüldü ve zor okunur oldu. Bu yüzden o değişiklik geri alındı. Start ile duraklatma zaten alışılmış bir kullanım.

### Doğrulama · 14 Aralık 2026

- [x] Enter satırı 568×320, 844×390 ve 1440×900'de sığdı. Konsolda hata yok.

## Gamepad: sonuç ekranında Start (Claude)

- [x] Oyun sonu ekranında gamepad'in Start tuşu artık büyük düğmeye basıyor: kale düştüyse "Try again", oyun kazanıldıysa "Endless mode". Klavyedeki Enter da aynı işi yapıyor.
- [x] Savaşta ve duraklatma ekranında Start eskisi gibi duraklatıp devam ettiriyor.

### Doğrulama · 14 Aralık 2026

- [x] Sahte bir gamepad ile 844×390'da denendi. Veteran modda kale düşürüldü; Start'a basılınca oyun 1. dalgadan yine Veteran modda başladı.
- [x] Savaş sırasında Start'a ikinci kez basılınca oyun normal şekilde duraklatıldı. Konsolda hata yok.
- [x] Not: Ekranda görsel bir değişiklik olmadığı için öteki ekran boyutlarına bakılmadı. Gerçek bir gamepad ile denenmedi.

## Rehber kitapta Flawless (Claude)

- [x] Rehber kitabın "Relics" sayfasındaki yeni sistemler listesine bir satır eklendi: "Flawless: clear a wave with no keep damage. Shown in Records; no reward."
- [x] İlk sürüm 568×320'de sığmak için küçülüyordu, bu yüzden metin kısaltıldı.

### Doğrulama · 14 Aralık 2026

- [x] Dört relic ile sayfada dokuz satır vardı; 568×320, 844×390 ve 1440×900'de hepsi sığdı. Konsolda hata yok.

## Sonuç ekranında Flawless sayısı (Claude)

- [x] Oyunda en az bir hasarsız (Flawless) dalga varsa, sonuç ekranındaki "Waves cleared" satırının ortasında "N flawless" notu çıkıyor.
- [x] Not, "Battle time" satırındaki "Fastest" notuyla aynı yerde ve aynı küçük, soluk yazıyla gösteriliyor. Sağdaki sayı sütunu değişmedi.

### Doğrulama · 14 Aralık 2026

- [x] İki dalga hasarsız oynandı, sonra kale düşürüldü. Sonuç ekranında "2 flawless" notu göründü.
- [x] 568×320, 844×390 ve 1440×900'de not satıra sığdı ve sayıyla çakışmadı. Konsolda hata yok.

## Records'ta en uzun Flawless serisi (Claude)

- [x] Listeye dört yeni madde eklendi:
  - En uzun Flawless serisi.
  - Sonuç ekranında Flawless sayısı.
  - Rehber kitapta Flawless açıklaması.
  - Gamepad'deki Start düğmesinin sonuç ekranında büyük düğmeye basması.
- [x] Çevrimdışı çalışmayı sağlayan dosya (`sw.js`) zaten her açılışta önce internetten güncel sürümü alıyor. Bu yüzden "güncelleme hazır" uyarısı listeye eklenmedi.
- [x] Oyunlar arası en uzun Flawless serisi `court.rec.streak` alanında tutuluyor. Mevcut kayıt doğrulaması bu alanı da kontrol ediyor.
- [x] Records ekranına yeni satır eklenmedi. Seri, mevcut satırın değerine yazılıyor ("128 · best ×12"). Satır adı da sığması için "Flawless waves" olarak kısaltıldı.

### Doğrulama · 14 Aralık 2026

- [x] Üç dalga hasarsız, dördüncüsü hasarlı oynandı. Kayıt iki kez yapıldı. Sonuç: toplam 3, en uzun seri 3; ikinci kayıt sayıları artırmadı.
- [x] Değerler büyükken (128 · best ×12) satır adının eski uzun hali 568×320'de değerle çakışıyordu. Kısaltılınca 568×320, 844×390 ve 1440×900'de sığdı. Konsolda hata yok.

## Records kayıtları sayfa yenilenince korunuyor mu? (Claude)

- [x] Kod değişikliği yok; yalnızca test.
- [x] Güncel dosya, geçici bir yerel sunucuyla (port 8811) servis edildi. D:\.claude'a ve 8799'daki eski sunucuya dokunulmadı. Test bitince sunucu kapatıldı.

### Doğrulama · 14 Aralık 2026

- [x] Boş kayıtla başlandı. 1. dalga hasarsız ve 22,6 saniyede temizlendi, sonra kaydedildi.
- [x] Sayfa yenilendikten sonra localStorage'da ve oyun içinde `rec.flawless = 1` ve `fast = {w:1, t:226}` duruyordu.
- [x] Konsolda tek hata var: "An unknown error occurred when fetching the script". Bu, servis çalışanının (`sw.js`) kaydından geliyor. Sunucu `sw.js` için hiç istek almadı; doğrudan istendiğinde dosya 200 ile dönüyor. Yani hata oyundan değil, uygulamanın iç tarayıcısının servis çalışanlarını engellemesinden kaynaklanıyor. Oyun bu hatayı zaten `catch` ile yutuyor.

## Art arda Flawless: "Flawless ×N" (Claude)

- [x] Art arda iki veya daha fazla dalga hasarsız temizlenirse mola kartı "Flawless ×N" diyor.
- [x] Kale hasar aldığında seri sıfırlanıyor. Yalnızca görsel; ödül ve denge değişmiyor.

### Doğrulama · 14 Aralık 2026

- [x] 568×320'de dört dalga: "Flawless", "Flawless ×2", hasarlı dalga (yazı yok), sonra yine "Flawless". Yazı karta sığdı, konsolda hata yok.
- [x] Not: 844×390 ve 1440×900'de ekran görüntüsü alınmadı; kart orada daha geniş.

## Copy result'ta Flawless sayısı (Claude)

- [x] Listeye üç yeni madde eklendi:
  - Copy result'ta Flawless sayısı.
  - Art arda gelen Flawless dalgalar için "Flawless ×N" yazısı.
  - Records kayıtlarının sayfa yenilendikten sonra korunduğunun denenmesi (yeni bir yerel test sunucusuyla).
- [x] Oyunda en az bir Flawless dalga varsa, "Copy result" metnine "Flawless waves: N" satırı ekleniyor.

### Doğrulama · 14 Aralık 2026

- [x] 1. dalga hasarsız temizlendi, ardından kale yıkıldı. Kopyalanan metinde "Flawless waves: 1" satırı göründü.
- [x] Konsolda hata yok. Yalnızca kopyalanan metin değişti, ekranda bir değişiklik olmadığı için farklı ekran boyutlarında kontrol gerekmedi.

## Records'ta toplam Flawless dalga (Claude)

- [x] Records ekranına "Flawless waves, all runs" satırı eklendi. Böylece satır sayısı 14'e çıktı (iki sütun, yedişer satır).
- [x] Toplam `court.rec.flawless` alanında tutuluyor. Mevcut kayıt doğrulaması `rec` alanlarını zaten kontrol ettiği için yükleme sırasında da denetleniyor.
- [x] Kaydetme fonksiyonu her seferinde yalnızca henüz eklenmemiş Flawless dalgaları ekliyor (`game.flawCounted`), bu yüzden tekrar tekrar kaydetmek sayıyı ikiye katlamıyor.

### Doğrulama · 14 Aralık 2026

- [x] 1. dalga hasarsız bitti; üç kez kaydedildi ve toplam 1'de kaldı.
- [x] 2. dalga da hasarsız bitince toplam 2 oldu.
- [x] 568×320, 844×390 ve 1440×900 boyutlarında 14 satır sığdı. Konsolda hata yok.
- [x] Not: Sayfa yenilendikten sonra toplamın korunması denenmedi; 8799 portundaki sunucu güncel dosyayı sunmuyor.

## Hasarsız dalga: "Flawless" (Claude)

- [x] Kale hiç hasar almadan temizlenen dalgada, mola kartındaki yazı "Wave 1 cleared · Flawless" oluyor.
- [x] Yalnızca bir bilgi notu; ek ödül yok, oyun dengesi değişmiyor.
- [x] Kale her hasar aldığında o dalga "hasarlı" olarak işaretleniyor; işaret her dalganın başında sıfırlanıyor.
- [x] Bir sonraki madde (Records'ta Flawless sayısı) için oyun içinde `game.stats.flawless` sayacı da tutulmaya başlandı.

### Doğrulama · 14 Aralık 2026

- [x] 1. dalga hasarsız bitti: "Wave 1 cleared · Flawless" yazdı ve sayaç 1 oldu.
- [x] 2. dalgada kaleye 5 hasar verildi: yazı "Wave 2 cleared" oldu, sayaç 1'de kaldı.
- [x] Yazı 568×320 ve 1440×900 boyutlarında kartın içine sığdı. Konsolda hata yok.
- [x] Not: 844×390'da kontrol edilmedi.

## Sonuç ekranında Enter (Claude)

- [x] Listeye üç yeni madde eklendi:
  - Sonuç ekranında Enter.
  - Kale hiç hasar almadan temizlenen dalgalar için "Flawless" yazısı.
  - Records ekranında toplam Flawless dalga sayısı.
- [x] Kale düştüğünde ya da oyun kazanıldığında Enter, ekrandaki büyük düğmeye basmakla aynı işi yapıyor: Try again ya da (zaferden sonra) Endless mode.
- [x] Fare kullanılan geniş ekranlarda bu düğmenin sağ üst köşesinde küçük bir "Enter" etiketi görünüyor. Duraklatma ekranındaki Resume düğmesinde etiket yok.

### Doğrulama · 14 Aralık 2026

- [x] Veteran modda Storm mührüyle oynanan bir oyunda kale düşürüldü. Enter'a basılınca oyun 1. dalgadan aynı mod ve aynı mühürle yeniden başladı.
- [x] Dalga sürerken basılan ikinci Enter bir şey yapmadı.
- [x] 844×390 ve 1440×900 boyutlarında etiket düğmenin içinde göründü. Konsolda hata yok.
- [x] Not: 568×320'de yalnızca tuş denendi, ekran görüntüsü alınmadı.

## Backspace ile yükseltmeyi geri alma (Claude)

- [x] Yükseltmeyi 3 saniye içinde karta dokunarak geri alma özelliği zaten vardı (da46957). Listedeki madde buna göre daraltıldı ve yalnızca klavye kısayolu eklendi.
- [x] Backspace, son yükseltmeyi 3 saniyelik süre içinde geri alıyor. Karta dokunmakla aynı kurallar geçerli:
  - Harcanan altının tamamı iade ediliyor.
  - O yükseltmeden kazanılan günlük görev ilerlemesi de geri alınıyor.
  - Bir taç kazanılmışsa yükseltme geri alınmıyor.
  - Tier açılışları geri alınamıyor.
- [x] Tarayıcının Backspace ile geri gitme davranışı engelleniyor. Oyun duraklatılmışken ya da süre dolduktan sonra Backspace bir şey yapmıyor.
- [x] Klavye yardım listesine "Backspace · Undo the last upgrade (3 s)" satırı eklendi.

### Doğrulama · 14 Aralık 2026

- [x] Damage yükseltmesi alındı (Lv 1, 500→475 altın). Backspace'e basılınca seviye 0'a döndü ve altın 500'e çıktı.
- [x] Backspace'e ikinci kez basmak bir şey yapmadı. Süre dolduktan sonra basmak da yükseltmeyi geri almadı.
- [x] Yardım listesi (14 satır) 568×320 ve 1440×900 boyutlarında sığdı. Konsolda hata yok.
- [x] Not: 844×390'da yalnızca tuşun çalıştığı denendi; yardım listesine bakılmadı.

## Kumandada LT/RT ile yükseltme sekmeleri (Claude)

- [x] Kumandanın LT tetiği yükseltme sekmelerinde geri, RT tetiği ileri gidiyor. Bu, klavyedeki Tab / Shift+Tab ile aynı işi yapıyor.
- [x] Savaş ekranında ve açık yükseltme panelinde çalışıyor. Telefon düzeninde yalnızca panel açıkken çalışıyor; klavye yardımı açıkken çalışmıyor.
- [x] Klavye yardımındaki Gamepad satırına "LT/RT tabs" eklendi.

### Doğrulama · 14 Aralık 2026

- [x] Sahte bir kumandayla denendi:
  - Panel kapalıyken, telefon düzeninde RT bir şey yapmadı.
  - Panel açıkken RT sekmeleri 0→1→2, LT 2→1→0→2 sırasıyla değiştirdi.
  - Geniş düzende RT sekmeyi değiştirdi.
- [x] 1440×900'de Gamepad satırı yardım listesine sığdı. Konsolda hata yok.
- [x] Gerçek bir kumandayla henüz denenmedi.

## Tab tuşuyla yükseltme sekmeleri arasında geçiş (Claude)

- [x] Listeye üç yeni madde eklendi:
  - Tab ile sekme değiştirme.
  - Kumandada LT/RT ile sekme değiştirme.
  - Yanlış bir satın almayı geri alma.
- [x] Tab tuşu Weapon, Tower ve Economy sekmeleri arasında ileri, Shift+Tab geri gidiyor. Böylece Z X C… kart tuşlarıyla fare kullanmadan her karta ulaşılabiliyor.
- [x] Kart tuşlarıyla aynı kurallara uyuyor:
  - Yalnızca savaş ekranında ya da açık yükseltme panelinde çalışıyor.
  - Oyun duraklatılmışken çalışmıyor.
  - Telefon düzeninde yalnızca yükseltme paneli açıkken çalışıyor.
  - Tarayıcının varsayılan Tab davranışı (odak değiştirme) engelleniyor.
- [x] Klavye yardım listesine "Tab · Next upgrade tab" satırı eklendi.

### Doğrulama · 14 Aralık 2026

- [x] Mağaza paneli açıkken Tab sekmeyi 0→1→2→0 sırasıyla değiştirdi, Shift+Tab 0→2 geri gitti.
- [x] Economy sekmesindeyken Z tuşu o sekmedeki ilk kartı satın aldı.
- [x] Geniş düzende de Tab çalıştı. Oyun duraklatılmışken bir şey yapmadı.
- [x] Yardım listesi 568×320 ve 844×390 boyutlarında sığdı. Konsolda hata yok.
- [x] Not: 1440×900'de yalnızca tuşun çalıştığı denendi; yardım listesinin o boyutta sığdığına bakılmadı.

## Records'ta tüm zamanların en hızlı dalgası (Claude)

- [x] Royal court › Records ekranına 13. satır olarak "Fastest wave clear" eklendi (ör. "W3 · 0:05"). Tüm oyunlardaki en hızlı dalga temizleme süresini gösteriyor.
- [x] Kayıt `court.fast = {w, t}` biçiminde tutuluyor; süre saniyenin onda biri cinsinden saklanıyor. Kayıt yüklenirken yalnızca geçerli pozitif tam sayılar kabul ediliyor.
- [x] Yalnızca daha hızlı bir dalga rekoru değiştiriyor.

### Doğrulama · 14 Aralık 2026

- [x] İlk kaydetmede 1. dalga 22,6 saniye olarak kaydedildi.
- [x] Daha yavaş bir dalga (99 sn) rekoru değiştirmedi.
- [x] Daha hızlı bir dalga (3. dalga, 5,04 sn) rekoru "W3 · 0:05" olarak güncelledi.
- [x] 568×320, 844×390 ve 1440×900 boyutlarında 13 satır sığdı. Konsolda hata yok.
- [x] Not: 8799 portundaki yerel sunucu D:\Crownwatch'taki güncel dosyayı değil, eski bir kopyayı sunuyor. Bu yüzden sayfa yenilendikten sonra kaydın korunduğu bu turda denenemedi; kaydetme mantığı bellekte test edildi.

## Erken çağırma düğmesinde "Enter" etiketi (Claude)

- [x] Geniş ekranlarda (W≥700) mola kartındaki "Start now" düğmesinin sağ üst köşesinde küçük, yarı saydam bir "Enter" etiketi var. Bu, yükseltme kartlarındaki tuş etiketleriyle aynı yaklaşım.
- [x] Yeni: Bu tuş etiketleri, kart etiketleri de dahil, artık yalnızca fare kullanılan cihazlarda görünüyor. Dokunmatik telefon ve tabletlerde (`hover: none`) gizleniyor. Önceden geniş bir telefonda yatay tutulunca da görünüyorlardı.

### Doğrulama · 14 Aralık 2026

- [x] 1440×900 ve 844×390 boyutlarında etiket düğmenin içinde göründü. Üst kenara çok yakın olduğu için 2 piksel aşağı kaydırıldı.
- [x] 568×320'de etiket görünmedi.
- [x] Konsolda hata yok.
- [x] Not: Test tarayıcısı dokunmatik ekranı taklit etmediği için dokunmatik cihazlarda gizlenme gerçek bir telefonda denenmeli.

## Kumanda bağlantısı kopunca oyunun durması (Claude)

- [x] Listeye üç yeni madde eklendi:
  - Kumanda bağlantısı kopunca oyunun durması.
  - Erken çağırma düğmesinde "Enter" etiketi.
  - Records ekranında tüm zamanların en hızlı dalgası.
- [x] Kullanılan kumandanın bağlantısı savaş sırasında koparsa (pil biterse, kablo çıkarsa) oyun kendiliğinden duruyor. Böylece kale korumasız kalmıyor.
- [x] Duraklatma ekranında, uyarı renginde "Controller disconnected · Reconnect it, then Resume" yazısı çıkıyor. Oyun devam ettirildiğinde bu yazı kayboluyor; sonraki duraklatmalarda görünmüyor.
- [x] Bağlantı kopunca kumanda takibi duruyor, bu yüzden oyun tekrar tekrar durdurulmuyor.

### Doğrulama · 14 Aralık 2026

- [x] Sahte bir kumandayla denendi: kumanda kaldırılınca oyun durdu ve yazı göründü.
- [x] Oyun devam ettirilip yeniden duraklatıldığında yazı görünmedi. Kumanda olmadan da oyun tekrar durmadı.
- [x] 568×320, 844×390 ve 1440×900 boyutlarında yazı sığdı. Konsolda hata yok.
- [x] Gerçek bir kumandayla henüz denenmedi.

## Oyun sonu özetinde en hızlı dalga (Claude)

- [x] Oyun boyunca, en kısa sürede temizlenen dalganın numarası ve süresi kaydediliyor. Süre, yeni dalga sayacından alınıyor.
- [x] Oyun sonu ekranında "Battle time" satırının ortasında küçük bir "Fastest W3 · 0:12" notu görünüyor. Aynı satırda yeni rekor yıldızı varsa bu not gösterilmiyor.
- [x] "Copy result" ile kopyalanan metne "Fastest wave: 3 in 0:12" satırı ekleniyor.

### Doğrulama · 14 Aralık 2026

- [x] Üç dalga oynandı ve kale yıkıldı. En hızlı dalga 1. dalga (0:22) olarak kaydedildi.
- [x] Kopyalanan metinde "Fastest wave" satırı göründü.
- [x] Not 568×320 ve 844×390'da sığdı; 1440×900'de alınan görüntüde not görünmüyor, orada kontrol edilmedi.
- [x] Konsolda hata yok.
- [x] Testte "Battle time" 0:00 göründü. Bunun nedeni testin oyunu doğrudan ilerletmesi; gerçek oyunda süre sayılıyor.

## Kumanda titreşimi (Claude)

- [x] Titreşim motoru olan standart bir kumanda bağlıysa, telefondaki titreşimler kumandaya da iletiliyor: kale vurulunca, kale zayıflayınca, boss gelince vb.
- [x] Telefondaki gibi çok parçalı titreşim desenleri kumandada tek ve kısa bir titreşime dönüşüyor. Süre, desendeki titreşim sürelerinin toplamı; en fazla 0,4 saniye.
- [x] Ayarlardaki Vibration seçeneğine uyuyor. Telefon titreşimi olmayan bir masaüstünde, titreşimli bir kumanda bağlanınca bu seçenek ayarlarda görünüyor.
- [x] Kumanda bağlı değilse hiçbir şey değişmiyor.

### Doğrulama · 14 Aralık 2026

- [x] Sahte bir titreşimli kumandayla denendi:
  - [40,60,40] deseni 80 ms'lik tek bir titreşim verdi.
  - 12 ms'lik titreşim aynen iletildi.
  - Vibration kapalıyken titreşim olmadı.
- [x] Konsolda yalnızca tarayıcının "kullanıcı henüz dokunmadı" uyarısı çıktı. Bu, testte telefon titreşimi taklit edilmediği için oldu; oyunda bir hata yok.
- [x] Gerçek bir kumandayla henüz denenmedi.

## Enter ile sonraki dalgayı erken çağırma (Claude)

- [x] Listeye üç yeni madde eklendi:
  - Enter ile sonraki dalgayı erken çağırma.
  - Kumanda titreşimi.
  - Oyun sonu özetinde en hızlı temizlenen dalga.
- [x] Dalgalar arasındaki molada Enter tuşu (numerik klavyedeki Enter dahil), erken çağırma düğmesiyle aynı işi yapıyor: sonraki dalgayı hemen başlatıyor ve aynı altın ödülünü veriyor.
- [x] Oyun duraklatılmışken, bir panel açıkken ya da dalga sürerken Enter'a basmak bir şey yapmıyor.
- [x] Klavye yardım listesine "Enter · Call the next wave early" satırı eklendi.

### Doğrulama · 14 Aralık 2026

- [x] 1. dalgadan sonraki molada Enter'a basıldı: 2. dalga başladı ve 24 altın ödül verildi.
- [x] Dalga başladıktan sonra basılan ikinci Enter bir şey yapmadı.
- [x] 568×320 ve 1440×900 boyutlarında yardım listesi sığdı; 844×390'da yalnızca tuşun çalıştığı denendi.
- [x] Konsolda hata yok.

## Masaüstünde dalga süresi (Claude)

- [x] Masaüstünde, üst çubuktaki dalga ilerleme çizgisinin sağında, o dalganın ne kadar sürdüğünü gösteren küçük bir sayaç var (ör. "0:42"). Özellikle Endless modunda dalgayı ne kadar hızlı temizlediğini görmek isteyenler için eklendi.
- [x] Sayaç oyun zamanıyla sayıyor: duraklatınca duruyor, hızlandırınca hızlanıyor. Her dalganın başında sıfırlanıyor; dalgalar arasındaki molada görünmüyor.
- [x] Telefon düzeninde ekran dar olduğu için sayaç gösterilmiyor.

### Doğrulama · 14 Aralık 2026

- [x] 1440×900'de 2. dalga sürerken, 7 saniyelik oyun zamanından sonra sayaç "0:07" gösterdi.
- [x] 844×390 ve 568×320'de sayaç görünmedi.
- [x] Konsolda hata yok.

## Kale zayıflayınca kalp atışı sesi (Claude)

- [x] Kalenin canı %30'un altına düştüğünde, ekrandaki kırmızı uyarıya ek olarak yumuşak, iki vuruşlu bir kalp atışı sesi çalıyor. Ses 0,9 saniyede bir tekrarlanıyor; can %15'in altına inince aralık 0,6 saniyeye düşüyor.
- [x] Ses mevcut ses motoruyla üretiliyor; efekt sesi ayarına ve sessiz moda uyuyor. Oyun duraklatılınca çalmıyor.
- [x] Görsel bir değişiklik yapılmadı.

### Doğrulama · 14 Aralık 2026

- [x] Can %50'deyken 1 saniyede 0 vuruş duyuldu.
- [x] Can %25'teyken 2 saniyede 3 vuruş duyuldu.
- [x] Can %10'dayken vuruşlar daha sık geldi.
- [x] Oyun duraklatılınca vuruş duyulmadı.
- [x] Konsolda hata yok.

## Duraklatma menüsünde yeniden başlatma (Claude)

- [x] Listeye üç yeni madde eklendi: duraklatma ekranında yeniden başlatma, kale canı azalınca kalp atışı sesi ve masaüstünde dalga sayacı.
- [x] Duraklatma ekranında "Main menu" düğmesinin yanına "Restart" düğmesi eklendi. Oyunu aynı mod ve aynı mühürle baştan başlatıyor; kötü bir başlangıçtan sonra menülerde dolaşmaya gerek kalmıyor.
- [x] Yanlışlıkla basılmasın diye iki dokunuşla çalışıyor. İlk dokunuş düğmeyi 3 saniyeliğine "Tap to restart" yapıyor, ikinci dokunuş oyunu baştan başlatıyor.
- [x] Not: Servis çalışanı (sw.js) her zaman önce ağdan yükleme yapıyor. Bu yüzden "yeni sürüm var" bildirimine gerek görülmedi ve listeye eklenmedi.

### Doğrulama · 14 Aralık 2026

- [x] Veteran modda ve Frost mührüyle oynanan bir oyunda 2. dalgada Restart'a iki kez dokunuldu. Oyun 1. dalgadan yeniden başladı; mod ve mühür aynı kaldı, oyun duraklatılmamış durumdaydı.
- [x] Tek dokunuşta oyun yeniden başlamadı, düğme yalnızca onay bekleme durumuna geçti.
- [x] 568×320, 844×390 ve 1440×900 boyutlarında üç düğme sığdı. Konsolda hata yok.

## Gamepad desteği (Codex, Claude inceledi)

- [x] Standart oyun kumandası destekleniyor. Kumanda her karede bir kez okunuyor. Bağlı kumanda yoksa yoklama duruyor ve yeniden bağlanınca başlıyor, böylece ek yük olmuyor.
- [x] Yön tuşları ve sol çubuk ekrandaki düğmeler arasında altın renkli bir odak çerçevesini gezdiriyor. Basılı tutunca önce 250 ms, sonra 120 ms aralıkla tekrar ediyor. Fare oynatılınca çerçeve gizleniyor.
- [x] Tuşlar:
  - A: seçili düğmeye basar.
  - B: geri gider; açık panel yoksa oyunu duraklatır.
  - LB: Rally.
  - RB: Frost Bell.
  - Y: Strike.
  - X: Aim'i değiştirir.
  - Start: oyunu duraklatır ya da devam ettirir.
- [x] Escape ile geri dönme mantığı `goBack()` fonksiyonuna, klavyedeki Strike mantığı da `strikeNearest()` fonksiyonuna taşındı. Böylece klavye ve kumanda aynı kodu kullanıyor; klavyenin davranışı değişmedi.
- [x] Klavye yardım listesine bir Gamepad satırı eklendi. Bu satır yalnızca büyük ekranlarda görünüyor.
- [x] Codex, Claude'un 5 saatlik kotası dolmak üzereyken çalıştı. Claude kota sıfırlandıktan sonra kodu inceleyip test etti.

### Doğrulama · 14 Aralık 2026

- [x] Sahte bir kumandayla denendi:
  - Aşağı tuşu odağı Strike'a, sağ tuşu Aim'e taşıdı.
  - LB ve RB yetenekleri kullandı.
  - Start ve B oyunu duraklatıp devam ettirdi.
- [x] Not: Tarayıcı paneli gizliyken ekran yenileme döngüsü çalışmadığı için test `pollPad()` doğrudan çağrılarak yapıldı.
- [x] 844×390 ve 1440×900 boyutlarında odak çerçevesi ve yardım satırı doğru göründü. Konsolda hata yok.
- [x] Gerçek bir kumandayla henüz denenmedi.

## Boss can çubuğunda yarı-can çentiği (Codex, Claude inceledi)

- [x] Boss can çubuğunun tam ortasına açık renkli ince bir çentik ve küçük bir üçgen eklendi. Bütün bosslar canları yarıya inince davranış değiştiriyor; çentik o noktayı gösteriyor. Eskiden ortada yalnızca süs amaçlı bir taş vardı.
- [x] Boss yarı cana ilk kez indiğinde çentik 0,8 saniye altın renginde parlıyor. "Hareketi azalt" açıkken yanıp sönmüyor, sabit parlak kalıyor. Bu her boss için bir kez oluyor.
- [x] Çentik, bossun ekrana geliş anındaki büyük çubukta da, normal çubukta da aynı şekilde çalışıyor.
- [x] Oyun dengesi değişmedi.

### Doğrulama · 14 Aralık 2026

- [x] Canı %60 olan bir Ogre canı %45'e indirildi; parlama süresi 800 ms olarak başladı.
- [x] Çentik 568×320 ve 1440×900 boyutlarında çubuğun ortasında görünüyor; boss adıyla ve ipucu satırıyla çakışmıyor. Konsolda hata yok.

## Menzil halkası (Codex, Claude düzeltti)

- [x] Range satın alınınca kulenin menzili savaş alanında altın renkli bir halka olarak 1,5 saniye görünüyor, sonra soluyor. Satın alma geri alınırsa halka eski menzile döner, çünkü her karede güncel değerle çiziliyor.
- [x] Masaüstünde fare Range kartının üzerindeyken iki halka çiziliyor: şu anki menzil soluk düz bir çizgiyle, bir sonraki seviyenin menzili kesik çizgiyle.
- [x] "Hareketi azalt" ayarı açıkken halka nabız gibi atmıyor; sabit durup kayboluyor.
- [x] Düzeltme: Codex halkanın merkezini okun çıktığı noktaya (x=156) koymuştu. Oysa hedefleme menzili duvardan (x=232) yatay olarak ölçüyor. Bu yüzden halka gerçek menzilin yaklaşık 76 piksel gerisinde kalıyordu. Claude merkezi duvarın yere değdiği noktaya taşıdı. Artık halka tam menzil sınırında yere değiyor.
- [x] Codex'in mermi koduna yaptığı gereksiz değişiklik geri alındı. Telefonda da görünsün diye çizgi kalınlaştırıldı.
- [x] Oyun dengesi değişmedi.

### Doğrulama · 14 Aralık 2026

- [x] Halka 568×320 ve 844×390 boyutlarında savaş alanında görünüyor ve menzil sınırındaki düşmanla hizalı.
- [x] 1440×900 boyutunda fare karta gelince iki halka çıktı.
- [x] Konsolda hata yok.

## Masaüstünde yükseltme tuşları (Codex, Claude düzeltti)

- [x] Masaüstünde Z X C V B N , . tuşları açık sekmedeki yükseltme kartlarını ekrandaki sırayla satın alıyor. Satın alma, kartın fiyat düğmesiyle aynı yoldan geçiyor; geri alma, ses ve "yetersiz altın" bildirimi aynen çalışıyor.
- [x] Genişliği 700 piksel ve üzeri olan ekranlarda her kartın sağ üst köşesinde küçük bir tuş harfi gösteriliyor.
- [x] Klavye yardım listesine "Buy upgrade card" satırı eklendi. Küçük ekranlarda satır yüksekliği listeye göre ayarlanıyor.
- [x] Codex Q, W, E, R… tuşlarını seçmiş ve Rally, Frost Bell ve Aim'i Shift+Q/E/T'ye taşımıştı. Bu, oyuncuların alıştığı tuşları bozardı. Claude yetenek tuşlarını eski haline getirdi ve kartları boş olan alt sıra tuşlarına taşıdı.
- [x] Oyun duraklatılmışken, menüde, ayarlarda, yardımda ya da Royal court açıkken tuşlar çalışmıyor.

### Doğrulama · 14 Aralık 2026

- [x] Z, X, C ve virgül doğru kartları satın aldı. Tower sekmesinde Z çalıştı; olmayan karta denk gelen B hiçbir şey yapmadı. Duraklatılmışken tuşlar çalışmadı. Q yine Rally'yi kullandı.
- [x] Yardım listesi 568×320, 844×390 ve 1440×900 boyutlarında sığdı. Konsolda hata yok.

## Harcanmamış altın uyarısı (Codex, Claude inceledi)

- [x] Dalga arası bittiğinde, eldeki altın alınabilecek en ucuz yükseltmenin üç katından fazlaysa bir ipucu çıkıyor: "Gold left unspent: upgrades work between waves and during them".
- [x] İpucu her oyuncuya bir kez gösteriliyor ve ipucu kaydındaki boş bit 25'e yazılıyor. Ayarlardaki "Reset tutorial tips" ile yeniden açılıyor.
- [x] Kontrol `WaveManager.begin()` içinde yapılıyor. Dalga ister Start düğmesiyle ister sayaçla başlasın, kontrol çalışıyor. İlk dalgada ve menüde çalışmıyor.
- [x] Claude ipucunun ekranda kalma süresini 1,45 saniyeden 4 saniyeye çıkardı, çünkü normal mesaj süresi okumaya yetmiyordu.
- [x] Oyun dengesi değişmedi.

### Doğrulama · 14 Aralık 2026

- [x] İpucu 2. dalgada çıktı, 3. dalgada tekrar çıkmadı.
- [x] 568×320, 844×390 ve 1440×900 boyutlarında metin sığdı. Konsolda hata yok.

## Mağazada "Next wave" ipucu (Codex, Claude inceledi)

- [x] Dalga arasında, sıradaki dalgaya en iyi karşılık veren yükseltme kartına küçük, altın renkli bir "Next wave" etiketi konuyor.
- [x] Eşleştirme:
  - Kalkanlılara karşı Piercing.
  - Okçu ve ejderhaya karşı Range.
  - Kurt binicilerine karşı Fire rate.
  - Şövalye, ogre ve krala karşı Damage.
- [x] Etiket yalnızca oyuncunun parası maliyetin en az %70'ini karşılıyorsa çıkıyor. Seviyesi dolmuş yükseltmelere etiket konmuyor.
- [x] Codex düşmanları sayıyla tartıyordu. Bu yüzden 3. ile 9. dalgalar arasında hep Fire rate önerildi. Claude ağırlığı düşmanın toplam canına göre hesaplanacak şekilde değiştirdi; koçbaşı Frost Bell'e kaldığı için hesaptan çıkarıldı. Şimdi öneriler 3–4. dalgada Fire rate, sonra Damage, 16. dalgada Piercing, 20. dalgada Range.
- [x] Oyun dengesi değişmedi; sadece arayüze ipucu eklendi.

### Doğrulama · 14 Aralık 2026

- [x] 568×320, 844×390 ve 1440×900 boyutlarında etiket kartın içine sığdı; fiyatı ve değer önizlemesini örtmedi. Konsolda hata yok.

## Tüm oyunlarda yetenek kullanımı (Codex, Claude inceledi)

- [x] Her oyunun Rally, Frost Bell ve Strike kullanım sayıları Royal court kaydına (`court.casts`) ekleniyor.
- [x] Tekrarlanan kayıtlar ve kaldığı yerden devam edilen oyunlar aynı kullanımı iki kez saymıyor (`game.castsCounted`). Bu, hasar toplamlarında kullanılan yöntemin aynısı.
- [x] Records sekmesine iki satır eklendi: "Abilities used, all runs" ve "Favourite ability · Strike 96". Toplam 12 satır oldu.
- [x] Kodu Codex yazdı. Claude farkı inceledi ve tarayıcıda test etti.

### Doğrulama · 14 Aralık 2026

- [x] Kısa bir oyunda yetenekler kullanıldı. `save()` üç kez çağrıldı ama toplam değişmedi.
- [x] 568×320, 844×390 ve 1440×900 boyutlarında 12 satır sığdı. Konsolda hata yok.
- [x] Not: İlk Codex çalıştırması 20 dakika girdi bekleyerek takıldı. Sonraki çalıştırmalarda Codex girdisi kapatılarak başlatılıyor (`< /dev/null`).

## Ayarlarda sürüm etiketi (Claude)

- [x] Ayarlar ekranında "Build 2026-12-14" etiketi var. Arkadaşın bir hata bildirirse hangi sürümü oynadığını söyleyebilir.
- [x] Tarih, sayfanın `document.lastModified` değerinden otomatik alınıyor. GitHub Pages'te bu yayın tarihi oluyor. Böylece her güncellemede elle değiştirmek gerekmiyor.
- [x] Geniş ekranlarda etiket sağ alt köşede, ses notunun yanında duruyor. Dar ekranlarda paneller ile kapatma düğmesinin arasında, sağda duruyor.

### Doğrulama · 14 Aralık 2026

- [x] 568×320, 844×390 ve 1440×900 boyutlarında etiket hiçbir şeyle çakışmadı. Konsolda hata yok.

## Duraklatma ekranında günlük görevler (Claude)

- [x] Liste bittiği için üç yeni madde eklendi:
  - Duraklatma ekranında görevler.
  - Ayarlarda sürüm etiketi.
  - Records'ta tüm oyunlardaki yetenek kullanımı.
- [x] Oyun duraklatılınca istatistiklerin altında günlük görev durumu altın renkte görünüyor, örneğin "Quests 1/3 · Use 4 abilities 1/4". Üç görev de bittiyse "Daily quests done ✓" yazıyor.
- [x] Görevler yalnızca mühür seçilen (oath'lu) seferlerde ilerlediği için satır sadece o seferlerde çıkıyor.

### Doğrulama · 14 Aralık 2026

- [x] Görev ilerlemesi üç durumla denendi: bir görev tamamlanmış, hepsi tamamlanmış, hiçbiri tamamlanmamış.
- [x] 568×320, 844×390 ve 1440×900 boyutlarında satır sığdı. Konsolda hata yok.

## Yetenek kullanım sayıları (Claude)

- [x] Her oyunda Rally, Frost Bell ve Strike'ın kaç kez kullanıldığı `game.stats.casts` içinde sayılıyor (`tally()`).
- [x] "Copy result" metnine "Abilities: Rally 1 · Frost Bell 1 · Strike 2" satırı eklendi.
- [x] Hiç yetenek kullanılmadıysa bu satır eklenmiyor.
- [x] Oyun dengesi değişmedi.

### Doğrulama · 14 Aralık 2026

- [x] Kısa bir oyunda yetenekler ve Strike kullanıldı. Sayılar doğru çıktı, paylaşılan metin doğru oluştu.
- [x] Kullanım yokken satır eklenmedi.
- [x] İlk denemede fazladan bir parantez sözdizimi hatası verdi; düzeltildi. Konsolda hata yok.
- [x] Ekran düzeni değişmedi.

## Tüm oyunlarda hasar dağılımı (Claude)

- [x] Her oyunun kaynağa göre hasarı artık Royal court kaydına (`court.dmg`) ekleniyor.
- [x] Toplamlara yalnızca henüz eklenmemiş kısım ekleniyor (`game.dmgCounted`). Böylece her 3 saniyede bir yapılan kayıtlar ve kaldığı yerden devam edilen oyunlar aynı hasarı iki kez saymıyor.
- [x] Kayıt yüklenirken yalnızca bilinen kaynak adları ve geçerli tam sayılar kabul ediliyor.
- [x] Records sekmesine iki satır eklendi: "Top damage · Arrows 60%" ve "Second damage · Seal powers 24%". Bu satırlar tüm oyunlardaki payları gösteriyor. Veri yoksa "—" görünüyor.
- [x] "Erase progress" bu verileri de siliyor, çünkü Royal court kaydının bir parçası.

### Doğrulama · 14 Aralık 2026

- [x] Yerel sunucuda (http) kısa bir oyun oynatıldı. `save()` üç kez çağrıldı; toplamlar aynı kaldı (oklar 203, ateş 12).
- [x] Sayfa yeniden yüklendiğinde toplamlar geri geldi.
- [x] 568×320, 844×390 ve 1440×900 boyutlarında 10 satırlık Records sayfası sığdı. Konsolda hata yok.
- [x] Testten sonra deneme kayıtları silindi.

## Savaş süresi (Claude)

- [x] Yapılacaklar listesi bittiği için üç yeni madde eklendi:
  - Savaş süresi.
  - Records sekmesinde tüm oyunlardaki hasar dağılımı.
  - Yetenek kullanım sayıları.
- [x] Sonuç ve duraklama ekranına altıncı satır olarak "Battle time" eklendi. Süre dakika:saniye olarak, bir saati geçerse saat:dakika:saniye olarak gösteriliyor.
- [x] Süre oyun zamanıyla sayılıyor; yani 3× hızda oynanan süre de 3 kat sayılıyor.
- [x] "Copy result" metnine de süre eklendi, örneğin "Best hit … · 12:34".
- [x] Eser olmadığında sağ panelde gösterilen silah çizimi, satır sayısı değişse bile eski aralıkla duruyor.

### Doğrulama · 14 Aralık 2026

- [x] `clockText` farklı değerlerle denendi: 5 saniye "0:05", 3725 saniye "1:02:05" ve geçersiz değer "0:00" oldu.
- [x] 754,6 saniyelik bir oyun "12:34" olarak gösterildi ve paylaşılan metne de aynen yazıldı.
- [x] 568×320, 844×390 ve 1440×900 boyutlarında altı satır, "★ New record" etiketi de görünürken sığdı. Konsolda hata yok.

## Paylaşılan sonuçta hasar kaynakları (Claude)

- [x] "Copy result" ile kopyalanan metne en çok hasar veren iki kaynak eklendi, örneğin "Damage: Arrows 57% · Seal powers 23%".
- [x] Hiç hasar sayılmadıysa bu satır eklenmiyor.
- [x] Kaynak adları artık tek bir yerde, `SOURCE_NAMES` sabitinde duruyor. Sonuç ekranı ve paylaşılan metin bu adları ortak kullanıyor.

### Doğrulama · 14 Aralık 2026

- [x] Kopyalanan metin denetlendi. Örnek değerlerle iki kaynak ve yüzdeleri doğru sırada çıktı. Kaynak verisi boşken satır hiç eklenmedi.
- [x] Sonuç ekranındaki hasar paneli ortak adlarla doğru çizildi. Konsolda hata yok.
- [x] Ekran düzeni değişmediği için tek boyutta kontrol yeterli görüldü.

## 1/2/3 tuşlarıyla oyun hızı (Claude)

- [x] Klavyede üst sıradaki ve sayısal tuş takımındaki 1, 2 ve 3 tuşları oyun hızını doğrudan 1×, 2× ve 3× yapıyor.
- [x] Seçilen hız, hız butonundaki gibi ayarlara kaydediliyor.
- [x] Tuşlar yalnızca oyun sırasında çalışıyor. Royal court veya Ayarlar açıkken etkisi yok.
- [x] Klavye yardımına (? / H) "1 / 2 / 3 · Game speed" satırı eklendi.

### Doğrulama · 14 Aralık 2026

- [x] Tuşlar 3, Numpad 2, 1, 3 sırasıyla basıldı. Hız 3 → 2 → 1 → 3 oldu, kayıtlı ayar 3 kaldı.
- [x] 568×320, 844×390 ve 1440×900 boyutlarında dokuz satırlık klavye yardımı ekrana sığdı. Konsolda hata yok.

## Oyun içinde yeni rekor (Claude)

- [x] Yapılacaklar listesi bittiği için üç yeni madde eklendi:
  - Oyun içinde yeni rekor bildirimi.
  - 1/2/3 tuşlarıyla oyun hızını değiştirme.
  - Sonuç paylaşımında en çok hasar veren kaynakları gösterme.
- [x] Oyuncu önceki en iyi dalgasını geçtiği anda "New best wave! N" mesajı çıkıyor. Mesaj eser sesiyle ve kısa bir titreşimle geliyor.
- [x] Mesaj her oyunda yalnızca bir kez çıkıyor. Daha önce hiç rekoru olmayan oyuncuda çıkmıyor.
- [x] Karşılaştırma, oyun başında alınan rekor kaydına (`game.recBase`) göre yapılıyor. Böylece oyun sırasında yapılan otomatik kayıtlar karşılaştırmayı bozmuyor.

### Doğrulama · 14 Aralık 2026

- [x] Önceki en iyi dalga 3 olan oyuncuyla denendi:
  - 3. dalgada mesaj çıkmadı.
  - 4. dalgada mesaj çıktı.
  - 5. dalgada tekrar çıkmadı.
- [x] Rekoru olmayan oyuncuda mesaj çıkmadı. Yeni bir oyunda bildirim yeniden hazır oldu.
- [x] 568×320, 844×390 ve 1440×900 boyutlarında mesaj sığdı. Konsolda hata yok.

## Kaynağa göre hasar (Claude)

- [x] Oyun artık verilen hasarı kaynağına göre sayıyor. Kaynaklar:
  - Oklar (sıçrama dahil).
  - Ateş (yanma ve kor).
  - Mühür güçleri (şimşek ve zehir).
  - Hendek.
  - Strike (dokunarak vuruş).
  - Eserler (sekme ve Headsman's Axe infazı).
- [x] Yalnızca düşmandan gerçekten eksilen can sayılıyor; fazla vurulan hasar eklenmiyor.
- [x] Sonuç ve duraklama ekranının sağ paneline dokununca eserler ile "kaynağa göre hasar" görünümü arasında geçiş yapılıyor. Hasar görünümünde her kaynak için renkli bir çubuk ve yüzde var.
- [x] Panelin altında "Tap for damage by source" ipucu var. Eser listesi ipucuna yer açmak için biraz kısaltıldı.
- [x] Oyun dengesi değişmedi: hasar değerlerine dokunulmadı, sadece sayılıyor.

### Doğrulama · 14 Aralık 2026

- [x] Gerçek bir oyunda oklar ve ateş sayıldı. Diğer kaynaklar örnek değerlerle denendi; çubuklar ve yüzdeler doğru sıralandı.
- [x] İlk denemede ipucu yazısı beşinci eserin üstüne biniyordu; düzeltildi.
- [x] 568×320, 844×390 ve 1440×900 boyutlarında 1 ve 5 eserle denendi. Konsolda hata yok.

## Önizleme figürlerine dokunma (Claude)

- [x] Dalga arası şeridindeki düşman figürlerine dokununca rehber, Scouts sayfasında o düşman seçili olarak açılıyor. Böylece figürlerin isimsiz olması sorun olmaktan çıkıyor.
- [x] Aynı türün hem sıradan hem elit/kaptan sürümü varsa önce sıradan sürüm seçiliyor.
- [x] Figür alanları şeridin genel "kitap" alanından önce kaydediliyor. Figürlerin dışında kalan yere dokunmak eskisi gibi rehberi açıyor.

### Doğrulama · 14 Aralık 2026

- [x] 568×320 boyutunda gerçek tıklamayla kurt figürü "Wolf rider ×4" sayfasını açtı.
- [x] 844×390 boyutunda 7 figürün, 1440×900 boyutunda 5 figürün her birinin ortasına dokunuldu. Her biri doğru düşmanı açtı. Konsolda hata yok.

## Oyun hızı hatırlanıyor (Claude)

- [x] Seçilen oyun hızı (1×, 2× veya 3×) artık ayarlarda saklanıyor. Yeni oyunda, devam edilen oyunda ve sayfa yeniden açıldığında aynı hızla başlanıyor. Daha önce her başlangıçta 1×'e dönüyordu.
- [x] Kayıtlı değer 1, 2 veya 3 değilse 1× kullanılıyor. "Erase progress" butonu bu ayarı da diğer ayarlar gibi silmiyor.

### Doğrulama · 14 Aralık 2026

- [x] Yerel sunucuda hız 3×'e alındı, ayar kaydedildi ve sayfa yeniden yüklendi. Yeni oyun 3× başladı. Sonra hız 1×'e alındı, sonraki oyun 1× başladı.
- [x] 568×320, 844×390 ve 1440×900 boyutlarında hız butonu doğru değeri gösterdi. Konsolda hata yok.

## Kale canı azalınca uyarı (Claude)

- [x] Yapılacaklar listesi bittiği için dört yeni madde eklendi:
  - Kale canı azalınca uyarı.
  - Oyun hızının hatırlanması.
  - Dalga önizlemesindeki figürlere dokununca düşmanın rehber sayfasının açılması.
  - Sonuç ekranında hasarın kaynağa göre dağılımı.
- [x] Dalga sırasında kale canı %30'un altına düşünce can çubuğunun etrafında kırmızı, nabız gibi atan bir çerçeve görünüyor.
- [x] Her dalgada bir kez kırmızı bir uyarı mesajı çıkıyor ("The keep is failing! Rally and Frost Bell can turn the tide") ve telefon kısa bir titreşim veriyor.
- [x] Oyun dengesi değişmedi.

### Doğrulama · 14 Aralık 2026

- [x] Kale canı %20'ye indirildi. Uyarı mesajı göründü, aynı dalgada ikinci kez çıkmadı.
- [x] Kırmızı çerçevenin çizildiği ölçülerek doğrulandı. İlk denemede şeffaflığı çok düşüyordu; en düşük değeri artırıldı.
- [x] 568×320, 844×390 ve 1440×900 boyutlarında mesaj sığdı. Konsolda hata yok.

## Sıradaki dalga simgelerle (Claude)

- [x] Dalga arası şeridinin alt satırında, düz metin listesinin yerine artık sıradaki dalganın her düşman türü küçük bir figür ve sayıyla gösteriliyor (örneğin 5 milis, 4 kurt, 2 şövalye).
- [x] Yer yetmezse ya da Endless modunda o dalganın özel bir kuralı varsa eski metin listesi gösteriliyor. Kitap simgesine dokunarak ayrıntılara ulaşmak hâlâ mümkün.
- [x] "Arka planda otomatik duraklatma" maddesi zaten vardı: `background()`, `visibilitychange` ve `pagehide` olaylarında oyunu durdurup kaydediyor. Testte sekme gizlenince oyun duraklama ekranına geçti.

### Doğrulama · 13 Aralık 2026

- [x] 8. dalga (5 tür) 568×320 boyutunda, 20. dalga (7 tür, ejderha dahil) 844×390 boyutunda, 29. dalga (6 tür) 1440×900 boyutunda sığdı.
- [x] Konsolda hata yok.

## Boss tavsiyesi (Claude)

- [x] Boss gelince, giriş animasyonu bittikten sonra boss çubuğunun hemen altında yaklaşık 5 saniye boyunca tek satırlık bir tavsiye görünüyor:
  - Ogre Warlord: "Charges at half health · Frost Bell slows the charge"
  - Dragon: "Firestorm at half health · Rally to finish it fast"
  - Dark King: "Calls a royal guard at half health · save your Strike for him"
- [x] Tavsiyeler `C.phase.counsel` içinde duruyor. Oyun dengesi değişmedi.

### Doğrulama · 13 Aralık 2026

- [x] Simülasyonda Ogre 10. dalgada, Dark King 30. dalgada doğdu. İkisinde de tavsiye çubuğun altında göründü ve 6,5 saniyeden sonra kayboldu.
- [x] İlk denemede tavsiye çubuğun arkasında kalıyordu; kutu çubuğun altına taşındı.
- [x] 568×320, 844×390 ve 1440×900 boyutlarında metin sığdı. Konsolda hata yok.

## İlerlemeyi silme (Claude)

- [x] Royal court'taki Records sekmesinin sol altına "Erase progress" butonu eklendi. Ayarlar sağ sütunu zaten dolu olduğu için buton oraya konmadı. Silinen veriler de bu sayfada gösteriliyor.
- [x] Silme iki adımlı:
  - İlk dokunuşta buton "Tap again to erase" olarak değişiyor ve 4 saniye bekliyor.
  - Bu süre içinde ikinci dokunuşta silme yapılıyor ve sayfa yeniden yükleniyor.
- [x] Silinenler: kayıtlı oyun, Standard ve Veteran en iyi dalgaları, Royal court (taçlar, yetenekler, görevler, rekorlar, son oyunlar). Ses ve görünüm ayarları korunuyor.
- [x] Silmeden hemen önce kayıt yazma kapatılıyor. Böylece sayfa kapanırken yapılan otomatik kayıt, silinen verileri geri yazamıyor.

### Doğrulama · 13 Aralık 2026

- [x] Yerel sunucuda (http) 999 öldürme, 5 taç ve 12. dalga rekoru kaydedildi. İki dokunuştan sonra sayfa yeniden yüklendi ve hepsi sıfırlandı. "Larger text" ayarı korundu.
- [x] 568×320, 844×390 ve 1440×900 boyutlarında butonlar sığdı. Konsolda hata yok.

## Ana menüde günlük görevler (Claude)

- [x] Ana menünün alt satırı artık günlük görevleri de gösteriyor:
  - Rekoru olan oyuncu: "Best wave 30 ◆ Endless 36 ◆ Quests 1/3".
  - Rekoru olmayan ama görevde ilerlemesi olan oyuncu: "Quests 1/3 · Use 4 abilities 3/4". Burada sıradaki görevin adı ve ilerlemesi de yazıyor.
  - Üç görev de bittiyse: "Daily quests done ✓".
- [x] Hiç ilerlemesi olmayan yeni oyuncu eskisi gibi "Automatic fire ◆ Upgrade between and during waves" tanıtım satırını görüyor.

### Doğrulama · 13 Aralık 2026

- [x] Üç durum denendi: yeni oyuncu, görevde ilerlemesi olan oyuncu, rekoru olan oyuncu. Her biri doğru metni gösterdi.
- [x] 568×320, 844×390 ve 1440×900 boyutlarında satır sığdı. Konsolda hata yok.

## Kısayol paneli (Claude)

- [x] Klavyede ? ya da H tuşuna basınca bütün kısayolları gösteren bir panel açılıyor:
  - Q: Rally
  - E: Frost Bell
  - F: vuruş
  - T: Aim
  - Space / Esc: duraklat
  - M: ses
  - S: ağır çekim
  - ? / H: bu panel
- [x] Panel oyun sırasında açılırsa oyun duraklıyor. Herhangi bir tuşa ya da ekrana basınca panel kapanıyor. Kapatmak için basılan tuş başka bir işe yaramıyor; örneğin Q basıldığında Rally kullanılmıyor.
- [x] Panel açıkken arkadaki butonlara tıklanamıyor.

### Doğrulama · 13 Aralık 2026

- [x] ? tuşuyla panel açıldı ve oyun duraklatıldı. Ekranın altına yapılan tıklama yalnızca paneli kapatma alanına gitti. Q panelin kapanmasını sağladı ama Rally kullanılmadı. H paneli yeniden açtı.
- [x] 568×320, 844×390 ve 1440×900 boyutlarında panel sığdı. Konsolda hata yok.

## İnternetsiz oynama ve ana ekrana ekleme (Claude)

- [x] Projeye yeni dosyalar eklendi:
  - `manifest.webmanifest`: Uygulamanın adı, tam ekran ve yatay açılması, renkler ve simgeler.
  - `icon-192.png` ve `icon-512.png`: Kalkan içinde taç. Oyunun iPhone simgesiyle aynı çizim.
  - `sw.js`: Service worker.
- [x] Service worker önce ağdan almaya çalışıyor. Böylece internet varken her zaman en yeni sürüm geliyor. İnternet yoksa önbellekteki kopyayı açıyor.
- [x] Service worker yalnızca http ya da https adresinde kaydediliyor. Bilgisayardan dosya olarak (`file://`) açınca hiçbir şey değişmiyor.
- [x] Android Chrome'da "Ana ekrana ekle" ile oyun ayrı bir uygulama gibi kurulabilir. iPhone'da Safari'nin Paylaş menüsünden ana ekrana eklenebilir.

### Doğrulama · 13 Aralık 2026

- [x] Yerel sunucuda (127.0.0.1:8799) service worker etkinleşti. `crownwatch-v1` önbelleğine 5 dosya yazıldı ve manifest iki simgeyle okundu.
- [x] `file://` sayfası hatasız açıldı ve oyun başladı. Konsolda hata yok.
- [ ] Sunucu kapalıyken açılış bu tarayıcı panelinde denenemedi: 8799'daki sunucu daha önceden açıktı ve ona dokunulmadı, 8798'de ise service worker kaydolmadı. Telefonda denenmeli: oyunu bir kez aç, uçak moduna geç, oyunu yeniden aç.

## Son oyunlar listesi (Claude)

- [x] Records sekmesine "Recent runs" butonu eklendi. Bu buton biten son 5 oyunu en yeniden eskiye doğru listeliyor. Her satırda şunlar var:
  - Mühür ikonu
  - Oyun modu ve mühür adı
  - Sonuç: zafer, sonsuz modda ulaşılan dalga ya da düşülen dalga
  - Kalıntı sayısı
- [x] Liste, kayıt dosyasında (court) yeni bir `runs` alanında tutuluyor. Yüklenirken her kayıt kontrol ediliyor ve en fazla 5 kayıt kalıyor.
- [x] Her oyunun kendi kimliği var. Zaferden sonra sonsuz modda kaybedilen bir oyun yeni bir satır açmıyor, aynı satırı güncelliyor.

### Doğrulama · 13 Aralık 2026

- [x] 6 oyun bitirildi ve listede son 5'i kaldı. Zafer sonrası 37. dalgada kaybedilen oyun tek satır olarak "Won · Endless 37" şeklinde göründü.
- [x] Test sırasında bir hata bulundu ve düzeltildi: aynı milisaniyede biten oyunlar aynı kimliği alıp tek satırda birleşiyordu. Artık her yeni kimlik öncekilerin hepsinden büyük.
- [x] 568×320, 844×390 ve 1440×900 boyutlarında liste ve rekorlar sayfası sığdı. Konsolda hata yok.

## Yükseltmeyi geri alma (Claude)

- [x] Bir yükseltme satın alınınca o kartın fiyat çubuğu 3 saniyeliğine "Undo +Ng" olarak değişiyor. Altında süreyi gösteren ince bir çubuk azalıyor.
- [x] Undo'ya dokunulursa yükseltme seviyesi bir düşüyor ve ödenen altının tamamı geri veriliyor. Kale canı yükseltmesi geri alınırsa eklenen can da geri alınıyor; can en az 1 kalıyor.
- [x] Silah seviyesi atlama (tier) geri alınamıyor.
- [x] Geri alma, günlük "buy" görevindeki ilerlemeyi de geri alıyor. Böylece al-geri al yaparak görev kasılamıyor. O 3 saniye içinde taç kazanıldıysa geri alma reddediliyor ve yükseltme kalıyor.

### Doğrulama · 13 Aralık 2026

- [x] Fire rate alınıp geri alındı: altın 475'ten 500'e döndü, seviye 1'den 0'a indi. Kale canı yükseltmesinde can 610'dan 500'e döndü.
- [x] Süre dolduktan sonra ve taç kazanıldıktan sonra yapılan geri alma istekleri reddedildi.
- [x] Görev testinde bir hata bulundu ve düzeltildi: görev ilerlemesinin kopyası alımdan sonra alındığı için geri alma ilerlemeyi geri getirmiyordu. Düzeltmeden sonra ilerleme 1'den 0'a döndü. Görevi tamamlayan alımda geri alma reddedildi.
- [x] 568×320, 844×390 ve 1440×900 boyutlarında Undo çubuğu karta sığdı. Telefonda dokunma satın almaya değil "undo-rate" alanına gitti. Konsolda hata yok.

## Zaferler ve oynama süresi (Claude)

- [x] Records sekmesine iki satır eklendi:
  - Zaferler: Standard ve Veteran modu için ayrı ayrı, "1 / 0" biçiminde.
  - Toplam oynama süresi: dakika olarak ya da "1 h 3 min" biçiminde.
- [x] Süre, oyunun sabit adımlı oyun zamanından hesaplanıyor. Duraklatma, menüler ve arka planda bekleyen sekme süreye eklenmiyor.
- [x] Her oyun, zaferin sayılıp sayılmadığını (`winCounted`) ve sürenin ne kadarının eklendiğini (`timed`) kendi kaydında tutuyor. Bu sayede devam eden bir oyun yüklenince hiçbir şey iki kez sayılmıyor.
- [x] Records sayfası artık telefonda da iki sütun gösteriyor. Sekiz satır tek sütuna sığmıyordu.

### Doğrulama · 13 Aralık 2026

- [x] 125,7 saniyelik oyunda süreye 125 saniye eklendi. Zaferli oyun dört kez kaydedildi ama zafer bir kez sayıldı.
- [x] Oyun yeniden yüklenip 3700 saniye daha oynanınca toplam süre 3825 saniye oldu.
- [x] Records sayfası 568×320, 844×390 ve 1440×900 boyutlarında sığdı. Konsolda hata yok.

## Klavyeyle vuruş (Claude)

- [x] Masaüstünde F tuşuna basınca, kapıya en yakın düşmana güçlendirilmiş vuruş yapılıyor. Dokunarak vuruşla aynı kurallar geçerli: 12 saniye bekleme süresi ve aynı uyarı mesajları.
- [x] Sahada düşman yoksa "No foe in sight" yazıyor. Dalga arasında basılırsa "Strike waits for the next wave" yazıyor.
- [x] S tuşu zaten oyunu yavaşlatmak için kullanıldığından vuruş F tuşuna verildi ("fire").
- [x] Rehber kitabın Relics sayfasındaki vuruş satırı kısaltıldı ve "Press F on a keyboard" eklendi. İlk uzun hali telefonda okunmayacak kadar küçülüyordu.

### Doğrulama · 13 Aralık 2026

- [x] Biri 600, biri 900 konumunda iki düşmanla denendi. Vuruş 600'deki düşmana gitti (kimlik 8). Bekleme süresi 12 saniye oldu ve ikinci basışta "Strike ready in 12s" mesajı çıktı.
- [x] Rehber sayfası 568×320, 844×390 ve 1440×900 boyutlarında sığdı. Konsolda hata yok.

## Yeni rekor etiketi (Claude)

- [x] Oyun sonu ekranında "Highest hit" ya da "Best wave" önceki rekoru geçtiyse, o satırda altın renkli "★ New record" etiketi çıkıyor.
- [x] Karşılaştırma için kullanılan rekorlar, oyun başlarken `game.recBase` alanına kaydediliyor. Devam eden bir oyun yüklenince bu değerler de birlikte geliyor. Eski kayıtlarda bu alan yok; onlarda etiket hiç çıkmıyor.
- [x] İlk oyunda karşılaştırılacak önceki rekor olmadığı için etiket çıkmıyor.

### Doğrulama · 13 Aralık 2026

- [x] Önceki rekorlar vuruş 300 ve dalga 10 iken, 412 vuruş ve 14. dalga ile iki satırda da etiket çıktı.
- [x] Önceki rekorlar 500 ve 20 iken etiket çıkmadı.
- [x] 568×320, 844×390 ve 1440×900 boyutlarında görünüm sığdı. Konsolda hata yok.

## Kişisel rekorlar (Claude)

- [x] Royal court'a beşinci sekme olarak "Records" eklendi. Bu sekmede şunlar görünüyor:
  - Standard ve Veteran modlarında ulaşılan en iyi dalga
  - Sonsuz modda ulaşılan en iyi dalga
  - En yüksek vuruş
  - Tek oyunda toplanan en çok kalıntı
  - Tüm oyunlarda yenilen toplam düşman sayısı
- [x] Rekorlar mevcut kayıt dosyasında (court) yeni bir `rec` alanında tutuluyor. Yüklenirken her değerin sıfır ya da pozitif bir tam sayı olduğu kontrol ediliyor.
- [x] Oyun her kaydedildiğinde rekorlar güncelleniyor. Düşman sayısında yalnızca henüz sayılmamış olanlar ekleniyor. Böylece aynı oyun birden çok kez kaydedilse ya da yeniden yüklense de iki kez sayılmıyor.
- [x] Telefonda rekorlar tek sütunda, geniş ekranda iki sütunda gösteriliyor.

### Doğrulama · 13 Aralık 2026

- [x] Arka arkaya iki kayıtta değerler değişmedi. Kaydedilen oyun yeniden yüklendiğinde öldürme sayısı doğru arttı (40 + 5 = 45). 36. dalga, sonsuz mod rekoru olarak yazıldı.
- [x] Test sırasında bir hata bulundu ve düzeltildi: Veteran oyunu Standard rekorunu da değiştiriyordu.
- [x] 568×320, 844×390 ve 1440×900 boyutlarında görünüm sığdı. Konsolda hata yok.

## Küçük telefonda ayar butonları (Claude)

- [x] Ayarlardaki sağ sütunda altı buton tek sütuna 44 pikselden kısa sığıyorsa, butonlar iki sütun ve üç satıra diziliyor. Telefonda her buton yaklaşık 48 piksel yüksekliğinde. Bu, dokunma için önerilen 44 pikselin üstünde.
- [x] İki sütunlu düzende etiketler kısalıyor: Shake, Less motion, Reset tips, Big text, Colour-safe, Vibrate.
- [x] Masaüstünde tek sütun ve tam etiketler aynen kaldı.

### Doğrulama · 13 Aralık 2026

- [x] 568×320 ve 844×390 boyutlarında iki sütun, 1440×900 boyutunda tek sütun görüldü. Konsolda hata yok.

## Dokunarak vuruşu gösterme (Claude)

- [x] 2. dalgadan itibaren, dokunarak vuruş ilk kez hazırken sahada bir düşman varsa, kapıya en yakın düşmanın üstünde yaklaşık 2 saniye nabız gibi atan turuncu bir nişangâh çıkıyor. Üstünde "Tap!" yazıyor.
- [x] Bu gösterim yalnızca bir kez çıkıyor. Bilgi tercihlerde saklanıyor (`prefs.tips` 24. bit). Oyuncu kendi başına vuruş yaparsa gösterim hiç çıkmıyor.
- [x] Hareketi azaltma seçeneği açıksa nişangâh nabız atmadan sabit duruyor. 7. dalgadaki yazılı ipucu da yerinde kaldı.

### Doğrulama · 13 Aralık 2026

- [x] Nişangâh 568×320, 844×390 ve 1440×900 boyutlarında şövalyenin üstünde doğru konumda göründü.
- [x] 2,2 saniye sonra ve oyuncu vuruş yapınca bit kaydedildi. Konsolda hata yok.

## Sonucu paylaşma (Claude)

- [x] Zafer ve yenilgi ekranlarına "Main menu" butonunun yanına "Copy result" butonu eklendi. Duraklatma ekranında bu buton görünmüyor.
- [x] Butona basınca şöyle bir metin panoya kopyalanıyor ve buton kısa süre "Copied ✓" yazıyor:
  - Oyun modu ve sonuç (zafer, sonsuz modda ulaşılan dalga ya da düşülen dalga)
  - Mühür ve kalıntılar
  - En yüksek vuruş, öldürülen düşman sayısı ve kazanılan altın
  - Oyunun bağlantısı
- [x] Pano API'si yoksa (eski tarayıcı veya güvenli olmayan sayfa) gizli bir metin alanıyla kopyalama deneniyor. O da başarısız olursa bir uyarı gösteriliyor.

### Doğrulama · 13 Aralık 2026

- [x] Sahte bir pano ile test edildi. Kopyalanan metin şuydu: "Crownwatch · Veteran · Fell at wave 17 / Seal: Storm / Relics: Headsman's Axe, Midas Coin / Best hit 412 · 230 foes · 3100g / bağlantı".
- [x] 568×320, 844×390 ve 1440×900 boyutlarında üç buton sığdı. Konsolda hata yok.

## Titreşim (Claude)

- [x] Tarayıcı destekliyorsa (Android Chrome) oyun kısa titreşimler veriyor:
  - Kale darbe alınca 18 ms.
  - Boss gelince üç parçalı bir titreşim.
  - Headsman's Axe infazında 12 ms.
- [x] Art arda iki titreşim arasında en az 120 ms bekleniyor; çok sık titreşim olmuyor.
- [x] Ayarlara "Vibration" seçeneği eklendi. Bu satır yalnızca titreşimi destekleyen tarayıcılarda görünüyor; iPhone Safari'de görünmüyor ve orada hiçbir şey olmuyor.
- [x] Sağdaki ayar butonları altı satıra sığacak şekilde satır yüksekliğine göre küçülüyor.

### Doğrulama · 13 Aralık 2026

- [x] `navigator.vibrate` sahte bir fonksiyonla izlendi. Kale darbesinde 18, infazda 12 çağrısı görüldü.
- [x] Ayarlar ekranı altı satırla 568×320, 844×390 ve 1440×900 boyutlarında sığdı. Konsolda hata yok.
- [ ] Gerçek bir Android telefonda henüz denenmedi.

## Rehber kitapta Relics sayfası (Claude)

- [x] Rehber kitaba dördüncü bir sekme eklendi: "Relics".
- [x] Sayfanın üstünde dört satır var: Aim, dokunarak vuruş, kalıntı seçimlerinin yapıldığı dalgalar ve sonsuz mod değiştiricileri.
- [x] Altında, oyuncunun elindeki her kalıntı simgesi, adı ve etkisiyle birlikte listeleniyor.
- [x] Sayılar doğrudan oyun ayarlarından okunuyor (`C.strike`, `C.milestones`, `endlessMods`). Ayarlar değişirse kitap da kendiliğinden güncellenecek.

### Doğrulama · 13 Aralık 2026

- [x] Altı kalıntıyla on satır, 568×320, 844×390 ve 1440×900 boyutlarında sığdı.
- [x] Dört sekme olunca Scouts sayfasındaki dalga seçici de sığmaya devam ediyor. Konsolda hata yok.

## Akıllı test botu ve Veteran 10. dalga (Claude)

- [x] Daha akıllı bir test botu yazıldı. Bot:
  - Kademe parasını biriktiriyor.
  - Boss dalgalarından önce zırh, can ve onarım alıyor.
  - Kalkanlı düşman görünce delici ok tercih ediyor.
  - Hazır olduğu her an dokunarak vuruşu en güçlü düşmana kullanıyor.
- [x] Sonuçlar (10 tohum, Veteran):

  | Bot | Kazanılan | 10. dalgada ölen |
  |---|---|---|
  | Eski bot | 1 | 8 |
  | Akıllı bot | 9 | 0 |
  | Akıllı alışveriş, vuruş yok | 4 | 4 |
  | Eski alışveriş, vuruş var | 2 | 2 |

  Akıllı bot Standart modda 10 oyunun 10'unu kazandı.
- [x] Sonuç: 10. dalga duvarı bir denge hatası değil, bir strateji sınavı. Dengeye dokunulmadı.
- [ ] Takip edilecek: dokunarak vuruş, kusursuz kullanıldığında oldukça güçlü. Gerçek oyuncular Veteran'ı kolay bulursa ilk adım `C.strike.power` değerini 3'ten 2,5'e indirmek.

## Kalıntı hatırlatıcısı (Claude)

- [x] Oyuncunun elindeki kalıntılar artık savaş alanının sağ alt köşesinde, koyu bir şerit üzerinde küçük simgeler olarak görünüyor.
- [x] Bir simgeye dokununca kısa bir mesajla kalıntının adı ve etkisi çıkıyor, örneğin "Midas Coin ◆ 1 in 10 kills drops 5× gold".
- [x] Simgelerin dokunma alanları, dokunarak vuruş alanından önce kaydediliyor. Böylece simgeye dokunmak yanlışlıkla atış yapmıyor.
- [x] Duraklatma ekranındaki tam liste olduğu gibi kaldı.

### Doğrulama · 13 Aralık 2026

- [x] Altı kalıntıyla denendi. Midas simgesinin merkezindeki ilk dokunma alanı `relic-midas` çıktı ve doğru mesaj göründü.
- [x] 568×320, 844×390 ve 1440×900 boyutlarında kontrol edildi. Konsolda hata yok.

## Mobil performans (Claude)

- [x] Ölçüm: masaüstünde 89 düşman ve 3× hızla bir kare yaklaşık 10 ms'de çiziliyor. Telefon işlemcisi 3–4 kat yavaş olduğu için orada 30 ms'yi aşabilir. Parçacık ve iz için sabit üst sınırlar zaten vardı.
- [x] Uyarlanabilir hafif mod eklendi:
  - Her karenin çizim süresi yumuşatılarak izleniyor.
  - Ortalama 16 ms'yi geçince "lean" moda geçiliyor. Bu modda kıvılcım ve dumanların yarısı çizilmiyor. Hasar ve altın yazıları her zaman çiziliyor.
  - Ortalama 9 ms'nin altına inince tam moda dönülüyor. Aradaki boşluk, modun sürekli gidip gelmesini önlüyor.
- [x] Simülasyon ve rastgele sayı sırası değişmedi; yalnızca çizim etkileniyor. Bu yüzden oyun dengesi aynı kaldı.

### Doğrulama · 13 Aralık 2026

- [x] `notePerf` yapay değerlerle test edildi. Kare başına 30 ms ile 15 karede hafif moda geçti. 6/20 ms karışık yükte hiç gidip gelmedi. 4 ms ile 12 karede tam moda döndü.
- [x] Hafif modda ve normal modda yapılan çizimlerde konsolda hata yok.
- [ ] Gerçek bir telefonda henüz denenmedi.

## Erişilebilirlik (Claude)

- [x] Ayarlar ekranına iki yeni seçenek eklendi: "Larger text" ve "Colour-safe". İkisi de tercihlerde saklanıyor.
- [x] Larger text:
  - 22 pikselden küçük gövde yazıları yaklaşık %20 büyüyor. Başlıklar değişmiyor.
  - Hasar sayıları da %20 büyüyor.
  - Metinler kutularının genişlik sınırını aşmıyor.
- [x] Colour-safe, kırmızı-yeşil renk körlüğünde ayırt edilebilen Okabe–Ito paletini kullanıyor:
  - Normal hasar beyaz, kritik vuruş mavi, kalenin aldığı hasar turuncu.
  - Dört mühür okulu: Ember turuncu, Frost mavi, Storm pembe, Venom sarı. Eskiden turuncu ve açık yeşil olan Ember ile Venom birbirine karışıyordu.

### Doğrulama · 13 Aralık 2026

- [x] Ayarlar ekranı 568×320 ve 1440×900 boyutlarında beş satırla sığdı. Savaş ekranı 844×390 boyutunda büyük yazıyla kontrol edildi.
- [x] Hasar sayılarının rengi ve boyutu doğru çıktı: normal #ffffff/24, kritik #56b4e9/32, kale #e69f00. Seçenek kapatılınca orijinal renkler geri geldi. Konsolda hata yok.

## Sonsuz mod hedefleri (Claude)

- [x] Sonsuz modda her 5. dalgaya (35, 40, 45...) isimli bir değiştirici geliyor. Dört değiştirici sırayla dönüyor:
  - Iron Tide: düşmanların canı %50 daha fazla.
  - Wolf Moon: kurtlu süvari sayısı iki katına çıkıyor.
  - Quickstep: düşmanlar %30 daha hızlı yürüyor.
  - Gilded Host: düşmanlar iki kat altın düşürüyor.
- [x] Değiştiricinin adı dalga başlığında görünüyor. Mola panelinde, sıradaki dalganın satırında değiştiricinin adı ve açıklaması yazıyor.
- [x] Wolf Moon, `unitAt` üzerinden çalıştığı için keşif listesine de yansıyor. Boss dalgalarında boss yerinde kalıyor.
- [x] Ana menüde en iyi dalga 30'u geçtiyse satır "Best wave 30 ◆ Endless 42" şeklinde görünüyor. Kayıt yapısı değişmedi; mevcut en iyi dalga değeri kullanılıyor.
- [x] Kampanyanın 1–30. dalgalarına dokunulmadı. Değiştiriciler yalnızca 30. dalgadan sonra etkili.

### Doğrulama · 13 Aralık 2026

- [x] 35. dalgada can ×1,5, 45. dalgada hız ×1,3 çıktı. 40. dalgada kurt sayısı 9'dan 25'e çıktı ve Ogre yerinde kaldı. 55. dalgada döngü yeniden Iron Tide'dan başladı.
- [x] Mola paneli 844×390'da, menü satırı 568×320, 844×390 ve 1440×900'de kontrol edildi. Konsolda hata yok.

## Yeni sesler (Claude)

- [x] Tüm yeni sesler mevcut `compose()` sentezleyicisiyle üretildi, dosya indirilmedi.
- [x] Kalıntı seçimi: mühür kalıntılarının her okulu kendi perdesinde çalıyor (Fire, Frost, Storm ve Venom için ayrı ton). Genel kalıntılar eski sesi koruyor.
- [x] Aim: butona basınca ya da T tuşuna basınca genel tıklama yerine kendine özgü kısa, metalik bir tık çalıyor.
- [x] Midas Coin: 5 kat altın düşünce yükselen dört notalık bir çan sesi çalıyor.
- [x] Headsman's Axe: düşmanı bitirince tok bir balta sesi çalıyor.

### Doğrulama · 13 Aralık 2026

- [x] Dokuz ses varyantı da hatasız oluştu. Tepe seviyeleri mevcut seslerle uyumlu: infaz 0,36, kale darbesi 0,42, vuruş 0,14. Infaz ve Midas kodu konsolda hata vermeden çalıştı.
- [x] Arayüzde değişiklik olmadığı için ekran boyutu kontrolüne gerek görülmedi.

## Dalga arası özet (Claude)

- [x] Bir dalga bitince mola panelinin alt satırında yaklaşık 4,6 saniye boyunca dalganın özeti görünüyor: kaç düşman öldürüldüğü, ne kadar altın kazanıldığı ve kalenin ne kadar hasar aldığı.
- [x] Kale hiç hasar almadıysa satırda yeşil renkle "No damage taken" yazıyor. Süre dolunca satır, sıradaki dalganın düşman listesine geri dönüyor.
- [x] Sıradaki tehdit bilgisi zaten panelin ikinci satırında vardı.
- [x] Değerler dalga başında alınan bir anlık kayıttan hesaplanıyor. Alınan hasar `Tower.hurt` içinde sayılıyor ve kayda yazılmıyor. Molanın ortasında yüklenen bir kayıtta özet gösterilmiyor.

### Doğrulama · 13 Aralık 2026

- [x] 1. dalga özeti doğru çıktı: 6 düşman, +88 altın. Test için 30 hasar verildi, satırda −30 HP göründü. Süre dolunca satır "7 militia" listesine döndü.
- [x] 568×320, 844×390 ve 1440×900 boyutlarında kontrol edildi. Konsolda hata yok.

## Dokunarak vuruş (Claude)

- [x] Savaş alanında kalenin sağında bir yere dokununca, dokunulan noktaya en yakın düşmana 3 kat hasarlı tek bir ok atılıyor. Bekleme süresi oyun zamanıyla 12 saniye.
- [x] Hedefte daralan turuncu bir nişangâh halkası görünüyor. Kalenin yanındaki gösterge bekleme süresince dolar, hazır olunca turuncu yanar.
- [x] Bekleme sürerken dokunulursa "Strike ready in Ns", dalga arasında dokunulursa "Strike waits for the next wave" mesajı çıkıyor.
- [x] 7. dalgada tek seferlik bir ipucu var. Ayarlar `C.strike` içinde: bekleme süresi, güç ve dokunma yarıçapı.
- [x] Butonlar önce kaydedildiği için dokunmalarda her zaman önceliği butonlar alıyor. Kayıtlı oyundaki bekleme değeri `start()` içinde doğrulanıyor.

### Doğrulama · 13 Aralık 2026

- [x] Şövalyeye dokununca güçlendirilmiş atış çıktı. Bekleme süresi 12 saniyeden geri saydı. Bekleme sürerken yapılan ikinci dokunuş mesaj verdi.
- [x] Gösterge ilk denemede dalga başlığıyla çakıştı. Alt köşeye taşındı. 568×320, 844×390 ve 1440×900 boyutlarında kontrol edildi, konsolda hata yok.

## İlk oyun ipuçları (Claude)

- [x] Oyuncu geliştirme panelini hiç açmadıysa ve bir geliştirmeye parası yetiyorsa, Upgrades butonunun çevresinde altın bir nabız atıyor. Panel bir kez açılınca nabız bir daha görünmüyor. Bu bilgi ayarlarda saklanıyor.
- [x] Var olan tek seferlik ipucu sistemine 6. dalga için yeni bir satır eklendi: "Use Aim to fire at the strongest or the fastest foes first." Aim butonu yeni olduğu için daha önce oynamış oyuncular da bu ipucunu bir kez görecek.
- [x] Rally (2. dalga), Frost Bell (3. dalga), keşif (4. dalga) ve kademe karşılaştırması (5. dalga) ipuçları zaten vardı, onlara dokunulmadı.

### Doğrulama · 13 Aralık 2026

- [x] Nabız göründü. Panel açılınca ayar biti işaretlendi ve nabız kayboldu. 6. dalgada Aim ipucu çıktı.
- [x] 568×320, 844×390 ve 1440×900 boyutlarında kontrol edildi. Konsolda hata yok.

## Kalıntı geri bildirimi (Claude)

- [x] Headsman's Axe bir düşmanı bitirdiğinde ekranda beyaz-kırmızı bir kılıç izi beliriyor.
- [x] Midas Coin 5 kat altın düşürdüğünde genişleyen altın bir halka ve parıltı çıkıyor.
- [x] Split Fletching sektiğinde iki düşman arasında parlak bir çizgi beliriyor ve sekmenin vurduğu noktada kısa bir parıltı oluyor.
- [x] Last Stand devredeyken kalenin çevresinde kırmızı bir nabız atıyor ve can barında "Last Stand" yazıyor. Etki ilk başladığında tek seferlik bir uyarı çıkıyor.
- [x] Yeni efektler görsel rastgele sayı kullanmıyor; oyunun rastgele sayı dizisine dokunmuyor. Azaltılmış hareket açıkken vuruş efektleri gösterilmiyor; kale nabzı ise sabit bir parıltıya dönüşüyor.

### Doğrulama · 13 Aralık 2026

- [x] Dört efekt tarayıcıda zaman dondurularak tek tek görüldü. Konsolda hata yok.
- [x] Üst çubuk "150 / 500 · Last Stand" yazısıyla 568×320, 844×390 ve 1440×900 boyutlarında sığıyor. Fiziksel iPhone testi yapılmadı.

## Hedef seçimi ve ilk sefer (Claude)

- [x] Üst çubuktaki "Aim" butonu kulenin hedefini değiştiriyor. Masaüstünde T tuşu da aynı işi yapıyor. Seçim kayıtta saklanıyor.
  - First (varsayılan): kapıya en yakın düşman. Eskisiyle aynı kural, bu yüzden denge değişmedi.
  - Strong: canı en yüksek düşman (koçbaşı, yüzbaşı, boss).
  - Fast: en hızlı düşman (kurt binicileri, hızlı elitler).
- [x] İlk seferde komutan ve mühür ekranları atlanıyor. Oyun King Aldric ve Ember ile hemen başlıyor, ekranda "Commanders and seals unlock after this campaign" yazıyor. İkinci seferden itibaren seçim ekranları açılıyor. Daha önce oynamış oyuncular için bir şey değişmedi.

### Doğrulama · 13 Aralık 2026

- [x] Hedef seçimi militia (yakın), şövalye (güçlü) ve kurt (hızlı) ile test edildi. First militia'yı, Strong şövalyeyi, Fast kurdu seçti. Buton 0→1→2→0 sırasıyla dönüyor.
- [x] Kayıt yüklenince hedef modu korunuyor. Geçersiz bir değer First'e dönüyor.
- [x] Kaydı olmayan yeni oyuncuda "Start Campaign" doğrudan savaşı başlatıyor. Sonraki seferde seçim ekranları geliyor.
- [x] 568×320, 844×390 ve 1440×900 boyutlarında üst çubuk sığıyor. Konsolda hata yok. Fiziksel iPhone testi yapılmadı.

## Arayüz düzeni (Claude)

- [x] Telefonda kartın altındaki fiyat çubuğuna dokununca geliştirme anında satın alınıyor. Kartın kendisine dokunmak eskisi gibi ayrıntıyı gösteriyor.
- [x] Fiyat çubukları durumu söylüyor:
  - alınabiliyorsa "Buy 25g"
  - para yetmiyorsa "150g · need 60"
  - kademe gerekiyorsa kilit ikonuyla "Locked · Tier III"
- [x] Üst çubuktaki üç hız butonu tek butona indi; her dokunuş 1× → 2× → 3× arasında döner. Ses butonu duraklatma menüsüne taşındı.
- [x] Altın göstergesi büyüdü ve kendi kutusuna alındı. Alınabilir bir geliştirme varsa Upgrades butonunda altın bir nokta yanıyor.
- [x] Alt şeritteki rehber butonu kaldırıldı; kalan üç buton genişledi. Rehber artık dalga etiketinden ve duraklatma menüsündeki kitap butonundan açılıyor. Duraklatma menüsünden açılınca kapatıldığında menüye dönülüyor.
- [x] Geliştirme panelindeki "Tier 2 0/6" sekmesi "Next: Crossbow" oldu ve altına ilerleme çubuğu eklendi.

### Doğrulama · 13 Aralık 2026

- [x] Edge'de 568×320, 844×390 ve 1440×900 boyutlarında savaş, geliştirme ve duraklatma ekranları kontrol edildi.
- [x] Dokunma testleri:
  - Fiyat çubuğu ilk sırada yakalanıyor ve satın alıyor (130→105 altın, Damage Lv 1).
  - Kart gövdesi satın almadan seçiyor.
  - Parası yetmeyen fiyat uyarı veriyor.
  - Hız butonu 1→2→3→1 dönüyor.
- [x] Konsolda hata yok. Fiziksel iPhone testi yapılmadı.

## Dalga arası seçimler (Claude)

- [x] Kalıntı seçimi artık 5, 10, 15, 20 ve 25. dalgalardan sonra geliyor. Böylece seçim sayısı 4'ten 5'e çıktı ve boss zaferleri de bir seçimle ödüllendiriliyor.
- [x] Oynanışı değiştiren dört yeni kalıntı:
  - Split Fletching: vuruş ikinci bir düşmana %40 hasarla seker.
  - Last Stand: can %35'in altına inince atışlar %60 hızlanır.
  - Headsman's Axe: canı %15'in altına düşen, boss olmayan düşmanı anında bitirir.
  - Midas Coin: 10 ölümden 1'i 5 kat altın bırakır.
- [x] Mühre özel dört kalıntı; yalnızca o mührü seçen oyuncuya çıkar:
  - Wildfire (Ember): yanan düşman ölünce ateşi yakındakine geçer.
  - Shatter (Frost): yavaşlamış düşman %30 fazla hasar alır.
  - Tempest (Storm): yıldırım ikinci bir düşmana daha atlar.
  - Plague (Venom): zehirli düşman ölünce zehir çevreye yayılır.
- [x] Mola ve sonuç ekranı 5 kalıntıyı da gösteriyor. Ekran darsa yalnızca kalıntı adları yazılıyor.
- [x] Yeni ayarlar `CONFIG.relics` ve `CONFIG.relicRules` içinde.

### Doğrulama · 13 Aralık 2026

- [x] Yeni kalıntıların sekizi de tarayıcıda tek tek test edildi; her biri beklenen sayıyı verdi. Örnekler: Shatter 41→53,3 hasar, Last Stand 0,781→0,488 sn atış aralığı, Midas 10→50 altın.
- [x] Mühür filtresi 4 mühürde 300'er seçimle kontrol edildi; her mühür yalnızca kendi kalıntısını gördü.
- [x] Kayıt kontrolü 5 kalıntıyı kabul ediyor, fazlasını ve bilinmeyen anahtarları reddediyor. Eski kayıtlar geçerli kalıyor.
- [x] Denge için aynı tohumlarla 10'ar otomatik Standart sefer koşuldu. Eski takvimde ortalama 13,9. dalga, yeni takvimde 13,8. dalgaya ulaşıldı, yani güç eğrisi korundu. Daha sık seçim (3, 7, 12…) oyunu belirgin biçimde kolaylaştırdığı için kullanılmadı.
- [x] Masaüstünde ve 844×390 telefon görünümünde seçim kartları ile mola ekranı kontrol edildi. Fiziksel iPhone testi yapılmadı.

## What's new · Çatışma ve müzik

- [x] Mancınık ve büyülü top isabetlerinin halkaları küçüldü. Parlama ve kıvılcımlar hafifledi, aynı noktadaki patlamalar daha sık birleşiyor.
- [x] Hedef ölünce silah akıcı şekilde sıradaki düşmana dönüyor. Menzil boşken menzile ilk girecek düşmanı takip ediyor. Son düşman da öldüğünde yavaşça bekleme konumuna dönüyor.
- [x] Gündüz lavta ve flüt, gece arp ve yaylılar, bölüm sonu savaşlarında korno ve davullar duyuluyor. Üç temanın her biri 16 ölçü. Temalar arasında yumuşak geçişler var. Müziği tarayıcı içinde Web Audio üretiyor.

### Doğrulama · 13 Aralık 2026

- [x] Beş kademede 20 hedef değişimi ve boş menzil senaryosu, 816 atış hizası ölçümü ve 400 havadaki atışın kayıt yükleme kontrolü geçti. 4. ve 5. kademe isabetlerini tekli ve çoklu atışlarda karşılaştırdım.
- [x] Gündüz, gece ve bölüm sonu geçişlerini tarayıcıda kontrol ettim. 103 saniyelik stereo kayıtta üç tema da çaldı. Zamanlayıcı vuruş atlamadı ve kayıt sonunda etkin ses kalmadı. Ses kısma, sessize alma ve sekme gizlendiğinde duraklatma çalışıyor.
- [x] Normal ve Veteran seferlerinde önceki sürümle 32'şer kontrol noktası eşleşti. 15. dalgada eski kayıt, 30. dalgada zafer, 31. dalgada sonsuz mod ve yenilgi testleri geçti. Edge'de masaüstü ve 844×390 telefon görünümü kontrol edildi. Fiziksel iPhone testi yapılmadı.

## Kule ve atış hizası

- [x] Silah hedefi takip ediyor. Ok, kirişle birlikte ileri gidiyor. Her kademede atışın ilk noktası ve yönü silahın çiziminden geliyor. Çoklu atışlar aynı çizgide başlıyor.
- [x] Üst platformu, kemerli kaideyi ve döner bağlantıyı birlikte tasarladım. Kademeye göre renk değiştiren taşlar, kapı kemeri ve ilerleme göstergesiyle aynı malzeme ve renkleri kullanıyor. Sağ kenarı alçalttım, böylece aşağı dönen silahın ucu da açıkta kalıyor.
- [x] İlk ok kirişten ayrılana kadar ikinci ok görünmüyor. Oyun bir atış sırasında kaydedilirse atışın izini mevcut kayıt verilerinden yeniden çiziyorum.

### Doğrulama · 13 Aralık 2026

- [x] Beş kademede, normal ve yüksek atış hızlarında, hareket azaltma açık ve kapalıyken kurt binicisi, şövalye, okçu ve ejderha üzerinde 80 çoklu atışı sınadım. Başlangıç noktası, yön ve kiriş hizası için 816 ölçümde en büyük konum farkı 0,001 pikselden azdı. 400 atışı kayıt yükledikten sonra yeniden çizdim.
- [x] Önceki sürüme göre Normal ve Veteran seferlerinin 32'şer kontrol noktası eşleşti. CONFIG ve kayıt biçimi aynı kaldı. Eski kayıtta 15. dalgadan devam etmeyi, zaferi, 31. dalgayı ve yenilgiyi kontrol ettim.
- [x] Edge'de masaüstünde, 844×390 telefon görünümünde ve 568×240 küçük ekranda tasarımı kontrol ettim. Dört oyun hızında dokuz farklı düşmanla yapılan çizim testi geçti. Fiziksel iPhone testi yapılmadı.

## Atışlar

- [x] Yay, arbalet ve balista oklarını renkleri ve siluetleriyle ayırdım. Mancınık alev izli bir kor, büyülü top turkuaz bir kristal fırlatıyor. Oklar ekrandaki kavise göre yön değiştiriyor.
- [x] Atış izleri silahın ucundan itibaren uzuyor. Çoklu atışlar havada açılıyor. Aynı yere ulaşan atışlar tek bir efektle gösteriliyor, her atışın hasarı ayrı hesaplanıyor.
- [x] İsabetlerde oklar kıvılcım, mancınık ateş halkası, büyülü top kristalli bir halka oluşturuyor. Kritik vuruşlarda parlama daha büyük. Hareket azaltma açıkken izler ve isabet parlamaları kapanıyor.

### Doğrulama · 13 Aralık 2026

- [x] Normal ve Veteran seferlerinde önceki sürümle aynı rastgele sayı dizisini kullandım. İki seferde de 32 kontrol noktası eşleşti. 15. dalgada havada atış varken kaydı yükledim, 30. dalgada zaferi, 31. dalgada sonsuz modu ve ayrı bir koşuda yenilgiyi doğruladım. CONFIG ve kayıt biçimi değişmedi.
- [x] Edge'de masaüstü ve 844×390 telefon görünümünde beş kademenin çıkış, uçuş ve isabet karelerini, çoklu atışı, alevli okları ve azaltılmış hareketi kontrol ettim. Dokuz düşman türüyle 0,25×, 1×, 2× ve 3× hızlarda 480 kare çizildi. Fiziksel iPhone testi yapılmadı.
- [x] 1200×560 oyun içi videoyu ve beş kademenin görselini yerel qa/shots-preview klasörüne kaydettim. Oyunun çalışması için yalnızca index.html gerekiyor.

## Kale ve manzara

- [x] Dört bölgenin manzarasını geniş tepeler, daha seyrek ağaçlar ve temiz bir yolla sadeleştirdim. Gündüz ve gece renkleri, hava olayları ve katmanların hareketi korundu.
- [x] Silahı beş kademede de kapının üzerindeki sura oturttum. Kaide, surlar ve yan sütunlar birlikte renk değiştiriyor. Kademe numarası ana sancakta, bir sonraki kademeye ilerleme surdaki beş taşta görünüyor.
- [x] Fazladan kuleleri, küçük çatıları ve tekrarlayan altın süsleri kaldırdım. Yanan pencereler, hasar izleri, kapı ve savunma yükseltmeleri, sancak ve taş renkleri korundu. Balistada mola paneline yer açtım.

### Doğrulama · 13 Aralık 2026

- [x] Dört bölgede ana menü, savaş, hasarlı kale, renk seçenekleri, mola ve yükseltme karşılaştırması kontrol edildi. Beş kademede de normal ve azaltılmış hareket ayarlarıyla atış testleri geçti.
- [x] Edge’de 568 × 220 ile 1440 × 900 arasında dokuz ekran boyutunda rehber sınandı. Dokunma, eski 15. dalga kaydı, zafer, sonsuz moda dönüş, yenilgi ve tekrar deneme kontrolleri geçti. Fiziksel iPhone testi yapılmadı.
- [x] Oyun dengesi ve kayıt yapısı korunuyor. Standard ve Veteran seferleri 30. dalgada zaferle bitti. Her iki zorlukta da 32 kontrol noktası ve `CONFIG` önceki `fedb616` sürümüyle eşleşti.

## Yürüyüş ve atış düzeltmesi

- [x] Askerlerin dizlerini ve çizmelerini ayırdım. Kollar adımla birlikte sallanıyor. Kurt binicisinin bineği dört pençesini ayrı hareket ettiriyor. Azaltılmış harekette yürüyüş ve saldırı pozları korunuyor.
- [x] Yay, arbalet ve balista atıştan önce daha belirgin geriliyor. Mancınığın kolu hareket ediyor, büyülü top enerji topluyor. Azaltılmış hareket açıkken de atışı takip edebilirsin. Ekran sarsıntısı ve isabet parlaması bu ayarda kapalı kalıyor.

### Doğrulama · 13 Aralık 2026

- [x] Önceki sürümde hem işletim sistemi hem oyun ayarı üzerinden azaltılmış hareket seçildiğinde üç atış boyunca asker ve yay tek pozda kalıyordu. Aynı test artık 115 farklı yürüyüş pozu ve 61 yay gerilme konumu gösteriyor.
- [x] Yedi düşman türü için yere temas sırasında 1.621 konum karşılaştırmasında en büyük yatay fark 0,001 pikselin altında kaldı. Beş silah kademesinde iki hareket ayarında da hazırlık ve atış kontrol edildi.
- [x] `a7b7e3e` ile Standard ve Veteran seferlerindeki 32’şer kontrol noktası eşleşti. Edge’de eski kayıt, zafer, sonsuz moda dönüş, yenilgi ve tekrar deneme testleri geçti. Fiziksel iPhone testi yapılmadı.

## Yay animasyonu ve erken çağırma

- [x] Longbow, Crossbow ve Ballista düşman menzile yaklaşırken geriliyor. Kiriş ve ok birlikte hareket ediyor, yay kolları esniyor. Aynı ok bırakıldıktan sonra uçuşa geçiyor. Bu animasyon ilk atışı geciktirmiyor.
- [x] **Start now** düğmesindeki en yüksek ödül 24 altınla başlıyor ve her dalgada 6 artıyor. Bekledikçe ödül, kalan oyun saniyesine göre azalıyor. 10. dalgayı hemen çağırmak 72, 20. dalgayı çağırmak 132, 30. dalgayı çağırmak 192 altın veriyor. Sonsuz modda da artış sürüyor. Aldığın miktar yeni dalga başlığında görünüyor.

### Doğrulama · 13 Aralık 2026

- [x] Standard ve Veteran testlerinde 29 molanın tümünde hemen çağırma yapıldı. İki seferde de toplam 3.132 altın bonus alındı ve 30. dalga kazanıldı. Mola süresini tamamen kullanan denemelerde `fc6d1a4` ile her zorlukta 32 kontrol noktası aynı kaldı.
- [x] Edge’de üç yayın ilk ve tekrarlanan atışları, en yüksek atış hızı ve Rally kontrol edildi. 568 × 220 ile 1440 × 900 arasındaki beş senaryoda dokunma veya tıklama sonrası ödül, kasa, istatistik ve kayıt eşleşti. 30. dalga için 12 saniye kala 192, 6 saniye kala 96 altın alındı. Tekrar dokunmak ve sürenin dolması fazladan ödeme yapmadı.
- [x] Mola kaydı, eski 15. dalga kaydı, zafer, sonsuz moda dönüş, yenilgi ve tekrar başlatma testleri geçti. Fiziksel iPhone testi yapılmadı.

## Ejderha ve birlikler

- [x] 20. dalganın ejderhasını baştan çizdim. Kanatları, kuyruğu ve pençeleri uçuşta farklı ritimlerle salınıyor. Başını eğip çenesini açtığında alev ağzından çıkıyor. Küçük ekranlarda kanatları için can çubuğunun altında yer açtım.
- [x] Askerler, kurt binicisi, dev ve Kara Kral yeni yüzleri, zırhları ve pelerinleriyle keşif rehberinde ve savaşta aynı görünüyor. Komutanlar ve seçkin birlikler artık boylarından da ayırt edilebiliyor.
- [x] Adımları ve koçbaşının tekerleklerini alınan yola bağladım. Saldırılar hazırlık, vuruş ve toparlanma boyunca kesintisiz ilerliyor. Vurulan birlik kısa bir tepki verirken savaş ve sayaçlar devam ediyor.
- [x] Dağları ve bulutları sadeleştirdim. Çimenleri, taşları, hava efektlerini ve isabet parlamalarını azalttım.

### Doğrulama · 13 Aralık 2026

- `7937b5b` ile `CONFIG` aynı. Standard ve Veteran seferleri 30. dalgada zaferle bitti. Aynı kararlar ve aynı rastgele sayı dizisiyle zorluk başına 32 kontrol noktası önceki sürümle eşleşti.
- Edge’de 9 düşman türünü 0,25×, 1×, 2× ve 3× hızlarda toplam 480 kare boyunca çalıştırdım. Kalkmış kanatları, ateş anını, komutanları ve keşif portrelerini ayrıca kontrol ettim.
- 568 × 220 ile 1440 × 900 arasında dokuz ekran boyutunda rehber kontrolleri geçti. Eski 15. dalga kaydını yükleme, zafer, 31. dalgada sonsuz moda dönüş, yenilgi, tekrar deneme, azaltılmış hareket, arka plana geçme ve ses kontrolleri geçti.
- Bu güncellemenin planlanan işleri tamamlandı. Fiziksel iPhone’da Safari performansı ölçülmedi.

## Keşif rehberi

**Dalga numarasına** veya **kitaba** dokun. Oyun durur ve **Scouts** açılır. Mola sırasında soldaki dalga özetine dokunursan sıradaki birlikleri görürsün. Oklarla dalgalar arasında gez, bir düşmana dokunarak başlangıç canını, vuruş gücünü, zırhını, altın ödülünü ve ona karşı öneriyi incele. Bu bilgi dalganın başlangıç kadrosunu gösterir. Kralın savaş sırasında çağırdığı iki muhafız ayrıca açıklanır.

- **My keep** komutanı, mührü, atışları, savunmayı, altın çarpanını ve şu anki altınla kazanılacak faizi gösterir.
- **Tactics** yetenek sürelerini ve birlik taktiklerini açıklar. Yavaş çekim için **My keep** veya **Tactics** içindeki **Slow motion** düğmesini kullan. Masaüstündeki S ve M kısayolları da çalışır. Yetenek ve mola sayaçları seçilen hıza göre gösterilir. Geri sayım kısa vuruş duraklamalarında ve menülerde bekler.
- Ana menü kayıttaki bölgeyi, kale kademesini ve yatırımları yansıtır. Geçersiz mermiler ve negatif kadro sayıları içeren kayıtlar oyun açılırken elenir.

### Doğrulama · 13 Aralık 2026

- `47bd9d3` sürümündeki animasyon ve oyun dengesi ayarları korundu. Standard ve Veteran seferlerinde aynı rastgele sayı dizisi ve beceri kullanımıyla 32’şer kontrol noktası eşleşti. İki sefer de 30. dalgayı kazandı. Yeteneksiz denemede Standard zaferle, Veteran 29. dalgada yenilgiyle sonuçlandı. İki sürümde de sonuç aynıydı.
- Eski ve yeni sefer kurallarında iki zorlukta 1–65. dalgaları ürettim. 11.296 düşmanın türü, rütbesi, sayısı, canı, hızı, hasarı, zırhı, boyutu ve temel ödülü önizlemeyle eşleşti. Rehberde gezinmek sefer durumunu değiştirmedi.
- Edge’de dokuz pencere boyutunda ana ekranlar ve üç rehber sekmesi sınandı. Düğmeler en az 44 × 44 CSS piksel kaldı. Eski 15. dalga kaydı, zafer, sonsuz modun 31. dalgasına yeniden giriş, yenilgi, tekrar deneme, ses, arka plan ve kısayol kontrolleri geçti. Fiziksel iPhone denemesi yapılmadı.

## Animasyon güncellemesi (Claude)

Bütün süre ve güç ayarları `index.html` başındaki ANIMATION TUNING bloğunda. Oyun mantığı, denge ve kayıt formatı değişmedi; yeni efektler kendi rastgele sayı akışını kullanıyor.

- [x] Zamanlama: S tuşu 0,25× yavaş çekim. Simülasyon saniyede 60 sabit adımda kaldı.
- [x] Easing: ease-out yükselen yazılar, ease-out-back belirme, yürüme ve bekleme salınımı, duruş esnemesi, silah ve kule geri tepmesi.
- [x] Vuruş: 80 ms parlama, görsel geri itilme, ezilip esneme, 8 kıvılcım, 100 ms sarsıntı, 60 ms donma (350 ms bekleme süreli), kırmızı hasar sayısı.
- [x] Ölüm: 300 ms büyüyüp solma ve parçacık patlaması.
- [x] Oklar: mesafeye göre yay, yöne dönme, incelen iz.
- [x] Arayüz: vuruş başına 3 altın, sayan altın sayacı, yükseltmede kule sekmesi, kayan dalga afişi.
- [x] Sprite sheet desteği ve ses dosyası kancaları (assets/README.md). Dosya yoksa çizimler ve sentez sesler kullanılır. M tuşu sessize alır.
- [ ] Gerçek iPhone'da akıcılık ve his kontrolü.

## Keşif rehberi · çalışma durumu

- [x] Mevcut sürüm ve kayıtlı sefer baştan sona incelendi. Tasarım kararları DESIGN_REVIEW.md içinde.
- [x] Kayıt güvenliği ve menü önizlemesi.
- [x] Düşman kadrosu, portreler ve canlı keşif bilgileri.
- [x] Sefer özeti, rehber erişimi ve hız göstergeleri.
- [x] Tam sefer, uyumluluk ve ekran kontrolleri.

## What's new · Kale ve cephanelik

**Kaleye dokunarak** savaşı durdurabilir, mevcut silahını ve bir sonraki kademeyi yan yana inceleyebilirsin. Masaüstünde **Armory** düğmesi de aynı ekranı açıyor. Hasarı, atış hızını, gereken silah seviyesini ve eksik altını buradan kontrol edebilirsin. Son kademede bir önceki silahı görürsün.

- [x] Yaydan büyülü topa kadar beş silahı büyüttüm ve surların önüne taşıdım. Atış, geri tepme ve merminin göründüğü başlangıç noktası her kademeye göre değişiyor.
- [x] Kuleler, çatılar, kapı ve süslemeler kademeyle gelişiyor. Sancağın üstündeki beş taş, sonraki kademe için gereken silah seviyeleriyle doluyor. Can yükseltmesi kapıyı güçlendiriyor, zırhla yanlara kalkanlar ekleniyor, yenilenmeyle kapının üstünde yeşil bir taş parlıyor.
- [x] Beş ayrı atış sesi, düşman türüne göre isabet ve düşüş sesleri, patlamalar, altın, alışveriş ve kademe ezgileri eklendi. Müzikte telli çalgı ve davul seslerini yeniledim. Sesler tarayıcıda üretilip tekrar kullanılıyor. Oyun tek dosya olarak çevrimdışı çalışıyor.

### Kontroller

- [x] Önceki `5b8567d` sürümüyle aynı rastgele sayı dizisini ve satın alma sırasını kullandım. Standard ve Veteran için 32’şer kayıt noktası eşleşti. İki seferde de 15. dalgadaki kayıt açıldı ve 30. dalgada 686 öldürme, 26.680 altın ve 1.624 en yüksek vuruşla zafer geldi. Yükseltmesiz denemeler iki sürümde de 5. dalgada bitti.
- [x] Edge’de 568 × 220, 750 × 369, 844 × 390 ve 1440 × 900 ölçülerinde kaleyi açma, savaşın durması, satın alma ve savaşa dönüş geçti. Dokuz boyutta etkin hedefler en az 44 × 44 CSS piksel kaldı. Gündüz, gece, hasarlı kale ve beş kademenin çizimlerini kontrol ettim. Dokunarak 3× hızda 10. dalgaya ulaştım.
- [x] Eski v1 kaydı, zafer, sonsuz mod, 31. dalgayı yeniden yükleme, yenilgi, yeniden başlama, ses ayarları ve arka plana geçiş doğrulandı. 47 ses örneğinin tamamında sinyal vardı. Çalım bitince etkin ses sayısı sıfıra döndü.
- [x] Paralel tarayıcı testinde ilk dokunma kontrolü bir kez başarısız oldu. Tek başına çalıştırılan aynı test ve beş ayrı ilk dokunuş denemesi geçti. Fiziksel iPhone Safari performansı ve hoparlör çıkışı ölçülmedi.

## What's new · Royal Court

**Start Campaign** ile Kral Aldric, İzci Mira veya Muhafız Bram’ı seç. Ardından ateş, buz, yıldırım veya zehir mührüyle kuleye özel bir güç kat. Dört bölgeyi geçerken silah kademenle birlikte kalen de değişiyor. 5, 15 ve 25. dalgalarda birer kaptan çıkıyor. Kalkanlar arkadaki birlikleri koruyor, kaptanlar çevrelerindekileri hızlandırıyor. Süvariler öncü birlikleri yakalayınca hücuma kalkıyor. Frost Bell bu düzeni bozuyor.

Ana menüden veya duraklatma ekranından **Royal court** bölümüne gir.

- **Talents** üç daldaki dokuz yeteneği açar. İlk 30 dalga boyunca her beşinci dalgada taç kazanırsın. Ana boss dalgaları iki taç verir. İade ücretsizdir. Yetenek değişiklikleri sonraki seferde uygulanır.
- **Map** dört bölgenin dalga aralıklarını ve tehlikelerini gösterir. Haritadaki bir bölgeye dokunarak keşif bilgilerini inceleyebilirsin. Bölgeler sırayla geçilir.
- **Quests** cihazın yerel saatine göre gece yarısında yenilenen üç görev sunar. Tamamlanan her görev otomatik olarak bir taç kazandırır.
- **Regalia** altı başarımla açılan sancakları, kale görünümlerini ve unvanları kuşanmanı sağlar. Bu seçimler savaş gücünü değiştirmez.

Eski v1 seferlerine **Continue** ile devam edebilirsin. Eski seferin savaş kuralları korunur. Komutan, mühür, yeni düşman taktikleri ve taç kazanımı yeni seferlerle başlar. Yeni seferin başlangıç tercihleri kendi kaydında saklanır. Kalıcı taçlar, yetenekler ve koleksiyon aynı tarayıcının `crownwatch_court_v1` kaydında kalır.

### Royal Court · çalışma durumu

- [x] Kral ve komutan seçimi, portreler ve kayıt uyumluluğu
- [x] Kalıcı yetenek ağacı ve taç ekonomisi
- [x] Dört element uzmanlığı
- [x] Dört bölgeli sefer haritası ve değişen çevre
- [x] Kalenin kademeli fiziksel gelişimi
- [x] Elitler ve ara boss’lar
- [x] Düşman birliklerinin ortak taktikleri
- [x] Günlük görevler
- [x] Başarımlar, unvanlar, sancaklar ve kale görünümleri
- [x] Sinematik girişler, hareketli ana menü ve arma
- [x] Denge, dokunma, kayıt, ses ve yayın doğrulaması

### Royal Court · kontroller

- Eski kayıt kurallarını a19f077 sürümüyle karşılaştırdım. Aynı rastgele sayı dizisiyle çizimden bağımsız Standard ve Veteran karşılaştırmalarında 32’şer kontrol noktası eşleşti. Havada mermi olan eski bir 15. dalga kaydı Edge’de devam etti. Bozuk veya yazmaya kapalı depolama için de başlangıç testi geçti.
- Edge’de 750 × 369 güvenli alan ve 844 × 390 yatay ölçülerinde gerçek zamanlı dokunma akışıyla 10. dalgaya ulaştım. Dokuz boyutta başlık, seçim, saray sekmeleri, oyun, mağaza, relic, sonuç ve ayar hedeflerini taradım. 568 × 220’de iade düğmesini yukarı taşıdım. Test edilen etkin hedefler en az 44 × 44 CSS piksel ve birbirinden ayrı. Masaüstünde fare, Info, Q/E, Space ve Escape çalıştı.
- İki zorluk, dört mühür, iki ekonomi yatırımı ve yetenek kullanımına göre 32 savaş simülasyonu koştum. Altına yüksek yatırım yapan stratejiler 16 denemenin tamamında kazandı. Düşük yatırım yapanlar 16 denemenin 8’inde kazandı. Kayıplar 29. dalgada yoğunlaştı. Bu sonuçlar belirli otomatik stratejiler içindir. Yeni elitlerin geç dalga dayanıklılığı ve ödülleri bu karşılaştırmaya göre ayarlandı.
- Hızlandırılmış Edge seferinde 686 öldürmeyle zafer, altı başarım, sonsuz mod, 31. dalgayı yeniden yükleme, yenilgi ve tekrar başlatma doğrulandı. Taç iadesi mevcut seferi etkilemedi. Görevlerin bir kez ödeme yaptığı ve tarih değişince yenilendiği sınandı. Sesin ilk dokunuşla açılması, askıya alınması ve devam etmesi çalıştı. Test edilen akışlarda konsol hatası görülmedi.
- Tek dosyalık oyun sürümü `9b66d65` GitHub Pages üzerinden okundu ve doğrulanan yerel dosyayla eşleşti. Tarayıcı testleri Edge’de yapıldı. Fiziksel iPhone Safari performansı, ana ekran modu, hoparlör çıkışı ve sürdürülebilir 60 fps ölçülmedi.

## What's new · 13 Aralık 2026

Kulenin canını, altını, yeteneklerin etki ve bekleme sürelerini savaş ekranından takip edebilirsin. Mağaza sekiz silah geliştirmesini aynı sayfada gösteriyor. Relic seçimini onaylamadan önce değiştirebilirsin. Müzik gündüz, gece ve boss karşılaşmalarında değişiyor. Başlıktaki veya duraklatma ekranındaki dişliden müziği, efektleri, sarsıntıyı, hareketi ve ipuçlarını yönetebilirsin.

### Arayüz ve ses çalışması

- [x] İlk 10 dalgada saptanan sorunlar ve öncelik sırası [UX denetiminde](UX_AUDIT.md). Ortak renk, yazı, aralık, kenar, gölge ve ışık değerleri kullanıldı. Başlıklarda serif, küçük sayılarda ve yönergelerde düz yazı tipi seçildi. Koyu yüzeyler değişen gökyüzünde metni okunur tutuyor.
- [x] Eylemler parmağı aynı düğmenin üzerinde kaldırınca gerçekleşiyor. Dışarı kaydırarak vazgeçmek, eski kaydı değiştirmeden geri dönmek ve relic seçimini gözden geçirmek mümkün. Mağaza açıkken savaş duruyor. Satın alma, eksik altın, kilit ve azami seviye ayrı durumlar. Masaüstünde tek tıkla alım ve Info korunuyor.
- [x] İlk dalgalardaki ipuçları gösterildikçe kaydediliyor. Dalga ödülü ve erken başlatma bonusu ayrı. Boss çubuğu, yarı can işareti, ikinci faz uyarısı ve kule hasarı okunaklı. Altın animasyonları bilgi katmanının arkasında. Sonuç ekranında istatistikler ve relic’ler var. Yenilgi önerisi son hasarın kaynağına göre seçiliyor.
- [x] Ekran geçişi 215 ms, başlık vurgusu 245 ms. İkisi de gerçek zamanda çalışıyor ve girişi engellemiyor. Sistem hareket tercihi varsayılan olarak izleniyor. Azaltılmış hareket sarsıntıyı ve süs animasyonlarını kısıtlıyor. Ses ve erişilebilirlik tercihleri ayrı bir `crownwatch_preferences` anahtarında. `crownwatch_v1` kayıt biçimi ve denge değerleri değişmedi.
- [x] Web Audio ile beş silaha, dokuz düşmanın isabet ve ölümüne, üç boss’un giriş ve ikinci fazına ayrı sesler üretildi. Arayüz, müzik ve efektlerin ayrı çıkışları var. Kritik anlarda müzik kısılıyor. Sık gelen altın sesleri tizleşiyor. Küçük perde ve seviye farkları oyun rastgeleliğinden bağımsız. Ses sınırları, ortak yankı ve kompresör yoğun anlarda yükü denetliyor.
- [x] Kalıcı düğme işleyicileri, dokunma alanları ve yükseltme değerleri tekrar kullanılıyor. Sabit paneller geçişten sonra yalnızca gerektiğinde çiziliyor. Telefonda mevcut 88 normal parçacık, yazılarla birlikte 120 parçacık ve 28 ek görsel efekt sınırları korundu. Grafikler ve sesler tek `index.html` içinde, harici bağımlılık yok.

### Doğrulama

- [x] Önceki ve yeni dosya Edge’de çevrimdışı açıldı. 844 × 390 ve 750 × 369 oyun alanlarında dokunma girdisiyle gerçek zamanlı olarak 10. dalgaya ve ogre karşılaşmasına ulaşıldı. İkinci ölçüde ekranın iki yanından 47’şer, altından 21 CSS piksel ayrıldı. Her iki koşuda 10. dalga başında 94 öldürme ve 500 can vardı. Üç ana boyutta, 1440 × 900 dahil, tasarım aşamalarının görüntüleri incelendi.
- [x] 568 × 220 ile 1440 × 900 arasındaki dokuz boyutta ekranlar ve düğmeler tarandı. 1095 × 684 boyutunda başlıktaki küçük düğmeler büyütüldü. Tekrar testinde etkin hedefler en az 44 × 44 CSS piksel, sınırlar içinde ve çakışmasızdı. 3× piksel yoğunluğunda çizim ölçeği 2’de kaldı. Ana renk çiftlerinde hesaplanan kontrastlar açık metin / lacivert için 15,31:1, kahverengi / parşömen için 11,18:1, açık metin / yeşil fiyat için 6,65:1 ve açık metin / kırmızı düğme için 6,74:1. Bunlar örnek düz renk ölçümleri. Tüm pikselleri ve erişilebilirlik ölçütlerini kapsayan bir WCAG denetimi yapılmadı.
- [x] Eski sürümün havada mermi bulunan 15. dalga kaydı yeniden yüklendi. Üzerine yazmaktan vazgeçme, Continue, ilk ipucu, ipucu sıfırlama, sürükleme, sessize alma, sistem hareket tercihi, ayar kalıcılığı, fare, Q/E, Space ve Escape denendi. Tarayıcıda hızlandırılmış simülasyonla 30. dalga zaferi, sonsuz modda 31. dalga, yenilgi ve tekrar başlatma geçti. Test akışlarında konsol hatası görülmedi.
- [x] Aynı başlangıç dizisiyle, çizimden bağımsız karşılaştırmada Standard ve Veteran için eski ve yeni sürümün 32’şer kontrol noktası eşleşti. Dalga sonu altın yazısı kulenin yanına taşındı. Bu, parçacıkların kullandığı rastgele sayı sırasını da korudu. İki zorlukta da 686 öldürmeyle zafere ulaşıldı.
- [x] İlk dokunuş öncesi ses bağlamı oluşmadı. İlk dokunuşla çalıştı. Arka plana geçiş ve dönüş işleyicilerinde ses askıya alındı, sonra yeniden çalıştı. Oyun duraklatılmış kaldı. Gündüz, boss ve gece geçişlerinin kanal seviyeleri ölçüldü. Çevrimdışı ses örnekleri dinlendi. Son 15 saniyelik efekt testinde 42 olayın tümünde sinyal vardı. Tepe genliği 0,36, RMS 0,039. Kuyruklar bitince geçici kaynak sayısı normal ve yoğun istek testlerinde sıfıra döndü.
- [x] Oyun sürümü `17453cf` GitHub Pages üzerinden indirildi ve yerel dosyayla karşılaştırıldı. Ekran görüntüleri, iki ses örneği ve 52 çift içeren yerel galeri proje dışında tutuldu.

### Kalan fiziksel iPhone kontrolü

- [ ] Safari ve Ana Ekran modlarında çentik, alt çubuk, yatay/dikey geçiş, parmakla kaydırıp iptal etme ve tekrar açınca kayıtları kontrol et. Geç dalgalarda 3× hızda 60 fps ve ısınma fiziksel cihazda ölçülemedi.
- [ ] İlk dokunuşu, kulaklık ve hoparlör dengesini, ekranı kilitleyip geri dönmeyi ve sessiz modun iki konumunu dene. iPhone sessiz moddayken Web Audio duyulmayabilir. Oyun sessiz modu zorla aşmaya çalışmıyor. [Apple’ın ortam sesi açıklaması](https://developer.apple.com/documentation/avfaudio/avaudiosession/category-swift.struct/ambient?changes=_4) sessiz anahtarının etkisini anlatıyor. [WebKit’teki iOS ses raporu](https://bugs.webkit.org/show_bug.cgi?id=323104) çalışan bir bağlamın hoparlörden ses geldiğini tek başına kanıtlamadığını gösteriyor.

---

## What's new in the visual overhaul

The valley now changes from sunlit mountain country to a moonlit siege. The keep shows damage as you lose health. Watch for the dragon's wingbeats, the warlord's swing, flying gold and the arcane cannon's burst. All five weapons and all nine enemy types have new artwork. The controls, prices, difficulty and save format are unchanged.

## Visual overhaul checklist

- [x] **Sprite system.** Offscreen Canvas 2D artwork is painted at twice its logical resolution. Shared static layers, individual equipment, unit parts, animation frames, projectiles, effects and interface textures are cached. Enemy parts are baked on first use. No external assets or dependencies.
- [x] **Painting and lighting.** Layered Bézier silhouettes, directional gradients, top-left highlights, darker rims, material grain, small surface marks and soft contact shadows.
- [x] **Keep.** Shaded stone courses, mortar, chipped blocks, crenellations, plank door, metal hinges, glowing night windows, moss, ivy, waving standard and hanging banner. Cracks, smoke and fires follow current HP.
- [x] **Weapons.** Longbow and string, steel-fitted crossbow, rope-bound ballista, fire-bucket catapult and rune cannon. Each has its own recoil and projectile artwork.
- [x] **Units.** Militia, wolf rider, knight, archer, ram, shield bearer, ogre, dragon and Dark King. Eight-pose articulated motion, attack poses, rolling wheels, wing flaps and club swings. White tint for the first 80 ms of the hit timer, then a falling, fading death with fragments.
- [x] **Landscape.** Moving sky and clouds, snowy peaks, wooded hills, river, distant castle, foreground trees and road. Parallax, grass, flowers, rocks, fence posts, daytime, sunset and night grading, stars, moon and lit windows.
- [x] **Combat effects.** Projectile trails, sparks, dust, impact flashes, explosions, magic rings, smoke, fire, coins flying to the HUD, additive bloom and vignette.
- [x] **Atmosphere.** Drifting clouds, birds, falling leaves, rain, fireflies and flickering sconces.
- [x] **Interface.** Gilded crest, dimensional title, parchment cards, wood panels, metal corners and studs, 14 upgrade icons, hover and press feedback. Landscape shop and desktop controls retained.
- [x] **Performance implementation.** Static layers and reusable 2× sprites, capped device pixel ratio of 2, compact limits of 88 ordinary particles, 120 total particles including text and 28 transient effects. The all-unit inspection scene cached about 80 MiB of uncompressed sprite pixels.
- [ ] **Hardware verification only.** Sustained 60 fps on an actual iPhone and Safari-specific rendering remain unmeasured. No physical iPhone was available.

### Verification of the visual build

- Compared seeded simulations against the pre-overhaul file. All 32 logged checkpoints matched on each difficulty, including a wave 15 save restore, 686 kills at campaign victory and the unupgraded defeat. Both runs entered wave 31. No balance or serialization changes.
- Inspected browser renders of the title, landscape, units, each weapon tier, day and night lighting, damaged tower, spells, mobile combat and mobile shop. Revised foliage, armor, face visibility and boss label placement after inspection.
- Headless Edge exercised walking, attacks, white hit tint, death cleanup, the compact and desktop controls, pointer buying, pause, saved campaign recovery, victory and endless mode. Checked touch target bounds and overlaps, including 844 × 390 and the 750 × 369 safe-area simulation.

## Earlier gameplay and mobile updates
- Play in landscape on a phone. Open Upgrades to pause the battle, tap a card to inspect it and tap Buy to spend gold. The ? button opens the field guide. On desktop, toggle Info to inspect upgrades and abilities.
- Rally speeds up volleys. Frost Bell slows enemies and their attacks. Tap either ability or press Q or E.
- Choose relics after waves 5, 12, 19 and 25. Pause to review your collection.
- Scout upcoming assaults, counter each boss's second phase and try Veteran for a separate record. Watch the valley change from drifting leaves to rain and fireflies.

## Campaign work


Open D:/Crownwatch/index.html in a browser. See DESIGN_REVIEW.md for rationale.

- [x] Validate saves and fix combat edge cases so an interrupted run stays playable.
- [x] Add Rally and Frost Bell with separate cooldowns so timing matters during a wave.
- [x] Offer a choice of relics at milestones so each campaign can develop a different specialty.
- [x] Give each boss a visible second phase so players can anticipate and counter its strongest move.
- [x] Show scouting reports and a tier preview so players can plan purchases before a threat arrives.
- [x] Add a Veteran campaign with a separate record so experienced players have a reason to return.
- [x] Enrich the landscape and tower lighting with weather and moving wildlife to mark campaign chapters.
- [x] Tune the full campaign against several builds so good decisions matter through the final siege.

Verified through item 8 with automated start, save recovery, campaign victory, endless and loss checks. All planned work complete.

## iPhone Safari follow-up
- [x] Safe-area canvas, Home Screen metadata and input
- [x] Landscape controls, upgrade sheet and tap info
- [x] Layout and regression tests

## Verification
- Preserved the original 30 waves, five weapon tiers, upgrade tabs, Web Audio, speed controls, stats, victory and endless mode. Existing v1 runs inherit defaults for new fields.
- Simulated several build paths on Standard and Veteran. Checked a legacy save and mid-wave restoration. Verified defeat, victory and wave 31.
- Headless Edge rendered the compact title, battle, shop, relics, wave break and boss warning at 750 × 369 CSS pixels with 2× backing resolution. Tested 844 × 390 and additional sizes from 568 × 240 to 1440 × 900. Checked buttons for overlaps, minimum 44 × 44 CSS pixels and bounds. Exercised pointer controls, tier access, pause, help, abilities and desktop Info and Buy.
- Physical iPhone Safari, Home Screen installation and audible playback remain unverified. Saves depend on storage being available in the browser context.

All planned implementation items are complete.

