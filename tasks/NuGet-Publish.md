Publishes the pushed NuGet package.

```ruby
desc "Publish my project's nuget package"
nugetpublish :publish do |n|
  n.command = "nuget.exe"
  n.id = "myproject"
  n.version = "1.0.0"
  n.apikey = "abcsecretxyz"
  n.source = "http://mynugetgallery.com"
end
```

# Required Parameters

## ID & Version
Nuget package id and version.

# Optional Parameters

## Command
The location of nuget.exe. (If not specified it will default to nuget.exe and search in the PATH environment variables).

## API Key
The secret API key for the nuget server.

## Source
If you want to push to nuget.org ignore this parameter. If you want to push to symbol source set it to "http://nuget.gw.symbolsource.org/Public/Nuget".