Enables nuget restore throughout the solution.

``` ruby
nugets_restore :restore do |p|
  tc     = 'https://tc.example.com/httpAuth/app/nuget/v1/FeedService.svc/'
  source = OpenStruct.new(:name => 'tc', :uri => tc)
  p.out       = 'src/packages'       # required
  p.exe       = 'tools/NuGet.exe'    # required
  p.list_spec = '**/packages.config' # optional - is default
  p.username  = 'my user'            # optional - if using private repo
  p.password  = 'my pass'            # optional - if using private repo
  p.source    = source               # optional, w/ username n' password above
  #p.source    = 'https://example.com/NuGet.svc' # as an alternative, use string directly, will add MD5 as name
  #p.include_official = true         # optional, default false, but NuGet uses NuGet.Config, or you can...
                                     # ...set the source like above to the official nuget
  p.exclude_version                  # optional (not recommended): exclude version number in directory name where NuGet package will be restored
end
```

As for what sources are used, if you have added sources to your local NuGet installation; either in `%APPDATA%/NuGet` or through Visual Studio or through `~/.config/NuGet/NuGet.Config`. If you've added a source through NuGet.exe, it will have added that source to your global config file at the locations just described.

If you want to only use a single source, ensure that you clean our the 'global state' that NuGet sets, or use paket, which is the default for `albacore init` and ensure `paket.dependencies` only contain the locations you want to be queried.