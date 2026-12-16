# 💎 Gemgrove

**TR:** Tarayıcıda ve telefonda oynanan, tek dosyalık bir blok bulmaca oyunu. Mücevher blokları 8x8 ızgaraya sürükle, satır ve sütunları doldurarak temizle, buzları kır, bahçeni büyüt.
**EN:** A single-file block puzzle game for browsers and phones. Drag gem blocks onto an 8x8 grid, clear full rows and columns, break the ice and grow your garden.

**Diller / Languages:** Türkçe · English · Deutsch

## Özellikler / Features

- 3 mod / 3 modes: Klasik / Classic, Günlük / Daily (herkese aynı parçalar / same pieces for everyone), 24 seviye / 24 levels
- Buz blokları, buz kırma görevleri, boss seviyeleri / Ice blocks, ice-breaking goals, boss levels
- Seri çarpanı, renk bonusu, bomba, geri alma, parça döndürme / Streak multiplier, color bonus, bomb, undo, piece rotation
- 🪙 Jeton sistemi ve mağaza: temalar, blok şekilleri, kalıcı yükseltmeler / Coin system and shop: themes, block shapes, permanent upgrades
- Yıldız sistemi, bahçe koleksiyonu, 13 başarım / Star ratings, garden collection, 13 achievements
- 7 tema, 6 blok şekli / 7 themes, 6 block shapes

## Çalıştırma / Run

Sunucu ya da kurulum gerekmez / No server or build step: `index.html` dosyasını tarayıcıda aç / open `index.html` in a browser.

## GitHub Pages ile yayınlama / Publish with GitHub Pages (ücretsiz / free)

1. `index.html` ve `README.md` dosyalarını bir repoya yükle / Push these files to a repository.
2. **Settings → Pages → Branch: `main` / `(root)`** → Save.
3. Birkaç dakika sonra oyun `https://<kullanıcı-adın>.github.io/<repo-adı>/` adresinde açılır / The game goes live at that URL.

## YouTube Playables

`index.html` YouTube Playables SDK'sını **ilk script olarak** yükler ve şunları yapar / The file loads the SDK before any game code and:

- `firstFrameReady()` ve `gameReady()` çağrılır / are called on startup
- İlerleme `loadData()` / `saveData()` ile kaydedilir (`loadData` beklenir, sonra kaydedilir) / progress is saved through the SDK after `loadData()` resolves
- Ses, `isAudioEnabled()` ve `onAudioEnabledChange()` ile YouTube ayarına uyar / audio follows the YouTube setting
- `onPause` / `onResume` kullanılır, Page Visibility API kullanılmaz / uses SDK pause/resume only
- Dil `getLanguage()` ile belirlenir, oyun içi dil seçici gizlenir / language comes from `getLanguage()`
- Klasik moddaki skor `sendScore()` ile gönderilir / classic-mode score is sent with `sendScore()`

SDK dışarıda çalışmaz (no-op), bu yüzden dosya normal tarayıcıda da sorunsuz açılır. Yayından önce YouTube'un **Test Suite** aracıyla doğrula / The SDK is a no-op outside YouTube. Validate with YouTube's Test Suite before submitting.

## Notlar / Notes

- Playables dışında skorlar, jetonlar ve ilerleme tarayıcının `localStorage` alanında saklanır; cihazlar arasında taşınmaz / Outside Playables, progress is kept in `localStorage` and does not sync between devices.
- Yuvarlak yazı tipi (Fredoka) Google Fonts'tan yüklenir; internet yoksa sistem yazı tipi kullanılır. Playables dışarıya istek konusunda kısıt koyarsa `<link>` satırını sil / The Fredoka font loads from Google Fonts; remove the `<link>` if a platform disallows external requests.
- Dil eklemek için `DICT` listesine yeni bir sütun ekle / To add a language, add a column to the `DICT` list.
- Lisansı sen seç (ör. MIT) / Choose your own license (e.g. MIT).
