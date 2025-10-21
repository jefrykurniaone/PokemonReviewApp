# Pokemon Review App

An ASP.NET Core Web API for managing Pokemon data, reviews, owners, and categories using Entity Framework Core and SQL Server.

> **⚠️ Note:** This project is created for **learning and educational purposes**. It demonstrates best practices in building RESTful APIs with ASP.NET Core, Entity Framework Core, and implementing common design patterns.

## 📋 Description

Pokemon Review App is a RESTful API built with ASP.NET Core 6.0 that provides comprehensive functionality for:
- Pokemon data management
- Pokemon reviews and ratings
- Pokemon owner management
- Pokemon categorization
- Reviewer management
- Country data management

This project serves as a **learning resource** for developers who want to understand:
- Building RESTful APIs with ASP.NET Core
- Implementing Repository Pattern
- Using Entity Framework Core with SQL Server
- Working with AutoMapper for object mapping
- Implementing ASP.NET Core Identity
- Database migrations and seeding
- API documentation with Swagger

## 🚀 Technologies Used

- **.NET 6.0** - Core framework
- **ASP.NET Core Web API** - For building RESTful API
- **Entity Framework Core 6.0** - ORM for database access
- **SQL Server** - Database
- **AutoMapper 12.0.1** - Object-to-object mapping
- **ASP.NET Core Identity** - Authentication and authorization
- **Swagger/Swashbuckle** - API documentation
- **Repository Pattern** - Design pattern for data access

## 📁 Project Structure

```
PokemonReviewApp/
├── Controllers/   # API Controllers
│   ├── PokemonController.cs
│   ├── CategoryController.cs
│   ├── CountryController.cs
│   ├── OwnerController.cs
│   ├── ReviewController.cs
│   └── ReviewerController.cs
├── Data/         # Database Context
│   └── DataContext.cs
├── Dto/         # Data Transfer Objects
│   ├── PokemonDto.cs
│   ├── CategoryDto.cs
│   ├── CountryDto.cs
│   ├── OwnerDto.cs
│   ├── ReviewDto.cs
│   └── ReviewerDto.cs
├── Interfaces/        # Repository Interfaces
├── Models/    # Entity Models
│   ├── Pokemon.cs
│   ├── Category.cs
│   ├── Country.cs
│   ├── Owner.cs
│   ├── Review.cs
│   ├── Reviewer.cs
│   ├── PokemonCategory.cs
│   └── PokemonOwner.cs
├── Repository/        # Repository Implementations
├── Migrations/      # EF Core Migrations
├── Helper/         # Helper Classes
│   └── MappingProfiles.cs
├── Seed.cs         # Data Seeding
└── Program.cs      # Application Entry Point
```

## ⚙️ Prerequisites

