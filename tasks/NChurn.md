Run [NChurn](http://github.com/jondot/nchurn) on your repository. This task can be beneficial to use in addition to your code health reporting, whether it is coverage, tests and so on.

```ruby
desc "Check the churn on this repository"
nchurn :churn do |cmd|
  cmd.command = "tools/nchurn/nchurn.exe"
  cmd.input = "file.txt"
  cmd.output = "out/churn-#{version}.txt"
  cmd.from = (DateTime.now - 3) #=> 3 days ago
  cmd.churn = 4
  cmd.churn_precent = 30
  cmd.top = 10
  cmd.report_as = :xml
  cmd.env_path = "c:/tools"
  cmd.adapter = :git
  cmd.exclude = "exe"
  cmd.include = "foo"
end
```

# Required Parameters

## Command
The location of the nchurn.exe application.

```ruby
command = "tools/nchurn/nchurn.exe"
```

# Optional Parameters

# Guidance

## Reporting for CI
Typically under CI you would want to use XML reporting with an XSLT, either one of your own or one provided.

```ruby
report_as :xml
output = "out/churn.xml"
```
