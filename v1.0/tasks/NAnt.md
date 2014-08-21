Call NAnt tasks from within your rakefile.

```ruby
desc "Run a sample build"
nant :build do |cmd|
  cmd.command = "path/to/nant"
  cmd.build_file = "path/to/buildfile"
  cmd.properties = {:debug => true, "build.mode" => :fast}
  cmd.targets = [:Clean, :Build, :Specs]
end
```

# Required Parameters

## Command
The location of the nant command line application.

```ruby
command = "path/to/nant"
```

# Optional Parameters

## Build File

The nant build file that specifies the target(s) you want to run. If you don't provide a valid nant build file, nant will try to use the first *.build file it finds in the current directory.

```ruby
build_file = "path/to/buildfile"
```

## Properties

Any valid NAnt command line property, as a hash literal.

```ruby
properties = {:foo => "foo", :bar => "bar"}
```

## Targets

Any valid target for your NAnt build file, as an array.

```ruby
targets = [:rebuild]
```

## No Logo

Hide the startup banner.

```ruby
no_logo
```

# Guidance
_(none)_