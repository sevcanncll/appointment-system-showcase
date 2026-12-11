# Randevu Takip Sistemi 📅 | Kurumsal Toplantı Odası & Verimlilik Platformu

[![PHP Version](https://img.shields.io/badge/PHP-8.0%2B-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://php.net)
[![Database](https://img.shields.io/badge/Database-SQLite%20(PDO)-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://sqlite.org)
[![Architecture](https://img.shields.io/badge/Architecture-Pure%20Native%20PHP-0076CE?style=for-the-badge)](https://github.com/sevcanncll)
[![Calendar](https://img.shields.io/badge/Calendar-SMTP%20%26%20.ICS%20Sync-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white)](https://github.com/sevcanncll)
[![Output](https://img.shields.io/badge/Output-Print%20Ready%20PDF%20Reports-FFD700?style=for-the-badge)](https://github.com/sevcanncll)
[![Developer](https://img.shields.io/badge/Architect-Sevcan%20%C3%87il-8B5CF6?style=for-the-badge)](https://github.com/sevcanncll)

> 🔒 *Bu depo projenin tanıtım, mimari özet ve ekran görüntülerini içerir. Kaynak kodları özel (private) depoda barındırılmaktadır.*

---

## 📸 Ekran Görüntüleri & Canlı Görünüm (Screenshots)

<div align="center">
  <h3>📅 1. Akıllı Takvim & Müsaitlik Planlama Arayüzü</h3>
  <img src="screenshots/takvim.png" alt="Randevu Takip Sistemi Takvim Ekranı" width="900" style="border-radius: 12px; box-shadow: 0 10px 30px rgba(0, 118, 206, 0.2);" />
</div>

<br/>

<div align="center">
  <h3>📝 2. Randevu Oluşturma, Yetkili & Katılımcı Yönetimi</h3>
  <img src="screenshots/randevu-kayit.png" alt="Randevu Kayıt ve Yönetim Ekranı" width="900" style="border-radius: 12px; box-shadow: 0 10px 30px rgba(45, 51, 58, 0.2);" />
</div>

<br/>

<div align="center">
  <h3>📊 3. Kurumsal Verimlilik & Baskıya Hazır PDF Raporu</h3>
  <img src="screenshots/raporlar.png" alt="Verimlilik ve PDF Rapor Ekranı" width="900" style="border-radius: 12px; box-shadow: 0 10px 30px rgba(139, 92, 246, 0.2);" />
</div>

---

## 🌟 Proje Vizyonu (Project Vision)

**Randevu Takip Sistemi**, kurumsal toplantı odaları ve demo merkezlerinde yürütülen müşteri, partner ve distribütör ağırlama süreçlerini tek bir merkezden yönetmek üzere tasarlanmış uçtan uca bir planlama ve iş zekâsı platformudur.

Yalnızca boş saat dilimlerini ayıran klasik bir takvim aracının ötesine geçerek; **Outlook/Google Calendar (`.ics`) senkronizasyonu**, **ikram ve katılımcı koordinasyonu**, **toplantı sonrası satış/pipeline sonucu takibi** ve **yönetici düzeyinde PDF verimlilik raporlamasını** sıfır harici bağımlılıkla tek çatıda birleştirir.

---

## 🎯 Kurumsal Uyarlanabilirlik & B2B Kullanım (Enterprise & White-Label)

* 🏢 **Kurumsal Toplantı & Demo Merkezleri:** Çoklu ekip, partner ve müşteri trafiğini çakışmasız ve izlenebilir biçimde yönetir.
* 🗓️ **Otomatik Takvim Senkronizasyonu:** Randevu oluşturma, güncelleme ve iptal anında tüm katılımcılara ve ev sahibi yetkiliye `.ics` takvim davetiyesi (veya iptal bildirimi) gönderir.
* 📈 **Toplantıdan Satışa Ölçümleme:** Gerçekleşen her toplantının olumlu/olumsuz sonucunu, satış hacmini ve para birimini kayıt altına alarak oda kullanım verimliliğini somut KPI'lara dönüştürür.
* 🛡️ **KVKK & Erişim Güvenliği:** Rol bazlı yetkilendirme, KVKK aydınlatma/onay kaydı, CSRF koruması ve korumalı veri dizinleri ile kurumsal güvenlik standartlarına tam uyum sağlar.
* 🎨 **White-Label Mimari:** Farklı kurum ve markaların renk paleti, logo ve kurumsal kimliğine dakikalar içinde uyarlanabilir.

---

## 🚀 Öne Çıkan Özellikler (Key Highlights)

- ⚡ **Sıfır Bağımlılıklı Saf PHP 8 Mimarisi:** Composer veya harici kütüphanelere ihtiyaç duymadan modüler backend, RESTful JSON API ve SQLite (PDO) veri katmanı.
- 🕒 **Akıllı Slot & Kesim Süresi (Cutoff) Motoru:** Hafta içi `09:00 – 17:00` mesai kurallarına göre 1–4 saatlik veya **Tüm Gün** rezervasyonları; çakışma ve son dakika değişiklik engellemesi.
- 🔐 **3 Seviyeli Rol Tabanlı Erişim Kontrolü (RBAC):**
  - **Süper Admin:** Sistem, personel, müşteri/partner hesapları ve tüm raporlar üzerinde tam yetki.
  - **Firma Çalışanı (Staff):** Tüm randevu detaylarını görüntüleme, toplantı sonucu/satış hacmi girme, opsiyonel admin yetkisi ile müşteri tanımlama.
  - **Müşteri / Partner / Distribütör:** KVKK onayı ile randevu oluşturma, kendi takvimini izleme ve kural dahilinde iptal etme.
- ✉️ **Yerleşik Soket Tabanlı SMTP & `.ics` Üreticisi:** Üçüncü parti mail servisi bağımlılığı olmadan doğrudan SSL/TLS SMTP üzerinden takvim davetiyeli bildirimler.
- 🔔 **Otomatik CLI Hatırlatma Otomasyonu (`cron_reminders.php`):** Sonucu girilmemiş geçmiş toplantılar için yetkiliye otomatik hatırlatma e-postası gönderir.
- 🖨️ **Baskıya Hazır PDF Verimlilik Raporları:** Tarih aralığı ve kullanıcı türüne göre filtrelenebilen, tek tıkla PDF olarak kaydedilebilen yönetici raporu.

---

## 🛠️ Teknoloji Yığını (Tech Stack)

| Katman | Teknoloji |
| :--- | :--- |
| **Backend** | PHP 8.x (Pure Native, modüler API mimarisi) |
| **Veritabanı** | SQLite (`pdo_sqlite`, prepared statements & otomatik şema) |
| **Frontend** | Vanilla JavaScript (ES6+), HTML5, CSS3 |
| **Bildirim & Takvim** | Soket tabanlı SMTP istemcisi & iCalendar (`.ics`) |
| **Güvenlik** | CSRF Token, `password_hash`, `HttpOnly` / `SameSite=Lax` oturumlar |

---

## 👩‍💻 Geliştirici & Sistem Mimarı (Author)

* **Sevcan Çil** — [GitHub](https://github.com/sevcanncll) · [LinkedIn](https://www.linkedin.com/in/sevcancil/)
* **Lisans:** MIT License