# Ethereum Private Local Network

Step by step example of setting up a private local Ethereum network using *[Proof of Authority][1]* ([Clique][2] consensus engine of [Geth][3]).

[1]: https://en.wikipedia.org/wiki/Proof-of-authority
[2]: https://github.com/ethereum/EIPs/issues/225
[3]: https://github.com/ethereum/go-ethereum/wiki/geth

## Requirements

- [Geth (Ethereum console)][4]
- [Solc (Solidity compiler)][5]

[4]: https://github.com/ethereum/go-ethereum/wiki/Installing-Geth
[5]: http://solidity.readthedocs.io/en/v0.4.21/installing-solidity.html

## Steps to Follow

### Directory Structure

We will need to create a directory structure that looks like following:
```
$ tree -L 2
.
├── accounts.txt
├── boot.key
├── genesis.json
├── node1
│   ├── geth
│   ├── keystore
│   └── password.txt
├── node2
│   ├── geth
│   ├── keystore
│   └── password.txt
├── node3
│   ├── geth
│   ├── keystore
│   └── password.txt
├── nominer
│   ├── geth
│   ├── history
│   └── keystore
```

### Creating Accounts

An account (also called wallet) holds a private-public key pair that are required for interacting with any blockchain. Any mining node (strictly speaking, the nodes will not be mining but voting) needs to be able to sign transactions (using their 
private key) and to identify itself on the network (the address is derived from the public key). Therefore we need at least two accounts, one per node. In Geth jargon, a voting node is called a Sealer.

For example, to create node1, we use the following command:
```
    $ geth --datadir node1/ account new
    Your new account is locked with a password. Please give a password. Do not forget this password.
    Passphrase: node1 (for example)
    Repeat passphrase: node1
    Address: {96e73bec4157e624928959f04e0b4dc36391e153}
```
Other nodes can be created in similar fashion. Each node must have distinct `datadir` location.

This creates the `keystore/` sub directory containing your account file. Notice that the last part of the file name in `keystore/` is the address of your account (also printed in the terminal just above). For convenience, we collect these account
addresses and save them in [`accounts.txt`](./accounts.txt) file and we write password for each account in [password.txt](./node1/password.txt) file under respective node data directory (see directory structure above).

### Creating Genesis File

A genesis file is the file used to initialize the blockchain. The very first block, called the genesis block, is crafted based on the parameters in the [genesis.json](./genesis.json) file. Geth comes with a bunch of exectuables such as `puppeth` or
`bootnode`. Start `puppeth` and answer the questions to create the genesis file. **Note:** The addresses shown in this example will not match with the ones you have created, use your addresses instead. Comments added to clarify what's going on.

```
    $ puppeth
    Please specify a network name to administer (no spaces, please)
    > devnet
    What would you like to do? (default = stats)
     1. Show network stats
     2. Configure new genesis
     3. Track new remote server
     4. Deploy network components
    > 2
    Which consensus engine to use? (default = clique)
     1. Ethash - proof-of-work
     2. Clique - proof-of-authority
    > 2
    How many seconds should blocks take? (default = 15)
    > 15 // for example
    Which accounts are allowed to seal? (mandatory at least one)
    > 0x17b405098561eb4eb03d6964a1b87d4f0ef35354 //copy paste from account.txt :)
    > 0x96e73bec4157e624928959f04e0b4dc36391e153
    > 0xffad12778bffb0e3aec937004ad41baa6ab449f9
    > 0x35ca02b88e266cb5229d98df20918ca324cc6b0a
    Which accounts should be pre-funded? (advisable at least one)
    > 0x17b405098561eb4eb03d6964a1b87d4f0ef35354 // free ethers !
    > 0x96e73bec4157e624928959f04e0b4dc36391e153
    > 0xffad12778bffb0e3aec937004ad41baa6ab449f9
    Specify your chain/network ID if you want an explicit one (default = random)
    > 2357 // for example. Do not use anything from 1 to 10
    Anything fun to embed into the genesis block? (max 32 bytes)
    >
    What would you like to do? (default = stats)
     1. Show network stats
     2. Manage existing genesis
     3. Track new remote server
     4. Deploy network components
    > 2
    1. Modify existing fork rules
    2. Export genesis configuration
    > 2
    Which file to save the genesis into? (default = devnet.json)
    > genesis.json
    INFO [01-23|15:16:17] Exported existing genesis block
    What would you like to do? (default = stats)
     1. Show network stats
     2. Manage existing genesis
     3. Track new remote server
     4. Deploy network components
    > ^C // ctrl+C to quit puppeth
```

