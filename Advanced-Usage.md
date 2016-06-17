Here is a much more detail run command,
assumes you have several docker volumes, containers. 


```
docker run -d -it \
   --volumes-from cert-container:ro:/server \
   --volumes-from rabbit-config-container:ro:/custom_config \
   --volumes-from /opt/rabbit/log:/var/log/rabbitmq \
   --hostname=bunny.hop  \
   --name=rabbit  \
   -p 5672:5672 -p 15672:15672 -p 5671:5671 \ 
   -e SSL=1 \
   -e FEDERATION=1
  rbrooker/rabbitmq:latest

```