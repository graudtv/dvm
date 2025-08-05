# dvm
Docker "VM" - tool for managing docker containers in a virtual-machine-like
manner. Configure VMs in `~/.dvm.conf`, then use `dvm start`/`dvm attach`/`dvm stop`
and other commands to conveniently work with them

## Configuration example
```
# ~/.dvm.conf
version: "1.0"

aliases:
  default: debian

containers:
  debian:
    image: 'debian'
    apt-install: 'vim tmux sudo'
    shared-paths: '~/Documents ~/Downloads'
  fedora:
    image: 'fedora'
    yum-install: 'vim tmux sudo'
    shared-paths: '~/Documents ~/Downloads'
```

## Usage
```
dvm --help
dvm list
dvm attach <container>
...
```
