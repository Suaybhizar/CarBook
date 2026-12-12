<div align="center">

# 🚗 CarBook

### Onion Architecture ile geliştirilmiş araç kiralama platformu

ASP.NET Core 8 Web API + MVC arayüz · CQRS · MediatR · JWT · SignalR

![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-12-239120?style=for-the-badge&logo=csharp&logoColor=white)
![EF Core](https://img.shields.io/badge/EF_Core-9-68217A?style=for-the-badge&logo=dotnet&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![SignalR](https://img.shields.io/badge/SignalR-realtime-0078D4?style=for-the-badge&logo=dotnet&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-Auth-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

[Özellikler](#-özellikler) · [Mimari](#-mimari) · [Ekran Görüntüleri](#-ekran-görüntüleri) · [Kurulum](#-kurulum) · [API](#-api-uç-noktaları) · [English](#-english)

</div>

---

## 📌 Proje Hakkında

**CarBook**, kullanıcıların araçları inceleyip lokasyon ve tarihe göre kiralayabildiği, yöneticilerin ise tüm içeriği admin panelinden yönettiği bir araç kiralama web uygulamasıdır.

Proje; iş kurallarını altyapıdan ayıran **Onion Architecture**, okuma ve yazma işlemlerini ayıran **CQRS** ve isteklerin handler'lara yönlendirildiği **Mediator Pattern** ile kurgulanmıştır. Backend bir **REST API** olarak çalışır; MVC arayüzü bu API'yi `HttpClient` ile tüketir.

---

## ✨ Özellikler

| Kullanıcı Tarafı | Admin Paneli |
|---|---|
| 🚘 Araç listeleme, detay ve fiyatlandırma (günlük / haftalık / aylık) | 🛠️ Araç, marka, özellik ve lokasyon yönetimi (CRUD) |
| 📍 Lokasyon ve tarihe göre müsait araç arama | 📊 **16 farklı istatistik** içeren dashboard |
| 📝 Rezervasyon oluşturma | ⚡ **SignalR** ile anlık araç sayısı |
| 💬 Blog, yorum, etiket bulutu ve referanslar | 📰 Blog, yazar, banner, hizmet ve içerik yönetimi |
| 🔐 Kayıt ol / giriş yap (JWT) | 🛡️ Rol bazlı yetkilendirme (`[Authorize(Roles = "Admin")]`) |

<details>
<summary><b>📊 Dashboard istatistikleri</b></summary>

Araç sayısı · Lokasyon sayısı · Yazar sayısı · Blog sayısı · Marka sayısı · Günlük / haftalık / aylık ortalama kiralama fiyatı · Otomatik vites araç sayısı · En çok araca sahip marka · En çok yorum alan blog · 1000 km altındaki araçlar · Benzinli/dizel araçlar · Elektrikli araçlar · En pahalı ve en ucuz araçlar

</details>

---

## 🏗️ Mimari

```mermaid
flowchart LR
    UI["🖥️ CarBook.WebUI<br/>ASP.NET Core MVC"] -- "HTTP / JSON + JWT" --> API["🌐 CarBook.WebApi<br/>Controllers · SignalR Hub"]
    API --> APP["⚙️ CarBook.Application<br/>CQRS · MediatR Handlers · Validators"]
    APP --> DOM["💎 CarBook.Domain<br/>Entities"]
    PER["🗄️ CarBook.Persistance<br/>EF Core · Repositories"] --> APP
    PER --> DB[("SQL Server")]
    UI -.-> DTO["📦 CarBook.Dto"]
```

> Bağımlılıklar **dıştan içe** akar: Domain hiçbir katmana bağımlı değildir, Persistance ise Application'daki arayüzleri uygular.

### Katmanlar

| Katman | Proje | Sorumluluk |
|---|---|---|
| **Core** | `CarBook.Domain` | Entity'ler (Car, Brand, Reservation, RentACar, AppUser, …) |
| **Core** | `CarBook.Application` | CQRS komut/sorguları, MediatR handler'ları, repository arayüzleri, FluentValidation, JWT üretimi |
| **Infrastructure** | `CarBook.Persistance` | `CarBookContext`, EF Core migration'ları, generic ve özel repository'ler |
| **Presentation** | `CarBook.WebApi` | REST controller'lar, JWT doğrulama, Swagger, SignalR `CarHub` |
| **Frontends** | `CarBook.WebUI` | MVC arayüz + `Admin` area, API tüketimi |
| **Frontends** | `CarBook.Dto` | Arayüz ile API arasındaki veri transfer nesneleri |

### Kullanılan Desenler

- **CQRS** — Basit modüller `Features/CQRS` altında elle yazılmış handler'larla, diğerleri `Features/Mediator` altında **MediatR** ile. Böylece iki yaklaşım aynı projede yan yana görülebilir.
- **Mediator Pattern** — Controller'lar iş mantığı içermez; `IMediator.Send(...)` ile isteği ilgili handler'a iletir.
- **Repository Pattern** — `IGenericRepository<T>` ve modüle özel repository arayüzleri; EF Core detayları Application katmanına sızmaz.
- **Onion Architecture & SOLID** — Katmanlar tek sorumluluklu ve test edilebilir şekilde ayrılmıştır.

<details>
<summary><b>📁 Klasör yapısı</b></summary>

```
CarBook.sln
├── Core
│   ├── CarBook.Domain            → Entities
│   └── CarBook.Application       → Features (CQRS / Mediator), Interfaces, Validators, Tools (JWT)
├── Infrastructure
│   └── CarBook.Persistance       → Context, Migrations, Repositories
├── Presentation
│   └── CarBook.WebApi            → Controllers, Hubs (SignalR), Program.cs
└── Frontends
    ├── CarBook.Dto               → DTO'lar
    └── CarBook.WebUI             → MVC Controllers, Views, ViewComponents, Areas/Admin
```

</details>

---

## 🛠️ Teknolojiler

| Alan | Teknolojiler |
|---|---|
| **Backend** | ASP.NET Core 8 Web API, C#, LINQ |
| **Mimari** | Onion Architecture, CQRS, MediatR 12, Repository Pattern |
| **Veri** | Entity Framework Core 9 (Code First), SQL Server |
| **Güvenlik** | JWT Bearer Authentication, rol bazlı yetkilendirme |
| **Doğrulama** | FluentValidation |
| **Gerçek zamanlı** | SignalR |
| **Frontend** | ASP.NET Core MVC, Razor, ViewComponents, Bootstrap, jQuery |
| **Dokümantasyon / Test** | Swagger (Swashbuckle), Postman |

---

## 📸 Ekran Görüntüleri

<div align="center">

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/0183678d-90f6-44de-9cc1-b038f573807d" width="280" alt="CarBook ekran görüntüsü"></td>
    <td><img src="https://github.com/user-attachments/assets/0ec9104d-aae4-4c3f-8720-04f81ccd1072" width="280" alt="CarBook ekran görüntüsü"></td>
    <td><img src="https://github.com/user-attachments/assets/1a9a9cba-b040-4ac2-9789-ac441d50ef6d" width="280" alt="CarBook ekran görüntüsü"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/f645b4e9-808f-4807-837d-bbcabd802b1d" width="280" alt="CarBook ekran görüntüsü"></td>
    <td><img src="https://github.com/user-attachments/assets/062b3cae-1c0d-4dc4-8208-c7ce0cddcf39" width="280" alt="CarBook ekran görüntüsü"></td>
    <td><img src="https://github.com/user-attachments/assets/7b70c155-6b75-4ab0-b901-1ed576c6ffb4" width="280" alt="CarBook ekran görüntüsü"></td>
  </tr>
</table>

</div>

<details>
<summary><b>🖼️ Tüm ekran görüntülerini göster (31)</b></summary>
<br>
<div align="center">

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/2d35f5a4-d807-4bce-b368-446ceaab29bd" width="280" alt="CarBook ekran görüntüsü"></td>
    <td><img src="https://github.com/user-attachments/assets/57374109-d782-4828-a447-dcff3dcba4dd" width="280" alt="CarBook ekran görüntüsü"></td>
    <td><img src="https://github.com/user-attachments/assets/de19b508-185d-45dd-a565-c3720d34ec47" width="280" alt="CarBook ekran görüntüsü"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/186449b7-39bc-4cb3-b002-929e37a811f3" width="280" alt="CarBook ekran görüntüsü"></td>
    <td><img src="https://github.com/user-attachments/assets/7bcecc0d-2525-4f6f-a1c5-c0ace68a4847" width="280" alt="CarBook ekran görüntüsü"></td>
    <td><img src="https://github.com/user-attachments/assets/068c7e55-878e-4d1a-b5e9-6703ea5a5e93" width="280" alt="CarBook ekran görüntüsü"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/94b7cc3e-bfdb-4da2-9a39-153084d50d58" width="280" alt="CarBook ekran görüntüsü"></td>
    <td><img src="https://github.com/user-attachments/assets/a6adbe36-e8f7-415b-9d2f-bc668eea518e" width="280" alt="CarBook ekran görüntüsü"></td>
    <td><img src="https://github.com/user-attachments/assets/7076fa69-dfe6-42f2-ad47-d7e3edbdeb5b" width="280" alt="CarBook ekran görüntüsü"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/f06531e4-b207-4890-a9b3-41450bd1097d" width="280" alt="CarBook ekran görüntüsü"></td>
    <td><img src="https://github.com/user-attachments/assets/5f24a446-1074-4970-9bc6-b73b6db7c883" width="280" alt="CarBook ekran görüntüsü"></td>
    <td><img src="https://github.com/user-attachments/assets/97947abb-6d47-45e5-a271-cd635a46baef" width="280" alt="CarBook ekran görüntüsü"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/9f34c918-01d5-4417-9597-acd8fea4b1ff" width="280" alt="CarBook ekran görüntüsü"></td>
    <td><img src="https://github.com/user-attachments/assets/b79dcdef-8a25-4273-a8b6-19d7fc0f4c8d" width="280" alt="CarBook ekran görüntüsü"></td>
    <td><img src="https://github.com/user-attachments/assets/9dda85e9-8599-40a9-a899-a98844528c9a" width="280" alt="CarBook ekran görüntüsü"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/6286cac2-2a39-4ee6-93ce-c6e5da153173" width="280" alt="CarBook ekran görüntüsü"></td>
    <td><img src="https://github.com/user-attachments/assets/21cf9f78-26b8-4f9d-835b-6c8a36b3e95d" width="280" alt="CarBook ekran görüntüsü"></td>
    <td><img src="https://github.com/user-attachments/assets/3dc1c42b-5d75-4f6c-a361-1b341d18d22e" width="280" alt="CarBook ekran görüntüsü"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/6d394a58-b3c2-44f9-9cc5-ef0def43d0c3" width="280" alt="CarBook ekran görüntüsü"></td>
    <td><img src="https://github.com/user-attachments/assets/f6470889-4f32-4a75-ab12-16fb5beb7bf9" width="280" alt="CarBook ekran görüntüsü"></td>
    <td><img src="https://github.com/user-attachments/assets/74ab5ea5-8215-4a2b-a0ca-d81fe9ccb1dd" width="280" alt="CarBook ekran görüntüsü"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/ac4f0743-806f-440c-85c4-c060da594a99" width="280" alt="CarBook ekran görüntüsü"></td>
    <td><img src="https://github.com/user-attachments/assets/79a75a25-9a91-49ab-80e9-a05464d8d9f3" width="280" alt="CarBook ekran görüntüsü"></td>
    <td><img src="https://github.com/user-attachments/assets/a4497947-5db4-4a38-9960-561314f0bee4" width="280" alt="CarBook ekran görüntüsü"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/a06fdab8-b4e2-42ed-a52d-d9d9beb5cf67" width="280" alt="CarBook ekran görüntüsü"></td>
  </tr>
</table>

</div>
</details>

---

## 🚀 Kurulum

### Gereksinimler

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- SQL Server (Express / LocalDB yeterli)
- Visual Studio 2022 veya JetBrains Rider

### Adımlar

```bash
# 1. Depoyu klonlayın
git clone https://github.com/Suaybhizar/CarBook.git
cd CarBook
```

**2. Bağlantı cümlesini düzenleyin** — `Infrastructure/CarBook.Persistance/Context/CarBookContext.cs`:

```csharp
optionsBuilder.UseSqlServer("Server=.\\SQLEXPRESS;Initial Catalog=CarBookDb;Integrated Security=true;TrustServerCertificate=true");
```

**3. Veritabanını oluşturun** (Package Manager Console, varsayılan proje: `CarBook.Persistance`):

```powershell
Update-Database
```

**4. Çalıştırın** — Solution'a sağ tıklayın → *Configure Startup Projects* → `CarBook.WebApi` ve `CarBook.WebUI` projelerini birlikte başlatın (depodaki `CarBook.slnLaunch` profili bunu hazır sunar).

| Proje | Adres |
|---|---|
| Web API + Swagger | `https://localhost:7136/swagger` |
| Web arayüzü | Visual Studio'nun atadığı port |

---

## 🔌 API Uç Noktaları

Swagger üzerinden tümü incelenebilir. Başlıca kaynaklar:

| Kaynak | Örnek uç noktalar |
|---|---|
| `Cars` | `GET /api/Cars`, `GET /api/Cars/GetCarWithBrand`, `GET /api/Cars/GetLast5CarsWithBrand` |
| `RentACars` | Lokasyon ve müsaitliğe göre kiralanabilir araçlar |
| `Reservations` | `POST /api/Reservations` |
| `Statistics` | `GET /api/Statistics/GetCarCount` ve diğer 15 istatistik |
| `Login` / `Registers` | JWT token üretimi ve kullanıcı kaydı |
| `Blogs`, `Comments`, `TagClouds` | Blog modülü |
| `Brands`, `Locations`, `Pricings`, `Features` | Temel tanımlar |

---

## 🗺️ Yol Haritası

- [ ] Parolaların **hash'lenerek** saklanması (ASP.NET Core Identity / BCrypt)
- [ ] JWT anahtarı ve bağlantı cümlesinin `appsettings.json` / User Secrets'a taşınması
- [ ] Unit ve integration testleri (xUnit)
- [ ] Docker Compose ile tek komutta çalıştırma
- [ ] GitHub Actions ile CI

---

## 🎓 Kaynak

Bu proje, Udemy'deki *Asp.Net Core Api 8.0 Onion Architecture ile BookCar Projesi* eğitimi temel alınarak geliştirilmiştir.

---

## 🇬🇧 English

**CarBook** is a car rental web application built with **ASP.NET Core 8** following **Onion Architecture**. It features a REST API (CQRS + MediatR, Repository Pattern, EF Core, SQL Server, JWT auth, Swagger) consumed by an ASP.NET Core MVC frontend with an admin area, a 16-metric statistics dashboard and real-time updates via **SignalR**.

**Run locally:** clone → set the connection string in `CarBookContext.cs` → `Update-Database` → start `CarBook.WebApi` and `CarBook.WebUI` together.

---

<div align="center">

Geliştiren: **[Şuayb Hızar](https://github.com/Suaybhizar)** · [LinkedIn](https://www.linkedin.com/in/suayb-hizar-430630146/)

⭐ Projeyi faydalı bulduysanız yıldız vermeyi unutmayın!

</div>
