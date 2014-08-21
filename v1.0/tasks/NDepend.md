Run [static code analysis](http://www.ndepend.com/NDependConsole.aspx) using NDepend's console application, NDepend.Console.exe.

```ruby
desc "Perform static analysis"
ndepend :analyze do |cmd|
  cmd.command = "path/to/ndependconsole"
  cmd.project_file = "path/to/ndepend/proj"
  cmd.parameters = ["/silent"]
end
```

# Required Parameters

## Command
The location of the NDepend console application.

```ruby
command = "path/to/ndependconsole"
```

## Project File
The location of the NDepend project file. NDepend requires the _full_ filepath, but we'll take care of that for you.

```ruby
project_file = "path/to/ndepend/proj"
```

# Optional Parameters
_(none)_

# Guidance
_(none)_