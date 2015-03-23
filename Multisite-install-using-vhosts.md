In order to set up your vagrant instance to allow you to manage multiple drupal sites, you will need to edit a few files.

Prior to running `vagrant up` for the first time, on your host machine, you will need to go into the repo download directory and go to /scripts/server/files/domains.conf and edit your vhost configuration. If you need help with this, you can find documentation on vhost configurations within apache here: https://httpd.apache.org/docs/2.2/vhosts/name-based.html

This will create the appropriate vhosts when vagrant is setting up. Next, you will need to edit your hosts file on your local machine and point it to the ip of the nittany vagrant vm.

Example:
`###Nittany development

# front facing addresses
192.168.18.55      nittany.psudug.dev
192.168.18.55      whatever.psudug.dev`

Now run `vagrant up`, followed by `vagrant ssh`. The appropriate vhosts config can be found in /etc/httpd/conf.d/domains.conf

Lastly, go to your /etc directory in vagrant, and edit the hosts file in your vm to reflect the same changes you made on your host machine.

Now you can place your drupal installs into the /var/www/html/nittany directory, each with its own subdirectory for a docroot as reflected in your vhosts config.

