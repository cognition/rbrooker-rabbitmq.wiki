Here is a much more detail run command,
assumes you have several docker volumes with corresponding containers. 

```
docker run -d -it \
   --volumes-from cert-container:ro:/server \
   --volumes-from rabbit-config-container:ro:/custom_config \
   --volume /opt/rabbit/log:/var/log/rabbitmq \
   --volume /opt/rabbit/management_logs:/logs \
   --hostname=bunny.hop  \
   --name=rabbit  \
   -p 5672:5672 -p 8080:8080 -p 5671:5671 \ 
   -e SSL=1 \
   -e FEDERATION=1 \
   -e SHOVEL=1 \
   -e USER="buggs" \
   -e PASSWORD="carrot" \
   -e MANAGEMENT_PORT="8080" \
   -e HTTP_ACCESS_LOG_PATH="/logs" \
   -e CACERTFILE="/server/ca_bunny_cert.pem" \
   -e CERTFILE="/server/bunny_cert.pem" \
   -e KEYFILE="/server/bunney_key.pem"  \
   -e LOAD_DEFINITIONS="/custom_config/wabbit_season_schema.json"  \
   -e LOG_LEVEL="{connection,error},{channel,warning},{federation,warning},{shovel,warning}" \
   -e DEFAULT_VHOST="home_sweet_home"  \
  rbrooker/rabbitmq:latest
```
 