Generated genesis file will look something like the following:

```
{
  "config":{
    "chainId":2357,
    "homesteadBlock":1,
    "eip150Block":2,
    "eip150Hash":"0x0000000000000000000000000000000000000000000000000000000000000000",
    "eip155Block":3,
    "eip158Block":3,
    "byzantiumBlock":4,
    "clique":{
      "period":15,
      "epoch":30000
    }
  },
  "nonce":"0x0",
  "timestamp":"0x5aeffd3b",
  "extraData":"0x000000000000000000000000000000000000000000000000000000000000000017b405098561eb4eb03d6964a1b87d4f0ef3535496e73bec4157e624928959f04e0b4dc36391e153ffad12778bffb0e3aec937004ad41baa6ab449f90000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
  "gasLimit":"0x47b760",
  "difficulty":"0x1",
  "mixHash":"0x0000000000000000000000000000000000000000000000000000000000000000",
  "coinbase":"0x0000000000000000000000000000000000000000",
  "alloc":{
    "17b405098561eb4eb03d6964a1b87d4f0ef35354":{
      "balance":"0x200000000000000000000000000000000000000000000000000000000000000"
    },
    "96e73bec4157e624928959f04e0b4dc36391e153":{
      "balance":"0x200000000000000000000000000000000000000000000000000000000000000"
    },
    "ffad12778bffb0e3aec937004ad41baa6ab449f9":{
      "balance":"0x200000000000000000000000000000000000000000000000000000000000000"
    },
    "35ca02b88e266cb5229d98df20918ca324cc6b0a":{
      "balance":"0x1"
    }
  },
  "number":"0x0",
  "gasUsed":"0x0",
  "parentHash":"0x0000000000000000000000000000000000000000000000000000000000000000"
}
```

### Initialize Nodes

Now that we have genesis file, we must initialize each node with **EXACTLY SAME** genesis file:

```
    $ geth --datadir node1/ init genesis.json
    $ geth --datadir node2/ init genesis.json
    $ geth --datadir node3/ init genesis.json
    $ geth --datadir nominer/ init genesis.json
```

### Create Bootnode

A bootnode only purpose is to helping nodes discovering each others (remember, the Ethereum blockchain is a peer-to-peer network). Nodes could have dynamic IP, being turned off, and on again. The bootnode is usually ran on a static IP and
thus acts like a pub where nodes know they will find their mates. To initialize a bootnode:

```
    $ bootnode -genkey boot.key
```

This creates a value called the enode uniquely identifying your bootnode (more on this soon) and we store this enode in the [boot.key](./boot.key) file.

### Start Bootnode Service

To start a bootnode:

```
    $ bootnode -nodekey boot.key -verbosity 9 -addr :30310
    INFO [02-07|22:44:09] UDP listener up self=enode://3ec4fef2d726c2c01f16f0a0030f15dd5a81e274067af2b2157cafbf76aa79fa9c0be52c6664e80cc5b08162ede53279bd70ee10d024fe86613b0b09e1106c40@[::]:30310
```

### Start other nodes

To start node1:

```
    $geth --datadir node1/ --syncmode 'full' --port 30311 --rpc --rpcaddr '192.168.104.249' --rpcport 8501 --rpcapi 'personal,db,eth,net,web3,txpool,miner' --bootnodes 'enode://ad6fb7ff438a0c4827b4302d3bc6af1a6693188843c88d56936571fc752df2b82789b79636ad058e915d5fa6aba35b8c6b63dac9a65cb86fcc9444687b2d1e8b@192.168.104.249:30310' --networkid 2357 --gasprice '1' --targetgaslimit 0x47b760 -unlock '0x96e73bec4157e624928959f04e0b4dc36391e153' --password node1/password.txt --mine
```

Other nodes can be started in similar fashion. Check the `.sh` files added in project root, these files contains commands to start all the nodes. You may need to replace your parameters accordingly.

**Explanation of parameters**

