The [`Albacore::Solution`](http://www.rubydoc.info/gems/albacore/2.3.1/Albacore/Solution) class encapsulates data stored in `.sln` files.

```ruby
require 'albacore/solution'

solution = Albacore::Solution.new('C:/dotnet/solution.sln')

projects = solution.projects
```