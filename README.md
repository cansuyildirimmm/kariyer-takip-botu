# 🚀 LinkedIn AI İş/Staj Takipçisi (n8n & Gemini)

Bu proje, LinkedIn üzerindeki teknik iş ilanlarını otomatize edilmiş bir boru hattı (pipeline) üzerinden takip etmek için geliştirilmiştir. Sistem; ham HTML verisini çeker, yapılandırılmış verilere dönüştürür ve **Gemini 2.5 Flash** modelini kullanarak sadece gerçek mühendislik fırsatlarını ayıklayıp Telegram üzerinden raporlar.


## ✨ Öne Çıkan Özellikler
- **Hassas Veri Kazıma:** LinkedIn'in dinamik yapısına uygun özel Header parametreleri (User-Agent, Accept-Language) kullanılarak bot korumaları aşılır.
- **Gelişmiş DOM Parsing:** `HTML Extract` düğümü ile LinkedIn iş kartlarından `Başlık`, `Şirket`, `Konum`, `Tarih` ve `Derin Link` (Deep Link) verileri eşzamanlı olarak ayıklanır.
- **Semantik Filtreleme (AI):** Gemini 2.5 Flash modeli, ham verileri bir "Teknik Recruiter" gözüyle tarayarak haber içeriklerini eler ve sadece teknik ilanları (Software, Backend, AI vb.) listeler.
- **Zaman Ayarlı Raporlama:** `Schedule Trigger` sayesinde her sabah saat 09:00'da en güncel ilanlar Telegram'a düşer.

## 🛠 Teknik Mimari ve Düğümler
- **n8n Workflow:** Tüm sürecin orkestrasyonu.
- **HTTP Request (v4.3):** LinkedIn Jobs arama sayfasına yapılan kimliklendirilmiş (authenticated) GET istekleri.
- **HTML Node (v1.2):** CSS Selector (`h3.base-search-card__title`, vb.) tabanlı veri ekstraksiyonu.
- **Google Gemini Node:** `gemini-2.5-flash-preview` modeli ile metin işleme ve filtreleme.
- **Telegram Node (v1.2):** Sonuçların kullanıcıya ulaştırılması.

## ⚙️ Akış Nasıl Çalışır?
1. **Tetikleyici:** Her sabah 09:00'da sistem uyanır.
2. **Sorgu:** LinkedIn üzerinde `software intern`, `junior developer` ve `yazilim staj` anahtar kelimeleriyle Türkiye lokasyonlu ilanlar aranır.
3. **Ayrıştırma:** Sayfadaki tüm ilanlar bir dizi (Array) haline getirilir.
4. **Zeka Katmanı:** Gemini, bu listeyi tarayıp ilanların 2025/2026 dönemine uygunluğunu ve teknik kalitesini denetler.
5. **Teslimat:** Onaylanan ilanlar şık bir formatta Telegram'a iletilir.

## 🚀 Kurulum ve Kullanım
1. Repoda bulunan `İş Takipçisi.json` dosyasını indirin.
2. n8n arayüzünde "Import from File" diyerek akışı içeri aktarın.
3. İlgili düğümlerde şu bilgileri güncelleyin:
    - **Google Gemini:** Kendi API Anahtarınızı ekleyin.
    - **Telegram:** Bot Token ve `chatId` bilgilerinizi girin.
4. Workflow'u "Active" konuma getirin.

<img width="1860" height="863" alt="Ekran görüntüsü 2025-12-17 200123" src="https://github.com/user-attachments/assets/2252a37a-2d47-4ef1-b26c-d2e333062423" />

![WhatsApp Image 2025-12-17 at 20 26 56](https://github.com/user-attachments/assets/d7b9af61-e192-4ab4-b34c-1cebad7b13e9)



Geliştirici: A. Cansu Yıldırım
