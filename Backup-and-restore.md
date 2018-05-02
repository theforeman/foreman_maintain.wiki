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
Incremental backups can be used to only store the changes since the last backup:

First take a full backup (it is applicable for all strategies `offline` will be used in the examples):
```
# foreman-maintain backup offline /tmp/backups
```
(This will create a new directory, /tmp/backups/katello-backup-YYYY-MM-DD-hh-mm-ss)

Take 1st incremental backup (this will create a new directory under /tmp/backups to house the new backup, just like the full backup directory):

```
# foreman-maintain backup offline --incremental /tmp/backup/FULL_BACKUP_DIR /tmp/backups
```

Take 2nd incremental backup (again, this will create a new directory under /tmp/backups to house this second incremental backup):
```
# foreman-maintain backup offline --incremental /tmp/backup/FIRST_INCREMENTAL_BACKUP_DIR /tmp/backups
```

#### Branching/rebasing incremental backups

Should you choose to take a new incremental backup from, say, the full backup so you don’t need too many files when restoring those backups, simply point the command to the full backup directory, and this newest backup directory will be incremental in relation to the full backup not to the 2nd incremental backup:

```
# foreman-maintain backup offline --incremental /tmp/backup/FULL_BACKUP_DIR /tmp/backups
```
An example with full backup on Sunday and incremental backup for all other weekdays would look like:

```bash
#!/bin/bash -e
DESTINATION=/var/backup
if [[ $(date +%w) == 0 ]]; then
  foreman-maintain backup offline $DESTINATION
else
  LAST=$(ls -td -- $DESTINATION/*/ | head -n 1)
  foreman-maintain backup offline --incremental "$LAST" $DESTINATION
fi
exit 0
```

### Skip Pulp repositories
There may be situations in which you want to see a system without its repository information. You can skip backing up the Pulp database with the following option:
```
  # foreman-maintain backup <online|offline|snapshot> --skip-pulp-content /tmp/backup
```
Please note you would not be able to restore a Katello instance from a directory where the Pulp database was skipped.

### Backup with remote databases

### Steps and whitelisting

### Backup directory names

## Offline backup

## Online backup

Available options can be show with the `--help` (`-h`) switch.
```
# foreman-maintain backup online -h                                                            
Usage:                                                                                                                                                                                               
    foreman-maintain backup online [OPTIONS] BACKUP_DIR                                                                                                                                              
                                                                                                                                                                                                     
Parameters:                                                                                                                                                                                          
    BACKUP_DIR                    Path to backup dir                                                                                                                                                 
                                                                                                                                                                                                     
Options:
    -y, --assumeyes               Automatically answer yes for all questions
    -w, --whitelist whitelist     Comma-separated list of labels of steps to be skipped
    -f, --force                   Force steps that would be skipped as they were already run
    -s, --skip-pulp-content       Do not backup Pulp content
    -p, --preserve-directory      Do not create a time-stamped subdirectory
    -t, --split-pulp-tar SPLIT_SIZE Split pulp data into files of a specified size, i.e. (100M, 50G). See '--tape-length' in 'info tar' for all sizes
    -i, --incremental PREVIOUS_BACKUP_DIR Backup changes since previous backup
    --features FEATURES           Foreman Proxy features to include in the backup. Valid features are tftp, dns, dhcp, openscap, and all. (comma-separated list)
    -h, --help                    print help
```

## Backup from snapshots

Note: documentation based on [katello docs](https://theforeman.org/plugins/katello/3.5/user_guide/backup/index.html)