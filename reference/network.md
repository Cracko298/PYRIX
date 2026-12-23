# Network

[Index](README.md)

Wi-Fi, web requests and sockets. Call `net_connect()` first.

## Constants

| Name | Value | Description |
|---|---|---|
| `STREAM_FAILED` | `-1` | `stream_poll()`: it failed. |
| `STREAM_IDLE` | `0` | `stream_poll()`: nothing open. |
| `STREAM_WAITING` | `1` | `stream_poll()`: waiting for the answer. |
| `STREAM_BODY` | `2` | `stream_poll()`: the body is coming. |
| `STREAM_DONE` | `3` | `stream_poll()`: all of it has come. |

```python
state = stream_poll()
if state == STREAM_DONE:
    stream_close()
```

## Response

A web server's answer.

| Field | Type | Description |
|---|---|---|
| `status` | `int` | 200, 404...: what the server answered. |
| `body` | `str` | The body. |
| `headers` | `str` | The status line and the headers, "\r\n" between lines. |

```python
r = http_get("https://example.com/")
if r is not None:
    print(r.status, len(r.body))
```

## Response.header

```python
def header(self, name: str) -> Optional[str]
```

A header's value by name (any case), or None.

```python
r = http_get("https://example.com/")
if r is not None:
    kind = r.header("content-type")
```

## net_available

```python
def net_available() -> bool
```

Whether there is Wi-Fi hardware and a saved network.

```python
if not net_available():
    print("no Wi-Fi hardware or saved network")
```

## net_connect

```python
def net_connect() -> bool
```

Joins the saved network (waits for it); whether it worked.

```python
if net_connect():
    print("online")
```

## net_connected

```python
def net_connected() -> bool
```

Whether it is joined.

```python
print(net_connected())
```

## net_error

```python
def net_error() -> str
```

Why the last network call failed.

```python
print(net_error())
```

## net_address

```python
def net_address() -> str
```

The console's IP address.

```python
print(net_address())
```

## resolve

```python
def resolve(host: str) -> Optional[str]
```

A name's IP address, or None.

```python
ip = resolve("example.com")
if ip is not None:
    print(ip)
```

## ping

```python
def ping(host: str) -> int
```

The round trip to a host in milliseconds, or -1.

```python
ms = ping("example.com")
```

## tcp_exchange

```python
def tcp_exchange(host: str, port: int, data: str, max: int = 4096) -> Optional[str]
```

Connects, sends data, and returns what comes back (up to max bytes) once the other end closes; None on a failure.

```python
reply = tcp_exchange("192.168.1.20", 7000, "ping\n")
```

## http_get

```python
def http_get(url: str) -> Optional[Response]
```

A GET request (http:// or https://); None if it failed (`net_error()` says why).

```python
r = http_get("https://example.com/")
if r is not None:
    print(r.status)
```

## http_post

```python
def http_post(url: str, data: str, content_type: str = "application/x-www-form-urlencoded") -> Optional[Response]
```

A POST request with data as the body.

```python
r = http_post("https://example.com/api", "name=winter")
```

## http_request

```python
def http_request(method: str, url: str, headers: Optional[str] = None, data: Optional[str] = None) -> Optional[Response]
```

Any request: method "PUT", "DELETE"...; headers as "Name: value\r\n" lines.

```python
r = http_request("PUT", "https://example.com/items/3", None, "{}")
```

## http_download

```python
def http_download(url: str, path: str) -> bool
```

Saves what is at url to a file.

```python
ok = http_download("https://example.com/a.png", app_dir() + "/a.png")
```

## url_encode

```python
def url_encode(text: str) -> str
```

text made safe for a URL's query.

```python
print(url_encode("a b&c"))  # a%20b%26c
```

## stream_get

```python
def stream_get(url: str, headers: Optional[str] = None) -> bool
```

Starts a GET whose body is read piece by piece, without waiting.

```python
stream_get("https://example.com/big.txt")
```

## stream_poll

```python
def stream_poll() -> int
```

Moves the stream along; one of STREAM_.

```python
state = stream_poll()
if state == STREAM_BODY:
    chunk = stream_read()
```

## stream_read

```python
def stream_read(max: int = 4096) -> str
```

The body that has come so far, up to max bytes.

```python
chunk = stream_read(1024)
```

## stream_status

```python
def stream_status() -> int
```

The stream's HTTP status.

```python
code = stream_status()
```

## stream_length

```python
def stream_length() -> int
```

The body's length if the server said, else 0.

```python
total = stream_length()
```

## stream_close

```python
def stream_close() -> None
```

Ends the stream.

```python
stream_close()
```

## tcp_connect

```python
def tcp_connect(host: str, port: int) -> int
```

Opens a TCP connection; its socket number, or -1.

```python
sock = tcp_connect("192.168.1.20", 7000)
```

## tcp_listen

```python
def tcp_listen(port: int) -> int
```

Listens for TCP connections on a port; the socket, or -1.

```python
server = tcp_listen(8080)
```

## sock_accept

```python
def sock_accept(sock: int) -> int
```

Waits for a connection to a listening socket; the new socket, or -1.

```python
server = tcp_listen(8080)
client = sock_accept(server)
```

## sock_ready

```python
def sock_ready(sock: int, timeout_ms: int = 0) -> bool
```

Whether there is something to read (or a connection to accept), waiting up to timeout_ms.

```python
sock = tcp_connect("192.168.1.20", 7000)
if sock_ready(sock, 100):
    data = sock_recv(sock)
```

## sock_send

```python
def sock_send(sock: int, data: str) -> int
```

Sends data; the bytes sent, or -1.

```python
sock = tcp_connect("192.168.1.20", 7000)
sent = sock_send(sock, "hello\n")
```

## sock_recv

```python
def sock_recv(sock: int, max: int = 4096) -> Optional[str]
```

Up to max bytes received; None once the other end has closed.

```python
sock = tcp_connect("192.168.1.20", 7000)
data = sock_recv(sock)
if data is None:
    print("closed")
```

## sock_close

```python
def sock_close(sock: int) -> None
```

Closes a socket.

```python
sock = tcp_connect("192.168.1.20", 7000)
sock_close(sock)
```

## udp_open

```python
def udp_open(port: int = 0) -> int
```

A UDP socket, receiving on port (0: any).

```python
udp = udp_open(9000)
```

## udp_send

```python
def udp_send(sock: int, host: str, port: int, data: str) -> int
```

Sends a datagram.

```python
udp = udp_open(9000)
udp_send(udp, "192.168.1.255", 9000, "hello")
```

## udp_recv

```python
def udp_recv(sock: int, max: int = 2048) -> Optional[str]
```

A datagram received, or None.

```python
udp = udp_open(9000)
msg = udp_recv(udp)
if msg is not None:
    print(msg)
```
