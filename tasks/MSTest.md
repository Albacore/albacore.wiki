Run the test framework integrated into Microsoft Visual Studio, commonly referred to as MSTest.

```ruby
desc "Run the Foo tests"
mstest :test => [:build] do |cmd|
  cmd.command = "C:/Program Files (x86)/Microsoft Visual Studio 10.0/Common7/IDE/mstest.exe"
  cmd.assemblies = ["bin/Release/Foo.Tests.dll"]
end
```

# Required Parameters

## Command
The mstest executable location varies between versions of Visual Studio and platform. In general, it can be located using the environment variable corresponding to your version of Visual Studio... `VSXXXCOMNTOOLS`.

```ruby
command = File.join ENV["VS100COMNTOOLS"], "../IDE/mstest.exe"
```

## Assemblies
The assemblies to test, accepts a single or multiple item array or a Rake `FileList`.

```ruby
assemblies = ["bin/Release/Foo.Tests.dll", "bin/Release/Bar.Tests.dll]
```

or

```ruby
assemblies = FileList["bin/Release/*.Tests.dll"]
```
