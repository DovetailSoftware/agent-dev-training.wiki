Agent 5 leverages multiple automation tools to make development easier and
faster. This document will give an overview of the tools we use and how to use
them.

## npm

npm is the javascript package manager for NodeJS. It is inlcuded when you
install NodeJS on your computer. We use this tool to install dependencies that
our app relies on to run properly. These dependencies are listed in the
`package.json` file. The main ones that will be discussed later are Bower and
Grunt. The other dependencies are for creating our documents, testing and grunt
task plugins that we use with Grunt.

### Using npm

Agent 5 makes using npm very straight-forward. Since we already have our
dependencies listed in the `package.json` file, all that's needed is running the
command `npm install`. That will retrieve all the code that Agent 5 from npm's
servers. To learn more about npm, please visit the [npm docs](https://www.npmjs.org/doc/).

## Grunt

Grunt is a javascript automation tool. It allows us to define custom tasks and
run them in a certain order. These tasks can include installing our Bower
dependencies, compiling our `.less` files into css, copying files to the correct
location within our project, and others. Grunt is listed as a dependency in
`package.json` which means it will be installed when `npm install` is run.

To use grunt from the command line, you must also run `npm install -g grunt-cli`.

### Using Grunt

Once Grunt is installed, it can be invoked simply by typing `grunt` in the
command line. For more advanced usage, you can define a specific task, and
even a specific target of that task with this syntax: `grunt task:target`.
Here's a snippet of one of the Grunt tasks we have created:

```js
jshint: {
  // -- Configuration -- //
  options: {
    jshintrc: '.jshintrc'
  },

  // -- Targets -- //
  gruntfile: {
    src: 'Gruntfile.js'
  },

  web: {
    src: [
      'source/{<%= bottles.join(",") %>}/content/scripts/**/*.js',
      '!**/{vendor,fubu-content}/**',
      '!**/nls/**' // Ignore plugin localization files
    ]
  },

  test: {
    src: 'source/Web/specs/**/*.js'
  }
},
```

`jshint` is the name of the task, meaning we could run `grunt jshint` to run all
targets under the "jshint" task. `gruntfile`, `web`, and `test` are all targets
for this task. The `options` hash allows us to set global options for all of the
targets in this task. In each of the targets, a `src` value is given which is
the list of files that should be scanned by that target. If I wanted to only
scan the test javascript files, I could run `grunt jshint:test`.

### Grunt Tasks

We have many tasks defined for Grunt, but we've also combined those tasks into
simpler commands to make development easier. Here's a list of these commands:

- `grunt bower` - This will run Bower to install the frontend dependencies of
Agent 5
- `grunt less` - This builds all of Agent 5's less into css and copies the
content to the correct directory
- `grunt` - This is an all-encompassing task that will run `grunt bower`,
`grunt less` and a few other tasks to get Agent 5 ready for development. This
task is run as a part of `rake`.

- `grunt test` - This will run jshint and mocha tests on the frontend code

To get more information about Grunt, please see their [docs](http://gruntjs.com/getting-started).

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

Instead of using bower directly, we leverage grunt's automation to handle
executing bower for us. This is achieved through the `grunt bower` grunt task
previously discussed. To learn more about Bower, please see their [docs](http://bower.io/).

#### Next: [Styling](https://github.com/DovetailSoftware/agent-dev-training/wiki/Frontend--Styling)