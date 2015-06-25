## Dependencies

To run a bridge node, you will need each of the following pieces of software installed and added to your PATH.

1. Git - Version control system
2. Node.js - Server-side Javascript platform, runtime, and standard library
3. NPM - Node Package Manager

Git can be installed any Linux distribution's package manager.  If you are running OS X, it can be downloaded from
https://www.git-scm.com/downloads or installed using Homebrew (http://brew.sh/).

Node.js is best downloaded from the official site's downloads section (https://nodejs.org/download/).

NPM will come with Node.js.

## Configuration

The first step is to clone the CeNo repository.

```
git clone https://github.com/equalitie/ceno
cd ceno/ceno-bridge
```

Now that you are in the `ceno-bridge` directory, install the libraries it depends on with NPM.

```
npm install
```

It might take a while to complete, but if everything looks like it went smoothly, you can procede to
run the bridge code directly with Node.js.

```
node bundle-server.js
```

At this time, the configuration options for bridge nodes is very minimal and best left alone.

## Hardware Requirements 

TODO

## Security concerns

TODO

