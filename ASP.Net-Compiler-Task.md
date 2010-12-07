You can now run the ASP.NET Compiler on your web projects.

<pre><code>aspnetcompiler :precompile do |c|
  c.physical_path = "src/MyWebProject.WebApplication"
  c.target_path = "bin/MyWebProject.WebApplication"
  c.updateable = true
  c.force = true
end
</code></pre> 