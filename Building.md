**These instructions apply to v4 and up. If you are looking for instructions for older version, please see the [original manual](http://alexgorbatchev.com/SyntaxHighlighter).**

SyntaxHighlighter lets you build a single `.js` file that will include the core, CSS theme and the syntaxes that you wish to use. The process is very simple and consists of just a few steps.

# Project Setup

```
$ git clone https://github.com/syntaxhighlighter/syntaxhighlighter.git
$ cd syntaxhighlighter
$ npm install
```

There's a small number of build commands that is available:

```
$ gulp --help

Usage
  gulp [TASK] [OPTIONS...]

Available tasks
  build                                         Builds distribution files to be used via `<script/>` tags. $ gulp build --brushes value1,value2 --theme value
  help                                          Display this help text.
  setup-project                                 Sets up project for development. RUN THIS FIRST!
  setup-project:clone-repos                     Clones all repositories from SyntaxHighlighter GitHub organization
  setup-project:link-node_modules-into-repos    Links `./node_modules` into every cloned repository
  setup-project:link-repos-into-node_modules    Links every cloned repository into `./node_modules`
  setup-project:unlink-repos-from-node_modules  Unlinks every cloned repository from `./node_modules`
```

**Use the `gulp setup-project` command to set up the project.** This will clone ALL of the repositories from [[https://github.com/syntaxhighlighter]] and place them into the `repos` subfolder. You are now ready to build your own distribution file.

# Building `syntaxhighlighter.js`

**Use the `guild build` command to make custom builds.**

```
$ gulp build --help

Options:
  --brushes  Comma separated list of brush names or paths to be bundled.
  --theme    Name or path of the CSS theme you want to use.
  --output   Output folder for dist files.
      [default: ".../syntaxhighlighter/dist"]
  --help     Show help                                                 [boolean]

Available brushes are "all" or applescript, as3, base, bash, coldfusion, cpp,
csharp, css, delphi, diff, erlang, groovy, haxe, java, javafx, javascript, perl,
php, plain, powershell, python, ruby, sass, scala, sql, swift, tap, typescript,
vb, xml.

You may also pass paths to brush JavaScript files and theme SASS files.
```

The `gulp build` command takes `--brushes` and `--theme` arguments.

## --brushes

`--brushes` takes a comma separated list of brushes that are currently located in the `repos` folder without the `brush-` prefix. In fact, the list of available brushes the the `--help` command prints is based on what is currently available in the `repos` folder.

If you want `css` and `javascript`, you would pass `--brushes=css,javascript`. In this case, the build script would look for `repos/brush-css` and `repos/brush-javascript` folders.

If a brush folder doesn't exist, the build script will try to resolve the `.js` file directly, which allows you to pass full file paths. For example `--brushes=/foo/bar/my-custom-brush.js,javascript`.
