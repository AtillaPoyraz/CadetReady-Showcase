<div align="center">

<img src="assets/cadetready-app-icon.png" alt="CadetReady uygulama logosu" width="180" />

# CadetReady

### Cadet pilot adayları için hazırlık uygulaması

[![App Store](https://img.shields.io/badge/App%20Store-%C4%B0ndir-0A66C2?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/tr/app/cadetready/id6775958771)
![Platform](https://img.shields.io/badge/Platform-iPhone-152238?style=for-the-badge&logo=apple&logoColor=white)
![Durum](https://img.shields.io/badge/Durum-Yay%C4%B1nda-16845B?style=for-the-badge)

[English](README.md) · [Türkçe](README.tr.md) · [Geliştirme günlüğü](DEVLOG.tr.md) · [Gizlilik politikası](https://github.com/AtillaPoyraz/cadet-ready-legal/blob/main/privacy-policy.html)

</div>

## Proje hakkında

CadetReady, cadet pilot adayları için bağımsız olarak geliştirdiğim yerel bir iPhone uygulamasıdır. İngilizce konuşma pratiğini, mülakat hazırlığını, bilişsel beceri egzersizlerini, teknik havacılık konularını ve başvuru takibini yapılandırılmış bir hazırlık deneyiminde birleştirir.

Proje kendi havacılık kariyeri hazırlık sürecimden doğdu. Amaç birbirinden kopuk testler sunmak yerine adayın hedef havayolunu, günlük çalışma hedeflerini, deneme geçmişini ve başvuru adımlarını birbirine bağlamaktır.

> CadetReady App Store'da yayındadır. Bu showcase, güncel geliştirme sürümünü (31 Aralık 2026) de belgeler; anlatılan yeni özelliklerin tümü henüz mağaza sürümünde bulunmayabilir.

## Hazırlık deneyimi

| Modül | Adayın yapabilecekleri |
| --- | --- |
| Konuşma | İngilizce sesli yanıt kaydetme, transkripsiyonu inceleme, yapay zekâ destekli çalışma geri bildirimi ve gelişim önerileri alma. |
| Mülakat | Motivasyon, ekip çalışması ve Crew Resource Management (CRM — Ekip Kaynak Yönetimi) konularında hedef havayoluna yönelik soru koleksiyonlarıyla pratik yapma ve geçmiş denemeleri inceleme. |
| Teknik öğrenme | Havacılık kavramlarını çalışma, bilgi testleriyle pekiştirme, açıklama hazırlama ve İngilizce sesli anlatım pratiği. |
| Bilişsel antrenman | Beş etkileşimli beceri egzersiziyle pratik yapma ve kişisel denemeleri takip etme. |
| Günlük hazırlık | Hedef havayolu ve çalışma tercihi seçme, günlük görevleri tamamlama, isteğe bağlı hatırlatıcılar. |
| Başvuru | Hazırlık aşamalarını, belge kontrol listelerini ve ilerlemeyi takip etme. |

## Geliştirme odağı — Psikoteknik Hazırlık Merkezi

Güncel geliştirme sürümünde bilişsel antrenman alanına eğitsel bir rehber kütüphanesi eklendi. THY, Pegasus, SunExpress, AJet ve genel hazırlık olmak üzere beş hazırlık rotası bulunuyor. Arama ve filtreleme destekleniyor; seçilen hedef havayolu öncelik kazanıyor ve ilgili konulardan mevcut egzersizlere geçilebiliyor.

| Etkileşimli egzersiz | Çalışılan beceri |
| --- | --- |
| Cube Tracking | Uzamsal dönüşleri ve işaretin hareketini zihinsel olarak takip etme. |
| Memory Grid | Görsel ızgaradaki konumları hatırlama ve yeniden bulma. |
| Mental Arithmetic | Kısa egzersizlerle zihinden matematik pratiği. |
| Reaction Test | Zamanlı görsel uyaranlara tepki verme. |
| Attention Grid | Izgarada hedef öğeleri arama ve belirleme. |

Rehber konuları açıklamalar, çalışma stratejileri, sık yapılan hatalar, mini çalışmalar ve kişisel ilerleme ölçütleri içerebilir. Çoklu görev, kişilik ve simülatör hazırlığına ilişkin üç ek konu **eğitsel içeriktir**; etkileşimli değerlendirme değildir. Mevcut beş egzersiz motoru ve kaydedilmiş sonuçlar korunmaktadır.

Güncel geliştirme tasarımında rehberler ve Cube Tracking ücretsizdir; diğer dört egzersiz mevcut Pro erişim sistemiyle çalışır. Rehberler gerçek havayolu sınavlarını taklit ettiğini iddia etmeden adayları resmî kariyer bilgilerine yönlendirir.

## Mühendislik mimarisi

Aşağıdaki diyagram uygulamanın gerçek yerel mimarisinin genel görünümüdür. Özel kaynak kodu, soru içeriği, servis adresleri ve erişim anahtarları paylaşılmaz.

```mermaid
flowchart TD
    A["SwiftUI · başlangıç ve ana gezinme"] --> B["Ana sayfa ve günlük görevler"]
    A --> C["Konuşma ve mülakat"]
    A --> D["Beceri ve psikoteknik rehberleri"]
    A --> E["Teknik öğrenme"]
    A --> F["Başvuru ve profil"]
    C --> G["AVFoundation / Apple Speech"]
    G --> H["Transkripsiyon"]
    H --> I["Yapay zekâ izni ve analiz hizmeti"]
    I --> J["Doğrulanmış çalışma geri bildirimi"]
    C <--> K["Supabase soru içeriği"]
    K --> L["Yerel soru önbelleği"]
    D --> M["Bağımsız egzersiz motorları"]
    B --> N["SwiftData · yerel ilerleme"]
    J --> N
    M --> N
    F --> N
    E --> O["Yerel teknik öğrenme ilerlemesi"]
    A --> P["StoreKit · isteğe bağlı Pro erişim"]
    B --> Q["UserNotifications · hatırlatıcılar"]
```

| Mühendislik katmanı | Uygulama yaklaşımı |
| --- | --- |
| Yerel arayüz | Swift ve SwiftUI; dört ana ürün alanı ve ayrı antrenman rotaları. |
| Veri kalıcılığı | Kullanıcı profili, günlük görevler, konuşma/mülakat denemeleri, beceri sonuçları, belge listeleri ve süreç adımları için SwiftData; yerel tercihler ve teknik test ilerlemesi. |
| Soru içeriği | Supabase üzerinden soru teslimi, yerel önbellek ve iptal edilebilir veri istekleri. |
| Konuşma iş akışı | AVFoundation ses kaydı, Apple Speech transkripsiyonu, kullanıcı onaylı yapay zekâ analizi, tip kontrollü yanıtlar ve yanıt doğrulama. |
| Bilişsel motorlar | Dikkat, hafıza, hesaplama, reaksiyon ve uzamsal takip için ayrı egzersiz durumları ve skor mantığı. |
| Ürün erişimi | StoreKit satın alma, geri yükleme, üyelik kontrolü ve ücretsiz kullanım kotası yönetimi. |
| Hatırlatıcılar | Düzenli çalışma alışkanlığını destekleyen isteğe bağlı yerel bildirimler. |

### Veri ve geri bildirim akışı

```mermaid
flowchart LR
    A["Pratik sorusu"] --> B["Ses kaydı ve transkripsiyon"]
    B --> C["İnceleme / kullanıcı onayı"]
    C --> D["Yapay zekâ destekli analiz"]
    D --> E["Yanıt doğrulama"]
    E --> F["Geri bildirim ve gelişim önerisi"]
    F --> G["Yerel deneme geçmişi"]
    G --> A
```

Geri bildirim iş akışı öğrenmeyi desteklemek için tasarlanmıştır; işe alım kararı veya profesyonel havacılık değerlendirmesi değildir. Yapay zekâ teknik konularda hata yapabilir; önemli bilgiler yetkin kaynaklardan doğrulanmalıdır.

## Mühendislik kalitesi ve ürün kararları

- **Modüler yapı:** Öğrenme içeriği, yerel arayüz, veri kalıcılığı, uzak hizmetler ve egzersiz motorları ayrı sorumluluklara sahiptir.
- **Mevcut ilerlemeyi koruma:** Psikoteknik rehber kütüphanesi kaydedilmiş egzersiz sonuçlarından ayrıdır; yeni rehber deneyimi yeni bir skor şeması gerektirmez.
- **Dayanıklı soru teslimi:** Uygun soru koleksiyonları önbelleğe alınır ve hedef değiştiğinde eski isteklerin sonuçlarının uygulanması önlenir.
- **Gizlilik ve onay:** Yapay zekâ analizi öncesinde kullanıcı onayı sunulur; yayımlanan gizlilik politikasına bağlantı sağlanır.
- **Doğrulama:** Geliştirme kaynakları analiz yanıtlarının doğrulanması, ücretsiz kullanım yenileme davranışı ve psikoteknik rehber kapsamı/erişim kuralları için bağımsız test kontrolleri içerir. Bunlar belgelenmiş kontrollerdir; sürekli entegrasyon veya kapsamlı cihaz testi iddiası değildir.

## Güncel geliştirme yönü

- **Yayında:** App Store üzerinden dağıtılan iPhone uygulaması.
- **Geliştirme sürümü:** Psikoteknik Hazırlık Merkezi, aranabilir eğitsel rehberler ve mevcut egzersizlere bağlantılar.
- **Planlanan:** Kendine ait sonuç modeli ve doğrulaması olan özgün, etkileşimli çoklu görev egzersizi. Belgelenen mevcut sprintte henüz uygulanmamıştır.

## Teknoloji altyapısı

![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white) ![SwiftUI](https://img.shields.io/badge/SwiftUI-007AFF?style=flat-square&logo=swift&logoColor=white) ![SwiftData](https://img.shields.io/badge/SwiftData-147EFB?style=flat-square&logo=apple&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white) ![StoreKit](https://img.shields.io/badge/StoreKit-152238?style=flat-square&logo=apple&logoColor=white) ![Apple Speech](https://img.shields.io/badge/Apple%20Speech-152238?style=flat-square&logo=apple&logoColor=white)

## Yayın durumu ve sınırlılıklar

CadetReady, [App Store'da](https://apps.apple.com/tr/app/cadetready/id6775958771) ücretsiz indirilebilir ve isteğe bağlı uygulama içi satın almalar sunar.

Uygulama havayollarından ve değerlendirme sağlayıcılarından bağımsızdır. Rehberler ve egzersizler resmî işe alım testleri veya bunların kopyası değildir; uçuşa uygunluğu göstermez ve işe alım başarısını garanti etmez. Adaylar güncel resmî ilanları ve kendilerine gelen davetleri öncelikli kabul etmelidir.

## Repository hakkında

Bu açık showcase, ürünün yaklaşımını ve mühendislik mimarisini belgeler. Uygulamanın kaynak kodları, özel soru içeriği ve backend yapılandırması ayrı özel geliştirme kaynaklarında tutulur.

Geliştirici: [Atilla Poyraz](https://github.com/AtillaPoyraz) — Bilgisayar Mühendisi, bağımsız yazılım geliştirici ve yüksek lisans öğrencisi.

[LinkedIn](https://linkedin.com/in/atilla-poyraz-864406145/) · [App Store](https://apps.apple.com/tr/app/cadetready/id6775958771) · [Gizlilik politikası](https://github.com/AtillaPoyraz/cadet-ready-legal/blob/main/privacy-policy.html)
