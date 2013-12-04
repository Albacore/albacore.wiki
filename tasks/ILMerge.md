ILMerge is a utility from Microsoft Research for merging multiple .NET assemblies into a single .NET assembly.

```ruby
desc "Merge A & B into the Master assembly"
ilmerge :merge => [:build] do |cmd|
  cmd.command = "tools/ILMerge/ILMerge.exe"
  cmd.assemblies = ["bin/AssemblyA.dll", "bin/AssemblyB.dll"]
  cmd.output = "bin/Master.dll"
end
```

# Required Parameters

## Command
The filename & location of the ilmerge executable.

```ruby
m.command = "tools/ILMerge/ILMerge.exe"
```

## Assemblies
A list of all input assemblies, including path, as an array.

```ruby
m.assemblies = ["bin/AssemblyA.dll", "bin/AssemblyB.dll"]
```

## Output
The name of the merged assembly, including path.

```ruby
m.output = "bin/Master.dll"
```

# Optional Parameters

## Target Platform
Set the target platform, we don't know the full list of allowed values.

```ruby
target_platform = "v4"
```

# Guidance
_(none)_