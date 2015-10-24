## FAQ/Troubleshooting

### Requirements

#### Vim

vim-plug is known to work with Vim 7.0 or above. But it is strongly recommended that you use 7.3 or above.

#### Git

Most of the features should work with Git 1.7 or above. However, installing plugins with tags is [known to fail](https://github.com/junegunn/vim-plug/issues/174) if Git is older than 1.7.10. Please use Git 1.8 or above.

### Migrating from other plugin managers

<table>
<thead>
<tr>
<th>
Vundle.vim
</th>
<th>
vim-plug
</th>
</tr>
<tr>
<td>
<div class="highlight highlight-source-viml"><pre>
<span class="pl-c1">filetype</span> off
<span class="pl-c1">set</span> rtp+<span class="pl-k">=~</span><span class="pl-sr">/.vim/</span>bundle/Vundle<span class="pl-k">.</span>vim
call <span class="pl-c1">vundle#begin</span>()
Plugin <span class="pl-s">'VundleVim/Vundle.vim'</span>
Plugin <span class="pl-s">'junegunn/seoul256.vim'</span>
Plugin <span class="pl-s">'junegunn/goyo.vim'</span>
Plugin <span class="pl-s">'junegunn/limelight.vim'</span>
call <span class="pl-c1">vundle#end</span>()
<span class="pl-c1">filetype</span> plugin indent on
syntax enable</pre></div>
</td>
<td>
<div class="highlight highlight-source-viml"><pre>
call <span class="pl-c1">plug#begin</span>(<span class="pl-s">'~/.vim/plugged'</span>)
Plug <span class="pl-s">'junegunn/seoul256.vim'</span>
Plug <span class="pl-s">'junegunn/goyo.vim'</span>
Plug <span class="pl-s">'junegunn/limelight.vim'</span>
call <span class="pl-c1">plug#end</span>()</pre></div>
</td>
</tr>
</table>

vim-plug does not require any extra statement other than `plug#begin()` and
`plug#end()`. You can remove `filetype off`, `filetype plugin indent on` and
`syntax on` from your .vimrc as they are automatically handled by
`plug#begin()` and `plug#end()`.

Since all the other major plugin managers store plugins in "bundle" directory,
you might want to pass it to `plug#begin()` if you do not wish to reinstall plugins.

```vim
" For Mac/Linux users
call plug#begin('~/.vim/bundle')

" For Windows users
call plug#begin('~/vimfiles/bundle')
```

### Plugins are not installed/updated in parallel

Parallel installer is only enabled when any of the following conditions is met

1. Vim with Ruby support: `has('ruby')` / Ruby 1.8.7 or above
2. Vim with Python support: `has('python')` / Python 2.6 or above
3. Neovim with job control: `exists('*jobwait')`

In order to setup Vim with Ruby support, you may refer to [this
page](https://github.com/junegunn/vim-plug/wiki/ruby).

### Shouldn't vim-plug update itself on `PlugUpdate` like Vundle?

There is a separate `PlugUpgrade` command and there are valid reasons behind the decision.
A detailed discussion can be found [here](https://github.com/junegunn/vim-plug/pull/240).

If you really want to use `PlugUpdate` instead of `PlugUpgrade` you can set up vim-plug like follows:

```sh
# Manually clone vim-plug and symlink plug.vim to ~/.vim/autoload
mkdir -p ~/.vim/{autoload,plugged}
git clone https://github.com/junegunn/vim-plug.git ~/.vim/plugged/
ln -s ~/.vim/plugged/vim-plug/plug.vim ~/.vim/autoload
```

and in your .vimrc:

```vim
call plug#begin('~/.vim/plugged')
Plug 'junegunn/vim-plug'
" ...
call plug#end()
" The caveat is that you should *never* use PlugUpgrade
delc PlugUpgrade
```

Unlike `PlugUpgrade`, you'll have to restart Vim after vim-plug is updated.

### Automatic installation

Place the following code in your .vimrc before `plug#begin()` call

```vim
if empty(glob('~/.vim/autoload/plug.vim'))
  silent !curl -fLo ~/.vim/autoload/plug.vim --create-dirs
    \ https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
  autocmd VimEnter * PlugInstall | source $MYVIMRC
endif
```

### *Vim: Caught deadly signal SEGV*

If your Vim crashes with the above message, first check if its Ruby interface is
working correctly with the following command:

```vim
:ruby puts RUBY_VERSION
```

If Vim crashes even with this command, it is likely that Ruby interface is
broken, and you have to rebuild Vim with a working version of Ruby.
(`brew remove vim && brew install vim` or `./configure && make ...`)

If you're on OS X, one possibility is that you had installed Vim with
[Homebrew](http://brew.sh/) while using a Ruby installed with
[RVM](http://rvm.io/) or [rbenv](https://github.com/sstephenson/rbenv) and later
removed that version of Ruby.

If you're on Windows using cygwin and the above ruby command fails with: 
`cannot load such file -- rubygems.rb (LoadError)`. It means cygwin is missing the `rubygems` package. Install it using the setup.exe that came with cygwin. After that, vim-plug should be able to use the ruby installer.

[Please let me know](https://github.com/junegunn/vim-plug/issues) if you can't
resolve the problem. In the meantime, you can set `g:plug_threads` to 1, so that
Ruby installer is not used at all.

### Errors on fish shell

If vim-plug doesn't work correctly on fish shell, you might need to add `set
shell=/bin/sh` to your .vimrc.

Refer to the following links for the details:
- http://badsimplicity.com/vim-fish-e484-cant-open-file-tmpvrdnvqe0-error/
- https://github.com/junegunn/vim-plug/issues/12

### Freezing plugin version with commit hash

vim-plug does not allow you to freeze the version of a plugin with its commit
hash. This is by design. I don't believe a user of a plugin should be looking
at its individual commits. Instead, one should be choosing the right version
using release tags or versioned branches (e.g. 1.2.3, stable, devel, etc.)

```vim
Plug 'junegunn/vim-easy-align', '2.9.2'
```

If the repository doesn't come with such tags or branches, you should think of
it as "unstable" or "in development", and always use its latest revision.

If you really must choose a certain untagged revision, consider forking the
repository.

### Does vim-plug generate help tags for my plugins?

Yes, it automatically generates help tags for all of your plugins whenever you run `PlugInstall` or `PlugUpdate`. But you can regenerate help tags only with `plug#helptags()` function.

### Loading plugins manually

With `on` and `for` options, vim-plug allows you to defer loading of plugins. But if you want a plugin to be loaded on an event that is not supported by vim-plug, you can set `on` or `for` option to an empty list, and use `plug#load(names...)` function later to load the plugin manually. The following example will load [ultisnips](https://github.com/SirVer/ultisnips) and [YouCompleteMe](https://github.com/Valloric/YouCompleteMe) first time you enter insert mode.

```vim
" Load on nothing
Plug 'SirVer/ultisnips', { 'on': [] }
Plug 'Valloric/YouCompleteMe', { 'on': [] }

augroup load_us_ycm
  autocmd!
  autocmd InsertEnter * call plug#load('ultisnips', 'YouCompleteMe')
                     \| call youcompleteme#Enable() | autocmd! load_us_ycm
augroup END
```

### What's the deal with `git::@` in the URL?

When vim-plug clones a repository, it injects `git::@` into the URL (e.g. `https://git::@github.com/junegunn/seoul256.vim.git`) which can be an issue when you want to push some changes back to the remote. So why?

It's a little hack to avoid username/password prompt from git when the repository doesn't exist. Such thing can happen when there's a typo in the argument, or when the repository is removed from GitHub. It looks kind of silly, but doing so is the only way I know that works on various versions of git. However, Git 2.3.0 introduced `$GIT_TERMINAL_PROMPT` which can be used to suppress user prompt, and vim-plug takes advantage of it and removes `git::@` when Git 2.3.0 or above is found.

Also, there are two ways to override the default URL pattern:

1. Using full git url: `Plug 'https://github.com/junegunn/seoul256.vim.git'`
2. Or define `g:plug_url_format` for the plugins that you need to work on.

```vim
let g:plug_url_format = 'git@github.com:%s.git'
Plug 'junegunn/vim-easy-align'
Plug 'junegunn/seoul256.vim'

unlet g:plug_url_format
Plug 'tpope/vim-surround'
Plug 'tpope/vim-repeat'
```

See [#168](https://github.com/junegunn/vim-plug/issues/168), [#161](https://github.com/junegunn/vim-plug/issues/161), [#133](https://github.com/junegunn/vim-plug/issues/133), [#109](https://github.com/junegunn/vim-plug/issues/109), [#56](https://github.com/junegunn/vim-plug/issues/56) for more details.

### Gist as plugin

Unlike [NeoBundle](https://github.com/Shougo/neobundle.vim), vim-plug does not natively support installing small Vim plugins from Gist. But there is a workaround if you really want it.

```vim
Plug 'https://gist.github.com/952560a43601cd9898f1.git',
    \ { 'dir': g:plug_home.'/xxx/plugin', 'rtp': '..' }
```

### Windows System Error E484
There are two possible causes we've encountered.

1. Bad escaping. On Windows, if you use '<', '>' or '|' in the file path, vim-plug is known to fail. Any other chars should be fine.

1. System changes due to AutoRun commands executed on cmd.exe startup. See [docs](https://technet.microsoft.com/en-us/library/cc779439%28v=ws.10%29.aspx).

To see if your system suffers this second problem, run these reg queries. If either one returns a path to a bat file, you should carefully read it. You may have to edit/disable it to get vim-plug working.
```batch
REG QUERY "HKCU\Software\Microsoft\Command Processor" /v AutoRun
REG QUERY "HKLM\Software\Microsoft\Command Processor" /v AutoRun
```

### fatal: dumb http transport does not support --depth

Apparently the git option `--depth 1` requires SSL on the remote Git server. It is now default, to reduce download size. To get around this, you can:

**Disable Shallow Cloning**

Add `let g:plug_shallow = 0` to your .vimrc.

**Mirror the repository on a Git server with https (i.e. Github or BitBucket).**

Then just add it normally with the new URI.

**Mark the plugin as local/unmanaged**

a) Clone it locally to `~/.vim/plugged/plugin_name`

b) Add to the vimrc with `Plug '~/.vim/plugged/plugin_name'`.

The leading tilda tells vim-plug not to do anything other than rtp for plugin_name.