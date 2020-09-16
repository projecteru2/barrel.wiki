# Before Install
* If you have minions installed already, remember to uninstall it before execute install.sh
* If your node is running calico libnetwork plugin, remove the calico node and relaunch it with --disable-docker-networking
```
calicoctl node run --node-image="calico/node:release-v3.4" --disable-docker-networking 
```
* Running the [Script](//github.com/projecteru2/barrel/wiki/Check-Namespace) to check namespace on each machine, if the namespace is not the value of your host name, add to barrel.conf with CALICO_LIBNETWORK_NAMESPACE=${namespace}

# Install
1. Download releases from [Releases](//github.com/projecteru2/barrel/releases) and unzip the archive, you will have main executable
2. Create barrel.conf and eru-barrel.service, you may edit them according to [Config](//github.com/projecteru2/barrel/wiki/Config)
* barrel.conf
```
ETCD_ENDPOINTS=http://127.0.0.1:2379
DOCKERD_SOCKET_PATH=unix:///var/run/docker.sock
BARREL_HOSTS=unix:///var/run/barrel.sock
```

* eru-barrel.service
a. eru-barrel should start before docker.service
```
[Unit]
Description=Eru Docker Proxy
After=network.target 
After=network-online.target
Wants=network-online.target
Before=docker.service

[Service]
Type=simple
# set GOMAXPROCS to number of processors
EnvironmentFile=/etc/eru/barrel.conf
ExecStart=/bin/bash -c "GOMAXPROCS=$(nproc) /usr/bin/eru-barrel"
Restart=on-failure
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
```
3. Create install.sh and execute it, IF you have minions/calico-libnetwork-plugin installed, DO REMEMBER UNINSTALL minions/calico-libnetwork-plugin before execute install.sh
```
#!/bin/bash
declare -a FILES=( 
  "barrel.conf" "/etc/eru/"
  "eru-barrel" "/usr/bin/"
  "eru-barrel.service" "/usr/lib/systemd/system/"
)

copy_file () {
  echo "copy $1 to $2"
  cp "$1" "$2"
}

if [ -d "/etc/eru" ];
then
  echo "/etc/eru exists"
else 
  echo "create /etc/eru"
  mkdir -p /etc/eru
fi

echo "===copy files==="
for i in $(eval echo "{0..$((${#FILES[@]} - 1))..2}") 
do
  copy_file "${FILES[${i}]}" "${FILES[$((i + 1))]}"
done

echo "===start service==="
systemctl enable eru-barrel.service
systemctl start eru-barrel.service

echo "===barrel install success==="
```