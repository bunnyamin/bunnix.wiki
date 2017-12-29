# MariaDB
# setup
## account
1. Create `mariadb` group `# groupadd mariadb`.
2. Create `mariadb` user `# useradd -r -g mariadb -s /bin/false mariadb`.
   * `-r, --system`      `create a system account`
   * `-g, --gid GROUP`   `name or ID of the primary group of the new account`
   * `-s, --shell SHELL` `login shell of the new account`
3. Change ownership to `mariadb` for all extracted files `# chown -R mariadb:mariadb <MARIADB DIRECTORY>`.
### SELinux
If SELinux is enabled additional modifications may be required.
## database
1. Install `mariadb` database `# <MARIADB DIRECTORY>/scripts/mysql_install_db --user=mariadb --basedir="<MARIADB DIRECTORY>" --datadir="<DATABASE DIRECTORY>"`
    * `--user=mariadb` The login username to use for running `mysqld`. Files and directories created by `mysqld` will be owned by this user. You must be `root` to use this option. By default `mysqld` runs using your current login name and files and directories that it creates will be owned by you.
    * `--basedir=/usr` The path to the MariaDB installation directory.
    * `--datadir=/var/lib/mariadb` The path to the MariaDB data directory.
    * `--ldata=path` The path to the MariaDB data directory. Same as --datadir.
    * `--no-defaults` Don't read default options from any option file.
    * NOTE Make sure the path to datadir allows +x for the MariaDB user.
2. Modify ownership to `mariadb` for database `# chown -R mariadb:mariadb <DATABASE DIRECTORY>`.
3. Modify permission for database `chmod -R 775 <DATABASE DIRECTORY>`.
    * The `mariadb` user and group `rwx`, all other users `rx`.
4. Assign user `sudo` privileges to `mysqld_safe` `# user ALL=(mariadb) NOPASSWD: <MARIADB DIRECTORY>/mysqld_safe`.
    * An ordinary user requires to `sudo` as user `mariadb` in order to start the server.
5. Modify permission for files that files that are owned by `mariadb` but are allowed to be edited by an other user for administrative purposes, such as the `cnf` file; assign a group permission to the file that is shared by `mariadb` and the user, for example, `users`.

# troubleshooting
| event | error | cause
| ----- | ----- | -----
| `mysql_install_db` | `# chown: changing ownership of '<DATABASE DIRECTORY>': Operation not permitted`<br/>`Cannot change ownership of the database directories to the 'mysql' user. Check that you have the necessary permissions and try again.` | Executing `mysql_install_db` as ordinary user.

