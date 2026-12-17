# Student Hostel Management System

A Windows desktop application developed using **C# Windows Forms** to
support day-to-day student hostel administration. The system brings key
hostel operations together in one application, including student
records, room details, room allocations, payments, complaints, and
reports.

## Features

-   **Login:** User login interface.
-   **Dashboard:** Main navigation area for the application.
-   **Student Management:** Manage student records.
-   **Room Management:** Maintain hostel room information.
-   **Room Allocation:** Manage student room allocations.
-   **Payment Management:** Record and manage payment information.
-   **Complaint Management:** Maintain student complaints.
-   **Reports:** Access the reporting section.

> The feature list reflects the forms and source-code structure in the
> project. Actual behaviour may depend on the local database
> configuration.

## Technologies Used

  Technology           Purpose
  -------------------- ----------------------------------
  C#                   Application programming language
  Windows Forms        Desktop user interface
  .NET Framework 4.8   Application framework
  SQL Server LocalDB   Local database connection

## Project Structure

The solution contains Windows Forms screens for the main areas of the
system, including:

-   `LoginForm`
-   `DashboardForm`
-   `StudentForm`
-   `RoomForm`
-   `AllocationForm`
-   `PaymentForm`
-   `ComplaintForm`
-   `ReportForm`

The repository also includes the Visual Studio solution/project files
and application configuration.

## Requirements

To open and work with the project, you may need:

-   Windows
-   Visual Studio with **.NET desktop development** workload
-   .NET Framework 4.8 Developer Pack / targeting pack
-   SQL Server LocalDB

## Getting Started

1.  Clone or download this repository.
2.  Open the `.sln` solution file in Visual Studio.
3.  Check the database connection string in `App.config`.
4.  Make sure SQL Server LocalDB is installed and the configured
    database is available.
5.  Build the solution.
6.  Run the application from Visual Studio.

### Database Configuration

The application uses SQL Server LocalDB. The connection string in
`App.config` may contain a machine-specific file path. Update it to
match your local database location before running the application.

**Important:** Do not commit passwords, private data, or sensitive
database records to a public repository.

## Screenshots

Add screenshots of the application here to help visitors understand the
interface.

For example:

``` text
docs/
└── screenshots/
    ├── login.png
    ├── dashboard.png
    ├── students.png
    └── rooms.png
```

After adding screenshots, you can display them in this section using
Markdown image links.

## Project Status

This repository contains the project source code. The application has
not been independently verified on every computer or environment. Setup
may require local database configuration.

## Author

**Kalana Nethmina**

-   GitHub: [KalanaNeth412](https://github.com/KalanaNeth412)
-   LinkedIn: [Kalana
    Nethmina](https://www.linkedin.com/in/kalana-nethmina-a81b31310/)

## License

No license has been specified yet. Unless a license is added to this
repository, the default copyright rules apply.
