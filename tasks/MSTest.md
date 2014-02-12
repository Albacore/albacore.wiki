Run the test framework integrated into Microsoft Visual Studio, commonly referred to as MSTest.

```ruby
desc "Run the Foo tests"
mstest :test => [:build] do |cmd|
  cmd.assemblies = FileList["wildcard/path/to/assemblies"]
end
```

# Required Parameters

## Assemblies
The assemblies to test, as an array or a Rake `FileList`.

```ruby
assemblies = ["wildcard/path/to/assemblies"]
```

# Optional Parameters

## Tests
A list of tests to run.

```ruby
tests = ["FooTest", "BarTest"]
```

## No Logo
Hide the startup banner.

```ruby
no_logo
```

# Guidance
_(none)_
