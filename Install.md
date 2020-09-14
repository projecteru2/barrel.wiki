# Before Install
* If you have minions or calico libnetwork plugin installed already, remember to uninstall it before execute install.sh<br>
* Running the [Script](//github.com/projecteru2/barrel/wiki/Check-Namespace) to check namespace on each machine 


# Install by bin releases
1. Download releases from [Releases](//github.com/projecteru2/barrel/releases) and unzip the archive, you will have main executable
2. Create barrel.conf and eru-barrel.service, you may edit them according to [Config](//github.com/projecteru2/barrel/wiki/Config)
* barrel.conf
```
ETCD_ENDPOINTS=http://127.0.0.1:2379
DOCKERD_SOCKET_PATH=unix:///var/run/docker.sock
BARREL_HOSTS=unix:///var/run/barrel.sock
```

* eru-barrel.service
a. eru-barrel should start before docker.service, and want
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
EnvironmentFile=-/etc/eru/barrel.conf
ExecStart=/bin/bash -c "GOMAXPROCS=$(nproc) /usr/bin/eru-barrel"
Restart=on-failure
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
```
3. Create install.sh and execute it, IF you have minions installed, DO UNINSTALL minions before execute install.sh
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

# Install from sources
Download the sources, execute 'make build' under the root, you will have binary under root

# Verify
You may verify the install by [Quick Start](https://github.com/projecteru2/barrel/wiki/Quick-Start)