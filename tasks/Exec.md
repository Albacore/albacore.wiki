Run any arbitrary command from your rakefile. All tasks that just wrap a command line application will inherit the properties from this task, even if they aren't documented (it gets kind of redundant).

```ruby
desc "A description of whatever this command does"
exec :whatever do |cmd|
  cmd.working_directory = "path/to/working/dir"
  cmd.command = "foo"
  cmd.parameters = ["-q"]
end
```

# Required Parameters

## Command
The command that you wish to use. This can be a relative path, for example, to a tool checked into your repository

```ruby
command = "relative/path/to/command"
```

Or an absolute path, for example, to a tool that's installed machine-wide (you may want to use environment variables and `File` methods to ensure system independence)

```ruby
command = File.join(ENV["PROGRAMFILES"], "partial/path/to/command/install")
```

Or, if the tool is on your environment `PATH`, whether directly (some tool's `bin` directory) or via a "shim" (like a `bat` file that redirects the call), you can just put the name in

```ruby
command = "foo"
```

# Optional Parameters

## Parameters
Any valid parameter for your command, as an array, you are responsible for any quoting necessary (especially when inserting file paths or anything that may have spaces).

```ruby
parameters = ["/S", "/File \"path/to/file\""]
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