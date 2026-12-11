# Randevu Takip Sistemi — noname

**noname** Demo Center ve müşteri ağırlama süreçleri için geliştirilmiş; rol tabanlı takvim planlama, otomatik Outlook/`.ics` takvim davetiyeleri, toplantı sonucu/satış takibi ve kurumsal verimlilik raporlaması sunan uçtan uca web uygulaması.

> *Bu depo projenin tanıtım ve mimari özetini içerir. Kaynak kodları özel (private) depoda barındırılmaktadır.*

---

## Projenin Amacı

Kurumsal demo merkezlerinde yapılan müşteri, partner ve distribütör toplantılarının tek bir merkezden çakışmasız şekilde planlanmasını sağlamak; ikram, katılımcı ve ev sahibi yetkili koordinasyonunu otomatikleştirmek ve toplantı sonrası satış/pipeline verimliliğini ölçülebilir hale getirmektir.

---

## Öne Çıkan Özellikler

### 1. Akıllı Takvim ve Slot Planlama
- Hafta içi (`Pazartesi – Cuma`, `09:00 – 17:00`) mesai saatlerine göre dinamik slot yönetimi.
- 1–4 saatlik esnek toplantılar veya **Tüm Gün** rezervasyon desteği.
- Otomatik çakışma engelleme ve son dakika değişiklikleri için kesim süresi (cutoff) kontrolü.

### 2. Rol Tabanlı Erişim Kontrolü (RBAC)
- **Süper Admin:** Sistem geneli yönetim, ekip ve müşteri/partner hesaplarının yönetimi, tüm rapor ve istatistiklere tam erişim.
- **noname Çalışanı (Staff):** Tüm randevu detaylarını görüntüleme, toplantı sonucu ve satış hacmi girme, opsiyonel admin yetkisi ile müşteri hesabı tanımlama.
- **Müşteri / Partner / Distribütör:** KVKK onayı ile randevu talebi oluşturma, kendi randevularını takip etme ve süre sınırı dahilinde iptal etme.

### 3. Otomatik E-posta ve `.ics` Takvim Davetiyeleri
- Randevu oluşturma, güncelleme ve iptal durumlarında ilgili katılımcılara ve yetkiliye otomatik SMTP e-posta gönderimi.
- Outlook ve Google Calendar ile uyumlu `.ics` takvim eki (oluşturma ve iptal senkronizasyonu).

### 4. Toplantı Sonucu & Satış Hacmi Takibi
- Gerçekleşen toplantılar için **Olumlu / Olumsuz** sonuç girişi, satış hacmi ve para birimi takibi.
- Sonucu girilmemiş geçmiş toplantılar için CLI tabanlı otomatik hatırlatma mekanizması.

### 5. Kurumsal Raporlama ve PDF Dışa Aktarım
- Tarih aralığı ve kullanıcı türüne göre filtrelenebilir KPI kartları (toplam randevu, gerçekleşen toplantı, olumlu/olumsuz oranı, satış hacmi).
- Tek tıkla yazdırılabilir ve **PDF olarak kaydedilebilir** yönetici raporu.

---

## Teknoloji Yığını

| Katman | Teknoloji |
| :--- | :--- |
| **Backend** | PHP 8.x (Sıfır harici bağımlılık, modüler yapı) |
| **Veritabanı** | SQLite (PDO ile prepared statements) |
| **Frontend** | Vanilla JavaScript (ES6+), HTML5, Modern CSS3 |
| **Bildirimler** | Soket tabanlı SMTP istemcisi & iCalendar (`.ics`) |
| **Güvenlik** | CSRF koruması, `password_hash`, `HttpOnly` oturumlar, KVKK onay kaydı |

---

## Ekran Görüntüleri

<!-- Public repoya ekran görüntüsü eklemek isterseniz aşağıdaki alanları kullanabilirsiniz -->
> *Ekran görüntüleri yakında eklenecektir.*
<!--
![Giriş Ekranı](screenshots/login.png)
![Takvim ve Randevu Yönetimi](screenshots/calendar.png)
![Verimlilik Raporu](screenshots/report.png)
-->

---

## İletişim

Proje hakkında detaylı bilgi veya demo talebi için iletişime geçebilirsiniz.
