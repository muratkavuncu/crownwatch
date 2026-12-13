# Crownwatch görsel ve ses dosyaları

Bu klasör boş olabilir. Bir dosya eksik ya da bozuksa oyun kendi çizimlerini ve kendi ürettiği sesleri kullanır.

## Sprite sheet ekleme

1. PNG dosyasını `assets/sprites/` içine koy, örneğin `assets/sprites/militia.png`.
2. `index.html` başındaki `SPRITE_SHEETS` bloğuna bir satır ekle:

```js
const SPRITE_SHEETS={
 militia:{src:'assets/sprites/militia.png',frameW:64,frameH:64,scale:1.5,anchorX:.5,anchorY:.95,faceRight:true,
  walk:{row:0,frames:8,fps:10},attack:{row:1,frames:6},death:{row:2,frames:6},idle:{row:3,frames:4,fps:6}},
};
```

- Anahtar düşman türüdür: `militia`, `wolf`, `knight`, `archer`, `shield`, `ram`, `ogre`, `dragon`, `king`.
- Her animasyon sheet'te bir satırdır. Kareler soldan sağa dizilir. `frameW` ve `frameH` tek bir karenin piksel boyutudur.
- `walk` zorunlu. `attack`, `death` ve `idle` isteğe bağlı. Olmayanların yerine `walk` kullanılır.
- `faceRight:true`: Karakter sheet'te sağa bakıyorsa oyun onu sola çevirir, çünkü düşmanlar sola yürür.
- `anchorY`: Ayakların karenin neresinde olduğu (0 = üst, 1 = alt).
- `scale`: Boyut çarpanı. Düşmanın kendi büyüklüğüyle de çarpılır.

Ücretsiz paketler için Kenney.nl (CC0) ya da itch.io'daki "medieval character sprite sheet" paketlerine bakabilirsin. Her paketin lisansını kontrol et. Atıf gerekiyorsa buraya not düş.

## Ses dosyası ekleme

1. Dosyayı `assets/sfx/` içine koy (mp3, ogg veya wav).
2. `index.html` başındaki `SFX_FILES` satırına yolunu yaz:

```js
const SFX_FILES={hit:'assets/sfx/arrow-hit.mp3',coin:'assets/sfx/coin.mp3',death:'assets/sfx/death.mp3',upgrade:'assets/sfx/upgrade.mp3'};
```

Ses seviyesi `SFX_VOLUME` ile ayarlanır. M tuşu ya da hoparlör düğmesi bütün sesleri kapatıp açar.

Not: Dosyalar web sunucusu üzerinden (GitHub Pages ya da localhost) yüklenir. `index.html` dosyaya çift tıklanarak açılırsa ses dosyaları yüklenmez; o zaman oyunun kendi sesleri çalar.
