For clustering its better to script it, so you can keep track of all parts.
Copy the script below, and paste into a file called 2node_rabbit_cluster.sh
```
$ chmod +x 2node_rabbit_cluster.sh 
$ ./2node_rabbit_cluster.sh 
```

```bash
#!/bin/bash 

echo "Start up the Master" 
docker run -dit --name ma \
     -e FEDERATION=1 \
     -e SSL=false \
     -e MASTER=1 \
     -p 5672:5672 \
     -p 8080:15672 \
     -e HTTP_ACCESS_LOG_PATH="/logs" \
     -e LOG_LEVEL="{connection,error},{channel,warning},{federation,warning}" \
     -e DEFAULT_VHOST="home_sweet_home"  \
     rbrooker/rabbitmq 

echo "start up the first slave node" 
docker run -dit --name sa \
    -e CLUSTER_AGENT=1 \
    -e FEDERATION=1 \
    -e SSL=false \
    -e MASTER_NAME="master"\
    -e NODE_TYPE="ram"\
    -e MASTER=0 \
    -p 9672:5672 \
    -e LOG_LEVEL="{connection,error},{channel,warning},{federation,warning}" \
    --link ma:master\
    rbrooker/rabbitmq
sleep 2
### you can make this part into its own script.
echo "what the Master is saying"  
docker exec -it ma rabbitmqctl cluster_status
echo "what the Slave is saying"  
docker exec -it sa rabbitmqctl cluster_status

exit $?
```

#### Next  

At this point you can check on the cluster status -- many different ways.    

*  through the browser: [http://0.0.0.0:8080](http://0.0.0.0:8080)   
*  through the command line:  
   * ```docker exec -it ma rabbitmqctl cluster_status```  
   * ```docker exec -it sa rabbitmqctl cluster_status```  


