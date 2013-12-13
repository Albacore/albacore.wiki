Unzip files in a ZIP archive.

```ruby
desc "Unzip this killer archive"
unzip :unzip do |zip|
  zip.file = "archive.zip"
  zip.destination = File.dirname __FILE__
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
Where to extract the ZIP archive to.

```ruby
destination = File.dirname __FILE__
```

# Optional Parameters

## Force
Clean the destination.

```ruby
force
```

# Guidance
_(none)_
