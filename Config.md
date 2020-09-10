# barrel.conf is the config file, and it should be placed under /etc/eru/
## You can replace docker daemon default socket by barrel unix socket
### You should edit barrel conf by the guide of the following barrel.conf sample
### You should edit docker daemon config(/etc/docker/daemon.json)
### You should edit systemd config of docker.socket(see section of systemd)
## Full sample of barrel.conf
```
# ETCD endpoints addresses is required,
# you may put multiple addresses split by a comma
ETCD_ENDPOINTS=http://127.0.0.1:2379
# the following line is the host addresses of barrel
# multiple addresses should be split by a comma
# if you want to use default address of docker, remember to change dockerd socket config
# if not provided it will have default value of 'unix:///var/run/docker.sock'
# If you want to enable https, you should also provided with tls certs(see section #TLS certs )
BARREL_HOSTS=unix:///var/run/barrel.sock,https://127.0.0.1:8000
# the following line is the dockerd unix socket path
# if not provided it will have default value of 'unix:///var/run/dockerd.sock'
DOCKERD_SOCKET_PATH=/var/run/docker.sock
# If you want to enable tls, fill the fields below
BARREL_TLS_CERT_FILE_PATH=${path-to-cert-file}
BARREL_TLS_KEY_FILE_PATH=${path-to-cert-key-file}
```

# Systemd config
## Barrel should be wanted by docker daemon
### Following is a sample of barrel systemd config
```
[Unit]
Description=Eru Docker Proxy
After=network.target 
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
# set GOMAXPROCS to number of processors
EnvironmentFile=-/etc/eru/barrel.conf
ExecStart=/bin/bash -c "GOMAXPROCS=$(nproc) /usr/bin/eru-barrel"
Restart=on-failure
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
WantedBy=docker.service
```

## If you want barrel unix socket to replace default docker socket, you should edit docker.socket as well
### sample of systemd config of docker.service when replace barrel 
```
[Unit]
Description=Docker Socket for the API
PartOf=docker.service

[Socket]
ListenStream=/var/run/dockerd.sock
SocketMode=0660
SocketUser=root
SocketGroup=docker

[Install]
WantedBy=sockets.target
```

# If you want barrel unix socket to replace docker daemon unix socket, you should edit /etc/docker/daemon.json as well
```
{
	"hosts": ["unix:///var/run/dockerd.sock","tcp://127.0.0.1:9076"],
	"tlsverify": true,
    	"tlscacert": "/etc/docker/tls/ca.pem",
    	"tlscert": "/etc/docker/tls/server-cert.pem",
    	"tlskey": "/etc/docker/tls/server-key.pem",
	"cluster-store": "etcd://127.0.0.1:2379"
}
```