
### Get Supported
 [![](https://img.shields.io/discord/697726436211163147?label=Phala%20Discord)](https://discord.gg/zzhfUjU) [![](https://img.shields.io/badge/Join-Telegram-blue)](https://t.me/phalanetwork)  [![](https://img.shields.io/badge/Join-%E5%BE%AE%E4%BF%A1%E7%BE%A4-brightgreen)](https://mp.weixin.qq.com/s/ck-yyS1y6TVlkAmLgcaxBg) [![](https://img.shields.io/twitter/follow/PhalaNetwork?label=Follow&style=social)](https://twitter.com/PhalaNetwork) 

### FAQs

- [Event & Procedure](#event---procedure)
    + [How to claim test token?](##how-to-claim-test-token-)
    + [Why is it showing `insufficientblance` when I verify my account?](#why-is-it-showing--insufficientblance--when-i-verify-my-account-)
    + [Why is the tutorial of Secret Price Guessing Game missing?](#why-is-the-tutorial-of-secret-price-guessing-game-missing-)
    + [Can I bond multiple testnet accounts with 1 tg username / ETH address?](#can-i-bond-multiple-testnet-accounts-with-1-tg-username---eth-address-)
- [Full-node](#full-node)
    + [How to set a full-node?](#how-to-set-a-full-node-)
    + [What if I accidentally shut down my node?](#what-if-i-accidentally-shut-down-my-node-)
    + [What should I do after it shows `InvalidLestenMultiaddr`?](#what-should-i-do-after-it-shows--invalidlestenmultiaddr--)
    + [What's the difference between TEE, GK, and Node on Phala Dashboard?](#what-s-the-difference-between-tee--gk--and-node-on-phala-dashboard-)
    + [Can I bond multiple nodes with one testnet accounts?](#can-i-bond-multiple-nodes-with-one-testnet-accounts-)
    + [Where to check my effective era?](#where-to-check-my-effective-era-)
- [Gatekeeper](#gatekeeper)
    + [Is there any requirement to be a Gatekeeper?](#is-there-any-requirement-to-be-a-gatekeeper-)
    + [Meet this situation while registrating TEE](#meet-this-situation-while-registrating-tee)
    + [Meet this error as below](#meet-this-error-as-below)
    + [Meet `libsgx_urts.so`:](#meet--libsgx-urtsso--)
    + [Is it necessacery to run Gatekeeper node with a static IP?](#is-it-necessacery-to-run-gatekeeper-node-with-a-static-ip-)
    + [How many Gatekeeper nodes can I run on one device?](#how-many-gatekeeper-nodes-can-i-run-on-one-device-)
    + [Where to check my effective era?](#where-to-check-my-effective-era--1)





---

# Event & Procedure

For more help, please join 

### How to claim test token?

please join https://t.me/phalafaucet and send `/drip [your testnet address]`

### Why is it showing `insufficientblance` when I verify my account? 

Set on-chain Identity would need **10** test tokens. Please try to obtain more test tokens. 

### Why is the tutorial of Secret Price Guessing Game missing? 
  
[Secret Price Guessing Game](https://github.com/Phala-Network/phala-docs/wiki/Secret-Price-Guessing-Game) is now paused for function improvement. We are developing a special address for Phala team member to check the detail of private transfer amount (Which means, we can't identify the source of private transfer either). Please stay tuned with the change of pin message :)
  
### Can I bond multiple testnet accounts with 1 tg username / ETH address?
  
Yes. 
    
  
# Full-node

### How to set a full-node?

Please refer to [our tutorial](https://wiki.phala.network/en-us/basics/run-a-full-node/) with a VPS or Ubuntu 18.04 computer.

### What if I accidentally shut down my node?

Input `./phala-node --chain poc2 --name "node name | testname"`

### What should I do after it shows `InvalidLestenMultiaddr`?

Please upgrade your node runtime to poc2-3.0-alpha1 using

```
curl -sL https://github.com/Phala-Network/phala-blockchain/releases/download/poc2-3.0-alpha1/phala-node -o phala-node

rm -f ./phala-node
curl -sL https://github.com/Phala-Network/phala-blockchain/releases/download/poc2-3.0-alpha1/phala-node -o phala-node
./phala-node --chain poc2 --name "h4x | Fz6if35RXq2jgYeGELBXiTBnSdE8NqDkA3iah5dG3hBaWXd"
```

### What's the difference between TEE, GK, and Node on Phala Dashboard?
  
- Node: Full-node
- TEE: Set Gatekeeper node up but waiting to be enrolled
- GK: successfully enrolled Gatekeepers

### Can I bond multiple nodes with one testnet accounts?
  
One node can only be bonded with one testnet account. If you are running 20 nodes, you have to create 20 testnet accounts and set on-chain identities for them all. :)  

### Where to check my effective era?
  
Please go to https://poc2-dashboard.phala.network/#/   
  
  
# Gatekeeper

### Is there any requirement to be a Gatekeeper?
  
Gatekeeper node IS VERY IMPORTANT to Phala Network. It has to run 24/7 with a stable and wide-bandwith network environment, and has to keep upgraded with all Phala updates. 
  
For now, you can only use **Linux codes** to operate your Gatekeeper node. Besides, you might get **slashed and lose your PHA** once you went offline or committed wrong operation.  We would not suggest you to set up a Gatekeeper node unless you are familiar with Linux system. :)

To set up a Gatekeeper Node, you need:
  
- a device with Intel CPU higher than 6th generation and pass [the SGX test](https://forum.phala.network/t/bounty-motherboard-sgx-test/27). You may refer to [the device list](https://github.com/Phala-Network/phala-docs/wiki/SGX-Hardware-List) which has passed before.   
- follow the [tutorial](https://wiki.phala.network/en-us/basics/run-a-gatekeeper/). 

  
### Meet this situation while registrating TEE

![](https://imgkr.cn-bj.ufileos.com/81201018-14fc-422f-9d62-327d3feb58cc.png)

![](https://imgkr.cn-bj.ufileos.com/4cbc4d6b-8e37-4d59-ae42-ffb235f05e7c.png)

Please check if your SGX driver is successfully installed and whether your computer is booted in UEFI mode. 

### Meet this error as below
```
Error while dialing /dns/telemetry.polkadot.io/tcp/443/x-parity-wss/%2Fsubmit%2F: Custom { kind: Other, error: Other(B(A(Transport(ResolveError { domain_name: "telemetry.polkadot.io", error: Custom { kind: Other, error: "failed to lookup address information: Temporary failure in name resolution" } })))) }
2020-07-19 00:05:46   Syncing 22.0 bps, target=#14892 (1 peers), best: #10939 (0xf733…4443), finalized #10939 (0xf733…4443),  21.2kiB/s  0.4kiB/s
2020-07-19 00:05:47  Discovered new external address for our node: /ip4/112.93.255.201/tcp/30333/p2p/12D3KooWRmyyn4it51aWwD5CEh5bqN4A4Ya6aoNZ5P7YptTFVM2j
```

  
It could be caused by your unstable network. And It's only a warning which would not affect node setting.

  
### Meet `libsgx_urts.so`:
  
Please download the latest version of SGX driver at https://01.org/intel-softwareguard-extensions/downloads/intel-sgx-dcap-1.7-release
  
### Is it necessacery to run Gatekeeper node with a static IP?
  
Nope. But there could be possibilit of going offline if you are running with an intranet IP.
  
### How many Gatekeeper nodes can I run on one device?
  
One SGX-abled device can only run ONE Gatekeeper node. 
  
### Where to check my effective era?
  
Please go to https://poc2-dashboard.phala.network/#/  
 

