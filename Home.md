# Welcome to the Lint.jl wiki!

## Editor supports

Here I collect people's effort to integrate Lint.jl into their Julia development environment.

* [Emacs flycheck (from @pao)](https://gist.github.com/pao/e65029bf88650e592929)
** Note that if the `julia` executable is not on your path, you need to customize--*not* setq--the variable `flycheck-julia-lint-executable`; if you try to use setq it just goes buffer-local.

* [Sublime (from @tomaskrehlik)] (https://github.com/tomaskrehlik/SublimeLinter-contrib-julialint)