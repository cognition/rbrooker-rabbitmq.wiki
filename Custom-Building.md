If you want to bake in your own defaults, certs, or have fun.. 


```bash
git clone https://github.com/cognition/rbrooker-rabbitmq my-rabbitmq 
cd my-rabbitmq
git checkout -b my-secrets-branch
```


```bash
cp ../my-cacert.pem testca/cacert.pem
cp ../my-server-cert.pem server/cert.pem
cp ../my-server-key.pem server/key.pem 
docker build -t my-rabbitmq:0 -t my-rabbitmq . 
```

[TO FINISH]
/server/cacert.pem /server/cert.pem /server/key.pem
