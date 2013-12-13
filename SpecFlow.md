Run the SpecFlow test runner.

```ruby
specflow :test_report => [:test] do |cmd|
  cmd.command = "tools/specflow/specflow.exe"
  cmd.report = :nunitexecutionreport
  cmd.project = "source/AcceptanceTests/AcceptanceTests.csproj"
end
```

# Required Parameters

## Command
The path to the specflow console runner.

```ruby
command = "tools/specflow/specflow.exe"
```

## Report
The SpecFlow report to run: `:nunitexecutionreport`, `:mstestexecutionreport`, & `:stepdefinitionreport`. Oh, all right, you could use this to run `:generateall` if you really need to, as well.

```ruby
report = :nunitexecutionreport
```

## Project
The project file containing the feature files.

```ruby
project = "source/AcceptanceTests/AcceptanceTests.csproj"
```

# Optional Parameters

# Guidance
_(none)_