# remotebrowser

Runs [Remote Browser](https://github.com/remotebrowser/remotebrowser) under systemd, behind nginx.

The role has two entry points:

* `setup` prepares a host.
* `deploy` installs one version of the app and switches to it.

Use them with the playbooks of this collection:

```sh
ansible-playbook -i inventory --ask-vault-pass remotebrowser.remotebrowser.setup
ansible-playbook -i inventory --ask-vault-pass remotebrowser.remotebrowser.deploy
```

For the settings, run:

```sh
ansible-doc -t role remotebrowser.remotebrowser.remotebrowser
```
