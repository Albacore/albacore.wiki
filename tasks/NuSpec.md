Create a NUSPEC file that conforms to [the NuSpec specification](http://nuget.codeplex.com/wikipage?title=Nuspec%20Format). 

```ruby
desc "Create a NuSpec for this project"
nuspec :nuspec do |n|
  n.id = "myproject"
  n.version = "1.0.0"
  n.authors = ["The Authors"]
  n.title = "My Project"
  n.description = "This is the description of my package."
  n.language = "en-US"
  n.license_url = "http://example.com/license"
  n.project_url = "http://example.com"
  n.dependency "Autofac", "2.4.3.700"
  n.working_directory = "Build/Deploy"
  n.output_file = "myproject.nuspec"
  n.file "tools/*.exe", "tools"
  n.framework_assembly "System.CoreEx", "net40"
  n.framework_assembly "System.Reactive", "net40"
end
```

# Required Parameters

## ID & Version
This is the unique identifier and version associated with the package.

```ruby
n.id = "myproject"
n.version = "1.0.0"
```

## Authors
An array of the authors of the package code (versus the package `owners`).

```ruby
n.authors = ["Some Author"]
```

## Description
A full text description of the package.

```ruby
n.description = <<END
This is a really long, multi-line
description of my project.
END
```

# Optional Parameters

## Title
A human friendly title of the package.

## Owners
A comma separated list of the package creators.

## Summary
A summary of the package.

## Language
A locale ID for the package, such as en-us

## Project URL
A URL for the home page of the package.

## Icon URL
A URL for the image to use as the icon for the package.  

## License URL
A link to the license that the package is under.

## Require License Acceptance
A boolean value that specifies whether the client needs to ensure that the package license is accepted before the package is installed.

## Tags
A space delimited list of tags and keywords that describe the package.

## Copyright
A short copyright statement

## File
Add a file or file(s) to be included in the package. The first parameter accepts [wildcards](http://docs.nuget.org/docs/creating-packages/configuration-file-and-source-code-transformations) according to the rules. And the second identifies the name or directory within the package.

```ruby
n.file "tools/*.exe", "tools"
```

## Dependency
Add a dependent package by ID and (optional) version, using the normal [version range specification](http://nuget.codeplex.com/wikipage?title=Version%20Range%20Specification).

```ruby
n.dependency "foo", "~>1.0"
```

## Framework Assembly
Add a framework assembly by name and target framework, including: `net40`, `net35`, `net20`, `mono`, `wp7`.

```ruby
n.framework_assembly "System.Reactive", "net40"
```
