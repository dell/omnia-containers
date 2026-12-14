# Set up the OIM

## Overview

`omnia.sh --setup-venv` installs the Main environment during the first setup,
creates or updates the shared Python virtual environment, initializes the
selected modules, and ensures that an active catalog exists. Later setup runs preserve the installed
environment. Use this command to set up the Omnia Infrastructure Manager
(OIM).

## Prerequisites

- Use an Omnia source checkout on the OIM.
- Install Python 3.11 or later. `omnia.sh` searches for `python3.12`, `python3.11`,
  and then `python3`.
- Use an account that can write to `/etc/omnia`, `/etc/profile.d`, the
  configured data path, and the configured virtual-environment path.
- Make the Python and Ansible Galaxy package sources declared by the modules
  available during initialization.
- [Configure `src/main/omnia.env`](configure_environment.md). In particular:

    - `SYSTEM_ADMIN_NIC_IPV4` must be an IPv4 address assigned to the OIM.
    - `SYSTEM_HOSTNAME` must match `hostname -s`.
    - `SYSTEM_ADMIN_NIC_IPV6`, when set, must be an IPv6 address assigned to the same interface as `SYSTEM_ADMIN_NIC_IPV4`.

!!! warning "Containers are affected by the IPv6 subnet"

    If you enable the IPv6 subnet on the default Podman network, some containers are affected.

## Procedure

1. Change to the Main source directory:

    ```bash title="Run on: OIM host"
    cd src/main
    ```

2. Run setup:

    ```bash title="Run on: OIM host"
    ./omnia.sh --setup-venv
    ```

    The short form is `./omnia.sh -s`. The command:

    - Installs `omnia.env` as `/etc/omnia/omnia.env` during the first setup.
      Subsequent setup runs preserve the installed file unless `--force-env`
      is specified.
    - Creates `/etc/profile.d/omnia-env.sh`.
    - Validates the OIM hostname, domain name, and administrative NIC address.
      The hostname and admin IP must match the system; domain name mismatch
      produces a warning.
    - Validates the OIM name `<SYSTEM_HOSTNAME>.<SYSTEM_DOMAIN_NAME>` as a DNS name. This check runs whether or not you set an IPv6 address.
    - Validates `SYSTEM_ADMIN_NIC_IPV6` when you set it. The address must be valid, must not be a rejected class, and must be on the interface of `SYSTEM_ADMIN_NIC_IPV4`. Its /64 network must not overlap `fd00:88::/64`.
    - Checks `/etc/hosts` for unmarked lines that map the OIM name to an address other than the declared addresses.
    - Stops before any change when a validation error exists. Setup reports all errors together.
    - Writes the managed `/etc/hosts` lines for the OIM name. The lines carry the IPv4 address and, when you set it, the IPv6 address.
    - Asks `Enable IPv6 on the default Podman network? [y/N]` when you set `SYSTEM_ADMIN_NIC_IPV6` and the network has no IPv6. Enter `y` to add the subnet `fd00:88::/64`. Any other answer skips the change.
    - Creates `<OMNIA_DATA_PATH>`, `<OMNIA_DATA_PATH>/.data`, and the virtual
      environment at `OMNIA_VENV_PATH`.
    - Upgrades `pip`, `setuptools`, and `wheel` in the virtual environment.
    - Runs each selected module's `domain-init.sh`.
    - Installs the default catalog at `CATALOG_FILE_PATH` only when an active
      catalog does not already exist. Deployment-specific catalogs remain
      available for explicit selection with `--select-catalog`.
    - Installs shared Bash completion for `omnia.sh` in `/etc/bash_completion.d`.

3. Use setup options when required:

    | Option | Result |
    |---|---|
    | `--deps-only` | Install module dependencies without staging module inputs. |
    | `--force-deps` | Bypass the dependency cache and reinstall dependencies. |
    | `--force-env` | Replace `/etc/omnia/omnia.env` with `src/main/omnia.env`. Use only when intentionally resetting the installed environment from the source template. |
    | `--skip <domain,...>` | Skip the modules identified by the listed internal domain names during initialization. |
    | `--dry-run` | Preview the modules that would be initialized. Environment and virtual-environment setup, catalog copying, and other setup operations still run. |
    | `--skip-catalog` | Do not install a missing default catalog. An existing active catalog is always preserved. |

    For example:

    ```bash title="Run on: OIM host"
    ./omnia.sh --setup-venv --skip telemetry,utils
    ```

