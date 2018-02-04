# `nugets_pack`

This a revamped version that generates [`paket.template`][paket-template] files.

    nugets_pack :create_nugets_quick => [:versioning] do |x|
      x.configuration = Configuration
      x.output  = 'build/pkg'
      x.exe     = '.paket/paket.exe'
      x.version = ENV['NUGET_VERSION']
      x.files   = [ 'src/Suave.Locale/Suave.Locale.fsproj' ]
      x.authors = 'Henrik Feldt'
      x.description = 'An internationalisation WebPart and library for Suave for use with React-Intl or other i18n systems.'
    end

In `.gitignore`:

    paket.template

## Usage

You can set the configuration to any valid `snake_case` property that exists as a `camelCase` property in the [nuspec][nuspec].

Further, you can set the properties in the [`Config`][config] class.

 [paket-template]: https://fsprojects.github.io/Paket/template-files.html
 [nuspec]: https://docs.microsoft.com/en-us/nuget/schema/nuspec#including-content-files
 [config]: https://github.com/Albacore/albacore/blob/master/lib/albacore/task_types/nugets_pack.rb#L14