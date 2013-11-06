The MSTest task is designed to run tests written with the test framework integrated into Microsoft Visual Studio. This test framework is commonly referred to as MSTest.

```ruby
mstest :test do |m|
  m.command = "C:/Program Files (x86)/Microsoft Visual Studio 10.0/Common7/IDE/mstest.exe"
  m.assemblies = ["bin/Release/Foo.Tests.dll"]
end
```

# Required Parameters

## Command
The mstest executable location varies between versions of Visual Studio and platform. In general, it can be located using the environment variable corresponding to your version of Visual Studio... `VSXXXCOMNTOOLS`.

```ruby
m.command = File.join ENV["VS100COMNTOOLS"], "../IDE/mstest.exe"
```

## Assemblies
The assemblies to test, accepts a single or multiple item array or a Rake `FileList`.

```ruby
m.assemblies = ["bin/Release/Foo.Tests.dll", "bin/Release/Bar.Tests.dll]
```

or

```ruby
m.assemblies = FileList["bin/Release/*.Tests.dll"]
```
