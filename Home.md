# sigma1

First mainnet based on poa.network

network_id / chain_id: 0x03C301 (unicode slot for σ and 01) - decimal: 246529

chain spec:https://code.lab10.io/graz/04-artis/poa/poa-chain-spec/blob/sigma1/spec.json

bootnodes: https://code.lab10.io/graz/04-artis/poa/poa-chain-spec/blob/sigma1/bootnodes.txt

explorer: https://explorer.sigma1.artis.network/

public rpc: https://rpc.sigma1.artis.network

public websocket: wss://ws.sigma1.artis.network

status webpage: https://status.sigma1.artis.network/

default ports: same defaults like Ethereum

## Governance Dapps

keys-generation: https://ceremony.artis.network/

validators: https://trustnodes.artis.network/

voting: https://voting.artis.network/

## Contract Addresses

https://code.lab10.io/graz/04-artis/poa/poa-chain-spec/blob/sigma1/contracts.json

trustnode collateral contract: 0xAaA0000000000000000000000000000000000aaA

lab10 token: 0x4dA499dDF9a465e4D47C099B11e8e699894bcA24

lab10 → ATS swap: 0x583E58e651151157243697116D6bf17761cdEd4b

# tau1

First testnet based on poa.network

network_id / chain_id: 0x03C401 (unicode slot for τ and 01) - decimal: 246785

chain spec:https://code.lab10.io/graz/04-artis/poa/poa-chain-spec/blob/tau1/spec.json

bootnodes: https://code.lab10.io/graz/04-artis/poa/poa-chain-spec/blob/tau1/bootnodes.txt

explorer: http://explorer.tau1.artis.network

public rpc: http://rpc.tau1.artis.network

public websocket: ws://ws.tau1.artis.network

faucet: http://faucet.tau1.artis.network/ats/<addr_to_be_funded>

status webpage: http://status.tau1.artis.network/

default ports: same defaults like Ethereum

Setup instructions: https://github.com/lab10-coop/tau1/

# hbbft1

First testnet using the Honey Badger BFT consensus algorithm.

The integration of Honey Badger BFT with ethereum requires two steps:

* Integrate the Honey Badger BFT implementation with an Ethereum Client
  * The integration approach with OpenEthereum is described [in this document](https://github.com/artis-eco/wiki/wiki/Integrating-Honey-Badger-BFT-into-the-OpenEthereum-Client)
* Manage Honey Badger BFT epoch changes on-chain in contracts
  * The integration approach with POSDAO contracts is described [in this document](https://github.com/artis-eco/wiki/wiki/Integrating-Honey-Badger-BFT-with-Ethereum-POSDAO-Contracts)

Public RPC node: 185.244.194.54:8545

# governance Dapps

keys-generation: https://ceremony.artis.network/

validators: https://trustnodes.artis.network/

voting: https://voting.artis.network/

# governance contracts

source code: https://code.lab10.io/graz/04-artis/poa/poa-network-consensus-contracts

addresses: https://code.lab10.io/graz/04-artis/poa/poa-chain-spec/blob/tau1/contracts.json
infrastructure contracts

    ERC-820: 0x820b586C8C28125366C998641B09DCbE7d4cBF06 (default)
    ANS (ENS) registry: 0x9E3379629E84660d50EC24D9622396eea0F19ee8
    ANS (ENS) resolver: 0x8e6B42E6c862DAC39607f35147C4cAc96851489b

# SWARM

network_id: 0x03C401 (tau1)

bootnode: enode://b3f9c29860ae4a889d48bb9f5dade4229f31eebbea807eb05aa0bb4d4565df9cce01e780c91e84822813e05d495aee769d30209835ad144df217f0a5f0dc6ef9@94.130.160.203:30399