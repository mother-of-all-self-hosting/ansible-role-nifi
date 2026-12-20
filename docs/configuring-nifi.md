<!--
SPDX-FileCopyrightText: 2020 - 2024 MDAD project contributors
SPDX-FileCopyrightText: 2020 - 2024 Slavi Pantaleev
SPDX-FileCopyrightText: 2020 Aaron Raimist
SPDX-FileCopyrightText: 2020 Chris van Dijk
SPDX-FileCopyrightText: 2020 Dominik Zajac
SPDX-FileCopyrightText: 2020 Mickaël Cornière
SPDX-FileCopyrightText: 2022 François Darveau
SPDX-FileCopyrightText: 2022 Julian Foad
SPDX-FileCopyrightText: 2022 Warren Bailey
SPDX-FileCopyrightText: 2023 Antonis Christofides
SPDX-FileCopyrightText: 2023 Felix Stupp
SPDX-FileCopyrightText: 2023 Julian-Samuel Gebühr
SPDX-FileCopyrightText: 2023 Pierre 'McFly' Marty
SPDX-FileCopyrightText: 2024 Thomas Miceli
SPDX-FileCopyrightText: 2024 - 2026 Suguru Hirahara
SPDX-FileCopyrightText: 2025, 2026 spatterlight

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# Setting up Apache NiFi

