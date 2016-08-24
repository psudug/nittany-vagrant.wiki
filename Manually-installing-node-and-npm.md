To manually install node and npm we are going to install NVM(Node Version Manager) as the vagrant user.  *DO NOT USE SUDO*. We want to install this in the /home/vagrant directory. 

```
# cd into your home directory
$ cd ~/

# Install NVM with curl
$ curl https://raw.githubusercontent.com/creationix/nvm/v0.31.6/install.sh | bash

# Make the `nvm` command available to your session
$ source ~/.bashrc

# Install the latest stable release of node.js
$ nvm install stable

# Make installed version of node the default
$ nvm alias default node
```
