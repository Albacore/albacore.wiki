It's now easier than ever to create your own tasks that take advantage of the Albacore infrastructure.

# Arbitrary Ruby Tasks

Start with the following skeleton of a standard Ruby class (in or out of a module, we don't follow good module guidelines here). I'll explain what each part is for and show you where to put your custom code.

```ruby
require "albacore"

class Foo
  include Albacore::Task

  attr_accessor :bar, :baz

  def initialize(bar = "whatever")
    @bar = bar
  end

  def execute()
    @logger.debug "tell me something interesting"
    # ... do something with your attributes! ...
  end
end
```

Now, for the breakdown...

 * `require "albacore"` - ensures you have the Albacore library loaded
 * `class Foo` - the down-cased name of your class will be your task name (for example, `foo :foo do; end`)
 * `include Albacore::Task` - does all of the magic Albacore infrastructure stuff (including making a task name out of your class's name)
 * `attr_accessor :bar, :baz` - the properties the user will set in the declaration of your task in their `Rakefile`
 * `def initialize()` - must have a parameterless, or all optional parameters, constructor.
 * `def execute()` - parameterless `execute` method will be run by the Albacore infrastructure
 * `@logger` - you have access to a logger, thanks to the `include`

# Command-Line Tasks
