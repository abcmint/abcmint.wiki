 
If the wallet is corrupted due to database corruption, please don't worry, your coins are safely recorded on the chain. You can use the command below to restore your wallet.
 
## Ø  dumpkey \<abcmintaddress\>
usage:
 
Reveals the private key|public key|position corresponding to \<abcmintaddress\>; this will take a few minutes.
 
  
 
## Ø Steps to use "dumpkey" and "importkey" to restore the wallet:
 
* step1: Type  “dumpkey  your_abcmint_address“ on the debug widow. E.g.

 dumpkey 8PjKtqxyHbJLQSQs6oSNjdHNmMnso1VZorWB6AXKZV8uVdh85

* step2: Copy and save the key which is printed in the debug widow.

* Step3: Create a new wallet using another machine. If use the same machine, you should backup wallet.dat, and then delete the abc folder, re-run the abcmintcore software to create a new wallet.

the abc folder:

    Windows < Vista: C:\Documents and Settings\Username\Application Data\abc

    Windows >= Vista: C:\Users\Username\AppData\Roaming\abc

    Mac: ~/Library/Application Support/abc 
    (this is a hidden file, make sure hidden files are visible in your mac)

    Unix: ~/.abc

* Step4: Type “importkey the_key_you_have_dumped” on the debug window. E.g.
importkey 1QiikVY96vsmBpDrWV4……

## Ø Note: 
Since the key is large, you may wait a minute to import your key.