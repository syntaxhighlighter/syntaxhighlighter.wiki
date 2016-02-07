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
$ gulp help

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