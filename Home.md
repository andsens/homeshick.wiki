# Table of contents #

* [[How does it work?|Home#how-does-it-work]]
* [[Usage|Home#usage]]
* [[Installation|Installation]]
	* [[Completion|Installation#completion]] ([[bash|Installation#bash-completion]] [[zsh|Installation#zsh-completion]])
* [[Commands|Commands]] ([[link|Commands#link]] [[clone|Commands#clone]] [[pull|Commands#pull]] [[check|Commands#check]] [[list|Commands#list]] [[track|Commands#track]] [[generate|Commands#generate]] [[refresh|Commands#refresh]] [[cd|Commands#cd]])
* [[Tutorials|Tutorials]]
  * [[Bootstrapping|Tutorials#bootstrapping]]
  * [[Adding other machines|Tutorials#adding-other-machines]]
  * [[Refreshing|Tutorials#refreshing]]
  * [[Updating your castle|Tutorials#updating-your-castle]]
* [[Automatic deployment|Automatic-deployment]]
* [[Repos with no home|Repos-with-no-home]]
* [[Symlinking|Symlinking]]
  * [[Linking table|Symlinking#linking-table]]
  * [[Deep symlinking vs. flat symlinking|Symlinking#deep-symlinking-vs-flat-symlinking]]
* [[homeshick and homesick|homeshick-and-homesick]]

# How does it work? #
Symlinking.
On the simplest level, all homeshick really does is look for files and folders
in your cloned repositories and symlink them to your home directory.
The symlinked files must however reside in a folder named `home`.
This way you can prevent homeshick from cluttering your home folder with
files that are only *included* from elsewhere.
Each repo is referred to as a *castle*.


# Usage #

homeshick is used via subcommands, so simply typing `homeshick` will yield a helpful message
that tersely explains all of the things you can do with it.

Most subcommands accept castlenames as arguments.
You can also run a subcommand on all castles by not specifying any arguments.
