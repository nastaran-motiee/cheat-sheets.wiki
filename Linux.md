# Linux Commnads

| Command | Description |
| ------- | ----------- |
|`compgen`| Generate possible completions for a command.|
|`help`| Display help for a built-in command.|
|`info`| Display information about commands.|
|` sudo apt update`| Update the package list.|
|` sudo apt upgrade`| Upgrade the packages.|
|` sudo apt autoremove -y`| Remove the packages that are no longer needed.|



### compgen 
- `compgen -c` will list all the commands you could run.
- `compgen -a` will list all the aliases you could run.
- `compgen -b` will list all the built-ins you could run.
- `compgen -k` will list all the keywords you could run.
- `compgen -A` function will list all the functions you could run.
- `compgen -A` function -abck will list all the above in one go.

### Update nodejs version
- `sudo npm cache clean -f`
- `sudo npm install -g n`
- `sudo n stable`
- 