* --syncmode 'full' helps preventing the error Discarded Bad Propagated Block.
* --port 30311 is the enode port for node1 and has to be different from the bootnode port (that is 30310 if you followed my command) because we are on a localhost. On a real network (on node per machine), use the same port.
* --rpcapi allows the listed modules to be used over RPC calls (see section 3.3 for an example). See the Geth Management APIs for more info. Be mindful about hacks as everyone can call your RPC methods if no firewall is protecting your node.
* --bootnodes tells your node at what address to find your bootnode. Replace [::] with the bootnode IP. No domain name are allowed ! Only IPs. Check enode URL format.
* --networkId as defined in the genesis.json file. Please use the same id !
* --gasprice '1' I don’t like to pay on my own network :) be careful with gasprice. If your transactions are not being broadcasted to the network but only the node receiving the transactions is processing them, this means you sent a transaction with a gasprice that is not accepted (too low) by the other nodes on the network. No error will be return. If you have two nodes, only one will be processing the transactions. This is sneaky and reduces your network throughput by a factor 2.
* --unlock --password --mine tell the node to unlock this account, with the password in that file and to start mining (i.e. voting/sealing for Proof-of-Authority)
* --targetgaslimit value see the update in section 2.3.

### Monitoring with RPC

For example, to connect to node1 with RPC

```
    $ geth attach 'http://localhost:8501'
    Welcome to the Geth JavaScript console!
    instance: Geth/v1.7.3-stable-4bb3c89d/linux-amd64/go1.9
    coinbase: 0x87366ef81db496edd0ea2055ca605e8686eec1e6
    at block: 945 (Sat, 10 Feb 2018 21:16:14 CET)
     modules: eth:1.0 miner:1.0 net:1.0 personal:1.0 rpc:1.0 txpool:1.0 web3:1.0
    >
```

Connections to other nodes can be established in a similar fashion. Each node was started with their specific `rpcport` parameters.

### Geth JavaScript Console

Some example commands

```
    > net.version
    "2357"
    > eth.blockNumber
    1910
    > eth.coinbase
    "0x87366ef81db496edd0ea2055ca605e8686eec1e6"
    > eth.sendTransaction({'from':eth.coinbase, 'to':'0x08a58f09194e403d02a1928a7bf78646cfc260b0', 'value':web3.toWei(3, 'ether')})
    "0x299a99baa1b39bdee5f02e3c660e19e744f81c2e886b5fc24aa83f92fe100d3f"
    > eth.getTransactionReceipt("0x299a99baa1b39bdee5f02e3c660e19e744f81c2e886b5fc24aa83f92fe100d3f")
    {
      blockHash: "0x212fb593980bd42fcaf3f6d1e6db2dd86d3764df8cac2d90408f481ae7830de8",
      blockNumber: 2079,
      contractAddress: null,
      cumulativeGasUsed: 21000,
      from: "0x87366ef81db496edd0ea2055ca605e8686eec1e6",
      gasUsed: 21000,
      logs: [],
      logsBloom: "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
      status: "0x1",
      to: "0x08a58f09194e403d02a1928a7bf78646cfc260b0",
      transactionHash: "0x299a99baa1b39bdee5f02e3c660e19e744f81c2e886b5fc24aa83f92fe100d3f",
      transactionIndex: 0
    }
    > exit
```

*Note:* Addresses will not match with your instances.

## Useful Links

* [https://hackernoon.com/setup-your-own-private-proof-of-authority-ethereum-network-with-geth-9a0a3750cda8](https://hackernoon.com/setup-your-own-private-proof-of-authority-ethereum-network-with-geth-9a0a3750cda8)
* [https://medium.com/coinmonks/ethereum-setting-up-a-private-blockchain-67bbb96cf4f1](https://medium.com/coinmonks/ethereum-setting-up-a-private-blockchain-67bbb96cf4f1)
* [https://medium.com/cybermiles/running-a-quick-ethereum-private-network-for-experimentation-and-testing-6b1c23605bce](https://medium.com/cybermiles/running-a-quick-ethereum-private-network-for-experimentation-and-testing-6b1c23605bce)
* [https://github.com/ethereum/go-ethereum/wiki/Private-network](https://github.com/ethereum/go-ethereum/wiki/Private-network)
