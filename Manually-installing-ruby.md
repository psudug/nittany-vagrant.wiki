To manually install ruby we are going to install RVM([Ruby Version Manager](https://rvm.io/)) as the vagrant user.  DO NOT USE SUDO.  We want to install this in the /home/vagrant directory.

```
# Install RVM as the vagrant user
$ cd ~/
$ gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
$ \curl -sSL https://get.rvm.io | bash -s stable

# Chown the user local directory
$ sudo chown -R vagrant:vagrant /usr/local

# Install the latest version of ruby
$ rvm install ruby

# Make the `rvm` command available to your session
$ source ~/.bashrc

# Verify that it has been installed
$ ruby -v
```