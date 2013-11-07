Run any arbitrary command, with parameters, from your rakefile.

```ruby
desc "A description of whatever this command does"
exec :whatever do |cmd|
  cmd.command = "whatever.exe"
  cmd.parameters = ["-q"]
end
```

# Required Parameters

## Command
The command that you wish to use.

```ruby
cmd.command = "whatever.exe"
```

# Optional Parameters

## Parameters
Any valid parameter for your command, as an array.

```ruby
cmd.parameters = ["-q", "-s"]
```

## Working Directory
A working directory other than the current directory.

```ruby
cmd.working_directory = "foo/bar"
```

# Guidance 
_(none)_