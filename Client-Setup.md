# Client Setup

## Automatic

TODO

## Manual

### Build the Client

The CeNo client must currently be built from its source. To do this, you must
have the most recent version of Google's Golang compiler installed on your.
See the [official site](https://golang.org/doc/install) for instructions.

The following commands will build and run the client.
Note: <path-to-ceno> must be replaced with the path to where you installed CeNo

```
cd <path-to-ceno>/ceno-node/src/
./build.sh
./client
```

### Configure Proxy Settings

Next you must configure your browser or operating system to use CeNo client as
an HTTP proxy.  The address/hostname you will want to use is `localhost` and
the port number is specified in the `PortNumber` field of `ceno-node/config/client.json`, the default being `3090`.

[Instructions for Google Chrome](https://support.google.com/chrome/answer/96815?hl=en)

Alternatively, if using Chromium, execute the following terminal command: `chromium --proxy-server=http://127.0.0.1:3090`

[Instructions for Firefox](http://www.wikihow.com/Enter-Proxy-Settings-in-Firefox)

### Install Browser Plugin

#### Chrome/Chromium

1. Navigate to `chrome://extensions` in chromium
2. Check the `Developer Mode` checkbox in the top right corner of the page
3. Click the `Load unpacked extension...` button
4. Open the `ceno-chrome` directory in the file dialog

#### Firefox

TODO

## Configuration

The `ceno-node/config/client.json` file contains the configuration settings
for the client. You can change any setting you like by modifying the value
between quotation marks on the right side of the colon (:) symbol. The fields
in the configuration file are as follows.

`PortNumber` is the port the CeNo client server should listen on. It must be of the format `:<number>` where `<number>` is an integer value greater than 1024 and less than 65536.

`CacheServer` is the full address of the Local Cache Server (LCS) responsible for searching for documents in the local and distributed storage mediums. Chances are you may only want to change the port number, after the colon (:).

`RequestServer` is the full address of the local Request Server (RS) responsible for starting the request exfiltration process that will get the document you want access to into the distributed cache. Like with the cache server, you are likely to only want to change the port number.

`ErrorMsg` is the error message that will be displayed on the page that the client will serve you in the case that an attempt at exfiltrating your request fails.

`PleaseWaitPage` is the path to the page that will be served to you while CeNo looks for the documents you have requested.