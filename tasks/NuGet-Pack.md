Create a NuGet package from a nuspec file.

```ruby
desc "Create the nuget package"
nugetpack :pack => [:build] do |cmd|
  cmd.command = "path/to/nuget.exe"
  cmd.nuspec = "myproject.nuspec"
  cmd.base_folder = "working"
  cmd.output = "build"
  cmd.symbols
end
```

# Required Parameters

## Command
The location of the nuget command line application.

```ruby
command = "path/to/nuget.exe"
```

## Nuspec
This is the location of the nuspec file.

```ruby
nuspec = "myproject.nuspec"
```

# Optional Parameters

## Output
Specifies the directory for the created NuGet file.

```ruby
output = "build"
```

## Base Folder
The base path of the files defined in the nuspec file.

```ruby
base_folder = "working"
```

## Properties
List of properties for this package (for templates).

```ruby
properties = {:foo => "foo", :bar => "bar"}
```

## Symbols
Generate a symbols package.

```ruby
symbols
```

# Guidance
_(none)_
