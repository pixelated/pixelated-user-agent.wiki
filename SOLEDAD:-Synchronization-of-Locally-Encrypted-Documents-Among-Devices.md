# Soledad

The soledad service is responsible for the **synchronization between the servers and the user clients**. The servers could be a self-hosted server or a pixelated server as well.

There is some information hosted on the server, such as the user databases, with all the encrypted emails inside and the key to decrypt them.
Soledad makes an encrypted communication between server and client possible (only centralized synchronization - never between two clients). 

## The sync between client and server happens

* when you **login** (manual sync)
* at every **ENCRYPT_LOOP_PERIOD seconds** (if there is something to sync!)

**Note:** After the [LEAP mail](https://github.com/leapcode/leap_mail) process started there are no opportunities to trigger a manual sync again. 

## Phases of sync with the soledad service in pixelated

The sync process starts with [soledad.sync()](https://github.com/pixelated/soledad/blob/develop/client/src/leap/soledad/client/api.py#L677)
 
1. Client acquires knowledge about server state via [http GET](https://github.com/leapcode/soledad/blob/develop/client/src/leap/soledad/client/sqlcipher.py#L526)

2. Client sends its documents to the server via [http POST](https://github.com/leapcode/soledad/blob/develop/client/src/leap/soledad/client/http_target/send.py#L42)

  2.1 [Encrypt](https://github.com/leapcode/soledad/blob/develop/client/src/leap/soledad/client/http_target/send.py#L102) asynchronously
  2.2 Store in temp sync db

  2.3 Upload sequentially

3. Client [downloads documents](https://github.com/leapcode/soledad/blob/develop/client/src/leap/soledad/client/http_target/fetch.py#L74) from the server is a series of concurrent POSTS, insert sequentially on local client db (SQLite)

  3.1 Download concurrently 

  3.2 Store in temp sync db   

  3.3 Decrypt asynchronously

  3.4 Insert sequentially in local client db (SQLite)

  It is essential that all the uploads and downloads are sequential: documents must be added in order. The   download happens in parallel, but then locally they are added sequentially to the local db.

4. Client records its new state on the server via http PUT 

### Example for the [login](https://github.com/pixelated/pixelated-user-agent/blob/master/service/pixelated/adapter/mailstore/leap_mailstore.py#L265)

`yield SoledadMailAdaptor().create_msg(self.soledad, message)`
 
--> The SoledadMalAdapter is called, and takes over (creating an new mail and encripts).

## DBs

There are two databases, one on the server side and and one on the user client, that is accessed on the user agent through the soledad store, that represents an SQLCipher database.

![](https://raw.githubusercontent.com/pixelated/website/master/assets/images/pixelated-user-agent.png)

## Further Information
Please checkout the soledad repository on [github](https://github.com/pixelated/soledad) or find the original soledad documentation [here] (https://leap.se/en/docs/design/soledad).