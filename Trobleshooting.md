
##  Cannot connect all hosts with message: _"Exception: Error reading SSH protocol banner"_

- This happens when a single host has more than 10 CPUs.
- The problem is not the script, but the ssh server in the cluster. By default it does not accept more than 10 connections.
- Configure `/etc/ssh/sshd_config:` in the host with `MaxStartups 20:30:60`
- Check [this issue](https://github.com/ssardina-teaching/pacman-contest/issues/26)
- 