Unzip files in a ZIP archive.

```ruby
desc "Unzip this killer archive"
unzip :unzip do |unzip|
  unzip.file = "archive.zip"
  unzip.destination = File.dirname __FILE__
  unzip.force
end
```

# Required Parameters

## File
The source ZIP archive filename.

```ruby
unzip.file = "archive.zip"
```

## Destination
Where to extract the ZIP archive to.

```ruby
unzip.destination = File.dirname __FILE__
```

# Optional Parameters

## Force
Clean the destination.

```ruby
zip.force
```

# Guidance