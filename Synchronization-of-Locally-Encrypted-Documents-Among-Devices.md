# Soledad

The soledad service is responsible for the **synchronization between the servers and the user clients**. The servers could be a self-hosted server or a pixelated server as well.

There is some information hosted on the server, such as the user databases, with all the encrypted emails inside and the key to decrypt them.
Soledad makes an encrypted communication between server and client possible (only centralized synchronization - never between two clients). 

## The sync between client and server should happen

* when you **login**
* you **write an email**
* you **press the refresh button**
* at every **ENCRYPT_LOOP_PERIOD seconds** (if there is something to sync!)

## Phases of sync with the soledad service in pixelated

The sync process starts with [soledad.sync()](https://github.com/pixelated/soledad/blob/develop/client/src/leap/soledad/client/api.py#L677)
 
**(1)** client acquires knowledge about server state via [http GET](https://github.com/leapcode/soledad/blob/develop/client/src/leap/soledad/client/sqlcipher.py#L526)

**(2)** client sends its documents to the server via [http POST](https://github.com/leapcode/soledad/blob/develop/client/src/leap/soledad/client/http_target/send.py#L42) (one or multiple requests)

  (2.1) [encrypt](https://github.com/leapcode/soledad/blob/develop/client/src/leap/soledad/client/http_target/send.py#L102) asynchronously
  (2.2) store in temp sync db 
  (2.3) upload sequentially

**(3)** client downloads documents from the server is a series of concurrent POSTS, insert sequentially * on local client db (SQLite)
https://github.com/leapcode/soledad/blob/develop/client/src/leap/soledad/client/http_target/fetch.py#L67
  (3.1) download concurrently
  (3.2) store in temp sync db 
  (3.3) decrypt asynchronously
  (3.4) insert sequentially in local client db (SQLite)

* It is essential that all the uploads and downloads are sequential: documents must be added in order. The download happens in parallel, but then locally they are added sequentially to the local db.

**(4)** client records its new state on the server via http PUT 

### Example
For the [login](https://github.com/pixelated/pixelated-user-agent/blob/master/service/pixelated/adapter/mailstore/leap_mailstore.py#L265)

    `yield SoledadMailAdaptor().create_msg(self.soledad, message)`
     --> The SoledadMalAdapter is called, and takes over (creating an new mail and encripts).

There are two databases, again one on the server side and one on the user client (most of the time, it will be the web interface, which represents the user-agent, the local database provides a new encryption layer for the data through SQLCipher.

![](https://raw.githubusercontent.com/pixelated/website/master/assets/images/pixelated-user-agent.png)

**HINT:**
Please click [here](https://leap.se/en/docs/design/soledad) to get more detailed information, about the soledad service itself. Or check out the soledad repository on [github](https://github.com/pixelated/soledad).