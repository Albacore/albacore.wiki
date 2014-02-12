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
  config.msbuild.command = File.join(ENV["PROGRAMFILES"], "Microsoft/MSBuild/bin/msbuild.exe")
end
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

# Archive/Rewrite

h2. Setting Configuration Options

You can define a configuration block in your rakefile and provide default values to the parameters of any task that you wish. 

For example:

<pre><code>Albacore.configure do |config|
  config.nunit.command = "tools/nunit/nunit-console.exe"
  config.msbuild.targets = [:clean, :build]
end
</code></pre>

This will set the <code>.command</code> attribute of every nunit task that you create. 

If you want to set multiple values of a given task, you can provide a block for that task's configuration section:

<pre><code>Albacore.configure do |config|
  config.msbuild do |msb|
    msb.command = "..."
    msb.targets = [...]
    msb.log_level = :verbose
  end
end
</code></pre>

h2. Overriding Configuration For Specific Instances

If you need to override the value specified for a specific instance of a task, you can still provide the value for that task. Just set the attribute in the task instance as you normally would.

</code></pre>
