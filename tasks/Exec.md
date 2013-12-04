Run any arbitrary command from your rakefile.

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
command = "whatever.exe"
```

# Optional Parameters

## Parameters
Any valid parameter for your command, as an array.

```ruby
parameters = ["-q", "-s"]
```

## Working Directory
A working directory other than the current directory.

```ruby
working_directory = "foo/bar"
```

# Guidance 

This task is at the core of all of the tasks that wrap a native application (an `.exe`). So, they all have access to these properties, in case you really need to customize something. For example, if you want to use the msbuild on your environment's `PATH`, you can do this

```ruby
msbuild :build do |cmd|
  cmd.command = "msbuild"
end
```

## Use Framework Version

_talk about the `use` method that accepts various framework identifiers and is used to find installation paths_