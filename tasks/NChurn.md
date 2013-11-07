Run [NChurn](http://github.com/jondot/nchurn) on your repository. This task can be beneficial to use in addition to your code health reporting, whether it is coverage, tests and so on.

```ruby
desc "Check the churn on this repository"
nchurn :churn do |c|
  c.command = "tools/nchurn/nchurn.exe"
  c.working_directory = "."
  c.input "file.txt"
  c.output "out/churn-#{version}.txt"
  c.from (DateTime.now - 3) #=> 3 days ago
  c.churn 4
  c.churn_precent 30
  c.top 10
  c.report_as :xml
  c.env_path "c:/tools"
  c.adapter :git
  c.exclude "exe"
  c.include "foo"
end
```

# Required Parameters

## Command
The location of the nchurn.exe application.

```ruby
c.command = "tools/nchurn/nchurn.exe"
```

# Optional Parameters

# Guidance

## Reporting for CI
Typically under CI you would want to use XML reporting with an XSLT, either one of your own or one provided.

```ruby
c.report_as :xml
c.output = "out/churn.xml"
```
