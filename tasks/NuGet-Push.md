Pushes a NuGet package online.

```ruby
nugetpush :push do |n|
  n.command = "path/to/nuget.exe"
  n.package = "myproject.nupkg"
  n.apikey = "abcsecretsxyz"
  n.source = "http://nuget.gw.symbolsource.org/Public/Nuget"
  n.create_only = false
end
```

# Required Parameters

## Package
The location of the NuGet package.

```ruby
n.package = "myproject.nupkg"
```

# Optional Parameters

## Command
The location of the nuget command line application. If not specified, it uses nuget.exe on the PATH (but should search for "nuget" to account for application shims).

```ruby
n.command = "path/to/nuget.exe"
```

## API Key
The API key to push to the NuGet server.

```ruby
n.apikey = "abcsecretxyz"
```

## Source
The default pushes to http://nuget.org. For symbol source, use "http://nuget.gw.symbolsource.org/Public/Nuget". And you can override it with your own URL.

```ruby
n.source = "http://mynugetsource.com"
```

## Create Only
By default nuget.exe pushes and publishes the package. If you want to push but not publish set it to false.
(Use [[NugetPublish|NugetPublish-Task]] task if you want to publish the pushed package later on.

```ruby
n.create_only = true
```
