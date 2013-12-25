Push a NuGet package online.

```ruby
nugetpush :push => [:pack] do |cmd|
  cmd.command = "path/to/nuget.exe"
  cmd.package = "myproject.nupkg"
  cmd.apikey = "abcsecretsxyz"
  cmd.source = "http://nuget.gw.symbolsource.org/Public/Nuget"
end
```

# Required Parameters

## Command
The location of the nuget command line application.

```ruby
command = "path/to/nuget.exe"
```

## Package
The location of the NuGet package.

```ruby
package = "myproject.nupkg"
```

# Optional Parameters

## API Key
The API key to push to the NuGet server.

```ruby
apikey = "abcsecretxyz"
```

## Source
The default pushes to http://nuget.org. For symbol source, use "http://nuget.gw.symbolsource.org/Public/Nuget". And you can override it with your own URL.

```ruby
source = "http://mynugetsource.com"
```

# Guidance
_(none)_
