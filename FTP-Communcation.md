# FTP Communication

## Usage
Inherit from `FTPClient` and create `FTPCli`
```python

```

## Methods
### FTPCli.Connect

Connect to FTP server

**Params:**

| param | type | description | required |
|---|---|---|---|
|retries | int | number of retry attempts | no, default=1 |

**Returns:**

|type| description|
|---|---|
|bool| True if connection was successful, False otherwise |

**Example:**
```python
ftp_client = self.ftp_create()
if ftp_client.connect():
    print_status("Connection was successful")
```

### FTPCli.login
### FTPCli.login
### FTPCli.login