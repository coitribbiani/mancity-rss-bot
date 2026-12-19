# Manchester City RSS → Telegram Botu

Manchester City ile ilgili haber ve video içeriklerini birden fazla RSS ve YouTube kaynağından otomatik olarak toplayan, çok katmanlı filtreleme ve benzer başlık kontrolünden geçirdikten sonra Telegram kanalına ileten bir otomasyon botudur. Proje, GitHub Actions üzerinde zamanlanmış görev olarak çalışacak şekilde yapılandırılmıştır.

---

## Temel Özellikler

- **Çoklu Kaynak Takibi:** Google News, Manchester Evening News, BBC Sport ve Beanyman Sports (YouTube RSS) akışlarını düzenli olarak tarar.
- **Akıllı İçerik Filtreleme:**
  - Güvenilirliği düşük, tabloid, dedikodu veya rakip takım odaklı yayıncıları eler (`BLACKLISTED_PUBLISHERS`).
  - Bahis, kadro tahmini, canlı anlatım, söylenti, alt yaş grupları ve ilgisiz branş içeriklerini filtreler (`BLACKLIST_KEYWORDS`, `OTHER_SPORT_KEYWORDS`).
  - Yalnızca paylaşım değeri yüksek konuları (transfer, sözleşme, kadro hareketleri, sakatlık/müsaitlik, teknik ekip değişimleri, fotoğraf galerileri) kabul eder (`IMPORTANT_NEWS_KEYWORDS`).
  - Rakip takımların maç öncesi kendi sakatlık/kadro haberlerini ayıklar.
  - Beanyman Sports kaynağı için teknik direktör basın toplantısı ve röportaj videolarına özel kural uygular.
- **Tekrar Eden Haber Kontrolü:**
  - Gönderilen ve elenen bağlantıları `seen_news.txt`, başlık geçmişini `seen_titles.txt` dosyalarında zaman damgasıyla saklar (30 günlük saklama süresi).
  - `SequenceMatcher` (%80 benzerlik) ve anlamlı kelime örtüşmesi (%70) eşikleriyle farklı kaynaklardan gelen aynı haberlerin tekrar gönderilmesini engeller.
- **Hız Sınırı ve Çalışma Güvenliği:**
  - Çalışma başına maksimum mesaj sınırı (`MAX_PER_RUN = 10`) ve mesajlar arası bekleme süresi (`0.4 sn`) uygular.
  - Telegram `429` hız sınırı yanıtlarında otomatik yeniden deneme yapar.
  - Kilit dosyası (`bot.lock`) ile eşzamanlı çalışma çakışmalarını önler.
- **Otomatik Zamanlama (GitHub Actions):**
  - `.github/workflows/fetch_news.yml` iş akışı ile her 15 dakikada bir (`7,22,37,52 * * * *`) ve manuel olarak (`workflow_dispatch`) çalıştırılır.
  - Güncellenen `seen_news.txt` ve `seen_titles.txt` dosyaları iş akışı sonunda depoya otomatik olarak commit edilir.

---

## Proje Yapısı

```text
mancity-rss-bot/
├── .github/
│   └── workflows/
│       └── fetch_news.yml   # Zamanlanmış GitHub Actions iş akışı
├── .gitignore               # Sanal ortam, önbellek, log ve lock dışlamaları
├── bot.py                   # RSS okuma, filtreleme, benzerlik kontrolü ve Telegram gönderimi
├── requirements.txt         # Python bağımlılıkları
├── seen_news.txt            # İşlenmiş haber bağlantıları (zaman damgalı)
└── seen_titles.txt          # Gönderilmiş haber başlıkları (zaman damgalı)
```

---

## Kurulum ve Yerel Çalıştırma

### Gereksinimler

- Python 3.12 veya üzeri
- Bir Telegram bot token'ı (`BotFather` üzerinden oluşturulmuş) ve hedef kanal/sohbet ID'si

### Adımlar

1. Depoyu klonlayın:
   ```bash
   git clone https://github.com/coitribbiani/mancity-rss-bot.git
   cd mancity-rss-bot
   ```

2. Sanal ortam oluşturup bağımlılıkları yükleyin:
   ```bash
   python -m venv venv
   source venv/bin/activate  # Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. Ortam değişkenlerini tanımlayın:
   - `TELEGRAM_BOT_TOKEN`: Telegram bot API anahtarı
   - `TELEGRAM_CHAT_ID`: Bildirimlerin gönderileceği kanal veya sohbet kimliği

   **Windows (PowerShell):**
   ```powershell
   $env:TELEGRAM_BOT_TOKEN="bot_token_degeriniz"
   $env:TELEGRAM_CHAT_ID="chat_id_degeriniz"
   ```

   **Linux / macOS:**
   ```bash
   export TELEGRAM_BOT_TOKEN="bot_token_degeriniz"
   export TELEGRAM_CHAT_ID="chat_id_degeriniz"
   ```

4. Botu çalıştırın:
   ```bash
   python bot.py
   ```

---

## GitHub Actions ile Kullanım

Otomatik çalıştırma için deponuzun **Settings → Secrets and variables → Actions** bölümüne aşağıdaki iki gizli değişkeni (Repository Secret) eklemeniz gerekir:

| Secret Adı | Açıklama |
| --- | --- |
| `TELEGRAM_BOT_TOKEN` | Telegram bot API anahtarı |
| `TELEGRAM_CHAT_ID` | Hedef kanal veya sohbet ID'si |

İş akışı ayrıca **Actions → Fetch Man City News → Run workflow** adımı üzerinden manuel olarak da tetiklenebilir.

---

## Teknolojiler

- **Dil:** Python 3.12
- **Kütüphaneler:** `feedparser`, `requests`
- **Otomasyon:** GitHub Actions
- **Bildirim:** Telegram Bot API
