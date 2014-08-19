**July 2014**
* Researching the possible options for implementation of client and bridge plugins 
* Review Freenet code

**August 2014**
* Bridge node program using [[DDeflect/Bundler|Bundler]] inserting in local storage: The initial implementation of bridge node which receives http request, proxy it and cache it in local storage.
* Comparatively research the similar implementation of translation scheme. Specifically, the python implementation of URL translator will be studied for relevance.
* Review the current state of the existing transport pluging code.

**September 2014**
* Creation of initial initial implementation of the client node, which will receive HTTP requests, locate the requested data in the local storage cache and serve it.
* Frame and begin processing of seeking exteneral expert input on the ideal translation scheme, in terms of conversion from URL to Signed Subspace Keys(SSK).
* Update the base version of the transport plugin to match the current freenet release

**October 2014**
* The abstract class governing client-bridge  communication will be implemented from which an implementation of direct socket communication between client and server will be constructed as a simple example. At this stage CeNo! should be functional, allowing the Client to communicate directly to the bridge only.
* Design of the translation scheme will be based on the discussions drawn from the external expert review.
* It is a known issue that due to using universal locks the transport plugin can become trapped in a deadlock state while communicating with several nodes - at this stage the bug is being traced and rectified.

**November 2014**
* Convert the request translator design into a full implementation, the translated request will be used to index into the local caching.
* Refactor and improve the Transport plugin code to handle and rectify the deadlocking issue.

**December 2014**
* Client and brigde-Freenet plugin interface: Using Freenet plugin API, we enable the client and bridge node communicate with freenet
* Transport plugin code clean up: Cleaning up the transport plugin code for final evaluation.

**January 2015**
* Adapt the system to use Freenet Storage medium replacing the local storage mechanism
* Begin Beta testing of the transport Plugin

**February 2015**
* Review the options for Client->Bridge communication: The possibility of using different internal (Routing Algorithm, Probing protocol,etc ) or adds-on (Sonar, etc) technologies of Freenet will be examined in order to handle the Client->Bridge communication.
* Publication of the full api describing the new transport plugin as a guide

**March 2015**
* Implementation of the Client->Bridge communication through Freenet: Implementing the chosen solution for client to server communication.
* Implementation and integration of the random traffic transport (obfs): An implementation of a complete randomizer for the transport layer based on the published api for obfs as a means to evade traffic fingerprinting.

**April 2015**
* Performance testing of Client->Bridge communication: Testing of the performance of the implemented solution in a small controlled network
* Research avenues for improvement of performance and efficacy
* Installation of CeNo! on Deflect nodes: CeNo! Bridges will be installed on Deflect nodes to test bridge capability and access in wider context

**May 2015**
* Full Beta testing phase: Beta testing of the entire CeNo! infrastructure.
* Submission of CeNo! code for audit by external reviewers

**June 2015**
* Review and implemenation of fixes and improvements based on responses from the external audit process

**Final release candidate (yippee)**

References
* https://freenetproject.org/
