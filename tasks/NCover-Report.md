Verify minimum code coverage and get more detailed reports for your CI build, through NCover 3's NCover Reporting app. 

```ruby
desc "Check code coverage stats"
ncoverreport :coveragereport => [:build, :coverage] do |cmd|
  cmd.command = "tools/ncover/NCover.Reporting.exe"
  cmd.coverage_files = ["out/coverage.xml"]
  cmd.reports = [
    NCover::FullCoverageReport.new(:output_path => "out")
  ]
  cmd.required_coverage = [
    NCover::BranchCoverage.new(:minimum => 90, :item_type => :Class),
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
The reports that you want to run against the specified coverage files: `NCover::FullCoverageReport` & `NCover::SummaryReport`.

```ruby
reports = [
  NCover::FullCoverageReport.new(:output_path => "out")
]
```

### Output Path
The path for this report.

```ruby
:output_path => "out"
```

### Report Type
The report type: `:Html` & `:Xml`. This is already set in the concrete report types provided.

```ruby
:report_type => :Html
```

## Required Coverage
The required level of code coverage: `NCover::SymbolCoverage`, `NCover::BranchCoverage`, `NCover::MethodCoverage`, and `NCover::CyclomaticComplexity`. Properties may be passed in the constructor as a hash parameter

```ruby
required_coverage = [
  NCover::BranchCoverage.new(:minimum => 90, :item_type => :Class)
  NCover::CyclomaticComplexity.new(:maximum => 50, :item_type => :Class)
]
```

### Minimum
The minimum code coverage to meet or the task will fail, the default is zero (0). Applicable for Symbol, Branch, and Method coverage.

```ruby
:minimum => 90
```

### Maximum
The maximum complexity allowed or the task will fail. Applicable only to Cyclomatic Complexity.

```ruby
:maximum => 50
```

### Item Type
How the coverage data is aggregated and reported: `:View` (default), `:Namespace`, `:Module`, `Class`. Applicable to all coverage types.

```ruby
:item_type => :Class
```

# Optional Parameters

## Filters
Post-coverage exclusions for filtering the coverage results: `NCover::AssemblyFilter`, `NCover::NamespaceFilter`, `NCover::ClassFilter`, `NCover::MethodFilter`, & `NCover::DocumentFilter`.

```ruby
filters = [
  NCover::AssemblyFilter.new(:filter => "myproject\\*")
]
```

### Filter
The text, wildcard pattern, or regex content for the filter.

```ruby
:filter => "myproject\\*"
```

### Filter Type
The filter type: `:exclude` (default), `:include` (only in NCover Complete).

```ruby
:filter_type => :exclude
```

### Is Regex
Tells NCover if the filter data is a regexp: `true` or `false` (default).

```ruby
:is_regex => true
```

# Guidance 
_(none)_