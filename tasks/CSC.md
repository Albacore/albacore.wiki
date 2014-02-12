Run the C# compiler directly, to compile your code and build your projects.

```ruby
desc "Manually compile this project"
csc :build do |cmd|
  cmd.command = "path/to/csc"
  cmd.compile = ["file1", "file2", ..., "fileN"]
  cmd.ouput = "path/to/output/target"
  cmd.target = :library
  cmd.debug
  cmd.define = [:foo, :bar]
  cmd.doc = "path/to/docfile"
  cmd.optimize
end
```

# Required Parameters

## Compile
An array of files to compile.

```ruby
compile = ["file1", "file2"]
```

## Output
The file to output, including extension: `exe` or `dll`. 

```ruby
output = "path/to/output/target"
```

## Target
The type of output to create: `exe`, `winexe`, `library`, `module`, `appcontainerexe`, `winmdobj`.

```ruby
target = :library
```

# Optional Parameters

## References 
An array of .NET assemblies to reference.

```ruby
references = ["System.Path", "System.IO"]
```

## Resources
An array of resources to embed into the output.

```ruby
resources = ["foo.cs", "bar.cs"]
```

The resources can be specified with Rake's built in `FileList`, making it easy to use patterns to include or exclude specific files.

```ruby
resources = FileList["**/*.cs"].exclude("test/")
```

## Debug
Enable debug output, optionally, at a certain level: `:full` or `:pdbonly`

```ruby
debug
```

or 

```ruby
debug :full
```

## Define
Define compiler constants.

```ruby
define = [:foo, :bar]
```

## Doc
Produce XML documentation at this location. 

```ruby
doc = "path/to/docfile"
```

## Optimize
Turn on compiler optimizations.

```ruby
optimize
```

## Delay Sign
The assembly is not fully signed when created.

```ruby
delay_sign
```

## Main
The type that contains the entry point.

```ruby
main = "HelloWorld"
```

## Key File & Key Container
The key file and container.

```ruby
key_file = "path/to/keyfile"
key_container = "KeyContainer"
```

## No Logo
Hide the startup banner and logo.

```ruby
no_logo
```

# Guidance
_(none)_