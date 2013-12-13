Run jagregory's docu console application to create csharp project documentation.

```ruby
desc "Generate project documentation"
docu :doc => [:build] do |cmd|
  cmd.command = "path/to/docu.exe"
  cmd.assemblies = FileList["bin/Release/MyProject.*.dll"]
  cmd.xml_files = FileList["source/**/bin/Release/*Docs*.xml"]
end
```

# Required Parameters

## Command
The location of the docu console application.

```ruby
command = "path/to/docu.exe"
```

# Optional Parameters

## Assemblies
The assemblies to document.

```ruby
assemblies = FileList["bin/Release/MyProject.*.dll"]
```

## XML Files
Some sort of XML files to process (I can't find documentation on this option).

```ruby
xml_files = FileList["source/**/bin/Release/*Docs*.xml"]
```

# Guidance
