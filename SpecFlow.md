Run the SpecFlow test runner.

```ruby
specflow :test do |cmd|
  cmd.command = "tools/specflow/specflow.exe"
  cmd.projects = []
end
```

# Required Parameters

## Command
The path to the specflow console runner.

```ruby
command = "tools/specflow/specflow.exe"
```

# Optional Parameters

# Guidance
_(none)_