Unzip files in a ZIP archive.

```ruby
desc "Unzip this killer archive"
unzip :unzip do |zip|
  zip.file = "archive.zip"
  zip.destination = "path/to/foo"
  zip.force
end
```

# Required Parameters

## File
The source ZIP archive filename.

```ruby
file = "archive.zip"
```

## Destination
Where to extract the ZIP archive to. For the current directory, which should be the directory containing the rakefile, use `"."`. If you've managed to change directories, use `File.dirname __FILE__` to find the rakefile directory, instead.

```ruby
destination = "path/to/foo"
```

# Optional Parameters

## Force
Overwrite existing files at the extraction destination.

```ruby
force
```

# Guidance
_(none)_
