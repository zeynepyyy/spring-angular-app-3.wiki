🏦 Banka Uygulaması Proje Dokümantasyonu
📋 Proje Genel Bakış
Bu proje, müşteri hesaplarını, finansal işlemleri ve bankacılık hizmetlerini yönetmek için tasarlanmış kapsamlı bir bankacılık uygulamasıdır. Sistem, Spring Boot ile oluşturulmuş güçlü bir backend ve Angular kullanılarak geliştirilmiş dinamik bir frontend'den oluşmaktadır.

Sistem, kullanıcıların para transferi, fatura ödeme, döviz alım-satım ve kredi yönetimi gibi çeşitli bankacılık işlemlerini güvenli ve kullanıcı dostu bir arayüz üzerinden gerçekleştirmelerine olanak tanır.

🛠 Teknoloji Yığını
Backend
Dil: Java
Framework: Spring Boot
Derleme Aracı: Maven
Veritabanı: (Varsayılan: MySQL/PostgreSQL, JPA varlıklarına dayanarak)
Temel Bağımlılıklar: Spring Web, Spring Data JPA, Lombok
Frontend
Framework: Angular
Dil: TypeScript
Stil: CSS / SCSS
Paket Yöneticisi: NPM
🏗 Mimari
Uygulama, standart bir istemci-sunucu (client-server) mimarisini takip eder:

REST API: Backend, tüm veri işlemleri için RESTful uç noktaları (endpoint) sunar.
SPA (Tek Sayfa Uygulaması): Frontend, kesintisiz bir kullanıcı deneyimi sağlamak için bu API'leri kullanır.
✨ Özellikler
🔐 Kullanıcı ve Güvenlik
Kimlik Doğrulama: Güvenli giriş sistemi.
Profil Yönetimi: Kullanıcı bilgilerini ve ayarlarını yönetme.
Bildirimler: İşlemler ve sistem uyarıları için gerçek zamanlı güncellemeler.
💸 Finansal Hizmetler
Hesap Yönetimi: Hesap bakiyelerini, türlerini ve geçmişini görüntüleme.
Para Transferleri: Hesaplar arasında veya diğer kullanıcılara para transferi.
Döviz İşlemleri: Gerçek zamanlı veya planlanmış döviz alım-satım hizmetleri.
Fatura Ödemeleri: Fatura ödeme ve ödeme geçmişini takip etme arayüzü.
Krediler: Kredi başvurusu yapma ve kredi durumunu görüntüleme.
QR İşlemleri: QR kodları ile hızlı ödeme.
📊 Analiz ve Gösterge Paneli (Dashboard)
Dashboard: Finansal durumun genel görünümü için merkezi paneli.
Finansal Analiz: Harcama ve gelirlerin görsel dökümü.
🚀 Kurulum ve Başlangıç
Backend Kurulumu
Gereksinimler: JDK 17+ ve Maven'in yüklü olduğundan emin olun.
Depoyu Klonlayın:
bash
git clone <backend-repo-url>
cd customerapp
Yapılandırma: application.properties dosyasını veritabanı bilgilerinizle güncelleyin.
Derleme ve Çalıştırma:
bash
mvn clean install
mvn spring-boot:run
Sunucu genellikle http://localhost:8080 adresinde çalışır.
Frontend Kurulumu
Gereksinimler: Node.js ve Angular CLI'nın yüklü olduğundan emin olun.
Depoyu Klonlayın:
bash
git clone <frontend-repo-url>
cd bank-frontend
Bağımlılıkları Yükleyin:
bash
npm install
Geliştirme Sunucusunu Çalıştırın:
bash
ng serve
Uygulamayı görüntülemek için http://localhost:4200 adresine gidin.
📡 API Uç Noktaları (Özet)
Controller yapısına dayanarak:

/api/customers - Müşteri yönetimi
/api/accounts - Hesap işlemleri
/api/bills - Fatura ödeme hizmetleri
/api/exchange - Döviz kurları ve işlemleri
/api/loans - Kredi işlemleri
/api/notifications - Kullanıcı bildirimleri
📂 Proje Yapısı
Backend (src/main/java/com/zeynep/customerapp)
controller/ - API uç noktalarını tanımlayan REST Controller'lar.
model/ - Veritabanı tablolarıyla eşleşen JPA Varlıkları (Account, Bill, Customer, vb.).
repository/ - Veri erişim katmanı arayüzleri.
service/ - İş mantığı (Business logic) uygulamaları.
dto/ - Veri Transfer Nesneleri (Data Transfer Objects).
Frontend (src/app)
components/ - Kullanıcı Arayüzü Bileşenleri (dashboard, transfer, login, vb.).
services/ - API iletişimi için HTTP servisleri.
models/ - Backend varlıklarıyla eşleşen TypeScript arayüzleri.
