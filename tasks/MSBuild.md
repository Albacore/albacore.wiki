Simplify calling msbuild.exe to build solutions, projects, and targets files.

```ruby
desc "Run a simple clean/build"
msbuild :build do |cmd|
  cmd.solution = "MySolution.sln"
  cmd.targets = [:Clean, :Build]
  cmd.properties = {:Configuration => "Debug"}
end
```

# Required Parameters

## Solution
This is the solution, project, or target/tasks file that you are going to build or run a task from.

```ruby
solution = "MySolution.sln"
```

# Optional Parameters

## Targets
You can specify any valid target(s) as an array. The order you write them is the order they are passed to msbuild and it's in charge of execution order.

```ruby
targets = [:Rebuild]
```

## Properties
You can specify any valid MSBuild property, here, as a hash literal. The most common are `configuration`, `platform`, and `outputpath`, but are completely optional, so do not have built-in properties.

```ruby
properties = {
  :Configuration => "Release",
  :Platform => "Any CPU",
  :OutputPath => (File.expand_path "bin/Release")
}
```

Remember, these are the built-in or custom-defined msbuild properties that get passed into the `/properties:` parameter. This task will create one, quoted property parameter per key/value pair.

```cmd
> msbuild ... /p:"Configuration=Release" /p:Platform="Any CPU" /p:OutputPath="x:/bin/Release"
```

When using comma separated property values in JRuby

```ruby
properties = {:NoWarn => "0067,0105"}
```

it may yield an error 

> MSBUILD : error MSB1006: Property is not valid"

Spaces may be substituted as a workaround.

```ruby
properties = {:NoWarn => "0067 0105"}
```

## Verbosity
Sets the msbuild logging verbosity: `q[uiet]`, `m[inimal]`, `n[ormal]`, `d[etailed]`, and `diag[nostic]`.

```ruby
verbosity = :minimal
```

## Logger Module
Sets the msbuild logger. Here is a common setting for the TeamCity msbuild logger (notice the Windows directory separator backslashes are _necessary_ here because they're passed into the logger using Reflection).

```ruby
logger_module = "JetBrains.BuildServer.MSBuildLoggers.MSBuildLogger,C:\TeamCity\buildAgent\plugins\dotnetPlugin\bin\JetBrains.BuildServer.MSBuildLoggers.dll"
```

## No Logo
Hides the startup banner and copyright message.

```ruby
no_logo
```

## Other Switches
There are many other command line options in msbuild.exe that are either plain switches, like

```batch
/noconsolelogger
```

or switches with values, like

```batch
/toolsVersion:3.5
```

You can provide a hash of these switches and their values as primitives or strings. Items with `true` values will be turned into "plain" switches.

```ruby
other_switches = {
  :noconsolelogger => true, 
  :toolsVersion => 3.5
}
```

# Guidance
_(none)_