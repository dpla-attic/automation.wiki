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
