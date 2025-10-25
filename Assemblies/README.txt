# Assemblies Folder

This folder will contain the compiled DLL file after building the project.

## Build Instructions
1. Open `Source\ElementalLeap\ElementalLeap.csproj` in Visual Studio
2. Build the project (Ctrl+Shift+B)
3. The compiled `ElementalLeap.dll` will appear here automatically

Or use command line:
```powershell
cd Source\ElementalLeap
dotnet build ElementalLeap.csproj -c Release
```

## Expected File
- `ElementalLeap.dll` - The compiled mod assembly

## Note
The .dll file is not included in the source distribution. You must compile it yourself using the C# source code in the `Source` folder.
