Run tests written with the XUnit test framework.

```ruby
desc "Run xunit tests"
xunit :test => [:build] do |cmd|
  cmd.command = "tools/xunit/xunit.console.exe"
  cmd.assemblies = ["bin/Release/MyTests.dll"]
end
```

# Required Parameters

## Command
The location of the xunit console executable.

```ruby
command = "tools/xunit/xunit.console.exe"
```

## Assemblies
One or more assemblies, containing `[Fact]`s, for xunit to run, as an array or Rake `FileList`.

```ruby
assemblies = FileList["**/bin/Release/*.Tests.dll"]
```

# Optional Parameters

## Options
Other options, should be deprecated in favor of the built-in `parameters`.

## HTML Output
The folder where xunit will write an HTML report.

```ruby
html_output = "out"
```

## Skip Test Failures
Prevent Rake from aborting the build when an xunit test fails. This is useful in CI scenarios.

```ruby
skip_test_failures
```
