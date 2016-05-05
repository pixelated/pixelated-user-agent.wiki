To generate invite codes, get access to your server and run the following commands:
 * `cd /srv/leap/webapp`
 * `sudo -u leap-webapp RAILS_ENV=production bundle exec rake generate_invites[1]`

The number in the brackets at the end is the number of invite codes you want.
