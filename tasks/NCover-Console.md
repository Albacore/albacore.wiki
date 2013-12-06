Run code coverage analysis through NCover 3's NCover Console app. 

```ruby
desc "Run code coverage analysis"
ncoverconsole :coverage => [:build] do |cmd|
  nunit = NUnitTestRunner.new
  nunit.command = "tools/nunit/nunit-console.exe"
  nunit.assemblies = ["bin/Release/MySolution.Tests.dll"]
  nunit.options = ["/noshadow"]

  cmd.command = "tools/ncover/NCover.Console.exe"
  cmd.output = {:xml => "out/coverage.xml"}
  cmd.working_directory = "out/coverage"
  cmd.test_runner = nunit
end
```

# Required Parameters

## Command
The location of the ncover.console executable. This can be an absolute or relative path, and should include the executable name.

```ruby
command = "tools/ncover/ncover.console.exe"
```

## Test Runner
NCover analyzes code that is being executed through a test runner. Test runners need to provide a `get_command_line` method that returns a string. The string returned from this method will be passed directly into this command. The only test runner available, at this time, is NUnit.

```ruby
nunit = NUnitTestRunner.new
nunit.command = "tools/nunit/nunit-console.exe"
nunit.assemblies = ["bin/Release/MySolution.Tests.dll"]
nunit.parameters = ["/noshadow"]

test_runner = nunit
```

# Optional Parameters

## Output
The coverage output type and location, relative to the working directory: `:xml`, `:html`.

```ruby
output = {:xml => "coverage.xml"}
```

If you do not provide an `:xml` file name, a "coverage.xml" file will be produced in the current folder. If you do not provide an `:html` file name, no report will be generated. If you only specify a folder and do not provide a specific file name for the report, a "fullcoveragereport.html" file will be generated.

Not providing a value looks like an empty string or `nil`

```ruby
output = {:xml => ""}
```

or 

```ruby
output = {:xml => nil}
```

## Working Directory
You can set the working directory that NCover will use, with this option. This will help to ensure that files produced by the running tasks will be placed into the specified folder.

```ruby
working_directory = "out/coverage"
```

## Cover Assemblies
An array of [assemblies to cover](http://docs.ncover.com/ref/3-0/ncover-console/command-line/profiling-options#ias), using some basic regular expression syntax. 

```ruby
cover_assemblies("MyProject.*", "MyOtherStuff.*")
```

Or a simple array, with globbing

```ruby
cover_assemblies = ["MyProject.*", "MyOtherStuff.*"]
```

Or a Rake `FileList`

```ruby
cover_assemblies = FileList["**/bin/Release/MyProject.*.dll"]
```

## Exclude Assemblies
An array of [assemblies to ignore](http://docs.ncover.com/ref/3-0/ncover-console/command-line/profiling-options#eas) in the coverage output, following the same rules as the cover assemblies property, above. This feature is only available if you are using NCover Complete.

## Exclude Attributes
An array of [attributes to ignore](http://docs.ncover.com/ref/3-0/ncover-console/command-line/profiling-options#ea) in the coverage analysis. This can be assigned in the same way as the cover assemblies property, above. Namespaces, Classes, and Methods with an attribute that matches one of the regular expressions will be excluded from coverage.

## Coverage
The [types of coverage analysis](http://docs.ncover.com/ref/3-0/ncover-console/command-line/profiling-options#ct): `:Branch`, `:Symbol`, `:MethodVisits`, `:CyclomaticComplexity`.

```ruby
coverage = [:Branch]
```
