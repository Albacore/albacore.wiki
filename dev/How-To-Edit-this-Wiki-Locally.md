The built-in Github wiki is implemented using [gollum][2]. For more complex editing it's possible to *clone* the wiki and work locally.

# Getting Started

1. Clone the wiki repository using the [writeable SSH address][1].

    ```bash
    $ git clone git@github.com/...
    ```

1. Install the gollum wiki and Markdown markup format gems.

    ```bash
    $ gem install gollum
    $ gem install rdiscount
    ```

1. Run Bundler to install all of the wiki prerequisites.

    ```bash
    $ bundle
    ```

1. Start a local gollum webserver on http://127.0.0.1:4567 to preview the latest commited changes. Don't forget to `git commit` before you run gollum!

    ```bash
    $ bundle exec gollum
    ```

# Wiki Structure

 * `/Home.md` -- The home page that appears when users click on [the wiki link][3].
 * `dev/` -- Pages relating to the development of Albacore.
 * `tasks/` -- Detailed documentation of each task.

## Task Pages

 * Each task should have its own page located in `tasks/MyTaskName-Task.ext`.
 * Images for each project should be placed into the `tasks/images/task-name/` directory.
 * The sidebar `_Sidebar.md` should be updated with a link to the task.

Follow the Markdown template below for each task page.

```text
# The Task Name

A description of the task and a sample of the task using the most likely properties.

```ruby
customtask :name do |x|
  x.some_property = 'some/path/value'
  x.another_property = 'foo'
end
```  

```

## Page Links

```text
[[ Link Label | Link ]]
```

The natural language version that you want displayed for the link is the first  part. The actual link is the second part. There is a single page namespace in Gollum so the second part if it is a page is the name of the page with dashes replacing spaces and no path info and no file extension.

For example: Here is the [[AssemblyInfo Task | AssemblyInfo-Task ]] link.

```text
[[AssemblyInfo Task | AssemblyInfo-Task ]]
```

 * `AssemblyInfo Task` is the label we want shown for the link.
 * `AssemblyInfo` is the name of the page we are linking to.  On the filesystem the path to the file is `/tasks/AssemblyInfo-Task.md` but due to the single namespace we can refer to it directly.

## Image Example

Image resources can also be placed into any location in the directory structure.  I would recommend an `images` directory at each level in the hierarchy to keep things separated. They can then be referred to using an absolute name like: 

```text
[[http://albacorebuild.net/images/AlbacoreLogo3.png]]
```

Which renders like this:

[[http://albacorebuild.net/images/AlbacoreLogo3.png]]


 [1]: https://github.com/Albacore/albacore/wiki/_access
 [2]: https://github.com/gollum/gollum#gollum----a-wiki-built-on-top-of-git
 [3]: http://github.com/Albacore/albacore/wiki