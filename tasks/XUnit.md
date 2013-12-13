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

## Output Path
The type of output and the location of the file to write: `:html`, `xml`, `:nunit`.

```ruby
output_path = {:html => "out/output.html"}
```

# Guidance
_(none)_

