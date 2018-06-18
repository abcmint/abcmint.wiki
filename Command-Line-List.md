All commands can be listed by typing“help”.
To get more details about one command, type“help + command_name”.
Example: help addmultisigaddress


	addmultisigaddress <nrequired><'["keypos","keypos"]'> [account]
usage:
Add an nrequired-to-sign multisignature address to the wallet"
Each keypos is an ABCMint public key position; you can get the position by typing “getpublickeypos”
If [account] is specified, assign address to [account].

agrs：
nrequired: signatures required
Keypos:   public key position in abcmint block-chain, you can get the position by using command getpublickeypos.
account:  account name for the multi-signature address

example:
addmultisigaddress 2 '["2300000058230000", "5b00000003a60200"]' multiaddr
3Zz5aTUjHYaBctyGkJ6uGt1GtwbdXYjJYQg7ttCs8wgri3aVQ


	addnode <node><add|remove|onetry>
usage:
Add or remove one node

example:
addnode 120.26.71.211 add
addnode 120.26.71.211 remove

	backupwallet <destination>
usage:
Backup wallet to the destination directory

args：
destination directory

	createmultisig <nrequired><'["keypos","keypos"]'>
usage:
Creates a multi-signature address and returns a json object
each keypos is a Abcmint public key position, you can get the position by getpublickeypos with keys:

agrs：
nrequired: signatures required
Keypos:   public key position in abcmint block-chain, you can get the position by using command getpublickeypos.

	createrawtransaction [{"txid":txid,"vout":n},...] {address:amount,...}
usage:
Create a transaction spending given inputs(array of objects containing transaction id and output number),sending to given address(es).
Returns hex-encoded raw transaction.
Note that the transaction's inputs are not signed, and
it is not stored in the wallet or transmitted to the network.

example:
createrawtransaction '[{"txid":"209cbe5f86e8a5545ca3221d979911dbfd606d86c820ae518e90ad365fa90e26","vout":'0'}]' '{"8MEgp2qs6FW7pYyP4W39yC6XtSug68o81PnvdyyeiudxrtcYe":13}'


	decoderawtransaction <hex string>
usage:
Return a JSON object representing the serialized, hex-encoded transaction.

example:
decoderawtransaction 0100000001260ea95f36ad908e51ae20c8866d60fddb1199971d22a35c54a5e8865fbe9c200000000000ffffffff01006d7c4d000000002576aa20cace5abbf199f78b32826f3df316d219d99daa6e22244f9d507e253132aeef4688ac00000000
	dumpkey <abcmintaddress>
usage:
Reveals the private key|public key|position corresponding to <abcmintaddress>, this would cost a few minutes

example:
dumpkey 8PjKtqxyHbJLQSQs6oSNjdHNmMnso1VZorWB6AXKZV8uVdh85

	encryptwallet <passphrase>
usage:
Encrypts the wallet with <passphrase>.

example:
Encryptwallet 1234567890

	getaccount <abcmintaddress>
usage:
Returns the account associated with the given address.

example:
getaccount 8PjKtqxyHbJLQSQs6oSNjdHNmMnso1VZorWB6AXKZV8uVdh85

	getaccountaddress <account>
usage:
Returns the current Abcmint address for receiving payments to this account.
If the account per the address exist, return the address, if not exist, create a new key and retrun the new address.

example:
getaccountaddress default

notice:
If the wallet is encrypted, use “walletpassphrase” to unlock the wallet before use getaccountaddress.

	getaddednodeinfo <dns> [node]
usage:
Returns information about the given added node, or all added nodes
(note that onetry addnodes are not listed here)
If dns is false, only a list of added nodes will be provided,
otherwise connected information will also be available.

example:
getaddednodeinfo true 192.168.1.99

	getaddressesbyaccount <account>
usage:
Returns the list of addresses for the given account.

example:
getaddressesbyaccount default


	getbalance [account] [minconf=1]
usage:
Return available balance.
If [account] is not specified, returns the server's total available balance.
If [account] is specified, returns the balance in the account.

	getblock <hash>
usage:
Returns details of a block with given block-hash.

example:
getblock e15aa408e0e88c82ca9700c0a73523be445aa61cac7b2ba0cea4a6bb821e4c42

	getblockcount
usage:
Returns the number of blocksin the longest block chain.

	getblockhash <index>
usage:
Returns hash of block in best-block-chain at <index>.

example:
getblockhash 2
	getblocktemplate [params]
