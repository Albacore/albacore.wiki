Create a NuGet package from a nuspec file.

```ruby
desc "Create the nuget package"
nugetpack :pack => [:build] do |cmd|
  cmd.nuspec = "path/to/nuspec"
  cmd.base_path = "base/path"
  cmd.output_directory = "path/to/out/dir"
  cmd.symbols
end
```

# Required Parameters

## Nuspec
This is the location of the nuspec file.

```ruby
nuspec = "path/to/nuspec"
```

# Optional Parameters

## Output Directory
Specifies the directory for the created NuGet file.

```ruby
output_directory = "path/to/out/dir"
```

## Base Path
The base path of the files defined in the nuspec file.

```ruby
base_folder = "base/path"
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
