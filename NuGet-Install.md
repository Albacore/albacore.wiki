Install a NuGet package.

```ruby
desc "Install required packages"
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
The version spec for this package.

```ruby
version = "1.0"
```

## Output Directory
The directory to download/install the package to.

```ruby
output_directory = "path/to/packages"
```

## Sources
The sources to query for the package.

```ruby
sources = ["http://mycompany/nuget/feed"]
```

## No Cache
Disable using the machine cache.

```ruby
no_cache
```

## Prerelease
Allow prerelease packages to be installed.

```ruby
prerelease
```

## Exclude Version
Only write the package name, not version, in the destination folder.

```ruby
exclude_version
```

# Guidance
_(none)_
