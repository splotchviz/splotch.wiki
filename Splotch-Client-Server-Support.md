Splotch now contains an experimental client-server mode. The traditional batch approach, i.e. where the user submits a job script and waits for the job to be scheduled and run producing a collection of static images, is acceptable for pre-rendered visualisations and movies, however for interactive visualization it is necessary to have access to the resources during job execution.

The new client–server Splotch consists of a rendering server that can run on a remote HPC system, which streams visualisation results to a web client running on a user machine. The data to be visualised is stored on the high-performance back-end, and only
compressed images are sent to the client. The server receives input asynchronously from the client in the form of interaction events such as user connection, key and mouse events, and remote procedure calls (RPCs), all processed in order of receipt during an event handling stage at the beginning of each frame. The scene is updated accordingly, and results are generated, compressed, and streamed to the web client as JPEG images.

The client is a stand-alone web application written entirely in Javascript, embedded in a HTML web page with CSS formatting.
A default interface consisting of an image window and debugging console is defined on the client while any further user interface
elements are generated on-the-fly from an interface descriptor received from the server. The default interface is built using a quick and simple UI library, however the design is such that implementors can and would override this using any other user interface library.

The key feature of this client is that it is thin, there is minimal processing happening on the user machine and as much
as possible is relegated to the high-performance server. Communication is handled via the WebSocket protocol. A primary WebSocket
provides two-way binary streaming for images and high-frequency events (mouse and keyboard), and a secondary WebSocket provides
text-based JSON request-response message passing (for RPC calls). The rendering server and interaction client both act as simultaneous RPC client–servers, i.e. on either end of communication RPC requests can be both sent and received. These are
formatted in a simple and portable manner through the JSON-RPC protocol.

The structure of the Splotch client–server implementation allows a thin web client to be embedded in a web service, connecting a web-based user to an interactive visualisation environment. Alternatively the user can run both client and server on their
laptop or a desktop with or without GPU for local visualisation of smaller data sets that do not necessitate a high-performance system.

Build and running instructions for the experimental client-server mode will be added here.