usage:
Returns data needed to construct a block to work on:
"version" : block version
"previousblockhash" : hash of current highest block
"transactions" : contents of non-coinbase transactions that should be included in the next block
"coinbasevalue" : maximum allowable input to coinbase transaction, including the generation award and transaction fees
"target" : hash target
"mintime" : minimum timestamp appropriate for next block
"curtime" : current timestamp
"mutable" : list of ways the block template may be changed
"noncerange" : range of valid nonces
"sigoplimit" : limit of sigops in blocks
"sizelimit" : limit of block size
"bits" : compressed target of next block
"height" : height of the next block
	getconnectioncount
usage:
Returns the number of connections to other nodes.

	getdifficulty
usage:
Returns the proof-of-work difficulty as a multiple of the minimum difficulty.

	getgenerate
usage:
Returns true or false. If abcmint core is mining, return true, else return false.
	gethashespersec
usage:
Returns a recent hashes per second performance measurement while generating.
	getinfo
usage:
Returns an object containing various state info.
	getmininginfo
usage:
Returns an object containing mining-related information.
	getnewaddress [account]
usage:
Returns a new Abcmint address for receiving payments.  If [account] is specified (recommended), it is added to the address book so payments received with the address will be credited to [account].
	getpeerinfo
usage:
Returns data about each connected network node.
	getpublickeypos <address>
usage:

the abcmint public key is too large, translate it to position in the block chain by this interface 
the public key should ever be used in P2PKH transation and accepted to the block chain, with depth >= 120 blocks 
just input the address, the public key will be found by the input address

example:
getpublickeypos 8QY3Xvu5Jg3JYvQjg62Wj56qGxacG91Srgzj3CdfTFpnesfvd
	getrawmempool
usage:
Returns all transaction ids in memory pool.

	getrawtransaction <txid> [verbose=0]
usage:
If verbose=0, returns a string that isserialized, hex-encoded data for <txid>.
If verbose is non-zero, returns an Objectwith information about <txid>.

example:
getrawtransaction 70c56865a8144bc945acaae861627f5c01e9ff54a05526f23288287dfa456fe8

	getreceivedbyaccount <account> [minconf=1]
usage:
Returns the total amount received by addresses with <account> in transactions with at least [minconf] confirmations.

example:
getreceivedbyaccount default
	getreceivedbyaddress <abcmintaddress> [minconf=1]
usage:
Returns the total amount received by <abcmintaddress> in transactions with at least [minconf] confirmations.

example:
getreceivedbyaddress 8QY3Xvu5Jg3JYvQjg62Wj56qGxacG91Srgzj3CdfTFpnesfvd
	gettransaction <txid>
usage:
Get detailed information about in-wallet transaction <txid>
example:
gettransaction 9b8f909230039aa76bec4fe219b3d44a2a08cdd98579a6e64686ec5ad6781d14
	gettxout <txid><n> [includemempool=true]
usage:
Returns details about an unspent transaction output.
example:
gettxout 9b8f909230039aa76bec4fe219b3d44a2a08cdd98579a6e64686ec5ad6781d14 0
	gettxoutsetinfo
usage:
Returns statistics about the unspent transaction output set.
	getwork [data]
usage:
If [data] is not specified, returns formatted hash data to work on:
"midstate" : precomputed hash state after hashing the first half of the data (DEPRECATED)
"data" : block data
"hash1" : formatted hash buffer for second hash (DEPRECATED)
"target" : little endian hash target
If [data] is specified, tries to solve the block and returns true if it was successful.
	help [command]
usage:
List commands, or get help for a command.
	importkey <abcmintkey> [label] [rescan=true]
usage:
Adds a private key|public key|position (as returned by dumpkey) to your wallet, this would cost a few minutes
	listaccounts [minconf=1]
usage:
Returns Object that has account names as keys, account balances as values.
	listaddressgroupings
usage:
Lists groups of addresses which have had their common ownership
made public by common use as inputs or as the resulting change
in past transactions
	listlockunspent
usage:
Returns list of temporarily unspendable outputs.
	listreceivedbyaccount [minconf=1] [includeempty=false]
usage:
[minconf] is the minimum number of confirmations before payments are included.
[includeempty] whether to include accounts that haven't received any payments.
Returns an array of objects containing:
"account" : the account of the receiving addresses
"amount" : total amount received by addresses with this account
"confirmations" : number of confirmations of the most recent transaction included
	listreceivedbyaddress [minconf=1] [includeempty=false]
