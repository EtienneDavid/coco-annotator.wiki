### Step 1: create dump

You need to copy the mongodb from the docker volume to the host (your server)
you can use the following code
```
/usr/bin/docker exec annotator_mongodb mongodump --db flask --out /home/mongodb_coco_backup
/usr/bin/docker cp annotator_mongodb:/home/mongodb_coco_backup/flask /home/coco_backup/
mv /home/coco_backup/flask /home/coco_backup/flask_`date +%Y%m%d_%H%M%S` 
```

### Step 2: automation

Save the file in a bash file then

`crontab -e `

then you will add the following lines:

```
MAILTO=""
HOME=/
SHELL=/bin/bash
0 4,12,18 * * * /bin/bash /home/mongo.sh > /var/log/backup.log 2>&1
15 4 * * * ls -t /home/coco_backup | head -n -12 | xargs rm -r -- > /var/log/cleaner.log 2>&1
```

Three times per day it will dump the mongodb
one time per day it will keep only the 12 most recent dump (3 days)

### Step 3

Restore: see migration
