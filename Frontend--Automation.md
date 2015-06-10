Agent 5 leverages multiple automation tools to make development easier and
faster. This document will give an overview of the tools we use and how to use
them.

## npm

npm is the javascript package manager for NodeJS. It is inlcuded when you
install NodeJS on your computer. We use this tool to install dependencies that
our app relies on to run properly. These dependencies are listed in the
`package.json` file.

### Using npm

Agent 5 makes using npm very straight-forward. Since we already have our
dependencies listed in the `package.json` file, all that's needed is running the
command `npm install`. That will retrieve all the code that Agent 5 from npm's
servers. To learn more about npm, please visit the [npm docs](https://www.npmjs.org/doc/).

## Gulp

Gulp is a javascript task automation tool. It allows us to define custom tasks and run them concurrently. These tasks can include copying asset files to a dist directory, compiling our LESS files into css, and others. Gulp is automatically run with `rake` and can also be run via `npm run build`.

To use gulp from the command line directly, which is required for development, you need to run `npm install -g gulp`.

### Using Gulp

Agent 5 has built-in gulp tasks that aid in development. If another task is needed, gulp's [website](http://gulpjs.com/) is a great place to start.

### Agent 5 Gulp Tasks

- `gulp` - Copies files to the dist directory and compile the LESS stylesheets
- `gulp less` - Compiles the LESS stylesheets content to the correct directory
- `gulp test` - Runs jshint and frontend unit tests
- `gulp watch` - Runs a watch task that waits for a file to change and then executes the appropriate task. For example, after running `gulp watch`, changing a LESS file will automatically kick off the `less` task to recompile the styles. Another benefit of `watch` is that it includes support for [livereload](http://livereload.com/). If you have the `watch` task running and a livereload plugin installed in your browser, it can automatically refresh the page to fetch the newest assets when you change code.

To view other, more granular tasks, see the `gulp/tasks` files.
## Bower

Bower is the second package manager that Agent 5 uses. It also manages
javascript dependencies, but specifically our frontend dependencies. Using Bower
allows us to separate the modules needed for automation and testing, and those
needed for actual production. The list of Bower dependencies are in the
`bower.json` file. This is where the Backbone, Marionette, jQuery and other
dependencies can be found. Inside the `package.json` file, Bower is listed as a
dependency, which means that when `npm install` is run, Bower will automatically
be installed.

### Using Bower

Bower is run via npm through `npm run build` and thus never needs to be run manually. If depedencies are added to the `bower.json` file, just run `npm run build` again to install them in the correct location.

#### Next: [Styling](https://github.com/DovetailSoftware/agent-dev-training/wiki/Frontend--Styling)