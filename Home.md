Are you a fan of Entity Framework Code First Migrations?

So you used to work with this command **in Visual Studio**:

```PowerShell
Update-Database
```

I'm sure lots of times, you wonder why should I always run this command **in Visual Studio**.

Isn't it good to be able to run this command out of Visual Studio? Somewhere like **PowerShell**.

This project gives you following command which is able to run **independent from Visual Studio**:

```PowerShell
Update-EfmDatabase -Assemblies Assembly1.Dll,Assembly2.Dll -ConnectionString "your database connection string"
```