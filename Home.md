## Table of contents ##

* [How does it work?](Home#how-does-it-work)
* [Installation](Installation)
	* [Homebrew](Installation#homebrew)
	* [Completion](Installation#completion) ([bash](Installation#bash-completion) [zsh](Installation#zsh-completion) [fish](Installation#fish-completion))
* [Commands](Commands) ([link](Commands#link) [clone](Commands#clone) [pull](Commands#pull) [check](Commands#check) [list](Commands#list) [track](Commands#track) [generate](Commands#generate) [refresh](Commands#refresh) [cd](Commands#cd))
	* [Switches](Commands#switches) ([quiet](Commands#quiet) [skip](Commands#skip) [force](Commands#force) [batch](Commands#batch))
* [Tutorials](Tutorials)
	* [Bootstrapping](Tutorials#bootstrapping)
	* [Adding other machines](Tutorials#adding-other-machines)
	* [Refreshing](Tutorials#refreshing)
	* [Updating your castle](Tutorials#updating-your-castle)
	* [Dealing with automated config files](Tutorials#dealing-with-automated-config-files)
* [Automatic deployment](Automatic-deployment)
* [Packages](Packages)
	* [Available packages](Packages#available-packages)
	* [Packaging homeshick](Packages#packaging-homeshick)
* [Symlinking](Symlinking)
	* [Linking table](Symlinking#linking-table)
	* [Combining directories](Symlinking#combining-directories)
	* [Repos with no home directory](Symlinking#repos-with-no-home-directory)
	* [Shallow symlinking](Symlinking#shallow-symlinking)
	* [Files outside your home directory](Symlinking#files-outside-your-home-directory)
* [Testing](Testing)
	* [Dependencies](Testing#dependencies)
	* [Fixtures](Testing#fixtures)
	* [Interactive testing](Testing#interactive-testing)
	* [GNU coreutils on OSX](Testing#gnu-coreutils-on-osx)
* [FAQ](FAQ)
* [Using myrepos to manage multiple castles across machines](Myrepos)
* [Simplistic bootstrapping script alternative](Simplistic-bootstraping-script)
* [Forks](Forks)
* [homeshick and homesick](homeshick-and-homesick)

## How does it work? ##
Symlinking.
On the simplest level, all homeshick really does is look for files and folders
in your cloned repositories and symlink them to your home directory (the [linking table](Symlinking#linking-table) explains the symlinking process in more detail).
The symlinked files must however reside in a folder named `home`.
This way you can prevent homeshick from cluttering your home folder with
files that are only *included* from elsewhere.

A repository managed by homeshick is referred to as a *castle*.

