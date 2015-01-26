Agent 5 has been designed to be easily customizable not only in functionality,
but also in appearance. This wiki will cover what vendor styles we include, the
architecture that Agent 5 has used to build it's css and how to customize it.

## LESS

(LESS)[http://lesscss.org/] is a precompiler for CSS that allows for easier code
writing and use of some constructs that aren't built into CSS natively, most
importantly variables, mixins, and inheritance. The syntax of LESS is very
similar to CSS so reading the code should not be difficult, and LESS's website
has very good documentation.

## Vendor Styles

Agent 5 leverages [Twitter Bootstrap 2.3.2](http://getbootstrap.com/2.3.2/) at
its core. The grid is used extensively throughout the app, along with form
styles, buttons, badges, etc. In addition to that, Agent 5 also adds [Selectize](http://brianreavis.github.io/selectize.js/),
bootstrap-timepicker, bootstrap-datepicker and nprogress styles.

## Architecture

The css architecture Agent 5 uses is called [Object Oriented CSS](http://oocss.org/),
or OOCSS for short. This type of architecture strives for reusability, fast
developer understanding, and robust styles. The two main principles of OOCSS are
1) Separate Structure and Skin, and 2) Separate Content from Containers. To see
examples of these principles, refer to the styleguide [readme](https://github.com/DovetailSoftware/agent/blob/master/styleguide/readme.md)
in the Agent 5 repo.

We make use of LESS's variables to define and reuse values throughout our
stylesheets. The variable names can be found at the top of each `a5-*.less` file
and in `a5-variables.less` under the `styleguide/styles/less/` directory.

## Customization

Agent 5 contains a placeholder file called `custom-styles.less` in the
`styleguide/styles/less/custom/` directory. This file exists specifically to
contain style customizations unique to your company. In this file, you can
override the value of any Bootstrap or Agent 5 variable and that value will be
propagated through the stylesheets. Examples of this can be found inside the
`custom-styles.less` file. This file can also contain overrides for certain
rules that other files contain.

It is recommended that you always edit the `custom-styles.less` file when making
customizations instead of the built-in Agent 5 or Bootstrap files as those can
change between new versions and cause collisions if you have edited them.

## Compilation

Since we use LESS, this must be compiled into CSS before the app can use it. In
order to do this, we leverage grunt. Specifically, there is a `grunt less` task
that will compile all the LESS files and output the generated CSS files to the
correct location.

Along with `grunt less`, there is a developer-friendly task, `grunt watch:less`.
This is an ongoing task that watches for changes to the LESS files, and when one
occurs immediately recompiles the LESS. This can make developing styles for your
customizations much faster.

#### Next: [Homework](https://github.com/DovetailSoftware/agent-dev-training/wiki/Homework-Frontend--Modem-Exercise)
