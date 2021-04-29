You can add more meta data on your container so that barrel may do some automatic operation for you

Definition:
```go
type BarrelLabel struct {
	FixedIP bool
	Mount   []string
}
```

FixedIP could be used to indicate the container require fixed ip(the fixed-ip label will also be supported for compatibility)
Mount is used for clean up when container is removed(clean up when container prune is not supported yet)

Key for the label is BARREL and the value should be encoding in JSON. A sample when create container via cli:
```shell
docker -H unix:///var/run/barrel.sock container create --label BARREL="{\"FixedIP\": true, \"Mount\": [\"/data/rds/cluster01/container01\"]}" --network calico-01 nginx:latest
```