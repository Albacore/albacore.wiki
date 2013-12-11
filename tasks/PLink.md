Connect to a remote PuTTY SSH Server and execute commands.

```ruby
plink :unpack do |cmd|
  cmd.command = "path/to/plink.exe"
  cmd.host = "mywebserver"
  cmd.port = "1234"
  cmd.user = "username"
  cmd.key = "path/to/keyfile"
  cmd.commands = [
    "cd /webapp/", 
    "unzip website.zip"
  ]
end
```

# Required Parameters

## Command
The path to the plink application.

```ruby
command = "path/to/plink.exe"
```

## Host
The remote host to connect to.

```ruby
host = "mywebserver"
```

## Commands
The commands to execute on the remote host.

```ruby
commands = [
  "cd /webapp/", 
  "unzip website.zip"
]
```

# Optional Parameters

## Port
The port on the remote host to connect to (defaults to `22`, the SSH port)

```ruby
port = 1234
```

## User
The user to connect as on the remote host.

```ruby
user = "username"
```

## Key
The path to the key for connecting securely to the remote host.

```ruby
key = "path/to/keyfile"
```

## Verbose
Run plink with verbose output.

```ruby
verbose
```

# Guidance
_(none)_