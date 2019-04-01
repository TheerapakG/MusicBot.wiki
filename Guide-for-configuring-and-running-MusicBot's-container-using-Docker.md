# THIS IS UNOFFICIAL GUIDE. IT MAY OR MAY NOT WORK

You can run musicbot docker container in 2 ways

|                                    Method|                                                Pros/Cons|
|------------------------------------------|---------------------------------------------------------|
| mounting config volume using a bind mount|+ updating config is easy                                |
|                                          |-- need to rebuild docker image (if follow given guide)  |
|mounting config volume using docker volume|+ can just `docker pull` and go when there's a new update|
|                                          |-- it's somewhat difficult to change the config          |

## 1. mounting config volume using a bind mount: [[here|https://github.com/mdegouw/MusicBot/wiki/Guide-for-Docker]]

## 2. mounting config volume using docker volume:

First, run musicbot once to create a config volume  
`docker run justsomebots/musicbot:master` (in the picture I used review branch instead of the master branch but it's not different)  

Then, it should fail with `Bot cannot login. bad credentials.`
Now, there should be a new volume created. You can list all volumes using  
`docker volume ls`  

Inspect the newly created volume using  
`docker inspect <VOLUME NAME>`

![](https://user-images.githubusercontent.com/11155914/54079370-dba26680-430d-11e9-83f3-e05ea5961ab5.png)
 
### If you're using docker on Linux
You can just manipulate file like usual at Mountpoint directory shown by the inspect command. The directory represents the config folder. Configure like you would do following [[this|https://just-some-bots.github.io/MusicBot/using/configuration/]]. Then, go to the finally section.


### If you're using docker on Windows
This is the hard way. You may notice that the Mountpoint directory shown is a Linux/UNIX directory. 
 
Start bash container using  
`docker run -it -v <Mountpoint>:/mnt bash`  

change into `/mnt` directory  
`cd /mnt`  

Get your bot token by following [[this|https://just-some-bots.github.io/MusicBot/using/configuration/]]  

Substitute bot_token in options.ini with your token and save to a temporary file using sed command  
`sed 's/bot_token/<Your Bot Token>/g' /mnt/options.ini > /mnt/options.ini.new`  

See if token is really changed  
`cat /mnt/options.ini.new`  

![](https://user-images.githubusercontent.com/11155914/54079468-8a937200-430f-11e9-9092-c31ce5b610d5.jpg)

Rename the temporary file to options.ini  
`mv options.ini.new options.ini`  

You can use cat command to make sure it's really renamed.  
After finished, go to the finally section.  

![](https://user-images.githubusercontent.com/11155914/54079490-13aaa900-4310-11e9-88e7-661350059254.jpg)

### Finally
Run the container mounting volume by using this command  
`docker run -it -v <VOLUME NAME>:/usr/src/musicbot/config justsomebots/musicbot:master`  
For running container again you can use the above command  
passing `-update` will update dependencies of the bot  
`docker run -it -v <VOLUME NAME>:/usr/src/musicbot/config justsomebots/musicbot:master -update`  

![](https://user-images.githubusercontent.com/11155914/54079557-4d2fe400-4311-11e9-9b72-e5f41a4d5a81.jpg)

You can kill container by finding the container name and kill it  
`docker container ls`  
`docker kill <CONTAINER NAME>`  
