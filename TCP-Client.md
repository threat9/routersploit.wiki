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
tcp_client = self.tcp_create()
```

## TCPCli Methods

### TCPCli.connect

Connect to TCP server

**Params**

* None

**Returns**

| Type | Description |
|---|---|
| bool | True if connection was successful, False otherwise |

**Example**

```python
tcp_client = self.tcp_create()

if tcp_client.connect():
    print_status("Connection to TCP server successful")
    tcp_client.close()
```

### TCPCli.send

Send data to TCP server

**Params**

| Param | Type | Description | Required |
|---|---|---|---|
| data | bytes | data that should be sent to TCP server | yes |

**Returns**

| Type | Description |
|---|---|
| bool | True if sending data was successful, False otherwise |

**Example**

```python
tcp_client = self.tcp_create()

if tcp_client.connect():
    if tcp_client.send(b"Binary data"):
        print_status("Successfully sent data to the server")

    tcp_client.close()
```

### TCPCli.recv

Receive data from TCP server 

**Params**

| Param | Type | Description | Required |
|---|---|---|---|
| num | int | number of bytes that should be received from the server | yes |

**Returns**

| Type | Description |
|---|---|
| bytes | data that was received from the server |

**Example**

```python
tcp_client = self.tcp_create()

if tcp_client.connect():
    if tcp_client.send(b"Binary data"):
        response = tcp_client.recv(1024)
        if response:
            print_status("Received response from the server")
            print_info(response)

    tcp_client.close()
```

### TCPCli.recv_all

Receive all data sent by the server

**Params**

| Param | Type | Description | Required |
|---|---|---|---|
| num | int | number of total bytes that should be received from the server |

**Returns**

| Type | Description |
|---|---|
| bytes | data that was received from the server |

**Example**

```python
tcp_client = self.tcp_create()

if tcp_client.connect():
    if tcp_client.send(b"Binary data"):
        response = tcp_client.recv_all(512)
        if response:
            print_status("Received response from the server")
            print_info(response)

    tcp_client.close()
```

### TCPCli.close

Close connection to TCP server

***Params***

* None

**Returns**

| Type | Description |
|---|---|
| bool | True if closing connection was successful, False otherwise |

**Example**

```python
tcp_client = self.tcp_create()

if tcp_client.connect():
    if tcp_client.send(b"Binary data"):
        print_status("Successfully sent data to the server")

    tcp_client.close()
```

