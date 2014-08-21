Like, msbuild, but for Linux/mono.

```ruby
xbuild :build do |cmd|
  cmd.solution = "path/to/solution"
  cmd.targets = [:Clean, :Build]
  cmd.properties = {:Configuration => "Release"}
end
```

# Required Parameters

## Solution
The location of the solution file.

```ruby
solution = "path/to/solution"
```

# Optional Parameters

## Targets
An array of valid msbuild targets for this solution.

```ruby
targets = [:Clean, :Build]
```

## Properties
A hash of any other valid key/value properties.

```ruby
properties = {:Configuration => "Release"}
```

## Verbosity
The built-in verbosity of the xbuild application (same as in the [[msbuild]] task).

```ruby
verbosity = "minimal"
```

# Guidance
_(none)_