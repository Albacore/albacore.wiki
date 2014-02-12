It's now easier than ever to create your own tasks that take advantage of the Albacore infrastructure.

# Arbitrary Ruby Tasks

Start with the following skeleton of a standard Ruby class (in or out of a module, we don't follow good module guidelines here). I'll explain what each part is for and show you where to put your custom code.

```ruby
require "albacore"

class Foo
  include Albacore::Task

  attr_accessor :bar, :baz

  def initialize()
    @bar = "whatever"
  end

  def execute()
    @logger.debug "tell me something interesting"
    # ... do something! ...
  end
end
```

Now, for the breakdown...

 * `require "albacore"` - load the entire Albacore library
 * `class Foo` - this will become the name of your custom task (down-cased)
 * `include Albacore::Task` - magic Albacore infrastructure stuff
 * `attr_accessor :bar, :baz` - user configurable properties 
 * `def initialize()` - a parameterless constructor is required, default values can be assigned in the body of the constructor
 * `def execute()` - a parameterless `execute` method is required and will be run by Albacore
 * `@logger` - comes along with the `include`

# Command-Line Tasks
