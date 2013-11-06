Use the Assembly Info task to simplify creation or versioning of an `AssemblyInfo` file for all .NET project types. This task includes a set of built-in, optional properties corresponding to commonly set attributes.

```ruby
desc "Create a sample assembly info file"
assemblyinfo :assemblyinfo do |asm|
  asm.version = "0.1.2.3"
  asm.company_name = "ACME"
  asm.product_name = "FooBar"
  asm.title = "The Foo Assembly"
  asm.description = "A useful description of the assembly."
  asm.copyright = "(c) 2013 by ACME"
  asm.custom_attributes = {
    :FooAttribute => "foo", 
    :BarAttribute => "bar" 
  }
  asm.output_file = "source/AssemblyInfoExample.cs"
end
```

# Required Parameters

## Output File
The output file is the name and location of the file that will have the assembly information and attributes written to it. The file with either be created, or overwritten.

```ruby
asm.output_file = "source/CommonAssemblyInfo.cs"
```

## Input File
The input file is the name and location of an existing file that contains assembly information and attributes to be written to the output file. Each attribute can be overridden using the built in properties of this task.

```ruby
asm.input_file = "source/CommonAssemblyInfo.cs"
```

# Optional Parameters

## Version & File Version
The assembly or file version information. Typically, a "#.#.#.#" format, but can be any valid .NET version format.

```ruby
asm.version = "1.0.0.0"
asm.file_version = "1.0.0.0"
```

## Company Name, Product Name, Copyright, & Trademark
The name of the company that owns the assembly, the name of the product that it belongs to, the copyright date/holder, and any trademark that may exist.

```ruby
asm.company_name = "ACME"
asm.product_name = "Foo Suite"
asm.copyright = "(c) 2013 by ACME"
asm.trademark = "Foo Suite (tm)"
```

## Title & Description
The title of the assembly differentiates the assembly's name from the product's name.

```ruby
asm.title = "Widget Factory"
asm.description = "Builds the Widgets from configuration settings"
```

## Com Visible & Com GUID
Determines whether or not an assembly is visible to the COM system, through COM interop.

```ruby
asm.com_visible = true
asm.com_guid = "00000000-0000-0000-0000-000000000000"
```

# Language & Language Engine
Choose an output language: `F#`, `C#`, `C++.Net`, `VB.Net`

```ruby
asm.lanugage = "VB.Net"
```

Alternatively, provide a language engine explicitly: `FSharpEngine`, `CSharpEngine`, `CppCliEngine`, `VbNetEngine`

```ruby
asm.lang_engine = VbNetEngine.new
```

## Custom Attributes
This allows you to have more creative control over the data that ends up in the parameters for the attribute, if any data is needed at all. You can specify multiple custom attributes through a hash literal. The key of the hash will be used as the attribute's class name. The value of the hash will be used as the parameter that is passed into the attribute constructor. 

```ruby
asm.custom_attributes = {
  :FooAttribute => "foo", 
  :BarAttribute => "bar" 
}
```

The example above will produce the following for a C# assembly info

```csharp
[assembly: FooAttribute("foo")]
[assembly: BarAttribute("bar")]
```

You can specify `nil` for a custom attribute value to generate no parameters in the constructor. For example, this

```ruby
asm.custom_attributes = { :EmptyAttribute => nil }
```

generates

```csharp
[assembly: EmptyAttribute()]
```

You can specify literal values, without quotes, for a custom attribute, too. For example, this

```ruby
asm.custom_attributes = { :BooleanAttribute => true }
```

generates

```csharp
[assembly: BooleanAttribute(true)]
```

## Namespaces
By default, the following namespaces are imported: `System.Reflection`, `System.Runtime.InteropServices`. You can specify more, as an array, using the namespaces property.

```ruby
asm.namespaces = [
  "Acme.FooBar.SomeNamespace",
  "Acme.BarBaz.SomeOtherNamespace"
]
```

# Guidance

## Existing AssemblyInfo Files
If you have an existing, common assembly info file it probably has all of the company, description, and copyright information stored in it already. You probably only want to overwrite the version and file version. Just supply the same filename/location for the input and output file. Any property specified will be overwritten, the rest of the file will remain unchanged.

```ruby
assemblyinfo :assemblyinfo do |asm|
  asm.input_file = "source/CommonAssemblyInfo.cs"
  asm.output_file = "source/CommonAssemblyInfo.cs"
  asm.version = "1.0.0.0"
end
```