# ERP İş Zekâsı İhtiyaç Analizi

**MIS 458 ERP Uygulamaları – Dönem Projesi · Ankara Bilim Üniversitesi · Mayıs 2026**

Elektrik-elektronik ve telekomünikasyon alanında faaliyet gösteren bir mühendislik firmasının ERP sistemi (CANIAS ERP) için iş zekâsı (BI) ve analitik ihtiyaç analizi. Firma yetkilisiyle yapılan görüşmeye dayanır. Firma ve kişi bilgileri gizlilik nedeniyle paylaşılmamıştır.

## Yöntem
- Firma yetkilisiyle yarı yapılandırılmış görüşme
- Mevcut raporlama altyapısının ve iş önceliklerinin incelenmesi
- Kısıtların belirlenmesi ve önerilerin bu kısıtlara göre şekillendirilmesi

## Mevcut durum
- Firma yalnızca CANIAS ERP'nin temel raporlama araçlarını ve basit bir SQL altyapısını kullanıyor.
- Sistem geçmiş finansal raporlar, stok seviyeleri ve basit uyarılar gibi standart bilgiler sunuyor.
- Gelecek trendlerini tahmin eden ya da detaylı görselleştirme sunan gelişmiş bir BI aracı yok.

## Temel kısıt
Firma **bulut sistemleri kullanmıyor**; tüm sistemler kendi sunucularında (on-premises) çalışıyor. Bu nedenle bulut tabanlı BI çözümleri kapsam dışı bırakıldı.

## Tespit edilen ihtiyaçlar
| İhtiyaç | Gerekçe |
|---|---|
| Yerel sunucuda çalışan BI görselleştirme aracı (ör. Power BI Report Server) | Yöneticilerin mühendislik verilerini bulut kullanmadan grafiklerle izleyebilmesi |
| Sistem performans analitiği | ERP sunucularındaki yüksek CPU/RAM kullanımının yavaşlamadan önce tespit edilmesi |
| Proje maliyet analitiği | Uzun soluklu mühendislik projelerinde İK, malzeme ve operasyon verilerini birleştirerek maliyet kayıplarının önlenmesi |

## Modül bazlı öneriler
| ERP modülü | Önerilen analitik | Amaç |
|---|---|---|
| Stok ve Depo Yönetimi | Malzeme ihtiyacı tahmini | Proje sırasında kablo ve parça eksikliğini önlemek |
| Bakım ve Servis Yönetimi | Arıza öngörüsü | Telekomünikasyon ekipmanlarını arızalanmadan önce bakıma almak |
| Finans ve Muhasebe | Nakit akışı tahmini | Yüksek malzeme maliyetli projelerde nakit sıkışıklığını önceden görmek |
| İnsan Kaynakları ve Kapasite Planlama | İş yükü ve kapasite analizi | Mühendislerin iş yükünü dengeleyip projeleri zamanında bitirmek |

## Kazanımlar
Paydaş görüşmesi, mevcut durum analizi, kısıt yönetimi, ihtiyaç önceliklendirme ve ERP modüllerine yönelik çözüm önerisi geliştirme.
