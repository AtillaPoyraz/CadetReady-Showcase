<div align="center">

<img src="assets/cadetready-app-icon.png" alt="CadetReady uygulama logosu" width="180" />

# CadetReady

### Cadet pilot adayları için hazırlık uygulaması

[![App Store](https://img.shields.io/badge/App%20Store-%C4%B0ndir-0A66C2?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/tr/app/cadetready/id6775958771)
![Platform](https://img.shields.io/badge/Platform-iPhone-152238?style=for-the-badge&logo=apple&logoColor=white)
![Durum](https://img.shields.io/badge/Durum-Yay%C4%B1nda-16845B?style=for-the-badge)

[English](README.md) · [Türkçe](README.tr.md) · [Gizlilik politikası](https://github.com/AtillaPoyraz/cadet-ready-legal/blob/main/privacy-policy.html)

</div>

## Proje hakkında

CadetReady, cadet pilot alım süreçlerine hazırlanan adayların dil pratiğini, mülakat çalışmalarını, bilişsel egzersizlerini ve başvuru hazırlıklarını tek bir uygulamada düzenleyebilmesi için geliştirilmiş bağımsız bir iPhone uygulamasıdır. Proje kendi havacılık kariyeri hazırlık deneyimlerimden doğmuştur.

## Özellikler

- Ses kaydı, transkripsiyon ve yapay zekâ destekli konuşma geri bildirimi.
- Motivasyon, ekip kaynak yönetimi (Crew Resource Management — CRM) ve benzeri mülakat konularında pratik.
- Dikkat, hafıza, reaksiyon ve uzamsal takip egzersizleri.
- Hedef havayoluna göre soru koleksiyonları ve kişiselleştirilmiş hazırlık.
- Başvuru adımları ve belge kontrol listeleri.

## Teknik yaklaşım

Aşağıdaki işlevsel mimari, uygulamanın genel bileşenlerini gösterir; kaynak kod veya dağıtım altyapısı diyagramı değildir.

```mermaid
flowchart TD
    A["iPhone uygulaması"] --> B["Hazırlık modülleri"]
    A --> C["Başvuru takibi"]
    B --> D["Ses kaydı ve transkripsiyon"]
    B --> E["Bilişsel egzersizler"]
    B <--> F["Supabase soru içeriği"]
    D --> G["Yapay zekâ analiz hizmeti"]
    B --> G
    G --> H["Puanlar ve gelişime yönelik geri bildirim"]
    C --> I["Yerel hazırlık verileri"]
    E --> I
    A --> J["Apple uygulama içi satın alma"]
```

| Bileşen | İşlev |
| --- | --- |
| iOS uygulaması | Hazırlık modülleri ve ilerleme takibi |
| Konuşma tanıma | Sesli yanıtların metne dönüştürülmesi |
| Supabase | Uzaktan soru içeriği ve backend işlevleri |
| Yapay zekâ analizi | Yanıtlara yönelik çalışma geri bildirimi |
| Yerel veri depolama | Hazırlık geçmişi, tercihler ve egzersiz sonuçları |
| Apple satın alma altyapısı | İsteğe bağlı Pro özellikleri |

## Ürün tasarım kararları

- **Öğrenme odaklı geri bildirim:** Analizler hazırlığa destek olur; işe alım veya uçuşa uygunluk kararı vermez.
- **Modüler hazırlık:** Dil, mülakat, bilişsel egzersiz ve planlama tek uygulama içinde ayrı etkinliklerdir.
- **Uzaktan içerik:** Soru koleksiyonları her içerik değişikliğinde yeni App Store sürümü gerektirmeden güncellenebilir.
- **Gizlilik farkındalığı:** Ses tanıma, yapay zekâ analizi ve hizmet sağlayıcıları yayımlanan gizlilik politikasında açıklanır.

## Yayın durumu

CadetReady, [App Store'da](https://apps.apple.com/tr/app/cadetready/id6775958771) ücretsiz indirilebilir ve uygulama içi satın almalar sunar. Resmî bir havayolu değerlendirmesi, havacılık yeterlilik belgesi veya işe alım garantisi değildir.

## Repository hakkında

Bu repository yalnızca ürün tanıtımı ve genel teknik değerlendirme amacıyla oluşturulmuştur. Uygulamanın kaynak kodları, özel soru bankası ve backend yapılandırması paylaşılmaz.

Geliştirici: [Atilla Poyraz](https://github.com/AtillaPoyraz)

[LinkedIn](https://linkedin.com/in/atilla-poyraz-864406145/) · [Gizlilik politikası](https://github.com/AtillaPoyraz/cadet-ready-legal/blob/main/privacy-policy.html)
