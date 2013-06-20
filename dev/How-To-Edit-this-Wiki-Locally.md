The built-in Github wiki is implemented using [gollum][2]. For more complex editing it's possible to *clone* the wiki and work locally.

# Getting Started

1. Clone the wiki repository using the [writeable SSH address][1].

    ``` bash
    $ git clone git@github.com/...
    ```

1. Install the gollum wiki and Markdown markup format gems.

    ``` bash
    $ gem install gollum
    $ gem install rdiscount
    ```

1. Run Bundler to install all of the wiki prerequisites.

    ``` bash
    $ bundle
    ```

1. Start a local gollum webserver on http://127.0.0.1:4567 to preview the latest commited changes. Don't forget to `git commit` before you run gollum!

    ``` bash
    $ bundle exec gollum
    ```

# Wiki Structure

 * `/Home.md` This is the home page that appears when users click on the wiki link for [[Albacore/albacore/wiki | http://github.com/Albacore/albacore/wiki]].
 * `dev/` Pages relating to the development of Albacore.
 * `tasks/` If you have created a new task, please place its documentation in here.

## Task Pages

Each task should have its own page located in `tasks/MyTaskName-Task.ext`.

Images for each project should be placed into the `tasks/images/task-name/` directory.

The sidebar `_Sidebar.md` should be updated with a link to the task.

### Task Page Markdown Template

```text
# Task Name With White Space  (this shows up in the Pages listing as the name of the page)

Description of the task and a diagram to help make it understandable.

[[/tasks/images/task-name/diagram.png]]

# Maven Artifacts

* project-parent
* project
* project-examples

 
# Documentation

## Maven Stable
 ```xml
<dependency>
    <groupId>org.wicketstuff</groupId>
    <artifactId>project</artifactId>
    <version>1.4.14</version>
</dependency>

 ```

## Maven Development

 ```xml
<dependency>
    <groupId>org.wicketstuff</groupId>
    <artifactId>project</artifactId>
    <version>1.4-SNAPSHOT</version>
</dependency>

<repository>
  <id>wicketstuff-core-snapshots</id>
  <url>ttps://oss.sonatype.org/content/repositories/snapshots</url>
  <snapshots>
    <enabled>true</enabled>
  </snapshots>    
</repository>
 ```

## Java
 ```java

// Example in Java of how the component can be used.
 ```

## HTML
 ```html
<!-- HTML example of how the component can be attached to markup -->
<div wicket:id="grid"></div>
 ```

# Project Maintainers

The list of task maintainers or it could list historical contributors.

```

## Page Links

```text
[[ Link Label | Link ]]
```

The natural language version that you want displayed for the link is the first
 part. The actual link is the second part.  

There is a single page namespace in Gollum so the second part if it is a page
is the name of the page with dashes replacing spaces and no path info and no 
file extension.

For example: Here is the [[AssemblyInfo Task | AssemblyInfo-Task ]] link.

```text
[[AssemblyInfo Task | AssemblyInfo-Task ]]
```

* `AssemblyInfo Task` is the label we want shown for the link.
* `AssemblyInfo` is the name of the page we are linking to.  On the filesystem the path to the file is `/tasks/AssemblyInfo-Task.md` but due to the single namespace we can refer to it directly.

## Image Example

Image resources can also be placed into any location in the directory structure.  I would recommend an `images` directory at each level in the heirarchy to keep things seperated.

They can then be referred to using an absolute name like: 
```text
[[http://albacorebuild.net/images/AlbacoreLogo3.png]]
```

Which renders like this:

[[http://albacorebuild.net/images/AlbacoreLogo3.png]]


 [1]: https://github.com/Albacore/albacore/wiki/_access
 [2]: https://github.com/gollum/gollum#gollum----a-wiki-built-on-top-of-git