- [.NET 6.0 SDK](https://dotnet.microsoft.com/download/dotnet/6.0)
- [SQL Server](https://www.microsoft.com/sql-server/sql-server-downloads) (LocalDB, Express, or full version)
- [Visual Studio 2022](https://visualstudio.microsoft.com/) or [Visual Studio Code](https://code.visualstudio.com/)

## 🔧 Installation and Setup

### 1. Clone Repository

```bash
git clone https://github.com/jefrykurniaone/PokemonReviewApp.git
cd PokemonReviewApp
```

### 2. Configure Connection String

Edit `appsettings.json` file and adjust the SQL Server connection string:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=PokemonReviewApp;Trusted_Connection=True;MultipleActiveResultSets=true"
  }
}
```

### 3. Restore Dependencies

Open **Package Manager Console** in Visual Studio (`Tools` > `NuGet Package Manager` > `Package Manager Console`) and run:

```powershell
dotnet restore
```

Or use Visual Studio's built-in restore by right-clicking the solution and selecting **Restore NuGet Packages**.

### 4. Run Database Migration

In **Package Manager Console**, run:

```powershell
Update-Database
```

Or using dotnet CLI in terminal:

```bash
dotnet ef database update
```

### 5. (Optional) Seed Data

To populate the database with sample data, run in terminal or command prompt:

```bash
dotnet run seeddata
```

Or run the application with arguments in Visual Studio:
1. Right-click project > **Properties**
2. Go to **Debug** > **General** > **Open debug launch profiles UI**
3. Add `seeddata` to **Command line arguments**
4. Press **F5** to run

### 6. Run Application

Press **F5** in Visual Studio to run with debugging, or **Ctrl+F5** to run without debugging.

Or using terminal:

```bash
dotnet run
```

The API will run at:
- HTTPS: `https://localhost:5001`
- HTTP: `http://localhost:5000`

## 📖 API Documentation

After running the application, access Swagger UI for interactive API documentation at:

```
https://localhost:5001/swagger
```

## 🔌 API Endpoints

### Pokemon
- `GET /api/Pokemon` - Get all Pokemon
- `GET /api/Pokemon/{id}` - Get Pokemon by ID
- `POST /api/Pokemon` - Create new Pokemon
- `PUT /api/Pokemon/{id}` - Update Pokemon
- `DELETE /api/Pokemon/{id}` - Delete Pokemon

### Category
- `GET /api/Category` - Get all categories
- `GET /api/Category/{id}` - Get category by ID
- `POST /api/Category` - Create new category
- `PUT /api/Category/{id}` - Update category
- `DELETE /api/Category/{id}` - Delete category

### Country
- `GET /api/Country` - Get all countries
- `GET /api/Country/{id}` - Get country by ID
- `POST /api/Country` - Create new country
- `PUT /api/Country/{id}` - Update country
- `DELETE /api/Country/{id}` - Delete country

### Owner
- `GET /api/Owner` - Get all owners
- `GET /api/Owner/{id}` - Get owner by ID
- `POST /api/Owner` - Create new owner
- `PUT /api/Owner/{id}` - Update owner
- `DELETE /api/Owner/{id}` - Delete owner

### Review
- `GET /api/Review` - Get all reviews
- `GET /api/Review/{id}` - Get review by ID
- `POST /api/Review` - Create new review
- `PUT /api/Review/{id}` - Update review
- `DELETE /api/Review/{id}` - Delete review

### Reviewer
- `GET /api/Reviewer` - Get all reviewers
- `GET /api/Reviewer/{id}` - Get reviewer by ID
- `POST /api/Reviewer` - Create new reviewer
- `PUT /api/Reviewer/{id}` - Update reviewer
- `DELETE /api/Reviewer/{id}` - Delete reviewer

## 🗃️ Database Schema

This application uses several main tables:

- **Pokemon** - Pokemon data
- **Category** - Pokemon categories (Water, Fire, Electric, etc.)
- **Country** - Country data
- **Owner** - Pokemon owners
- **Review** - Pokemon reviews
- **Reviewer** - Users who provide reviews
- **PokemonCategory** - Many-to-many relationship between Pokemon and Category
- **PokemonOwner** - Many-to-many relationship between Pokemon and Owner
- **AspNetUsers, AspNetRoles, etc.** - Identity tables for authentication

## 📦 Dependencies

```xml
- AutoMapper (12.0.1)
- AutoMapper.Extensions.Microsoft.DependencyInjection (12.0.1)
- Microsoft.EntityFrameworkCore (6.0.0)
- Microsoft.EntityFrameworkCore.SqlServer (6.0.0)
- Microsoft.EntityFrameworkCore.Tools (6.0.0)
- Microsoft.AspNetCore.Identity.EntityFrameworkCore (6.0.0)
- Microsoft.AspNetCore.Authentication.JwtBearer (6.0.0)
- Swashbuckle.AspNetCore (6.5.0)
```

## 🏗️ Design Patterns

This project implements several design patterns:

- **Repository Pattern** - Data access layer abstraction
- **Dependency Injection** - For loose coupling
- **DTO Pattern** - Separating entities from API responses
- **AutoMapper** - Automatic mapping between entities and DTOs

## 🤝 Contributing

1. Fork this repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Create a Pull Request

## 📝 License

This project is created for **learning and development purposes**. Feel free to use this code as a reference for your own projects and educational activities.

**Learning Objectives:**
- Understanding RESTful API architecture
- Implementing CRUD operations with Entity Framework Core
- Working with Repository Pattern and Dependency Injection
- Using AutoMapper for DTO mapping
- Database migrations and data seeding
- API documentation with Swagger/OpenAPI

## 👤 Author

**Jefry Kurniawan**

- GitHub: [@jefrykurniaone](https://github.com/jefrykurniaone)
- Repository: [PokemonReviewApp](https://github.com/jefrykurniaone/PokemonReviewApp)

## 📚 Learning Resources

This project demonstrates various concepts that are useful for learning:
- **Clean Architecture** - Separation of concerns with Controllers, Services, and Repositories
- **Entity Framework Core** - Code-first approach with migrations
- **ASP.NET Core Identity** - User authentication and authorization
- **DTO Pattern** - Data transfer objects for API responses
- **AutoMapper** - Automatic object mapping
- **Swagger** - API documentation and testing

## 🎓 Credits & Acknowledgments

This project is inspired by and follows the tutorial series from **Teddy Smith**:
- 📺 **YouTube Playlist**: [ASP.NET Core Web API Tutorial](https://youtube.com/playlist?list=PL82C6-O4XrHdiS10BLh23x71ve9mQCln0&si=AvfvyK570ShRCl52)
- 👨‍🏫 **Instructor**: Teddy Smith
- 📖 **Topics Covered**: Building RESTful APIs with ASP.NET Core, Entity Framework Core, Repository Pattern, and more

Special thanks to Teddy Smith for creating this comprehensive tutorial series that helped in building this project.

## 📧 Contact

If you have any questions or suggestions, please create an issue in this repository.

---

⭐ Don't forget to star this project if it helps you!
