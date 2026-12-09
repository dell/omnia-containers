# discovery_config.yml

The Discovery configuration selects the discovery mechanism and identifies the
OME appliance used for OME discovery.

## Location

```text
$OMNIA_DATA_PATH/discovery/input/$OMNIA_PROJECT_NAME/discovery_config.yml
```

The default location is
`/opt/omnia/discovery/input/project_default/discovery_config.yml`.

## Configuration parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `discovery_mechanism` | string | No | `"ome"` | Discovery mechanism. Accepted values: `ome`, `omrs`, `magellan`. When set to `magellan`, `ome_ip` is not required and OME credentials are not prompted. |
| `ome_ip` | IPv4 string | Yes (when mechanism is `ome`) | `""` (empty string) | OME IPv4 address. Required only when `discovery_mechanism` is `ome` or omitted. It must be valid and must not be a loopback address. |

The staged template supplies an empty `ome_ip` placeholder. Replace it with the
OME appliance's IPv4 address before validating or running Discovery.

OME credentials are not stored in this file. The credential workflow creates
the encrypted `discovery_credentials.yml` and its Vault key in the same
project directory.

Discovery supports `ome` (default), `omrs`, and `magellan` as discovery
mechanisms. When `discovery_mechanism` is `magellan`, the `ome_ip` field is not
required. When it is `ome` or omitted, `ome_ip` must be a valid, non-loopback
OME IPv4 address.

## Usage example

```yaml title="File: /opt/omnia/discovery/input/project_default/discovery_config.yml"
ome_ip: "192.168.1.100"
```

```yaml title="Magellan configuration"
discovery_mechanism: "magellan"
```

## Related configuration

- [Network specification](network_spec.md)
- [Discovery contract](../domain_contracts/discovery_contract.md)
- [Discover nodes using OME](../../HowTo/discovery/discover_nodes.md)
- [Admin inventory format](../../HowTo/discovery/discover_nodes_magellan.md#admin_inventorycsv)
- [Redfish vendor configuration](../../HowTo/discovery/discover_nodes_magellan.md#bmc_redfish_configcsv)
- [Discover nodes using Magellan](../../HowTo/discovery/discover_nodes_magellan.md)