This is an [Ansible](https://www.ansible.com/) role which installs [Apache NiFi](https://nifi.apache.org/) to run as a [Docker](https://www.docker.com/) container wrapped in a systemd service.

Apache NiFi is a easy to use, powerful, and reliable system to process and distribute data.

See the project's [documentation](https://nifi.apache.org/docs/nifi-docs/) to learn what Apache NiFi does and why it might be useful to you.

## Prerequisites

To deploy Apache NiFi using this role it is necessary that:

1. The [community.general](https://github.com/ansible-collections/community.general) collection be installed. This is needed to support modifying XML configuration files.
2. The [community.crypto](https://github.com/ansible-collections/community.crypto) collection be installed. This is needed to create the self-signed HTTPS certificate for Apache NiFi.
3. The `keytool` program be available on the target host. This can be installed via `apt install default-jre` on Debian systems.

## Adjusting the playbook configuration

To enable Apache NiFi with this role, add the following configuration to your `vars.yml` file.

**Note**: the path should be something like `inventory/host_vars/mash.example.com/vars.yml` if you use the [MASH Ansible playbook](https://github.com/mother-of-all-self-hosting/mash-playbook).

```yaml
########################################################################
#                                                                      #
# nifi                                                                 #
#                                                                      #
########################################################################

nifi_enabled: true

nifi_hostname: nifi.example.com

# A passphrase used to generate a self-signed certificate
# which is used to serve Apache NiFi via HTTPS internally
# Generate one using `pwgen -s 64 1`, or some other way
nifi_self_signed_cert_passphrase: ""

# A passphrase used to encrypt sensitive values inputted into NiFi
# Generate one using `pwgen -s 64 1`, or some other way
nifi_sensitive_props_key: ""

# The default login credentials to configure
# The password must be at least 12 characters, generate one using `pwgen -s 32 1`, or some other way
# The salt must be exactly 22 characters, and does not necessarily need to be changed from default value
nifi_login_username: admin
nifi_login_password: my-secure-password

########################################################################
#                                                                      #
# /nifi                                                                #
#                                                                      #
########################################################################
```

### Adjusting the Traefik configuration

Since the Apache NiFi container only supports listening via HTTPS it is necessary to configure Traefik to skip verifying Apache NiFi's HTTPS certificate (since it self-signed).

To do this a custom `serversTransports` must be defined in Traefik's **dynamic** configuration.

```yaml
http:
  serversTransports:
    insecure-nifi-transport:
      insecureSkipVerify: true
```

Or, if you are using the [MASH Traefik](https://github.com/mother-of-all-self-hosting/mash-playbook) role.

```yaml
traefik_provider_configuration_extension_yaml: |
  http:
    serversTransports:
      {{ nifi_traefik_serverstransport }}:
        insecureSkipVerify: true
```

You can use the `nifi_traefik_serverstransport` variable to reference the name dynamically, or just hard-code the value `insecure-nifi-transport`.

### Adjusting the Apache NiFi configuration

There are some additional things you may wish to configure about the component.

Take a look at:

- [`defaults/main.yml`](../defaults/main.yml) for the `nifi_conf_*` variables that you can customize via your `vars.yml` file.

## Installing

After configuring the playbook, run the installation command of your playbook as below:

```sh
ansible-playbook -i inventory/hosts setup.yml --tags=setup-all,start
```

If you use the MASH playbook, the shortcut commands with the [`just` program](https://github.com/mother-of-all-self-hosting/mash-playbook/blob/main/docs/just.md) are also available: `just install-all` or `just setup-all`

## Usage

After running the command for installation, Apache NiFi becomes available at the specified hostname like `https://example.com`.

To get started, open the URL with a web browser to log in to the instance.

To log in to the instance, use the `nifi_login_username` and `nifi_login_password` that you configured. This role always configures them — the playbook refuses to run without a `nifi_login_password` — so Apache NiFi's fallback of generating a random username and password on first start and printing them to the log (`Generated Username [...]` / `Generated Password [...]`) does not happen here.

Note that `nifi_login_password` is bcrypt-hashed with a fixed salt (`nifi_login_salt`), so that re-running the playbook does not produce a different hash every time and needlessly report the task as changed. The consequence is that the same password produces the same hash on every installation of this role, so choose a password with enough entropy to stand on its own (`pwgen -s 32 1`, or some other way).

### Versioning flows in Git

For new installations, use a Git-based Flow Registry Client built into NiFi 2.x. These clients store versioned flows directly in a repository hosted on a supported Git service, so there is no separate Registry service to deploy.

1. In NiFi, open **Controller Settings** → **Registry Clients** and add a client for your Git provider, such as [GitHubFlowRegistryClient](https://nifi.apache.org/components/org.apache.nifi.github.GitHubFlowRegistryClient/) or [GitLabFlowRegistryClient](https://nifi.apache.org/components/org.apache.nifi.gitlab.GitLabFlowRegistryClient/).
2. Edit the client's properties and configure the repository and credentials. Follow the selected client's documentation for repository access and authentication. The credentials need permission to write to the target repository to publish versions.
3. Right-click a process group and choose **Version** → **Start version control**. Select the Git-based client and destination, then save the first version. Confirm that the flow appears in the repository.

Apache has [deprecated the standalone NiFi Registry](https://nifi.apache.org/projects/registry/#deprecation-notice) and plans to remove it in NiFi 3.0. If you already use it, [migrate your versioned process groups](#migrating-to-a-git-based-flow-registry-client) while you are still on NiFi 2.x.

### Migrating to a Git-based Flow Registry Client

If you use the standalone Apache NiFi Registry (e.g. installed with the [Apache NiFi Registry role](https://github.com/mother-of-all-self-hosting/ansible-role-nifi-registry)), you can move your versioned process groups to a Git-based client as below:

1. Inventory the flows and versions in use across your NiFi instances, including nested versioned groups. Back up the Registry's data and save any local changes you want to keep. In the Registry UI, use **Actions** → **Export version** to [export each historical version you need](https://nifi.apache.org/docs/nifi-registry-docs/html/user-guide.html#export-a-flow-version). Keep the exports with their bucket, flow and version information. Publishing a process group through the Git-based client starts a fresh version history.
2. [Add the Git-based client](#versioning-flows-in-git) alongside the existing client. Use a test process group to verify that NiFi can publish to and read from the target repository.
3. For each process group to migrate in place, right-click it and choose **Version** → **Stop version control**, then **Disconnect**. On the same group, choose **Version** → **Start version control**, select the Git-based client and destination, and save the current flow as its first Git-backed version. For nested flows, publish the child groups before the parent so the parent uses their Git-backed versions. See the [NiFi User Guide on starting version control](https://nifi.apache.org/nifi-docs/user-guide.html#start-version-control).
4. Verify that NiFi can read the published flow through the Git-based client and that migrated groups reference it, including any nested versioned groups. Keep the old Registry available until all NiFi instances that use it have migrated and the historical exports are backed up.

## Troubleshooting

User guide is available on [this page](https://nifi.apache.org/docs/nifi-docs/html/user-guide.html).

### Check the service's logs

You can find the logs in [systemd-journald](https://www.freedesktop.org/software/systemd/man/systemd-journald.service.html) by logging in to the server with SSH and running `journalctl -fu nifi` (or how you/your playbook named the service, e.g. `mash-nifi`).
