Verify minimum code coverage and get more detailed reports for your CI build, through NCover 3's NCover Reporting app. 

```ruby
desc "Check code coverage stats"
ncoverreport :coveragereport => [:build, :coverage] do |cmd|
  report = NCover::FullCoverageReport.new
  report.output_path = "out"

  cmd.command = "tools/ncover/NCover.Reporting.exe"
  cmd.coverage_files = ["out/coverage.xml"]
  cmd.reports = [report]
  cmd.required_coverage = [
    NCover::SymbolCoverage.new(:minimum => 90),
    NCover::BranchCoverage.new(:minimum => 90, :item_type => :Class),
    NCover::MethodCoverage.new(:minimum => 100),
    NCover::CyclomaticComplexity.new(:maximum => 30, :item_type => :Class)
  ]
end
```

# Required Parameters

## Command
The location of the NCover.Reporting.exe executable.

```ruby
command = "tools/ncover/NCover.Reporting.exe"
```

## Coverage Files
An array of XML coverage files that were produced by the [[NCover console]] task.

```ruby
coverage_files = ["out/coverage.xml"]
```

## Reports
An array of reports that you want to run against the specified coverage files. You can run multiple reports in a single execution. Reports include (HTML only): `NCover::FullCoverageReport` & `NCover::SummaryReport`.

```ruby
report = NCover::FullCoverageReport.new
report.output_path = "out"

reports = [report]
```

## Required Coverage
The required level of code coverage for the various metrics that NCover supports: `NCover::SymbolCoverage`, `NCover::BranchCoverage`, `NCover::MethodCoverage`, and `NCover::CyclomaticComplexity`. 

```ruby
required_coverage = []
```

 * Symbol, branch, & method coverage should have a `:minimum` value. If none is specified, zero (0) is assumed, which will allow any level of coverage to pass. If the minimum is not met, the task will fail. 

 * Cyclomatic complexity requires a `:maximum` value that, if not met, fails the task.

 * You may specify a coverage `:item_type`: `:View`, `:Namespace`, `:Module`, `Class`. The default, `:View`, aggregates all coverage data into a single value and reports on it directly.


# Optional Parameters

## Filters

```ruby
filters = []
```

# Guidance 
_(none)_