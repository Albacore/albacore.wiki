_I'm slowly taking over this page for all Albacore 1.0 "global" configuration information_

Configure Albacore and tasks in a centralized location, ensuring you do not have to repeat configuration for individual tasks.

# Global Configuration

# Logging

# YAML Configuration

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
