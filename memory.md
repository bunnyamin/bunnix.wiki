
# Information
| Command | Example | Comment
| ------- | ------- | -------
| Memory | `cat /proc/meminfo` |
| Used, available memory | `free -m` |

# IPCS
| Command | Example
| ------- | -------
| Delete memory segment | `# ipcrm -m <shmop id>`
| Delete memory segment, all | `# for i in `ipcs -m | awk '{ print $2}'`; do ipcrm -m $i; done`

# RSS
| Command | Example
| ------- | -------
| Memory usage | `$ ps -u <user> -o rss,command`

