# Hello, Zuki! — İnteraktif İngilizce Oyunu

- **Hazırlayan:** Feyza Rana Aslan (2024177006)
- **Ders / Sınıf Düzeyi:** İngilizce (Türkiye Yüzyılı Maarif Modeli) / 5. sınıf
- **Tema / Öğrenme Çıktısı:** Personal Life — `ENG.5.3.R3`
- **Kullanılan YZ Araçları:** Claude (Anthropic), Gemini (Google), ChatGPT (OpenAI)
- **3B Kütüphane:** three.js r149 (HTML içine gömülüdür, internet bağlantısı gerektirmez)

## Çalıştırma Adımları
1. ZIP dosyasını bir klasöre çıkarın.
2. `index.html` dosyasını güncel bir web tarayıcısıyla (Chrome, Edge, Firefox veya Safari) çift tıklayarak açın.
3. Harici bir kurulum, sunucu veya `node_modules` klasörü gerektirmez.
4. Oyunu başlatmak için açılış animasyonunun bitmesini bekleyin (veya sağ üstteki **Atla** düğmesine basın) ve **Oyna** düğmesine tıklayın.

## Paket İçeriği
- `index.html` — Uygulamanın kaynak kodunun tamamı (HTML, CSS, JavaScript, gömülü Three.js ve soru görselleri).
- `README.md` — Proje bilgileri, çalıştırma adımları ve kullanılan yapay zeka araçları.
- `soru_bankasi.csv` — 3 bölümdeki toplam 36 sorunun metinleri, şıkları, doğru yanıtları ve geri bildirimleri (Excel uyumlu, noktalı virgül ayraçlı UTF-8 tablo).
- `prompts.md` — Geliştirme/düzenleme sürecinde kullanılan temel istemler.

## Özellikler
- İki oyunculu yarışma yapısı (bölüm başına 12, toplam 36 soru).
- 4 adet 3 boyutlu hayvan karakteri: Momo (mavi kedi), Tipo (yeşil yavru köpek), Nuri (kırmızı tavşan) ve Lale (panda).
- 10 yaş grubuna uygun canlı uzay-arcade renk paleti ve dengeli 3B ışıklandırma.
- Art arda 3 doğru cevapta ekrandan geçen 3B roket animasyonu ve sayfa açılışında 3B acil iniş animasyonu.
- Tarayıcıda üretilen ses efektleri; kişisel veri toplamaz, reklam veya dış bağlantı içermez.
