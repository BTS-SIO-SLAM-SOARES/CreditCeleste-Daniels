# Crédit Céleste

A Windows Forms application developed during a team assignment in Strasbourg. It models a car dealership where a salesperson selects a customer and a new or used vehicle, then prepares a financing and insurance estimate.

[Watch the recorded demo](docs/demo.mp4)

## Build on Windows

1. Install Visual Studio with .NET desktop development and the .NET Framework 4.7.2 targeting pack.
2. Clone [ClientCC](https://github.com/BTS-SIO-SLAM-SOARES/ClientCC-Daniels) into a sibling directory named `ClientCC`. Open `ClientCC.sln` and build **Debug** first.
3. Open `CreditCeleste.sln` in this checkout. Build the solution and check that Visual Studio resolves the `ClientCC` reference.

The application project expects the following layout. If Visual Studio cannot find the library, check the directory name and build configuration first.

```text
workspace/
  ClientCC/ClientCC/bin/Debug/ClientCC.dll
  CreditCeleste/CreditCeleste.sln
  CreditCeleste/CreditCeleste/CreditCeleste.csproj
```

## Run with a local database

The startup form reads SQL Server data immediately. Set `Globales.connectionString` in your local copy of [Globales.cs](CreditCeleste/Globales.cs) to a disposable development database. Keep credentials out of commits.

[frmAccueil.cs](CreditCeleste/frmAccueil.cs) reads `VENDEUR`, `CLIENT`, `VOITURE`, `VOITURE_NEUVE` and `VOITURE_OCCASION`. With compatible sample data, start the application and check that the customer and salesperson lists populate and that vehicles marked `En Stock` appear.

## Archive limits

This snapshot contains the form code and business classes. It does not include a SQL Server initialization script. Building the solution alone cannot recreate the classroom database. The recording shows the original workflow.
