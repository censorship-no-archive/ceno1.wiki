## Planning

CeNo! uses peer-to-peer (p2p) networking for content distribution and storage, relying on strong encryption for privacy and plausible deniability. The focus is on ensuring unfettered access to information from some of the most restrictive countries. The project is based around two key principles:

    * Storing information inside the censored region so that citizens can retrieve it locally. Cached content needs to be encrypted and distributed between various nodes. Content is delivered using p2p communication.

    * Maintaining anonymity for bridge nodes importing information inside the censored region. This is to assure a maximum life span of such nodes as they are bound to be scarce. Additionally, this is to improve the safety of individuals who are helping to bring censored information inside the censored region


## Assumptions

    * The client should be able to request content without knowing the identity or location of the bridge

    * Anonymity of the bridge node should not be compromised by serving/inserting requested content into the network

    * The content should be cached inside the censored area to reduce the number of repeated request to the bridges


CeNo allows users running a Freenet node to request http content from a standard Internet URL. The infrastructure performs the following functions:

    * Receive requests from the Client node and determine if they already in cache

    * Serve the request from cache

    * Forward requests not found in cache to a Bridge node

    * Cache responses received from a Bridge node


The Client node is responsible for translating between darknet content and Internet URLs.

    * Translate a node's GET request to the uncensored zone

    * Translate a node's request to the CeNo! infrastructure

    * Proxy responses from the uncensored zone to the CeNo! Infrastructure


The Bridge node is responsible for communications between Freenet and external websites

    * Receive the request from CeNo!

    * Re-translate the CeNo! formatted request to the original GET request

    * Fetch the request from the uncensored zone

    * Insert the request into CeNo! infrastructure under the translated name


## Development

CeNo core development

Based on a comprehensive study of a number of open source caching proxies, we decided to adapt http-stale-cache-proxy providing necessary performance, simplicity of design and maintainability. It uses the main stream widely accepted node-http-proxy module. Development is actively supported by the community. The http-stale-cache-proxy provides caching behaviour (serve the stale cache before checking for updates) that fulfils the storage requirements and access functionality as needed by the CeNo data fetching module.

We began working on the Internet Bridge and Client Proxy as different sub modules of the same program. The initial version has been brought to a stable state providing functionality for local data storage. The Bridge node currently receives an inbound HTTP request, proxies the request to the website in question, receives the HTTP response and re-writes it as a single bundle, putting it in local storage. The client Node read the cached replied, debundle it and proxy it to the browser.

The initial version of the Content Rewriter module is an adaptation of the Bundler tool from the Distributed Deflect project. Current implementation functions for basic HTTP requests. The base code for integration between the Content Rewriter and the Bridge/Client nodes has been created and is undergoing testing and stabilisation.

Local disk storage for content fetching and insertion is functioning as expected. Next stages of implementation will replace the GET and PUT into local disk with GET and PUT into Freenet's distributed storage.

Transport plugin for CeNo

Work on the transport protocol begun with rebasing an existing unfinished implementation so as to function with the current stable version of Freenet. There is a two year disparity between the two, leading to many inconsistencies and divergences between the older code and the current code. The process of integration is slow as it requires both careful attention to design decisions made within the last two years and constant consultation with Freenet developers. The work is progressing and laborious but there are no evident obstacles that will prevent integration.