usage:
[minconf] is the minimum number of confirmations before payments are included.
[includeempty] whether to include addresses that haven't received any payments.
Returns an array of objects containing:
"address" : receiving address
"account" : the account of the receiving address
"amount" : total amount received by the address
"confirmations" : number of confirmations of the most recent transaction included
	listsinceblock [blockhash] [target-confirmations]
usage:
Get all transactions in blocks since block [blockhash], or all transactions if omitted
	listtransactions [account] [count=10] [from=0]
usage:
Returns up to [count] most recent transactions skipping the first [from] transactions for account [account].
	listunspent [minconf=1] [maxconf=9999999] ["address",...]
usage:
Returns array of unspent transaction outputswith between minconf and maxconf (inclusive) confirmations.Optionally filtered to only include txouts paid to specified addresses.
Results are an array of Objects, each of which has:{txid, vout, scriptPubKey, amount, confirmations}
	lockunspent unlock? [array-of-Objects]
usage:
Updates list of temporarily unspendable outputs.
	move <fromaccount><toaccount><amount> [minconf=1] [comment]
usage:
Move from one account in your wallet to another.
	sendfrom <fromaccount><toabcmintaddress><amount> [minconf=1] [comment] [comment-to]
usage:
<amount> is a real and is rounded to the nearest 0.00000001
	sendmany <fromaccount> {address:amount,...} [minconf=1] [comment]
usage:
amounts are double-precision floating point numbers
	sendrawtransaction <hex string>
usage:
Submits raw transaction (serialized, hex-encoded) to local node and network.

Example:
sendrawtransaction 01000000010b30d2994962b03b48cfceb18b4bdc519974d3d29d6cf6ed31854de85b6cc9e5000000009b0041a0083d920c05757930beeb514858077a692af592aa2d60a762cd1d88e8f0c8c0639561c4c17f81e56e1e3bce2f06aec58b0f94b2f64d08103d14ac93869b898d01419d3f31df31b131543e3705f6175bcc212abacb28387e0ae332724f042e1a6e985f3df4c4fdd1ccfb7e8c8528090f2dff622692d87a72682470d008b37ef53bd7011552082300000058230000085b00000003a6020052aeffffffff0100e40b54020000002576aa20d1ac643e112b6f1d9539bb943104d00b932808a3073783108490051635f976ea88ac00000000

	sendtoaddress <abcmintaddress><amount> [comment] [comment-to]
usage:
Send<amount> ABCto <abcmintaddress> , <amount> is a real and is rounded to the nearest 0.00000001
	setaccount <abcmintaddress><account>
usage:
Sets the account associated with the given address.
	setgenerate <generate> [genproclimit]
usage:
Start or stop mining.
<generate> is true or false to turn generation on or off.
Generation is limited to [genproclimit] processors, -1 is unlimited.
	settxfee <amount>
usage:
Set transaction fee.
<amount> is a real and is rounded to the nearest 0.00000001
	signmessage <abcmintaddress><message>
usage:
Sign a message with the private key of an address
	signrawtransaction <hex string> [{"txid":txid,"vout":n,"scriptPubKey":hex,"redeemScript":hex},...] [<privatekey1>,...] [sighashtype="ALL"]
usage:
Sign inputs for raw transaction (serialized, hex-encoded).
Second optional argument (may be null) is an array of previous transaction outputs that
this transaction depends on but may not yet be in the block chain.
Third optional argument (may be null) is an array of base58-encoded private
keys that, if given, will be the only keys used to sign the transaction.
Fourth optional argument is a string that is one of six values; ALL, NONE, SINGLE or
ALL|ANYONECANPAY, NONE|ANYONECANPAY, SINGLE|ANYONECANPAY.
Returns json object with keys:
  hex : raw transaction with signature(s) (hex-encoded string)
  complete : 1 if transaction has a complete set of signature (0 if not)

Example:
signrawtransaction 0100000001260ea95f36ad908e51ae20c8866d60fddb1199971d22a35c54a5e8865fbe9c200000000000ffffffff01006d7c4d000000002576aa20cace5abbf199f78b32826f3df316d219d99daa6e22244f9d507e253132aeef4688ac00000000

	stop
usage:
Stop Abcmint server.
	submitblock <hex data> [optional-params-obj]
usage:
[optional-params-obj] parameter is currently ignored.
Attempts to submit new block to network.
	validateaddress <abcmintaddress>
usage:
Return information about <abcmintaddress>.
	verifymessage <abcmintaddress><signature><message>
usage:
Verify a signed message
