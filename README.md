
## 📊 EnterpriseReportSystem (ASP.NET Core MVC)

An enterprise web application for automated importing, validation, processing, and generation of business reports from external files, built on **ASP.NET Core MVC** and **Entity Framework Core**.

🚧 **Project Status:** Work in Progress — the core layered architecture, database schema, and domain models are implemented; UI finalization, report export, and unit testing are currently underway.

### 🏗 Architecture & Project Structure

The project follows **Layered Architecture** with clear separation of concerns:

*  **Controllers/** — HTTP request handling, routing, and communication with the service layer.
* **Services/** — Business logic, parsing and validation of external input files (InputFiles/), and report generation.
* **Data/ & Migrations/** — ApplicationDbContext, entity configurations (Fluent API), and Code-First migrations for SQL Server.
* **Models/ & ViewModels/** — Domain entities and dedicated ViewModels for secure data transfer to the views.
* **Common/** — Shared constants, validation rules, and helper classes.
* **Views/ & wwwroot/** — Razor views, Bootstrap 5 styling, and client-side assets.

### 🛠 Tech Stack

* **Backend:** C# 12, .NET 8 / ASP.NET Core MVC
* **Database & ORM:** Microsoft SQL Server, Entity Framework Core (Code-First)
* **Frontend:** Razor Views, HTML5, CSS3, Bootstrap 5, JavaScript
* **Tools:** Git, GitHub, Visual Studio 2022

### 🗺 Roadmap

* Build layered architecture (Controllers, Services, Data, ViewModels)
* Design database schema and EF Core migrations
* Implement external file loading and processing module (InputFiles)
* Extended validation and visual error reporting during import
* Summary report generation and export (Excel / PDF)
* Unit and integration test coverage (xUnit / Moq)

### 🚀 Local Setup

1. Clone the repository: ``git clone https://github.com``
2. Update the connection string in`` EnterpriseReportSystem/appsettings.json``, if necessary.
3. Apply the migrations to SQL Server: ``dotnet ef database update``
4. Run the application: ``dotnet run --project EnterpriseReportSystem``
