Run tests written with the XUnit test framework.

```ruby
desc "Run xunit tests"
xunit :test => [:build] do |cmd|
  cmd.command = "tools/xunit/xunit.console.exe"
  cmd.assembly = "path/to/test/assembly"
  cmd.output_path = {:xml => "out/test-results.xml"}
end
```

# Required Parameters

## Command
The location of the xunit console executable.

```ruby
command = "tools/xunit/xunit.console.exe"
```

## Assembly
One assembly, containing `[Fact]`s, for xunit to run. XUnit's console runner supports one assembly per run. 

```ruby
assembly = "path/to/test/assembly"
```

# Optional Parameters

## Output Path
The type of output and the location of the file to write: `:html`, `xml`, & `:nunit`. If one assembly is specified, this will be unchanged. If multiple assemblies are specified, the output filename will have the current assembly count appended (1-based), like `"out/output_1.html`.

```ruby
output_path = {:xml => "out/test-results.xml"}
```

# Guidance

## Multiple Test Assemblies

Unfortunately, you must write a task per test assembly and I don't think you can depend on Rake's `FileList` because your build might be creating these assemblies and they wouldn't exist at the time you tried to define your tasks...

```ruby
xunit_assemblies = FileList["path/to/assemblies/with/wildcards"]
xunit_assemblies.each do |name|
  xunit name do |cmd|
    cmd.command = "xunit"
    cmd.assembly = name
    cmd.output_path = {:html => "#{File.basename(name).html}"}
  end
end
```
