Run tests written with the MSpec test framework.

```ruby
desc "Run all of the solution's specs"
mspec :test => [:build] do |cmd|
  cmd.command = "path/to/mspec"
  cmd.assemblies = FileList["bin/Release/*.Tests.dll"]
end
```

# Required Parameters

## Command

The location of the mspec console runner.

```ruby
command = "path/to/mspec"
```

## Assemblies
You must provide at least one assembly for mspec to run, but this property accepts an array or a Rake `FileList`

```ruby
assemblies = FileList["wildcard/path/to/assemblies"]
```

# Optional Parameters

## HTML Output

The path for an HTML formatted test run report.

```ruby
html_output = "path/to/report"
```

# Guidance

Other mspec command-line runner switches can be provided via the `parameters` general property

```ruby
parameters = ["--teamcity"]
```
