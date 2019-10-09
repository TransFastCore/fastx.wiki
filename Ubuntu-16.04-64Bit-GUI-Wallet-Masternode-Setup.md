### Ubuntu 16.04 64Bit GUI Wallet Masternode Setup

**Static public IP and open ports are essential!**

1. Run terminal/console
2. Paste 

`sudo apt-get update && sudo apt-get upgrade -y`

3. Go to directory where you have wallet file, like

`cd Downloads` or `cd TransFast`

and change permission of file using command:

`chmod +x TransFast-qt`

4. Install dependecies for wallet:

`sudo apt-get install qt5-default qt5-qmake qtbase5-dev-tools qttools5-dev-tools build-essential libboost-dev libboost-system-dev libboost-filesystem-dev libboost-program-options-dev libboost-thread-dev libssl-dev libdb++-dev libminiupnpc-dev`

5. Now you can run wallet for the first time using command ./TransFast-qt or double-click on file

6. In the lower left hand corner of the User Interface, you will see “Synchronizing with network” and other sync messages each time you open your Wallet. If there is a problem synchronizing, it may say “No Block Source Available” instead. If this happens, just close and re-open the wallet until it synchronizes. 

7. Go to Help -> Debug Console.
8. In the Console window enter `getaccountaddress MN` and copy the result. This is your MASTERNODE DEPOSIT ADDRESS, where you will deposit the coins to create a masternode. Pay 5000 FASTX exactly to this address. No more, no less.


9. Wait for the 1st confirmation of the transaction and in the Console Debug window enter `masternode genkey` and copy the result. This is your MASTERNODE PRIVKEY.

10. Edit config file TransFast.conf which is located in hidden folder ~/.transfast (to reveal hidden directories use CTRL+H shortcut).  Then paste in the following:

      masternode=1

      masternodeprivkey=(MASTERNODE PRIVKEY)

      externalip=(your public IP)


11. Now save and close the config file.

12. Close the wallet by going to File -> Exit. Start wallet again.

13. Wait for 15 confirmations of the transaction of 5000 coins.

14. Go to Tools -> Debug Console. Enter masternode start. You will see the response “Masternode started successfully”.

Congratulations, your masternode is now running.

Now click the Masternodes tab that is now visible. You should see your new masternode appear in the list.

All masternodes need to be active for a certain amount of blocks before they are recognized by the network and eligible for rewards.