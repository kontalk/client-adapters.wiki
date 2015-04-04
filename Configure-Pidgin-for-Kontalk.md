> This page is under construction.
### Prerequisite
To make Pidgin running on the Kontalk network you need the following prerequisites: a mobile with Kontalk Messenger installed and configured for sending messages[1]; Pidgin installed on your GNU/Linux machine[2]. If you don't have one or both of this prerequisites please refer to the following websites:

1. http://kontalk.org/
2. https://pidgin.im/

### Kontalk keys and SSL tunnel bridge
**Export the Kontalk keys**. Open Kontalk messanger in your mobile then go to the Settings menu and chose _Export your personal key_. This will save in your sd card the file _kontalk-keys.zip_ which contains your personal key and the login certificates.
Transfer the file _kontalk-keys.zip_ to GNU/Linux.

**Start the SSL tunnel bridge**. Create the folder "kontalk" in your home directory (it does not matter the name of the folder), extract from the file `kontalk-keys.zip` the files `kontalk-login.crt` and `kontalk-login.key` and place theme into the folder kontalk. Download the file [ssl_bridge.py](https://github.com/kontalk/client-adapters/tree/master/tunnel) into the kontalk folder and make executable for you user:

`chmod 755 ssl_bridge.py`

Now that you have the files _ssl_bridge.py_, _kontalk-login.crt_ and _kontalk-login.key_ you are ready to run the SSL tunnel bridge with the following command:

`./ssl_bridge.py -d -p 5224 --domain beta.kontalk.net -c kontalk-login.crt -k kontalk-login.key beta.kontalk.net:5222`

This will start to listen on port 5224 which will be forwarded to beta.kontalk.net:5222 after STARTTLS have been negotiated.

### Configure your Pidgin client
Open Pidgin in the _Account menu_ chose _Manage your account_, then create a new XMPP account with the following parameters:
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
**Compile and install the Kontalk plugin for Pidgin**. Download the [Kontalk plugin for Pidgin](https://github.com/kontalk/client-adapters/tree/master/pidgin) to your computer and compile it with:

`make`

Then install the plugin in the folder `~/.purple/plugins` with the command

`make install`

**Compile and install the pidgin-xmpp-receipts**. Download the [pidgin-xmpp-receipts](https://github.com/kontalk/pidgin-xmpp-receipts) to your computer and compile it.

`make`

Then install the plugin in the folder `~/.purple/plugins` with the command

`make install`

### Import your private key and configure the Kontalk plugin for Pidgin
**Import your private key**. Extract the file `kontalk-private.asc` from the file `kontalk-keys.zip` and import it in your gpg keyring:

`gpg --import kontalk-private.asc`

Now you need to know which is the ID of your private key. Run

`gpg --list-key`

and look for a key with you Kontalk's name and something like `<long-hash@beta.kontalk.net>`. 

*Configure the Kontalk plugin for Pidgin**. Copy the ID of the key then go to Pidgin > Tools > Plugin, select "Kontalk integration" then chose _Configure_ and paste the ID of your private key. Then activate the plugins Kontalk integration and XMPP Receips 0.6.

Now you can start the XMPP account for Kontalk.

## Note
When you start or receive new messages form your Kontalk contact you will only see the hash instead of the name of the contacts, unfortunately you should rename the contact's hash with the name.