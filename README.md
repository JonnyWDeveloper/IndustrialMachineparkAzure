# Industrial Machinepark

A Blazor WebAssembly demo for viewing and managing the status of machines in an industrial park.

**[Live demo](https://jonnywdeveloper.github.io/IndustrialMachineparkAzure/)**

## Features

- View machines grouped by online and offline status.
- Toggle a machine's status and see when it was last updated.
- Add and remove machines.
- Explore the responsive interface in a browser.

The demo uses sample and seeded machine data. Changes are held in browser memory and are not saved to a backend, so refreshing the page resets them.

## Run locally

Requires the .NET 7 SDK.

```bash
git clone https://github.com/JonnyWDeveloper/IndustrialMachineparkAzure.git
cd IndustrialMachineparkAzure
dotnet restore IndustrialMachineparkAzure.sln
dotnet run --project IndustrialMachineparkAzure/IndustrialMachineparkAzure.csproj
```

Open the local URL printed by `dotnet run`.

## Deployment

The `Deploy Blazor WebAssembly to GitHub Pages` workflow publishes the app to GitHub Pages when changes are pushed to `master`. The published app is available at the live demo link above.
