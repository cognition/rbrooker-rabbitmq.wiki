
### A quick tutorial on setting up a Docker Volume

```bash
docker volume create --name my-docker-volume 
```
to see it listed among all the other volumes (for a sample output [see below](Setting-up-a-Volume#sample-output) ) 
```bash
docker volume ls 
docker run -v my-docker-volume:/some_directory_on_container/ \
           --name myvolume-container busybox
```
copy in the your data onto the volume
```bash
docker cp localDir/ myvolume-container:/some_directory_on_container/ 
```
locate where is lives on your disk 
```bash
docker volume inspect myvolume-container | grep Mountpoint
```

You can check that all the files you copied, are on the volume. 
```bash
sudo ls /var/lib/docker/volumes/my-docker-volume/_data/
```
_the path above is most likely the same as yours (unless you installed different)_


#### Sample Output

```
local               f649eba8c642d91e95ffed5101e2a04557b7e5bf55fba37389dcab6377557562
local               f936c388585e0f6607d95856ed7126368888130849ebd40dd59d92c4758a1667
local               fc9cea6e0321964679eac12bc60dc95c29f9828d4646d61d8f195739bd98191d
local               my-cert-volume
local               my-docker-volume

CONTAINER ID     IMAGE     COMMAND    CREATED         STATUS              PORTS       NAMES
9e0ca7f8f780    busybox     "sh"  11 seconds ago  Exited (0) 9 seconds ago      myvolume-container

[
    {
        "Name": "my-docker-volume",
        "Driver": "local",
        "Mountpoint": "/var/lib/docker/volumes/my-docker-volume/_data",
        "Labels": {}
    }
]

```