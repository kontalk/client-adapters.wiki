> This page is under construction.
### Prerequisite
To make Pidgin running on the Kontalk network you need the following prerequisites: a mobile with Kontalk Messenger installed and configured for sending messages[1]; Pidgin installed on your GNU/Linux machine[2]. If you don't have one or both of this prerequisites please refer to the following websites:

1. http://kontalk.org/
2. https://pidgin.im/

### Kontalk keys and SSL tunnel bridge
**Export the Kontalk keys**. Open Kontalk messanger in your mobile then go to the Settings menu and chose _Export your personal key_. This will save in your sd card the file _kontalk-keys.zip_ which will contains your personal key and the login certificates. Then transfer the file _kontalk-keys.zip_ to you GNU/Linux box.

**Start the SSL tunnel bridge**. Create the folder "kontalk" in your home directory (it does not matter the name of the folder), unzip inside the kontalk folder the file _kontalk-keys.zip_ the move the file kontalk-login.crt and kontalk-login.key inside the folder kontalk. Then download the file [ssl_bridge.py](https://github.com/kontalk/client-adapters/tree/master/tunnel) into the kontalk folder. Make the ssl_bridge.py script executable with:

`chmod 755 ssl_bridge.py`


### Configure your Pidgin client
TODO

### Compile the Pidgin plugins

### Import you private key and configure the Kontalk plugin for Pidgin