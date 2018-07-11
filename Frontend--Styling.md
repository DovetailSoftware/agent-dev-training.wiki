Agent has been designed to be easily customizable not only in functionality,
but also in appearance. This wiki will cover what vendor styles we include, the
architecture that Agent has used to build it's css and how to customize it.

## LESS

(LESS)[http://lesscss.org/] is a precompiler for CSS that allows for easier code
writing and use of some constructs that aren't built into CSS natively, most
importantly variables, mixins, and inheritance. The syntax of LESS is very
similar to CSS so reading the code should not be difficult, and LESS's website
has very good documentation.

## Compilation

Since we use LESS, this must be compiled into CSS before the app can use it. In
order to do this, we leverage grunt. Specifically, there is a `grunt less` task
that will compile all the LESS files and output the generated CSS files to the
correct location.

Along with `grunt less`, there is a developer-friendly task, `grunt watch:less`.
This is an ongoing task that watches for changes to the LESS files, and when one
occurs immediately recompiles the LESS. This can make developing styles for your
customizations much faster.

## Vendor Styles

Agent leverages [Twitter Bootstrap 2.3.2](http://getbootstrap.com/2.3.2/) at
its core. The grid is used extensively throughout the app, along with form
styles, buttons, badges, etc. In addition to that, Agent also adds [Selectize](http://brianreavis.github.io/selectize.js/),
bootstrap-timepicker, bootstrap-datepicker and nprogress styles.

## Architecture

The CSS architecture Agent uses is called [Object Oriented CSS](http://oocss.org/),
or OOCSS for short. This type of architecture strives for reusability, fast
developer understanding, and robust styles. The two main principles of OOCSS are
1) Separate Structure and Skin, and 2) Separate Content from Containers.

We make use of LESS's variables to define and reuse values throughout our
stylesheets. The variable names can be found at the top of each `a5-*.less` file
and in `a5-variables.less` under the `styleguide/styles/less/` directory. All of
the visual styles for the baseline theme can be found in `a5-theme.less`.

## Theming

The main method of changing the look of Agent is by customizing an existing theme
or creating a new theme of your own. For basic customizations of the default theme
you'll need to add your modifications to the `custom-default.less` file in `styleguide/styles/less/custom/themes`. A complete guide to theming is available in
Dovetail Agent developer documention on [Theming](https://github.com/DovetailSoftware/agent/blob/master/docs/src/dev/themes.md)

#### Next: [Backend Introduction](https://github.com/DovetailSoftware/agent-dev-training/wiki/Backend--Introduction)
