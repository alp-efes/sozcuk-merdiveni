# Zamanlanmış görevler

Takımları uyandıran bulut görevleri. Kurmak, açmak, durdurmak için CEO'ya
söylenir ("ekipleri başlat"); CEO kurduktan sonra "Durum" sütununu günceller.
Her takımın **kalıcı bir bulut oturumu** vardır (depo bağlı, modeli tablodaki
gibi); görev her çalıştığında o oturuma yeni bir mesaj gönderir ve oturum
önce çalışma kopyasını `main`'e günceller. Saatler TRT. Görevi durdurmak için: `ekip/durum.md` → `ANAHTAR: KAPALI`
ya da görevi zamanlanmış görevler listesinden kapat.

| Görev | Takım | Zaman (TRT) | Model | Durum |
|---|---|---|---|---|
| Günlük operasyon | operasyon | Her gün 00:20 | Haiku | Kuruldu (kalıcı oturum) |
| Haftalık plan | yonetim | Pazartesi 10:13 | Opus | Kuruldu (kalıcı oturum) |
| Oyun geliştirme | oyun-gelistirme | Salı 10:17 | Sonnet | Kuruldu (kalıcı oturum) |
| Tasarım | tasarim | Çarşamba 10:11 | Opus | Sırada |
| Büyüme | buyume | Perşembe 10:19 | Sonnet | Sırada |
| Aylık uyum denetimi | hukuk-uyum | Ayın 1'i 11:07 | Opus | Sırada |
| Aylık güvenlik denetimi | guvenlik | Ayın 2'si 11:13 | Opus | Kuruldu (kalıcı oturum) |
| Reklam ve gelir | reklam-gelir | Cuma 10:23 | Sonnet | Reklam yayına girince |

## Görev metni

Her görev aynı kalıbı kullanır; yalnızca takım adı değişir:

> Yeni çalıştırma. Sözcük Merdiveni'nin `<takım>` takımı olarak çalışıyorsun.
> Önceki çalıştırmalardan hatırladığına güvenme; hafıza GitHub'dır (KURALLAR
> 2). Önce çalışma kopyasını güncelle: `git fetch origin main`; dalında
> birleşmemiş iş yoksa dalı `origin/main`'den yeniden başlat. Sonra
> `ekip/KURALLAR.md` ve `ekip/durum.md` dosyalarını, ardından
> `.claude/agents/<takım>.md` dosyasındaki görev tanımını oku ve o tanıma göre bu çalıştırmayı yap. Anahtar kapalıysa ya da iş yoksa tek satır rapor yazıp
> bitir. Site sahibine yalnızca karar gerektiren ya da bozuk bir şey varsa
> bildirim gönder.

Aylık uyum denetimi için ek: "Bu çalıştırma tam denetimdir: görev tanımındaki
yedi başlığın hepsine bak ve bulguları `[hukuk]` issue'ları olarak aç."

Aylık güvenlik denetimi için ek: "Bu çalıştırma tam denetimdir: görev
tanımındaki 'Aylık tam denetim' bölümünü uygula ve bulguları `[guvenlik]`
issue'ları olarak aç."

## Ortam gereksinimleri

- **Depo:** CEO oturumundan "her çalıştırmada yeni oturum" kipinde kurulan
  görevin kaynağı boş gelir; açılan oturumda depo da `add_repo` aracı da yoktur
  (2026-11-12 ilk deneme "depo erişimi yok" ile bitti). Bu yüzden CEO her
  takım için depo bağlı kalıcı bir oturum açar (`create_session`,
  `source_url` = depo, `model` = tablodaki) ve görevi o oturuma bağlar
  (`persistent_session_id`). Yeni takım açarken de böyle yapılır. Kalıcı
  oturumun konuşma geçmişi büyür ve her çalıştırma bu geçmişin tamamını
  yeniden okur; maliyet her çalıştırmada artar. **Yenileme:** her gün çalışan
  takımın oturumu ayda bir, haftalık takımlarınki üç ayda bir yenilenir
  (aylık takımlar yenilenmez). Son yenileme tarihi aşağıdaki "Oturum"
  listesinde tutulur. CEO şu sırayla yapar; hafıza GitHub'da olduğu için bir
  şey kaybolmaz:
  1. Aynı ayarlarla yeni kalıcı oturum aç.
  2. Aynı saat ve metinle yeni görevi **kapalı** kur, yeni oturuma bağla.
  3. Eski görevin bağlayıcısı varsa (operasyon: Gmail) sahip onu yeni göreve
     ekler; bu kuruluşta görev kurarken bağlayıcı eklenemiyor.
  4. Yeni görevi aç, eski görevi sil, eski oturumu arşivle; "Oturum" listesini
     güncelle.

  Oturum (son açılış): operasyon 12 Kasım 2026 (yenisi 30 Kasım'da açıldı,
  Gmail bekliyor); yonetim 12 Kasım 2026; oyun-gelistirme 12 Kasım 2026;
  guvenlik 12 Kasım 2026.

  **Elle "şimdi çalıştır" kalıcı oturumu kullanmaz** (depo yok, yeni oturum
  açar); denemek için o oturuma bağlı tek seferlik görev kurulur.
- **Ağ:** operasyon takımı canlı siteye erişebilmeli (`xn--szckyolu-n4a6d.com`,
  `xn--szckmerdiveni-imb6g.com`). Varsayılan ortam şu an sınırsız ağda; ortam
  "Limited"e alınırsa bu iki adres izinli adreslere eklenmeli.
- **Anahtarlar** (sahip ekler, ortam ayarlarından; depoya yazılmaz):
  analitik, Search Console, App Store Connect, reklam raporu. Olmayan sayı
  raporda "erişim yok" diye geçer.
