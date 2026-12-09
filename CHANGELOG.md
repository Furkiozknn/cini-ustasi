# Değişiklik günlüğü

## v2.3 · Aralık 2026 (cilalama)

- **Yeni:** Ayarlar'da «Eşleşmeyen kenarlar» seçeneği. Açıkken henüz eşleşmeyen kenarlar tahtada soluk kırmızıyla işaretlenir; yüksek karşıtlıkta daha belirgindir. Varsayılan kapalıdır, yalnızca görsel bir yardımdır: ipucu sayısı, par ve yıldızlar değişmez. Kayıt: `arena.cini.settings` içinde isteğe bağlı `edgeHint` alanı.
- **Yeni:** Paylaşım metni çözümü ele vermeden özet verir: yıldızlar, hamle/par, ipucu sayısı (ya da «ipucusuz»), sır ve günlük panoda seri. Karo yerleşimi içermez. TR/EN.

Puanlama, bulmaca üretimi ve mevcut kayıtlar değişmedi.

## v2.2 · Aralık 2026 (oynanış)

- **Yeni:** Klavye ile pano kontrolü. Ok tuşları çini imlecini taşır, `Boşluk`/`Enter` döndürür, `F` ters çevirir, `Shift` + ok komşuyla yer değiştirir. Hamleler fare ve dokunmatikle aynı yoldan geçer; kural, par ve yıldızlar değişmedi. İmleç, azaltılmış harekette sabit altın parıltıyla görünür. Nasıl oynanır kartına bir satır eklendi (TR/EN).
- **Yeni:** Günün atölye görevleri. Her gün üç küçük hedef (iki pano bitir, üç yıldız, ipucusuz bitir, parlak/usta sır, Günün Çinisi, toplam 6 yıldız) ve üçünü de bitirdiğin ardışık günlerden oluşan seri. Ana ekrandaki «Atölye görevleri» satırından ve Yenilikler penceresinden görülür. Yalnızca cihazda, yeni `arena.cini.quests` anahtarında saklanır.

Puanlama, bulmaca üretimi ve mevcut kayıtlar (`arena.cini.save`, `arena.cini.settings`) değişmedi.

## v2.1.1 · Aralık 2026 (kararlılık düzeltmeleri)

- **Düzeltme:** Kazı Panosu'nda topraklı karo, sağ veya alt komşusuyla eşleşince de artık açılıyor; dört kenarı eşleşen her karo parıltı alıyor (önceden yalnızca sağ-alt köşe alıyordu). Bulmaca üretimi ve puanlama değişmedi.
- **Düzeltme:** Desen Atölyesi'nde bir desen fırınlanınca kazanılan sır, desenin kendi kaydına yazılıyor; bitiş kartı desenler için «duvara asıldı» yerine doğru metni gösteriyor (TR/EN).
- **Düzeltme:** `?auto`, `?nosave`, `?demo`, `?capture` ile açılan oturumlar gerçek oyuncunun kaydının üzerine yazmıyor.
- **Düzeltme:** `?level=abc` veya `?screen=howto&ch=abc` gibi geçersiz adres parametreleri artık açılışı bozmuyor.
- **Düzeltme:** Varlıklar yüklenirken «Desen Atölyesi» düğmesi diğer başlangıç düğmeleri gibi devre dışı kalıyor.
- **Erişilebilirlik:** Erişilebilirlik penceresindeki «Sekme değişince duraklat» seçeneği kapatılınca oyun ve ses arka planda durmuyor.
- **Dayanıklılık:** Dokunma/işaretçi yakalama hatası oyunu kesmiyor.

Kayıt anahtarları aynı; mevcut kayıtlar olduğu gibi çalışır (desen kaydına yalnızca isteğe bağlı `glaze` alanı eklendi).

## v2.1 · Kasım 2026

- **Yenilikler penceresi:** ana ekranın altında sürüm etiketi (v2.1 · Kasım 2026); tıklayınca bu güncellemenin maddeleri açılır (Türkçe ve İngilizce). Esc ile kapanır.
- **Atölye defterim:** biten pano, yıldız, üç yıldızlı pano, usta sır ve parlak sır sayısı ile en iyi günlük seri Yenilikler penceresinde görünür. Yeni bir kayıt anahtarı eklenmedi; değerler mevcut ilerleme kaydından okunur.
- **Yeni rozetler:** «On pano» ve «On pano, üç yıldız» (mevcut ortak rozet sistemi üzerinden, yerelde).
- **Düzeltme:** ana ekran altındaki bağlantı GitHub profiline gidiyordu; artık «Diğer oyunlar» adıyla oyunlar sayfasına (https://furkiozknn.github.io/) gider. Dokunmatik ekranda bağlantı yüksekliği 44 px'e çıkarıldı.
- **Sayfa:** sayfa dili `tr` iken İngilizce olan açıklama, Open Graph ve Twitter kartı Türkçeleştirildi; `twitter:image`, `theme-color`, `canonical`, `og:locale` eklendi; Türkçe `404.html` eklendi.
- **Test:** `tests/duman.mjs` duman testi eklendi (sayfa açılışı, konsol ve ağ hatası, Yenilikler penceresi, oyun başlangıcı, hamle ve geri alma, duraklatma, bölüm tamamlama, telefonda taşma, 404 sayfası). Mevcut 358 çekirdek test aynen geçiyor.

Kaydedilmiş oyunlar (`arena.cini.save`, `arena.cini.settings`) olduğu gibi çalışır; oynanışa dokunulmadı.

## v2 · Ekim 2026

Fırın adımı (sır bandı), kazı günlük panoları, sınıflandırılmış koçluk, usta galerisi; ayrıntı için README.
