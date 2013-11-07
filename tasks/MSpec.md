Run tests written with the MSpec test framework.

```ruby
desc "Run all of the solution's specs"
mspec :test do |m|
  m.command = "packages/Machine.Specifications.0.5.3.0/tools/mspec-clr4.exe"
  m.assemblies = FileList["bin/Release/*.Tests.dll"]
end
```

# Required Parameters

## Command
The location of the mspec console runner. If downloaded from NuGet, it looks something like this (adjust for the version and kind of runner, there are several).

```ruby
m.command = "packages/Machine.Specifications.0.5.3.0/tools/mspec-clr4.exe"
```

## Assemblies
You must provide at least one assembly for mspec to run, but this property accepts an array.

```ruby
m.assemblies = ["Foo.Tests.dll", "Bar.Tests.dll"]
```

Or a Rake `FileList`

```ruby
m.assemblies = FileList["bin/Release/*.Tests.dll"]
```

# Optional Parameters

## HTML Output
The path for an HTML formatted test run report.

```ruby
m.html_output = "bin/test-report.html"
```

## Options
All other options. **(needs to be replaced with the built-in command _parameters_ property)**

```ruby
m.options = ["/something", "/somethingelse"]
```