4. Load the installed environment and activate the virtual environment:

    ```bash title="Run on: OIM host"
    source /opt/omnia/activate-omnia.sh
    ```

    If `OMNIA_DATA_PATH` is customized, source
    `<OMNIA_DATA_PATH>/activate-omnia.sh` instead.

## Verification

Verify the installed environment and dependencies:

```bash title="Run on: OIM host"
ansible --version
pip list
ansible-galaxy collection list
ls /etc/omnia/omnia.env
```

To verify a dual-stack OIM, list the managed hosts lines and inspect the default Podman network:

```bash title="Run on: OIM host"
grep 'Omnia OIM dual-stack hostname' /etc/hosts
podman network inspect podman
```

The first command lists one managed line for each OIM address. When you enabled the IPv6 subnet, `ipv6_enabled` is `true` in the Podman output and `subnets` includes `fd00:88::/64`.

## Next steps

- [Select or update the catalog](update_catalog.md) when the default catalog
  does not match the required workload, architecture, or VAST selection.
- [Prepare the base infrastructure](prepare_base.md) to validate the core
  domain inputs, collect credentials, and deploy the services required before
  repository synchronization and image building.

## Troubleshooting

- **`SYSTEM_ADMIN_NIC_IPV4` is missing or invalid**: Before the first setup,
  set a valid IPv4 address in `src/main/omnia.env`. After setup, update
  `/etc/omnia/omnia.env`. Setup validates that the address is actually
  assigned to a local network interface.
- **The administrative address is not local**: Select an address assigned to
  an OIM network interface. Setup fails if the address is not found on any
  local interface.
- **The hostname check fails**: Make `SYSTEM_HOSTNAME` match `hostname -s`.
  Setup fails if this value does not match the actual system hostname.
- **Domain name mismatch**: A mismatch between `SYSTEM_DOMAIN_NAME` and
  `hostname -d` produces a warning but does not block setup. Fix the domain
  name or update the system domain if needed.
- **Setup reports `Environment validation failed with <n> error(s)`**: Setup found one or more validation errors, reported all of them, and changed nothing. Fix each reported error and run setup again.
- **The IPv6 address is rejected**: The error names `SYSTEM_ADMIN_NIC_IPV6` and the value. It states that the value `is not a valid IPv6 address`, or that it is a link-local, loopback, multicast, unspecified, IPv4-mapped, or reserved address. Set a valid global unicast or unique-local address, or remove the variable.
- **The IPv6 address is not on the admin interface**: The error reads `SYSTEM_ADMIN_NIC_IPV6 (<address>) is not assigned to interface '<interface>'`, and setup lists the global IPv6 addresses that the interface holds. Assign the address to that interface, or set an address that the interface holds.
- **The OIM name is rejected**: The error reads `canonical hostname '<name>' contains invalid DNS label '<label>'`, `contains an empty label`, or `exceeds 253 characters`. Setup runs this check whether or not you set an IPv6 address. For example, a domain name that contains an underscore fails. Correct `SYSTEM_HOSTNAME` or `SYSTEM_DOMAIN_NAME` in `/etc/omnia/omnia.env`.
- **A subnet collision is reported**: The error reads `SYSTEM_ADMIN_NIC_IPV6 (<address>) is in subnet <network> which overlaps Podman reserved subnet fd00:88::/64`. Set an admin IPv6 address whose /64 network does not overlap `fd00:88::/64`.
- **`/etc/hosts` has a conflicting line**: The error reads `/etc/hosts contains operator-managed entries for <OIM name> that conflict with the declared addresses`, and setup lists each line with the expected address. Correct or remove the listed lines, and then run setup again. Setup changes nothing in `/etc/hosts` until you do.
- **The Podman IPv6 subnet is not added**: The setup summary shows `Podman IPv6: not enabled (operator declined)`. You entered an answer other than `y`, or setup ran without input. Run setup again and enter `y`.
- **Python is unavailable or older than 3.12**: Install a supported Python
  version and rerun setup.
- **Setup was interrupted**: Rerun `./omnia.sh --setup-venv`; Main reports that
  the virtual environment might be incomplete.
- **A dependency remains cached**: Rerun setup with `--force-deps`.
