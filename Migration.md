Step 1:

Connect to your new server and you will copy the whole datasets folder

`ssh user@your-new-server`

`scp -r user@your-old-server:path/coco/datasets path_to_new_datasets`

Step 2:

Restore the database

`scp -r user@your-old-server:path/to/dump path/to/a/dump/folder`

You can launch the tool now.

then you need to copy the dump to the mongodb folder

`docker cp dump annotator_mongodb:/home/`

Then finally

`docker exec annotator_mongodb mongorestore home/dump --db flask`

