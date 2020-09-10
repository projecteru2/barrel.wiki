# barrel.conf is the config file, and it should be placed under /etc/eru/

## ETCD endpoints config
* ETCD endpoints addresses is required, you may put multiple address split by a comma
```
ETCD_ENDPOINTS=http://192.168.0.2:2379,http://192.168.0.3:2379
```

## Barrel hosts
* The host address of barrel start with protocol schema and split by comma
* If you want to enable https, you should also provided with tls certs(see section #TLS certs )
* If you want docker cli to use barrel socket as dockerd socket, you should set it as unix:///var/run/docker.sock, and change dockerd socket to something else
* If leave black, default value is described below
```
# the following line is the default host address of barrel
# if not provided it will have default value of 'unix:///var/run/docker.sock'
BARREL_HOSTS=unix:///var/run/barrel.sock,http://127.0.0.1:8888
```

## Dockerd unix socket path
* If you want to use barrel unix socket to replace default dockerd unix socket, you should change dockerd unix socket to some value else(under /etc/docker/daemon.json), and also set it here
```
# the following line is the default value dockerd unix socket path
# if not provided it will have default value of 'unix:///var/run/dockerd.sock'
DOCKERD_SOCKET_PATH=unix:///var/run/docker.sock
```

## TLS certs
* If you want to enable tls certs, fill the fields below
```
BARREL_TLS_CERT_FILE_PATH=${path-to-cert-file}
BARREL_TLS_KEY_FILE_PATH=${path-to-cert-key-file}
```

## Full sample of barrel.conf
```
ETCD_ENDPOINTS=http://127.0.0.1:2379
DOCKERD_SOCKET_PATH=/var/run/docker.sock
BARREL_HOSTS=unix:///var/run/barrel.sock,https://127.0.0.1:8000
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
### sample of docker.service when replace barrel 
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

### also you should edit /etc/docker/daemon.json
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