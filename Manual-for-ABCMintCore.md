1.	Changing Language
Go to Settings->Options->Display, select your language and restart ABCMint.
 
2.	Changing Transaction Fees
Go to Settings->Options->Main, and enter desired transaction fee.
You can usecommand line inconsole to set the transaction fee. See settxfee in command line list for more details.

3.	Using Command Line/Console

There are two way to use command line:
	Srart abcmint daemon:
./abcmint -daemon
then enter command line in the same session:
./abcmint help
./abcmint getpeerinfo
	Start the ABCMint UI, then go to Help->Debug window->Console.
 

 

4.	Begin Mining
Go to Help->Debug window->Console, click the command line at the bottom, then type the command “setgenerate true”and hit Enter to start mining, type“setgenerate false” and hit Enter to stop mining.
Enter “getgenerate” to check if ABCMint is mining.
 

