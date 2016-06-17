
### A quick tutorial on setting up a Docker Volume

```bash
docker volume create --name my-docker-volume 
```
to see it listed among all the other volumes [see below for sample output](create-new-page#sample-ouput)
```bash
docker volume ls 
docker run -v my-docker-volume:/some_directory_on_container/ \
           --name myvolume-container busybox
```
copy in the your data onto the volume
```bash
docker cp localDir/* myvolume-container:/some_directory_on_container/ 
```
locate where is lives on your disk 
```bash
docker volume inspect myvolume-container | grep Mountpoint
```

From the information found in the above -- most likely similar
```bash
sudo ls /var/lib/docker/volumes/my-docker-volume/_data/
```


#### Sample Output

```

```