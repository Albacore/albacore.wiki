Run SQL scripts & commands using SQL Server's sqlcmd.exe application. This task only supports a subset of commonly used commands, please contribute more!

```ruby
desc "Create the initial R1 database"
sqlcmd :create do |sql|
  sql.command = "path/to/sqlcmd.exe"
  sql.server = "MyServer"
  sql.database = "MyDatabase"
  sql.username = "MyUser"
  sql.password = "SecretPassword"
  sql.variables = {:db_name => "Albacore"}
  sql.scripts = ["create.sql", "update.sql"]
end
```

# Required Parameters

## Command
The location of the sqlcmd executable.

```ruby
sql.command = "path/to/sqlcmd.exe"
```

# Optional Parameters

## Server & Database
The name of the server and database to connect to and use.

```ruby
sql.server = "MyServer"
sql.database = "MyDatabase"
```

## Username & Password OR Trusted Connection
The username and password to connect as.

```ruby
sql.username = "Someone"
sql.password = "FooBar"
```

Or, you can login with Windows integrated security

```ruby
sql.trusted_connection = true
```

## Variables
A set of "[command substitution](http://msdn.microsoft.com/en-us/library/ms162773.aspx)" variables to pass to sqlcmd.

```ruby
sql.variables = {:foo => "bar", :boo => "baz"}
```

## Scripts
The [script files](http://msdn.microsoft.com/en-us/library/ms162773.aspx) for sqlcmd to execute.

```ruby
sql.scripts = ["script1.sql", "script2.sql"]
```
