1.  cron job checks for expired embargo dates

VM: lyberservices-(prod|test)
script lives: `common-accessioning/robots/accession/embargo_release.rb`

cron job:
`16 2 * * * /bin/bash -l -c 'BUNDLE_GEMFILE=/home/lyberadmin/common-accessioning/current/Gemfile ROBOT_ENVIRONMENT=test /usr/local/rvm/wrappers/default/ruby /home/lyberadmin/common-accessioning/current/robots/accession/embargo_release.rb >> /home/lyberadmin/common-accessioning/current/log/crondebug.log 2>&1'`

