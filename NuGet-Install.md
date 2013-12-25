Install a NuGet package.

```ruby
nugetinstall :install do |cmd|
  cmd.command = "path/to/nuget.exe"
  cmd.package = "foo"
  cmd.verion = "1.0"
  cmd.prerelease
end
```

# Required Parameters

## Command
The location of the nuget application.

```ruby
command = "path/to/nuget.exe"
```

## Package
The name of the nuget package to install.

```ruby
package = "foo"
```

# Optional Parameters

## Version

## Output Directory

## Sources

## No Cache

## Prerelease

## Exclude Version

# Guidance