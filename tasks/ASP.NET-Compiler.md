You can run the ASP.NET Compiler on your web projects.

```ruby
desc "Compile the website"
aspnetcompiler :compile => [:build] do |x|
  x.physical_path = "source/MyWebApplication"
  x.target_path = "bin/MyWebApplication"
  x.updateable = true
  x.force = true
end
```

# Required Parameters
_(none)_

# Optional Parameters

## Physical Path
Specifies the physical path of the application to be compiled. If this parameter is missing, the IIS metabase is used to locate the application.

```ruby
physical_path = "source/MyWebApplication"
```

## Virtual Path
The virtual path of the application to be compiled. If the Physical Path specified, the physical path is used to locate the application. Otherwise, the IIS metabase is used, and the application is assumed to be in the default site.

```ruby
virtual_path = "/foo"
```

## Target Path
Specifies the physical path to which the application is compiled. If not specified, the application is precompiled in-place.

```ruby
target_path = "bin/MyWebApplication"
```

## Updateable
If true, the precompiled application will be updateable.

```ruby
updateable = true
```

## Force
If true, the task will overwrite the target directory if it already exists. Existing contents are lost. 

```ruby
force = true
```

## Clean
If true, the precompiled application will be built clean. Any previously compiled components will be recompiled. 

```ruby
clean = true
```

## Debug
If true, the strong-name assembly will allow partially trusted callers.

```ruby
debug = true
```

## Delay Sign
If true, the assembly is not fully signed when created.

```ruby
delay_sign = true
```

## Fixed Names
If true, the compiled assemblies will be given fixed names.

```ruby
fixed_names = true
```

# Guidance
_(none)_