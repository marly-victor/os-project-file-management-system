# File Management System (C# + Avalonia)

Cross-platform desktop GUI (Windows / macOS / Linux). Requires the .NET 8 SDK.

## Run
    cd FileManagementSystem
    dotnet run

## Build a standalone app
    # Windows
    dotnet publish -c Release -r win-x64 --self-contained -o publish/win
    # MacBook Apple Silicon (M1/M2/M3/M4)
    dotnet publish -c Release -r osx-arm64 --self-contained -o publish/mac
    # MacBook Intel
    dotnet publish -c Release -r osx-x64 --self-contained -o publish/mac-intel

## Structure
    Models/    FileItem.cs                  (data shown in the list)
    Services/  FileSystemService.cs         (all file operations + system-call log)
    Views/     MainWindow.axaml(.cs), Dialogs.cs   (the GUI)
    Program.cs, App.axaml(.cs)              (application entry)

## Shortcuts
Copy / Cut / Paste: Ctrl (Windows) or Cmd (Mac) + C / X / V.  Rename: F2.  Delete: Del.  Refresh: F5.
