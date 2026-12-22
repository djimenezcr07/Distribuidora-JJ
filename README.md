# Distribuidora JJ

[Español](README.es.md) · [Checkout](Proyecto_Final/Controllers/CartController.cs) · [API](Proyecto_FinalAPI/Controllers/) · [Tests](Proyecto_Final.Tests/)

An ASP.NET Core storefront and back office for a distributor. A customer can place an order, while staff manage stock, customers, invoices and receivables. The main engineering question is what happens if a customer submits checkout twice.

## Follow one order

Imagine a customer ordering two units and choosing a simulated transfer.

1. The [checkout view](Proyecto_Final/Views/Cart/Checkout.cshtml) submits the order to [CartController](Proyecto_Final/Controllers/CartController.cs). The controller checks the session and freezes the item list for this attempt.
2. [StoreDbService](Proyecto_Final/Services/StoreDbService.cs) ties the operation token and payload to the original login. The checkout uses SQL Server through ADO.NET and calls `dbo.sp_Stage2_CreateOrderAmountsV2_1`. The transaction records the order and adjusts stock.
3. The [confirmation screen](Proyecto_Final/Views/Cart/Confirmation.cshtml) presents the resulting order number and totals. Check [attempt handling](Proyecto_Final.Tests/CheckoutAttemptTests.cs) and [confirmation ownership](Proyecto_Final.Tests/CheckoutConfirmationOwnershipTests.cs) to see how retries and separate sessions are tested.

The [REST API](Proyecto_FinalAPI/Controllers/) handles authentication and exposes a read-only product catalog. The MVC application uses domain services for checkout. [Architecture decision](docs/arquitectura-api-mvc.md) · [Payment simulation and credit](docs/checkout-y-cuentas-por-cobrar.md)

## Run and verify

Use the .NET 9 SDK and a development instance of SQL Server. Configure connection strings with environment variables or User Secrets. Review the [configuration guide](docs/credenciales-configuracion-segura.md) before selecting a database baseline. Payment options are simulations. Use fictitious test data.

```sh
dotnet restore Proyecto_Final.slnx
dotnet build Proyecto_Final.slnx --configuration Release
dotnet test Proyecto_Final.Tests --filter "FullyQualifiedName~Checkout"
dotnet test Proyecto_Final.Tests
```

The local .NET 9 test run on 22 December 2026 passed all 16 checkout tests. Across the full suite, 725 of 728 passed. The three outstanding assertions cover CSS inventory, approval status and document permissions. [Original validation notes and repository layout](README.es.md)

**Stack** · C# · ASP.NET Core MVC · SQL Server · JavaScript · Bootstrap · xUnit

[Danny Jiménez Palma](https://github.com/djimenezcr07)
