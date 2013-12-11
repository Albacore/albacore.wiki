Connect to a remote PuTTY SSH Server and execute commands.

```ruby
plink :unpack do |cmd|
  cmd.command = "path/to/plink.exe"
  cmd.host = "mywebserver"
  cmd.port = "1234"
  cmd.user = "username"
  cmd.key = "path/to/keyfile"
  cmd.remote_commands = ["cd /webapp/", "unzip website.zip"]
end
```

# Required Parameters


# Optional Parameters


# Guidance
_(none)_