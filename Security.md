# Security

## Key forwarding + screen

### Keyforwarding

In `$HOME/.ssh/config` (on the local machine):

```
AddKeysToAgent yes

Host fugaku
  HostName fugaku.r-ccs.riken.jp
  User u100XX # replace with username
  ForwardAgent yes
```

### Setting

In `$HOME/.ssh/rc` (on Fugaku):

```
#!/bin/bash
if [ -S "$SSH_AUTH_SOCK" ]; then
  ln -sf "$SSH_AUTH_SOCK" "$HOME/.ssh/ssh_auth_sock_$(hostname)"
fi
```

In `$HOME/.ssh/config` (on Fugaku):

```
Host login* fn01sv*
  ForwardAgent yes
```

In `$HOME/.screenrc` (on Fugaku):

```
setenv SSH_AUTH_SOCK $HOME/.ssh/ssh_auth_sock_$HOSTNAME
```

### Disclaimer

- This setup does not (cannot) forward ssh keys to compute nodes (because you need to go through `pjsub --interactive`).
- Because of that it is advised to use [screen](https://www.gnu.org/software/screen/manual/screen.html), which enables quick switching between compute and login nodes.
