## Table of content
* [Overview](#backup)
* [Online backup](#online-backup)
* [Offline backup](#offline-backup)
* [Backup from snapshots](#backup-from-snapshots)
* [Incremental backup](#incremental-backup)
* [Skip Pulp repositories](#skip-pulp-repositories)

# Backup

Note: We assume all the foreman-maintain commands are run as a root user.

Backup utility in `foreman-maintain` offers three backup strategies
* Offline - The whole Katello instance will be turned off completely for the entire backup. [See more](#offline-backup)
* Online - Backing up the repositories can take an extensive amount of time. You can perform a backup while online. In order for this procedure to succeed, you must not change or update the repositories database until the backup procedure is complete. Thus, you must avoid publishing, adding, or deleting content views, promoting content view versions, adding, changing, or deleting sync-plans, and adding, deleting, or syncing repositories during this time. [See more](#online-backup) 
* Snapshot - The whole Katello instance will be turned off only for time necessary to create and mount logical volume snapshots. The backup is done from the snapshots after the instance is turned on again. This allows to minimize the maintenance window necessary for doing the backup. [See more](#backup-from-snapshots)

### Incremental backup


### Skip Pulp repositories
There may be situations in which you want to see a system without its repository information. You can skip backing up the Pulp database with the following option:
```
  # foreman-maintain backup <online|offline|snapshot> --skip-pulp-content /tmp/backup
```
Please note you would not be able to restore a Katello instance from a directory where the Pulp database was skipped.

## Offline backup

## Online backup

## Backup from snapshots