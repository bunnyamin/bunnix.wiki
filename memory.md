# information
| command | example | comment
| ------- | ------- | -------
| memory | `cat /proc/meminfo` |
| used, available memory | `free -m` |

# IPCS
| command | example
| ------- | -------
| delete memory segment | `# ipcrm -m <shmop id>`
| delete memory segment, all | `# for i in `ipcs -m | awk '{ print $2}'`; do ipcrm -m $i; done`

# RSS
| command | example
| ------- | -------
| memory usage | `$ ps -u <user> -o rss,command`