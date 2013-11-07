Call NAnt tasks from within your rakefile.

```ruby
desc "Run a sample build"
nant :build do |n|
  n.command = "packages/nant/nant.exe"
  n.build_file = "MySolution.build"
  n.properties = {:debug => true, "build.mode" => :fast}
  n.targets = [:Clean, :Build, :Specs]
end
```

# Required Parameters

## Command
The location of the nant.exe.

```ruby
n.command = "packages/nant/nant.exe"
```

# Optional Parameters

## Build File
The nant build file that specifies the target(s) you want to run. If you don't provide a valid nant build file, nant will try to use the first *.build file it finds in the current directory.

```ruby
n.build_file = "MySolution.build"
```

## Properties
Any valid NAnt command line property, as a hash literal.

```ruby
n.properties = {:foo => "futz", :bar => "batz"}
```

## Targets
Any valid target for your NAnt build file, as an array.

```ruby
n.targets = [:rebuild]
```
