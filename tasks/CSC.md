Run the C# Compiler (csc.exe) directly, to compile your code and build your projects. You can specify an array of `.cs` files to build, what level of debug information to produce, define compiler constants, and more.

```ruby
desc "Manually compile this project"
csc :build do |csc|
  csc.compile = ["file1", "file2", ..., "fileN"]
  csc.ouput = "myproject.dll"
  csc.target = :library
  csc.debug = true
  csc.define = [:foo, :bar]
  csc.doc = "path/to/docfile.xml"
  csc.optimize = true
end
```

# Required Parameters

## Compile
An array of files to compile.

```ruby
csc.compile = ["file1", "file2"]
```

## Output
The file to output, including extension: `exe` or `dll`. 

```ruby
csc.output = "bin/MyProject.dll"
```

## Target
The type of output to create. See the [MSDN documentation](http://msdn.microsoft.com/en-us/library/6h25dztx(v=VS.100).aspx) for a complete list.

```ruby
csc.target = :library
```

# Optional Parameters

## References 
An array of .NET assemblies to reference.

```ruby
csc.references = ["System.Path", "System.IO"]
```

## Resources
An array of resources to embed into the output.

```ruby
csc.resources = ["foo.cs", "bar.cs"]
```

The resources can be specified with Rake's built in `FileList`, making it easy to use patterns to include or exclude specific files.

```ruby
csc.resources = FileList["**/*.cs"].exclude("test/")
```

## Debug
Set the level of debug output: `true`, `false`, `:full`, `:pdbonly`

```ruby
csc.debug = true
```

## Define
Define compiler constants.

```ruby
csc.define = [:foo, :bar]
```

## Doc
Produce XML documentation at this location. 

```ruby
csc.doc = "path/to/docfile.xml"
```

## Optimize
Turn on or off, compiler optimizations.

```ruby
csc.optimize = true
```

# Guidance

## Specifying .NET Version
The default version is .NET 4.0. You only need to specify the version to use, if you need something other than this.

```ruby
csc :build do |csc|
  csc.use :net20
end
```

Or, from the global Albacore configuration block

```ruby
Albacore.configure do |config|
  config.csc.use :net20
end
```

Valid .NET version symbols are: `:net2`, `:net20`, `:net35`, `:net4`, `:net40`
