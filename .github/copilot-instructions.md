# eShop repository instructions

- Keep changes inside the owning service or app; do not bypass the existing service boundaries.
  <!-- Evidence: src/eShop.AppHost/AppHost.cs; src/WebApp/Program.cs -->
- Use the existing versioned route groups and preserve response contracts for existing API versions.
  <!-- Evidence: src/Catalog.API/Apis/CatalogApi.cs -->
- Add endpoint coverage next to the existing functional tests. Reuse fixtures and pass the test cancellation token to HTTP calls.
  <!-- Evidence: tests/Catalog.FunctionalTests/CatalogApiTests.cs; tests/Catalog.FunctionalTests/CatalogApiFixture.cs -->
- Run `dotnet test --solution eShop.Web.slnf` for web changes. Keep local startup independent of the optional Foundry chatbot.
  <!-- Evidence: README.md; src/eShop.AppHost/AppHost.cs -->
