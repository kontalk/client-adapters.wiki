> This page is under construction.
### Prerequisite
To make Pidgin running on the Kontalk network you need the following prerequisites: a mobile with Kontalk Messenger installed and configured for sending messages[1]; Pidgin installed on your GNU/Linux machine[2]. If you don't have one or both of this prerequisites please refer to the following websites:

1. http://kontalk.org/
2. https://pidgin.im/

### Kontalk keys and SSL tunnel bridge
**Export the Kontalk keys**. Open Kontalk messanger in your mobile then go to the Settings menu and chose _Export your personal key_. This will save in your sd card the file _kontalk-keys.zip_ which will contains your personal key and the login certificates. Then transfer the file _kontalk-keys.zip_ to you GNU/Linux box.

**Start the SSL tunnel bridge**. Create the folder "kontalk" in your home directory (it does not matter the name of the folder), extract from the file _kontalk-keys.zip_ the files kontalk-login.crt and kontalk-login.key and place theme into the folder kontalk. Download the file [ssl_bridge.py](https://github.com/kontalk/client-adapters/tree/master/tunnel) into the kontalk folder. Make the ssl_bridge.py script executable with:

`chmod 755 ssl_bridge.py`

Now that you have the files _ssl_bridge.py_, _kontalk-login.crt_ and _kontalk-login.key_ you are ready to run the SSL tunnel bridge with the following command:

`./ssl_bridge.py -d -p 5224 --domain beta.kontalk.net -c kontalk-login.crt -k kontalk-login.key beta.kontalk.net:5222`

### Configure your Pidgin client
Open Pidgin in the Account menu chose Manage you account the create a new XMPP account with the following parameters:
* Protocol: _XMPP_
* Username: _chose-your-user_
* Domain: _beta.kontalk.net_
* Password: _Chose your password (and flag remember it)_

In the advanced tab chose:
* Security of connection: _Use encryption if available_
* check _Allow plaintext auth over unencrypted streams_
* connect port: _5224_
* connect server: _localhost_

### Compile the Pidgin plugins
**Compile and install the Kontalk plugin for Pidgin**. Download the [Kontalk plugin for Pidgin](https://github.com/kontalk/client-adapters/tree/master/pidgin) to your computer and compile it:

`make`

Then install the plugin in the folder `~/.purple/plugins` with the command

`make install`

**Compile and install the pidgin-xmpp-receipts**. Download the [pidgin-xmpp-receipts](https://github.com/kontalk/pidgin-xmpp-receipts) to your computer and compile it:

`make`

Then install the plugin in the folder `~/.purple/plugins` with the command

`make install`

### Import your private key and configure the Kontalk plugin for Pidgin
Extract the file `kontalk-private.asc` from the file `kontalk-keys.zip` and import it in your gpg keyring:

`gpg --import kontalk-private.asc`

Now you need to know which is the ID of your private key. Run

`gpg --list-key`

and look for a key named `<long-hash@beta.kontalk.net>`, copy the ID the go to Pidgin > Tools > Plugin, select and activate the "Kontalk integration" then chose configure and paste the ID of your private key. Then activate the plagin XMPP Receips 0.6