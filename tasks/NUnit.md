Run tests written with the NUnit test framework.

```ruby
desc "Run all nunit tests"
nunit :test => [:build] do |n|
  n.command = "tools/nunit/nunit-console.exe"
  n.assemblies = ["bin/Release/MyTests.dll"]
end
```

# Required Parameters

## Command
The location of the nunit console executable.

```ruby
n.command = "tools/nunit/nunit-console.exe"
```

## Assemblies
One or more assemblies containing `[TestFixture]`s for nunit to run. You can use a simple array or a Rake `FileList`.

```ruby
n.assemblies = FileList["bin/Release/*.Tests.dll"]
```

# Optional Parameters

## Options
Additional parameters for the nunit executable. Often used to set the name of the XML report NUnit generates.

```ruby
n.options = ["/xml=out/test-report.xml"]
```
