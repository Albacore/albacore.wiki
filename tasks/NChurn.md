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

## Input & Adapter
Get input from a file instead of a revision system query.

```ruby
input = "file.txt"
```

You should specify the correct revision system: `auto` (default), `tfs`, `svn`, `git`, `hg`.

```ruby
adapter = :git
```

## Output & Report As
Output to the specified file in one of the supported styles: `table` (default), `xml`, `csv`.

```ruby
report_as = :xml
output = "out/churn-#{version}.txt"
```

## From
Past date to calculate churn (we will format a proper Ruby `DateTime`).

```ruby
from = (DateTime.now - 3) #=> 3 days ago
```

## Churn OR Churn Percent
Minimal churn or a churn percentage, but not both, please.

```ruby
churn = 4
churn_precent = 30
```

## Top
Return this number of records.

```ruby
top = 10
```

## Env Path
Add this path to your environment's `PATH`, to access tools, like `svn.exe`.

```ruby
env_path = "c:/tools"
```

## Exclude & Include
Exclude and/or include resources using these wildcards or regexps.

```ruby
exclude = "exe"
include = "foo"
```

# Guidance

## Reporting for CI
Typically, under CI, you would want to use XML reporting with an XSLT, either one of your own or one provided.

```ruby
report_as = :xml
output = "out/churn.xml"
```
