Enables nuget restore throughout the solution.

``` ruby
nugets_restore :restore do |p|
  tc = 'https://tc.example.com/httpAuth/app/nuget/v1/FeedService.svc/'
  p.out       = 'src/packages'       # required
  p.exe       = 'tools/NuGet.exe'    # required
  p.list_spec = '**/packages.config' # optional - is default
  p.username  = 'my user'            # optional - if using private repo
  p.password  = 'my pass'            # optional - if using private repo
  p.source    = OpenStruct.new(:name => 'tc', :uri => tc) # optional, w/ username n' password above
  p.exclude_version                  # optional (not recommended): exclude version number in directory name where NuGet package will be restored
end
```
