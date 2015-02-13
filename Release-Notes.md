## Release 1.1.0 (2015-02-13)

* Add Ingestion 2, our new ingestion system
* Make PostgreSQL maintenance playbooks more flexible
* Deploy 'master' branch of Exhibitions by default
* Add Travis CI configuration
* Fix: remove old Cloudant package list for BigCouch
* Fix redundant reboot of PostgreSQL server

## Release 1.0.0 (2015-01-21)

* Rewrite sitemap URL on site proxies
* Add rotation of various logfiles and improve logging
* Add PHP-FPM tuning parameters
* Improve Unicorn init scripts and restarts
* Improve NGINX tuning
* Fix Omeka deployment
* Add relational database dumps
* Improve upgrades and reboots
* Improve frontend deployments
* Improve CMS and PostgreSQL restarts
* Require Ansible 1.8, primarily for connection draining support
  - Requires upgrade to Ansible 1.8 for existing installations.
* Improve specification of PostgreSQL database encoding
  - Requires update of `all` variables file for existing installations.
* Introduce S3 (cloud storage) for frontend
  - Requires Amazon S3 account to run frontend app
* Fix BigCouch installation to circumvent removal of original package repository files.
* Various other fixes

### Upgrading:
* Upgrade Ansible to version 1.8
* Set up an Amazon S3 account if you want to use the `frontend` application and update `group_vars/all` with the `aws_*` variables given in the `all.dist` file.
* Update your `group_vars/all` file with a value for `dpla_locale`.  (See `all.dist`.)

## Release 0.3.0 (2014-11-06)

* Fix munin-node access control
* Add Munin charts for memcached
* Add template/install task for is_ingestion_running.sh script
* Add BigCouch/ES maintenance scripts on central (refs [#7738](https://issues.dp.la/issues/7738))
* Add rotation of API and frontend logs (fixes [#7737](https://issues.dp.la/issues/7737))
* Fix: add 'logrotate' tag to include statements
* Improve robots.txt
* Redirect "www" requests
* Add notifications to Munin and Slack notifier script
* Add site proxy cache clearing to API/frontend deployment
* Use /public as frontend app root

## Release 0.2.0 (2014-10-30)

* Add vagrant-vbguest prerequisite
* Add bigdesk plugin to Elasticsearch
* Add playbook for central server (not relevant for development)
* Add loadbalancer management for staging, production
* Rearrange and add playbooks for greater convenience
* Have contentqa_all.yml include new common playbook
* Add playbook to initialize new development environment
* Break out common httpd into separate playbook
* Add ntp to common packages
* Update required Ansible version
* Add munin monitoring
* Improve frontend and api deployments
* Add deployment playbooks for CMS roles
* Add playbooks for clearing caches
* Add requirements.txt for non-Ansible Python dependencies
* Add reboot and upgrade playbooks (not for development)
* Add max shared memory setting for PostgreSQL
* Plus various minor (non-development) additions and various bugfixes.

### Upgrading:
* Upgrade Ansible to at version 1.7 if it is not there already (see README.md)
* Make sure Vagrant is at version 1.6 (see README.md)
* Make sure Python packages are up-to-date, using `pip` as documented in README.md
* Install vagrant-vbguest Vagrant plugin if it is not already installed (see README.md)


## Release 0.1.1 (2014-10-08)

* Fix bug in API deployment for new installations.

## Release 0.1.0 (2014-10-08)

* Add staging environment files
* Add full Wordpress installation (requires private repository access; disabled by default)
* Fix database encodings in config files
* Add script to reinstall vboxadd module
* Handle stale pid files ([#7712](https://issues.dp.la/issues/7712))
* Ensure availability of executables in API build ([#7707](https://issues.dp.la/issues/7707))
* Ensure that `unicorn' is found after frontend provisioning ([#7707](https://issues.dp.la/issues/7707))
* Various other bugfixes and improvements

### Upgrading
The easiest way to make sure you're up-to-date with the latest database encoding changes is to destroy your `webapp1` VM and re-create it.  Delete its SSH identity from your SSH known_hosts file.

# Pre-release notes

Following is a list of changes that require upgrade effort prior to the first tagged release, 0.1.0.  For a comprehensive list of changes, please consult the revision history.  If you were following the `develop` branch prior to version 0.1.0, use the notes below to find which changes you need to apply.

## 2014-10-02

The version of Elasticsearch has been changed to match what we have been using on other systems.  It has moved from 0.90.5 to 0.90.13.  The "elasticsearch" role's installation tasks delete any existing installation and re-create it.  As a result, you will need to re-create and re-deploy your search index after doing a `git pull`, if you already had a search index (if you already had `dbnode` VMs).  To re-create your search index:
```
$ ssh <you>@webapp1
$ sudo su - dpla
$ cd /srv/www/api
$ rbenv shell 1.9.3-p547
$ bundle exec rake v1:create_and_deploy_index
```

## 2014-09-26

You'll probably want to destroy and recreate your `webapp1` VM.

* The exhibitions-assets repository (for the exhibitions Omeka site) has been opened up to the public, and we have changed the Git scheme for the repository URL, and the parameters in the Omeka deployment task.  This means that, if you were previously using a public SSH key to fetch it, you should `rm -rf /home/dpla/exhibitions-assets` in the `webapp1` VM to avoid errors about failed public key authentication before you run the Omeka deployment again; if you don't simply `vagrant destroy webapp1` as suggested in the following step.

* There have been some locale changes recently to ensure that VMs based upon the hashicorp/precise64 image have the same settings as the EC2 instances created from the particular Ubuntu AMI that we use.  In particular, there were problems with the PostgreSQL database character sets being out of alignment, which were addressed in [890aec0f66](https://github.com/dpla/automation/commit/890aec0f6624b345695bdd7d5da03a3712a9e00c) and [98c090a778](https://github.com/dpla/automation/commit/98c090a778305163ada8b76a6c5e3f3816334ea7).  The character set changes mean you'll get errors from the postgresql task that sets up the database, in the `development` environment with your `webapp1` VM.  The easiest way around this is to simply destroy and recreate the webapp1 VM.  (`vagrant destroy webapp1`, followed by removing its entries in your `$HOME/.ssh/known_hosts`, followed by `vagrant up webapp1`, followed by the steps in the README for creating a new VM.)  The webapp1 VM shouldn't have any data saved on it that can't be recreated by automation, because we're not using the PostgreSQL database for very much, and the BigCouch database and ElasticSearch index are on the `dbnode` VMs.

## 2014-08-06

* Added requirement that one of the ansible/roles/elasticsearch/vars/*.dist files be copied into place.

## 2014-07-29
* [Made Ansible 1.6 a prerequisite](../commit/75804799fa3146a8a1b3e2e1d2ee5f9af4efa675)
