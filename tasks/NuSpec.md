Create a NUSPEC file that conforms to [the NuSpec specification](http://docs.nuget.org/docs/reference/nuspec-reference). 

```ruby
desc "Create a NuSpec for this project"
nuspec :nuspec do |spec|
  spec.output_file = "myproject.nuspec"
  spec.id = "myproject"
  spec.version = "1.0.0"
  spec.authors = ["The Authors"]
  spec.title = "My Project"
  spec.description = "This is the description of my package."
  spec.language = "en-US"
  spec.license_url = "http://example.com/license"
  spec.project_url = "http://example.com"
  spec.dependency "Autofac", "2.4.3.700"
  spec.working_directory = "Build/Deploy"
  spec.file "tools/*.exe", "tools"
  spec.framework_assembly "System.CoreEx", "net40"
  spec.framework_assembly "System.Reactive", "net40"
end
```

# Required Parameters

## Output File
The location of the resulting nuspec file.

```ruby
output_file = "myproject.nuspec"
```

## ID & Version
This is the unique identifier and version associated with the package.

```ruby
id = "myproject"
version = "1.0.0"
```

## Authors
The authors of the package contents (versus the `owners` of the package container itself).

```ruby
authors = ["Some Author"]
```

## Description
A full text description of the package.

```ruby
description = "The package description here."
```

A long-form, line-wrapping description can be provided using Ruby's `heredoc` syntax.

```ruby
description = <<END
This is a really long, multi-line
description of my project.
END
```

# Optional Parameters

## Title
A human friendly title of the package.

```ruby
title = ""
```

## Owners
A list of the package creators.

```ruby
owners = ["John Doe"]
```

## Summary
A summary of the package.

```ruby
summary = "A summary of the package."
```

## Language
A locale ID for the package, such as `en-us`.

```ruby
language = "en-us"
```

## Project URL
A URL for the home page of the package.

```ruby
project_url = "http://myproject.com"
```

## Icon URL
A URL for the image to use as the icon for the package.  

```ruby
icon_url = "http://myproject.com/icon.ico"
```

## License URL
A link to the license that the package is under.

```ruby
license_url = "http://myproject.com/license"
```

## Require License Acceptance
Ensure that the package license is accepted before the package is installed.

```ruby
require_license_acceptance
```

## Tags
A list of tags and keywords that describe the package.

```ruby
tags = ["foo", "bar"]
```

## Copyright
A short copyright statement.

```ruby
copyright = ""
```

## File
Add a file or file(s) to be included in the package. The first parameter accepts [wildcards](http://docs.nuget.org/docs/creating-packages/configuration-file-and-source-code-transformations) according to the rules. And the second identifies the name or directory within the package.

```ruby
file "tools/*.exe", "tools"
```

## Dependency
Add a dependent package by ID and (optional) version, using the normal [version range specification](http://nuget.codeplex.com/wikipage?title=Version%20Range%20Specification).

```ruby
dependency "foo", "~>1.0"
```

## Framework Assembly
Add a framework assembly by name and target framework, including: `net40`, `net35`, `net20`, `mono`, `wp7`.

```ruby
framework_assembly "System.Reactive", "net40"
```

## Pretty Formatting
Write the file with "pretty" whitespace.

```ruby
pretty_formatting
```

# Guidance
_(none)_