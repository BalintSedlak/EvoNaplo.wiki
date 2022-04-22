# Welcome to the EvoNaplo wiki!

This project was made in the evoCampus program to represent a diary system about the program.

![evosoft logo](https://www.evosoft.com/wp-content/uploads/2017/04/evosoft_logo.png)

**Workflows**:
* Main branch: ![CI](https://github.com/BalintSedlak/EvoNaplo/actions/workflows/CI.yml/badge.svg)
* Dev branch:  ![CI](https://github.com/BalintSedlak/EvoNaplo/actions/workflows/CI.yml/badge.svg?branch=Dev)

# Configure App
## Prerequisites
* NodeJS
* EntityFramework Core
`dotnet tool install --global dotnet-ef`

## Configure backend

1. Create appsettings.json under EvoNaplo.WebApp with the following content:
`{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "ConnectionStrings": {
    "ConnectionString": "Server=localhost\\SQLEXPRESS;Database=EvoNaploTFSDB;Trusted_Connection=True;"
  }
}`

2. Create a migration by executing the following command:
`dotnet ef migrations add EvoNaploMigration --project .\EvoNaplo.Infrastructure --startup-project .\EvoNaplo.WebApp`

3. Update the database by executing the following command:
`dotnet ef database update --project .\EvoNaplo.Infrastructure --startup-project .\EvoNaplo.WebApp`

## Configure frontend

Only needed to install the npm packages.
Open a new terminal and type the following:
`npm install`

If experiencing issues by importing 'react':
`npm install --dev @types/react`





