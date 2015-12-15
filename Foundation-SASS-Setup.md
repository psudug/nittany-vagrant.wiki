#DRAFT:
_The steps here are to help you setup for editing SASS (SCSS). These steps are to establish a split development environment between a vagrant instance and a local command line tools._

1. _Unison_ sees changes and auto-syncronizes the changes between the local machine and the vagrant box
1. _SCSS_ changes are written via _Sublime Text_ in the local directory
1. _compass watch_ sees changes and auto-re-compiles the SCSS to CSS (as an alternative use grunt/bower).

# On the Local Machine (not in the virtual machine)

## Install Brew
    ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

## Install Node and NVM #
_see Manually Installing Node and NPM_

## Install Ruby Version Manager #
_see Manually Installing Ruby_

## Install/Setup Unison
    sudo yum install unison
    unison -version

# On the Virtual Machine