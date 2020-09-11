* Use the following script to check calico namespace
* Run with './check_namespace.py clouddev', the first argument is the name of calico network
```python
#!/usr/bin/env python3

import sys
import subprocess
from string import Template
import json
import re

white_spaces_regex = re.compile("\s+")

def create_container() -> str:
  process = subprocess.Popen(
    ['docker', 'container', 'create', '--network', sys.argv[1], 'nginx'],
    stdout=subprocess.PIPE, 
    stderr=subprocess.PIPE
  )
  stdout, stderr = process.communicate()
  if stdout == b'':
    raise Exception('create container error')
  return stdout[:len(stdout) - 1].decode()

def start_container(id: str):
  process = subprocess.Popen(
    ['docker', 'container', 'start', id],
    stdout=subprocess.PIPE, 
    stderr=subprocess.PIPE
  )
  stdout, stderr = process.communicate()
  if stdout == b'':
    raise Exception(
      Template('start container $id failed, cause = $cause')
        .substitute({'id': id, 'cause': stderr[:len(stderr) - 1].decode()})
    )

def inspect_container_addr(id: str) -> str:
  process = subprocess.Popen(
    ['docker', 'container', 'inspect', id],
    stdout=subprocess.PIPE, 
    stderr=subprocess.PIPE
  )
  stdout, stderr = process.communicate()
  if stdout == b'':
    raise Exception(
      Template('inspect container $id failed, cause = $cause')
        .substitute({'id': id, 'cause': stderr[:len(stderr) - 1].decode()})
    )
  result = stdout[:len(stdout) - 1].decode()
  container_infos = json.loads(result)
  if len(container_infos) != 1:
    raise Exception(
      Template('inspect container $id failed, cause = $cause')
        .substitute({'id': id, 'cause': 'less then or more then one container is inspected'})
    )
  return container_infos[0]['NetworkSettings']['Networks'][sys.argv[1]]['IPAddress']

def look_up_namespace(ip: str) -> str:
  process = subprocess.Popen(
    ['calicoctl', 'get', '--all-namespaces', 'weps'],
    stdout=subprocess.PIPE, 
    stderr=subprocess.PIPE
  )
  stdout, stderr = process.communicate()
  if stdout == b'':
    raise Exception(
      Template('look up namespace by ip $ip failed, cause = $cause')
        .substitute({'ip': ip, 'cause': stderr[:len(stderr) - 1].decode()})
    )
  table = stdout[:len(stdout) - 1].decode().split('\n')
  if len(table) <= 1:
    return ""
  for line in table:
    values = white_spaces_regex.split(line)
    if len(values) >= 3 and values[3].startswith(ip):
      return values[0]
  return ""

def remove_container(id: str):
  process = subprocess.Popen(
    ['docker', 'container', 'rm', id, '--force'],
    stdout=subprocess.PIPE, 
    stderr=subprocess.PIPE
  )
  stdout, stderr = process.communicate()
  if stdout == b'':
    raise Exception(
      Template('remove container $id failed, cause = $cause')
        .substitute({'id': id, 'cause': stderr[:len(stderr) - 1].decode()})
    )

def main():
  containerID = create_container()
  print("created container " + containerID)
  start_container(containerID)
  address = inspect_container_addr(containerID)
  print("container address = " + address)
  print("namespace = " + look_up_namespace(address))
  remove_container(containerID)

if __name__ == '__main__':
  sys.exit(main())
```