## How to setup go-spx

The first step is download and install Geth. You could follow the steps provided on the official go-ethereum page, or follow these steps, both will work equally.

### Ubuntu 16.04

Create the node folder and move to it:

`mkdir ~/spx && cd ~/spx`

Clone the repo (you can clone the [go-ethereum](https://github.com/ethereum/go-ethereum) repo, both will work): 

`git clone https://github.com/SphinxCoinDev/go-spx.git`

If you clone the go-ethereum repo, you can use the following just keep up with the steps here:

`git clone https://github.com/ethereum/go-ethereum.git go-spx`

this will clone the repo under the folder 'go-spx'.

Change into the folder:

`cd go-spx`

Build geth:

`make geth`

Move back to root SPX folder and create the genesis file:

`cd .. && nano ~/spx/genesis.json`

Copy the genesis.json file from this link [genesis.json](https://github.com/SphinxCoinDev/go-spx/wiki/Genesis-File).

Create the data folder:

`mkdir ~/.spx`

Initiate the node:

`.~/spx/go-spx/build/bin/geth --datadir ~/.spx init genesis.json`

Create the static nodes file:

`nano ~/.spx/.../static-nodes.json`

Copy the content from this link [static-nodes.json](https://github.com/SphinxCoinDev/go-spx/wiki/Static-Nodes).

Create your wallet:

`.~/spx/go-spx/build/bin/geth --datadir ~/.spx account new`

**Remember your wallet credentials / passphrase!!!**

Run the node:

`.~/spx/go-spx/build/bin/geth --datadir ~/.spx --syncmode 'full' --networkid 77 --gasprice '0' targetgaslimit 4700000 --nodiscover console`

**IT IS VERY IMPORTANT TO USE " --gasprice '0' "** this will limit the node not to charge any gas fees for the transactions!! **VERY VERY VERY IMPORTANT**