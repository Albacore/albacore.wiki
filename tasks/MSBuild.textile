Simplify calling msbuild.exe

```ruby
desc "Run a simple clean/build"
msbuild :msbuild do |b|
  b.solution = "MySolution.sln"
  b.targets = [:Clean, :Build]
  b.properties = {:Configuration => "Debug"}
end
```

# Required Parameters

## Solution
This is the solution, project, or target/tasks file that you are going to build or run a task from.

```ruby
b.solution = "MySolution.sln"
```

# Optional Parameters

## Targets
You can specify any valid target(s) as an array. The order you write them is the order they are passed to msbuild and it's in charge of execution order.

```ruby
b.targets = [:Rebuild]
```

## Properties
You can specify any valid MSBuild command line property, here, as a hash literal. The most common are `configuration`, `platform`, and `outputpath`, but are completely optional, so do not have built-in properties.

```ruby
b.properties = {
  :Configuration => "Release",
  :Platform => "Any CPU",
  :OutputPath => (File.expand_path "bin/Release")
}
```

When using comma separated property values in JRuby

```ruby
b.properties = {:NoWarn => "0067,0105"}
```

it may yield an error 

> MSBUILD : error MSB1006: Property is not valid"

Spaces may be substituted as a workaround.

```ruby
b.properties = {:NoWarn => "0067 0105"}
```

## Verbosity
Sets the msbuild logging verbosity: `q[uiet]`, `m[inimal]`, `n[ormal]`, `d[etailed]`, and `diag[nostic]`.

```ruby
b.verbosity = :minimal
```

## Logger Module
Sets the msbuild logger. Here is a common setting for the TeamCity msbuild logger (notice the Windows directory separator backslashes are ok here).

```ruby
b.loggermodule = "JetBrains.BuildServer.MSBuildLoggers.MSBuildLogger,C:\TeamCity\buildAgent\plugins\dotnetPlugin\bin\JetBrains.BuildServer.MSBuildLoggers.dll"
```

## No Logo
Hides the startup banner and copyright message.

```ruby
b.nologo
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
b.other_switches = {
  :noconsolelogger => true, 
  :toolsVersion => 3.5
}
```

# Guidance

## Specify .NET Version
You can specify the location of the MSBuild.exe that you wish to use. If you do not provide a location, then the task will default to using the MSBuild.exe that is included in the .NET 4.0 Framework.
