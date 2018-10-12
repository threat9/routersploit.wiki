# TCP Client

## Example exploit that utilises TCP communication as a client

```python
```

## TCPClient Methods

### TCPClient.tcp_create

Create TCPCli object

**Params**

| Param | Type | Description | Required |
|---|---|---|---|
| target | str | target TCP server IP address | no, default=exploit.target |
| port | int | target TCP server port | no, default=exploit.port |

**Returns**

| Type | Description |
|---|---|
| TCPCli | TCPCli object that is used for communication |

**Example**

```python
```

## TCPCli Methods

### TCPCli.connect

Connect to TCP server

***Params***

* None

***Returns***

| Type | Description |
|---|---|
| bool | True if connection was successful, False otherwise |

***Example***

```python
```

### TCPCli.send

Send data to TCP server

***Params***

| Param | Type | Description | Required |
|---|---|---|---|
| data | bytes | data that should be sent to TCP server | yes |

***Returns***

| Type | Description |
|---|---|
| bool | True if sending data was successful, False otherwise |

***Example***

```python
```

### TCPCli.recv

Receive data from TCP server 

***Params***

| Param | Type | Description | Required |
|---|---|---|---|
| num | int | number of bytes that should be received from the server | yes |

***Returns***

| Type | Description |
|---|---|
| bytes | data that was received from the server |

***Example***

```python
```

### TCPCli.recv_all

Receive all data sent by the server

***Params***

| Param | Type | Description | Required |
|---|---|---|---|
| num | int | number of total bytes that should be received from the server |

***Returns***

| Type | Description |
|---|---|
| bytes | data that was received from the server |

***Example***

```python
```

### TCPCli.close

Close connection to TCP server

***Params***

* None

***Returns***

| Type | Description |
|---|---|
| bool | True if closing connection was successful, False otherwise |

***Example***

```python
```

