# FTP Communication

## Usage
Inherit from `FTPClient` and create `FTPCli`
```python

```

## Methods
### FTPCli.Connect

Connect to FTP server

**Params**

| param | type | description | required |
|---|---|---|---|
|retries | int | number of retry attempts | no, default=1 |

**Returns**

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

Login to FTP server

**Params**

| Param | Type | Description | Required |
|---|---|---|---|
| username | str | FTP account username | yes |
| password | str | FTP account password | yes |

**Returns**

| Type | Description |
|---|---|
| bool | True if login was successful, False otherwise |

**Example**

```python
ftp_client = self.ftp_create()

if ftp_client.connect():
    if ftp_client.login("admin", "admin"):
        print_success("Successful authentication to FTP server")
```

### FTPCli.test_connect

Test connection to FTP server

**Params**

* None

**Returns**

| Type | Description |
| bool | True if connection was successful, False otherwise |

**Example**

```python
ftp_client = self.ftp_create()
if ftp_client.test_connect():
    print_status("Remote FTP server is listening")
```

### FTPCli.get_content

Get remote file from FTP server

**Params**

| Param | Type | Description | Required |
|---|---|---|---|
| remote_file | str | remote file name | yes |

**Returns**

| Type | Description |
|---|---|
| str | remote file content |

**Example**

```python
ftp_client = self.ftp_create()

if ftp_client.connect():
    print_status("Connection to FTP server was successful")

    response = ftp_client.get_content("/etc/passwd")
    if response:
         print_status("Downloaded /etc/passwd from remote server")
         print_info(response)
```


### FTPCli.close

Close FTP connection

**Params**

* None

**Returns**

| Type | Description |
| bool | True if closing connection was successful, False otherwise |

**Example**

```python

ftp_client = self.ftp_create()

if ftp_client.connect():
    print_status("Start to close connection")
    ftp_client.close()
```