# MongoDB

## Backup and Restore mongodb

You will be prompted for the admin password

mongodump -u=<admin_user_name> -h <host>:<port> -o <dump_dir>

mongoresort -u=<admin_user_name> -h <host>:<port> <dump_dir>