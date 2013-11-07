Create a nuget package from the nuspec file.

```ruby
desc "Create the nuget package"
nugetpack :pack do |n|
  n.command = "path/to/nuget.exe"
  n.nuspec = "myproject.nuspec"
  n.base_folder = "working"
  n.output = "build"
  n.symbols = true
end
```

# Required Parameters

## Command
The location of the nuget command line application. (This task will search for "nuget.exe" on the PATH, but it should search for "nuget" without an extension to account for application shims, like Chocolatey's BAT files).

```ruby
n.command = "path/to/nuget.exe"
```

## NuSpec
This is the location of the nuspec file.

```ruby
n.nuspec = "myproject.nuspec"
```

# Optional Parameters

## Output
Specifies the directory for the created NuGet file.

## Base Folder
The base path of the files defined in the nuspec file.

## Symbols
Specifies whether to generate a symbols package.

```ruby
n.symbols = true
```
