_I'm slowly taking over this page for all Albacore 1.0 "global" configuration information_

Configure Albacore and tasks in a centralized location, ensuring you do not have to repeat configuration for individual tasks.

# Logging

You can configure a global logging level in the Albacore global configuration block. The only option is `:verbose`, actually. Any other value sets it back to "normal". Generally, the reason to set `:verbose` is to see the exact command that is being executed for one of the CLI tasks.

```ruby
Albacore.configure do |config|
  config.log_level = :verbose
end
```

Apparently, you can control the log level of each task, individually.

```ruby
foo :foo do |cmd|
  foo.command = "path/to/foo"
  foo.log_level = :verbose
end
```

# Global Task Configuration

You can set default configurations for a task-type in the Albacore global configuration block (`nunit` is a "type" and `nunit :foo do; end` is a "declaration" or an "instance" of a task, if you will). Any specific configuration in a task declaration will override these defaults.

```ruby
Albacore.configure do |config|
  config.msbuild.command = File.join(ENV["PROGRAMFILES"], "Microsoft Build Tools/bin/msbuild.exe")
end
```

Now, any task declaration of that type will have the configuration set already, so

```ruby
msbuild :foo do |cmd|
  # ...
end
```

Does not need a `command` property and, in fact, it will evaluate to the value from the global block

```ruby
command #=> "C:/Program Files/Microsoft Build Tools/bin/msbuild.exe"
```

# YAML Configuration

Most tasks can be configured via an external YAML file. The main scenario is when you want to check-in the `Rakefile`, but use per-environment configurations. For example, you could use YAML configuration to control connection strings on database tasks (local machine vs. build server).

Albacore will automatically search for a configuration files named after the down-cased task name being executed. If it finds one, it will auto-configure the task, then apply any configuration from the task declaration.

For example, given the following task declaration

```ruby
foo :foo do |cmd|
  cmd.command = "path/to/foo"
  cmd.connection = "override-connection"
end
```

And the following configuration file, `foo.yml`

```ruby
---
connection: "my-connection"
```

The resulting configuration will be 

```ruby
command    #=> "path/to/foo"
connection #=> "override-connection
```

You can call also call the `configure` method to explicitly provide a configuration file.

```ruby
foo :foo do |cmd|
  cmd.command = "path/to/foo"
  cmd.configure "path/to/yaml/"
end
```
