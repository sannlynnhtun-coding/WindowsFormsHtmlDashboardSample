# Windows Forms HTML Dashboard Sample

This sample is a .NET Framework 4.8 Windows Forms POS-style dashboard. It uses:

- CefSharp WinForms for the Chromium-based web view
- A local `Vendor\highcharts.js` copy for chart rendering
- A C# in-memory POS data store for sales, products, tender mix, and stock alerts
- A C# HTML template that is written to `dashboard.html` beside the EXE

## Build

```powershell
dotnet restore .\WindowsFormsHtmlDashboardSample.sln
dotnet build .\WindowsFormsHtmlDashboardSample.sln -c Debug -p:Platform=x64
```

## Run

```powershell
.\bin\x64\Debug\net48\WindowsFormsHtmlDashboardSample.exe
```

The WinForms host reads the in-memory database, converts the dashboard snapshot to JSON, injects it into the C# HTML/JavaScript template, and writes/replaces `dashboard.html` in the EXE folder. CefSharp loads that generated static file. `Vendor\highcharts.js` is copied to the same EXE folder as `highcharts.js`, so the charts do not depend on CefSharp loading the Highcharts CDN.

Check Highcharts licensing before using this commercially.
