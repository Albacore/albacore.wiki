Run tests written with the XUnit test framework.

```ruby
desc "Run xunit tests"
xunit :test => [:build] do |cmd|
  cmd.command = "tools/xunit/xunit.console.exe"
  cmd.assemblies = FileList["source/**/bin/Release/*.Tests.dll"]
  cmd.output_path = {:xml => "out/test-results.xml"}
  cmd.continue_on_error
end
```

# Required Parameters

## Command
The location of the xunit console executable.

```ruby
command = "tools/xunit/xunit.console.exe"
```

## Assemblies
One or more assemblies, containing `[Fact]`s, for xunit to run, as an array or Rake `FileList`. XUnit's console runner supports one assembly per run, so this command will be once for each assembly. Please pay attention to how that affects the Output Path and the Continue on Error option.

```ruby
assemblies = FileList["source/**/bin/Release/*.Tests.dll"]
```

# Optional Parameters

## Output Path
The type of output and the location of the file to write: `:html`, `xml`, & `:nunit`. If one assembly is specified, this will be unchanged. If multiple assemblies are specified, the output filename will have the current assembly count appended (1-based), like `"out/output_1.html`.

```ruby
output_path = {:xml => "out/test-results.xml"}
```

## Continue on Error
Because of XUnit's one-assembly-per-run rule, it might be desirable to run _all_ of your test assemblies and manually check the failure status, instead of having Rake fail/stop early.

```ruby
continue_on_error
```

# Guidance

## Manually Check for Test Failures
We should provide guidance for manually checking for test failures when using `continue_on_error`. You really don't want your test task to just pass no matter what.

Actually, we ought to collect all the sub-task results and report on the overall result.
