
## check and make script executable.
```sh
ls -l home/hacks/notify.sh
chmod +x home/hacks/notify.sh
ls -l home/hacks/notify.sh
```
## magic 

# crontab : a file , will have all scheduled tasks.
- Use the crontab -e command  to open your user account’s crontab file
- example: backup all the files everyweek at 5am
> 0 5 * * 1 tar -zcf /var/backups/nameOfThezip.tgz /folderToBackup
- acceptable values:
> minute(0-59) hour(0-23) day(1-31) month(1-12) weekday(0-6) command
- runs /usr/bin/example3 at noon every day, but only in the first six months of the year.
> 0 11 * 1-6 * /usr/bin/example3

## tar 
- is only to make one file out of multiple , use arg `j` to archieve it
> tar -cvjf

## un tar 
> tar -xvzf arch-201704261322.tgz -C temp/

## archive and delete sources
> `tar -cvzf arch2.tgz  *.txt --remove-files`

## find files older than 3 days and tar it
- `-` just before the digits is not a regular "argument dash", but means "less than". + then is "more than".
> files=($(find /var/log/ -mtime +7))


## script file
```sh
DATE=$(date +"%Y%m%d%H%M")
find temp -maxdepth 1 -mmin +1 -type f -print0 | tar -czvf arch-$DATE.tgz --null -T - --remove-files

```

- file modified 1 mins ago
> find . -maxdepth 1 -mmin +1 -type f
- file modified 3 days ago 
> find . -maxdepth 1 -mtime +3 -type f 



