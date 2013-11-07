Package files into a ZIP archive.

```ruby
zip :zip do |zip|
  zip.directories_to_zip = ["lib", "spec"]
  zip.additional_files = ["README.md"]
  zip.output_file = "source.zip"
  zip.output_path = File.dirname __FILE__
  zip.exclusions = [/_PublishedWebsites/, /\.pdb$/]
end
```

# Required Parameters

## Directories to Zip
An array of directories to be included in the archive.

```ruby
zip.directories_to_zip = ["lib", "spec"]
```

## Output File
The filename of the resulting ZIP archive.

```ruby
zip.output_file = "source.zip"
```

# Optional Parameters

## Additional Files
While zipping complete directories solves one problem, there are times when you need to include other files such as release notes within the zip as well. 

```ruby
zip.additional_files = ["README.md", "LICENSE"]
```

## Output Path
If no path provided, the first path provided for directories_to_zip property will be used. 

```ruby
zip.output_path = "out"
```

## Exclusions
Exclude files matching one of the given exclusion pattern (`Regexp`s).

```ruby
zip.exclusions = [/_PublishedWebsites/, /\.pdb$/]
```

## Flatten Zip
Ignore the directory structure of the input directories.

```ruby
zip.flatten_zip
```

# Guidance