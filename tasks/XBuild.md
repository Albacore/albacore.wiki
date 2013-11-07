Like, msbuild, but for Linux/mono.

```ruby
xbuild :build do |x|
  x.solution = "MySolution.sln"
  x.targets = [:Clean, :Build]
  x.properties = {:Configuration => "Release"}
end
```

# Required Parameters

## Solution
The location of the solution file.

```ruby
x.solution = "MySolution.sln"
```

# Optional Parameters

## Targets
An array of valid msbuild targets for this solution.

```ruby
x.targets = [:Clean, :Build]
```

## Properties
A hash of any other valid key/value properties.

```ruby
x.properties = {:Configuration => "Release"}
```

## Verbosity
The built-in verbosity of the xbuild application (same as in the [[msbuild]] task).

```ruby
x.verbosity = "minimal"
```
