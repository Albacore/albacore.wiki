Update one or more NuGet packages.

```ruby
nugetupdate :update do |cmd|
  cmd.input_file = "path/to/solution"
  cmd.safe
end
```

# Required Parameters

## Input File
The location of the `packages.config` or solution file.

```ruby
input_file = "path/to/input/file"
```

# Optional Parameters

## Repository Path
Path to the local packages folder.

```ruby
repository_path = "path/to/packages"
```

## Source
Package sources to search.

```ruby
source = ["http://mycompany/nuget/feed"]
```

## Id
Package ids to update.

```ruby
id = ["foo", "bar"]
```

## Safe
Look for updates in the same major/minor version.

```ruby
safe
```

# Guidance
_(none)_
