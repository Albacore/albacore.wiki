Connect to a remote PuTTY SSH Server and execute commands.

```ruby
plink :unpack do |p|
  p.command = "path/to/plink.exe"
  p.host = "mywebserver"
  p.port = "1234"
  p.user = "username"
  p.key = "path/to/keyfile"
  p.remote_commands = ["cd /webapp/", "unzip website.zip"]
end
```

# Required Parameters

# Optional Parameters

# Guidance