The output task is the declarative way to state all of your typical file operations. For example, when you're creating the zip-able or redistributable package. Typically this step uses `FileUtil`, `mv`'s, `cp`'s.

```ruby
output :output => [:build, :test] do |o|
  o.from "bin/Release"
  o.to "out"
  o.file "LICENSE"
  o.file "README.md"
  o.file "VERSION"
end
```

# Required Parameters

## From & To
The base directories to copy from and to, used in conjunction with the `file` and `dir` methods. The output task will create any path that it needs.

```ruby
o.from "bin/Release"
o.to "out"
```

# Optional Parameters

## File & Dir
The files and directories to copy from the base `from` directory into the base `to` directory. You can rename the file or flatten the path by providing an `:as` option.

```ruby
o.dir "MyWebService"
o.file "README.md"
o.file "Legal/LICENSE.txt", :as => "LICENSE"
```

## ERB
An alternative to the XML transformations provided by the Microsoft tooling.

```ruby
o.erb  "template.config", :as => "other.config", :locals => {:password => "xyz"}
```

# Guidance
