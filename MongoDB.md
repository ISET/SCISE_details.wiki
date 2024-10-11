# MongoDB
We're running MongoDB in a Docker virtual machine on a Synology NAS server named acorn  While the underlying OS is Linux based,
it's best not to log in and play with the underlying system.  So we use the GUI tools provided by the Synology DSM (DiskStation Manager).

DSM provides a "Container Manager" to handle the creation and control of the underlying docker images and containers.  We use that and try not to peek under the covers there either.

For Backup/Restore functions, we are currently using mongodump and mongorestore from a nearby (i.e., inside the firewall) machine.  In future we may use the Container Manager functions to handle backup/restore.
## Setting up and running an instance of MongoDB
1. Log into the DSM interface on acorn
2. Click on the main menu and start "Container Manager"
3. use

## Backup and Restore MongoDB
You will be prompted for the admin password when the connection is made.

`mongodump -u=<admin_user_name> -h <host>:<port> -o <dump_dir>`

`mongorestore -u=<admin_user_name> -h <host>:<port> <dump_dir>`

## Update mongodb image
To update the mongodb image, you back up the current database, halt the mongodb container, download the new mongodb image, restart the container with the new image, then restore the database.  We should now have our database back, but now with the latest release of the mognodb docker image.