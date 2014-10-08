Enables nuget restore throughout the solution.

``` ruby
nugets_restore :restore do |p|
  p.out       = 'src/packages'       # required
  p.exe       = 'tools/NuGet.exe'    # required
  p.list_spec = '**/packages.config' # optional
  p.username  = 'my user'            # optional
  p.password  = 'my pass'            # optional
  p.exclude_version                  # exclude version number in directory name where NuGet package will be restored
end
```
