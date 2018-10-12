# SNMP Client

## Example exploit that utilises SNMP communication as a client

```python
```

## SNMPClient Methods

### SNMPClient.snmp_create

Create SNMPCli object

**Params**

| Param | Type | Description | Required |
|---|---|---|---|
| target | str | target SNMP server IP address | no, default=exploit.target |
| port | int | target SNMP port | no, default=exploit.port |

**Returns**

| Type | Description |
|---|---|
| SNMPCli | SNMPCli object that is used for communication |


**Example**

```python
```

## SNMPCli Methods

### SNMPCli.get

**Params**

| Param | Type | Description | Required |
|---|---|---|---|
| community_string | str | SNMP server community string | yes |
| oid | str | SNMP server OID | yes |
| version | int | SNMP protocol version | no, default=1 |
| retries | int | number of retries | no, default=0 |

**Returns**

| Type | Description |
|---|---|
| bytes | SNMP server response |

**Example**

```python
```
