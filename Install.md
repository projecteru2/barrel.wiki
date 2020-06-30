# Install from binary releases
1. Ensure Dockerd and ETCD is started already.
2. Download archive from our releases, unarchive it and edit minions.conf according to your environments. 
3. Execute install.sh(if it's not executable, run 'chmod +x install.sh'), you will find barrel.service is started by systemd.

# Install from binary
1. Ensure golang environment is installed, and go mod is on.
2. Download sources.
2. Execute 'make install', you will find barrel.service is started by systemd.
