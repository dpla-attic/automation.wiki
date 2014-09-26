This project is evolving very rapidly at the moment.  There is not yet a release tag.  What follows is a list of changes that require upgrading effort.  For a comprehensive list of changes, please consult the revision history.

## 2014-09-26

* The exhibitions-assets repository (for the exhibitions Omeka site) has been opened up to the public, and we have changed the Git scheme for the repository URL, and the parameters in the Omeka deployment task.  This means that, if you were previously using a public SSH key to fetch it, you should `rm -rf /home/dpla/exhibitions-assets` in the `webapp1` VM to avoid errors about failed public key authentication before you run the Omeka deployment again.

## 2014-08-06

* Added requirement that one of the ansible/roles/elasticsearch/vars/*.dist files be copied into place.

## 2014-07-29
* [Made Ansible 1.6 a prerequisite](../commit/75804799fa3146a8a1b3e2e1d2ee5f9af4efa675)
