Below are the most commonly altered configuration flags.

#### [Choose your Ports](key-variables#missing-ips)
```bash
AMQP_TCP_PORT="5672"
SSL_TCP_PORT="5671"
```

#### Choose your Plugins
```bash
MASTER=1
FEDERATION=1
SHOVEL=0
```

#### Choose your Authorisation 
(questions about default see my [comments below](key-variables#comments))
```bash 
USER="admin"
PASSWORD="admin"
DEFAULT_USER_TAG="['administrator']"
DEFAULT_VHOST="/"
```

#### Log Details
```bash
LOG_LEVEL="{connection,error},{channel,warning},{federation,warning}"
```
_If you aren't using Federation plugin, you would remove the federation reference; conversly you are using the Shovel plugin, then you would add the shovel reference_

#### OpenSSL Support
```bash
SSL="true"
CACERTFILE="/server/cacert.pem"
CERTFILE="/server/cert.pem"
KEYFILE="/server/key.pem"
```
[[Setting up a Volume]]

#### Management Plugin

In most cases there is no need to alter these, since you can map the management port to something else, for example:  
```-p host_port:container_port``` ==> ``` -p 8080:15672```
```bash
MANAGEMENT_PORT="15672"
HTTP_ACCESS_LOG_PATH="/logs/access.log"
```
#### Loading Custom Configuration -- vhosts/users/policies/.. 
_If you use this variable you **must** attach a [Volume](Setting up a Volume) or Bind to a Directory that holds a copy of your exported configurations from the Management console._
```bash
DEFAULT => LOAD_DEFINITIONS="nil"   
USAGE   => LOAD_DEFINITIONS="/custom_configs/schema.json"
```
This will allow you to import your management console configurations with all your vhosts, users, policies, etc.. and be there on start up. 

#### Cluster Specific Variables
These values are only needed to use if you are adding a slave node. You will also need to use the ```--link``` Docker flag. 
```bash
CLUSTER_AGENT=1
MASTER_NODE="master"
NODE_TYPE="disc"
CLUSTER_PARTITION_HANDLING="autoheal"
```
### Comments 

I changed the default authorisation from _'guest'_ -> _'admin'_ purely due to a personal preference, and continuity across all my containers, for testing and usability or _just because I'm lazy and only want to remember one word for everything_

#### Missing IPs
The IP binding isn't listed here, since as a container, and you will want access to the container beyond the container therefore its left as ```0.0.0.0```.   _albeit available **iff** you have some specific need._

