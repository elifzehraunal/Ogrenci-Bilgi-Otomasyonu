# Öğrenci Bilgi Otomasyonu

Okullar için öğrenci, öğretmen, ders ve not yönetimini tek bir yerde toplayan C# masaüstü uygulaması.
Veriler SQL Server'da tutulur, arayüz DevExpress bileşenleriyle hazırlanmıştır.

## 🧩 Özellikler

- Rol tabanlı kullanıcı girişi (yönetici, öğretmen, öğrenci)
- Öğrenci, öğretmen, sınıf ve ders kayıtlarının yönetimi
- Not girişi ve ortalama hesaplama (2 yazılı + 2 sözlü)
- Ders programı görüntüleme
- Öğretmen çakışmalarını gözeterek haftalık ders programını otomatik oluşturma (5 gün × 5 ders saati)

## 🛠 Kullanılan Teknolojiler

- C#, .NET Framework 4.7.2, Windows Forms
- DevExpress 24.1 (XtraEditors, XtraGrid, XtraBars)
- SQL Server (ADO.NET, `System.Data.SqlClient`)

## 📂 Proje Yapısı

Proje katmanlı mimariyle yazılmıştır:

```
Ogrenci_Bilgi_Otomasyonu
├── Entity/       → Veri sınıfları (Ogrenci, Ogretmen, Ders, Not, Sinif…)
├── DataAccess/   → SQL Server erişimi (…Dal sınıfları, SqlBaglantisi)
├── Business/     → İş kuralları (…Manager sınıfları, DersProgramiOlusturucu)
└── UI/           → Formlar ve kullanıcı kontrolleri (FrmGiris, FrmAnaModul, Uc…)
```

## 🚀 Çalıştırma

1. Repoyu klonlayın ve `Ogrenci-Bilgi-Otomasyonu.sln` dosyasını Visual Studio ile açın.
2. Bilgisayarınızda DevExpress 24.1 kurulu olmalıdır.
3. Yerel SQL Server'da `DB_OgrenciBilgiOtomasyonu` adlı veritabanını oluşturun. Bağlantı Windows kimlik doğrulamasıyla yapılır (`DataAccess/SqlBaglantisi.cs`).
4. Projeyi derleyip çalıştırın.
