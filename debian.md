

# Package management
`apt install --only-upgrade <package name>`

* Interactive interface `aptitude`
* Find package `aptitude search <name>`
* Install package `apt install <name>`
* Reinstall package `aptitude reinstall <name>`
* Install local package `dpkg -i package.deb`
  * If the installation raises dependency errors then run `apt-get install -f`.
* Remove package `apt remove <name>`

* Remove package with its dependencies `apt autoremove <name>`
* What packages are upgradable? `apt list --upgradable`

* `apt-get --purge remove <package> -y`

