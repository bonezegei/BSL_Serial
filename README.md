# BSL_Serial

**BSL_Serial** is a native serial communication library for the **Bonezegei Scripting Language (BSL)**. It supports serial port discovery, connection, reading, writing, automatic receive callbacks, and error callbacks on Windows and Linux.

## Table of Contents

- [Installation](#installation)
- [Getting Started](#getting-started)
- [Examples](#examples)
- [API Reference](#api-reference)
- [Callbacks](#callbacks)
- [License and Author](#license-and-author)

## Installation

Install the library through the BSL Package Manager:

```bash
bzg install serial
```

Alternatively, load the native library directly in a `.bzg` script:

```javascript
include("lib/serial.bzg");
```

Windows and Linux native libraries are available in the project distribution:

- Windows: `serial.dll`
- Linux: `bsl_serial.so` or `serial.so`

## Getting Started

Create one serial object, register the callbacks, connect to a port, and close it when finished.

```javascript
include("lib/serial.bzg");

var serial = serial();

serial.onReceive = function(data) {
    print(data);
};

serial.onError = function(error) {
    print("Serial error: " + error);
};

var status = serial.connect("COM15", 9600);

if (status == 1) {
    serial.write("START");
}
else {
    print("Unable to connect");
}

serial.close();
```

The receive monitor starts automatically after a successful `connect()`.

## Examples

### List Available Serial Ports

```javascript
include("lib/serial.bzg");

var serial = serial();
var ports = serial.list();

for (var i = 0; i < sizeof(ports); i++) {
    print(ports[i]);
}
```

### Automatic Receive Callback

```javascript
var serial = serial();

serial.onReceive = function(data) {
    print("Received: " + data);
};

serial.connect("COM15", 9600);
serial.write("GET_DATA");
```

### Error Callback

```javascript
var serial = serial();

serial.onError = function(error) {
    print("Serial error: " + error);
};

if (serial.connect("COM15", 9600) != 1) {
    print("Connection failed");
}
```

### Read and Write Manually

```javascript
var serial = serial();

if (serial.connect("COM15", 9600) == 1) {
    serial.write("HELLO");

    var data = serial.read();
    if (sizeof(data)) {
        print(data);
    }

    serial.close();
}
```

### Stop and Restart Monitoring

```javascript
var serial = serial();

serial.onReceive = function(data) {
    print(data);
};

serial.connect("COM15", 9600);

serial.stop();
// Data is no longer passed to onReceive while stopped.

serial.start();
// Automatic receive monitoring resumes.
```

## API Reference

| Function | Return Value | Description |
| :--- | :--- | :--- |
| `serial()` | `object` | Creates a serial communication object. |
| `serial.connect(port, baudRate)` | `1` on success, `-1` on failure | Opens and configures a serial port. |
| `serial.read()` | `string`, `0`, or `null` | Reads available data from the serial port. |
| `serial.write(data)` | Number of bytes written or `-1` | Writes a string to the serial port. |
| `serial.list()` | `array` | Returns the available serial port names. |
| `serial.start()` | `1` or `0` | Starts automatic receive monitoring. |
| `serial.stop()` | `1` or `0` | Stops automatic receive monitoring. |
| `serial.close()` | `null` | Stops monitoring and closes the serial port. |

### Supported Baud Rates

Windows accepts the configured numeric baud rate through the Windows serial configuration API.

Linux supports:

- `9600`
- `19200`
- `38400`
- `57600`
- `115200`

Other baud rates fall back to `9600` on Linux.

## Callbacks

### `onReceive`

Called automatically when data is received after `connect()` or `start()`.

```javascript
serial.onReceive = function(data) {
    print(data);
};
```

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `data` | `string` | Data received from the serial port. |

### `onError`

Called when the library detects a connection, configuration, read, write, or monitor error.

```javascript
serial.onError = function(error) {
    print(error);
};
```

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `error` | `string` | Description of the serial port error. |

## Building

### Windows

```bash
gcc main.c -o serial.exe -ladvapi32 -static-libgcc -static
gcc bsl_serial.c -o serial.dll -shared -ladvapi32 -static-libgcc -static
```

For the library as a shared object:

```bash
gcc -shared -fPIC -o bsl_serial.so bsl_serial.c
```

### Raspberry Pi / Linux ARM

```bash
aarch64-linux-gnu-gcc -shared -fPIC -o bslserial.so bsl_serial.c
```

## License and Author

- **Author:** Jofel Batutay ([Bonezegei](https://github.com/bonezegei))
- **Website:** [bonezegei.com](https://bonezegei.com)
