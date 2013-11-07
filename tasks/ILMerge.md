ILMerge is a utility from Microsoft Research for merging multiple .NET assemblies into a single .NET assembly. It takes a list of two or more assemblies and outputs a single, merged, assembly.

```ruby
desc "Merge A & B into the Master assembly"
ilmerge :merge => [:build] do |m|
  m.command = "tools/ILMerge/ILMerge.exe"
  m.assemblies = ["bin/AssemblyA.dll", "bin/AssemblyB.dll"]
  m.output = "bin/Master.dll"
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
_(none)_

# Guidance
_(none)_