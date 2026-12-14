# Configure the Main environment

## Overview

`src/main/omnia.env` is the initial environment template. During the first OIM
setup, Main installs it as `/etc/omnia/omnia.env` and creates
`/etc/profile.d/omnia-env.sh` so that new login shells load the installed
values. After installation, `/etc/omnia/omnia.env` is authoritative and
subsequent setup runs preserve it.

## Prerequisites

- Use an Omnia source checkout on the OIM.
- Identify the IPv4 address assigned to the OIM administrative interface.
- (Optional) To enable dual-stack, assign an IPv6 address to the same interface as the IPv4 address.
- Confirm the OIM short hostname with `hostname -s`.
- Decide whether the default data, project, virtual-environment, domain, and
  catalog paths are suitable for the deployment.

!!! warning "Containers are affected by the IPv6 subnet"

    If you enable the IPv6 subnet on the default Podman network, some containers are affected.

## Procedure

1. Change to the Main source directory and open `src/main/omnia.env`:

    ```bash title="Run on: OIM host"
    cd src/main
    vi omnia.env
    ```

2. Set `SYSTEM_ADMIN_NIC_IPV4` to an address assigned to the OIM. Review the
   optional values and keep or replace their supplied defaults:

    ```bash title="File: src/main/omnia.env"
    SYSTEM_ADMIN_NIC_IPV4=172.16.107.254
    # SYSTEM_ADMIN_NIC_IPV6=fd00:41:13::150
    OMNIA_DATA_PATH=/opt/omnia
    OMNIA_PROJECT_NAME=project_default
    SYSTEM_HOSTNAME=oim
    SYSTEM_DOMAIN_NAME=omnia.cluster
    OMNIA_VENV_PATH=/opt/omnia/venv
    OMNIA_VERSION=2.3.0.0
    CATALOG_FILE_PATH=${OMNIA_DATA_PATH}/catalog/catalog_rhel.json
    ```

    - `SYSTEM_ADMIN_NIC_IPV4` must be an IPv4 address assigned to a local OIM interface.
    - `SYSTEM_HOSTNAME` must match the value returned by `hostname -s`. Setup validates this and fails if it does not match.
    - A mismatch between `SYSTEM_DOMAIN_NAME` and `hostname -d` produces a warning but does not block setup.
    - `SYSTEM_ADMIN_NIC_IPV6` is optional. To enable dual-stack, remove the leading `#` and set an IPv6 address that is assigned to the same interface as `SYSTEM_ADMIN_NIC_IPV4`. Leave it commented out or empty for IPv4 only. For the address rules, see [Dual-stack (IPv6) settings](../../Reference/Configuration/omnia_env.md#dual-stack-ipv6-settings).
    - Omnia derives `SYSTEM_OIM_HOSTNAME` from `SYSTEM_HOSTNAME` and `SYSTEM_DOMAIN_NAME`. Do not set it. Setup fails when the derived name is not a valid DNS name.

    !!! note

        After the first setup, edit `/etc/omnia/omnia.env` for configuration
        changes. If you instead update `src/main/omnia.env`, run
        `./omnia.sh -s --force-env` to replace the installed environment with
        the updated source file.

3. Install the environment as part of OIM setup:

    ```bash title="Run on: OIM host"
    ./omnia.sh --setup-venv
    ```

4. After setup, load the installed environment and activate the shared virtual
   environment in the current shell:

    ```bash title="Run on: OIM host"
    source /opt/omnia/activate-omnia.sh
    ```

    If `OMNIA_DATA_PATH` is customized, source
    `<OMNIA_DATA_PATH>/activate-omnia.sh` instead.

## Verification

Verify that Main installed the source configuration and exported the selected
values:

```bash title="Run on: OIM host"
source /etc/profile.d/omnia-env.sh
printf '%s\n' "$SYSTEM_ADMIN_NIC_IPV4"
printf '%s\n' "$SYSTEM_ADMIN_NIC_IPV6"
printf '%s\n' "$SYSTEM_OIM_HOSTNAME"
printf '%s\n' "$OMNIA_DATA_PATH"
printf '%s\n' "$OMNIA_PROJECT_NAME"
```

The printed values must match `/etc/omnia/omnia.env`. `SYSTEM_OIM_HOSTNAME` is the exception. It prints `<SYSTEM_HOSTNAME>.<SYSTEM_DOMAIN_NAME>`, which Omnia derives. `SYSTEM_ADMIN_NIC_IPV6` prints an empty line for an IPv4-only OIM.

## Enable or disable dual-stack (optional)

Dual-stack adds an IPv6 address to the OIM identity. Add or remove `SYSTEM_ADMIN_NIC_IPV6` in the installed environment, and then run setup again. Setup validates the address, updates the managed `/etc/hosts` lines, and prepares the default Podman network.

To enable dual-stack, complete the following steps:

1. Assign the IPv6 address to the same interface as `SYSTEM_ADMIN_NIC_IPV4`. Omnia does not assign it.

2. Open `/etc/omnia/omnia.env` and set the address:

    ```bash title="File: /etc/omnia/omnia.env"
    SYSTEM_ADMIN_NIC_IPV6=<ipv6_address>
    ```

3. Run setup from the Main source directory:

    ```bash title="Run on: OIM host"
    cd src/main
    ./omnia.sh --setup-venv
    ```

4. When setup asks `Enable IPv6 on the default Podman network? [y/N]`, enter `y`.

    Setup prints `Admin IPv6` with the address and `Podman IPv6: enabled` with the subnet. When setup finds validation errors, it reports all of them and changes nothing.

5. Verify the managed hosts lines and the default Podman network:

    ```bash title="Run on: OIM host"
    grep 'Omnia OIM dual-stack hostname' /etc/hosts
    podman network inspect podman
    ```

    The first command lists one managed line for each OIM address. In the Podman output, `ipv6_enabled` is `true` and `subnets` includes `fd00:88::/64`.

To disable dual-stack, complete the following steps:

1. Open `/etc/omnia/omnia.env` and remove `SYSTEM_ADMIN_NIC_IPV6`, or set it to an empty value.

2. Run setup again:

    ```bash title="Run on: OIM host"
    cd src/main
    ./omnia.sh --setup-venv
    ```

    Setup removes the IPv6 line from the managed `/etc/hosts` lines.

3. Remove the IPv6 subnet from the default Podman network manually. Setup does not remove it. When it finds the subnet, setup prints a note that names it.

## Next steps

- [Set up the OIM](setup_oim.md) to install the configured environment and
  create the shared virtual environment.

## Troubleshooting

- **The administrative address is rejected**: Set `SYSTEM_ADMIN_NIC_IPV4` to
  an IPv4 address assigned to a local OIM interface. Setup validates that the
  address is actually present on a local network interface.
- **Hostname validation fails**: Make `SYSTEM_HOSTNAME` match `hostname -s`.
  Setup fails if this value does not match the actual system hostname.
- **Domain name mismatch**: A mismatch between `SYSTEM_DOMAIN_NAME` and
  `hostname -d` produces a warning but does not block setup. Fix the domain
  name or update the system domain if needed.
- **The IPv6 address is rejected**: Set `SYSTEM_ADMIN_NIC_IPV6` to a valid global unicast or unique-local address, or remove it. Setup rejects link-local, loopback, multicast, unspecified, IPv4-mapped, and reserved addresses. For the error messages, see [Set up the OIM](setup_oim.md#troubleshooting).
- **The IPv6 address is not assigned to the admin interface**: Assign the address to the interface that holds `SYSTEM_ADMIN_NIC_IPV4`, or use an address that the interface holds. The error names the interface.
- **The OIM name is rejected**: Correct `SYSTEM_HOSTNAME` or `SYSTEM_DOMAIN_NAME` so that `<SYSTEM_HOSTNAME>.<SYSTEM_DOMAIN_NAME>` is a valid DNS name. For example, a domain name cannot contain an underscore.
- **The installed values did not change**: After the first setup, edit
  `/etc/omnia/omnia.env` for normal configuration changes. To intentionally
  replace it with `src/main/omnia.env`, run
  `./omnia.sh --setup-venv --force-env`.
- **The activation script is not at `/opt/omnia`**: Use the configured
  `OMNIA_DATA_PATH` when locating `activate-omnia.sh`.
