# SSH Client

## Example exploit that utilises SSH communication as a client

```python
```

## SSHClient Methods

### SSHClient.ssh_create

Create SSHCli object

**Params**

| Param | Type | Description | Required |
|---|---|---|---|
| ssh_target | str | target SSH server IP address | no, default=exploit.target |
| ssh_port | int | target SSH server port | no, default=exploit.port |

**Returns**

| Type | Description |
|---|---|
| SSHCli | SSHCli object that is used for communication |

**Example**

```python
```

## SSHCli Methods

### SSHCli.login

Login to SSH server

**Params**

| Param | Type | Description | Required |
|---|---|---|---|
| username | str | SSH account username | yes |
| password | str | SSH account password | yes |
| retries | int | number of login attempts retries | no, default=1 |

**Returns**

| Type | Description |
|---|---|
| bool | True if login was successful, False otherwise |

**Example**

```python
```

### SSHCli.login_pkey

Login to SSH server with private key

**Params**

| Param | Type | Description | Required |
|---|---|---|---|
| username | str | SSH account username | yes |
| priv_key | str | SSH account private key | yes |
| retries | int | number of login attempts retries | no, default=1 |

**Returns**

| Type | Description |
|---|---|
| bool | True if login was successful, False otherwise |

**Example**

```python
```

### SSHCli.test_connect

Test connection to SSH server

**Params**

* None

**Returns**

| Type | Description |
|---|---|
| bool | True if test connection was successful, False otherwise |

**Example**

### SSHCli.execute

Execute command on SSH server

**Params**

| Param | Type | Description | Required |
|---|---|---|---|
| cmd | str | command to execute on SSH server | yes |

**Returns**

| Type | Description |
|---|---|
| str | command output |

**Example**

### SSHCli.get_file

Get file from SSH server

**Params**

| Param | Type | Description | Required |
|---|---|---|---|
| remote_file | str | remote file on the SSH server | yes |
| local_file | str | local file that it should be saved to | yes |

**Returns**

| Type | Description |
|---|---|
| bool | True if retrieving file was successful, False otherwise |

**Example**

### SSHCli.get_content

Get file content from SSH server

**Params**

| Param | Type | Description | Required |
|---|---|---|---|
| remote_file | str | remote file on the SSH server | yes |

**Returns**

| Type | Description |
|---|---|
| str | file content from the SSH server |

**Example**

```python
```

### SSHCli.send_file

Send file to SSH server

**Params**

| Param | Type | Description | Required |
|---|---|---|---|
| local_file | str | local file that should be send to the SSH server | true |
| dest_file | str | destination file that content should be saved to | true |

**Returns**

| Type | Description |
|---|---|
| bool | True if sending file was successful |

**Example**

```python
```

### SSHCli.send_content

Send file content to SSH server

**Params**

| Param | Type | Description | Required |
|---|---|---|---|
| content | str | data that should be sent to file through SSH | yes |
| dst_file | str | destination file that should be saved to | yes|

**Returns**

| Type | Description |
|---|---|
| bool | True if sending file content was successful, False otherwise |

**Example**

```python
```

### SSHCli.interactive

**Params**

Start interactive mode with SSH server

* None

**Returns**

* None

**Example**

```python
```

### SSHCli.close

Close SSH connection

**Params**

* None

**Returns**

| Type | Description |
|---|---|
| bool | True if closing connection was successful, False otherwise

**Example**

```python
```

