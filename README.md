# Remote Browser for Ansible

Runs [Remote Browser](https://github.com/remotebrowser/remotebrowser) on your own server with systemd and nginx.

## Requirements

* `ansible-core` 2.21 or newer on your computer.
* A Debian or Ubuntu host (x86_64 or aarch64) with KVM and root access over SSH.
* An SMTP account, for the sign-in emails.
* A Postgres database: your own, or the `postgres` role.
* An HTTPS address: your own proxy, or the `tailscale` role.

## Quick start

1. Install the collection:

   ```sh
   ansible-galaxy collection install git+https://github.com/remotebrowser/remotebrowser-ansible.git
   ```

2. Copy an example to `inventory/` in your own project, then change the host name, `PUBLIC_ORIGIN` and the email settings.
   * [`examples/minimal`](examples/minimal): your own database and HTTPS proxy. Send the proxy to `127.0.0.1:8080`.
   * [`examples/all-in-one`](examples/all-in-one): Postgres and Tailscale on the same host. Log the host in to Tailscale first.

3. Save the secrets. They are the names in `vars.yml` that start with `vault_`. Make random ones with `openssl rand -hex 32`.

   ```sh
   ansible-vault create inventory/group_vars/remotebrowser/vault.yml
   ```

4. Set up the host, then deploy:

   ```sh
   ansible-playbook -i inventory --ask-vault-pass remotebrowser.remotebrowser.setup
   ansible-playbook -i inventory --ask-vault-pass remotebrowser.remotebrowser.deploy
   ```

The first deploy builds the browser VM images, so it is slower than the next ones.

To update, run `deploy` again. Choose a version with `-e remotebrowser_version=<branch, tag or commit>`. The new version starts before the old one stops, so the site stays up. Open browser connections close at the switch, and clients must connect again.

## Roles

| Role            | Default | Purpose                                        |
| --------------- | ------- | ---------------------------------------------- |
| `remotebrowser` | on      | The app, its browser VMs and nginx             |
| `postgres`      | off     | Postgres in Docker, with a daily backup        |
| `tailscale`     | off     | HTTPS inside your tailnet                      |

Turn on the optional roles with `postgres_enabled: true` and `tailscale_enabled: true`.

App settings go in `remotebrowser_env`. See the [self-hosting guide](https://github.com/remotebrowser/remotebrowser/blob/main/docs/self-hosting.md). For the role settings, run:

```sh
ansible-doc -t role remotebrowser.remotebrowser.remotebrowser
```

## Development

```sh
uv sync
uv run ansible-lint
uv run ansible-galaxy collection install --force .
uv run ansible-playbook tests/settings.yml
```

## License

[AGPL-3.0-only](LICENSE)
