# MarcoBellini.FastReport.PDFExporter

[![NuGet](https://img.shields.io/nuget/v/MarcoBellini.FastReport.PDFExporter.svg)](https://www.nuget.org/packages/MarcoBellini.FastReport.PDFExporter)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.txt)
[![Platform: Windows](https://img.shields.io/badge/platform-Windows-lightgrey.svg)]()

Improved **PDF Exporter** for **FastReport Open Source** using **SkiaSharp** (Skia PDF backend, `SKDocument.CreatePdf`) as the rendering engine.

This project aims to improve PDF generation quality and reduce output file size compared to the default PDF exporter shipped with the FastReport Open Source edition.

> **Note:** This project is not intended to replace FastReport's commercial offerings. If you need advanced or enterprise-grade features, consider the [official commercial products](https://www.fast-report.com).

---

## Breaking Changes

> [!WARNING]
> **Rendering engine switched from PDFsharp to SkiaSharp.**
> Starting from the release following **2027.1.0**, this package no longer uses **PDFsharp-GDI v6.2.4** and is now built on **SkiaSharp 4.153.1** (MIT).
> PDFsharp versions later than **v6.2.4** ship under a [different license](https://github.com/empira/pdfsharp?tab=License-1-ov-file) that mainly affects **closed-source and commercial** projects. To keep this exporter free to use in any project, the PDFsharp dependency has been replaced.

What changes for consumers:

- **The `PDFsharp-GDI` package is no longer referenced.** If your application used PDFsharp types through this package as a transitive dependency, add an explicit reference to PDFsharp yourself, or remove that usage.
- **New native dependency:** `SkiaSharp` and `SkiaSharp.NativeAssets.Win32` are referenced automatically. The native `libSkiaSharp.dll` must be deployed with your application (this happens automatically with a standard `dotnet publish`).
- **No font resolver is needed:** system fonts are resolved by name, so any PDFsharp `GlobalFontSettings` / font resolver setup can be removed.
- **The output may differ slightly** from previous versions (text layout, font embedding/subsetting, gradients). Check critical reports after upgrading.
- The public API (`PDFExport`) is **unchanged**.

---

## Key Features

- Higher-quality, **vector** PDF rendering compared to the default FastReport Open Source exporter
- Typically **smaller PDF output files**: embedded TrueType fonts are **subset** to the glyphs actually used, and images drawn several times (e.g. watermarks) are embedded once
- Rendering based on **SkiaSharp**, with native support for:
  - **transparency** (alpha colors, semi-transparent images and watermarks)
  - **clipping** and **transformations** (rotated text and images, arbitrary matrices)
  - **gradients** with multiple stops (FastReport linear gradients, including focus/contrast blends)
  - **hatch** and **texture** brushes (approximated path gradients)
  - dashed, custom-dashed and joined strokes
- System fonts are resolved automatically by name (no font resolver to configure), with optional application font folders (see [Fonts](#fonts))
- Text layout that emulates GDI+ `DrawString` (word wrap, alignment, line limit, trimming, underline / strikeout)

---

## Requirements

- .NET 8.0, 9.0, 10.0, or 11.0
- Windows OS (see [Platform Support](#platform-support-windows-only))
- FastReport Open Source (compatible versions: **>=2026.1.4**)

---

## Installation

Install via NuGet Package Manager:

```shell
dotnet add package MarcoBellini.FastReport.PDFExporter
```

The SkiaSharp native library for Windows (`SkiaSharp.NativeAssets.Win32`) is referenced automatically.

---

## Usage

### Basic export to file

```csharp
using MarcoBellini.FastReport.PDFExporter;

void ExportReport()
{
    using var report = new Report();
    using var pdfExport = new PDFExport();

    report.Load("Reports/MyReport.frx");
    report.Prepare();

    var outputPath = Path.Combine(Path.GetTempPath(), "Report.pdf");
    report.Export(pdfExport, outputPath);
}
```

### Export to a memory stream (e.g. for ASP.NET Core responses)

```csharp
using MarcoBellini.FastReport.PDFExporter;

byte[] ExportReportToBytes()
{
    using var report = new Report();
    using var pdfExport = new PDFExport();
    using var stream = new MemoryStream();

    report.Load("Reports/MyReport.frx");
    report.Prepare();
    report.Export(pdfExport, stream);

    return stream.ToArray();
}
```

### Export with data source

```csharp
using MarcoBellini.FastReport.PDFExporter;

void ExportReportWithData(IEnumerable<MyRecord> data)
{
    using var report = new Report();
    using var pdfExport = new PDFExport();

    report.Load("Reports/MyReport.frx");
    report.RegisterData(data, "MyDataSource");
    report.Prepare();

    var outputPath = Path.Combine(Path.GetTempPath(), "Report.pdf");
    report.Export(pdfExport, outputPath);
}
```

The report information (`ReportInfo.Name`, `Author`, `Description`) is written to the PDF metadata (Title, Author, Subject).

---

## Fonts

Fonts installed in Windows work out of the box, with no setup. This includes legacy GDI family names that carry a width or weight, such as **Arial Narrow** or **Segoe UI Semibold**.

Fonts are looked up in this order:

1. Fonts registered with `PDFExport.AddFontFolder` / `PDFExport.AddFontFile` (optional, see below)
2. Fonts installed in Windows, by family name (DirectWrite)
3. Fonts installed in Windows, by legacy GDI family name (the same match FastReport uses)
4. Skia's default font

### Optional: fonts shipped with your application

If your reports use fonts that may not be installed on the target machine, ship them with your application and register them **once at startup**:

```csharp
using MarcoBellini.FastReport.PDFExporter;

// Program.cs
PDFExport.AddFontFolder(Path.Combine(AppContext.BaseDirectory, "Fonts")); // every .ttf / .otf in the folder
// or: PDFExport.AddFontFile(Path.Combine(AppContext.BaseDirectory, "Fonts", "MyFont-Bold.ttf"));
```

- The call is **optional**. Skip it if your reports only use fonts installed in Windows.
- Registration applies to the whole process. It also registers the fonts with FastReport (`FastReport.FontManager.AddFont`), so report layout (word wrap, `CanGrow`) matches the PDF.
- Fonts are matched by the family name shown in the FastReport designer (e.g. `Arial Narrow`). Bold and italic are taken from each file, so register one file per style.
- A missing folder or file throws `DirectoryNotFoundException` / `FileNotFoundException`. `.ttc` font collections are not supported.
- Check the font license before you redistribute a font file.

### Windows Server / IIS notes

- Install fonts **for all users**. A font installed "for the current user only" is not visible to the IIS application pool identity.
- **Windows Server Core** has very few fonts. Windows Server with Desktop Experience has the standard Windows set (Arial, Calibri, Cambria, Consolas, Courier New, Georgia, Segoe UI, Tahoma, Times New Roman, Trebuchet MS, Verdana, ...).

---

## Platform Support (Windows Only)

This exporter is currently **Windows-only**:

- **FastReport Open Source** relies on `System.Drawing.Common`, which Microsoft has restricted to Windows starting with .NET 6 ([see docs](https://learn.microsoft.com/en-us/dotnet/core/compatibility/core-libraries/6.0/system-drawing-common-windows-only))
- The package ships only the Windows SkiaSharp native assets (`SkiaSharp.NativeAssets.Win32`)

It can be used in:

- Windows desktop applications (WinForms, WPF, console)
- **ASP.NET Core**, as long as it runs on a **Windows host**

> **Roadmap:** Linux support is planned. The rendering engine (SkiaSharp) is cross-platform and the
> GDI+-specific parts (string measurement, image conversion) are isolated behind interfaces.

---

## Architecture

| Component | Responsibility |
|---|---|
| `PDFExport` | FastReport export lifecycle: document, pages, bands, watermarks |
| `PDFGraphicsAdapter` | FastReport `IGraphics` implementation on top of a Skia PDF page canvas |
| `Skia/SkiaPaintFactory` + `Skia/Brushes/*` | GDI+ pens and brushes to Skia paints (one strategy per brush type) |
| `Skia/PathConverter`, `Skia/SkiaConvert` | GDI+ geometry, matrices and enums to Skia |
| `Skia/CanvasStateManager` | GDI+ Save / Restore / Transform / ResetClip semantics |
| `Skia/SkiaFontProvider`, `Skia/GdiImageConverter` | Cached fonts and images (document scoped) |
| `Skia/FontRegistry`, `Skia/GdiFontLoader` | Application fonts registered at startup; GDI lookup for legacy family names |
| `Text/TextLayoutEngine`, `Text/SkiaTextRenderer` | GDI+ compatible text layout and drawing |
| `Text/GdiStringMeasurer` | GDI+ measurements exposed to FastReport (`MeasureString`, `MeasureCharacterRanges`) |
| `Pdf/FontSubsetPostProcessor` | TrueType font subsetting of the generated PDF |

---

## Limitations

- **Different start and end caps** on the same pen are not supported: the start cap is used for both ends. Anchor and arrow caps are drawn as flat caps.
- **`PathGradientBrush`** is approximated with a radial gradient from the center color to the first surround color.
- **Clipping**: `CombineMode.Union`, `Xor` and `Complement` cannot be expressed and leave the current clip unchanged. `ResetClip` resets the clip to the last saved graphics state.
- **Complex text shaping** (right-to-left scripts, ligatures) is not performed; characters missing from the selected font are not replaced with a fallback font.
- **Ellipsis trimming** is applied at character level for every `StringTrimming.Ellipsis*` mode, and tabs are expanded to spaces.
- Font subsetting applies to TrueType fonts (`.ttf`); other font formats are embedded as produced by Skia.

---

## Building and testing

```shell
dotnet build MarcoBellini.FastReport.PDFExporter\MarcoBellini.FastReport.PDFExporter.csproj -c Release
```

The project targets `net8.0-windows`, `net9.0-windows`, `net10.0-windows`, and `net11.0-windows`.
The tests use xUnit v3 and run on the same target matrix:

```shell
dotnet test MarcoBellini.FastReport.PDFExporter.Tests\MarcoBellini.FastReport.PDFExporter.Tests.csproj -c Release
```

The test project uses xUnit v3 with Microsoft.Testing.Platform, including when
`dotnet test` is invoked with the .NET 10 or later SDK.

---

## Dependencies / Related Projects

- [FastReport Open Source](https://github.com/FastReports/FastReport)
- [SkiaSharp](https://github.com/mono/SkiaSharp) (MIT) and [Skia](https://skia.org) (BSD-3-Clause)

---

## Contributing

Contributions, bug reports, and feature requests are welcome! Feel free to open an [issue](../../issues) or submit a [pull request](../../pulls).

Please make sure to:

- Describe the problem or improvement clearly
- Include a minimal reproducible example if reporting a bug
- Follow the existing code style

---

## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE.txt) file for details, including the third-party notices.
