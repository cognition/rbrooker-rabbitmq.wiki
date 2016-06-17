Simplest Run

```bash
docker run -d -it \
    -v /opt/rabbitmq/rabbit/log:/var/log/rabbitmq \
    --hostname=bunny.hop  \
    --name=rabbit  \
    -p 5672:5672 -p 15672:15672 \ 
    -e SSL=0 \
    rbrooker/rabbitmq:latest
```






