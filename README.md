# WebScraperConsole1

A small C# console scraper that requests a fixed sequence of chapter pages from a hard-coded website address, extracts text from matching HTML elements, prints the extracted text, and attempts to save the combined result to a text file.

The current implementation is a learning prototype with fixed page bounds, a fixed HTML selector, a fixed source address, and a fixed output location. Review the code before use and only access content you are authorized to retrieve. Follow the target website's terms and applicable copyright rules.

## Technology stack

- C#
- .NET Framework 4.7.2
- HtmlAgilityPack 1.11.36

## Prerequisites

- Windows with the .NET Framework 4.7.2 Developer Pack
- Visual Studio with the .NET desktop development workload

## Run locally

1. Clone the repository and open `WebScraperConsole1.sln` in Visual Studio.
2. Restore the NuGet packages.
3. Review `WebScraperConsole1/Program.cs` before running. The source address, page range (281–846), and HTML selector are hard-coded.
4. Run the console project from Visual Studio.

## Output and limitations

The program writes the accumulated text to `C:\Users\USER\Documents\Temp.txt`. This path is hard-coded in `WebScraperConsole1/TextCreate.cs`; the file is created only when it does not already exist. If the path is unavailable or the file already exists, the program does not save a new result. The implementation has no command-line options for changing the source, page range, selector, or output path.

