Manual install only
==================

If you got here after trying to install with install-pixelated.sh this means that your are trying to install using the manual method. Automatic method involves using Vagrant as described on README.md.
Those are descriptions, links and commands that can help solving and understanding missing dependencies.

NodeJS
=========
There are two good guides on the web: [here](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-an-ubuntu-14-04-server) and [here](https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager)
Remember that on Ubuntu there is another package on the command node and thus you have to manually add nodejs as node to your PATH or just symlink it:
Ubuntu:
'''
sudo apt-get install nodejs
sudo ln -s /usr/bin/nodejs /usr/bin/node
'''