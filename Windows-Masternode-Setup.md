### MASTERNODE SETUP FOR WINDOWS

**Static public IP and open ports are essential!**


1. Download and run wallet for the first time.  

2. Your firewall and antivirus might pop up to allow connection. Please allow the connections by making appropriate tick marks. 

3.In the lower left hand corner of the User Interface, you will see “Synchronizing with network” and other sync messages each time you open Wallet. If there is a problem synchronizing, it may say “No Block Source Available” instead. If this happens, just close and re-open the wallet until it synchronizes.
 
4.Go to Help -> Debug Console and enter `getaccountaddress MN1` and copy the result. 
This is your MASTERNODE DEPOSIT ADDRESS, where you will deposit the coins to create a masternode. 

Pay exactly 5000 FASTX into this address. No more, no less.

5. Wait for the 1st confirmation of the transaction and in Debug Console enter `masternode genkey` and copy the result.
This is your MASTERNODE PRIVKEY.

6. Open TransFast.conf Configuration File in Notepad - this config file is located at C:/users/***Your windows username***/appdata(hidden)/roaming/TransFast or %appdata%/TransFast.  Then paste in the following.

masternode=1

masternodeprivkey=(yourprivatekey)

externalip=(your public IP)


Now save and close the config file.

7.Close the wallet by going to File -> Exit. Open Wallet again.

8. Wait for 15 confirmations of the transaction of 5000 coins.Then go to Tools -> Debug Console. Enter `masternode start`. 

You will see the response “Masternode started successfully”. 

Congratulations, your masternode is now running.

You should see your new masternode appear in the list with the active status 1.

All masternodes need to be active for a certain amount of blocks before they are recognized by the network and eligible for rewards.