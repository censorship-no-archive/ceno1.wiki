## Components

Below are descriptions of each of the major components of CeNo in the order that a request made through
the browser interacts with them.

### Browser Extension

CeNo supplies both Firefox and Chrome/Chromium browser extensions.  These extensions intercept requests
made by the browser using HTTPS and redirects them to the client using standard HTTP.  This is done to
prevent the browser from encrypting the full URL of the request, which the client and Freenet plugin
need access to in order to do a cache lookup.  The client will remember that you intended to use the
HTTPS version of the sie and the bridge node will use it when it makes its request.

### Client

The CeNo client is a proxy server that directs requests to the local cache server and to the request
sender- more on both of these shortly.  It is a configurable interface that presents error pages when
things go wrong.

### Local Cache Server

The LCS sits in front of a Freenet plugin that looks for cached bundles in Freenet.  When you request
a site, a lookup in Freenet is done before making a request to the regular Internet.  This makes the
content stored by CeNo accessible to all CeNo users, so that all individuals in a censored region
immediately gain access to it.

### Request Sender

The request sender forwards requests for sites that do not already have a bundle cached in Freenet onto
a bridge node.  To do so, it sends a Freemail to the bridge node, anonymizing the user's request.

### Bridge Node

Bridge nodes exist across the web in uncensored environments so that they can obtain content from sites
that is censored for CeNo users.  Bridge nodes read Freemails sent by a user's request sender, requests
the site being asked for, bundles the content, and inserts the resulting file in Freenet.

## Distribution

TODO

## Error cases

Waiting for Marios' contribution

