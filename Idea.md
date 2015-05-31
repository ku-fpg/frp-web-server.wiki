The idea is that web services are FRP-like, so we should build a web server based on this.

### Example: POST

POST to a URL

    readPOST :: URL -> Fabric (Event Text)

Now, this event can be turned into a Behavior.

  (A) -> switch -> (B) : Behavior <JSON>

### Example : JSON RPC call

This works by POST

 (A) <URL> : Event <JSON>

But we need to reply. **We're back to how we represent transactions in FRP!**

  Perhaps an event in the other direction?

### Example : Reading a web page

    writeURL :: URL -> Behaviour <Text> -> Fabric ()

easy!

### Example: Reading a file

    readFile :: FileName -> Fabric (Behavior Text)

### Example: Writing to a database

    writeDB :: ???




  




