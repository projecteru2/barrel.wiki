# Make sure you have calico node running, and minions/calico-libnetwork-plugin is disabled

1. Download releases from [Releases](//github.com/projecteru2/barrel/releases) and unzip the archive, you will have main executable
2. Check your calico node namespace according to [Check Namespace](//github.com/projecteru2/barrel/wiki/Check-Namespace)
3. Set Environment Variables
```
export ETCD_ENDPOINTS=http://127.0.0.1:2379
export DOCKERD_SOCKET_PATH=/var/run/docker.sock
export BARREL_HOSTS=unix:///var/run/barrel.sock
# if namespace of step.2 is 'libnetwork' other then your hostname, then uncomment the line below
# export CALICO_LIBNETWORK_NAMESPACE=libnetwork
```
4. Execute eru-barrel with command below
```
sudo --preserve-env=ETCD_ENDPOINTS --preserve-env=DOCKERD_SOCKET_PATH --preserve-env=BARREL_HOSTS --preserve-env=CALICO_LIBNETWORK_NAMESPACE ./eru-barrel
```
5. Create docker network
```
# driver and ipam-driver name is fixed, don't change them
# subnet should be one cidr address of calico ip-pool
docker network create --ipam-driver calico-ipam --driver calico --subnet 10.1.0.0/16 barrelnet
```
6. Create fixed ip container and start it, recording its ip
```
docker run --label fixed-ip --network barrelnet busybox:latest /bin/ash
```
7. Stop the fixed container and restart it to check whether the ip is changed
8. Remove the container and check whether the ip is released
```
calicoctl ipam show --ip 10.1.0.1
```