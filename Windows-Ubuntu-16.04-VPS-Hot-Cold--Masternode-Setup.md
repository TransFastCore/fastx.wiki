### Local Windows Hot wallet - VPS Ubuntu 16.04 Cold wallet setup

We will be setting up two masternode wallets:

1. One wallet is installed remotely on the VPS, it will not have funds in it, so it considered cold.
2. One wallet is installed locally on your Windows system, it will have the funds in it, so it is considered hot. This acts as a proof that you own the funds, and as a remote control.

After the install, you can shut down your local wallet anytime, and the remote wallet will continue working 24/7, and it will be sending your rewards to your local wallet.

For this to work, you will need to rent a VPS, like at arubacloud.com, interserver.net, scaleway.com, vultur.com


### The Local wallet Setup:

1. Download Windows wallet and start it.

Let the wallet sync. If it does not sync, close wallet and try again.

2. Open yourself a new notepad textfile to paste all your informations for future use.

What you are searching for is these informations:


Masternode deposit address:

Masternode private key:

Remote IP address and port:

Valid 5000 FASTX Transaction Hash:

Valid 5000 FASTX Transaction Index:



3. To find those infos, in wallet go to Help -> Debug Window and select Console tab.

4. In the Console window bottom field, type `getaccountaddress MN` and copy the result to your notepad.

This is your MASTERNODE DEPOSIT ADDRESS, where you will deposit the coins to create a masternode. Pay 5000 FASTX exactly into this address. No more, no less.

You need 15 confirmations on your valid tx to start your masternode.

5. In the Console Debug window enter `masternode genkey` and copy the result to your notepad.

This is your MASTERNODE PRIVKEY. 

6. Now we need to find the Valid transaction proof:  

In console type `masternode outputs`

You will get only empty {} if your transaction did not work properly.

If you have a valid transaction you will get something like this:

{
    "9876235987jkghfkjashogfre987634259876342oiuyfihg98762135" : "0"
}

This is your "VALID TRANSACTION HASH" followed by your "TRANSACTION INDEX"

Copy-paste the long string in your notepad (without all the extra characters {  : ")    that is your Tx Hash.

Then copy-paste to your notepad the alone number (0 or 1), that is called the Index.


7. We are now ready to create the masternode. Go to the local wallet, masternode tab, click create.

Fill in the fields:



Alias: 		(random name of your masternode)

Address:	(IP:Port  example 23.34.32.220:52519)  IP is your remote VPS IP Address, Default Port for TransFast is 52519.

PrivKey:	Your masternode private key

TxHash:		Your valid Transaction hash, (the long string clean without the extra stuff)

Output Index:	Your valid transaction index (0 or 1)



click ok.

8. Close the wallet by going to File -> Exit.

It should have created a file masternode.conf in your %appdata%/TransFast roaming folder.

8a. You can open that file to check (Optional).

In there you should have just one long string with all your infos one after the others:

Alias Address:Port PrivKey TxHash Index 

Now you know where to find it.

9. Open the Wallet again.

The Local side is done, now we need to setup the VPS:



### Setting up the remote Wallet On VPS 


We will be copy-pasting commands one by one in the VPS console. (in Ubuntu console you paste using right click-enter. Ctrl-C and Ctrl-V doesn't work. Selection automatically copies to clipboard also).


1. Starting and Updating Ubuntu (Copy paste these commands as root):

`sudo apt-get update && sudo apt-get upgrade -y`

2. Installing dependencies:

`sudo apt-get -y update && sudo apt-get install nano unzip build-essential libssl-dev libdb++-dev libboost-all-dev libcrypto++-dev libqrencode-dev libminiupnpc-dev libgmp-dev libgmp3-dev autoconf autogen automake libtool -y`

3. Downloading binary file:

`cd && wget https://github.com/TransFastCore/fastx/releases/download/1.1.0.0/TransFast.ubuntu.16.04.zip && unzip TransFast.ubuntu.16.04.zip && rm TransFast-qt`

4. Now you can Start your VPS masternode:

`./TransFastd`

(It should say   - It is recommended you use the following random password:   etc...

And exit normally, it wants you to set a user and password in the file ~/.transfast/TransFast.conf
You can use the password it suggests, or use another one you choose.


5. Editing TransFast.conf to set user and password (Note edit with nano or vi)

`nano ~/.transfast/TransFast.conf`

Paste and edit some lines with your info:

`rpcuser=(yourrandomuser)`

`rpcpassword=(yourrandompassword)`

`rpcallowip=127.0.0.1`

`listen=1`

`server=1`

`daemon=1`

`maxconnections=256`

`masternode=1`

`masternodeprivkey=(from local wallet)`

`externalip=(public IP of VPS)`


Save (CTRL+O) and exit (CTRL+X).


6. Start the server again:

`cd && ./TransFastd`

You should see server starting, and let it sync for a while.

To check the status of your masternode, press enter (or ctrl+c) to get command line active if it's not and type:

`./TransFastd getinfo `

`./TransFastd masternode status`


Once the blocks number is the same that you can see in the help-debug window-information of your synced local wallet, or on the block explorer, it means your vps wallet is synced.

7. Restart your local wallet,  go to Masternodes -> My Masternodes. Press `Update`.

If you did the procedure to setup your local wallet, you should see your masternode, so UNLOCK wallet if it is locked and press `Start all` and then `Update` again.

You should see "Masternode is Running."

You don't need to keep you local open now. 

8. Your VPS `./TransFastd masternode status` command should show when it works fine.

    "status" : 9,

    "pubKeyMasternode" : "yourpubkey",

    "notCapableReason" : "Successfully started masternode."



### Important!

DO NOT hit "Start" or "Start all" everytime when you open your local to check of working masternode. Press "Update", wait for list of all masternode to refresh and then pres "Update" again.


If you get VPS masternode status: 

    "status" : 2,

    "pubKeyMasternode" : "yourpubkey",

    "notCapableReason" : "Could not find suitable coins!"


Check masternode 5000 FASTX trasaction if it has minimum 15 confirmations or restart your local wallet , go to Masternodes -> My Masternodes. Press Update, select masternode from list and press Start. Press Update again.

