Run jagregory's docu console application to create csharp project documentation.

```ruby
desc "Generate project documentation"
docu :doc => [:build] do |cmd|
  cmd.command = "path/to/docu"
  cmd.assemblies = FileList["wildard/path/to/assemblies"]
  cmd.xml_files = FileList["wildcard/path/to/xml/files"]
end
```

# Required Parameters

## Command
The location of the docu console application.

```ruby
command = "path/to/docu"
```

# Optional Parameters

## Assemblies
The assemblies to document.

```ruby
assemblies = FileList["wildard/path/to/assemblies"]
```

## XML Files
Some sort of XML files to process (I can't find documentation on this option).

```ruby
xml_files = FileList["wildard/path/to/xml/files"]
```

# Guidance
_(none)_