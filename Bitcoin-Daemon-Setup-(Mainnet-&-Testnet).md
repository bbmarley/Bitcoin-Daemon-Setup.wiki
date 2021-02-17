# How to install and set up a Bitcoin daemon on Linux (Mainnet & Testnet)

## Bitcoin Core Daemon version - v0.17.1.0

### Bitcoin Node Mainnet Installation
* `Wget https://bitcoincore.org/bin/bitcoin-core-0.17.1/bitcoin-0.17.1.tar.gz`
* **extract a tar file:**
  * `tar -xzvf bitcoin-0.17.1.tar.gz`
(then you will get a **bitcoin-0.17.1** folder)
* **Install the BerkleyDB package:**
  * `apt-get update`
  * `apt-get install libdb5.3-dev libdb5.3++-dev`
* **Install the required libraries and the required packages:**
  * `apt-get install libboost-all-dev libzmq3-dev libminiupnpc-dev`
  * `apt-get install curl git build-essential libtool autotools-dev`
  * `apt-get install automake pkg-config bsdmainutils python3`
  * `apt-get install software-properties-common libssl-dev libevent-dev`
* **Open a directory to the bitcoin node software:**
  * `cd bitcoin-0.17.1`
* **Compile and install the Bitcoin node software:**
  * `./autogen.sh`
  * `./configure`
  * `make`
  * `cd src`
  * `install -sv bitcoind bitcoin-cli /usr/local/bin/`
* **Create a Bitcoin configuration file:**
  * `mkdir ~/.bitcoin`
  * `vi $HOME/.bitcoin/bitcoin.conf`
    * rpcuser=bitcoindaemon
    * rpcpassword=bitcoin123456
> *( if you want u can change the Username and password )*
* **To start the Bitcoin node daemon service:**
  * `bitcoind -daemon`
* **To check the status of the blockchain synchronization:**
  * `tail -f ~/.bitcoin/debug.log`
* **To stop the Bitcoin node service:**
  * `bitcoin-cli stop`
* **Bitcoin Daemon method commands:**
  * `bitcoin-cli getblockchaininfo`
  * `bitcoin-cli getnetworkinfo`
  * `bitcoin-cli getwalletinfo`

***
### Bitcoin Node Testnet Installation
* `Wget https://bitcoincore.org/bin/bitcoin-core-0.17.1/bitcoin-0.17.1.tar.gz`
* **extract a tar file:**
  * `tar -xzvf bitcoin-0.17.1.tar.gz` (then you will get a **bitcoin-0.17.1** folder)
* **Install the BerkleyDB package:**
  * `apt-get update`
  * `apt-get install libdb5.3-dev libdb5.3++-dev`
* **Install the required libraries and the required packages:**
  * `apt-get install libboost-all-dev libzmq3-dev libminiupnpc-dev`
  * `apt-get install curl git build-essential libtool autotools-dev`
  * `apt-get install automake pkg-config bsdmainutils python3`
  * `apt-get install software-properties-common libssl-dev libevent-dev`
* **Open a directory to the bitcoin node software:**
  * `cd bitcoin-0.17.1`
* **Compile and install the Bitcoin node software:**
  * `./autogen.sh`
  * `./configure`
  * `make`
  * `cd src`
  * `install -sv bitcoind bitcoin-cli /usr/local/bin/`
* **Create a Bitcoin configuration file:**
  * `mkdir ~/.bitcoin`
  * `vi $HOME/.bitcoin/bitcoin.conf`
    * rpcuser=bitcoindaemon
    * rpcpassword=bitcoin123456
> *( if you want u can change the Username and password )*
* **To start the Bitcoin node daemon service:**
  * `bitcoind -testnet -daemon`
* **To check the status of the blockchain synchronization:**
  * `tail -f ~/.bitcoin/testnet3/debug.log`
* **To stop the Bitcoin node service:**
  * `bitcoin-cli -testnet stop`
* **Bitcoin Daemon method commands:**
  * `bitcoin-cli -testnet getblockchaininfo`
  * `bitcoin-cli -testnet getnetworkinfo`
  * `bitcoin-cli -testnet getwalletinfo`