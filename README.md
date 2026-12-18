# Hotel Room Booking System

A role-based hotel room booking web application built with ASP.NET Core MVC, C#, SQL Server, and Dapper.

## Features

### Customer
- Register and sign in securely.
- Search available rooms using check-in and check-out dates.
- View room information and nightly prices.
- Create bookings and view personal bookings.
- Cancel eligible bookings.

### Staff
- Sign in through the same login page.
- Manage rooms, guests, and staff records.
- View and manage bookings.
- Edit booking information.

### Application and security
- ASP.NET Core MVC with Razor views and Bootstrap.
- Layered structure: Controllers → Services → Repositories → SQL Server.
- Dapper with parameterized SQL queries.
- Password hashing using ASP.NET Core `PasswordHasher`.
- Cookie authentication and role-based authorization.
- Booking date-overlap checks to prevent conflicting reservations.
- Customer booking ownership checks.

## Technology stack
- C#
- ASP.NET Core MVC (.NET 10)
- SQL Server
- Dapper
- Microsoft.Data.SqlClient
- HTML, CSS, JavaScript, Bootstrap
- Visual Studio

## Project structure
```text
Hotel Room Booking System/
├── Controllers/
├── Models/
├── Repositories/
├── Services/
├── ViewModels/
├── Views/
├── wwwroot/
├── Program.cs
└── appsettings.json
```

The application follows a layered design:
- **Controllers** handle incoming MVC requests and return views/redirects.
- **Services** contain application and business rules.
- **Repositories** perform database operations through Dapper.
- **Models / ViewModels** represent application data and view-specific data.

## Prerequisites
- Visual Studio with the ASP.NET and web development workload.
- .NET 10 SDK.
- SQL Server (Developer or another compatible edition).
- SQL Server Management Studio (SSMS), recommended for database setup.

## Database setup
1. Create a SQL Server database named `HotelBookingDB`.
2. Create the required tables and relationships: `Roles`, `Users`, `Guests`, `Staff`, `Rooms`, and `Bookings`.
3. Add the role records required by the application (Customer and Staff).
4. Configure a SQL Server connection string in `appsettings.json` or user secrets.

Example local connection string (adjust the server name for your machine):

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=HotelBookingDB;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

Do not commit real passwords, access tokens, or production connection strings. For a shared or production environment, use User Secrets or environment variables for sensitive configuration.

> **Database scripts and backup:** The source archive provided for this upload did not include a verified `.sql` database export or `.bak` backup. Add your verified `HotelBookingDB.sql` and `HotelBookingDB.bak` deliverables separately if your submission requires them.

## Run the application
1. Open `Hotel Room Booking System.slnx` in Visual Studio.
2. Restore NuGet packages.
3. Make sure SQL Server is running and `HotelBookingDB` has been created and seeded.
4. Update the connection string for your local SQL Server instance.
5. Build the solution.
6. Run the ASP.NET Core MVC project from Visual Studio.

## Authentication and roles
The application supports Customer and Staff roles. Users authenticate through the shared account login flow; role-based authorization restricts staff management pages to Staff users.

Create your own accounts and test data locally. Do not publish passwords or password hashes in this repository.

## Developer
- GitHub: [@vishal-sasatte](https://github.com/vishal-sasatte)

## Project notes
This is a learning and demonstration project. Review configuration, authorization rules, database constraints, and operational settings before deploying it to production.
