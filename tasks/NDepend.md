Run [static code analysis](http://www.ndepend.com/NDependConsole.aspx) using NDepend's console application, NDepend.Console.exe.

```ruby
desc "Perform static analysis"
ndepend :analyze do |cmd|
  cmd.command = "tools/ndepend/NDepend.Console.exe"
  cmd.project_file = "source/NDepend/NDepend.ndproj"
  cmd.parameters = ["/silent"]
end
```

# Required Parameters

## Command
The location of the NDepend console application.

```ruby
command = "tools/ndepend/NDepend.Console.exe"
```

## Project File
The location of the NDepend project file. NDepend requires the _full_ filepath, but we'll take care of that for you.

```ruby
project_file = "source/NDepend/NDepend.ndproj"
```

# Optional Parameters
_(none)_

# Guidance
_(none)_