# Key Config

#### Choose your Ports
```
AMQP_TCP_PORT "5672"
```

#### Choose your Plugins
```
MASTER     1
FEDERATION 1
SHOVEL     0
```

### Choose your Authorisation 
(questions about default see my [comments below)](key-variables#comments)
```
USER                 "admin"
PASSWORD             "admin"
DEFAULT_USER_TAG     "['administrator']"
DEFAULT_VHOST        "/"
```
Log Details
```
LOG_LEVEL "{connection,error},{channel,warning},{federation,warning}"
```

OpenSSL Support
```
SSL "true"
SSL_TCP_PORT "5671"

REVERSE_DNS_LOOKUPS "false"
FAIL_IF_NO_PEER_CERT "true"
CACERTFILE "/server/cacert.pem"
CERTFILE "/server/cert.pem"
KEYFILE "/server/key.pem"
```

This Container Flags




Management Plugin


MANAGEMENT_PORT "15672"
HTTP_ACCESS_LOG_PATH "/logs/access.log"
This Var is IMPORTANT you attach a Volume or Bind Directory that holds a copy of your exported configurations from the Management console, this way all your vhosts, users, policies, etc.. will be there on start up.

LOAD_DEFINITIONS "/custom_configs/schema.json"
Cluster Specific Variables

CLUSTER_AGENT 1
CLUSTER_NODE_NAMES "'rabbit@node1','rabbit@node2','rabbit@node3','rabbit@node0'"
CLUSTER_NODE "rabbit@${other_host_name}"
CLUSTER_PARTITION_HANDLING "autoheal"

### Comments 

I changed the default authorisation from _'guest'_ -> _'admin'_ purely due to a personal preference, and continuity across all my containers, for testing and usability or _just because I'm lazy and only want to remember one word for everything_

#### IP
The IP binding isn't listed here, since as a container, and you will want access to the container beyond the container therefore its left as 0.0.0.0. -- albeit available iff you have some specific need. 

