ILMerge is a utility from Microsoft Research for merging multiple .NET assemblies into a single .NET assembly.

```ruby
desc "Merge A & B into the Master assembly"
ilmerge :merge => [:build] do |cmd|
  cmd.command = "path/to/ilmerge"
  cmd.assemblies = FileList["wildcard/path/to/assemblies"]
  cmd.output = "path/to/output/assembly"
end
```

# Required Parameters

## Command
The filename & location of the ilmerge executable.

```ruby
m.command = "path/to/ilmerge"
```

## Assemblies
A list of all input assemblies, including path, as an array or Rake `FileList`.

```ruby
m.assemblies = FileList["wildcard/path/to/assemblies"]
```

## Output
The name of the merged assembly, including path.

```ruby
m.output = "path/to/output/assembly"
```

# Optional Parameters

## Target Platform
Set the target platform, we don't know the full list of allowed values.

```ruby
target_platform = "v4"
```

# Guidance

## Wildcards

Ilmerge supports it's own wildcard matching if you provide the `/wildcard` switch and a glob-pattern in one of the `assemblies`. However, we don't support that switch yet, so use Rake `FileList`, which automatically expand to full paths (working around the need to support the wildcard switch, for now).

```ruby
assembiles = FileList["wildcard/path/to/assemblies"]
```