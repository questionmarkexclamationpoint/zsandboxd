# sandboxd
Speed up your zshrc: avoids running (slow) setup commands until you actually need them.

# Credits
This is simply a pure zsh rewrite of [benvan's original sandboxd](https://github.com/benvan/sandboxd) just in an effort to eke a little more speed out of this optimization. The original was written with Bash and Zsh in mind, but I don't use Bash if I can avoid it, so I've rewritten this in Zsh. This no longer has support for Bash, but if you were already running this in Zsh, no migration is needed.

Forever thankful for this nice little tool I've been using for years :3

# Why?
Having installed `nvm`, `rvm`, `virtualenvwrapper` and other similar [gubbins](http://www.urbandictionary.com/define.php?term=gubbins) over time, my shell starts horrifically slowly. By running these setup scripts on-demand, my time-to-first-prompt is nice and fast again. On top of this, I rarely need all of these tools enabled at the same time...

# How?
sandboxd creates a placeholder shell function for each command you specify (e.g. `rvm`). When this command gets run for the first time, the following happens:
- the `cmd` placeholder function (plus all associated placeholders) gets removed
- the setup you have associated with `cmd` gets run,
- `cmd` gets run with the original arguments

# Usage
To 'sandbox' a setup, wrap it in a function named `sandbox-init-[name]`:

```zsh
# in ${ZDOTDIR:-$HOME}/.zshrc / your shell rc file
source /path/to/sandboxd


# in your sandboxrc
sandbox-init-nvm(){
  source $(brew --prefix nvm)/nvm.sh #long running setup command
}

# create hooks for commands 'nvm', 'node' and 'nodemon'
sandbox-hook nvm node
sandbox-hook nvm nodemon
# this one not needed: it's created automatically based on the sandbox name
# sandbox-hook nvm nvm
```

The sandbox setup gets run _once_, when either `nvm`, `nodemon` or `node` is used for the first time:

```zsh
[20:45:44 ~] node <<<'console.log("hi")'
sandboxing nvm ...
hi
[20:45:53 ~] node <<<'console.log("hi")'
hi
```

## Manually calling the sandbox command
To manually run a specific sandbox setup, run `sandbox [name]`

This might be useful if you want to run a sandbox that doesn't have an associated command, or to create "feature flags" in your rc file:

```zsh
#uncomment to enable features

# sandbox virtualenv
sandbox rvm
sandbox nvm
```

# Shims
Tools like [pyenv](https://github.com/pyenv/pyenv), [rbenv](https://github.com/rbenv/rbenv), [nodenv](https://github.com/nodenv/nodenv) etc use the concept of ['shims'](https://github.com/pyenv/pyenv#understanding-shims), which are helper scripts created when installed packages create command line utilities (e.g. installing the AWS CLI via Pip creates the `aws` command). To make it easy for sandboxd to lazy-load these environments when any of these 'shims' are called, use the function `sandbox-hook-shims {<name>} [<dir>]`. See [sandboxrc.example.pyenv](sandboxrc.example.pyenv) for more information.

Example:
Shims created under `~/.pyenv/shims/`
```zsh
% ls -l -- ~/.pyenv/shims
ansible
ansible-config
aws
flask
[...]
```

To automatically add them all as a sandboxd `hook`, simply add the following to `sandboxrc`:
```zsh
# in your sandboxrc

sandbox-init-pyenv() {
  export PYENV_ROOT=$HOME/.pyenv
  path=($PYENV_ROOT/bin $path)
  export VIRTUAL_ENV_DISABLE_PROMPT=1
  source =(pyenv init -)
  source =(pyenv virtualenv-init -)
}

sandbox-hook-shims pyenv
```

Here, the `pyenv` argument of `sandbox-hookshims` matches the function name defined above (`sandbox-init-pyenv`).
`sandbox-hook-shims` assumes the shim directory to be `~/.<name>/shims` where `<name>` is the first argument. If the diretory is different, pass it as an argument:

```zsh
sandbox-hook-shims pyenv /path/to/shim/directory
```

## sandboxrc configuration file
The location of the configuration file depends on the environment's configuration. The file is searched in the following order:

1. `$SANDBOXRC` -  if it is set. This has highest precedence. Thus you can set this to override to custom location. So long as this variable is set, any other configuration files are ignored.
1. `$XDG_CONFIG_HOME/sandboxd/sandboxrc` - if the directory `sandboxd/` *and* the `sandboxrc` file within it exist, and the file is readable. Note that `$XDG_CONFIG_HOME` defaults to `$HOME/.config`
1. `$XDG_CONFIG_HOME/sandboxrc` - if this file exists and is readable, with the same notes as above.
1. `$HOME/.sandboxrc` - fall back to old default location.
