Clone with:

```console
$ git clone --bare git://github.com/mbudde/homedir.git .homegit #asd f
$ git --git-dir=.homegit --work-tree=. checkout
$ . .bashrc
```

(pass `-f` to checkout to overwrite existing files)

## Setup Vim

```console
$ git clone git://github.com/gmarik/vundle.git ~/.vim/bundle/vundle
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
$ # ... and extract to ~/Code/android
$ . ~/.bashrc
$ android
```