Run [static code analysis](http://www.ndepend.com/NDependConsole.aspx) using NDepend's console application, NDepend.Console.exe.

```ruby
desc "Perform static analysis"
ndepend :analyze do |n|
  n.command = "tools/ndepend/NDepend.Console.exe"
  n.project_file = "source/NDepend/NDepend.ndproj"
  n.parameters = ["/silent"]
end
```

# Required Parameters

## Command
The location of the NDepend console application.

```ruby
n.command = "tools/ndepend/NDepend.Console.exe"
```

## Project File
The location of the NDepend project file.

```ruby
n.project_file = "source/NDepend/NDepend.ndproj"
```

# Optional Parameters

# Guidance
_(none)_