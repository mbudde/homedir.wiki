Clone with:

```console
$ git clone --bare git://github.com/mbudde/homedir.git .homegit
$ git --git-dir=.homegit --work-tree=. checkout
$ . .bashrc
```

(pass `-f` to checkout to overwrite existing files)

## Setup Vim

```console
$ git clone git@github.com:VundleVim/Vundle.vim.git ~/.vim/bundle/Vundle.vim
$ vim +BundleInstall
```

## Other programs
### z  ­— jump to frequently used directories

```console
$ git clone git://github.com/rupa/z.git ~/Code/cloned/z
```

### Android development kit

```console
$ mkdir -p ~/Code/android
$ # Download SDK from http://developer.android.com/sdk/index.html
$ # ... and extract to ~/opt/android (don't extract toplevel directory)
$ . ~/.bashrc
$ android
```